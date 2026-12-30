---
title: "The Scale-Out Fabric"
weight: 8
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "An RNIC's design is full of answers to questions the network asks. This chapter describes the network: how switches spread traffic over many paths, how they pause each other to avoid loss, and how they warn of congestion."
prev: /overview/how-to-read-this-guide
homeSummary: "ECMP, PFC and ECN: what the switches do, and what each one asks of the RNIC."
metaDescription: "The data center network under RoCEv2: Clos tiers, ECMP hash collisions, PFC pause and headroom, pause storms and deadlock, and ECN marking for DCQCN."
seoTitle: "RoCEv2 Network Fabric: ECMP, PFC and ECN Explained"
---

## Overview

RoCEv2 packets cross an ordinary routed Ethernet network, usually built in two or three tiers of switches. Three things those switches do shape the RNIC at each end. They choose one of many equal paths for each flow, they pause their neighbors when a buffer fills, and they mark packets when a queue grows. None of them knows what a queue pair is.

## Block diagram

![Two RNICs send through a ToR switch that could use either of two leaf switches, each leading to two spine switches. Both flows pick leaf 1 and spine 2, so they share one link while the links through leaf 2 stay empty. Below, a pause starts at the far ToR switch and travels back through leaf 3, spine 2, leaf 1 and ToR 1 until it reaches both RNICs.](/images/overview/08-the-scale-out-fabric-block.svg)

## Deep walkthrough

**The shape of the network.** Servers connect to a top-of-rack (ToR) switch. Each ToR connects to several leaf switches, and each leaf to several spines. Between two racks there are many paths of equal length. Microsoft's description of its network gives a sense of scale: about 2 meters of copper from server to ToR, 10 to 20 meters from ToR to leaf, and 200 to 300 meters from leaf to spine {{< cite "guo-sigcomm16" "§2" >}}. Meta's training clusters use two tiers within a zone of GPUs and a third tier to join zones {{< cite "gangidi-sigcomm24" "§3" >}}.

### Choosing a path

**One flow, one path.** Equal-Cost Multi-Path routing (ECMP) computes a hash over fields of the packet header and uses it to pick the next link. The usual fields are the two IP addresses, the protocol and the two UDP ports. For RoCEv2 four of these are fixed for a pair of hosts, and the destination port is always 4791. The fifth, the source port, is chosen at random for each queue pair {{< cite "guo-sigcomm16" "§2" >}}. It means nothing to the receiver and exists to give the hash something to work with.

Every packet of a queue pair has the same five values, so every packet takes the same path, and the packets stay in order. RoCEv2 depends on that. Its usual recovery method, Go-Back-N, treats a packet that arrives early as a sign of loss and asks for everything from the gap onward again ([PSN Check and Out-of-Order Arrival](/rx/psn-check-and-out-of-order-arrival)).

**Hashes collide.** A hash spreads flows evenly only when there are many of them. Put eight flows on eight equal links at random. The chance that each gets its own link is 0.24%, and on average about a third of the links stay empty. A storage network with thousands of small flows hardly notices. A training job may have one large flow for each RNIC, and then two flows that share a link each run at half speed while another link does nothing.

Microsoft measured the effect across three tiers. A stress test reached 60% of the network's capacity, and the paper blames hash collisions for the rest. Not one packet was dropped {{< cite "guo-sigcomm16" "§5.4" >}}.

**What can be done about it.** Meta's answer was more flows: split the traffic between two hosts over several queue pairs, and have the switch include the queue pair number in the hash. That improved an all-reduce by up to 40% {{< cite "gangidi-sigcomm24" "§4.2" >}}. The cost falls on the RNIC, which holds more queue pairs for the same work ([QP Caching](/qp/qp-caching)).

Sending each packet of a queue pair over a different path would balance perfectly and break the ordering. An RNIC that supports it has to accept packets out of order, place their data directly, and track which ones are missing.

> [!CAUTION] Gotcha
> A link failure moves more flows than the ones that used it. A switch that divides the hash range evenly among the remaining links shifts the boundaries of all of them. Going from five links to four by removing the middle one moves 30% of flows {{< cite "rfc2992" "§2.2" >}}, although only 20% had to move. A flow that moves in mid-stream may have packets arrive out of order.

### Keeping the network from dropping packets

**Pause.** Go-Back-N makes loss expensive, so RoCEv2 networks usually try not to drop. Priority Flow Control (PFC) lets a switch or an RNIC tell its neighbor to stop sending one of eight priorities {{< cite "ieee-8021qbb" >}}. When an input buffer passes a threshold, a pause goes out. When it drains, sending resumes.

**Headroom.** Data already on the way keeps arriving after the pause is sent, and the buffer must have room for it. At 400 Gb/s over 300 meters of fiber, a round trip takes about 3 µs, and 150 KB can arrive in that time. The frames being sent at each end and the time to react add more. That space is needed for every port and every lossless priority, and it sits empty except during a pause.

This is why a network has few lossless classes. Microsoft's switches had 9 or 12 MB of shared buffer, and headroom left room for two lossless classes out of the eight {{< cite "guo-sigcomm16" "§2" >}}. Meta uses one {{< cite "gangidi-sigcomm24" "§5" >}}.

