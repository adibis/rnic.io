---
title: "Scale-Up vs Scale-Out"
weight: 1
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "An accelerator sits on two networks. One reaches the whole data center and moves large buffers. The other reaches the rack and carries individual loads and stores. The same transport can run on both, but each job asks for a different endpoint."
next: /scale-up/who-defines-what
homeSummary: "Two networks, two jobs, and what each asks of its endpoint."
metaDescription: "Scale-up vs scale-out networks for AI accelerators: distance, round trip, transaction size and scale, and what each one asks of the endpoint hardware."
seoTitle: "Scale-Up vs Scale-Out Networks: What Each Asks of the Endpoint"
---

## Overview

Scale-out and scale-up name two jobs, not two protocols. A scale-out network joins machines across a data center, and its endpoint is an RNIC. A scale-up network joins the accelerators inside a rack or pod, and its endpoint is part of the accelerator. Both move bytes into another device's memory without involving software there. They differ in how far the bytes travel, how many endpoints share the network, and how many bytes move at a time. Those three differences decide what the endpoint hardware has to contain.

## Block diagram

![Two panels, each showing one write from accelerator A to accelerator B. On the left, scale-out: accelerator A posts a work request over PCIe to a separate RNIC, which sends RoCEv2 across two or three tiers of IP-routed Ethernet switches to a second RNIC, which writes accelerator B's memory over PCIe. On the right, scale-up: accelerator A's cores issue a store over the on-chip bus to an endpoint that is part of the accelerator, which sends packed stores across one tier of Ethernet switches using ESUN to the endpoint inside accelerator B.](/images/scale-up/01-scale-up-vs-scale-out-block.svg)

## Deep walkthrough

**Why one accelerator needs two networks.** Training splits a model in several ways at once, and the splits do not communicate alike. Splitting the data or the layers produces traffic that tolerates a slower network. Splitting individual operations, called tensor parallelism, is the split most sensitive to latency and bandwidth, so it is placed on the fast local network and the others on the global one {{< cite "uec-v11" "§1.3.1.5" >}}. The fast network can be fast because it is small. Its links are 5 to 10 meters long, against up to 150 for scale-out, and it joins hundreds of endpoints, where a scale-out network may join 256 thousand {{< cite "uec-v11" "Table 1-1" >}}.

**What is being moved: a buffer or a memory access.** An application hands an RNIC a description of a transfer. It writes a Work Request into a queue, rings a doorbell, and the adapter fetches the descriptor and then the data ([The Send Queue Ring](/tx/the-send-queue-ring)). That setup is worth paying for a large buffer. A scale-up endpoint is handed the memory access itself: a load, a store or an atomic, with its address and any data, arriving from the accelerator over an interface such as AXI. SUE-T, the Open Compute Project (OCP) specification for this kind of endpoint, scopes each transaction to at most 256 bytes and expects the accelerator to break larger operations up {{< cite "sue-t-v1" "§4, §6" >}}. Its AXI interface is more generous and accepts bursts of up to 4 KB {{< cite "sue-t-v1" "§8.4.2.2" >}}. The document does not reconcile the two figures; this book uses 256 bytes as the typical case.

> [!NOTE] Concept
> A scale-out endpoint is told about a transfer and goes to get it. A scale-up endpoint is given the memory transaction and forwards it.

**The same write, counted in headers.** A 4 KB RoCEv2 write in one packet spends 78 bytes on headers and checksums, about 2% of the frame. A 64-byte write spends the same 78 bytes, and they are then more than half of the frame.

| One RoCEv2 WRITE over IPv4 | Bytes |
|---|---|
| Ethernet header and frame check sequence | 14 + 4 |
| IPv4 and UDP | 20 + 8 |
| Base Transport Header | 12 |
| RETH: remote address, `rkey`, length | 16 |
| Invariant CRC | 4 |
| **Total** | **78** |

The total is this book's own sum of the fields in [What Is RoCEv2](/overview/what-is-rocev2), without the preamble or the gap between frames. A shorter header helps only so far, because some header is always there. The larger saving is to share one header among several transactions. SUE-T packs up to 16 into a packet {{< cite "sue-t-v1" "§7.3" >}}. A RoCEv2 packet carries one operation, or a piece of one, so sixteen scattered stores are sixteen packets.

**Distance sets how much must be in flight.** A sender that waits for each reply before issuing the next transaction is limited by the round trip, not the link. SUE-T targets a round trip under 2 microseconds through one switch {{< cite "sue-t-v1" "Table 1" >}}. One 256-byte store per round trip is 128 MB/s, on a port that can carry 100 GB/s. Filling an 800 Gb/s port at that distance takes about 200 KB in flight, or roughly 780 such stores. Ultra Ethernet plans for up to 10 microseconds each way in a large training cluster {{< cite "uec-v11" "Table 1-2" >}}. At that 20-microsecond round trip, the same port needs 2 MB.

Data in flight may have to be sent again, so somebody must still have it. An RNIC can leave it in the application's buffer and keep only a reference, as [The Replay Buffer](/reliability/the-replay-buffer) describes. A scale-up endpoint received the data over a bus and has no such buffer to go back to. If it is to retransmit, it must keep a copy, and the short round trip is what makes a copy affordable: 200 KB per port and not 2 MB.

**One switch removes some problems and leaves others.** With a single switch between any two endpoints, and each connection kept on one path, packets arrive in the order they were sent {{< cite "uec-v11" "§3.5.21.1" >}}. The receiver does not need to track gaps. SUE-T chooses ordered delivery with Go-Back-N for this reason and says the choice saves area {{< cite "sue-t-v1" "§7.5" >}}. It also leaves congestion control out of single-switch networks {{< cite "sue-t-v1" "§7.5" >}}, so the rate limiter that occupies [a whole section of the RDMA book](/congestion/) has no counterpart there.

