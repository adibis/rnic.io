---
title: "Single-QP Pipeline Stalls"
weight: 5
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "A large RDMA operation and a small, latency-sensitive one sharing the same TX pipeline sound like a scheduling question. A measured study says it's actually simpler and worse than that: the pipeline serves whatever is ready to send, in the order it became ready, and a fast RDMA write behind a slow one measurably collapses -- before any scheduling policy even gets a turn to decide otherwise."
prev: /tx/tx-packet-build
next: /tx/multi-qp-tx-scheduling
metaDescription: "Measured head-of-line blocking in an RNIC's TX pipeline: a small RDMA write stuck behind a large one, before any scheduling policy gets a say."
seoTitle: "RDMA TX Pipeline Stalls"
---

## Overview

A QP's WQE can be sitting on-chip, fully prefetched, and still not be ready to become a packet -- waiting on a resolved `rkey`, an SGE's permission check, or its own payload's DMA read to complete. A direct measurement of exactly this shape of problem exists, and it's worse than "this one QP waits a little longer": a real RNIC's finite internal queue slots mean one QP's large, slow-moving operation can measurably starve a different QP's small, otherwise-fast one, sharing the same physical pipeline resources, well before any scheduling policy has a chance to intervene.

## Locator

![The master RNIC block diagram with WQE Fetch / TX Scheduler and TX Packet Build both highlighted -- this chapter covers what stalls one QP's path through either stage, before the harder multi-QP question next chapter takes up.](/images/tx/05-single-qp-pipeline-stalls-locator.svg)

[TX Packet Build](/tx/tx-packet-build) named what a built packet needs and left open what happens when one of those inputs isn't ready. This chapter is that question, for one QP in isolation -- what actually stalls its send path, and whether that stall touches anything beyond the QP that caused it.

## Block diagram

![QP A's small latency-sensitive WQE and QP B's large elephant-flow WQE both feeding one narrow shared gate standing for the adapter's shared internal resources -- queues, processing units, caches -- QP B's large WQE occupies the gate while QP A's WQE stalls behind it, dashed and marked stalled, illustrating work-conserving head-of-line blocking, measured on shipped adapters to cost a stalled flow up to 90% of its throughput.](/images/tx/05-single-qp-pipeline-stalls-block.svg)

## Deep walkthrough

**The measured shape of the problem.** Zhang et al. measured performance isolation across flows sharing one adapter -- Mellanox ConnectX-3 Pro on InfiniBand, ConnectX-4 on RoCEv2 and a Chelsio T62100 on iWARP {{< cite "justitia-arxiv19" "p. 2" >}} -- with every flow issuing RDMA Writes over RC QPs. A throughput-sensitive flow sending batches of small messages "experiences a continuous falloff in performance with the increasing number of background bandwidth-sensitive flows", losing 90% of its throughput beside 16 flows streaming large messages {{< cite "justitia-arxiv19" "p. 3" >}}. That's one QP's traffic degrading another's while sharing nothing but the adapter underneath both. The magnitude belongs to their configuration, not to every adapter; what matters is that it's large enough to demand an answer, which is what the next two chapters are about.

**Why it happens -- three shared resources.** Zhang et al. don't claim a diagnosis; they suggest the anomalies "could stem from the limited number of queues inside the RNIC hardware, increasing head-of-line (HOL) blocking of small flows" {{< cite "justitia-arxiv19" "p. 3" >}}. Kong et al. later measured two more pathways on NVIDIA adapters. One is the adapter's processing units: complex operations such as atomics, and RDMA Reads, consume more of them than SENDs and WRITEs, so a victim colocated with a tenant issuing them intensively is "substantially penalized" through nothing but resource exhaustion {{< cite "husky-nsdi23" "p. 6" >}}. The other is the caches, where many objects touched with poor locality drive up a neighbour's misses, as [QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) covered {{< cite "husky-nsdi23" "p. 8" >}}. The common thread is a work-conserving pipeline: it processes whatever is ready rather than idling for a "more important" WQE, and an operation already occupying a finite internal resource isn't preempted by a smaller one arriving later. A QP doesn't need to be doing anything wrong for this to happen to it -- it only needs to share a pipeline with a QP that is doing something expensive.

**Where this is checked.** No vendor documents the internal stage where a stalled QP's WQE actually waits -- whether it's held at the fetch and scheduling stage, at packet build, or at an SGE's key resolution. The measurements locate the contention by resource rather than by stage: queue slots, processing units and caches. That's enough to say the stall is real on shipped hardware, and that the fix has to be a scheduling policy that decides whose work those resources serve.

**Isolation -- or the lack of it, measured rather than assumed.** [Single-QP Error Handling](/qp/single-qp-error-handling) established a genuine isolation guarantee for one QP's *fault* -- a QP in ERROR cannot touch a sibling QP's state. This chapter's finding is the opposite shape of result for ordinary, non-faulting traffic sharing a pipeline: nothing about a large but entirely legitimate operation on one QP is isolated from a different QP's throughput, because both are drawing on the same finite, shared pipeline resource by construction.

> [!CAUTION] Gotcha
> Don't carry [Queue Pair Management](/qp/)'s fault-isolation guarantee into a context it was never meant to cover. That guarantee is about state: a QP in ERROR can't corrupt a sibling's. It says nothing about time. Kong et al. found that on ConnectX-5 and ConnectX-6, one QP repeatedly hitting receiver-not-ready conditions stalled the receiving adapter's processing units outright, so an unrelated victim stalled too, even when its traffic ran in the opposite direction {{< cite "husky-nsdi23" "p. 7" >}}.

**A different kind of stall, worth keeping distinct from everything measured above.** Every stall this chapter has named so far is something that happens *to* a QP -- contention for a scarce, shared resource it didn't ask for and can't avoid by behaving well. A fenced Work Request stalls for a completely different reason: the QP's own software explicitly asked for this wait, holding one Work Request's issue until every earlier RDMA read and atomic operation posted to the *same* Send Queue has completed ([The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor) names the flag that requests it) {{< cite "rdmamojo-post-send" >}}. Nothing else is contending for anything here -- this QP would stall exactly the same way running completely alone on an otherwise idle adapter. The practical consequence lands the same way, though: because a Send Queue is consumed strictly in order, every Work Request queued behind a fenced one waits too, whether or not it has any dependency on what the fence is actually waiting for. A fence is only this Part's own instance of a more general shape, too -- a QP waiting on an event nothing else in the pipeline controls recurs elsewhere in this book under different names: an RNR or retry-timeout wait in [Reliability Engine](/reliability/), and rate-limiter gating in [Congestion Control Engine](/congestion/).

**What happens next.** Whether -- and how -- a real design can prevent one QP's legitimate traffic from stalling another's is exactly [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling)'s subject, next: the same measured anomaly this chapter names is the concrete motivating problem that chapter's scheduling policies exist to address.

> [!TIP] Why
> A work-conserving pipeline -- one that never idles while there's any ready work, regardless of whose work it is or how large -- maximizes aggregate throughput across every QP sharing the adapter, which is a reasonable design goal in isolation. The cost, measured in the findings above, is that "maximize aggregate throughput" and "protect any individual QP's throughput from its neighbors" are different goals that can actively conflict: the same work-conserving behavior that keeps the pipeline maximally busy is exactly what lets one large flow's WQEs monopolize a shared, finite resource at a small flow's direct expense. A design that instead reserved dedicated per-QP pipeline capacity would fix the isolation problem at the cost of the aggregate-throughput goal the work-conserving design optimized for -- capacity reserved for an idle QP is capacity nothing else can use in the meantime. Neither choice is free, and which one a real vendor's default behavior favors is exactly what the next chapter's scheduling-policy question is actually about.

[Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) is next: the policy question this chapter's measured collapse motivates.

## References

No standard governs how an adapter's transmit pipeline shares its resources among QPs. The sources are measurements of shipped adapters: Zhang et al.'s isolation study across InfiniBand, RoCEv2 and iWARP adapters, and Kong et al.'s study of NVIDIA adapters' processing units and caches.

{{< references >}}
