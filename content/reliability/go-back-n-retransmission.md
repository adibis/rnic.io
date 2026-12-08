---
title: "Go-Back-N Retransmission"
weight: 6
date: 2026-09-09
publishDate: 2026-09-09
draft: false
description: "When a retry fires, hardware doesn't need to know exactly which packet was lost -- only where to resume from. That's cheaper to build than it sounds, and the price is wasted bandwidth on packets that technically already arrived."
prev: /reliability/the-retry-and-rnr-timeout-state-machines
next: /reliability/multi-qp-retry-arbitration
metaDescription: "How RoCEv2 retransmits: go-back-N from the PSN a NAK or timeout points to, cheap to build at the cost of resending packets that already arrived."
seoTitle: "Go-Back-N Retransmission in RoCEv2"
---

## Overview

[RX Packet Parse](/rx/rx-packet-parse) and [PSN Check and Out-of-Order Arrival](/rx/psn-check-and-out-of-order-arrival) already covered the responder's half of this exchange: a gap in arriving sequence numbers is rejected outright, not buffered, with a signal naming the sequence number the responder is actually waiting for. This chapter picks up from the requester's side of that same event -- what happens once a NAK naming a resume point arrives, or once a timer expires with nothing having arrived at all.

## Locator

![The master RNIC block diagram with the Replay Buffer and TX Packet Build both highlighted -- retransmission reads from the first and rebuilds through the second, without either block doing anything a normal send didn't already do.](/images/reliability/06-go-back-n-retransmission-locator.svg)

[The Retry and RNR Timeout State Machines](/reliability/the-retry-and-rnr-timeout-state-machines) named the two conditions that trigger a retry. This chapter covers what a retry -- specifically, the ordinary timeout branch's retry -- actually resends.

## Block diagram

![A requester's outstanding window with PSNs N through N+k in flight, one NAK arriving naming PSN N+2 as the resume point, and every packet from N+2 forward -- including N+3 through N+k, which may have already arrived correctly -- being rebuilt and resent, with the already-acknowledged PSNs before N+2 left untouched.](/images/reliability/06-go-back-n-retransmission-block.svg)

## Deep walkthrough

**What "go back N" actually means.** When the ordinary timeout branch fires, or when a NAK arrives naming a specific sequence number as the point the responder is waiting from, the requester's remedy is the same either way: resend every outstanding packet from that point forward, in order, not just the one packet that's suspected lost. If a NAK names PSN N+2 as the resume point, PSNs N+2 through whatever was most recently sent all get rebuilt and retransmitted -- including any of them that, unknown to the requester, actually arrived correctly the first time and are only being resent because something before them didn't. The resume point can fall inside a message. Soft-RoCE's retry rewinds to the oldest unacknowledged WQE and, for that first WQE, skips a SEND's or WRITE's packets the responder already acknowledged, so the resend starts at the named PSN rather than at the message's first packet {{< cite "linux-rxe-retry-partial" >}}.

**Why hardware doesn't need to know exactly what was lost.** [PSN Check and Out-of-Order Arrival](/rx/psn-check-and-out-of-order-arrival) already established that, under the specification's rule, Reliable Connection's responder rejects an out-of-order arrival rather than buffering it {{< cite "ibta-vol1-r121" "§9.7.5.1.5" >}} -- which means the requester never receives a fine-grained picture of exactly which packets among a range did and didn't make it, only a single resume point. Go-back-N is the retransmission strategy that fits the information actually available: it doesn't ask the requester to reconstruct a precise loss pattern it was never told, only to trust the resume point named and resend everything after it.

> [!NOTE] Concept
> A requester rebuilding from the Replay Buffer's held state doesn't need per-packet delivery confirmation to decide what to resend -- it needs only the one PSN the responder named.

**What gets rebuilt, not what gets re-decided.** Retransmission is not a new decision about what to send -- every field a resent packet carries was already determined the first time it was sent, and [The Replay Buffer](/reliability/the-replay-buffer) held exactly what's needed to reproduce it: the header fields, and a reference back to the original Work Queue Element's source data. Rebuilding a retransmitted packet reuses [TX Packet Build](/tx/tx-packet-build)'s own mechanism -- the same header-assembly stage, working from held state instead of a freshly-fetched WQE, not a separate retransmission-specific datapath duplicating what that stage already does.

Here is the NAK-triggered case end to end: one packet lost in the middle of a four-packet WRITE, and everything after it sent twice.

{{< flow "go-back-n" >}}

**The pure-timeout case, without a NAK.** Not every retry is triggered by an explicit rejection. A timer can expire with nothing having arrived at all -- no acknowledgment, and no NAK either, because the packet or every subsequent acknowledgment was lost outright rather than rejected. The requester's resume point in this case is the oldest PSN it hasn't seen acknowledged -- it doesn't need the responder to tell it where to resume, because it already knows the oldest thing it's still waiting to hear about. Soft-RoCE rewinds to exactly that point, the last PSN its completer confirmed {{< cite "linux-rxe-req-retry" >}}. The retransmission itself proceeds identically either way, from the oldest unconfirmed PSN forward, whether that resume point came from an explicit NAK or from the requester's own bookkeeping.

The timeout case at its smallest: the data lands, the ACK is lost, and the responder's duplicate check makes the resend harmless.

{{< flow "ack-timeout" >}}


**Two cases the requester's own packets don't cover.** Everything above describes a requester rebuilding *its own outstanding sent requests* -- SEND, WRITE, and the READ and ATOMIC request packets themselves. A lost `RDMA_READ_RESPONSE` packet is different: that data is generated by the *responder*, and the requester never held a copy of it. The requester recovers it by asking again. Soft-RoCE resends the READ request for only the part not yet received, advancing the remote address by the full MTUs already delivered {{< cite "linux-rxe-retry-partial" >}}, and the responder executes the duplicate READ again from its PSN {{< cite "ibta-vol1-r121" "§9.7.5.1.4" >}}. The second case is a duplicate ATOMIC: re-running a WRITE is harmless, but re-running `COMPARE_SWAP` or `FETCH_ADD` is not. The specification has the responder keep each ATOMIC's original result and return it for a duplicate whose PSN it saved, dropping one it didn't {{< cite "ibta-vol1-r121" "§9.7.5.1.4" >}}; Soft-RoCE looks the duplicate up in its responder resources and replays the saved reply, or drops the request when no resource matches {{< cite "linux-rxe-duplicate" >}}. [Response Generation](/tx/response-generation) walks the responder's side of both.

**What happens next.** A single QP's retransmission is a self-contained event once it's triggered. What happens when several QPs need retransmission service from the same shared TX pipeline at the same time -- whether a retransmission gets any different priority than fresh traffic competing for the same resource -- is [Multi-QP Retry Arbitration](/reliability/multi-qp-retry-arbitration)'s subject next.

> [!TIP] Why
> Resending a whole range, including packets that may have already arrived correctly, trades measurable waste -- link bandwidth spent on data the peer already has -- for a much simpler requester and responder. The alternative, selective repeat, needs the responder to report exactly which packets it has and the requester to resend only the gaps, with state to track partial delivery within the window. SRNIC built it and measured the difference: above 1% loss, a ConnectX-6's goodput fell to 25 Gbps while its MAC counters showed about 97 Gbps on the wire, the gap SRNIC attributes to go-back-N retransmission, and SRNIC's selective repeat kept goodput higher {{< cite "srnic-nsdi23" "p. 12" >}}. SRNIC paid for that with header extensions and a software path for out-of-order packets. Go-back-N pays in bandwidth when loss happens; selective repeat pays in state and protocol changes all the time. The specification chose the first for a fabric expected to be nearly lossless.

## References

The cumulative acknowledgment, the sequence-error NAK and the duplicate rules are the InfiniBand specification's; its text is available only to IBTA members. The kernel's software RoCEv2 engine shows the rewind, the mid-message resume and the duplicate handling. SRNIC's paper is the source for go-back-N's measured cost under loss.

{{< references >}}
