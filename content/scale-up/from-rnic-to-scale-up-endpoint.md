---
title: "From RNIC to Scale-Up Endpoint"
weight: 12
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "Take the RNIC block diagram and design for one rack instead of a data center. Three blocks survive almost unchanged, three shrink, and the rest have no work left to do or move somewhere else."
prev: /scale-up/job-ids-and-memory-protection
homeSummary: "Which RNIC blocks stay, which shrink, and which have no work left."
metaDescription: "Which RDMA NIC blocks a scale-up endpoint keeps, shrinks or drops: queue pairs, memory keys, replay buffer, rate limiter, DMA engine and completion queues."
seoTitle: "What an RDMA NIC Has to Change to Become a Scale-Up Endpoint"
---

## Overview

This chapter walks the RNIC's master block diagram and asks of each block what a scale-up endpoint does with it. The packet path survives: something still has to build packets, number them and check them. Most of the rest of an RNIC exists to serve many applications across a large shared network, from a separate device. An endpoint built into the accelerator, in a network one switch deep, needs little of it.

## Block diagram

![The RNIC master block diagram recolored for a scale-up endpoint. TX Packet Build, RX Parser and RX PSN Check are indigo: they stay. WQE Fetch and TX Scheduler, the QP Table, and the Replay Buffer are amber: they stay in a smaller form. The QP Cache, MR and Key Table, Key Cache, Rate Limiter, CNP Generation, DMA Engine, PCIe Host Interface, System IOMMU, CQE Generation, CQ Storage and the host blocks are faded: they leave the endpoint.](/images/scale-up/12-from-rnic-to-scale-up-endpoint-block.svg)

## Deep walkthrough

**Stays: build, parse, check.** Both endpoints number packets per connection, accept only the expected number, and recover with Go-Back-N when they recover at all. [PSN Check and Out-of-Order Arrival](/rx/psn-check-and-out-of-order-arrival) describes logic that a SUE-T receiver also has: an unexpected number draws a NACK, and packets are dropped until the expected one arrives {{< cite "sue-t-v1" "§7" >}}. Where an RNIC sends one NAK for a gap, this receiver sends one for each packet behind it {{< cite "uec-v11" "§3.5.21.1" >}}. Packet build gains the packing step and loses the IP and UDP headers when it runs over ESUN.

**Shrinks: the front of the transmit pipeline.** An RNIC reads descriptors from host memory because the host is across a PCIe link. Here the command arrives with its address and data over an on-chip interface, AXI or a FIFO with credits {{< cite "sue-t-v1" "§8.2" >}} ([The Command Interface](/scale-up/the-command-interface)). There is no doorbell, no descriptor to fetch and nothing to prefetch. The scheduler remains, and so do queues, sorted by destination as [Packing Small Transactions](/scale-up/packing-small-transactions) describes.

**Shrinks: queue pairs become connections.** A queue pair belongs to an application, so the number of them grows with processes as well as peers. A SUE-T connection joins two accelerators {{< cite "sue-t-v1" "§7.5.1" >}}, and everything sent to a peer in one traffic class can share it. The state is small too: the next sequence number, the last acknowledged one, timers, and the like. When there are more peers than connections, the endpoint opens and closes connections as traffic moves. SUE-T's example is 1,000 connections for 8,000 accelerators {{< cite "sue-t-v1" "§7.8" >}}.

That is a different answer to the problem in [QP Caching](/qp/qp-caching). An RNIC keeps every queue pair alive in host memory and caches the busy ones. SUE-T describes no backing copy for connections. One that has been closed to make room is set up again when next needed, as [Connections Between Accelerators](/scale-up/connections-between-accelerators) describes.

> [!CAUTION] Gotcha
> Sharing a connection shares its failures. An RNIC confines an error to one queue pair, as [Single-QP Error Handling](/qp/single-qp-error-handling) explains. When a scale-up connection closes in error, every user of that peer and traffic class can lose commands sent after the fault.

**Shrinks, or goes: the replay buffer.** Retransmission is optional. With it, the endpoint holds a copy of each command and its data until they are acknowledged. An RNIC usually needs only a reference, because the data is still in the application's memory ([The Replay Buffer](/reliability/the-replay-buffer)). Without it, the endpoint saves the buffer and trusts Link Layer Retry to repair damaged packets {{< cite "sue-t-v1" "§7.5" >}}. The loss of one packet is then fatal: the connection must be closed in error {{< cite "uec-v11" "§3.5.22.1.1" >}}. [Reliability Without a Replay Buffer](/scale-up/reliability-without-a-replay-buffer) weighs the two.

**Moves out: keys, permissions and translation.** An RNIC checks every remote access against a registered region and its `rkey`. The Unified Local request has no key field. It carries an address and an 8-bit job identifier. The receiver must check the identifier, although the specification also has an option to open a buffer to any job {{< cite "uec-v11" "§3.4.4.1.4, §3.4.4.2" >}}. Finer protection is outside the transport {{< cite "uec-v11" "§3.4.2.3" >}}, and SUE-T leaves memory registration and protection domains outside the endpoint as well {{< cite "sue-t-v1" "§7.1" >}}. Translation may be done by the accelerator, or by the endpoint as it builds the request, with the help of a translation service such as an IOMMU that SUE-T does not define {{< cite "sue-t-v1" "§6, §7.1" >}}. The work has not vanished. Most of it has moved into the accelerator's memory system, as [Job IDs and Memory Protection](/scale-up/job-ids-and-memory-protection) explains.

