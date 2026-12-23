---
title: "Ordering and Relaxed Ordering"
weight: 3
date: 2026-12-22
publishDate: 2026-12-22
draft: false
description: "A CQE means 'the data is there' only because PCIe keeps the adapter's writes in order on their way to memory. Relaxed Ordering lets the data writes pass each other, which some root complexes reward with speed, and leaves the CQE in its place, so completions keep their meaning while write-after-write ordering inside the region does not."
prev: /pcie/what-a-pcie-crossing-costs
next: /pcie/sr-iov-one-adapter-many-functions
metaDescription: "Why an RNIC's CQE lands after its data, what PCIe Relaxed Ordering relaxes for RDMA writes, per-region RO on ConnectX, and the root ports that veto it."
seoTitle: "PCIe Relaxed Ordering and RDMA Completions"
---

## Overview

An adapter that places a received message writes the payload into the receive buffer, then writes a CQE into the completion queue, both as posted writes nobody acknowledges. Software polls the CQE and then reads the buffer. That only works if the CQE cannot reach memory before the payload does. PCIe's ordering rules provide that by default: a later write does not pass an earlier one, and a read does not pass a write. Relaxed Ordering is a per-packet attribute that lifts the first rule for the packets that carry it. This chapter covers what an RDMA adapter gains and gives up by setting it, and why setting it on the data does not break the completion.

## Locator

![The master RNIC block diagram with DMA Engine, CQ Storage and PCIe Host Interface highlighted: the data writes and the CQE write that must reach memory in a useful order.](/images/pcie/03-ordering-and-relaxed-ordering-locator.svg)

## Block diagram

