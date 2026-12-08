---
title: "Replay Buffer Capacity and Backpressure"
weight: 8
date: 2026-09-09
publishDate: 2026-09-09
draft: false
description: "Every other cache in this book answers capacity pressure by evicting something. This one can't -- evicting an unacknowledged entry doesn't cost a future re-fetch, it costs correctness. This chapter is what governs capacity instead."
prev: /reliability/multi-qp-retry-arbitration
next: /reliability/mid-transaction-reliability-reset
metaDescription: "Why an RNIC cannot evict unacknowledged replay entries, and the backpressure it applies instead: a transmit gate that stalls a QP until ACKs return."
seoTitle: "Replay Buffer Capacity and Backpressure"
---

## Overview

A QP Cache entry evicted under pressure costs a future re-fetch from the QP Table, nothing more -- the evicted context was still valid, still correct, just no longer resident. A Key Cache entry evicted under pressure costs the same kind of re-fetch. Neither eviction loses anything a workload actually needed; both just move a cost from now to later. A Replay Buffer entry is like them only while host memory still holds what it was built from, and the one thing its capacity can't be traded against is that backing copy. So this resource answers its capacity question with admission control instead of a victim-selection policy.

> [!NOTE] Concept
> Evicting a QP Cache or Key Cache entry just defers a cost -- a future re-fetch. Replay state derived from a WQE is the same, while the WQE and its buffer stay in host memory. Releasing that backing copy before an acknowledgment confirms delivery destroys the requester's only record of data it may still need to resend. That's not a performance cost. It's a correctness violation.

## Locator