A request that fails one of these checks comes back as an error for that command alone, and the connection stays open {{< cite "uec-v11" "§3.4.6.4.2" >}}. On an AXI interface the far side's error responses are carried back as vendor-defined codes {{< cite "sue-t-v1" "§8.4.2.2" >}}. In an RNIC, the same mistake [stops the whole queue pair](/mr/permission-and-bounds-violations).

**Moves out: the DMA engine and the PCIe interface.** An RNIC's DMA engine gathers a message from scattered buffers across PCIe. The scale-up endpoint is handed data on one side and issues ordinary reads and writes on the accelerator's bus on the other. No scatter-gather list reaches it.

**Goes: completion queues.** An RNIC reports completion by writing an entry into a queue in memory, which software polls. An AXI write already has a place for its result: the write response. In SUE-T's operational mode the endpoint returns that response when the acknowledgement arrives {{< cite "sue-t-v1" "§7.1.2" >}}. An implementation may also answer earlier, before the write has reached the far memory, and report fewer errors as a result {{< cite "sue-t-v1" "§8.4.3" >}}, a choice covered in [What an Acknowledgement Means](/scale-up/what-an-acknowledgement-means). The target is told nothing, exactly as with a plain RDMA WRITE, so software that needs to know must arrange it, for example by having the sender write a flag.

> [!TIP] Why
> Completion queues exist because an RNIC and its software run at different times: the application posts work, goes away, and checks later. A load or store has its issuer waiting on the bus. Once the endpoint is addressed like memory, the bus protocol already does the bookkeeping that work queues and completion queues were invented for.

**Goes: congestion control.** The rate limiter and [CNP Generation](/congestion/cnp-generation) manage queues that build up deep inside a multi-tier network. SUE-T does not require congestion control with a single switch hop, and relies on PFC or credits to hold back senders {{< cite "sue-t-v1" "§7.5" >}}. This is the removal most tied to network size. For three switch hops SUE-T suggests adding it back, and leaves the details to future work {{< cite "sue-t-v1" "§7.5" >}}.

**Goes: two-sided operations.** Unified Local supports writes, reads and [atomics](/scale-up/operations) {{< cite "uec-v11" "Table 3-1" >}}. The profile does not require SEND, so there need be no [receive queue](/rx/the-receive-queue-descriptor-and-ring) and no case of one running empty. The far endpoint can still turn a packet away because it has no connection or buffer free. The sender is expected to retry, if it kept the data {{< cite "uec-v11" "§3.5.12.7" >}}.

**SUE-T's two examples show the range.** Both come from the specification {{< cite "sue-t-v1" "§7.8" >}}:

| | SUE-lite | SUE-full |
|---|---|---|
| Retransmission | none; relies on link-level retry | Go-Back-N |
| Operations | writes only | not restricted in the example |
| Acknowledgement means | the command was delivered | the far accelerator answered |
| Connections | not stated | dynamic |
| Chosen for | smallest area | wire efficiency and reliability |

> [!CAUTION] Gotcha
> SUE-lite is smaller than the profile it builds on. Ultra Ethernet requires a Unified Local endpoint to support reads and both kinds of atomic as well as writes {{< cite "uec-v11" "Table 3-1" >}}. A write-only endpoint can use the profile's packet formats without meeting the profile, so "based on Unified Local" does not tell you which operations a peer accepts.

## One store, end to end

The blocks that remain work together like this. The flow follows one store through an endpoint that has both optional parts, a retransmit buffer and operational ACKs.

{{< flow "scale-up-walk" >}}

## Block by block

| RNIC block | In the scale-up endpoint |
|---|---|
| WQE Fetch / TX Scheduler | command interface, per-destination queues, packing scheduler |
| TX Packet Build | stays, with packing and a shorter fabric header |
| QP Table | a small table of connections, one per peer and traffic class |
| QP Cache | gone: connections are opened on demand, not cached |
| MR / Key Table, Key Cache | outside: a job identifier check remains |
| Replay Buffer / Retry Timer | optional |
| Rate Limiter, CNP Generation | gone while the network is one switch deep |
| DMA Engine | the accelerator's own bus |
| PCIe Host Interface, System IOMMU | an on-chip interface; translation in the accelerator, or through a service the endpoint calls |
| RX Parser, RX PSN Check | stay, with unpacking added |
| CQE Generation, CQ Storage, Event | a response on the bus |

## References

What the endpoint contains comes from SUE-T, and what its protocol requires from Ultra Ethernet. Neither document compares itself with an RNIC. The block-by-block mapping is this book's own reading of them against the architecture its RDMA chapters describe, and neither source gives area figures, so none appear here.

{{< references >}}
