---
title: "The Replay Buffer"
weight: 2
date: 2026-09-09
publishDate: 2026-09-09
draft: false
description: "A reliable sender can't forget what it sent the instant it sends it -- only once something confirms the other side actually has it. This chapter is where that in-between state actually lives, and what it costs to hold it."
prev: /reliability/retry-and-timeout-state
next: /reliability/message-completion-and-the-msn
metaDescription: "The RNIC Replay Buffer: what a reliable sender holds for every unacknowledged packet so it can resend it, and what holding it costs."
seoTitle: "The RDMA Replay Buffer"
---

## Overview

A sender operating over an unreliable channel that still promises reliable delivery faces one unavoidable requirement: it cannot discard what it sent until something confirms the other side received it. An ordinary transmit path is free to release a buffer's contents the instant the bytes leave the wire -- once sent, a wire's own job is done. A Reliable Connection cannot make that assumption, because "sent" and "delivered" are not the same event, and the gap between them is exactly where loss happens. Something has to hold a retrievable record of every unacknowledged operation for as long as [Retry and Timeout State](/reliability/retry-and-timeout-state)'s timer says it might still need to be resent. That something is the Replay Buffer.

## Locator

![The master RNIC block diagram with the Replay Buffer highlighted -- the same visual family as the QP Table/Cache and MR Table/Key Cache pairs, and every other block dimmed.](/images/reliability/02-the-replay-buffer-locator.svg)

[Retry and Timeout State](/reliability/retry-and-timeout-state) named the live counters and the armed timer bit tracking whether a retransmission might be needed. This chapter covers what actually gets retransmitted when one is.

## Block diagram

![The Replay Buffer as entries keyed by QP and PSN, each holding the header fields needed to rebuild a packet plus a reference back to the original WQE's source buffer rather than a duplicate payload copy, with an ACK arriving to retire one entry and a timer expiry reading one back out for retransmission.](/images/reliability/02-the-replay-buffer-block.svg)

## Deep walkthrough

**What this structure is addressed by.** A Replay Buffer entry is found by the same two coordinates every per-packet structure in this book has used so far: which Queue Pair, and which packet sequence number within that Queue Pair's own send-side numbering. An acknowledgment arriving names a PSN; a timer expiring sends the requester back to the oldest PSN not yet acknowledged. Both operations resolve to the same addressing scheme, just triggered from opposite directions -- one retiring an entry, the other reading one back out.

**What actually has to be held, and what almost certainly doesn't.** The naive answer -- keep a full byte-for-byte copy of every unacknowledged packet's payload -- is not the only shape that satisfies the requirement, and probably not the cheapest one. [TX Packet Build](/tx/tx-packet-build) already established that an outgoing packet's payload is read out of host memory via the sending Work Queue Element's own scatter-gather list, resolved against that memory's registration the same way any send resolves it. Nothing about a retransmission requires that data to have moved anywhere else in the meantime -- the original source buffer is still registered, still valid, and (barring a software error this book isn't responsible for reasoning about) still holds the same bytes it held the first time. Both published designs this book can cite rebuild rather than copy. Soft-RoCE keeps no separate replay structure at all: a retry rewinds the requester to the first unacknowledged WQE in the Send Queue and to the PSN the completer last confirmed, and the packets are built again from those WQEs, reading the source buffers again {{< cite "linux-rxe-req-retry" >}}. SRNIC's model of a selective-repeat RNIC describes an Outstanding Request Table whose entries hold, per packet, only a PSN, an MSN to find the WQE, and an offset into its data -- 24 bytes each, 11.7 KB per QP at 500 entries, 114.4 MB for 10K QPs -- and SRNIC then removes even that by carrying the fields in packet headers {{< cite "srnic-nsdi23" "p. 6, p. 8" >}}. What a commercial adapter holds isn't published.

> [!CAUTION] Gotcha
> A Replay Buffer entry is easy to picture as a second copy of the packet's payload. The lighter design, and the one both published examples use, holds only what's needed to rebuild the packet deterministically: the header fields a retransmission has to reproduce exactly (opcode, destination information, the PSN being resent), plus a reference back to the original WQE's scatter-gather list -- not a second copy of everything it points to. A reference-based design avoids paying for the same bytes twice, once in host memory and again in a dedicated replay structure.

**What bounds how large this structure needs to be.** A Replay Buffer is not an open-ended structure sized against every packet a QP has ever sent -- only against packets currently outstanding and unacknowledged, a count that's naturally bounded by how deep a Queue Pair's own Send Queue can run ahead of its acknowledgments. A connection with a healthy, low-latency path to its peer keeps very little outstanding at once, because acknowledgments return almost as fast as requests go out; a connection with a long round-trip time or a peer that batches its acknowledgments can have substantially more outstanding simultaneously. This is not a fixed number this book can state as an architectural constant -- it's a function of round-trip time, acknowledgment behavior, and however many requests a given workload keeps in flight at once, and [Replay Buffer Capacity and Backpressure](/reliability/replay-buffer-capacity-and-backpressure) covers directly what happens when a real implementation's provisioned capacity is smaller than what a workload would otherwise want to keep outstanding.

**What retiring an entry actually requires.** An acknowledgment doesn't just need to name a PSN -- because Reliable Connection's acknowledgments are cumulative, one acknowledgment for a given PSN confirms every earlier outstanding PSN at the same time, not just the one it names. Retiring a Replay Buffer entry on acknowledgment is therefore not always a single-entry operation; it can be a range operation, freeing every entry from the previous confirmed point up through the newly acknowledged one. Soft-RoCE's completer does it one WQE at a time: while a response's PSN lies past the oldest WQE's last packet, that WQE completes and the next oldest is checked against the same response {{< cite "linux-rxe-comp-check-psn" >}}. [Retry and Timeout State](/reliability/retry-and-timeout-state)'s timer re-arming logic depends on this directly -- disarming and re-arming against the new oldest outstanding entry only makes sense once every entry the acknowledgment actually covers has already been retired.

**What happens next.** Everything above assumes this structure's contents are resident somewhere accessible when they're needed. Whether that's on-chip SRAM, a backing store, or some working-set split between the two -- and what a real deployment's traffic pattern does to that split -- is [Replay Buffer Caching](/reliability/replay-buffer-caching)'s subject next.

> [!TIP] Why
> Holding a reference back to the original source buffer instead of a duplicate payload copy is the cheaper design because the verbs contract already keeps the source data in place: an application may reuse a send's buffers only after the request has completed and its completion has been retrieved {{< cite "rdmacore-post-send-reuse" >}}, and on a Reliable Connection completion means acknowledged. A conventional network stack, which copies the data into the kernel and lets the application reuse its buffer at once, can't assume that. The one exception proves the rule: an inline send's buffer may be reused as soon as the post returns {{< cite "rdmacore-post-send-reuse" >}}, because the data was copied into the WQE itself, so a retransmission rebuilt from the WQE still has it. The cost of the reference design is a hard dependency on that contract: an application that deregisters or rewrites a buffer before its completion creates exactly the hazard [Mid-Transaction Deregistration](/mr/mid-transaction-deregistration) covers for the read side. A full-copy design would avoid the dependency, at the cost of holding every in-flight byte twice until it's acknowledged.

## References

The InfiniBand specification defines the cumulative acknowledgment the retirement logic depends on; its text is available only to IBTA members. No standard governs what a replay structure holds. The reference-based shape is cited to the kernel's software RoCEv2 engine and to SRNIC's paper, and the buffer-reuse contract to the verbs documentation.

{{< references >}}