A short network is still a network. Two senders can target one receiver, so the switch still needs a way to push back, and SUE-T requires either Priority Flow Control or credits to keep it from dropping packets {{< cite "sue-t-v1" "§7.5" >}}. A load still needs its data returned, and a store still needs something to say it arrived.

> [!CAUTION] Gotcha
> Link-level retry does not replace the transport. It repairs a packet damaged on one link. It cannot say that a store reached the far accelerator's memory, and it cannot return the data a load asked for. Those answers have to come from the other endpoint.

**The same transport can do both jobs.** Nothing stops RoCEv2 from running inside a rack. Meta's Tahan system joins 16 accelerators through four Ethernet switches, and it reuses the lossless RoCE transport, routed IPv6 included, from Meta's scale-out network {{< cite "meta-ocp26" >}}. What that buys is one transport and one set of tools for both networks. What it costs is the 78 bytes above, or 98 with IPv6, on every small transaction.

The specialized answer splits the work in two. ESUN, also from OCP, covers the fabric: it replaces the IP header with a 4-byte one {{< cite "esun-v1" "§5.1.2, §5.2" >}} and leaves the endpoints to work out what a packet is for {{< cite "esun-ieee-overview" "slide 11" >}}. The endpoint then needs a transport of its own. SUE-T uses Ultra Ethernet's Unified Local profile, which was written for wire efficiency and small reads and writes {{< cite "uec-v11" "§1.1.2" >}}.

> [!TIP] Why
> A general endpoint and a specialized one carry opposite risks. An RNIC carries routing, congestion control and per-application connections into a rack that may need none of them, and pays in header bytes and silicon. A scale-up endpoint drops them and saves both, but it depends on the network staying small, lossless and one switch deep. SUE-T leaves congestion control for multi-tier networks to future work. That is the trade: each block removed depends on an assumption about the network, and the assumption has to keep holding.

## Comparison

| | Scale-out | Scale-up |
|---|---|---|
| Joins | machines across a data center | accelerators in a rack or pod |
| Endpoints on the network | up to 256 thousand | 100 to 1,000 |
| One-way delay required | under 10 µs | under 1 µs |
| Longest link | 150 m | 5 to 10 m |
| Switching | two or three levels | one switch stage, or a full mesh |
| Links per accelerator | 1 or 2 | many |
| Unit of work | a message, often large | a load, store or atomic |
| Endpoint | an RNIC | a block inside the accelerator |
| Ethernet fabric | IP and UDP | ESUN, or IP and UDP |
| Transport in this book | RoCEv2 | Ultra Ethernet Unified Local |

The rows from endpoints to links per accelerator are the Ultra Ethernet specification's picture of networks around 2024 {{< cite "uec-v11" "Table 1-1" >}}. Scale-up limits are already moving. For 2026 and later the same specification plans for local networks of 32 to 4,000 ports and under 5 µs one way {{< cite "uec-v11" "Table 1-2" >}}, and SUE-T sizes its endpoint for up to 16 thousand accelerators {{< cite "sue-t-v1" "Table 1" >}}.

## The two endpoints, layer by layer

The same comparison from the silicon's side. Each row links to where this site covers it.

| | Scale-out: RNIC with RoCEv2 | Scale-up: SUE-T over ESUN |
|---|---|---|
| Work arrives as | a descriptor the RNIC fetches ([Send Queue](/tx/the-send-queue-ring)) | a bus transaction ([Command Interface](/scale-up/the-command-interface)) |
| Operations | SEND, WRITE, READ, two atomics ([Operation Catalog](/overview/operation-catalog/)) | write, read, many atomics ([Operations](/scale-up/operations)) |
| Connection | queue pair, set up by software ([QP Context](/qp/qp-context)) | opened by the first packet ([Connections](/scale-up/connections-between-accelerators)) |
| Memory protection | `rkey` for each region ([Key Table](/mr/the-key-table)) | job identifier ([Job IDs](/scale-up/job-ids-and-memory-protection)) |
| Loss recovery | Go-Back-N, data read again from host memory ([Go-Back-N](/reliability/go-back-n-retransmission)) | Go-Back-N from a copy, or none ([Reliability](/scale-up/reliability-without-a-replay-buffer)) |
| Congestion control | a rate limiter for each queue pair, such as DCQCN ([Congestion Control](/congestion/)) | not required with a single switch |
| Completion | an entry in a queue that software polls ([CQE Generation](/cq/cqe-generation)) | a response on the bus ([What an ACK Means](/scale-up/what-an-acknowledgement-means)) |
| Headers on one small write | 78 bytes | 50 bytes for one, about 11 each for 16 in a packet ([Packing](/scale-up/packing-small-transactions)) |
| Network | routed, with many paths ([Scale-Out Fabric](/overview/the-scale-out-fabric)) | one switch ([Scale-Up Fabric](/scale-up/the-scale-up-fabric)) |
| Physical part | a separate adapter on PCIe | a block on the accelerator's own chip |
| Status in December 2026 | in production for a decade | specifications published in 2026; this book knows of no announced chip that implements SUE-T |

RoCEv2's decade is dated from Microsoft's account of running it at scale {{< cite "guo-sigcomm16" >}}. Proprietary scale-up networks have been in production for years as well. [Who Defines What](/scale-up/who-defines-what) says where they fit.

## References

The network characteristics come from the Ultra Ethernet specification and the endpoint's scope from SUE-T. The description of ESUN comes from its Base Specification. The header total, the bytes in flight and the number of outstanding stores are this book's own arithmetic, not published measurements.

{{< references >}}