**Pause spreads.** A paused switch fills up and pauses its own neighbors. The diagram shows five steps between one congested ToR and the RNICs that feed it. Each step stops a priority on a whole link, so traffic for other hosts waits as well. Such a flow is called a victim: it slows down although nothing on its own path is congested {{< cite "dcqcn-sigcomm15" "§2.2" >}}.

**Pause can do damage.** Microsoft's paper describes two accidents:

- *A pause storm.* A faulty RNIC sent pauses without stopping. Its ToR paused the leaf switches, they paused the spines, and one broken card could block the whole network {{< cite "guo-sigcomm16" "§4.3" >}}.
- *A deadlock.* Switches waited for each other in a circle, and none could move. Routing that goes up and then down prevents such circles. But when a switch did not know which port led to an address, it flooded the packet to all of them, and the flooding broke the rule {{< cite "guo-sigcomm16" "§4.2" >}}.

Both networks run watchdogs against this. Microsoft's RNICs stop sending pauses once their own receive path has stalled for a while, and its switches stop treating the port as lossless {{< cite "guo-sigcomm16" "§4.3" >}}. Meta's switches look for a pause of more than 200 ms {{< cite "gangidi-sigcomm24" "§6" >}}.

> [!NOTE] Concept
> An RNIC is a full member of the lossless network. It obeys pauses, and it sends them when its own receive buffer fills, for instance because PCIe is slow. A slow host can therefore hold up a network that has no congestion of its own.

### Warning before it is full

**Marking.** A switch can also give notice early. Two bits in the IP header carry Explicit Congestion Notification (ECN), and a switch with a growing queue sets both {{< cite "rfc3168" "§5" >}}. The packet is delivered as usual. DCQCN, the congestion control scheme this book covers for RoCEv2, asks the switch to mark nothing below one queue length, everything above another, and a rising share in between {{< cite "dcqcn-sigcomm15" "§3.1" >}}.

The switch's part ends there. The receiving RNIC sees the mark and sends a Congestion Notification Packet ([CNP Generation](/congestion/cnp-generation)), and the sending RNIC lowers the rate of that queue pair ([The Rate Control State Machine](/congestion/the-rate-control-state-machine)).

**The two thresholds must be set together.** Marking should begin well before pausing does. If the pause comes first, the queue stops growing, nothing is marked, and no sender slows down. The network then runs on pauses alone.

| | PFC | ECN with DCQCN |
|---|---|---|
| Acts on | a priority on one link | one queue pair |
| Who reacts | the neighbor | the sender, across the network |
| How fast | one link's delay | a round trip, at least |
| If it is missing | packets are dropped | pauses spread |

**Not everyone uses both.** Microsoft ran DCQCN and kept PFC as the last defense {{< cite "guo-sigcomm16" "§2" >}}. Meta found that DCQCN brought its training jobs little and was hard to tune. Its 400 Gb/s clusters ran for more than a year on PFC, with the communication library limiting how much could be sent to one receiver at a time {{< cite "gangidi-sigcomm24" "§5" >}}.

> [!WARNING] Analogy
> PFC is the almost-full signal on a pipelined on-chip bus. It acts on the neighbor only, it takes effect several cycles late, and so the receiver needs spare entries for what is already on the way. It also stops everything behind it, whoever caused the problem. ECN is closer to a performance counter that software reads to place its work better. It is slow and approximate, but it reaches the source.

> [!TIP] Why
> Each mechanism stays simple because it ignores queue pairs. A switch would need a table of every connection that crosses it to pause or route them one by one, and that table would grow with the size of the network. The state is kept at the edge instead, where each RNIC holds only its own. Much of this book describes that state.

> [!IMPORTANT] Food for Thought
> Sixteen hosts each begin a transfer to the same receiver at the same moment, at full rate. How much data reaches the last switch before the first rate cut can take effect? Which of the three mechanisms in this chapter deals with it?

## Where the RNIC meets each one

| The network | Asks the RNIC to | Covered in |
|---|---|---|
| picks a path by hash | give each queue pair its own source port | [What Is RoCEv2](/overview/what-is-rocev2) |
| keeps a flow in order, except when a path changes | treat a gap as a loss | [PSN Check and Out-of-Order Arrival](/rx/psn-check-and-out-of-order-arrival) |
| still loses a packet now and then | send again from the gap | [Go-Back-N Retransmission](/reliability/go-back-n-retransmission) |
| pauses a priority | stop sending it, and pause the switch when its own receive buffer fills | this chapter |
| marks packets | notify the sender | [CNP Generation](/congestion/cnp-generation) |
| expects the sender to slow down | keep a rate for each queue pair | [Rate-Limiter Context](/congestion/rate-limiter-context) |

A network inside one rack can drop most of this: one tier, short cables and a single path. [Scale-Up vs Scale-Out](/scale-up/scale-up-vs-scale-out) begins there.

## References

The network measurements, the accidents and the watchdogs come from two operators' papers and describe their networks at the time. The collision odds assume eight flows placed independently on eight links. The headroom figure assumes 5 ns per meter of fiber and leaves out frame and reaction time. The advice that marking must come before pausing follows the DCQCN paper {{< cite "dcqcn-sigcomm15" "§4" >}}. The comparison with a bus and the reason for keeping connection state out of switches are this book's own.

{{< references >}}
