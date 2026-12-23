---
title: "Single-QP RX Stalls"
weight: 5
date: 2026-09-09
publishDate: 2026-09-09
draft: false
description: "An arriving packet can pass every check this part has covered and still not be processable -- not because anything is wrong with it, but because a resource it needs isn't there yet. This chapter is what that does to one Queue Pair's receive path, and what measured adapters show it can do to others."
prev: /rx/multi-packet-reassembly
next: /rx/multi-qp-rx-arbitration
metaDescription: "When a valid RDMA packet cannot be processed yet because a resource it needs is missing: what that does to one QP's receive path, and not to others."
seoTitle: "Single-QP RX Stalls"
---

## Overview

A packet reaching this part's later stages has already cleared parsing and the sequence-number gate -- there is nothing wrong with the packet itself. It can still stall, because processing it to completion depends on a resource that is not available at that instant: a Receive Queue with nothing posted to it, or a DMA engine already occupied placing something else. Neither condition is a fault the way a permission violation or a bad sequence number is; both are a real operation waiting on a finite resource, and this chapter is what that waiting actually does to the one Queue Pair it happens to.

## Locator

![The master RNIC block diagram with RX Parser / Reassembly and RX PSN Check both highlighted -- this chapter covers what stalls one QP's path through either stage, before the harder multi-QP question next chapter takes up.](/images/rx/05-single-qp-rx-stalls-locator.svg)

[Multi-Packet Reassembly](/rx/multi-packet-reassembly) covered what a QP's receive path needs to track across packets when everything goes right. This chapter is what happens when a packet is fully valid, correctly sequenced, and still cannot finish being processed -- for exactly one Queue Pair, in isolation.

## Block diagram

![Two independent stall conditions feeding one Queue Pair's receive path: an empty Receive Queue triggering an RNR condition with a suggested retry delay signaled back to the sender, and a DMA engine already occupied placing a different operation's payload, both shown terminating at this QP's own progress, contained by design -- with a dashed arrow to a second QP's receive path marking what Kong et al. measured on ConnectX-5 and ConnectX-6, where one QP's RNR errors cut a victim QP from 97 to 0.018 Gbps.](/images/rx/05-single-qp-rx-stalls-block.svg)

## Deep walkthrough

**The Receive Queue is empty -- a resource-not-ready condition, not a fault.** [The Operation Catalog](/overview/operation-catalog) already named this condition without opening it: any operation that consumes a Receive Request -- every SEND-family variant, and the RDMA WRITE ...WITH_IMMEDIATE variants, which consume one too despite WRITE otherwise being one-sided -- can arrive at a Queue Pair whose Receive Queue has nothing posted, because [The Receive Queue Descriptor and Ring](/rx/the-receive-queue-descriptor-and-ring) already established that a Receive Queue entry cannot be manufactured on demand -- it has to have been provisioned in advance. The architecturally correct response is not to drop the packet as if it were malformed, and not to force an error the way a permission violation does -- it is a signal back to the sender that the resource this operation needs is not currently available, carrying a suggested interval before the sender should try again. This is a structural hazard, not a correctness failure: nothing about the packet or the sequence is wrong, only the timing of when a receive buffer happened to be posted relative to when it was needed. On an RC QP that signal is an RNR NAK {{< cite "ibta-vol1-r121" >}}; Soft-RoCE sends one carrying the QP's configured minimum RNR delay, and on UD or UC, which have no acknowledgments, it simply drops the message {{< cite "linux-rxe-rnr-nak" >}}. The wait isn't unbounded either. The sender retries up to its QP's RNR retry count, where 7 means forever; any other count runs out, and the request completes with an RNR-retry-exceeded error that takes the sender's QP to ERROR {{< cite "linux-rxe-rnr-retry" >}}. Software sharing a receive queue across QPs can ask for warning before it runs dry: an SRQ can be armed with a low-watermark limit that raises an asynchronous event {{< cite "rdmacore-srq-limit" >}}.

**Backpressure from the placement stage -- a different resource, the same shape of wait.** A packet that clears every check this part runs still has to have its payload actually placed in host memory, a handoff [PSN Check and Out-of-Order Arrival](/rx/psn-check-and-out-of-order-arrival) already named without exploring further. That placement stage has finite internal capacity -- it cannot place an unbounded number of concurrent operations' payloads at once, the same scarce-resource shape [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) already established for the transmit side's own finite internal queue slots. No source this book found measures this specific condition on real hardware -- this chapter states the structural argument by direct analogy rather than inventing a number to match it: a placement stage built from finite silicon cannot serve an unbounded number of concurrent requests, and a Queue Pair whose operation arrives while that capacity is already spoken for has to wait its turn.

**What waiting should do to this one Queue Pair, and what it measurably does to others.** By design, neither condition above touches state belonging to a different Queue Pair. A Receive-Queue-empty condition should delay exactly the operation that triggered it, on exactly the QP whose Receive Queue was found empty; a placement-stage backpressure condition should delay exactly the packet that found the stage occupied. Neither reaches into [Multi-Packet Reassembly](/rx/multi-packet-reassembly)'s state for a different QP, and while the sender's retries last, neither needs the QP torn down. Measured hardware doesn't always keep that promise. Kong et al. ran a victim saturating the link with 64 KB WRITEs on one QP beside an attacker with a single 4 KB SEND in flight. On NVIDIA ConnectX-5 and ConnectX-6, the victim held 93.53 Gbps against 97.07 alone while the attacker's receiver posted buffers, and fell to 0.018 Gbps once it posted none: handling the RNR errors stalled the adapter's processing units, to the point it couldn't process ACKs, and the stall hit traffic in either direction. On Intel's E810 the victim's connections were terminated instead; Chelsio's iWARP T62100 showed no such effect {{< cite "husky-nsdi23" "p. 7" >}}. SR-IOV contained the RC case to its own virtual function but not the UD and UC cases {{< cite "husky-nsdi23" "p. 10–11" >}}, which NVIDIA attributed to those transports' RNR handling going through firmware rather than RC's dedicated procedure, and planned firmware fixes for {{< cite "husky-nsdi23" "p. 19" >}}. [SR-IOV: One Adapter, Many Functions](/pcie/sr-iov-one-adapter-many-functions) covers what a virtual function does and does not isolate. Containment is the design intent; whether a given adapter delivers it is a measurement.

**Where this chapter stops.** An RNR storm stalling a neighbour is a failure of containment. A different question is whether many QPs' packets, each individually well-formed and none of them stalled, degrade each other's *throughput* simply by competing for the same finite parsing and placement hardware, the way [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) found on the transmit side. That is [Multi-QP RX Arbitration](/rx/multi-qp-rx-arbitration)'s subject next.

> [!TIP] Why
> Signaling a resource-not-ready condition back to the sender, rather than silently dropping the packet or forcing an immediate hard failure, is what lets a transient timing mismatch -- a Receive Queue not yet topped up, a placement stage momentarily busy -- resolve itself without tearing down a connection that has done nothing wrong, provided buffers appear before the sender's RNR retries run out. The cost of that design is entirely on the sender's side: it has to be prepared to retry, and has to wait out whatever interval the receiver suggests rather than assuming every rejection means something is broken. The alternative -- building enough Receive Queue and placement capacity that this condition could never occur -- would mean provisioning for a peak load every real deployment pays for continuously, on every Queue Pair, to avoid a condition that a bounded retry already handles correctly at a fraction of the cost.

[Multi-QP RX Arbitration](/rx/multi-qp-rx-arbitration) is next: what happens when many Queue Pairs' packets, none of them individually stalled, still compete for the same shared parsing and placement hardware.

## References

The InfiniBand specification defines the Receive-Not-Ready condition and its retry delay; its text is available only to IBTA members. The RNR NAK, the retry count and the SRQ watermark are cited to the kernel's software RoCEv2 engine and the verbs documentation. Kong et al.'s Husky study is the source for what RNR handling does to other QPs on real adapters. No standard governs a placement stage's internal capacity, and no source this book found measures it.

{{< references >}}