![The master RNIC block diagram with the Replay Buffer highlighted, captioned to distinguish this chapter's admission-control question from the eviction-policy question Eviction Policy and Key Cache Eviction Policy both answered for two other resources.](/images/reliability/08-replay-buffer-capacity-and-backpressure-locator.svg)

[Eviction Policy](/qp/eviction-policy) and [Key Cache Eviction Policy](/mr/key-cache-eviction-policy) both answered the same question for two other cached resources: which entry gets sacrificed when capacity runs out. This chapter is where that question breaks, and what replaces it.

## Block diagram

![A Send Queue about to transmit a new request, its outstanding packets compared against this QP's window: enough room admits the send and allocates an entry, insufficient room stalls the send at the TX pipeline rather than transmitting and risking an entry with nowhere to go, with no eviction path drawn anywhere in the diagram.](/images/reliability/08-replay-buffer-capacity-and-backpressure-block.svg)

{{< flow "replay-gate" >}}

## Deep walkthrough

**What eviction can and can't drop here.** [Eviction Policy](/qp/eviction-policy) works because a QP Cache entry has a backing copy in the QP Table, so evicting it only costs a later fetch. A replay entry built the way [The Replay Buffer](/reliability/the-replay-buffer) describes has a backing copy too: the WQE and its source buffer stay in host memory until the request completes, because the verbs contract forbids reusing them sooner {{< cite "rdmacore-post-send-reuse" >}}, and an inline send's data lives in the WQE itself. Header state derived from them can be dropped and rebuilt, at the cost of reading the WQE again -- which is all Soft-RoCE ever does on a retry {{< cite "linux-rxe-req-retry" >}}. What can't be dropped is the backing copy itself: a Send Queue slot can't be released before its request is acknowledged, and nothing on chip may be thrown away that host memory can't reproduce. A design that copied payloads on chip instead would have no backing copy, and for it eviction really would be off the table.

**What governs capacity instead: never let the problem occur.** If eviction under pressure isn't survivable, the only remaining answer is preventing pressure from exceeding capacity in the first place -- admission control rather than victim selection. A Queue Pair has to be prevented from having more unacknowledged, outstanding requests than its Replay Buffer allocation can actually hold, which means the constraint has to be enforced before a new request is transmitted, not discovered after the fact when there's nowhere left to put its replay state. This is a fundamentally different kind of gate than anything else in this book's caching chapters: not "evict something to make room," but "don't create the condition that would require it."

**Where this gate sits.** [The Replay Buffer](/reliability/the-replay-buffer) already named that outstanding-request count is naturally bounded by round-trip time and a Send Queue's own depth, but a Send Queue provisioned deeper than a specific QP's Replay Buffer allocation can afford would let software post more work than hardware can safely track for retransmission. The architecturally sound answer is a credit or windowing mechanism gating *transmission*, not posting -- a QP can have work queued and ready in its Send Queue while still being held back from actually going out, exactly the way [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) already covers stall conditions gating one QP's send path without touching any other QP. This chapter adds a new stall cause to that list: a QP that has reached its limit on outstanding packets stalls at the transmit gate until an acknowledgment retires an entry and frees room for the next one. Soft-RoCE has exactly this gate. Its requester sends nothing more than 128 PSNs past the oldest unacknowledged one {{< cite "linux-rxe-max-unacked" >}}; past that it marks the QP as waiting and stops, and an arriving acknowledgment clears the wait. A second limit caps how many of the QP's packets may be in flight in the local network stack at once {{< cite "linux-rxe-unacked-gate" >}}. This is a different resource than [QP Context](/qp/qp-context)'s outstanding-read/atomic ceilings, though the shape of the gate rhymes: that pair bounds a count of outstanding read/atomic *operations* specifically, sized independently of packet volume or path latency, while this gate bounds outstanding *bytes/packets* across every opcode type, sized by round-trip time per [Replay Buffer Caching](/reliability/replay-buffer-caching). A QP could exhaust one without touching the other -- ordinary WRITE traffic alone can fill a Replay Buffer allocation without a single read or atomic in flight. No public source confirms this is the exact mechanism a real implementation uses -- this book states it as the shape that's structurally required, not a documented fact.

**What this means for a workload that keeps hitting the limit.** A QP whose replay-buffer allocation is consistently the binding constraint isn't failing -- it's a QP whose peer's acknowledgments aren't returning fast enough to keep pace with how much new work the application wants outstanding at once, the same round-trip-time-driven pressure [Replay Buffer Caching](/reliability/replay-buffer-caching) already named as this resource's defining variable. The gate isn't a fault condition; it's ordinary flow control doing exactly what it's supposed to do, holding a fast sender back from outrunning what the reliability contract can actually promise to recover.

**What runs this check: a question this chapter can answer without a separate one.** Whether the admission check above is a simple fixed counter comparison or something a firmware-adjustable threshold tunes is architecturally a much smaller question than the eviction-engine question [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) and its [Hardware-Assisted TX Scheduling Engines](/tx/hardware-assisted-tx-scheduling-engines) and [Hardware-Assisted RX Dispatch Engines](/rx/hardware-assisted-rx-dispatch-engines) analogs asked of a real victim-selection policy. A counter-against-a-limit check has none of an eviction engine's complexity -- no candidates to rank, no policy to run, just a comparison gating a transmit decision. The likely shape is closer to fixed logic than a programmable engine -- in Soft-RoCE it is one comparison against a constant {{< cite "linux-rxe-unacked-gate" >}} -- precisely because there's no meaningful policy space to make programmable: the only real design choice is what the limit itself is set to, a provisioning decision, not a runtime policy one.

**What happens next.** This chapter closed the last open capacity question this part's two resources raise under ordinary operation. What happens when a QP carrying armed timers and outstanding Replay Buffer entries resets mid-transaction -- the one scenario this chapter and every other in this part have deliberately deferred -- is [Mid-Transaction Reliability Reset](/reliability/mid-transaction-reliability-reset)'s subject, closing this part.

> [!TIP] Why
> Backpressure trades throughput for bounded state in a way eviction never had to: a QP held back from transmitting new work loses send bandwidth for as long as the gate holds, where an evicted cache entry only ever cost a later re-fetch. Reliable Connection implementations pay it anyway, for two reasons. Whatever per-packet state a design does keep on chip has to fit, and with go-back-N, everything outstanding is what a single loss forces the requester to resend -- a window bounds the cost of recovery as well as the state. A design that let transmission outrun its window and then dropped state it couldn't rebuild would not be offering Reliable Connection's contract at all; it would be offering something weaker while still calling itself reliable.

## References

No IETF or IBTA standard governs replay provisioning or the gate on transmission. The window and its gate are cited to the kernel's software RoCEv2 engine, and the buffer-reuse contract that makes replay state rebuildable to the verbs documentation. What a commercial adapter's limit is, and how it is set, isn't published.

{{< references >}}
