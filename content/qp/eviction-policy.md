---
title: "Eviction Policy"
weight: 8
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "The QP Cache runs out of room the moment enough connections are active at once. Something has to leave to make space for the QP that just arrived, and which QP that is turns out to matter as much as the eviction itself."
prev: /qp/multi-qp-error-arbitration
next: /qp/hardware-assisted-eviction-engines
metaDescription: "Which Queue Pair an RNIC's QP Cache evicts when connections outnumber cache lines: LRU and its alternatives, and why the choice matters."
seoTitle: "QP Cache Eviction Policy"
---

## Overview

[QP Caching](/qp/qp-caching) established that the on-chip working set has a hard ceiling, confirmed real and measurable on shipped hardware, and that real deployments run past it. When a QP not currently in the cache needs servicing and every slot is occupied, something already resident has to leave first. This chapter is about what decides which one: the policy question, not yet the question of what hardware actually runs that policy, which is [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines)'s subject.

> [!WARNING] Analogy
> Which cached line survives eviction is a question every CPU cache has to answer too -- LRU, random, or a priority scheme are the same three shapes a QP Cache's eviction policy chooses between, just applied to QP contexts instead of cache lines.

## Locator

![The master RNIC block diagram with the QP Cache highlighted -- this chapter is about which cached QP context gets evicted when that cache is full.](/images/qp/08-eviction-policy-locator.svg)

## Block diagram

![The QP Cache full with QP N+1 needing a slot: the Eviction Policy decision box takes recency, priority, and error-state inputs to pick a victim, which is written back to the QP Table -- dirty for any QP that has processed even one packet since it was last cached -- and freed, with QP N+1 fetched into the now-free slot.](/images/qp/08-eviction-policy-block.svg)

## Deep walkthrough

**What a policy has to decide.** Every eviction is a bet: this QP, not any other currently-cached one, is the safest to push back out to the QP Table and re-fetch later if it's needed again. Getting that bet wrong doesn't corrupt anything — the evicted QP's context, written back first, is still correct in the backing table — but eviction is rarely free to execute: a QP has live, hardware-updated fields (the receive-side and send-side PSN counters) that diverge from its last-written backing-table copy the moment even a single packet is processed after caching, so the write-back this bet requires is the common case for any QP that has seen any traffic since being cached -- Mellanox's QP context cache copies updated fields, packet sequence numbers among them, back to host memory exactly when an entry is replaced {{< cite "us7152122" >}}, not a conditional "if dirty" branch skipped most of the time. That write-back cost, paid on the way out, sits alongside the PCIe round trip to refetch a context (per [QP Caching](/qp/qp-caching)) {{< cite "husky-nsdi23" "p. 4" >}} paid on the way in for whichever QP replaces it -- and paying both on exactly the QP least able to afford either is the failure mode worth designing against.

![LRU, priority-weighted, and error-weighted eviction shown side by side as three different questions asked of the same cache pressure -- recency alone, a software-assigned weight, or the reliability engine's own per-QP retry and RNR counters -- none free, none architecturally forced, a real design picking one based on workload.](/images/qp/06-eviction-policy-compare.svg)

**LRU (least-recently-used).** Evict whichever cached QP has gone longest without a packet touching it. Cheap to implement, and correct under the assumption this chapter can't actually guarantee: that recent activity predicts near-future activity. It holds well for QPs with sustained, bursty traffic and fails exactly where it matters most — a QP that's quiet for a moment but about to resume a large transfer looks identical, to a pure recency policy, to a QP that's simply done. LRU has no notion of *which* QP is expensive to have evicted, only which one happened to be touched least recently. It's also the baseline vendors actually file: Broadcom's patent on a connection-context cache names the least-recently-used line as the one to write back {{< cite "us7620057" >}}.

**Priority-weighted.** Let software (or a control plane above it) mark some QPs as eviction-resistant — a latency-sensitive connection gets weighted to survive cache pressure that would otherwise evict it on pure recency grounds. This fixes LRU's blind spot directly, at a real cost: it's now possible for a small number of high-priority QPs to pin enough of the working set that ordinary QPs thrash against each other for the remaining space, and someone has to own the weights — a policy decision pushed up to software or an operator, not resolved by the cache itself. Published designs take both forms. Broadcom gives latency-sensitive connection types low write-back priority, so their lines are the least likely to be overwritten {{< cite "us7620057" >}}; Intel's patent application goes further and partitions a QP cache's ways by a priority or SLA level that software assigns, giving the highest-priority contexts exclusive ways and the lowest none at all {{< cite "us20210359955" >}}; and Mellanox's original QP context cache flags entries in active use so they can't be replaced {{< cite "us7152122" >}}.

**Error-weighted.** Evict cached QPs already showing signs of trouble — elevated retry counts, RNR NAKs, anything the reliability engine ([Reliability Engine](/reliability/)) is already tracking per QP — preferentially, on the reasoning that a QP already degrading is one that's cheap to re-fetch relative to the disruption of evicting a healthy one. This is a defensible idea, and it comes with a real coupling cost: the caching subsystem now has to consume state from a completely different piece of hardware (the reliability engine's per-QP counters) to make an eviction decision, instead of reasoning purely from its own occupancy and access data. That cross-cutting dependency is exactly the kind of thing that makes a caching structure harder to verify and harder to reason about in isolation, even when the resulting policy behaves well. The nearest published design builds that dependency in on purpose: Intel's application chooses a context's cache class partly from whether the connection carries congestion information and how reliable it is {{< cite "us20210359955" >}}.

