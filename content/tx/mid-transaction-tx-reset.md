---
title: "Mid-Transaction TX Reset"
weight: 8
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Mid-Transaction QP Reset closed Queue Pair Management asking what happens to a DMA write already mid-burst when RESET lands. This chapter asks the TX-pipeline-specific version of the same question -- and unlike that chapter, it has a named, shipped RNIC on record as simply unable to answer it in hardware at all."
prev: /tx/hardware-assisted-tx-scheduling-engines
next: /tx/response-generation
metaDescription: "What happens to a WQE caught mid-build in an RNIC's transmit pipeline when its QP is reset, and a shipped NIC on record as unable to handle it in hardware."
seoTitle: "Resetting the TX Pipeline Mid-Transaction"
---

## Overview

RESET is legal from any state, including RTS with a WQE actively occupying one of this part's own pipeline stages. What has to become of that WQE -- does the build it's partway through complete, get aborted, or land in some undefined state -- is exactly the kind of question [Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) already flagged as underdocumented for the QP's other in-flight state. This chapter isn't limited to that same reasoned-analysis-only territory, though: engineers who worked on software support for a named, shipped RNIC are on record describing it as unable to do this cleanly in hardware at all.

## Locator

![The master RNIC block diagram with WQE Fetch / TX Scheduler and TX Packet Build both highlighted, and QP Table reachable via the reset arrow -- this chapter's reasoning reaches into every stage this part covered, at the instant RESET lands on one of them.](/images/tx/08-mid-transaction-tx-reset-locator.svg)

[Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) closed [Queue Pair Management](/qp/) on a resource torn down while something was still actively using it -- a replay-buffer entry, a partially-reassembled message, a DMA write mid-burst. This chapter closes [TX Pipeline](/tx/) on the same shape of question, asked specifically of everything this part just built: a WQE mid-fetch, mid-prefetch-buffer-residency, mid-build, or mid-schedule, at the exact instant its owning QP's state machine takes a RESET transition.

## Block diagram

![A single QP's WQE at four possible TX pipeline positions when RESET lands -- ring-resident, prefetch-buffer-resident, mid-build in TX Packet Build, or waiting at the TX Scheduler gate. The ring-resident position carries a citation: HiSilicon's HiP08 hardware cannot flush queued WQEs in error state, so its driver re-issues the ERROR transition with each queue's end; the other three are open questions for silicon, though the kernel's software RoCEv2 engine answers all four](/images/tx/08-mid-transaction-tx-reset-block.svg)

## Deep walkthrough

**What actually exists to reconcile, specific to this part.** By the time RESET can land on a QP with traffic in flight, this part has established at least four places a WQE might be sitting: still in the ring, untouched ([The Send Queue Ring](/tx/the-send-queue-ring)); resident in the on-chip prefetch buffer, read ahead of need but not yet processed ([WQE Prefetch](/tx/wqe-prefetch)); partway through header assembly ([TX Packet Build](/tx/tx-packet-build)); or queued at the scheduling gate, fetched and ready but waiting its turn behind other QPs' traffic ([Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling)). RESET's job is to leave none of these positions holding state that corrupts whatever gets built or scheduled next. No hardware vendor documents how its silicon does that for each of the four. The kernel's software RoCEv2 engine shows one complete answer. On the way into ERROR, every WQE still in the send queue is completed with a flush-error status, in order -- and if the completion queue fills, the rest are still consumed, just without completions {{< cite "linux-rxe-flush-sq" >}}. On RESET it stops the QP's send and receive tasks before touching anything, so nothing is mid-build; drains its packet queues; resets both rings; and clears the in-progress opcode, retry and acknowledgment state {{< cite "linux-rxe-qp-reset" >}}. It has no prefetch buffer or scheduling queue of its own, so stopping the task covers both.

**A shipped adapter that can't flush on its own.** The HiSilicon driver says plainly, in a comment that still stands in the kernel, that "Hip08 hardware cannot flush the WQEs in SQ/RQ if the QP state gets into errored mode" {{< cite "linux-hns-flush-cqe" >}}. The workaround is the driver's. Whenever software touches an errored QP -- ringing its send doorbell {{< cite "linux-hns-flush-triggers" >}}, posting a receive, or polling an error completion -- the driver queues a deferred job that moves the QP to ERROR again, this time telling the hardware the current producer index of each queue, so it knows how far to flush {{< cite "linux-hns-flushed-fields" >}}. It's deferred because the command that carries the QP state to the hardware can sleep, which isn't allowed in the paths that notice the error {{< cite "linux-hns-flush-cqe" >}}. That's one vendor's answer to what happens to outstanding TX-side work on an error: the hardware doesn't answer it alone, and software has to notice and finish the job afterward.

**A related dispute, about completions rather than WQEs.** The InfiniBand specification's section on destroying a QP, as Tom Talpey quoted it on the linux-rdma list, warns that "Destroying a QP does not guarantee that CQEs of that QP are deallocated from the CQ upon destruction", and calls it "good programming practice to modify the QP into the Error state and retrieve the relevant CQEs" first {{< cite "linux-rdma-qp-reset-thread" >}}. That's a recommendation for teardown, not a precondition on RESET-for-reuse. In the same thread Bob Pearson, working on Soft-RoCE, reported that the mlx5 driver goes further and removes a QP's entries from its completion queues when it's reset; Talpey answered that completion queues are routinely shared, that "Erasing entries from them is disastrous to the other QPs", and called the behavior a bug {{< cite "linux-rdma-qp-reset-thread" >}}. The driver still does it, for QPs owned by the kernel rather than by a user-space process, and resets the QP's ring counters and doorbell records at the same time {{< cite "linux-mlx5-reset-cq-clean" >}}. The dispute belongs to [Completion Queue / Event Management](/cq/); it's named here because it's the closest any public source comes to a vendor's reset sequencing.

**Where this leaves the reader.** The software engine above answers all four positions, and HiP08 shows a shipped adapter that needs software's help with the flush that precedes them. For silicon in general, ring-resident, prefetch-buffer-resident, mid-build and scheduler-queued WQEs remain as underdocumented as [Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) found its own satellite structures; one vendor's admitted gap doesn't make the others' designs known.

> [!TIP] Why
> The HiP08 case above is more than a trivia item: it's evidence for which side of a genuine design tradeoff at least one real vendor landed on. Building hardware that can cleanly abort a WQE at any of this part's four pipeline positions, at any instant, is substantial silicon complexity -- every stage needs an abort path, not just a forward path, and that path has to be provably correct for a case (an error transition) that is by definition rare and hard to test exhaustively. Punting that complexity to software -- let the hardware simply stop being coherent about outstanding work on error, and have software notice and clean up on the next touch -- is cheaper to build and verify, at the cost of a window where outstanding state is inconsistent until software happens to look. HiP08's own documented history shows a vendor accepting that cost, at least for one hardware generation, rather than building the harder, fully-hardware-flushable alternative.

> [!IMPORTANT] Food for Thought
> HiP08 shows one vendor's engineering documentation admitting hardware can't flush outstanding work in error state, punting the problem to software instead. Did other vendors make the opposite trade and build a fully hardware-flushable pipeline? What would you actually check on real hardware to find out, given that drivers like mlx5 rely on the adapter to flush, without an assist like HiP08's?

Every chapter so far has followed a packet this QP's own software asked for. [Response Generation](/tx/response-generation) closes this part with the packets it never asked for: the acknowledgments and READ responses a responder owes.

## References

The InfiniBand specification defines the ERROR and RESET transitions, not how an adapter disposes of in-flight work; its text is available only to IBTA members, and its teardown recommendation is quoted here from the linux-rdma list. The rest is cited to the drivers: the kernel's software RoCEv2 engine, HiSilicon's flush workaround, and mlx5's reset cleanup.

{{< references >}}
