---
title: "The QP Table"
weight: 2
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "A QP number isn't a name, it's an address. This chapter is about the structure that address indexes into, and why a page-table-shaped answer fits a problem the public record barely documents."
prev: /qp/qp-context
next: /qp/qp-caching
metaDescription: "The RNIC QP Table: the QP number as an index into hardware context storage, and why a page-table-shaped structure fits it."
seoTitle: "The RDMA QP Table"
---

## Overview

Every QP context described in the previous chapter lives somewhere: one entry in a table sized to hold as many QPs as the adapter supports, addressed by the QP number that came back when the QP was created. This chapter covers that table's shape -- how a QP number becomes an index, and why an indexed, page-table-like structure is the natural answer to a problem this book can otherwise document only thinly.

## Locator

![The master RNIC block diagram with the QP Table highlighted and every other block, including QP Cache, dimmed -- this chapter is the backing store one QP Context entry lives in.](/images/qp/02-the-qp-table-locator.svg)

[QP Context](/qp/qp-context) covered what's inside one entry. This chapter is about the structure holding every entry, and how a QP number finds the right one.

## Block diagram

![The QP Table: a QP number indexing directly into a row, with the QP Cache checked first, plus an inset comparing a flat pre-allocated table against a shallow multi-level table with lazily-allocated pages.](/images/qp/02-the-qp-table-block.svg)

This chapter's table diagram now carries two panels: the lookup path itself, and a second inset making the design-rationale sidebar's flat-vs-multi-level tradeoff visible rather than leaving it only in prose.

## Deep walkthrough