![Three posted writes leaving the adapter top to bottom: two parts of a message's data, both carrying the Relaxed Ordering attribute, and a CQE write without it. All three cross the link to the root port, which places the two data parts in the receive buffer in either order and the CQE in the completion queue only after both. Below the writes, the function's Device Control register holds Relaxed Ordering Enable, the platform's veto, and the memory key carries the per-region setting the data writes inherit, while CQ writes go through no memory key.](/images/pcie/03-ordering-and-relaxed-ordering-block.svg)

## Deep walkthrough

**The default: writes stay in order, and so do reads behind writes.** The kernel's MSI guide states the rule from the interrupt side: a device that writes data and then signals with a message-signaled interrupt needs nothing more, because "the interrupt-generating write cannot pass the data writes." The same guide states the read rule: a read of a device register cannot return until the data the device wrote earlier has arrived in memory {{< cite "linux-doc-msi" >}}. Neugebauer et al. lean on the read rule to time posted writes at all, issuing a read of the same address behind each write {{< cite "neugebauer-sigcomm18" "§4.1" >}}. A CQE write is in the same position as the interrupt: a write issued after the data writes it announces.

> [!NOTE] Concept
> PCIe gives the adapter no acknowledgment for a write, but it gives it order. A CQE written after the data is a promise that the data is visible, and the default ordering rules are what make the promise true without the adapter waiting for anything.

**What Relaxed Ordering relaxes.** Relaxed Ordering is an attribute on a request packet; the kernel calls it "the Relaxed Ordering Attribute" on a TLP {{< cite "linux-pci-ro-quirk" >}}. A write that carries it may pass earlier writes on its way to memory. In RDMA terms, the verbs contract lets the adapter relax "the order that data is transferred between the network and the target memory region," so network-initiated writes, incoming SENDs and RDMA WRITEs, may reach memory in any order. The contract lists what that costs: write-after-write ordering between RDMA messages is not guaranteed, and back-to-back network writes to the same region leave it in an unknown state. It also lists what it does not cost: sends still match posted receives in order, and "a completion still ensures that all data is visible, including data from prior transfers" {{< cite "rdmacore-reg-mr" >}}. [The Memory Region Descriptor](/mr/the-memory-region-descriptor) introduced this as an access flag on a registration; this is the PCIe mechanism under it.

**Why completions survive.** On ConnectX adapters the setting lives in the memory key. When software registers a region with the relaxed-ordering flag, the driver sets relaxed-ordering-write in that key's context if the device supports it. It sets relaxed-ordering-read if the device supports that outright, or supports it only with PCIe permission and the function's Relaxed Ordering Enable is set {{< cite "linux-mlx5-mkey-ro" >}}. Data the adapter scatters into that region goes out through the key and inherits the attribute; the read-side setting does the same for the adapter's reads from the region. A CQE does not go through a memory key at all: a completion queue is created with its own ring and context, not as a registered region. So the CQE write leaves without the attribute, and a write without it does not pass the data writes ahead of it. This book reads that last step from the mechanism; NVIDIA's driver does not state it, but it is what lets the verbs contract promise that a completion still means the data is visible.

> [!TIP] Why
> Why would an adapter want writes to pass each other? An ordered write waits behind every earlier write, including one the root complex is slow to finish; a relaxed write need not. The verbs contract offers the attribute because it "can improve the performance of some applications" {{< cite "rdmacore-reg-mr" >}}. Scoping it to one region, chosen by the application, keeps the cost where the application has said it can afford it.

**The platform's veto.** The function itself has a Relaxed Ordering Enable bit in its PCIe Device Control register. The kernel checks it at enumeration and clears it on any device below a root port flagged as unable to handle the attribute, logging "Relaxed Ordering disabled because the Root Port didn't support it" {{< cite "linux-pci-ro-config" >}}. The flagged ports include Intel Broadwell and Haswell Xeon root complexes, which have "a Flow Control Credit issue which can cause performance problems with Upstream Transaction Layer Packets with Relaxed Ordering set" {{< cite "linux-pci-ro-quirk" >}}. There the attribute does not fail; it makes things slower, so the kernel takes it away. The same check skips virtual functions, whose copy of the bit is reserved {{< cite "linux-pci-ro-config" >}}.

> [!CAUTION] Gotcha
> Asking for Relaxed Ordering does not mean getting it. The verbs library puts the flag in a range that a kernel or device without support silently masks off {{< cite "rdmacore-optional-access" >}}, and on ConnectX the read-side attribute also depends on the platform having left Relaxed Ordering Enable set {{< cite "linux-mlx5-mkey-ro" >}}. An application that registers a region with the flag and then measures no difference may be running exactly as it would have without it.

**Peer-to-peer is a separate question.** The kernel's own check covers root ports only, and says so: "Peer-to-Peer DMA is another can of worms" {{< cite "linux-pci-ro-config" >}}. [ATS: Caching a Translation Locally](/system-iommu/ats-local-caching) showed one place it matters: ConnectX asks for translated addresses only on peer-memory regions registered with relaxed ordering {{< cite "linux-mlx5-needs-ats" >}}.

**What happens next.** Everything so far has assumed one function. An adapter shared between virtual machines presents several, each with its own config space, BAR and enable bits. [SR-IOV: One Adapter, Many Functions](/pcie/sr-iov-one-adapter-many-functions) covers what each one owns.

## Interface reference

| Write | Relaxed Ordering attribute | May pass earlier writes | Guarantee software relies on |
|---|---|---|---|
| Scatter into a region registered without the flag | no | no | data lands in the order sent |
| Scatter into a region registered with the flag | yes, if the device and platform allow | yes | none between messages into the region |
| CQE, event queue entry | no | no | the CQE follows the data it reports |
| MSI-X | no | no | the interrupt follows the data it announces |

## References

The ordering rules are stated from the kernel's MSI guide and pcie-bench's measurement method; this book has no copy of the PCIe specification. The verbs contract for relaxed ordering is rdma-core's. The per-key setting is read from the mlx5 driver, and the platform veto and the Xeon root-port quirk from the Linux PCI core. That CQE writes carry no attribute because they bypass the memory key is this book's reading of the mechanism, consistent with the verbs contract but not stated by the vendor.

{{< references >}}
