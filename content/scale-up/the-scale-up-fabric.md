---
title: "The Scale-Up Fabric"
weight: 3
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "A scale-up endpoint can be small because the network promises not to drop its packets. Three link mechanisms keep that promise, and each one puts a buffer or a counter in the endpoint's own port."
prev: /scale-up/who-defines-what
next: /scale-up/the-command-interface
homeSummary: "How a link repairs damage and avoids overflow, and what it still cannot promise."
metaDescription: "How a scale-up Ethernet fabric stays lossless: Link Layer Retry, Priority Flow Control and credit-based flow control, and the buffers each one needs."
seoTitle: "The Scale-Up Fabric: Link Layer Retry, PFC and Credits"
---

## Overview

SUE-T requires a lossless network and puts the burden on the links {{< cite "sue-t-v1" "§7.5" >}}. A frame can be lost in two ordinary ways: it is damaged on a cable, or it reaches a buffer with no room. Link Layer Retry repairs the first. Priority Flow Control or credits prevent the second. All three run between neighbors, so an endpoint's port takes part in them exactly as a switch port does.

## Locator

![The scale-up endpoint's master block diagram with the Ethernet port highlighted. It is the last block before the wire on the transmit path and the first block after it on the receive path.](/images/scale-up/03-the-scale-up-fabric-locator.svg)

## Block diagram

![One link drawn three times, with the sending side on the left and the receiving side on the right. Link Layer Retry: the sender holds each frame in a replay buffer, and the receiver checks sequence numbers and returns acknowledgements or one NACK. PFC: the sender transmits until told to pause, and the receiver's input buffer keeps headroom for frames already on the way. Credits: the sender transmits a frame only if the receiver has room for it, and the receiver returns credits as its buffer drains.](/images/scale-up/03-the-scale-up-fabric-block.svg)

## Deep walkthrough

**What the switch does.** It reads the Ethernet destination address and picks a port. With the ESUN header described in [Who Defines What](/scale-up/who-defines-what), it also maps the class of service to a traffic class, marks congestion, lowers the TTL, and uses the flow label to spread traffic over parallel paths {{< cite "esun-v1" "§5.2, §6.2" >}}. It knows nothing about connections or commands.

> [!NOTE] Concept
> A traffic class is a label that gives a packet its own buffer space and its own flow control. Traffic in one class can be stopped while another keeps moving. On the link a class appears as a PFC priority or as a credit virtual channel.

The switch changes the header when it lowers the TTL or marks congestion, so it must compute a new frame check sequence {{< cite "esun-v1" "§5.2" >}}. The check on each link then covers that link only. Data damaged inside the switch before the new value is computed would leave with a correct one. Ultra Ethernet's own CRC, which the switch does not touch, is there for that case: it is optional, travels from endpoint to endpoint, and must be turned on or off for the whole fabric {{< cite "uec-v11" "§3.5.26" >}}.

Spreading has a limit. The transport expects the packets of one connection in order, so all of them must follow one path {{< cite "uec-v11" "§3.5.21.1" >}}. Different connections may take different paths. A sender that changed the flow label in the middle of a connection could reorder its own packets, and the receiver would treat that as a loss.

**Damage: Link Layer Retry.** Forward error correction fixes most bit errors on a cable. A frame it cannot fix fails its checksum. Without link retry the receiving port drops it, and recovery is left to the endpoints. With link retry, the port asks its neighbor for the frame again {{< cite "uec-v11" "§5.1" >}}:

1. The sending port gives each frame a 20-bit sequence number and keeps a copy.
2. The receiving port accepts only the next expected number. It acknowledges good frames from time to time, and each acknowledgement frees the copies it covers.
3. On a bad or missing frame, the receiver sends one NACK and drops frames until the expected one arrives.
4. The sender replays everything it still holds.

{{< flow "link-retry" >}}

This is Go-Back-N on one cable. The sequence number travels in the frame's preamble {{< cite "uec-v11" "§5.1" >}}, which Ethernet sends anyway, so it adds no bytes. The copy has to cover only the round trip of the link. A 10-meter cable takes about 50 ns each way, so at 800 Gb/s the cable itself holds about 10 KB over a round trip. Processing in the two ports adds to that. The end-to-end figure from [Scale-Up vs Scale-Out](/scale-up/scale-up-vs-scale-out) is about 200 KB.

> [!NOTE] Concept
> Link retry and transport retransmission use the same method at different distances. The link's buffer is sized by one cable. The transport's is sized by the whole trip to the far endpoint and back.

**Overflow: Priority Flow Control.** PFC lets a receiver stop its neighbor. When an input buffer passes a threshold, the receiver sends a pause for that priority, and later lets traffic resume. Frames already on the cable keep arriving after the pause is sent, so the buffer needs spare room for them. That room is called headroom, and it depends on cable length, frame size and how fast the sender reacts. If it is set too small, frames are dropped {{< cite "uec-v11" "§5.2.2" >}}.

**Overflow: credits.** Credit-based flow control turns the rule around. The receiver tells the sender how much buffer it has, and the sender transmits a frame only if it fits {{< cite "uec-v11" "§5.2.4" >}}. Each side keeps counters of credits used and credits freed. The counters only ever increase and wrap around, so a lost update does no harm: the next one carries the newer total {{< cite "uec-v11" "§5.2.4.2" >}}. Credits for a frame that was itself lost are recovered by a periodic message in which the sender states how many it has used {{< cite "uec-v11" "§5.2.5.6.4" >}}.

| | PFC | Credits |
|---|---|---|
| Sender may transmit | until told to stop | only with credits in hand |
| If the cable is longer than configured | the buffer can overflow, and frames are lost | the link runs below full rate |
| What the sender knows | paused or not | how full each channel is |
| Cost when the network is quiet | none | credit messages |
| Lossless channels per port | up to 8 priorities | up to 32 virtual channels |

Apart from the count of PFC priorities, which is a property of Ethernet's 3-bit priority field, the comparison is Ultra Ethernet's own {{< cite "uec-v11" "§5.2.2, §5.2.3" >}}. SUE-T accepts either {{< cite "sue-t-v1" "§7.5" >}}. The credit state has a second use in the endpoint: SUE-T feeds it to the scheduler, so a queue whose channel has no credits is not picked {{< cite "sue-t-v1" "§7" >}}.

**What ESUN requires.** The answer differs for the two ends of a cable {{< cite "esun-v1" "§6, §7" >}}:

| | Switch | Endpoint |
|---|---|---|
| PFC | required | required |
| Credits | required, configurable per port | optional |
| Link retry | required, configurable per port | optional |

PFC is the one mechanism every ESUN link can count on. An endpoint without link retry is allowed, and a damaged frame on its cable is then lost.

**The two features have to agree.** A replayed frame already used its credits the first time it was sent, so a replay must not count them again {{< cite "uec-v11" "§5.2.9" >}}. A pause has a different problem: it stops new frames but not a replay. The link's replay buffer is therefore kept close to one round trip of data, or a paused sender could still deliver more than the headroom allows {{< cite "uec-v11" "§5.1" >}}.

> [!CAUTION] Gotcha
> Lossless does not mean that nothing is ever lost. A link can give up after its configured number of replays and discard what it holds {{< cite "uec-v11" "§5.1.5" >}}. A switch that has started forwarding a frame before finding it damaged can only mark it as bad, and link retry deliberately does not replay a frame marked that way {{< cite "uec-v11" "§5.1.10" >}}. What reaches the endpoint is a missing packet, which is the subject of [Reliability Without a Replay Buffer](/scale-up/reliability-without-a-replay-buffer).

**What a second tier would change.** Flow control that stops a neighbor can make the neighbor's buffer fill, and it then stops its own neighbors. Across several switches, one slow receiver can hold up traffic that was never going to it. Ultra Ethernet lists this congestion spreading, and the risk of deadlock, as the price of a lossless network {{< cite "uec-v11" "§4.1" >}}. SUE-T says that a network with a single switch hop does not require congestion control, and does not say why {{< cite "sue-t-v1" "§7.5" >}}. The likely reason is that congestion has only one step to spread: from the switch to the endpoints.

That step still has a cost. When one receiver is slow, the switch's buffer fills and it pauses the senders. A pause names a traffic class and not a destination, so a paused sender also stops sending to every other accelerator in that class. Sorting commands by destination inside the endpoint does not help once the port itself is stopped.

ESUN keeps a place for the longer answer. Its switches mark congested packets with ECN, and its endpoints are to respond to the mark {{< cite "esun-v1" "§6.1, §6.2" >}}. SUE-T does not mention ECN, so what that response should be in a single-switch network is open.

> [!TIP] Why
> An RNIC on an ordinary network has to assume loss and be able to repair it end to end. A scale-up design moves the repair to the cable, where a copy is needed for nanoseconds and not microseconds. The state does not disappear. It is divided among every port in the fabric, and each piece is small because each cable is short.

> [!IMPORTANT] Food for Thought
> ESUN allows an endpoint that supports only PFC, on a cable to a switch that has link retry and credits. Both of those need the two ends to take part. Which guarantees survive on that link, and where would you find out?

**What happens next.** With the network described, the next chapters move inside the endpoint. [The Command Interface](/scale-up/the-command-interface) starts at the other edge, where the accelerator hands over its work.

## References

The link mechanisms come from Ultra Ethernet, which defines both link retry and credit-based flow control. PFC itself is an IEEE 802.1Q mechanism, described here as Ultra Ethernet compares it. The switch and endpoint requirements are ESUN's. The reason given for leaving congestion control out, the effect of a pause on other destinations, and the case of damage inside a switch are this book's reasoning. The cable arithmetic is this book's own and assumes about 5 ns per meter.

{{< references >}}