**What the index actually is.** A QP number is assigned once, when the QP is created, and held fixed for that QP's entire life -- it never gets reassigned to a different table entry while the QP exists. That's what makes a QP number usable as a direct table index rather than a key that needs resolving: the adapter (or the driver, coordinating with the adapter's own resource allocator) hands out QP numbers from a bounded range it manages itself, which means the numbers in active use are dense or near-dense within that range, not sparse values scattered across a huge address space. Both arrangements ship: mlx4's driver hands QP numbers out of a bitmap allocator over the adapter's QP range {{< cite "linux-mlx4-bitmap-alloc" >}}, while mlx5 firmware picks the number itself and returns it in the create-QP command's response {{< cite "linux-mlx5-create-qp" >}}. A dense, hardware-assigned index makes a flat, directly-indexed table the obvious structural fit. Once the range grows large enough that a single flat table would waste memory on entries nobody uses, a shallow multi-level table -- walked the same way a page table is -- becomes the better fit instead. Drivers in Linux show both shapes. HiSilicon's hns_roce lets its QP-context table be single- or multi-hop, a per-device capability the driver reads at probe time {{< cite "linux-hns-mhop" >}}; Intel's irdma backs each segment of its host-memory context store either directly or through a second-level page-descriptor table {{< cite "linux-irdma-sd" >}}.

> [!WARNING] Analogy
> Not that a QP table walk resembles a virtual-memory walk in its mechanics, but that both solve the same problem: a huge notional address space with a much smaller dense working subset, answered the same way -- flat while it's cheap, multi-level once it isn't.

**Where this gets checked.** Two places ask this table the same question, from opposite ends of a connection: the TX side, resolving the QP number of whichever QP is about to be scheduled, and the RX side, resolving the destination QP number just read out of an arriving packet's BTH ([What Is RoCEv2](/overview/what-is-rocev2)). Neither lookup goes directly to this table in the common case -- [QP Caching](/qp/qp-caching), next, is the structure actually consulted first, with this table as the backing store a cache miss falls through to.

**When a lookup doesn't resolve.** A QP number that doesn't correspond to any currently-allocated QP -- one that was never assigned, or one that belonged to a QP already destroyed -- has to fail cleanly rather than resolve to a stale or garbage entry. Hardware vendors don't document how their silicon tells a valid index from an unallocated one (a valid bit per entry, a separate allocation bitmap, or something else). The kernel's software RoCEv2 implementation shows the behavior the check has to produce: it looks the destination QP number up in its QP pool and drops the packet on the spot if nothing is there {{< cite "linux-rxe-hdr-check" >}}. What's certain is that the failure has to be cheap and immediate: a packet naming an unallocated destination QP is a malformed or stale packet, not a condition worth a slow-path investigation.

**What happens after a QP number is freed.** This chapter has so far only discussed a QP number *while the QP exists* -- assigned once, held fixed for that QP's life. It says nothing yet about what happens to that number once the QP is destroyed. A bounded range that's dense with QPs in active use is also, eventually, a range whose freed numbers get handed out again to newly-created QPs -- and a stale, delayed, or maliciously-replayed packet naming an old QP number that has since been reallocated to an unrelated new QP is a real correctness hazard, structurally the same shape as a stale TLB entry or an ABA problem: the index resolves to *something*, just not the something the packet's sender actually meant. Real allocators push reuse as far away as they can. mlx4 allocates QP numbers round-robin: each allocation searches onward from the last number handed out, so a freed number isn't reissued until the allocator has wrapped all the way around its range {{< cite "linux-mlx4-bitmap-alloc" >}}, and every QP zone the driver creates asks for that round-robin mode {{< cite "linux-mlx4-qp-zones" >}}. Soft-RoCE gets the same effect from a cyclic allocator {{< cite "linux-rxe-pool-add" >}}. That's a delay, not a guarantee: once the range wraps, a sufficiently stale packet can still land on a reissued number, and PSN state is what has to catch it.

> [!IMPORTANT] Food for Thought
> If you were designing this table, would you quarantine a freed QP number before reissuing it, or reuse it immediately and lean on PSN state and connection-level authentication to catch a stale packet that lands during the gap? What would change your answer -- QP churn rate, table pressure, something else?

**What happens when the table itself is full.** Everything [QP Caching](/qp/qp-caching) covers next is about cache pressure -- a QP that exists in this table but isn't currently resident in the on-chip working set. That's a different failure mode from this one: what happens when a QP *creation* request arrives and this table has no free entry left to allocate at all, because the adapter has hit its maximum supported QP count. This isn't a cache-eviction question -- there's no cached copy to evict, no working set to shrink, just a hard ceiling on how many QPs can exist at once. The ceiling is a number the adapter reports up front -- mlx5 publishes it as a power of two in its capability page, and the driver passes it straight through as the device's maximum QP count {{< cite "linux-mlx5-max-qp" >}} -- and the software-facing consequence is a failed allocation call, returned synchronously, rather than anything that shows up later on the wire -- closer in shape to any resource-allocation failure (out of file descriptors, out of physical memory) than to the traffic-driven failures the rest of this part spends most of its time on.

**What this table is not.** Scope matters here, because it's easy to over-load this chapter with material that belongs elsewhere: this table's job is holding QP context, addressed by QP number. It has nothing to do with translating a virtual address to a physical one -- that's [Memory Region / Key Table](/mr/)'s Key Table, keyed by `lkey`/`rkey` instead, a structurally similar idea applied to a completely different resource.

> [!TIP] Why
> A flat, directly-indexed table is the cheapest possible structure to build and to look up -- one multiply-and-add from QP number to address, no walk, no intermediate levels -- and it's a perfectly reasonable design as long as the supported QP count stays small enough that a fully-populated table is affordable regardless of how many QPs are actually in use at once. Once the supported QP count grows large enough that provisioning a flat table sized to the maximum, rather than the typical, deployment becomes wasteful, a shallow multi-level structure -- second-level table pages allocated lazily, only for QP-number ranges that actually have QPs in them -- trades one extra pointer dereference on the (cache-backed, so usually cheap) miss path for real memory savings. The drivers above show vendors landing on both sides: hns_roce makes the hop count a per-device capability rather than a fixed design {{< cite "linux-hns-mhop" >}}, which is the trade itself left open to each chip.

[QP Caching](/qp/qp-caching) is next: the on-chip working set that makes touching this table on every packet unnecessary, and what a cache miss against it actually costs.

## References

The InfiniBand specification defines a QP number and what may be done with it, not how an adapter stores the table behind it. The table's organization shows instead in the Linux drivers that allocate QP numbers and back the table with host memory.

{{< references >}}
