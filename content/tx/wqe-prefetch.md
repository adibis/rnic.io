---
title: "WQE Prefetch"
weight: 3
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Every caching chapter so far in this book resolves a key or a QP number that could arrive in any order. A Send Queue ring doesn't work that way -- it's consumed strictly in order, front to back -- and that one difference is why this chapter's on-chip structure is a prefetch buffer, not a lookup cache, even though it's solving the exact same PCIe-latency problem."
prev: /tx/the-send-queue-ring
next: /tx/tx-packet-build
metaDescription: "Why an RNIC prefetches Send Queue WQEs into a buffer instead of caching them: the ring is read strictly in order, so PCIe latency is hidden differently."
seoTitle: "RDMA WQE Prefetch"
---

## Overview

Fetching a WQE from host DRAM on every single doorbell would put a PCIe round trip on the critical path of every operation, the same problem [QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) both solve for their own resources -- but a Send Queue ring's strict, front-to-back consumption order means the adapter doesn't need to guess which WQE might be needed next the way a demand-driven cache does; it can simply read ahead of the consumer index before the pipeline actually asks. NVIDIA's adapters do exactly this: a dedicated on-chip WQE cache holding prefetched send WQEs, distinct from the QP-context and address-translation caches this book has already covered {{< cite "husky-nsdi23" "p. 4" >}}. It is still a cache, though, and it can miss. [What a PCIe Crossing Costs](/pcie/what-a-pcie-crossing-costs) shows why a fetch is the expensive kind of crossing.

## Locator

![The master RNIC block diagram with WQE Fetch / TX Scheduler highlighted -- this chapter covers the on-chip structure that holds WQEs read ahead of when the pipeline actually needs them.](/images/tx/03-wqe-prefetch-locator.svg)

[QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) both cover a demand-driven working set: a key or QP number arrives, possibly out of order, and the cache either holds it or doesn't. A Send Queue ring has no equivalent of "an arbitrary index arrives" -- it's consumed strictly in order, one WQE after the next, which is exactly why this chapter's structure is shaped differently from both of them.

## Block diagram

![A Send Queue ring with a consumer index pointing at one slot and the next several slots ahead of it bracketed as a prefetched, on-chip lookahead window, arrowing down into a WQE Cache box in the same amber on-chip-SRAM family as QP Cache and Key Cache; beside it, a note that no vendor states how far ahead it reads while SRNIC fetches up to eight WQEs per scheduling turn, and below, the caption that the cache never looks up the wrong entry but misses when newer WQEs evict one before it's used, while a fetch that hasn't caught up is a stall](/images/tx/03-wqe-prefetch-block.svg)

## Deep walkthrough

**What actually exists.** Kong et al. (NSDI 2023), describing NVIDIA adapters' on-chip resources, name a WQE cache alongside the ICM cache for QP contexts and the MTT/MPT cache for translations, with a plain description of its job: the WQE cache "stores prefetched send WQEs and posted receive WQEs" {{< cite "husky-nsdi23" "p. 4" >}}. SRNIC's conceptual model of an RDMA adapter starts the same way: the adapter "fetches the WQE from the SQ to a WQE Cache" {{< cite "srnic-nsdi23" "p. 4" >}}. How much is read at once differs by generation. Kalia et al. note that Connect-IB and newer Mellanox adapters read all newly posted WQEs in one DMA, while older ones read one or more per DMA by proprietary prefetching logic {{< cite "kalia-atc16" "p. 5" >}}; a WQE the CPU writes straight to the adapter by MMIO, as BlueFlame does, enters the cache without any read at all {{< cite "kalia-atc16" "p. 6" >}}.

**How big, and how far ahead.** No vendor publishes its WQE cache's size or lookahead. SRNIC's authors give a sense of scale instead: holding eight 64-byte WQEs per QP in a dedicated cache would take 4.9 MB of on-chip memory for 10,000 QPs {{< cite "srnic-nsdi23" "p. 5" >}} -- more than twice the roughly 2 MB [QP Caching](/qp/qp-caching) cites for all of an adapter's context caches together. Their own design fetches up to eight WQEs from a queue each time it's scheduled, a number chosen to trade PCIe bandwidth against hiding PCIe latency {{< cite "srnic-nsdi23" "p. 8" >}}. On the receive side, a Mellanox patent describes the trigger in detail: once a message has consumed a receive descriptor, the adapter prefetches the next one into its WQE cache -- if software has posted one, no prefetch is already pending, and no arriving packets are waiting, which take priority {{< cite "us7631106" >}}. A later Mellanox patent goes further on the send side, letting software schedule the fetch of WQEs and packet data for a set time ahead of transmission, so PCIe latency and jitter stay off the critical path {{< cite "us11388263" >}}.

