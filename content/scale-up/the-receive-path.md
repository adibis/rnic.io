---
title: "The Receive Path"
weight: 9
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "A packet passes four checks before it is accepted, and each command in it passes two more. Which check fails decides whether the sender hears about it, and whether one command suffers or the whole connection."
prev: /scale-up/reliability-without-a-replay-buffer
next: /scale-up/what-an-acknowledgement-means
homeSummary: "Six checks between the wire and memory, and what each failure costs."
metaDescription: "The receive path of a scale-up endpoint: frame and CRC checks, connection lookup, sequence check, buffer admission, unpacking and per-command errors."
seoTitle: "Scale-Up Endpoint Receive Path: Checks, NACKs and Unpacking"
---

## Overview

The receive path takes a frame from the port and turns it into reads and writes on the accelerator's bus. On the way it decides whether to trust the packet, whether it is the one expected, whether there is room for it, and whether each command in it is allowed. The checks come in two groups. The first judges the packet, and a failure there affects everything on the connection. The second judges one command, and a failure there stays with that command.

## Locator

![The scale-up endpoint's master block diagram with Reliability RX and the unpacker highlighted. They sit on the receive path between the Ethernet port and the command interface.](/images/scale-up/09-the-receive-path-locator.svg)

## Block diagram

![Seven stages in a row: frame, connection, sequence, buffer, split, job and bus. A bad frame is dropped. A packet that fails the connection, sequence or buffer check draws a NACK. A command that fails the job check or the bus access draws an error for that command only.](/images/scale-up/09-the-receive-path-block.svg)

## Deep walkthrough

**Is the frame intact?** Two checksums may answer. The Ethernet frame check sequence covers one cable. Ultra Ethernet's own CRC, which is optional, covers the trip from one endpoint to the other {{< cite "uec-v11" "§3.5.26" >}}, so it also catches damage done inside a switch. The specification recommends either this CRC or its encryption layer, which has a check of its own. A packet that fails it is dropped, and the endpoint reports the event and counts it {{< cite "uec-v11" "§3.5.26" >}}. It sends no explanation, because a damaged header cannot be trusted to say who sent it. The sender finds out from the gap that follows, or from its timer.

Link retry works below this. Where the cable has it, a frame damaged on that cable is repaired before this check, and the receive path sees only a short delay ([The Scale-Up Fabric](/scale-up/the-scale-up-fabric)).

**Is it for the transport at all?** Control packets for the management interface are separated here {{< cite "sue-t-v1" "§7" >}}. The rest go on to the reliability block.

**Is there a connection?** The packet carries a connection identifier, which indexes the table directly. An RNIC does the same with a queue pair number ([The QP Table](/qp/the-qp-table)). The source address must match the one stored with the connection, on every packet {{< cite "uec-v11" "§3.5.8.2" >}}. Without that, any endpoint could inject commands into another's connection by guessing its identifier and sequence number.

A packet with the open flag is handled differently. Its sender does not know this side's identifier yet, so the endpoint looks up the source address and the sender's identifier. If it finds nothing, it allocates a connection {{< cite "uec-v11" "§3.5.8.2" >}}. A table that can be found by two different keys needs either an associative lookup or a hash.

**Is it the next one?** There are three cases {{< cite "uec-v11" "§3.5.8.2" >}}:

| Sequence number | Action |
|---|---|
| the one expected | accept it |
| a later one | drop it, and send a NACK naming the one expected |
| an earlier one | drop it without a NACK, unless it is marked as a resend |

The third case needs care. A resend of a packet already received usually means its ACK was lost, so the endpoint acknowledges it again. It does not repeat the stores. A load is different: its data was not kept, so it is read again, with the consequences described in [What an Acknowledgement Means](/scale-up/what-an-acknowledgement-means).

**Is there room?** An accepted packet goes into a receive buffer and waits for the accelerator's bus. If the buffer is full, the packet is dropped with a NACK that gives the reason {{< cite "uec-v11" "Table 3-66, Table 3-68" >}}. It counts as not received, so the expected number does not move and everything behind it is dropped as well.

Flow control on the link should prevent this. The link, though, knows about the port's buffer and not about every structure behind it. A link with credits stops when the port's buffer fills. If packets leave that buffer only when the stages behind it have space, the pressure travels back to the switch without any loss. If the port accepts everything and a later stage drops, the fabric is lossless and the endpoint is not.

> [!CAUTION] Gotcha
> In an endpoint without retransmission, a NACK for lack of space is as final as a lost packet: the sender has no copy to send again. Such an endpoint cannot have a stage that drops. Every stage behind the port has to be able to push back.

Pushing back has a danger of its own. If requests that are waiting for the accelerator's bus also stop the answers behind them, two endpoints can each wait for an answer that the other cannot receive. Requests and answers therefore need separate buffers and separate flow control all the way through.

**The main reasons to refuse a packet.** Table 3-68 of the specification has more codes. These are the ones an ordered connection is most likely to meet {{< cite "uec-v11" "Table 3-68, §3.5.22.1.1" >}}:

| Reason | Connection survives? | What the sender does |
|---|---|---|
| no connection available | there was none | try again later |
| no packet buffer | yes | resend from the expected packet |
| no room to keep an error report | yes | resend |
| out of order | yes | resend from the expected packet |
| connection identifier unknown | no | close, and start again |
| source address does not match | no | close, and start again |
| connection is closing | no | start again on another |
| unexpected event, which includes any loss when retransmission is off | no | close |

"Resend" assumes a sender that can. The third reason is easy to overlook. An error must be reported reliably, so the endpoint stores it until the sender confirms it. An endpoint with no space left for such reports refuses the packet before carrying it out {{< cite "uec-v11" "Table 3-68" >}}. Otherwise it might fail a command and have no way to say so.

**When to count a packet as received.** An endpoint that advances its expected number has promised not to ask for that packet again. It can do so once the packet is safely in its buffer. The acknowledgement is another matter. It may leave at once or wait for the accelerator's answers, depending on the mode {{< cite "sue-t-v1" "§7" >}}. Reception and acknowledgement therefore need separate numbers in the connection's entry.

**Splitting the packet.** The unpacker walks the packet from the front. Each header says how long it is, how much data follows and whether there is another one. The next header cannot be found before the current one has been read, and a compressed address cannot be worked out before the address ahead of it. The work is a chain.

An endpoint does not have much time for it. A packet of sixteen 64-byte stores is 1,194 bytes, and with the gap between frames it occupies an 800 Gb/s port for about 12 ns. At 1.5 GHz that is nearly one header in every cycle. Sixteen 4-byte stores make a packet of 234 bytes, which passes in 2.5 ns, and the unpacker would need about four headers in every cycle to keep up.

> [!NOTE] Concept
> Packing moves work from the wire to the receiver. The sender writes a chain of headers one after another as it builds the packet. The receiver has to follow the same chain at full speed.

**Is this command allowed?** Each command carries a job identifier, and the endpoint must check it against the memory the command wants ([Job IDs and Memory Protection](/scale-up/job-ids-and-memory-protection)). A failure here is not a transport event. The packet was received, its number counts, and its other commands go ahead. The refused one gets a response with an error code {{< cite "uec-v11" "§3.4.6.4.2" >}}.

**Onto the bus.** What is left is a read, a write or an atomic on the accelerator's own interconnect. It can still fail, for example because of a translation fault, and that too comes back as an error for one command {{< cite "sue-t-v1" "§8.4.3" >}}.

Order has to survive the last step. A connection delivers commands in order, and the endpoint has to hand them over in a way that keeps it. On AXI, giving all commands from one connection the same transaction ID does this for writes among themselves and for reads among themselves {{< cite "sue-t-v1" "§8.4.2.2" >}}. Spreading one connection over several memory channels to gain bandwidth breaks this in two ways. The answers may come back in any order and have to be sorted before the ACK. Worse, the writes themselves may take effect in any order. A flag written after its data could become visible first, and sorting the answers does not help with that. Either the endpoint or the interconnect holds a later write until the earlier ones are answered, or the sender waits until its data is known to be visible before it writes the flag. An ordinary ACK may come too early for that. The delivery complete bit exists to ask for it ([What an Acknowledgement Means](/scale-up/what-an-acknowledgement-means)).

**Packets that bring answers.** ACKs, NACKs and returned data use the same path and pass the same frame and connection checks. An ACK or a NACK then goes to the connection's entry, where it frees copies or starts a resend. With operational ACKs, returned data goes on to the command state, which knows which load is waiting for it, and from there to the bus. With delivery ACKs there is no such state. The answer arrives as a command in a packet of its own, and the accelerator's interface matches it to the load {{< cite "sue-t-v1" "§7.1.1" >}}.

Nothing on this route may depend on requests making progress. The simplest way to be sure of that for returned data is to set space aside before the load is sent. The sender chose the length, so it knows how much will come back. A load that cannot reserve its space waits in the transmit queue, where it blocks only its own destination.

**What an RNIC does here that this does not.** An RNIC's receive path matches a packet to a message in progress, fetches a Receive WQE for a SEND, checks an `rkey`, translates the address and splits the write into PCIe transactions ([RX Pipeline](/rx/)). Messages here are never longer than a packet, so there is no state carried from one packet to the next except the expected number.

> [!WARNING] Analogy
> The unpacker has the problem of an x86 instruction decoder. Instructions have different lengths, each must be decoded far enough to find the next, and the processor still wants several in every cycle. The unpacker is in the same position when stores are small. Decoders answer with guesses at every possible starting point or with marks left by an earlier pass. Here the boundaries are always multiples of 4 bytes, which keeps the guessing cheap.

> [!TIP] Why
> The split between packet checks and command checks follows what each one protects. Packet checks protect the agreement between two endpoints about what has been sent, so when that breaks, nothing after it can be trusted. Command checks protect memory. A program that asks for the wrong address has not damaged the agreement, and its neighbors on the connection should not pay for it.

> [!IMPORTANT] Food for Thought
> The commands in one packet may come from different programs and go to different memory channels. One channel is busy. Should the endpoint keep splitting packets behind it, or stop? What does each choice cost in buffer space, and what does it do to the ACKs?

**What happens next.** The commands are on the far accelerator's bus. [What an Acknowledgement Means](/scale-up/what-an-acknowledgement-means) covers what the sender is told, and when.

## References

The checks, the NACK codes and the rules for duplicates are Ultra Ethernet's, and the order of the main steps follows SUE-T's processing flow. The specification is not consistent about an earlier sequence number: one processing step says to drop it without a NACK {{< cite "uec-v11" "§3.5.8.2, step 4e" >}}, while the step before it and the rules for ordered delivery call for a NACK on any mismatch {{< cite "uec-v11" "§3.5.8.2, step 4d; §3.5.21.1" >}}. This chapter follows the first, which is the more specific. The order of the checks within the reliability block, the remarks on pushing back instead of dropping, the separate buffers for answers, the space reserved for returned data, the order of writes spread over memory channels, the two separate numbers for reception and acknowledgement, and the unpacking rate are this book's reasoning. The packet size uses the SUE-T over ESUN headers counted in [Packing Small Transactions](/scale-up/packing-small-transactions).

{{< references >}}
