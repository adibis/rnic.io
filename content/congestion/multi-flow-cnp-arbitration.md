---
title: "Multi-Flow CNP Arbitration"
weight: 8
date: 2026-09-12
publishDate: 2026-09-12
draft: false
description: "Every other multi-instance chapter in this book is about many QPs contending for one shared, serialized gate on the send side. This Part doesn't have one of those -- each QP's rate limiter runs entirely independent state. The real contention here is on the other side of the connection entirely, and it's a bounded, measured, real hardware number, not a hypothetical."
prev: /congestion/single-qp-rate-state-faults
next: /congestion/eviction-policy
metaDescription: "When many flows are marked at once, the contention is on the receiver's CNP generator, and its CNP rate is a bounded, measured hardware limit."
seoTitle: "Multi-Flow CNP Arbitration in an RNIC"
---

## Overview

[Multi-QP Error Arbitration](/qp/multi-qp-error-arbitration), [Event and Multi-CQ Arbitration](/cq/event-and-multi-cq-arbitration), and [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) each asked the same question of a different shared, serialized send-side resource. This chapter asks it too, and the honest answer is that this Part's per-QP state has nothing to arbitrate over, though updating it on each CNP is shared work -- what it has instead, clearly, is a bounded resource on the *receive* side, with a real, measured capacity this book can cite directly rather than reason toward.

## Locator

![The master RNIC block diagram with CNP Generation highlighted and every other block dimmed -- this chapter is about what happens when more flows need a CNP at once than that structure can generate.](/images/congestion/08-multi-flow-cnp-arbitration-locator.svg)

[Single-QP Rate-State Faults](/congestion/single-qp-rate-state-faults) covered one QP's own failure conditions. This chapter is about many flows needing the same structure at once -- not on the send side, where every other multi-instance chapter in this book has looked, but on the receive side, where [CNP Generation](/congestion/cnp-generation) actually lives.

## Block diagram

![Two shapes compared directly. The send side: each of several QPs' rate limiters runs entirely independent state -- current rate, target rate, alpha, timer, counter -- with no shared state between them, though every arriving CNP costs a context fetch and update. The receive side: many simultaneously congested flows all needing a CNP at once, funneling through one bounded CNP-generation capability -- a real, measured ceiling (10-20 flows on ConnectX-3 Pro at 40 Gbps, 200+ on ConnectX-4), not a hypothetical arbitration question.](/images/congestion/08-multi-flow-cnp-arbitration-block.svg)

## Deep walkthrough

**Why the send side's state needs no arbitration -- and where its cost still shows.** [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling), [Event and Multi-CQ Arbitration](/cq/event-and-multi-cq-arbitration), and [Multi-QP Error Arbitration](/qp/multi-qp-error-arbitration) all share the same shape: many QPs need the same single, serialized resource at overlapping moments, and something has to pick an order. A QP's rate-limiter state has no such chokepoint of its own: Broadcom's adapters, like DCQCN, control the rate of each flow, a QP in RoCE terms {{< cite "voloshin-broadcom23" "p. 6" >}}, and one QP's current rate, target rate and reaction factor never depend on another's. The work of updating that state is shared, though. Broadcom notes that deterministic ECN marking, which produces more CNPs, puts "a higher load on the NIC in processing the stream of CNPs and accessing the associated flow context" {{< cite "voloshin-broadcom23" "p. 6" >}} -- every arriving CNP is a fetch and an update the reaction point has to fit in.

> [!NOTE] Concept
> Independent per-QP state has nothing to arbitrate over; the engine that updates it still does. On the send side that contention is CNP processing load, which no source quantifies; on the receive side, below, it's CNP generation, which DCQCN does.

**Where the real contention actually is.** [CNP Generation](/congestion/cnp-generation) already named the fact this chapter builds on: generating a CNP is not free, and a real NIC's own capability to do it is bounded. ConnectX-3 Pro generates one CNP every 1-5 µs; at 40 Gbps a receiver takes in about 166 full-sized packets every 50 µs, so it can keep up with roughly 10 to 20 simultaneously congested flows. ConnectX-4 keeps up with over 200 {{< cite "dcqcn-sigcomm15" "p. 6" >}}. Both are real, measured figures from a named implementation, not this book's own estimate -- the same standard of evidence [QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) already used for their own working-set claims.

> [!TIP] Why
> This capacity being finite isn't a design flaw -- generating a CNP costs real work: parsing the marked packet, checking the per-flow notification window [CNP Generation](/congestion/cnp-generation) already covers, building and queuing a new outgoing packet. A NIC handling traffic at line rate has a bounded budget for that work, the same way [QP Caching](/qp/qp-caching)'s on-chip working set is bounded by scarce SRAM rather than an arbitrary design choice. What differs here is that this bound is measured and cited directly, not reasoned toward the way this book had to for QP context's own cache sizing.

**What happens when demand exceeds it -- genuinely open, and worth naming as such.** No source this book found describes what happens when more flows are simultaneously congested than one NIC's CNP-generation capability can service within the notification window [CNP Generation](/congestion/cnp-generation) already covers. Candidate outcomes are easy to imagine -- some flows' marks go unanswered until capacity frees up, generation falls back to a coarser or delayed schedule under load, or some flows are serviced preferentially over others -- but this is exactly the same honest position [Event and Multi-CQ Arbitration](/cq/event-and-multi-cq-arbitration) already took for its own two arbitration questions: this book doesn't have a citation pinning down which of these a real RNIC actually does.

> [!IMPORTANT] Food for Thought
> A large-scale incast -- the same scenario [CQ Overflow](/cq/cq-overflow) and [Multi-QP Error Arbitration](/qp/multi-qp-error-arbitration) both treat as the moment their own worst cases actually happen -- is also exactly the scenario most likely to congest many flows at once. If CNP-generation capacity is exhausted precisely when an incast is underway, what would that do to how quickly the flows involved actually converge on a fair rate, compared to a smaller-scale congestion event this bound never gets tested against?

**Where this connects.** This chapter closes the question [CNP Generation](/congestion/cnp-generation) opened but didn't answer: what happens at the boundary of that structure's own capacity. What happens to a QP's rate-limiter entry when it's evicted, rather than merely under-serviced, is [Eviction Policy](/congestion/eviction-policy), next.

## References

The ConnectX-3 Pro and ConnectX-4 CNP-generation figures are quoted from the DCQCN paper, and the per-QP flow and CNP-processing load from Broadcom's white paper. No standard or source this book found describes what happens when demand for CNP generation exceeds an implementation's capacity; this chapter states that gap rather than filling it.

{{< references >}}
