---
title: "Packing Small Transactions"
weight: 6
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "A shorter header makes a small store cheaper. Sharing the header makes it several times cheaper again. This is the part of a scale-up endpoint that decides which stores travel together, without making any of them wait."
prev: /scale-up/operations
next: /scale-up/connections-between-accelerators
homeSummary: "Sixteen stores in one packet, without making any of them wait."
metaDescription: "How a scale-up endpoint packs up to 16 loads and stores into one Ethernet packet: per-destination queues, a work-conserving scheduler and the header math."
seoTitle: "Packing Small Transactions in a Scale-Up Endpoint (SUE-T)"
---

## Overview

A scale-up endpoint receives memory transactions that are mostly a few hundred bytes or less and sends them over Ethernet, whose headers were sized for larger things. It closes the gap by sending several transactions in one packet. Two blocks do the work. The transmit queues hold commands sorted by where they are going, and the scheduler takes everything it can from one queue each time the port is free. No command is held back to make a fuller packet.

## Locator

![The scale-up endpoint's master block diagram with the transmit queues and the scheduler highlighted. They sit between the command interface and the reliability block on the transmit path.](/images/scale-up/06-packing-small-transactions-locator.svg)

## Block diagram

{{< flow "scale-up-packing" >}}

## Deep walkthrough

**Queues are sorted by destination and traffic class.** All the commands in a packet must be going to the same place, so commands that could share a packet should wait in the same queue. SUE-T assigns each command to a queue by its destination accelerator and its traffic class {{< cite "sue-t-v1" "§6" >}}. Each queue feeds one connection {{< cite "sue-t-v1" "§7.5.1" >}}.

There are at least two traffic classes, because requests and responses must not share one {{< cite "sue-t-v1" "§7.3" >}}. If they did, a response could be stuck behind requests that cannot drain until that response arrives. The queue count is the product. An endpoint with a dedicated queue for each of 1,024 peers in 2 classes needs 2,048 of them. SUE-T also allows fewer queues with space assigned on demand, and warns that such a design may block when small messages are spread over many destinations {{< cite "sue-t-v1" "§7.3" >}}.

**The scheduler never waits.** A queue is eligible when it holds work and flow control allows it to send {{< cite "sue-t-v1" "§7" >}}. When the scheduler picks a queue holding one command, it sends one command. When the queue holds several, it packs them. SUE-T requires this: the scheduler must be work conserving, and commands are not delayed for the sake of packing {{< cite "sue-t-v1" "§7.3" >}}.

> [!NOTE] Concept
> Packing is a by-product of waiting for the port. An idle endpoint sends every store alone, at the lowest latency. A busy one finds several stores already queued, and that is when efficiency matters.

**What limits a packet.** Packing stops at the first limit it reaches {{< cite "sue-t-v1" "§7.3" >}}:

- 16 commands
- a configured limit of 2, 4 or 8 KB on the data carried by stores and atomics
- a separate limit, of the same sizes, on the data that loads and fetching atomics will return (a fetching atomic changes a value in memory and returns the old one)

The third limit exists because the responses to one packet return in one packet {{< cite "uec-v11" "§3.4.4.4" >}}. Sixteen loads are small on the way out and large on the way back. At a 2 KB limit, eight 256-byte stores fill a packet.

**How the headers shrink.** The first request in a packet uses the 12-byte header with a full 60-bit address. Any later request may use an 8-byte form, which replaces the address with a signed 32-bit offset from the request before it {{< cite "uec-v11" "§3.4.3.3" >}}. That covers about 2 GB either way. A request outside that range uses the 12-byte header again. One bit in each header says whether another request follows, so the receiver finds the boundaries by walking the packet.

| Stores in the packet | Header per store | Efficiency, 64 B stores | Efficiency, 256 B stores |
|---|---|---|---|
| 1 | 50 B | 56% | 84% |
| 4 | 18.5 B | 78% | 93% |
| 16 | 10.6 B | 86% | 96% |
| 16, with a 16 B extension each | 26.6 B | 71% | 91% |
| RoCEv2 over IPv4, any number | 78 B | 45% | 77% |

These are this book's own figures, for SUE-T over ESUN from the Ethernet header through the frame check sequence. They leave out the preamble and the gap between frames. Sixteen 256-byte stores need the packet limit set to at least 4 KB. The RODL header is counted as 12 bytes, its size over any ordinary Ethernet header {{< cite "uec-v11" "§3.5.25.8" >}}. SUE-T describes it as 8 bytes {{< cite "sue-t-v1" "§6" >}}, which matches the compressed form that Ultra Ethernet defines only for its shortest fabric header {{< cite "uec-v11" "§3.5.10.5" >}}.

Two costs outside the first three rows can be larger than the headers. An accelerator may attach its own control bits to each command, in an extension of 4, 8 or 16 bytes, and SUE-T warns of the effect on efficiency {{< cite "sue-t-v1" "§8.4.2.1, §8.4.2.2" >}}. The fourth row shows the largest. Each store may also need a response command of 8 to 16 bytes in the other direction, depending on the kind of acknowledgement ([What an Acknowledgement Means](/scale-up/what-an-acknowledgement-means)).

**Fewer packets is the other half.** An 800 Gb/s port filled with lone 64-byte stores carries about 746 million packets a second, counting the 20 bytes of preamble and gap around each. Every one needs a sequence number, a CRC and a connection lookup. Packed by sixteen, the same port carries about 82 million packets and 1.3 billion stores. The header arithmetic explains the gain in bandwidth. The packet rate explains why the per-packet logic can keep up.

**The receiving side.** [The Receive Path](/scale-up/the-receive-path) follows a packet through the far endpoint. In short, it accepts a packet only if it carries the next expected number, stores it in a receive buffer, splits it into its commands and schedules them onto the accelerator's bus {{< cite "sue-t-v1" "§7, §7.4" >}}. The buffer absorbs the difference between a port that delivers sixteen commands at once and a bus that may not accept them at once. If it fills, flow control on the link should already have stopped the sender. If a packet still arrives with nowhere to go, the endpoint drops it and returns a NACK that says why {{< cite "uec-v11" "§3.5.12.7" >}}.

**What sharing a packet costs.** The commands in a packet share its fate. It has one sequence number, so losing it loses all of its commands, and they are resent together or fail together. An error in one command is still reported on its own: the acknowledgement then carries a separate response for every command in the packet {{< cite "uec-v11" "§3.4.4.4" >}}. The responses are matched to requests by their order alone {{< cite "uec-v11" "§3.4.3.3" >}}, so the sender must remember what it packed.

> [!WARNING] Analogy
> This is a write-combining buffer with a different key. A CPU merges stores that fall in the same cache line. The endpoint merges stores that are going to the same accelerator, whatever their addresses, and keeps each one's address.

**The RNIC has the same scheduler and a different goal.** [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) also picks among queues that share a port. An RNIC is choosing whose turn it is, and each pick produces packets for one message. A scale-up scheduler's pick also decides what travels together, so its choice changes how many bytes reach the wire.

> [!IMPORTANT] Food for Thought
> Packing depends on commands to the same destination being queued at the same moment. Suppose 1,000 accelerators each send single stores evenly to all the others. Every queue is nearly always short, and packets go out almost empty. Would more buffering help, or does the traffic have to change?

**What happens next.** A full packet needs a sequence number, and a sequence number belongs to a connection. [Connections Between Accelerators](/scale-up/connections-between-accelerators) covers where those come from and what happens when there are not enough.

## References

Queueing, scheduling and packing limits come from SUE-T, and the header formats and response rules from Ultra Ethernet. SUE-T leaves the choice of scheduler to the designer beyond requiring that it be work conserving. The efficiency and packet-rate figures are this book's arithmetic, not measurements.

{{< references >}}
