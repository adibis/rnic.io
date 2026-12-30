---
title: "Who Defines What"
weight: 2
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "ESUN, Ultra Ethernet and SUE-T are often listed as competitors. They mostly stack. One defines the fabric header, one defines the transport, and one defines the block that puts both inside an accelerator."
prev: /scale-up/scale-up-vs-scale-out
next: /scale-up/the-scale-up-fabric
homeSummary: "ESUN, Ultra Ethernet and SUE-T, layer by layer, with RoCEv2 beside them."
metaDescription: "ESUN vs SUE-T vs Ultra Ethernet Unified Local vs RoCEv2: which document defines the fabric header, the transport and the endpoint in a scale-up network."
seoTitle: "ESUN, SUE-T and Ultra Ethernet: Who Defines What"
---

## Overview

Three names come up whenever Ethernet is used for scale-up: ESUN, SUE-T and Ultra Ethernet. They are documents from two organizations, and each covers a different part of one stack. ESUN defines what the switches see. Ultra Ethernet's Unified Local profile defines what the two endpoints say to each other. SUE-T defines the endpoint itself, and borrows its protocol from the other two.

## Block diagram

![A grid with five rows (accelerator interface, operations, reliability, fabric header, link) and three columns. RoCEv2 as Tahan runs it: work queues from verbs and vendor hardware, IBTA operations, IBTA sequence numbers with Go-Back-N, IPv6 and UDP, and PFC. SUE-T over ESUN: an AXI or credited FIFO interface defined by SUE-T, Unified Local requests and RODL reliability defined by Ultra Ethernet, the 4-byte ESUN header, and link-level retry with PFC or credits. Ultra Ethernet alone: an unspecified accelerator interface, the same requests and reliability, the UFH header carried inside the MAC header, and the same link features.](/images/scale-up/02-who-defines-what-block.svg)

## Deep walkthrough

**ESUN: the fabric header.** ESUN replaces the 20 to 40 bytes of IP header with 4 bytes of its own, after an ordinary Ethernet header {{< cite "esun-v1" "§5.1.2" >}}. Switches still forward on the Ethernet destination address, from tables that are configured and not learned {{< cite "esun-v1" "§6.2" >}}. The 4 bytes bring back the parts of IP that are lost with it {{< cite "esun-v1" "§5.2" >}}:

| Field | Bits | Purpose |
|---|---|---|
| Revision | 2 | identifies the header version |
| F | 1 | says that the flow label is valid |
| Class of service | 3 | chooses a queue |
| ECN | 2 | marks congestion, encoded as in IP |
| Flow label | 16 | set by the sender; switches hash it to spread flows over parallel paths |
| TTL | 4 | lowered by each switch; at zero the packet is discarded |
| UD | 2 | user defined: carried for the transport at the two ends |
| Reserved | 2 | none |

An EtherType of ESUN's own marks the header as present; Revision 1.0 was published before its value had been assigned {{< cite "esun-v1" "§5.1.2" >}}.

No field says what comes after the header. IP has a protocol number and UDP has a port; ESUN has neither, and its authors expect the endpoints to do any further demultiplexing themselves {{< cite "esun-ieee-overview" "slide 11" >}}. SUE-T accepts the consequence: over ESUN, the presence of its transport is inferred from network-wide configuration {{< cite "sue-t-v1" "§8.3" >}}.

> [!CAUTION] Gotcha
> An ESUN packet does not identify its transport. If two transports shared one ESUN fabric, nothing in the fabric header would tell a receiver which one a packet belongs to. The whole network has to agree in advance.

**Ultra Ethernet: the transport.** Ultra Ethernet defines one transport with four profiles. Three serve scale-out AI and HPC networks. The fourth, Unified Local, is for local networks and supports writes, reads and atomics {{< cite "uec-v11" "§1.1.2, Table 3-1" >}}. It supplies two things an endpoint cannot do without:

- **A request format.** The header for a write or a read is 12 bytes. It carries the operation, a length, an 8-bit job identifier and a 60-bit address {{< cite "uec-v11" "Table 3-12" >}}. There is no queue pair number and no `rkey`.
- **A reliability protocol.** It is called RODL, for reliable ordered delivery on local networks. It numbers packets, acknowledges them, and recovers with Go-Back-N. An implementation may leave retransmission out and rely on the links instead {{< cite "uec-v11" "§3.5.7.3, §3.5.22" >}}.

