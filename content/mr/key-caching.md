---
title: "Key Caching"
weight: 3
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Translations get their own on-chip cache, but not their own budget: they share a few megabytes of SRAM with QP, CQ and memory-region contexts, and a workload that touches too many memory regions pays for it in PCIe round trips -- a measured cost on shipped hardware, not a hypothetical one."
prev: /mr/the-key-table
next: /mr/registering-a-memory-region
metaDescription: "RNICs cache Memory Region translations on-chip beside QP and CQ context; touching too many regions causes MTT/MPT misses, at a measured cost."
seoTitle: "RDMA Key Caching (MTT and MPT)"
---

## Overview

Every DMA the adapter issues against a memory region -- an incoming RDMA Write resolving an `rkey`, an outgoing operation resolving an `lkey` -- needs a translated physical address before the transfer can happen. Resolving that translation from the MR/Key Table's backing store on every DMA would put a DRAM or PCIe round trip on the critical path of every transfer, the same problem [QP Caching](/qp/qp-caching) already described for QP context. The Key Cache exists for the same reason the QP Cache does: to make a translation that's actively in use resolve on-chip, and to make one that isn't cost a measurable, bounded penalty. What this chapter adds that [Queue Pair Management](/qp/)'s version didn't need to say: on the one adapter family measured in detail, translations have a cache of their own, separate from the one holding QP context, but both are carved from the same few megabytes of on-chip memory, and memory-region *contexts* sit in the QP context cache alongside the QPs.

## Locator

![The master RNIC block diagram with only the Key Cache highlighted, positioned in front of the MR/Key Table, every other block and connector dimmed.](/images/mr/03-key-caching-locator.svg)

The Key Cache is the on-chip working set of MPT/MTT entries sitting in front of the MR/Key Table's DRAM/HBM-backed storage -- this chapter, in the master diagram above. It is drawn as its own box for the same reason [QP Caching](/qp/qp-caching) drew the QP Cache as its own box: each is the working set for a different structure's lookups. Whether the two boxes are two arrays or two regions of one is a layout detail no vendor publishes; what is published is that they draw on one small on-chip budget.

## Block diagram

![The adapter's roughly 2 MB of on-chip SRAM holding three separate caches as Kong et al. describe NVIDIA adapters: an ICM cache where QP, CQ and memory-region contexts compete for the same lines, a highlighted MTT/MPT cache for translations, and a WQE cache for prefetched work requests -- with the DMA Engine's Address Translation stage querying the MTT/MPT cache, a hit returning directly, and a miss going to the MR/Key Table in host memory over PCIe and populating a cache line on return.](/images/mr/03-key-caching-block.svg)

{{< flow "shared-cache" >}}

## Deep walkthrough

**What.** The cache in front of the Key Table is one of several context caches on the adapter. A description of RNIC caching from a resource-scheduling paper lists what that on-chip cache has to hold: QP context and MTT entries, which the processing unit queries for every work request, plus completion-queue and event-queue contexts {{< cite "swiftrdma-apnet25" "p. 4" >}}. Kong et al.'s microarchitecture study of NVIDIA RNICs is more specific about how that's divided: the Interconnect Context Memory (ICM) cache holds QP contexts, a separate MTT/MPT cache holds translation and protection entries, and a WQE cache holds prefetched work requests {{< cite "husky-nsdi23" "p. 4" >}}, each with its own miss counter. The division isn't clean by object type, though: completion-queue and memory-region contexts are stored in the ICM cache alongside QP contexts {{< cite "husky-nsdi23" "p. 8" >}}.

All of it shares one budget. Mellanox adapters have about 2 MB of on-chip SRAM, and connection state shares it with "other data structures and buffers" {{< cite "erpc-nsdi19" "p. 6" >}}. No vendor publishes how that budget is split between the caches, or whether the split is fixed at design time, so this chapter makes no claim about either.

**Where this is checked.** The DMA Engine's Address Translation stage is where a physical address actually gets resolved from a key. The master diagram inventory names this same stage as where [Memory Region / Key Table](/mr/)'s Key Cache actually gets consulted -- reached whenever an RDMA operation's `lkey` or `rkey` needs to become a real address before a transfer can proceed. This chapter stops at the cache lookup itself; the actual page-walk and scatter-gather mechanics that run once a translation is in hand belong to [DMA Engine](/dma/), forward-referenced here rather than re-derived.

**When it fails.** A translation that isn't cache-resident has to be fetched from the backing MR/Key Table in host memory before the DMA it's gating can proceed -- on these adapters "a miss translates to a read over PCIe" {{< cite "kalia-atc16" "p. 6" >}}, the same penalty [QP Caching](/qp/qp-caching) established for a QP-context miss, for the same reason: PCIe latency in place of on-chip SRAM latency. [What a PCIe Crossing Costs](/pcie/what-a-pcie-crossing-costs) puts numbers on that latency. The working set that matters is the regions a workload actually touches, not how many it has registered. Kong et al. needed six threads touching more than 18,000 memory regions across 96 QPs to cause MTT misses serious enough to cut a ConnectX-5's bandwidth by 40% {{< cite "husky-nsdi23" "p. 6" >}}, and they found that merely allocating many QPs, CQs or MRs doesn't cause severe context-cache misses; poor locality across them does {{< cite "husky-nsdi23" "p. 8" >}}.

**What happens next.** Pressure crosses resource types where entries share a cache. Because memory-region and completion-queue contexts live in the ICM cache with QP contexts, a workload that touches many CQs or many MRs can push QP contexts out, and the reverse; Kong et al. name wide-ranging access across QPs, CQs and MRs together as a cause of ICM misses {{< cite "husky-nsdi23" "p. 8" >}}. Translations in the MTT/MPT cache compete with each other, and with whatever else the adapter keeps there. Which entry leaves when a cache is full is [*Key Cache Eviction Policy*](/mr/key-cache-eviction-policy)'s subject, and what hardware runs that decision is [*Hardware-Assisted Key Cache Eviction*](/mr/hardware-assisted-key-cache-eviction)'s; this chapter's job is establishing that the pressure is real, measured on shipped hardware, and not confined to the workload causing it.

> [!CAUTION] Gotcha
> Registering many memory regions isn't what costs you; touching many of them is. Don't size a deployment by registered-region count alone -- and don't assume context-cache pressure only comes from QPs, when CQ and MR contexts compete for the same cache.

> [!TIP] Why
> Splitting translations into their own cache, rather than letting them compete line-for-line with QP context, is a reasonable trade for exactly the reason the measurements show: the two have very different access patterns. A QP context is touched on every packet of its connection; a translation is touched on every DMA to its region, and a single connection can scatter DMAs across thousands of regions. Giving them separate caches keeps a translation-heavy workload from evicting the context every packet needs, at the cost any fixed split pays: SRAM given to the MTT/MPT cache is wasted on a deployment that registers a handful of large regions, and short on one that touches many small ones. Where that line sits on a given chip isn't published.

[Registering a Memory Region](/mr/registering-a-memory-region) covers what happens before any of this: how a memory region gets into the table -- and, for one entry at a time, into this cache -- in the first place.

## References

No standard governs on-chip caching of translation or protection entries. The cache structure here comes from Kong et al.'s measurements of NVIDIA adapters and from published descriptions of RNIC caching; no vendor documents the sizes.

{{< references >}}