**Two real questions without a documented answer.** First: LRU's own definition -- "gone longest without a packet touching it" -- measures elapsed time since last touch, not whether a QP is actually idle. A QP with unacknowledged packets still sitting in the reliability engine's replay buffer, or a partially-reassembled inbound message, can still be LRU's victim if enough time has passed since its last packet. What happens to that in-flight state when its owning QP is evicted under ordinary cache pressure is the identical hazard [Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) treats as this part's entire closing chapter -- but that chapter's treatment is triggered by an explicit RESET, not by an eviction decision, and no vendor documents whether cache pressure alone can put a QP's in-flight state into the same jeopardy. The one published design that addresses it sidesteps the question rather than answering it: Mellanox's QP context cache flags entries that are, or may shortly be, in active use so the replacement logic can't pick them {{< cite "us7152122" >}} -- an exemption from LRU, not a rule for what happens to in-flight state when an active QP is evicted anyway. Second: recency metadata needs updating on every access, and [The QP Table](/qp/the-qp-table) already establishes that the TX Scheduler and the RX Parser independently consult the same QP Cache for the same QP context -- meaning two pipeline consumers can touch one cache line's recency bits at the same instant. Neither question is resolved here; both are real enough to name rather than leave for a reader to discover unassisted.

None of these three is a universally correct choice, and this book doesn't pick one for the reader. A real design's answer depends on workload assumptions — how skewed the traffic is across QPs, whether latency-sensitive and bulk traffic share one adapter, how much the operator is willing to expose as a tunable versus hard-code. What the next chapter asks is a different question entirely: whichever policy gets chosen, what actually runs it.

Which of these a particular shipping RNIC uses isn't documented: vendor cache-replacement policy doesn't appear in public programming guides. What vendors have patented is documented, and all three policies above appear in those filings. A patent shows a design was worked out, not that a given chip uses it, so the tradeoff analysis above remains this book's own reasoning -- grounded in the designs vendors have filed rather than invented from scratch.

> [!TIP] Why
> A pure-LRU cache is the simplest thing that could possibly work, and it's a reasonable default precisely because most real traffic is not adversarial — it's bursty and clustered, and recency really is a decent predictor most of the time. The case for spending real hardware complexity on priority- or error-weighting only holds once a workload actually has QPs whose importance or health diverges meaningfully from their recency — a mixed-tenant deployment with SLA-bound and best-effort traffic sharing one adapter, say. Building that complexity in when it isn't needed is pure cost with no payoff; leaving it out when it is needed means the one QP an operator most cares about is exactly as vulnerable to eviction as everything else competing for the same cache line. There's no policy that's free of that trade.

The next chapter asks whether the policy above runs as fixed hardware logic, a programmable engine, or a software-driven trap — a different question from which policy is correct.

## References

No standard governs QP-cache replacement. The sources are vendors' patents on connection-context caches, which describe the policies a designer actually chooses between.

{{< references >}}
