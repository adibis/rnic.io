---
title: "QP Caching"
weight: 3
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "A NIC will sell you far more queue pairs than it can actually keep fast. This chapter is about the gap between those two numbers, and the on-chip cache that decides which QPs live on the right side of it."
prev: /qp/the-qp-table
next: /qp/installing-a-qp
metaDescription: "RNICs support far more Queue Pairs than they keep on chip. How the QP Cache works, what a miss costs over PCIe, and the working-set problem."
seoTitle: "RDMA QP Caching"
---

## Overview

A QP's live context faces a familiar caching problem: every packet that touches a QP — building one on transmit, parsing one on receive — needs that QP's live context: its state, its PSN counters, its negotiated path. Fetching that context from the QP Table on every single packet would mean a DRAM or PCIe round trip on the critical path of every packet the adapter handles, which is not compatible with line-rate operation. The QP Cache exists to make the common case — a QP that's actively carrying traffic — resolve on-chip, and to make the uncommon case — a QP that isn't — cost a measurable, bounded penalty instead of an unbounded one.

> [!WARNING] Analogy
> A CPU never re-walks a page table on every memory access it can avoid -- a TLB caches the translations actually in use, because paying DRAM/page-walk latency on every single access would be unworkable at core clock speeds. The QP Cache is that same idea applied to per-QP context instead of address translations.

## Locator

![The master RNIC block diagram with only the QP Cache highlighted, positioned in front of the QP Table, every other block and connector dimmed.](/images/qp/03-qp-caching-locator.svg)

The QP Cache is the on-chip working set of QP contexts sitting in front of the QP Table's DRAM/HBM-backed storage — this chapter, in the master diagram above.

## Block diagram

![The QP Cache with hit and miss paths: TX Scheduler and RX Parser both look up the cache first, a hit returns directly, a miss falls through to the QP Table with a PCIe fetch to repopulate the cache line.](/images/qp/03-qp-caching-block.svg)

## Deep walkthrough

**What the cache holds.** A working set of QP Contexts (QPCs) — the same per-QP fields [QP Context](/qp/qp-context) covers field by field. The full table of contexts lives in host memory, and the adapter keeps copies of the ones in use in on-chip SRAM, with host memory as the backing store. Mellanox's patent on the design describes exactly that split: the context of every transport service instance held in system memory, and a cache on the adapter that loads from it the contexts of the packets being processed {{< cite "us7152122" >}}. The host half of the split shows in every RNIC driver in Linux, because the driver is what hands the adapter its backing memory. mlx4 maps host pages for each new QP's context, auxiliary context, alternate-path context and responder resources before the QP can be used {{< cite "linux-mlx4-qp-icm" >}}, through firmware commands that give those pages to the device {{< cite "linux-mlx4-table-get" >}}; InfiniHost III did the same in its mem-free mode {{< cite "linux-mthca-memfree" >}}; mlx5 firmware asks the driver for host pages as it needs them {{< cite "linux-mlx5-pagealloc" >}}; and HiSilicon's hns_roce {{< cite "linux-hns-alloc-qpc" >}}, Intel's irdma {{< cite "linux-irdma-hmc" >}} and Broadcom's bnxt_re {{< cite "linux-bnxt-qplib-ctx" >}} each set aside a QP-context table in host memory the same way.

The on-chip side is small. On Mellanox adapters each connection needs about 375 B of NIC state, against about 2 MB of SRAM that also holds "other data structures and buffers" {{< cite "erpc-nsdi19" "p. 6" >}}. Measured cache capacity has grown with each generation without closing the gap: about 400 QPs on Connect-IB {{< cite "fasst-osdi16" "p. 16" >}}, and "only a few thousand" on current RNICs {{< cite "csaud-arxiv26" "p. 1" >}}.

**Where this is checked.** Every pipeline stage that needs a QP's context checks the cache first: the TX Scheduler, which consults it to decide which QP to service next, and the RX Parser, which consults it to resolve the destination QP number it just read out of an incoming BTH ([What Is RoCEv2](/overview/what-is-rocev2)). Neither stage has any path to the wire or to host memory that skips this lookup.

