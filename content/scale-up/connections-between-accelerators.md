---
title: "Connections Between Accelerators"
weight: 7
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "A queue pair is set up by software and kept until software destroys it. A scale-up connection is opened by the first packet that needs it and closed when something else needs its place."
prev: /scale-up/packing-small-transactions
next: /scale-up/reliability-without-a-replay-buffer
homeSummary: "Connections that open with their first packet, and what closing one costs."
metaDescription: "Packet Delivery Contexts in a scale-up endpoint: what state they hold, how they open without a handshake, how they close, and how they differ from queue pairs."
seoTitle: "Scale-Up Connections: Packet Delivery Contexts vs Queue Pairs"
---

## Overview

Sequence numbers need two ends that agree on what comes next, so a reliable transport needs connections. In SUE-T the connection is Ultra Ethernet's Packet Delivery Context, or PDC. It joins two endpoints rather than two applications, hardware opens it without a handshake, and hardware may close it to reuse the space. That lets an endpoint hold fewer connections than it has peers, and it makes the choice of which one to close a matter of performance.

## Locator

![The scale-up endpoint's master block diagram with the connections block highlighted. It sits between the transmit and receive reliability blocks and serves both.](/images/scale-up/07-connections-between-accelerators-locator.svg)

## Block diagram

{{< flow "scale-up-connection" >}}

## Deep walkthrough

**What a connection holds.** For each connection an endpoint keeps the next sequence number to send, the last one acknowledged, and its timers {{< cite "sue-t-v1" "§7.5.1" >}}. It also keeps the next number it expects to receive, because traffic flows both ways and each direction counts separately {{< cite "uec-v11" "§3.5.8" >}}. Compared with a [QP Context](/qp/qp-context), what is missing stands out: there is no queue address, no protection domain, no access permissions and no path MTU negotiated by software.

The endpoint also tracks how far ahead it may send. The sender must not run more than a set number of packets ahead of the last one acknowledged {{< cite "uec-v11" "§3.5.12.6" >}}. On the other side of the endpoint, SUE-T's FIFO interface gives the accelerator credits for each destination and virtual channel {{< cite "sue-t-v1" "§8.4.1" >}}. A peer that stops answering therefore holds up the commands addressed to it, and eventually the cores that issue them.

**Who shares one.** Packets may share a connection when they have the same source, destination, traffic class and delivery mode {{< cite "uec-v11" "§3.5.8.1" >}}. Nothing in that list names a process or an application. Two programs on one accelerator that write to the same peer in the same class can share a connection and its sequence numbers. An implementation may divide them further: SUE-T allows the job identifier to be stored with the connection {{< cite "sue-t-v1" "§8.4.2.2" >}}, and then each connection serves one job.

| | Queue pair | Scale-up connection |
|---|---|---|
| Joins | two applications' queues | two endpoints, in one traffic class |
| Opened by | software, on both sides | hardware, with the first packet |
| Exists until | software destroys it | hardware closes it |
| When space runs out | context is cached and written back | one is closed and another opened |
| Number needed | grows with processes times peers | grows with active peers |

**Opening costs no round trip.** Before a queue pair can send, software has to exchange queue pair numbers and starting sequence numbers with the far side and walk the [state machine](/qp/qp-state-machine). A PDC skips that. The sender picks a free connection, chooses a starting number and sends its first packet with an open flag set, data included {{< cite "uec-v11" "§3.5.8.2" >}}. The receiver allocates a connection when the packet arrives and returns its identifier in the acknowledgement. The sender keeps setting the flag until that identifier comes back.

The starting number is random, and at least 2<sup>16</sup> away from the last one that connection used {{< cite "uec-v11" "§3.5.8.2" >}}. A delayed packet from an earlier use of the same identifier is then unlikely to be mistaken for a current one. In the normal case that last number is all an endpoint keeps of a closed connection {{< cite "uec-v11" "§3.5.8.2" >}}.

**The receiver can refuse.** If it has no connection free, it answers with a NACK that says so and drops the packet {{< cite "uec-v11" "§3.5.8.2" >}}. Opening is optimistic: the sender risks having to send the data again, in return for a first packet with no added delay.

That bargain assumes the sender still has the data. An endpoint built [without a retransmit buffer](/scale-up/reliability-without-a-replay-buffer) does not, and neither specification says what it should do when its first packet is refused. The specifications do offer ways to avoid losing data to a refusal. Every peer can have a connection of its own. Connections can be reserved in advance, as described below. Or the sender can open with a control packet that carries no data {{< cite "uec-v11" "§3.5.16.1" >}} and wait one round trip for the answer. A refusal then costs time and no stores, but the advantage of opening without a handshake is gone.

**Closing takes longer than opening.** Only the side that opened a connection may close it. The other side can ask {{< cite "uec-v11" "§3.5.22.1.2" >}}. The opener stops accepting new commands, waits until every packet has been acknowledged and every read answered, then sends a close command and waits for its acknowledgement {{< cite "uec-v11" "§3.5.8.3" >}}. The other side must finish its own requests on the connection before it acknowledges {{< cite "uec-v11" "§3.5.22.1.2" >}}. Until that arrives, new commands for the same peer and class must wait. A second connection opened early could overtake the first and break the ordering.

The shortest useful life is therefore one round trip to send a packet and have it acknowledged, plus one more to close {{< cite "uec-v11" "§3.5.8.4" >}}. At SUE-T's target of 2 µs per round trip {{< cite "sue-t-v1" "Table 1" >}}, that is 4 µs. This is the best case. It assumes that nothing is lost and that the other side has no requests of its own to finish.

**What happens when there are more peers than connections.** SUE-T's example has 1,000 connections for 8,000 accelerators {{< cite "sue-t-v1" "§7.8" >}}. Ultra Ethernet sketches how to live with that {{< cite "uec-v11" "§3.5.9.2" >}}:

- a packet that needs a connection and finds none waits in a pending queue
- its arrival starts the closing of some other connection
- an idle connection is the best one to close; failing that, a random one, or whatever the designer prefers
- closing can start early, when the number of free connections falls below a threshold, so that a few are always ready

This is a model of the behavior and not a requirement. The specification leaves the policy to the implementer.

> [!WARNING] Analogy
> The threshold works like an operating system's page reclaim. Freeing a page at the moment a program faults makes the program wait for it. Keeping a small pool free in the background means the wait usually happened earlier, when nobody was waiting.

**How bad can it get?** Take the worst case: every connection carries one packet and is then closed. At 4 µs each, 1,000 connections handle 250 million packets a second. If they all serve one 800 Gb/s port, which moves 100 GB/s, the port stays busy only if each packet carries about 400 bytes. One 256-byte store per packet is not enough, and two are. SUE-T does not say whether its 1,000 connections belong to one endpoint or to the whole accelerator. Spread over more ports, each packet would have to carry proportionally more. [Packing](/scale-up/packing-small-transactions) and connection reuse turn out to depend on the same thing, which is traffic that stays with a destination for a while.

**More than one way out.** An accelerator has several ports, and usually several endpoints. SUE-T expects software or a block in the accelerator to divide commands among the endpoints, and an endpoint with two or more ports to assign each packed group to whichever has bandwidth free {{< cite "sue-t-v1" "§7.6" >}}.

Balancing packets across ports conflicts with the rule that one connection follows one path. Two packets of one connection sent through different ports could arrive in either order, and the receiver would treat the late one as a loss. Elsewhere SUE-T chooses the port from the destination and traffic class {{< cite "sue-t-v1" "§7" >}}, which is safe. Balancing by free bandwidth needs a separate connection for each port. Ultra Ethernet permits that, at the price of any ordering between them {{< cite "uec-v11" "§3.5.8.1" >}}.

**When one end forgets.** An endpoint that is reset loses its connections, and its peers do not know. Their next packet names a connection that does not exist. The answer is a NACK with a fatal code, and the sender closes its side {{< cite "uec-v11" "§3.5.8.2, §3.5.12.7" >}}. What becomes of the commands in flight is the question of the next chapter. SUE-T's FIFO interface has a reset input, which clears the FIFO and the credits, and an output that tells the accelerator the endpoint is in reset {{< cite "sue-t-v1" "§8.4.1" >}}. SUE-T does not say what happens to commands already accepted.

**This is not QP caching.** [QP Caching](/qp/qp-caching) evicts a context by writing it to host memory. The queue pair still exists, the far side is not involved, and a miss costs a memory read. Closing a PDC destroys the connection at both ends and costs a round trip across the network. In exchange there is nothing to write back and no table sized for every peer.

> [!CAUTION] Gotcha
> Two endpoints that start talking at the same moment can each open a connection to the other, and both may stay open {{< cite "uec-v11" "§3.5.22.1.2" >}}. One connection carries requests both ways, so a design that counts on exactly one per pair of peers will be wrong in this case.

**Keeping a connection open on purpose.** If every peer can have its own connection, none needs to be closed and they behave as static. For the cases in between, an endpoint may support reserved PDCs. Software allocates and frees them, and hardware must not close them to recover space {{< cite "uec-v11" "§3.5.18" >}}. SUE-T points to them as the way to configure static connections {{< cite "sue-t-v1" "§7.5" >}}.

**How the accelerator names one.** It does not. On an AXI interface the transaction ID identifies the destination, and the endpoint maps that ID to a connection and back {{< cite "sue-t-v1" "§8.4.2.2" >}}. The connection's identifier is 16 bits on the wire, or 12 bits with Ultra Ethernet's shortest header {{< cite "uec-v11" "Table 3-41, Table 3-42" >}}. Zero is reserved {{< cite "uec-v11" "§3.5.8.2" >}}, so 12 bits give 4,095 identifiers.

> [!TIP] Why
> A queue pair is long-lived because an application owns it, and the application may go quiet for an hour and expect it to be there. Nobody owns a PDC. The accelerator asked for a store to reach a peer, not for a connection, so hardware is free to create and destroy connections without telling anyone. Removing the owner is what makes the state disposable.

> [!IMPORTANT] Food for Thought
> The connection nearest to idle is the best one to free, but the endpoint sees only the past. In a collective operation each accelerator might talk to peer 1, then peer 2, and so on, and come back to peer 1 last. Which connection would a least-recently-used policy close, and is it the right one?

## Inside the connection table

![One entry of the connection table, reached three ways. When sending, the destination and traffic class select it. When receiving, the connection identifier in the header selects it, or the sender's address and identifier if the packet is opening a connection. The entry holds who the peer is, the connection's state, the numbers for packets sent, the numbers for packets received, a timer, and the last number used.](/images/scale-up/07-connection-table-inside.svg)

The table is read with three different keys:

- A packet that arrives on an open connection carries this endpoint's own identifier, which indexes the table directly.
- A packet that opens a connection cannot know that identifier. It is looked up by the sender's address and the sender's identifier, in case an earlier copy already opened it {{< cite "uec-v11" "§3.5.8.2" >}}.
- A command that leaves knows only its destination and traffic class. With a connection for every peer, those index a small array. With fewer connections than peers, it becomes a search.

The last search need not be repeated for every command. A transmit queue already holds commands for one destination and class, so the queue can remember its connection and look again only when that connection closes.

The two directions also write to the same entry. The sender advances the next number while the receiver advances the expected one, and a departing packet reads the second to fill in its acknowledgement. An 800 Gb/s port full of packets with sixteen 64-byte stores each carries 82 million packets a second in each direction. An entry in constant use is read and written several times for each packet. Keeping the two sets of numbers in separate memories avoids making the directions wait for each other.

At the sizes involved the table is not large. One number in it is easy to overlook. Beside the next and the acknowledged numbers, each side keeps a 32-bit *clear* number for each direction {{< cite "uec-v11" "§3.5.22.1.3" >}}. With it the sender says which answers it has received. The far side stores error responses in case their ACK is lost, and the clear number tells it when they can be deleted {{< cite "uec-v11" "§3.5.11.4.3" >}}.

Three 32-bit numbers for each direction, two identifiers, a peer's address and a timer come to perhaps 48 bytes, so 1,000 connections need about 48 KB. That fits on the chip. An RNIC holds a longer record for each of a much larger number of queue pairs, so it keeps them in host memory behind a [cache](/qp/qp-caching).

**What happens next.** Both ends of a connection agree on the next sequence number. [Reliability Without a Replay Buffer](/scale-up/reliability-without-a-replay-buffer) covers what they do when a packet breaks that agreement.

## References

The connection protocol is Ultra Ethernet's, and SUE-T describes how an endpoint uses it. The pending queue and the choice of which connection to close come from a state machine that Ultra Ethernet presents as one possible implementation. The worst-case arithmetic is this book's own and counts store data only. The layout of the table, its size estimate, the shortcut through the transmit queue and the advice on separate memories are this book's as well. The conflicts between opening without a handshake and having no retransmit buffer, and between one path per connection and balancing by bandwidth, are this book's reading, and so is the use of an empty control packet to avoid the first.

{{< references >}}
