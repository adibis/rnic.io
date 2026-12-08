---
title: "IOTLB Misses and the Latency This Engine Can't See"
weight: 2
date: 2026-09-16
publishDate: 2026-09-16
draft: false
description: "Transparent doesn't mean free. A system-level IOMMU or SMMU's own cache miss adds real, measured latency to a transfer this engine has already committed a slot to -- and this engine has no event, no status bit, and no way at all to learn that's what just happened."
prev: /system-iommu/transparent-by-default
next: /system-iommu/ats-local-caching
metaDescription: "A system IOMMU's IOTLB miss adds measured latency to an RNIC's DMA, and the NIC gets no event or status bit to tell it why."
seoTitle: "IOTLB Miss Latency and RDMA DMA"
---

## Overview

[Transparent by Default](/system-iommu/transparent-by-default) established that this engine issues the same IOVA whether or not a system-level IOMMU or SMMU is present, and that the retranslation, when it happens, happens entirely outside this engine's own architecture. This chapter is about what that transparency doesn't promise: that the retranslation is free. A miss in the system-level translation cache costs real, measured time, on a transfer this engine has already committed one of its own concurrent-transfer slots to -- and this engine has no way to learn a miss is what just happened.

## Locator

![The master RNIC block diagram with DMA Engine and System IOMMU / SMMU both highlighted -- this chapter is about a cost this engine pays without a corresponding event or status this engine can read.](/images/system-iommu/02-iotlb-miss-latency-locator.svg)

## Block diagram

![A transfer's IOVA hitting the system-level IOMMU/SMMU's own translation cache -- a hit returning immediately, a miss dropping to a page-table walk on that layer's own side, adding measured latency before the same transfer can proceed, with a dashed boundary marking that neither outcome produces any signal this engine's own hardware can observe.](/images/system-iommu/02-iotlb-miss-latency-block.svg)

## Deep walkthrough

**A real, measured cost, not a theoretical one.** Neugebauer et al. measured it from a PCIe device on an Intel host: with the IOMMU enabled, 64-byte DMA reads went from about 430 ns to 760 ns once they missed, "putting the cost of an IO-TLB miss and subsequent page table walk at around 330ns" {{< cite "neugebauer-sigcomm18" "p. 11" >}}. Throughput fell with it. Once the device's working set grew past 256 KB, 64-byte reads lost almost 70% of their throughput and 64-byte writes 55%, while transfers of 512 bytes and up didn't change -- from which the authors concluded that the IOTLB on that system held 64 entries of 4 KB, a number Intel doesn't publish {{< cite "neugebauer-sigcomm18" "p. 11" >}}. Tiemann et al. saw the same gap from an FPGA clocked at 200 MHz: addresses touched for the first time took 65 to 85 more cycles than repeat accesses, against the 66 cycles that 330 ns predicts {{< cite "tiemann-arxiv22" "p. 5" >}}. Neither number is this engine's own -- both belong to the system-level translation cache and the page tables behind it -- but the order of magnitude carries forward: hundreds of nanoseconds per miss, and most of the throughput for small transfers, on a resource this engine has already spent one of its limited concurrent-transfer slots holding.

> [!NOTE] Concept
> An IOTLB is the system-level IOMMU or SMMU's own translation cache -- the direct architectural analog of [Key Caching](/mr/key-caching)'s own working set, one layer further out. A hit resolves immediately; a miss falls back to a page-table walk on that layer's own side, the same shape of penalty [Key Caching](/mr/key-caching) already established for a Key Cache miss, just paid by a different structure this engine has no access to.

**Compounding, not replacing, this engine's own arbitration question.** [Multi-QP Burst Arbitration](/dma/multi-qp-burst-arbitration) already named transfer-duration variance as a real head-of-line risk -- a long gather holding a concurrent-transfer slot for longer than a short one ever would. An IOTLB miss hidden inside that same slot's occupancy makes the problem worse in a way this engine's own arbitration policy has no way to anticipate or account for: two transfers identical in segment count and length can occupy a slot for measurably different durations, for a reason entirely outside this engine's own visibility.

> [!CAUTION] Gotcha
> Don't reach for [Single-Burst Fault Handling](/dma/single-burst-fault-handling)'s fault classes to explain a transfer that's simply running slow. An IOTLB miss is not a fault by that chapter's own definition -- the transfer still completes successfully, on the same data, just later. It produces no error status, no QP-to-ERROR transition, nothing at all that this engine's own completion-reporting path would ever surface. An IOVA the system-level layer can't map at all is a different case: the IOMMU blocks the access and reports a fault to the host, naming the device, the direction and the address {{< cite "linux-intel-dmar-fault" >}}. What the adapter itself observes when that happens isn't published by any vendor.

**Why this engine can't simply be told.** Nothing about the PCIe transaction layer or the interfaces this book has already covered gives a routine memory read or write a side-channel for "this took longer than usual, and here's why." A transfer's completion, when it finally lands, looks identical whether it resolved instantly or paid a full page-table walk somewhere upstream of this engine's own boundary. This isn't a gap this book can name a specific missing mechanism for -- it's a direct, structural consequence of the transparency [Transparent by Default](/system-iommu/transparent-by-default) already established: an architecture that doesn't expose the boundary at all can't selectively expose what happened at it, either.

**Where a real implementation would feel this first.** [Ordering and Outstanding-DMA Tracking](/dma/ordering-and-outstanding-dma-tracking) already named this engine's own concurrent-transfer capacity as a fixed, implementation-specific resource. A workload whose IOVAs miss the system-level translation cache often enough -- a large, sparse memory footprint relative to that cache's own size, the same shape of pressure [Key Caching](/mr/key-caching) already described for its own resource -- would show up as this engine's own slots staying occupied longer on average, with no corresponding change in this engine's own reported activity to explain why.

## Interface reference

| Question | Answer |
|---|---|
| **Does a miss produce an error or status this engine can read** | no -- fully invisible, per Transparent by Default |
| **Is the added latency real** | yes -- about 330 ns per miss on one Intel host; 64-byte DMA read throughput down almost 70% once the working set outgrew a 64-entry IOTLB |
| **Does it count as a fault** | no -- the transfer still completes; distinct from every class in Single-Burst Fault Handling |
| **What does it compound with** | Multi-QP Burst Arbitration's own head-of-line risk -- a slot held longer, for a reason this engine can't see |
| **Is an unmappable IOVA (not just a slow one) a different case** | yes -- the IOMMU blocks the access and reports a fault to the host; what the adapter observes isn't published |

## References

The miss cost and the throughput loss are Neugebauer et al.'s measurements on an Intel host, and Tiemann et al. reproduce the miss gap from an FPGA. The IOMMU fault report is read from Intel's IOMMU driver. No IBTA, RoCEv2 or PCIe rule says a device is told about a translation-cache miss; that this engine can't observe one follows from the transparency in [Transparent by Default](/system-iommu/transparent-by-default).

{{< references >}}