**How a WQE cache misses.** It doesn't miss the way the context caches do. A QP number or a key arrives in whatever order traffic produces; the pipeline only ever wants the next WQE in a ring, so there's no wrong entry to look up. What it can lose is a WQE it already had. Kalia et al. describe the mechanism: a WQE enters the cache when it's transferred to the adapter, and if the CPU posts new WQEs faster than the adapter processes them, newer ones evict it before it's used, so the adapter has to read it again over PCIe -- while building the request, while handling its response, or both {{< cite "kalia-atc16" "p. 12" >}}. They measured it with the CPU's PCIe read counters: on Connect-IB, windows of reliable WRITEs never missed, while READs, which need more of the adapter's processing, did {{< cite "kalia-atc16" "p. 12" >}}. Kong et al. found receive WQEs under the same pressure, with many UD QPs exchanging SEND/RECV, or many RC QPs issuing atomics, causing "severe RECV WQE cache misses" {{< cite "husky-nsdi23" "p. 8" >}}. The other failure is a fetch that hasn't caught up: the pipeline reaches a WQE before it's on-chip, and waits. That stall is [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls)' subject.

> [!NOTE] Concept
> A WQE cache never looks up the wrong entry -- a ring's next WQE is always known. It misses by losing a WQE it already held, evicted by newer ones posted faster than the adapter consumes them, and it stalls when the fetch hasn't caught up.

**Many QPs sharing one cache.** One ring's order is predictable; a cache shared by thousands of rings is not, and that's where the misses above come from. Kong et al. draw the WQE cache as its own structure, separate from the ICM and MTT/MPT caches {{< cite "husky-nsdi23" "p. 4" >}}, so its capacity is divided among queues rather than contexts. SRNIC's authors argue that at tens of thousands of send queues a separate WQE cache per queue is prohibitive, and design the cache out: when a queue is scheduled, the adapter fetches up to eight of its WQEs and as much data as its burst and credit allow, and any WQEs left unused are dropped, to be fetched again the next time that queue is scheduled {{< cite "srnic-nsdi23" "p. 7" >}} {{< cite "srnic-nsdi23" "p. 8" >}}. They report the adapter still reaches a high message rate without a WQE cache {{< cite "srnic-nsdi23" "p. 11" >}}. Holding nothing across scheduling turns means no queue can hoard capacity another needs -- the problem the example below shows -- at the cost of reading some WQEs twice.

**A concrete shape of the problem, with actual numbers.** Say the shared pool holds 100 slots total, and QP1 arrives first with 100 Work Requests posted, the tenth one fenced. Since the pool is empty when QP1 shows up, a scheduler with no other allocation policy grants it all 100 slots at once. WQEs 1 through 9 issue and free their slots immediately; WQE 10 blocks on its fence, and because a Send Queue issues strictly in order, WQEs 11 through 100 are stuck behind it -- prefetched, resident, and completely unusable, holding 90 slots that are doing nothing. QP2 arrives next, wanting slots of its own, and finds only the 9 QP1 already freed. Nobody did anything wrong -- QP1's fence is legitimate, QP2's request is legitimate -- the problem is entirely in how the shared pool got allocated in the first place.

Play it, and the gate that keeps QP1 waiting even after its fence clears:

{{< flow "tx-pool" >}}


> [!CAUTION] Gotcha
> Don't reach for "eviction policy" to describe reclaiming a stalled QP's held-but-unusable prefetch slots, even though the shape looks similar on the surface. [Eviction Policy](/qp/eviction-policy) already claimed that name for a different problem: reclaiming a QP context from a hot, on-die cache back to slower backing storage once too many QPs are active at once to fit on-die. Both are about taking a resource away from something, but the structures and the cost of getting it wrong aren't the same -- worth two different names from the start rather than one word doing double duty.

> [!IMPORTANT] Food for Thought
> One answer to sharing is SRNIC's: hold nothing between scheduling turns, and pay for it in WQEs read twice. A design that keeps a shared WQE cache has to decide instead how much of it each queue may hold -- does one QP's aggressive lookahead starve another's, and what would a fair division look like when, unlike QP Cache and Key Cache, the entry to drop is never in doubt within a single ring?

**What happens next.** Once a WQE is on-chip -- prefetched ahead of need, or fetched just-in-time if the prefetch hasn't caught up -- it's ready for the stage that actually turns it into wire bytes: [TX Packet Build](/tx/tx-packet-build), covered next.

> [!TIP] Why
> A demand-driven cache and a lookahead prefetch buffer are both answers to the same underlying question -- how to avoid paying a PCIe round trip on every operation -- but they suit different access patterns. QP numbers and keys arrive in whatever order a workload's traffic produces, which is why [QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) need eviction policies deciding what to keep. A Send Queue's WQEs never arrive out of order relative to their own ring, so for one ring the design question is how far ahead to read, a tuning parameter rather than a policy. The policy question comes back only through sharing: many rings, one cache, and newer WQEs from one queue able to evict older ones another hasn't used yet. That's why a design can reasonably drop the cache entirely, as SRNIC does, where it could never drop a QP-context cache.

[TX Packet Build](/tx/tx-packet-build) is next: the stage that takes an on-chip WQE and actually produces the wire packet [What Is RoCEv2](/overview/what-is-rocev2) already described field by field.

## References

No standard governs WQE prefetching. The sources are measurements and descriptions of NVIDIA adapters by Kong et al. and Kalia et al., the SRNIC design, which removes the WQE cache, and Mellanox patents on descriptor prefetch.

{{< references >}}
