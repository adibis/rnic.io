---
title: "Reliability Without a Replay Buffer"
weight: 8
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "An RNIC always keeps a way to send a packet again. A scale-up endpoint may choose not to. It saves the buffer, and one lost packet then ends the connection."
prev: /scale-up/connections-between-accelerators
next: /scale-up/the-receive-path
homeSummary: "What an endpoint saves by never resending, and what one lost packet then costs."
metaDescription: "Go-Back-N versus no retransmission in a scale-up endpoint: how RODL detects loss, what the retransmit buffer costs, and why one lost packet can be fatal."
seoTitle: "Scale-Up Reliability: Go-Back-N or No Retransmission (RODL)"
---

## Overview

Every scale-up endpoint detects a lost packet. Whether it can recover is the designer's choice. Ultra Ethernet's RODL protocol works with Go-Back-N retransmission or with none {{< cite "uec-v11" "§3.5.22" >}}, and SUE-T offers the second as a way to build a very compact endpoint {{< cite "sue-t-v1" "§7.5" >}}. The choice decides whether a lost packet costs a few microseconds or a connection.

## Locator

![The scale-up endpoint's master block diagram with the transmit and receive reliability blocks and the retransmit buffer highlighted. The retransmit buffer is optional.](/images/scale-up/08-reliability-without-a-replay-buffer-locator.svg)

## Block diagram

{{< flow "scale-up-loss" >}}

## Deep walkthrough

**Detecting a loss is the same in both designs.** The network delivers a connection's packets in order, so the receiver needs one number: the next one it expects. A packet with any other new number means something before it was lost. The receiver drops it and returns a NACK naming the packet it is waiting for {{< cite "uec-v11" "§3.5.21.1" >}}. The comparison is the one in [PSN Check and Out-of-Order Arrival](/rx/psn-check-and-out-of-order-arrival). The reply differs. An RNIC sends one NAK for a gap and then stays silent, and this receiver sends a NACK for every packet behind it.

This describes the 12-byte header used over ordinary Ethernet, ESUN or IP. With Ultra Ethernet's shortest fabric header, the number is not sent once a connection is open. It is folded into the CRC instead {{< cite "uec-v11" "§3.5.22" >}}, so a gap and a damaged packet look the same to the receiver.

If the lost packet was the last one sent, nothing follows it to reveal the gap. Only a timer at the sender catches that case {{< cite "uec-v11" "§3.5.15.3" >}}.

**A lost ACK is usually harmless.** An ACK covers everything before it, so the next one makes up for it. If the lost ACK was the last, the sender's timer runs out, and it can ask for that ACK again or resend the packet {{< cite "uec-v11" "§3.5.16.2" >}}. A resent store is recognized by its number and acknowledged without being carried out twice. An ACK that carried load data is different. The far side does not keep the data, so the sender must repeat the load {{< cite "uec-v11" "§3.5.16.2" >}}. An ACK that reported an error is different in another way. The far side stores the error, and its cumulative ACK number stops short of that packet until the sender has confirmed receiving it {{< cite "uec-v11" "§3.4.6.4.2, §3.5.12.5" >}}. The sender can ask for the error again.

**With retransmission: Go-Back-N.** The sender stops, returns to the packet the NACK named, and sends everything from there again {{< cite "uec-v11" "§3.5.21.1" >}}. Packets 7 and 8 in the diagram cross the network twice. [Go-Back-N Retransmission](/reliability/go-back-n-retransmission) covers the same method in an RNIC.

One loss can therefore draw many NACKs. The sender must act on the first and ignore the rest. To help it tell an old NACK from a new loss, resent packets carry a flag and the NACK repeats it {{< cite "uec-v11" "§3.5.21.1" >}}.

The price is the buffer. SUE-T holds commands until they are acknowledged and sizes the space for the round trip plus the remote processing time {{< cite "sue-t-v1" "§7.2.2" >}}. At 2 µs, one 800 Gb/s port needs about 200 KB. SUE-T's example accelerator has 9.6 Tb/s of scale-up bandwidth {{< cite "sue-t-v1" "§5" >}}, which comes to 2.4 MB of memory holding copies that are almost never read.

Go-Back-N can also fail. A packet may be resent only a configured number of times. When that runs out, the connection is closed in error as well {{< cite "uec-v11" "§3.5.8.3, §3.5.24.3" >}}. Retransmission makes the error path rare, and the endpoint still needs one.

> [!NOTE] Concept
> An RNIC can often rebuild a lost packet from the application's buffer in host memory, because the buffer must stay untouched until the operation completes. A store handed over on a bus has no such buffer behind it. If the endpoint does not keep the data, nobody has it.

**Without retransmission: close in error.** The receiver behaves as before and NACKs every packet after the gap. The sender has nothing to resend, so the connection must be closed in error {{< cite "uec-v11" "§3.5.22.1.1" >}}:

1. The side that opened the connection sends a close command. The other side accepts it although its sequence number is out of order.
2. The other side acknowledges it and frees the connection.
3. The commands in the lost packet and in everything sent after it complete in error.

In the diagram A opened the connection and A's packet was lost, so A can close at once. If B's packet had been lost, B could only ask A to close.

Packets before the loss are not affected. The boundary is exact, because the receiver's acknowledgement never moves past the last packet before the gap {{< cite "uec-v11" "§3.5.22.1.1" >}}. Packets behind the gap were dropped, so their commands never reached memory.

Two cases are less clean. The first is a lost ACK. The commands were carried out, and the sender does not know it. It can find out, because asking for an ACK needs no copy of the data {{< cite "uec-v11" "§3.5.16.2, §3.5.22.3" >}}. An endpoint that gave up without asking would report completed stores as failed. If the lost ACK carried load data, the only recovery is to repeat the load, and neither specification says whether an endpoint without retransmission may do that.

The second is traffic the other way. The connection carries requests in both directions, so closing it also affects what the other side had outstanding. Ultra Ethernet's general procedure says that those operations are terminated {{< cite "uec-v11" "§3.5.8.3" >}}. Its RODL section says they are completed first {{< cite "uec-v11" "§3.5.22.1.2" >}}. Neither says which rule holds after a loss.

**The connection is the unit of failure, and it is shared.** Everything going to that peer in that traffic class may be on it. One damaged packet can fail stores from programs that have nothing to do with each other. A new connection can be opened at once, but the failed commands belong to the accelerator, and something has to decide what to do with them. Ultra Ethernet lets an implementation send them again on a new connection or report them as failed {{< cite "uec-v11" "§3.5.12.7" >}}. Without a copy only the second is left, and neither specification says what the accelerator should do next. For a training job, the simple answer is to restart from a checkpoint, and then one packet has cost minutes of work on every accelerator in the job.

**How rare does a loss have to be?** Link retry removes most of them, but not all, as [The Scale-Up Fabric](/scale-up/the-scale-up-fabric) explains: a link that gives up, a frame damaged inside a switch, a corrupted packet caught only by the transport's own CRC. Neither specification gives a rate for what remains, so treat the next figure as a way to think and not as a prediction. An 800 Gb/s port sending fully packed 64-byte stores carries about 82 million packets a second, or 7 trillion a day. If one packet in a trillion were lost after link retry, each port would lose about 7 connections a day. An accelerator has several ports, and a job may use hundreds of accelerators.

| | With Go-Back-N | Without |
|---|---|---|
| Buffer per 800 Gb/s port at 2 µs | about 200 KB | none for resending |
| One lost packet | a round trip and some repeated packets | the connection, and every command in and after the lost packet |
| A packet lost again and again | the connection, once the retry limit is reached | does not arise |
| Commands before the loss | complete | complete |
| Depends on link retry | for performance | for correctness of the job |
| SUE-T's example | SUE-full | SUE-lite |

> [!CAUTION] Gotcha
> Removing retransmission does not remove sequence numbers, acknowledgements, NACKs or timers. The endpoint still has to notice a loss and report it. What it saves is the copy of the data and the logic that resends it.

**A design without it has to be careful elsewhere.** If loss is fatal, then anything that looks like loss is fatal too. A receive buffer that overflows, a path change that reorders two packets, a switch restarted while traffic is running, a peer with no connection to spare: in an endpoint with retransmission these are brief slowdowns. SUE-T mentions moving a connection to another port when one fails, and leaves it to future work {{< cite "sue-t-v1" "§7.5" >}}.

**The two ends have to agree.** Retransmission is an implementation option, and the sender is the side that resends. The receiver's behavior differs too: without retransmission it answers with a fatal error code and not the ordinary out-of-order one {{< cite "uec-v11" "§3.5.22.1.1, §3.5.12.7" >}}. This chapter's sources describe no exchange in which two SUE-T endpoints discover each other's choice, so it has to be configured.

> [!TIP] Why
> An RNIC cannot make this trade. It does not know what network it will be plugged into, and loss is ordinary on many of them. A scale-up endpoint is designed together with its cables and its switch, by someone who can decide that loss will be rare enough. The decision moves reliability from the endpoint to the links, and moves the cost of being wrong to the job.

> [!IMPORTANT] Food for Thought
> Link retry at every port, a retransmit buffer in every endpoint, and checkpoints in the software each protect against a lost packet. If you could afford two of the three, which would you drop for a training job that runs for a month? Would you answer the same for a service that replies to users?

## Inside the retransmit buffer

![Nine slots numbered 40 to 48 for one connection. Slots 42 to 46 hold copies. One pointer marks 42, the oldest packet not acknowledged, and another marks 47, the next to send. An ACK for 43 frees 42 and 43, unless one holds a load still waiting for its data. A NACK expecting 44 moves sending back to 44.](/images/scale-up/08-retransmit-buffer-inside.svg)

Packets leave in order and are acknowledged in order, so two pointers describe the buffer for one connection: the oldest packet without an ACK and the next one to send. An ACK moves the first pointer forward and frees the packets it passes, except any that hold a load or a fetching atomic still waiting for its data. Such a packet may have to be sent again even after a later one has been acknowledged, so it is kept whole, stores included. It needs a place outside the simple range between the two pointers. This applies to operational ACKs. With delivery ACKs the answer is a packet of its own, and an ACK frees every packet it passes. A NACK moves the second one back.

What the buffer holds matters more than how it is addressed. An endpoint can keep the finished packet, or keep the commands and build the packet again. SUE-T speaks of holding commands {{< cite "sue-t-v1" "§7.2.2" >}}. The packet built the second time must hold the same commands in the same order, because the far side may already have accepted the first copy and lost only the ACK. A scheduler that packed more commands into the resent packet, because more had arrived since, would lose the extra ones: the receiver would take the packet for a duplicate and acknowledge commands it never carried out.

Space can be divided in two ways. A fixed share for each connection is simple, and it wastes most of the memory when few connections are busy. A shared pool adapts, and one connection waiting for a slow peer can then take all of it. A limit on packets in flight for each connection, which the protocol needs anyway {{< cite "uec-v11" "§3.5.12.6" >}}, bounds how much one can hold.

When the buffer is full, the endpoint cannot send, even if the port is free and the far side has credit. An undersized buffer therefore shows up as lost bandwidth and not as an error. [The Replay Buffer](/reliability/the-replay-buffer) describes the same effect in an RNIC.

**What happens next.** This chapter looked at one check, the sequence number. [The Receive Path](/scale-up/the-receive-path) covers the rest of what a packet has to pass before its commands reach memory.

## References

Loss detection, Go-Back-N and the close in error are Ultra Ethernet's. The option to leave retransmission out, and the examples built on it, are described by SUE-T. Neither gives a residual loss rate or an area saving. Ultra Ethernet's timer is defined as a trigger to resend. That an endpoint which cannot resend should ask for the ACK first, and close only if the packet proves lost, is this book's reading. The sketch of the retransmit buffer, the warning about packing a resent packet differently and the two ways to divide its space are this book's reasoning. The buffer sizes and the daily packet count are this book's arithmetic, and the one-in-a-trillion rate is an assumption chosen to show the scale. Restarting from a checkpoint is this book's example of a response, not something either document prescribes.

{{< references >}}
