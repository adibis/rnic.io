---
title: "What an Acknowledgement Means"
weight: 10
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "An ACK can say that a store arrived, or that it was carried out. A write can be reported complete at four different points. The difference is which errors the issuer will never hear about."
prev: /scale-up/the-receive-path
next: /scale-up/job-ids-and-memory-protection
homeSummary: "Arrived, accepted, or visible in memory: what a finished store has promised."
metaDescription: "Delivery ACK versus operational ACK in SUE-T, the four points where a write can complete, global observability, and write-after-read ordering over RODL."
seoTitle: "Delivery ACK vs Operational ACK in a Scale-Up Endpoint"
---

## Overview

The core that issued a store wants one answer: is it done? The endpoint gives one, and "done" can mean several things. SUE-T defines two kinds of acknowledgement, one that reports delivery and one that reports the result {{< cite "sue-t-v1" "§7.1" >}}. Separately, it lists four points at which a write may be called complete {{< cite "sue-t-v1" "§8.4.3" >}}. The first choice trades endpoint state against bytes on the wire. The second trades latency against certainty.

## Locator

![The scale-up endpoint's master block diagram with the command interface and the command state block highlighted. Only operational ACKs need the command state.](/images/scale-up/10-what-an-acknowledgement-means-locator.svg)

## Block diagram

{{< flow "scale-up-acks" >}}

## Deep walkthrough

**Delivery ACK: the packet arrived.** The far endpoint acknowledges a packet once it has been delivered. The result of the store is a separate matter. The far accelerator produces a response, and the endpoints carry it home as one more command in one more packet, with an acknowledgement of its own {{< cite "sue-t-v1" "§7.1.1" >}}. The endpoints do not know that the two commands are related. Transmit and receive stay nearly independent, and the endpoint stays simple.

**Operational ACK: the accelerator answered.** The far endpoint holds the acknowledgement until the accelerator has answered every command in the packet. If all of them succeeded and none returns data, the ACK itself is the answer {{< cite "sue-t-v1" "§7.1.2" >}}. The near endpoint has kept a note of each command it sent, looks them up by sequence number, and generates the success responses locally.

The trade is direct. A delivery ACK sends 8 to 16 bytes of state back over the wire for each response. An operational ACK keeps that state at home. SUE-T puts the difference at more than 90% wire efficiency against less than 80%, for packets of two or more commands over Ultra Ethernet's shortest header {{< cite "sue-t-v1" "§7.1.2" >}}.

| | Delivery ACK | Operational ACK |
|---|---|---|
| The ACK says | the packet was delivered | the far accelerator answered for every command in it |
| A successful store returns | a response command | nothing beyond the ACK |
| Near endpoint remembers | nothing about the command | an identifier for each command |
| Far endpoint remembers | nothing after delivery | which commands are still pending |
| Packed commands finish | one by one | together, when the slowest is done |

The last row is a cost of packing that [Packing Small Transactions](/scale-up/packing-small-transactions) did not mention. Acknowledgements are sent in order {{< cite "uec-v11" "§3.5.21.1" >}}, so one slow store delays the report for its whole packet and for the packets behind it.

**Most ACKs are not packets.** Connections carry traffic both ways, so each request has room in its header for the latest sequence number received from the other side {{< cite "uec-v11" "§3.5.22.1.3" >}}. One number acknowledges everything up to it. While both accelerators are sending, plain successes cost no packets at all.

The number can only say that all went well. Data from a load or a fetching atomic needs an ACK packet of its own, and so does an error. If one command in a packet needs such a response, the ACK carries one for every command in that packet {{< cite "uec-v11" "§3.4.4.4" >}}. The error stays with its command. It does not disturb the connection or the other commands {{< cite "uec-v11" "§3.4.6.4.2" >}}.

**Four places to call a write complete.** SUE-T orders them from most careful to least {{< cite "sue-t-v1" "§8.4.3" >}}:

| The write is complete when | What can still go wrong unreported |
|---|---|
| it has reached the far memory and the answer has come back | nothing on that path |
| the far memory system has queued it | usually nothing that could be acted on |
| the far endpoint has queued it for the accelerator | an error inside the far accelerator, such as a failed translation |
| the near endpoint has queued it for its own port | that, and any loss or damage in the network |

The last option gives the issuer an answer before the store has left the chip. It is also the weakest: a connection can fail afterwards, and the core was already told that all was well. Whatever the choice, the endpoint still needs the real acknowledgement to free its own resources {{< cite "sue-t-v1" "§8.4.3" >}}.

> [!CAUTION] Gotcha
> SUE-T defines no mechanism for selecting among the four {{< cite "sue-t-v1" "§8.4.3" >}}. An implementation may fix the choice by configuration, or in some cases signal it with the delivery complete bit described below. Two endpoints can both follow the specification and mean different things by a completed write. Software that depends on one of them depends on the implementation.

**The two choices are separate.** The kind of ACK decides how the far accelerator's answer travels home. The completion point decides when that answer is given. The far accelerator's interface may answer at once for every store, before any of them reaches memory, and SUE-T describes that as the way to keep the endpoint's state smallest {{< cite "sue-t-v1" "§7.1.2" >}}. An operational ACK would then report the third row of the table and not the first. It proves that the accelerator said yes, and no more.

**Asking for visibility.** A store that has been answered may still not be visible to everyone. For that there is a bit in the request, delivery complete, which tells the far side to hold its response until the data is globally observable, meaning that anything reading that memory will see it {{< cite "uec-v11" "§3.4.9.3" >}}. Without the bit there is no such promise.

Whether every endpoint must support it is unclear. Ultra Ethernet's profile table says so {{< cite "uec-v11" "Table 3-4" >}}. Its text calls the guarantee optional and lets an endpoint refuse the request with an error {{< cite "uec-v11" "§3.4.9.3, §3.4.9.5" >}}. SUE-T allows it with either kind of ACK, if it is supported {{< cite "sue-t-v1" "§7.1.2" >}}. An issuer should be ready for a refusal.

RDMA has the same gap between complete and visible, covered in [Ordering and Outstanding-DMA Tracking](/dma/ordering-and-outstanding-dma-tracking), and fills it with a separate FLUSH operation that covers the writes before it. Here the request is made store by store.

**Why responses travel in their own class.** A far endpoint short of space pauses incoming requests. It gets that space back by finishing requests, and finishing one means sending a response. If the response could be paused along with the requests, two endpoints could each wait for the other forever. Responses therefore use a different traffic class, and pausing requests must never pause them {{< cite "uec-v11" "§3.6.4.7.3, §3.5.22.1.2" >}}.

What fills that class depends on the ACK. With operational ACKs, the responses are ACK packets. With delivery ACKs, they are commands like any other, so the sending endpoint must put them in the response class. A connection carries requests of one traffic class only {{< cite "uec-v11" "§3.5.8" >}}, so these responses need a second connection to the same peer. The delivery ACK saves state for each command and spends some on connections.

An ACK number riding in a request travels in the request class and can be held up with it. That is safe only because it is a shortcut: the endpoint can always send the same number in an ACK packet.

**Where ordering stops.** One connection delivers requests in the order they were sent {{< cite "uec-v11" "§3.4.2.7.2" >}}. Retransmission opens a hole in that. Follow a load and then a store to the same address, when the load's answer is lost:

{{< flow "load-then-store" >}}

The load was issued before the store and sees its result, because lost read data is recovered by repeating the read {{< cite "uec-v11" "§3.5.11.4.3" >}}. Ultra Ethernet warns that RODL alone does not keep a write after a read in order. It gives two remedies: turn retransmission off, or have the far side keep each load's answer until it is known to have arrived {{< cite "uec-v11" "§3.4.2.7.2" >}}. There is a third in practice. An issuer that waits for the load's data before sending the store never has both in flight. AXI already asks for that, since it gives no ordering between reads and writes {{< cite "sue-t-v1" "§8.4.2.2" >}}.

> [!NOTE] Concept
> Repeating a write is avoided by its sequence number, because the receiver recognizes a duplicate and does not carry it out again. Repeating a read is how lost read data is recovered, so a read can run twice. A fetching atomic is both at once: it changes memory and returns data. Ultra Ethernet makes the far side keep the old value of one in case the response is lost, a rule written for its other ordered and unordered modes {{< cite "uec-v11" "§3.4.9.4" >}}. For Unified Local it states only that operations take effect once {{< cite "uec-v11" "§3.4.9.5" >}}.

**Ordering does not cross connections.** Two stores to different peers have no order between them {{< cite "uec-v11" "§3.4.2.7.2" >}}. Neither do two stores to one peer in different traffic classes, which travel on different connections {{< cite "uec-v11" "§3.5.8.1" >}}, nor, on AXI, two stores under different transaction IDs {{< cite "sue-t-v1" "§8.4.2.2" >}}. An issuer that needs one to happen before the other has to wait for the first to complete.

**Who tells the target?** Nobody. SUE-T's operations are one-sided, with no indication at the destination {{< cite "sue-t-v1" "§7.1" >}}. A program on the far accelerator learns that data is ready the way it would with shared memory: the sender writes a flag after the data, and the reader polls the flag. That works only if both use the same connection and the flag cannot become visible before the data. Order on the connection gets both to the far endpoint in sequence, and what happens after that depends on the target's own memory system {{< cite "uec-v11" "§3.4.2.7.2" >}}.

> [!TIP] Why
> An RNIC reports completion to software, which polls a queue when it likes. A store's issuer is a piece of hardware holding a slot open until the answer comes. An early answer frees the slot sooner, so the same number of slots can support more traffic. That is the pull toward the aggressive end of the table, and every step in that direction gives up an error report.

> [!IMPORTANT] Food for Thought
> Suppose your endpoint completes writes as soon as they are queued for its own port, and it has no retransmission. A packet is lost and the connection closes in error. The cores have been told that those stores succeeded. Which component can still find out, and whom would it tell?

## Inside the command state

![Two small tables. On the sending side, each packet number lists the commands it carried, in order, and an ACK for packet 8 answers the stores of packets 7 and 8. On the receiving side, each packet number has a count of answers still missing, and a finished packet 22 has to wait for packet 21.](/images/scale-up/10-command-state-inside.svg)

With operational ACKs, both ends keep a table, and the two answer different questions.

The sending side asks who is waiting. For each packet it stores the commands in the order they were packed, with whatever the accelerator's bus needs to recognize the answer. Order is enough to match them, because responses come back in the same order {{< cite "uec-v11" "§3.4.3.3" >}}. A cumulative ACK for packet 8 completes every plain store up to and including packet 8. It cannot hide a failure, because the number stops short of any packet whose error the sender has not yet confirmed ([Reliability Without a Replay Buffer](/scale-up/reliability-without-a-replay-buffer)). A command that returns data stays in the table until its own answer arrives, because the ACK that carried the data may have been lost while a later one got through. The sender then repeats the load {{< cite "uec-v11" "§3.5.11.4.3" >}}.

The receiving side asks whether a packet is finished. SUE-T keeps state for each command in each packet {{< cite "sue-t-v1" "§7.1.2" >}}, and for plain successes a count of missing answers would do. When the count reaches zero, the packet can be acknowledged, but only if every packet before it is finished too.

The tables have to cover everything in flight. At 780 stores of 256 bytes for each 800 Gb/s port at a 2 µs round trip, an 8-byte note for each comes to about 6 KB. With 64-byte stores there are four times as many notes. Time spent in the far memory lengthens the round trip and the tables with it.

**What happens next.** An answer may also be a refusal. [Job IDs and Memory Protection](/scale-up/job-ids-and-memory-protection) covers who may touch which memory, and how the far side decides.

## References

The two ACK modes, the four completion points and the efficiency comparison are SUE-T's. The acknowledgement format, the delivery complete bit, the traffic class rule and the write-after-read warning are Ultra Ethernet's. Its warning does not give an example: the load-and-store sequence here is this book's reconstruction from the specification's rules for lost read responses. The layout and the size of the command state, waiting for a load's data before storing, the two-endpoint deadlock, the second connection that delivery ACKs need, and the remark on ACK numbers that ride in requests are also this book's wording of the consequences.

{{< references >}}
