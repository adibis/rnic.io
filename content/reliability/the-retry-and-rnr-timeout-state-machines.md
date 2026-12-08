---
title: "The Retry and RNR Timeout State Machines"
weight: 5
date: 2026-09-09
publishDate: 2026-09-09
draft: false
description: "A lost packet and a full receive queue are not the same failure, and Reliable Connection doesn't treat them the same way -- two parallel timeout branches, counted independently, both capable of driving a Queue Pair to the same terminal state."
prev: /reliability/replay-buffer-caching
next: /reliability/go-back-n-retransmission
metaDescription: "Packet loss and Receiver Not Ready in RDMA: two timeout branches with separate retry counts, either of which can drive a QP to ERROR."
seoTitle: "RDMA Retry and RNR Timeout State Machines"
---

## Overview

Two different conditions can leave a requester without an acknowledgment for something it sent: the packet or its acknowledgment was lost somewhere between the two endpoints, or the packet arrived intact but the responder had nowhere to put it and rejected it instead of processing it. Reliable Connection does not fold these into one generic "didn't get acknowledged" state -- they run as two structurally separate state machines, each armed by a different trigger, each counted against its own independent budget, converging only at the very end on the same terminal outcome: a Queue Pair driven to ERROR once its budget for one of them runs out.

## Locator

![The master RNIC block diagram with the Retry Timer block highlighted -- the state machine this chapter covers is logic owned by that block, not a separate structure.](/images/reliability/05-the-retry-and-rnr-timeout-state-machines-locator.svg)

[Retry and Timeout State](/reliability/retry-and-timeout-state) named the live counters this chapter's state machines actually drive. This chapter is the machinery that reads them.

## Block diagram

{{< flow "retry-rnr" >}}

## Deep walkthrough

**The ordinary branch: armed, expired-or-rejected, retried, or disarmed.** A packet leaving the wire arms the timer [Retry and Timeout State](/reliability/retry-and-timeout-state) already introduced, set to fire after the configured ACK timeout duration if nothing acknowledges it first. A response arriving while requests are still outstanding pushes the deadline out again; once nothing is outstanding, the timer is left to lapse with nothing to retry {{< cite "linux-rxe-reset-retry-timer" >}}. Two distinct events drain the same counter here, not one: silent expiry with nothing having arrived at all, and an explicit PSN Sequence Error NAK arriving instead of an ACK -- IBTA-V1 groups both under one shared retry counter (a lost packet and a NAK that says "I saw a gap" are the same underlying condition from the requester's side, just discovered two different ways). Soft-RoCE shows both in code: a sequence-error NAK first acknowledges everything before its PSN and then enters the same retry path a timeout does {{< cite "linux-rxe-nak-seq" >}}, which spends one retry and, with none left, completes the request with a retry-exceeded error {{< cite "linux-rxe-retry-timeout" >}}. Either one triggers [Go-Back-N Retransmission](/reliability/go-back-n-retransmission), covered next in full, and decrements the same live retry count. This loop continues for as long as the live retry count stays above zero.

**The RNR branch: a different trigger, a different remedy, a separate budget.** A Receiver-Not-Ready condition isn't silence -- it's an explicit signal, a NAK carrying a backoff delay the responder itself is advertising, sent because the responder lacked a resource the arriving message needed to process it: an empty receive-side buffer for an incoming SEND, most concretely. This is not a lost-packet condition at all: the responder saw the packet, correctly identified that it had nowhere to place it, and said so. The requester's response differs from the ordinary branch in when it resends, not in what: it waits out the delay the NAK carries -- the responder's configured minimum RNR timer -- and then resends starting from the refused packet. The responder discarded everything after that packet as well, so anything the requester had sent behind it goes again too. Soft-RoCE arms its RNR timer with the NAK's delay instead of retrying at once {{< cite "linux-rxe-rnr-retry" >}}, and when it fires, requests the same rewind to the first unacknowledged PSN a timeout uses {{< cite "linux-rxe-rnr-timer" >}} {{< cite "linux-rxe-req-retry" >}}. The RNR-retry count decrements on each such attempt, counted separately from the ordinary retry count next to it.

Play the RNR branch with a single SEND against an empty Receive Queue:

{{< flow "rnr" >}}


> [!CAUTION] Gotcha
> The responder's own ceiling on outstanding incoming RDMA Read/Atomic requests ([QP Context](/qp/qp-context)'s responder-side outstanding-read/atomic ceiling) already fully committed when another one arrives is easy to mistake for an RNR trigger -- it isn't one. Per IBTA-V1's own fault-class table, exceeding that ceiling is classified as Invalid Request, not RNR NAK, which means it reaches the *direct* path below (Responder Class C, no retry counter ever consulted) rather than this branch. Only an actual resource shortfall -- most concretely, no receive buffer posted -- gets the RNR treatment.

