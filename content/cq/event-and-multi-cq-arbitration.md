---
title: "Event and Multi-CQ Arbitration"
weight: 6
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Multi-QP Error Arbitration named this Part as the place a real, documented storm scenario gets its general treatment: many QPs forced to ERROR by one shared fault, all needing to report at once through what is, at that instant, one serialized path. This chapter names that problem in full -- and its quieter, steady-state counterpart on the notification side -- without a citation pinning down which policy a real RNIC actually runs for either."
prev: /cq/cq-overflow
next: /cq/mid-transaction-cq-reset
metaDescription: "How an RNIC orders completion events when many CQs share one interrupt vector, and how flush CQEs interleave when many QPs fail at once."
seoTitle: "Event and Multi-CQ Arbitration in RDMA NICs"
---

## Overview

[Multi-QP Error Arbitration](/qp/multi-qp-error-arbitration) already established a real, documented scenario as fact: when a Completion Queue or Shared Receive Queue itself hits an error, every QP associated with it transitions to ERROR and fires a QP-fatal event simultaneously, not one at a time. That chapter named the shape of the problem this Part would have to answer -- many simultaneous producers, one serialized reporting structure -- without answering it. This chapter is where that shape gets named in full, alongside a related but distinct question: many Completion Queues, sharing one notification channel, competing for the same interrupt.

## Locator

![The master RNIC block diagram with both CQ Storage and Host: Event / Interrupt highlighted, every other block dimmed -- this chapter spans both the writing side and the notification side of arbitration.](/images/cq/06-event-and-multi-cq-arbitration-locator.svg)

Two different structures this Part has already covered both funnel into a shared resource under the right conditions. [CQE Generation](/cq/cqe-generation) is one serialized write path several QPs can converge on at once. [Creating a Completion Queue](/cq/creating-a-completion-queue)'s event channel and completion vector are one notification path several CQs can converge on too. This chapter covers what decides servicing order when either actually happens.

## Block diagram

![Two parallel arbitration questions. On the write side: three QPs forced into ERROR by one shared CQ or SRQ fault, all needing to flush through the same serialized CQE Generation path at once -- who goes first. On the notify side: three Completion Queues sharing one completion vector, whose events the adapter writes into one event queue -- which goes in first. Both funnel into the three candidate policy shapes from Multi-QP TX Scheduling: round-robin, weighted, and priority, with no public source confirming which a real RNIC actually runs for either question.](/images/cq/06-event-and-multi-cq-arbitration-block.svg)

## Deep walkthrough

**The write-side scenario, restated precisely from where it was left.** [Single-QP Error Handling](/qp/single-qp-error-handling) already named the trigger: a QP-fatal event caused by an error on a Completion Queue or Shared Receive Queue itself, rather than anything specific to one QP. When that happens, every QP associated with the faulted structure transitions to ERROR at the same instant, and [CQE Generation](/cq/cqe-generation) already established what each of those QPs then has to do: flush every remaining entry through as a CQE, in order, regardless of signal flags. The problem this chapter actually owns is what happens when *several* QPs need to do that at the same moment, through what is, at that instant, one shared, serialized write path. Something has to decide whose flush gets serviced first.

**The notify-side scenario -- a quieter version of the same shape.** [Creating a Completion Queue](/cq/creating-a-completion-queue) already named the mechanism: an optional completion vector steers which interrupt a given CQ's notifications land on, and a device with several vectors can spread CQs across them. A device only has so many, and an application can create far more CQs than that, so several CQs sharing one vector is the ordinary case, not a misconfiguration. [The Adapter as a PCIe Function](/pcie/the-adapter-as-a-pcie-function) shows where the vectors come from and what caps their number. What they share is more than an interrupt line. On NVIDIA's adapters the vector names an event queue, bound into the CQ's context at creation {{< cite "linux-mlx5-cq-eqn" >}}: when an armed CQ gets a completion, the adapter writes an event entry naming that CQ into the event queue, and the interrupt handler drains the queue in order, calling each named CQ's handler, up to a fixed budget per interrupt {{< cite "linux-mlx5-eq-comp-int" >}}. So two CQs reporting at nearly the same instant don't fight over one signal; they're serialized into one ring. The ordering decision that remains is the adapter's -- which CQ's event entry it writes first -- plus the host's budget, which decides how many events one interrupt services before the rest wait for the next.

> [!NOTE] Concept
> Both scenarios in this chapter reduce to the identical shape: several sources need one shared, serialized resource at overlapping moments, and something has to pick an order. One is about writing a CQE; the other is about raising a notification. Neither is a capacity problem the way [CQ Overflow](/cq/cq-overflow) is -- there's no missing room here, only a moment where two or more things want the same single-servicing-at-a-time gate simultaneously.

**The same candidate shapes, because it's the same underlying question.** [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) already worked through round-robin, weighted round-robin, and priority for a different shared gate -- whose WQE gets fetched next. Round-robin services every waiting QP flush or CQ event in a fixed rotation, fair and starvation-free but blind to whether one of them is more urgent than the rest. Weighted round-robin fixes that blindness at the cost of needing something to own the weights. Strict priority serves whichever QP or CQ matters most predictably fast, at the structural starvation risk [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) already named for the exact same tradeoff. This book doesn't have a citation pinning down which of these a real RNIC runs for either the write-side or the notify-side question here; the one ordering that is public is the host side's, first-in first-out through the event queue.

The walk below runs both gates: two armed CQs whose events reach one vector together, first under round-robin and then under strict priority, and then three QPs flushing through one CQE write path at once.

{{< flow "cq-arbitration" >}}

**Why a QP-fatal storm specifically raises the stakes on getting this right.** An ordinary moment of two QPs' signaled completions landing close together is unremarkable -- [The Completion Queue](/cq/the-completion-queue) already established that a shared CQ's ring is a strict FIFO regardless of which QP fed it, and nothing about ordinary traffic requires a policy decision beyond "whoever's write actually arrives first." A shared-fault storm is different in kind: potentially dozens or hundreds of QPs (per [Multi-QP Error Arbitration](/qp/multi-qp-error-arbitration)'s own framing) all becoming eligible to flush at the exact same instant, not spread out over time the way ordinary traffic naturally is. Whatever policy governs this gate matters most precisely when it's under the most simultaneous demand -- the same lesson [CQ Overflow](/cq/cq-overflow)'s provisioning rule already drew from the identical event.

**What happens next.** Once a CQE actually gets written and, if applicable, a notification actually gets raised, both this Part's earlier chapters and this one are done with it -- *Mid-Transaction CQ Reset*, the last chapter in this Part, is what happens to a Completion Queue itself while it's still in this kind of active use and something tries to tear it down underneath that activity.

## References

No standard governs which arbitration policy an RNIC runs for simultaneous CQE writes or CQ events. The event-queue path -- a completion vector naming an event queue, drained in order up to a per-interrupt budget -- is read from the mlx5 driver; the candidate policies reason from [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling).

{{< references >}}
