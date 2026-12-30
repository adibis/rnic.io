---
title: "The Command Interface"
weight: 4
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "An RNIC fetches its work from a queue in memory. A scale-up endpoint is handed its work over an on-chip bus, one memory transaction at a time, and gives the answer back the same way."
prev: /scale-up/the-scale-up-fabric
next: /scale-up/operations
homeSummary: "How a load or store enters the endpoint, over AXI or a FIFO with credits."
metaDescription: "The accelerator-side interface of a scale-up endpoint: AXI4 signal mapping, a credited FIFO, flow control, response codes and bus width arithmetic in SUE-T."
seoTitle: "SUE-T Command Interface: AXI and FIFO Signals Explained"
---

## Overview

The command interface is where the accelerator meets the endpoint. It accepts loads, stores and atomics from the accelerator's on-chip network, turns each one into a request the transport can carry, and returns the answer when there is one. At the far end the same block does the reverse: it takes requests that arrived from the network and issues them on its own accelerator's bus. SUE-T gives two example interfaces, AXI4 and a FIFO with credits, and expects designers to use them directly or adapt them {{< cite "sue-t-v1" "§8.2" >}}.

## Locator

![The scale-up endpoint's master block diagram with the command interface highlighted. It sits between the accelerator's cores and memory on the left and the transmit queues and unpacker on the right.](/images/scale-up/04-the-command-interface-locator.svg)

## Block diagram