**Why one shared counter would be the wrong design.** A QP whose peer's receive queue runs empty a few times under a bursty workload, and separately loses a few packets on a lossy path, is facing two unrelated problems. Charging both against one shared budget would let one condition's bad luck exhaust the tolerance for the other: a stretch of RNR conditions would leave less headroom for a packet lost in the same stretch, for no reason connected to the path's loss. Two counters keep a QP's tolerance for one failure mode independent of the other. Neither carries debt past progress, though: any positive response refills both ([Retry and Timeout State](/reliability/retry-and-timeout-state)).

> [!NOTE] Concept
> Two structurally separate state machines, each armed by a different trigger and counted against its own budget, converge on exactly one terminal outcome once *their own* counter is exhausted. Whichever counter reaches zero first -- the ordinary retry-count ceiling or the RNR-retry ceiling -- the QP is driven to the same terminal fault class. Neither of these two branches has its own distinct exit from the other. That's a narrower claim than "this is the only road to that fault class" -- it isn't; see the Gotcha below.

**The one door out, shared by both branches.** Both branches feed the same single exit: per [QP State Machine](/qp/qp-state-machine), the QP is driven to ERROR once its counter runs out. What ERROR actually does to a QP's other outstanding work from that point is [Single-QP Error Handling](/qp/single-qp-error-handling)'s subject, not re-derived here -- this chapter's job stops at naming that exhaustion is the trigger, not at re-explaining what firing that trigger does.

**Most NAK codes never reach this state machine at all.** IBTA-V1 draws a hard line between two families of remotely-detected fault, and this chapter's two branches only cover one of them {{< cite "ibta-vol1-r121" "§9.9.2.2" >}}: "Of the possible NAK codes, two (NAK-Sequence Error and NAK-RNR) indicate operations that should be retried automatically by the requester. The NAK codes other than NAK-Sequence Error and NAK-RNR indicate failures that must be reported to the requester's client immediately and cannot be retried." A Remote Access Error, a Remote Operational Error, or an Invalid Request (an unsupported opcode, a missing FIRST/LAST in a multi-packet message, a length error, or -- per the Gotcha above -- exceeding the negotiated outstanding RDMA Read/Atomic ceiling) never touches either retry counter above -- there's no waiting, no decrementing, no second attempt. The requester reports the failure to its client on the very first occurrence and the QP is driven to error immediately; Soft-RoCE completes the request with the matching error status as soon as such a NAK arrives {{< cite "linux-rxe-nak-fatal" >}}. [Single-QP Error Handling](/qp/single-qp-error-handling) already covers this second family under its own "access-violation error" and "invalid-request error" names; this chapter's retry/RNR machinery is not the mechanism behind either of them.

> [!CAUTION] Gotcha
> Don't read this chapter's two branches as the complete map of how a QP reaches its terminal fault state from a NAK or a timeout. They're the *retryable* half only. IBTA-V1's own requester fault-behavior classes name a separate, non-retryable half (Remote Access Error, Remote Operational Error, Invalid Request) that reaches the same kind of terminal outcome directly, with no retry counter ever consulted. Both halves can end a QP's normal operation; only one of them is this chapter's subject.

**What happens next.** This chapter named what triggers a retry and what happens when retries run out. It deliberately didn't cover what retransmission actually does to the packets themselves -- [Go-Back-N Retransmission](/reliability/go-back-n-retransmission) is that chapter, immediately next. Many QPs timing out at the same moment from one shared cause is a separate problem, taken up in [Multi-QP Retry Arbitration](/reliability/multi-qp-retry-arbitration).

> [!TIP] Why
> Treating loss and Receiver-Not-Ready as separate conditions, rather than collapsing both into one generic "retry" state, costs real complexity -- two counters instead of one, two trigger conditions to distinguish instead of one, two different remedies (resend at once versus resend after a delay the responder names) instead of a single uniform response. That cost buys something back: a receiver that's merely momentarily out of buffer space, a structural hazard rather than a fault, gets a remedy scoped to exactly that condition -- wait, then retry from the refused packet -- without spending down the same budget an actually lossy path would need. Collapsing the two would make an RNR-heavy but otherwise healthy connection look, from the connection's own bookkeeping, indistinguishable from one experiencing real packet loss, right up until it wasn't.

## References

The RNR NAK, the minimum RNR timer, the separate retry counts and the split between retryable and immediately reported NAKs are the InfiniBand specification's, read directly at §9.9.2.2 and the requester and responder fault-behaviour tables (Tables 56 to 58); its text is available only to IBTA members. The kernel's software RoCEv2 engine shows both branches and the direct path in code.

{{< references >}}
