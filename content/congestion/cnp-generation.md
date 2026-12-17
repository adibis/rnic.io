---
title: "CNP Generation"
weight: 5
date: 2026-09-12
publishDate: 2026-09-12
draft: false
description: "Every other chapter in this Part is about the sender's own state. This one is the exception -- the receive-side mechanism that has to exist for any of that state to ever change at all, built around a real, standard-defined packet the sender never builds and the receiver never asked to send."
prev: /congestion/enabling-congestion-control
next: /congestion/the-rate-control-state-machine
metaDescription: "How a RoCEv2 receiver turns ECN-marked packets into Congestion Notification Packets: the per-flow CNP rate limit and the CNP's wire format."
seoTitle: "CNP Generation in RoCEv2"
---

## Overview

Nothing this Part has covered so far explains what actually triggers a rate cut. [Rate-Limiter Context](/congestion/rate-limiter-context) named the reaction factor that responds to a Congestion Notification Packet; this chapter is where that packet actually comes from. It's the one mechanism in this Part that runs on the *receive* side of a connection, triggered by something the RX pipeline sees, not anything the sending QP does.

## Locator

![The master RNIC block diagram with CNP Generation highlighted, fed by a short arrow from RX Parser / Reassembly labeled "ECN mark seen" -- every other block dimmed.](/images/congestion/05-cnp-generation-locator.svg)

Every other chapter in this Part is scoped to the sending side of a connection. This block is different: it sits on the receiving side, and what it produces travels back out to the peer that caused it.

## Block diagram

![An ECN-marked packet arriving triggers a per-flow check: has a CNP already been sent for this flow in the last N microseconds? If no, build and send a CNP immediately, then arm a per-flow timer of N microseconds. If yes, remember the mark: when the window closes, one CNP answers every marked packet that arrived within it. The CNP itself is a real BTH-framed packet -- opcode 0x81, DestQP set to the flow being throttled, PSN forced to 0 -- built and sent the same way any other packet leaves the adapter, just triggered from the receive side instead of a posted Work Request.](/images/congestion/05-cnp-generation-block.svg)

## Deep walkthrough

**What actually triggers this.** [RX Pipeline](/rx/) already covers parsing an arriving packet's IP header; this chapter picks up from there with one additional fact that pipeline didn't need to mention until now: that IP header can carry an ECN mark, stamped by a switch somewhere along the path under load, exactly as [RoCEv1 → RoCEv2](/overview/rocev1-to-rocev2) already established. Seeing that mark on an arriving packet is what starts everything in this chapter -- nothing else about the packet changes because of it; it's still parsed, still checked, still placed the way [RX Pipeline](/rx/) already describes.

**The rate-limited notification rule -- sourced directly, not this book's own design.** A NIC doesn't send a CNP for every single marked packet it sees; that would flood the reverse path under sustained congestion. The rule, quoted directly from the algorithm this book sources throughout this Part: "If a marked packet arrives for a flow, and no CNP has been sent for the flow in last N microseconds, a CNP is sent immediately. Then, at most one CNP packet every N microseconds for the flow, if any packet that arrives within that time window was marked" {{< cite "dcqcn-sigcomm15" "p. 4" >}}. The paper's deployment uses N = 50 µs {{< cite "dcqcn-sigcomm15" "p. 4" >}}. It is a tuned parameter, not a constant: NVIDIA's firmware interface carries it as a minimum time between CNPs {{< cite "linux-mlx5-np-params" >}}.

> [!NOTE] Concept
> CNP generation isn't "one packet, one notification." It's a per-flow, rate-limited alarm: the first mark after a quiet period fires immediately, and any marks that arrive before the window closes share one more CNP, sent when it does -- collapsing an arbitrarily bursty congestion signal down to a bounded rate of notifications.

Play it with two senders sharing one switch port toward a receiver: the mark, the CNP, and the rate cut on each sender. A ring collective is the opposite pattern: in [One All-Reduce, Four Hosts](/overview/one-all-reduce) every rank sends to exactly one neighbour, so on a single switch no output port has two senders aimed at it.

{{< flow "incast" >}}

**The packet itself is standard-defined, not this book's invention.** RoCEv2's own annex specifies a real CNP wire format, reproduced in Broadcom's white paper {{< cite "voloshin-broadcom23" "p. 3" >}}: a BTH with `Opcode` set to `0b10000001` (`0x81`), `DestQP` set to the flow being throttled, `PSN` forced to 0, `SE` and `M` forced to 0, and `P_KEY` copied from the marked packet's own BTH. A 16-byte reserved field and the ICRC follow the BTH; no other transport header does. The opcode's top three bits, `100`, are the CNP transport class, the same way `000` is RC and `011` is UD {{< cite "linux-ib-opcode-cnp" >}}. [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor)'s opcode table never lists this value, for the same reason [The CQE](/cq/the-cqe)'s completion-opcode vocabulary needed values no Work Request ever requests: nothing about posting a Work Request ever asks for a CNP to be sent. It's generated entirely by this mechanism, not requested by software.