![Inside the command interface. An outgoing command is accepted if there is room, its accelerator ID selects a transmit queue and a network address, its address is optionally translated, and a request is built for the transmit queues. In the other direction, a remote command from the receive path is issued as a read or write on this accelerator's bus, and a return code is decoded to answer the original command.](/images/scale-up/04-the-command-interface-block.svg)

## Deep walkthrough

**The command arrives with everything in it.** An RNIC learns about work from a doorbell, then reads a descriptor and then the data, all across PCIe ([The Send Queue Ring](/tx/the-send-queue-ring)). Here the accelerator drives the operation, the address, the length, the destination and any write data onto wires. The endpoint has nothing to fetch. It has one decision to make on arrival: is there room?

**Room is promised before it is used.** On the FIFO interface the endpoint gives out credits, and the accelerator sends a command only when it holds one. Credits are kept for each pair of destination and virtual channel, and the total rate is limited as well {{< cite "sue-t-v1" "§8.4.1" >}}. The split by destination matters. With a single pool, commands for one peer that has stopped answering would fill the buffer and block commands for all the others.

**The FIFO, signal by signal.** SUE-T lists these from the accelerator to the endpoint {{< cite "sue-t-v1" "Table 2" >}}. A similar set runs the other way, without an error signal {{< cite "sue-t-v1" "Table 3" >}}.

| Signal | Bits | Meaning |
|---|---|---|
| `tx_valid` | 2 | nothing, a command, or a command with data |
| `tx_cycle` | 4 | which data cycle this is, up to 16 |
| `tx_vc` | 2 | virtual channel |
| `xpuid` | 10 to 16 | the remote accelerator |
| `tx_control` | M, chosen by the designer | command, length and anything else to carry |
| `tx_data` | N, chosen by the designer | up to 256 bytes over several cycles |
| `tx_err` | 1 | the data is known to be damaged |
| `tx_credit` | 6, output | credits returned, for each virtual channel |
| `tx_reset_in`, `tx_reset_out` | 1 each | clear the FIFO and its credits; the endpoint is in reset |

**How wide the data path has to be.** With a 256-bit bus, a 256-byte store takes 8 cycles {{< cite "sue-t-v1" "Table 2" >}}. The width also sets the clock. One 800 Gb/s port moves 100 GB/s, so a 32-byte bus must run at 3.1 GHz to fill it, and a 64-byte bus at 1.6 GHz. That counts data only. SUE-T's example instance drives 1.6 Tb/s {{< cite "sue-t-v1" "§5" >}} and needs twice that. The command interface is therefore a wide structure even though each command is small.

**On AXI, the transaction ID names the destination.** AXI has no signal for "which accelerator". SUE-T uses the 16-bit transaction ID, `AxID`, for that, and the endpoint maps it to a connection and back {{< cite "sue-t-v1" "§8.4.2.2" >}}. The choice fits AXI's ordering rule. AXI keeps transactions with the same ID in order, with reads and writes ordered separately, and a connection keeps its packets in order too.

| AXI signal | What SUE-T does with it {{< cite "sue-t-v1" "§8.4.2.2" >}} |
|---|---|
| `AxADDR`, 60 bits | carried as the request's address |
| `AxID`, 16 bits | selects the connection; not sent |
| `AxUSER`, 0 to 128 bits | carried unread in the request's extension header |
| `AxLEN`, `AxSIZE` | local; the request carries a byte length |
| `WSTRB` | must describe one unbroken run of bytes; anything else is a local error |
| cache, protection, region and QoS attributes | not carried, unless the application puts them in `AxUSER` |

> [!CAUTION] Gotcha
> AXI allows a write with scattered byte enables, and a store that updates every other byte is legal on the bus. SUE-T's request has an address and a length and nothing to describe holes. Such a write has to be split into several before it reaches the endpoint, or it fails there without reaching the network.

**Reads and writes are all that AXI4 offers.** An atomic has to be disguised as one or the other. SUE-T suggests mapping a fetching atomic to a read and a non-fetching one to a write, with the atomic's opcode and data type in `AxUSER` {{< cite "sue-t-v1" "§8.4.2.2" >}}. It stays disguised on the wire. The endpoint sends only Ultra Ethernet's read, write and response opcodes {{< cite "sue-t-v1" "§8.4.2.2" >}}, so the two accelerators must agree on what the extension header means, and the profile's own atomic operations ([Operations](/scale-up/operations)) are not used.

> [!CAUTION] Gotcha
> With operational ACKs, an endpoint that retransmits repeats a read when the data is lost on the way back. It cannot tell that this read is an atomic in disguise, so a lost answer could make the far accelerator add twice. The target has to recognize the repeat, or fetching atomics have to travel over connections that do not retransmit. Delivery ACKs avoid the problem if both ends retransmit: the answer is then a packet of its own, and the far endpoint resends it without repeating the read.

An AXI read has no data channel in the outgoing direction, so the operand of a fetching atomic must fit in `AxUSER` as well, beside the opcode and the type. At most 16 bytes are there. A 4-byte add fits easily, and so does a 4-byte compare-and-swap. An 8-byte compare-and-swap does not: its two operands fill all 16 bytes and leave no room for the opcode and the type.

**Burst length runs into packet length.** An AXI burst may be up to 4 KB and may not cross a 4 KB boundary {{< cite "sue-t-v1" "§8.4.2.2" >}}. A request cannot span packets, since nothing in its header says which part of a command it holds. So an endpoint that accepts 4 KB bursts needs a payload limit of at least 4 KB. At a 2 KB limit, something in front of it has to cut the burst in two.

**Finding the destination.** The accelerator ID picks a transmit queue, and the queue leads to a connection. The ID is not a network address, so the endpoint looks that up in a table configured in advance: a MAC address over ESUN, or an IP address over UDP. Ultra Ethernet's own fabric header can carry the ID directly {{< cite "sue-t-v1" "§8.3" >}}.

**Translating the address, or not.** The address in a request is interpreted by the far side. It may already be what the far side expects, or the endpoint may translate it on the way out, with help from a service such as an IOMMU that SUE-T leaves undefined {{< cite "sue-t-v1" "§6, §7.1" >}}. A translation that misses takes time, and commands behind it for the same peer must wait to stay in order. [IOTLB Misses](/system-iommu/iotlb-miss-latency) covers the same stall in an RNIC.

**The answer.** For a command that came from this accelerator, the interface produces the bus response that closes it. Transport return codes map to AXI ones {{< cite "sue-t-v1" "§8.4.2.2" >}}:

| AXI response | Return code on the wire |
|---|---|
| `OKAY` | success |
| `SLVERR`: the target failed | vendor defined, number 0 |
| `DECERR`: no such address | vendor defined, number 1 |
| `EXOKAY`: exclusive access succeeded | not supported |

Exclusive access is AXI's way to build a lock from a load and a store. Without it, a lock on remote memory needs an atomic operation.

The mapping covers answers the far side sent. SUE-T does not say what the bus sees when there is no answer, because the connection closed in error. An AXI manager cannot cancel a transaction it has issued, so the endpoint has to answer with something, and an error response is the reasonable choice.

**Issuing a remote command.** At the far end the interface is the one that starts transactions. It drives reads and writes into its own accelerator, collects the responses, and passes them to whichever kind of acknowledgement is in use ([What an Acknowledgement Means](/scale-up/what-an-acknowledgement-means)). The connection tells it which accelerator the command came from, and it presents that as the transaction ID {{< cite "sue-t-v1" "§8.4.2.2" >}}.

**The other interface.** Configuration does not travel with commands. A separate management interface holds the endpoint's registers, and SUE-T gives an AXI target as an example. It may also let software send and receive whole control packets, with no delivery guarantee {{< cite "sue-t-v1" "§8.1" >}}. That is how a routing or discovery agent could talk to the network through the same port.

> [!WARNING] Analogy
> The command interface resembles the boundary between a CPU core and its cache controller more than the one between a CPU and a NIC. The core issues a load and waits. Whether the data comes from the cache, from DRAM or from another socket is settled behind the boundary.

> [!TIP] Why
> A queue in memory lets software post work quickly and forget it, at the cost of a fetch. That suits a processor on the other side of PCIe, which would lose microseconds if it waited for every remote access. An accelerator on the same die can hand over 256 bytes in a few nanoseconds. Writing a descriptor first, so that the endpoint could read it back, would only add delay.

> [!IMPORTANT] Food for Thought
> Credits are given per destination and channel. With 1,024 peers and 2 channels, how many credits can each pair hold if the endpoint buffers 256 KB in all? What does that do to a program that sends everything to one peer?

**What happens next.** The interface has built a request. [Operations](/scale-up/operations) looks at what a request can ask for, and at the header that asks.

## References

The signals, the AXI mapping and the response codes are SUE-T's. The order of the stages in the block diagram, the clock arithmetic, the limits on atomics carried over AXI and the risk of repeating one, the link between burst length and packet length, and the need for an error response when a connection fails are this book's reasoning. On the FIFO, SUE-T says that credits are kept for each destination and channel, but the credit signal it lists has only a field for each channel, so how the destination is conveyed is open. SUE-T also lists `AxPENDING` and `AxCREDIT` among the local AXI signals without saying what a credit counts, so this chapter describes credits only for the FIFO interface.

{{< references >}}