**When a lookup misses.** A miss means the context has to come from host memory, over PCIe, before the packet can go on: on these adapters "a miss translates to a read over PCIe" {{< cite "kalia-atc16" "p. 6" >}}, and for QP context specifically, "an additional PCIe round trip for the RNIC to fetch the context from the host DRAM" {{< cite "husky-nsdi23" "p. 4" >}}. [What a PCIe Crossing Costs](/pcie/what-a-pcie-crossing-costs) puts numbers on that round trip. The Mellanox patent walks the same sequence in hardware terms: the cache controller looks the QPN up, and on a miss retrieves the context from memory and loads it into the cache {{< cite "us7152122" >}}. Oracle's InfiniBand adapter patent describes the same structure under another name, a queue pair state cache whose misses are served by DMA from host memory {{< cite "us8804752" >}}.

Dividing SRAM by context size overstates what the cache can hold. 2 MB over 375 B suggests about 5,600 resident QPs, yet SRNIC measured ConnectX-5 throughput collapsing from 256 QPs on, with the adapter's context-cache miss counter climbing as it did {{< cite "srnic-nsdi23" "p. 4" >}}. The QP context cache doesn't get the SRAM to itself: on NVIDIA RNICs it sits beside separate caches for memory translation and protection entries and for prefetched WQEs {{< cite "husky-nsdi23" "p. 4" >}}, the same competition [Key Caching](/mr/key-caching) describes from the memory-region side.

**What happens after a miss.** A miss doesn't drop or corrupt the packet waiting on it — it stalls that packet's processing behind a fetch, at PCIe latency, against an on-chip hit's much cheaper cost. In the Mellanox design the stall is narrow: the cache is indexed by the low seven bits of the QPN, and while a miss is outstanding only that index's row is blocked, so QPs with other indices carry on {{< cite "us7152122" >}}. The same design writes context back to host memory only when an entry is replaced, including the packet sequence numbers the adapter has advanced {{< cite "us7152122" >}}, which is why a miss can cost two transfers: the dirty victim's write-back, then the fetch.

Enough concurrently active QPs beyond the cacheable working set, and enough of the traffic touching QPs outside that set, and the adapter spends more time fetching context than building packets. Software has been designing around this for a decade: HERD, FaSST and eRPC avoid reliable connections to escape QP context cache misses {{< cite "husky-nsdi23" "p. 14" >}}, because RC "consumes more transport-level state than UD, which can lead to NIC cache thrashing" {{< cite "storm-systor19" "p. 6" >}}. What decides which QPC gets evicted to make room for an incoming one, and whether that decision is fixed in hardware or programmable, is [*Eviction Policy*](/qp/eviction-policy) and [*Hardware-Assisted Eviction Engines*](/qp/hardware-assisted-eviction-engines)'s entire subject; this chapter's job is establishing that the decision has to be made at all, and that getting it wrong carries a real cost.

The walk below plays both cases on a four-line cache with five busy QPs, including the dirty write-back a miss can force before its fetch, and the cost of evicting a QP that is needed again a moment later.

{{< flow "qp-cache-miss" >}}

> [!TIP] Why
> An RNIC could, in principle, skip caching entirely and hit the QP Table on every packet — simpler hardware, no working-set question to answer, no eviction policy to design. The cost of that choice is a DRAM or PCIe transaction sitting on the critical path of every single packet, at every port, all the time, rather than only on the packets touching a QP outside the current working set -- which is exactly the cost caching exists to avoid. The tradeoff a real implementation actually makes isn't "cache or don't" — it's how much scarce, expensive on-chip SRAM to spend on QP context specifically, against every other structure (address translation, buffering) competing for the same die area, knowing that whatever amount gets chosen, some real deployment will eventually run more concurrently-active QPs than it can hold.

[Installing a QP](/qp/installing-a-qp) covers what happens when a QP doesn't yet exist in either the cache or the table at all — the software-to-hardware handoff that creates one.

## References

The InfiniBand specification defines what a QP's context must hold, not where an adapter keeps it: on-chip caching is an implementation choice. The sources here are the papers that measure it on shipped adapters, the patents that describe it, and the Linux drivers that allocate its backing store.

{{< references >}}