The same specification defines the two link features a lossless scale-up fabric leans on: Link Layer Retry, and credit-based flow control as an alternative to PFC {{< cite "uec-v11" "§5.1, §5.2" >}}. It also has a fabric header of its own. The Unified Forwarding Header, or UFH, reuses the 12 bytes of the Ethernet MAC addresses to hold the fields a switch needs {{< cite "uec-v11" "§5.4.3" >}}. UFH and ESUN answer the same question in different ways. Ultra Ethernet's text never mentions ESUN. ESUN mentions Ultra Ethernet, but only for the link features {{< cite "esun-v1" "§5.3.2" >}}.

**SUE-T: the endpoint.** Ultra Ethernet stops at the wire. It leaves the hardware interface at the endpoint out of scope {{< cite "uec-v11" "§1.1.2" >}} and specifies no interface above the Unified Local profile {{< cite "uec-v11" "§3.4.1.2" >}}. SUE-T starts there. It defines how an accelerator hands over a command, how commands wait in queues and share packets, how they map to connections, and which parts an implementer may leave out. For the protocol it points to Ultra Ethernet, and for the fabric it accepts any of three: ESUN, UFH, or UDP over IP {{< cite "sue-t-v1" "§6, §8.3" >}}.

> [!NOTE] Concept
> SUE-T is not a transport protocol. It is a design for an endpoint whose transport protocol is Ultra Ethernet's Unified Local profile.

**RoCEv2 fills the same rows.** The left column of the diagram is a complete scale-up stack as well. Meta's Tahan runs one, on routed IPv6 with PFC {{< cite "meta-ocp26" >}}. RoCEv2 is not a transport for ESUN, though. It is defined to ride on UDP and IP, and ESUN takes the place of IP. Meta plans ESUN as the data plane for a later generation {{< cite "meta-ocp26" >}} without saying which transport will run over it.

**Where NVLink and UALink fit.** They are alternatives to a whole column of the diagram and not to one row. Ultra Ethernet's own list of scale-up interconnects names NVLink, XGMI, Xe Link, switched PCIe and CXL {{< cite "uec-v11" "§1.5.1.3" >}}. None of these is split across an Ethernet fabric document and a separate endpoint document. The split follows from building on Ethernet, where a switch is expected to forward traffic for endpoints it knows nothing about.

| | Defined by | Switch | Status in December 2026 |
|---|---|---|---|
| NVLink | NVIDIA | NVIDIA's own | in production for years {{< cite "nvidia-nvlink-fusion" >}}; NVIDIA lists the sixth generation at 3,000 GB/s for each GPU {{< cite "nvidia-nvlink" >}} |
| UALink | a consortium | built for UALink | 1.0 published, for up to 1,024 accelerators at 200 Gb/s per lane {{< cite "ualink-spec" >}} |
| SUE-T over ESUN or UFH | OCP and Ultra Ethernet | Ethernet, with the new header | published in 2026 |
| RoCEv2 in a rack | IBTA | any Ethernet switch | Meta's Tahan {{< cite "meta-ocp26" >}} |

Ultra Ethernet appears twice in this field, and the two should be kept apart. Three of its profiles are for scale-out and compete with RoCEv2. Unified Local is for scale-up, and it is the one SUE-T uses.

> [!TIP] Why
> Dividing the stack lets each part move at its own pace. A switch vendor can implement ESUN without knowing what the accelerator does, and an accelerator vendor can change its transport without waiting for a new switch. ESUN's authors list the accelerator half of that as a reason for drawing the line where they did {{< cite "esun-ieee-overview" "slide 4" >}}. The price is paid at the joins: no single document promises that two vendors' endpoints will work together, and choices such as whether to retransmit are left open.

**What happens next.** With the owners sorted out, the rest of this book can take the layers one at a time. [The Scale-Up Fabric](/scale-up/the-scale-up-fabric) starts at the bottom, with what the links promise and what they need from the endpoint to keep it.

## References

ESUN, Ultra Ethernet and SUE-T are cited from the specifications themselves. Two points about ESUN, how it leaves demultiplexing to the endpoints and why the line was drawn there, come from its authors' presentation to IEEE 802, because the specification does not discuss them.

{{< references >}}