> [!CAUTION] Gotcha
> `DestQP` isn't read out of some "source QP" field on the marked packet -- BTH carries no such field. [QP Context](/qp/qp-context) already established the actual mechanism: this receiving QP's own destination-QP context field already names its peer, fixed since INIT→RTR, and gets copied into the header of every packet this QP sends -- an ACK, and now a CNP, exactly the same way. Generating a CNP doesn't require parsing anything new out of the packet that triggered it; it reuses context this QP already has resident.

**A sent CNP still has to be scheduled, the same as any other outgoing packet.** Building a CNP doesn't put it on the wire by itself -- it consumes the same egress path [TX Packet Build](/tx/tx-packet-build) already covers, competing for the same resources any other outgoing packet does, just triggered from the receive side instead of a scheduled WQE. DCQCN's own documentation is explicit that this competition matters: CNPs should go out "with high priority, to avoid missing the CNP deadline, and to enable faster convergence" {{< cite "dcqcn-sigcomm15" "p. 5" >}} -- and NVIDIA's adapters give the CNP its own DSCP and 802.1p priority settings for exactly that purpose {{< cite "linux-mlx5-np-params" >}} -- language that names exactly the kind of priority-scheduling question [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) already covers for control-plane traffic generally. This chapter doesn't re-derive that scheduling story; a CNP needing to jump the queue ahead of ordinary WQE-sourced packets is this Part's own instance of a question that chapter already owns.

**Why generating CNPs promptly matters enough to be worth its own hardware budget, beyond scheduling priority.** A real, named implementation's own generation capability is a bounded, finite resource: ConnectX-3 Pro generates a CNP every 1-5 µs, enough for roughly 10-20 simultaneously congested flows at 40 Gbps, and ConnectX-4 over 200 {{< cite "dcqcn-sigcomm15" "p. 6" >}}. This isn't a hypothetical capacity question -- [Multi-Flow CNP Arbitration](/congestion/multi-flow-cnp-arbitration), later in this Part, covers what happens when more flows need a CNP at once than generation can keep up with.

> [!WARNING] Analogy
> This chapter is this Part's version of the "transform stage with no home in the usual ten-item checklist" gap [TX Packet Build](/tx/tx-packet-build), [RX Packet Parse](/rx/rx-packet-parse), and [CQE Generation](/cq/cqe-generation) each already filled for their own Parts -- a real, chapter-sized mechanism that doesn't map onto Context, Table, Caching, or any of the other recurring questions this book keeps asking.

**Where this connects.** The CNP this chapter builds travels back across the wire to the QP named in its `DestQP` field -- the *sender* whose traffic caused the congestion in the first place. What that sender's rate limiter actually does upon receiving it -- the rate cut, the reaction-factor update -- is [The Rate Control State Machine](/congestion/the-rate-control-state-machine), next. This chapter's own job ends the instant the CNP is handed off to the same egress path every other outgoing packet uses.

## Interface reference

| Field | Value | Source |
|---|---|---|
| **Opcode** | `0b10000001` (`0x81`) | IBTA Annex A17 (RoCEv2) |
| **DestQP** | this QP's own destination-QP context field, the same one every outgoing packet already uses | IBTA Annex A17 |
| **PSN** | forced to 0 | IBTA Annex A17 |
| **SE, M** | forced to 0 | IBTA Annex A17 |
| **P_KEY** | copied from the marked packet's own BTH | IBTA Annex A17 |
| **After the BTH** | 16 reserved bytes, then the ICRC; no other transport header | IBTA Annex A17 |
| **Generation window (`N`)** | 50 µs in DCQCN's deployment | DCQCN paper -- a firmware setting on NVIDIA adapters, not standardized |

## References

The CNP's wire format is the RoCEv2 annex's {{< cite "ibta-rocev2" >}}; this book read it as reproduced in Broadcom's white paper, not from the annex text. The notification rule, its window, the CNP priority rationale and the ConnectX generation rates are quoted from the DCQCN paper. The mlx5 firmware interface shows the window and the CNP's priority as settings, and the kernel's packet definitions show the CNP opcode class.

{{< references >}}
