---
title: "Ordering and Outstanding-DMA Tracking"
weight: 6
date: 2026-09-16
publishDate: 2026-09-16
draft: false
description: "A completion notification is a weaker promise than it sounds like. IBTA guarantees a QP's own requests execute in order -- it does not guarantee a completed write is actually visible in memory yet, a gap real enough that a later IBTA extension added an entire new operation just to close it. Separately: this engine's own concurrent-transfer capacity is a resource no QP-level attribute already covers."
prev: /dma/the-scatter-path
next: /dma/single-burst-fault-handling
metaDescription: "Why an RDMA completion does not mean the data is visible in memory, how the FLUSH operation closes that gap, and how an RNIC tracks outstanding DMA."
seoTitle: "RDMA Write Ordering, Visibility and FLUSH"
---

## Overview

Two independent questions share this chapter because they're both, at heart, about what a QP is entitled to assume while this engine is working on its behalf. The first is a standard-defined guarantee, precise but narrower than it sounds: what order does a QP's own requests execute in, and what does a completion actually promise about data having landed. The second has no standard at all: how many transfers can this engine actually run at once, across every QP calling into it, and what happens to the QP that finds that capacity already spoken for.

## Locator

![The master RNIC block diagram with DMA Engine highlighted and every other block dimmed -- this chapter covers what this engine's own execution guarantees and doesn't guarantee, and a resource this Part hasn't named yet: how many transfers it can run at once.](/images/dma/06-ordering-and-outstanding-dma-tracking-locator.svg)

## Block diagram

![Two panels: a per-QP request stream executing strictly in order on the left, with a completion arrow explicitly not reaching all the way to a "visible in memory" marker -- a gap bridged only by an optional FLUSH operation -- and, on the right, a shared pool of concurrent transfer slots drawn as a fixed-size bank, contended across several QPs, with one QP's request shown waiting because the pool is currently full.](/images/dma/06-ordering-and-outstanding-dma-tracking-block.svg)

## Deep walkthrough

**What IBTA actually guarantees for a Reliable Connection: in-order execution, not immediate visibility.** A QP's own posted requests complete in the order they were posted -- with one loosening [Response Generation](/tx/response-generation) covers, that a responder may begin later SENDs and WRITEs before an earlier READ's response is done -- and a signaled completion implicitly confirms every request ahead of it in that same order has also completed -- the same cumulative guarantee [Go-Back-N Retransmission](/reliability/go-back-n-retransmission) already relies on for its own retry logic. That's a real, standard-backed guarantee about *sequence*. It says nothing, on its own, about *visibility* -- whether a write's bytes have actually reached memory in a form a subsequent, unrelated read of that same location would observe.

> [!CAUTION] Gotcha
> "My completion fired, so my data is in memory" is a weaker claim than it sounds like. A completion for a WRITE or a SEND confirms the responder's *reliability engine* acknowledged the transfer -- it does not, by itself, confirm this engine's own scatter has finished landing bytes in the memory hierarchy behind that acknowledgement. Fast, posted writes into a memory subsystem can be absorbed into a buffer that accepts responsibility for placement, while reporting success to whatever asked immediately. [What a PCIe Crossing Costs](/pcie/what-a-pcie-crossing-costs) explains why the adapter's writes are posted, and [Ordering and Relaxed Ordering](/pcie/ordering-and-relaxed-ordering) what keeps a CQE behind the data it reports.

**Real enough a gap that IBTA built a fix for it.** IBTA's Memory Placement Extensions, in Volume 1 Release 1.5 of 2021 {{< cite "ibta-mpe" >}}, added a new operation, FLUSH, for exactly this reason: it executes like an RDMA Read -- ordered, flow-controlled, acknowledged -- and guarantees that every prior write on that connection has actually become visible to the responder before FLUSH's own completion reaches the requester. An application with no durability requirement beyond ordinary completion semantics has no reason to reach for it; one that needs to know bytes are actually placed -- persistent-memory writes being the motivating case -- issues a FLUSH specifically because ordinary completion doesn't promise that on its own. Soft-RoCE's implementation shows the two strengths a FLUSH can ask for, over a range or a whole region: global visibility, or persistence, which also writes the range back to persistent memory {{< cite "linux-rxe-process-flush" >}}.

> [!NOTE] Concept
> Treat "completed" and "visible" as two separate claims about a write, not two words for the same fact. Ordinary completion promises the first. Only FLUSH promises the second.

{{< flow "write-flush" >}}

**An explicit ordering request between a Read and what follows it -- already named, not re-derived here.** [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor) already covers the mechanism that closes this exact gap: a *fence* request, carried as one of a Work Request's own flags, "holds this Work Request's own issue until every earlier RDMA read and atomic operation posted to the same Send Queue has completed" -- the specification's rule, as Soft-RoCE's comment cites it, "requires that all previous read and atomic operations are complete" {{< cite "linux-rxe-fence" >}}. That chapter's interface table already calibrates the standard's role precisely: "IBTA-V1 requires the ordering guarantee be expressible; this flag shape is architect's choice." This engine is simply what honors that flag once it reaches execution -- without it, a plain SEND or WRITE posted right after a READ has no *inherent* reason to wait for that READ's data to actually arrive, and this engine is free to run them concurrently. [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) already covers what a fenced Work Request looks like from the stalled QP's own side, if a reader wants that half of the picture too.

**Outstanding read/atomic tracking already has an owner -- and it isn't this chapter.** [QP Context](/qp/qp-context) already covers a real, IBTA-defined pair of fields: a requester-side ceiling bounding how many RDMA reads and atomics *this* QP may have outstanding at once, and a responder-side ceiling bounding how many it will accept from its peer. That's a per-QP negotiated attribute, set once at connection setup. It is not the resource this chapter's second half is about.

> [!WARNING] Analogy
> QP Context's ceiling is like a credit limit -- how much *this one account* is allowed to owe at once. This engine's own concurrent-transfer capacity, below, is like the teller window itself -- how many transactions the branch can physically process at the same moment, regardless of whose account any of them belong to. A QP well within its own credit limit can still be made to wait if every teller window is already busy serving someone else.

**This engine's own concurrent-transfer capacity -- a real resource, with no standard describing it.** However many transfers this engine's hardware can actually execute at once is a fixed, implementation-specific capacity, shared across every QP that calls into it -- the same shape of provisioning question as how many outstanding transactions a memory controller or a PCIe root port can track at once. [In-Flight Transfer State](/dma/in-flight-transfer-state) is what one occupied slot in that capacity looks like; this chapter is about the size of the pool those slots come from, and what happens when every slot is already spoken for. [Single-QP RX Stalls](/rx/single-qp-rx-stalls) already named the symptom directly -- "a DMA engine already occupied placing something else" -- without describing the resource behind it. [Multi-QP Burst Arbitration](/dma/multi-qp-burst-arbitration), immediately next, is what a QP's own request actually experiences when it finds that pool full.

> [!CAUTION] Gotcha
> Don't reach for QP Context's outstanding-read/atomic ceiling to explain a stalled DMA. That ceiling only ever limits one QP's own read/atomic pipeline depth against its own peer's stated capacity -- it says nothing about whether the shared engine executing an ordinary WRITE's scatter, or a SEND's gather, has a free slot to run it in right now.

## Interface reference

| Question | Answer |
|---|---|
| **Does a QP's own requests execute in order** | yes -- IBTA-guaranteed for RC, cumulative completion semantics apply |
| **Does a completion guarantee memory-hierarchy visibility** | no -- only FLUSH (IBTA Memory Placement Extensions) makes that guarantee explicitly |
| **Does this engine wait for a prior Read before a later Send/Write by default** | no, unless the request carries the fence flag ([The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor)) |
| **What bounds one QP's own outstanding reads/atomics** | [QP Context](/qp/qp-context)'s requester-/responder-side ceiling pair -- not this chapter's resource |
| **What bounds how many transfers this engine runs at once, across all QPs** | an implementation-specific concurrent-transfer capacity -- no standard defines it |

## References

RC's in-order completion semantics come from the IBTA specification {{< cite "ibta-vol1-r121" >}}, and FLUSH from its Memory Placement Extensions. Soft-RoCE's requester and responder show the fence rule and FLUSH's two placement types; the engine's concurrent-transfer capacity has no standard or published source.

{{< references >}}
