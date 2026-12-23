---
title: "SR-IOV: One Adapter, Many Functions"
weight: 4
date: 2026-12-22
publishDate: 2026-12-22
draft: false
description: "SR-IOV makes one adapter appear as many PCIe functions, each with its own config space, doorbell pages and interrupt vectors, so a virtual machine can drive one directly. What the functions do not get is their own port, and no published source gives them their own caches or schedulers; that is where isolation stops being a property of PCIe."
prev: /pcie/ordering-and-relaxed-ordering
next: /pcie/function-level-reset-with-queue-pairs-live
metaDescription: "SR-IOV on an RDMA NIC: physical and virtual functions, what each VF owns, MSI-X vector budgets, host pages per function, and the limits of isolation."
seoTitle: "SR-IOV on an RDMA NIC"
---

## Overview

Single Root I/O Virtualization is a PCIe capability that makes one physical device appear as several. The physical function (PF) is the device as it was; each virtual function (VF) has its own configuration space, reached by its own routing ID, and its own memory space for its registers, so a driver can treat it as a real PCIe device {{< cite "linux-doc-iov" >}}. For an RDMA adapter, each VF is everything [The Adapter as a PCIe Function](/pcie/the-adapter-as-a-pcie-function) described, repeated: a Command register, doorbell pages, an MSI-X table. A virtual machine given a VF maps its doorbell pages and rings them with no hypervisor in the data path.

## Locator

![The master RNIC block diagram with PCIe Host Interface highlighted: SR-IOV multiplies the functions behind it, not the blocks behind them.](/images/pcie/04-sr-iov-one-adapter-many-functions-locator.svg)

The locator highlights one block because SR-IOV adds functions at the PCIe boundary and nothing behind it. Every other block on the diagram is shared by all of them.

## Block diagram

![The host on the left: the PF driver in the hypervisor, a guest driver in each of two virtual machines, and a system IOMMU drawn dashed. The adapter on the right exposes a PF and two VFs, each with its own config space, BAR and vectors, the vectors drawn from one MSI-X pool. The contexts behind each function's QPs, MRs and CQs live in host pages given per function. Behind every function is one port; no source shows per-function caches or schedulers. A VF's DMA crosses the link and passes through the system IOMMU.](/images/pcie/04-sr-iov-one-adapter-many-functions-block.svg)

## Deep walkthrough

**Enabling VFs: the device first, then PCI.** On ConnectX adapters the PF driver enables VFs in two steps, in this order: it tells the adapter's firmware to bring up the VF contexts, then asks the PCI core to enable SR-IOV so the VFs appear on the bus. If the second step fails, it undoes the first {{< cite "linux-mlx5-sriov-enable" >}}. The adapter is ready to serve a VF before the VF appears on the bus, where software can find and probe it.

**What each VF owns.** A VF has its own config space and BAR {{< cite "linux-doc-iov" >}}, so its own Command register with its own bus master enable, its own doorbell pages, and its own MSI-X table. Each function's driver creates its own queue pairs, memory regions and completion queues through its own command interface. On ConnectX the contexts behind them, [The QP Table](/qp/the-qp-table)'s backing store and its peers, live in host memory the adapter asks for. Firmware requests pages for a specific function, the driver hands them over tagged with that function's ID, and the PF driver keeps a separate count of pages given on its VFs' behalf {{< cite "linux-mlx5-give-pages" >}}.

> [!NOTE] Concept
> A VF is a full PCIe function, not a partition of the PF: the kernel treats it like a hot-plugged device that needs an ordinary driver {{< cite "linux-doc-iov" >}}, and it is enumerated, reset and assigned like any other. What makes it "virtual" is that the silicon behind it is shared, not that its PCIe interface is incomplete.

**Vectors come from a pool.** A VF needs MSI-X vectors for its event queues like any function. Some ConnectX devices hold a pool of vectors for all VFs and let the PF set each VF's share individually, falling back to a default count when none is given {{< cite "linux-mlx5-vf-msix" >}}. [The Adapter as a PCIe Function](/pcie/the-adapter-as-a-pcie-function) showed a single function capping its request at the vectors it has; under SR-IOV that cap is a share of a fixed total.

**DMA goes through the IOMMU.** A guest driver programs its VF with addresses from the guest's own view of memory. The system IOMMU, keyed by the VF's routing ID, translates them and confines the VF to its own VM's memory. That is [Transparent by Default](/system-iommu/transparent-by-default)'s case, and the reason SR-IOV deployments are where that topic's translation costs show up.

**What the functions share.** SR-IOV multiplies the PCIe interface, not the engine behind it. The port is one port, and no published source describes per-function copies of the QP Cache, Key Cache, TX scheduler or DMA engine. If they are shared, a VF whose working set overflows the QP Cache evicts another VF's contexts, and a VF that floods the scheduler delays another's packets. Kong et al. tested whether SR-IOV contains a misbehaving neighbour: on NVIDIA's adapters it contained an RNR storm on RC queue pairs to the attacker's own VF but not on UD or UC {{< cite "husky-nsdi23" "p. 10–11" >}}, the case [Single-QP RX Stalls](/rx/single-qp-rx-stalls) describes in full.

> [!CAUTION] Gotcha
> SR-IOV isolates the PCIe interface: config space, BARs, interrupts and, through the IOMMU, memory. It says nothing about performance, and on measured hardware it does not always isolate faults either. Treat per-VF containment as a property to measure on the adapter in hand, not one SR-IOV supplies.

**Disabling VFs: give the pages back.** Disabling SR-IOV runs the other way. The PF driver notifies each VF, disables it in the adapter one function at a time, and then waits for firmware to return every page it was given on the VFs' behalf, warning if they do not come back in time {{< cite "linux-mlx5-sriov-disable" >}}. Until then the host memory that held those VFs' contexts still belongs to the adapter.

**What happens next.** A VF assigned to a virtual machine is reset whenever the VM gets it or gives it up, with the VF's QPs possibly still connected to remote peers. [Function Level Reset with Queue Pairs Live](/pcie/function-level-reset-with-queue-pairs-live) covers what that reset does.

## Interface reference

| Resource | Per VF | Shared by all functions |
|---|---|---|
| Config space, Command register, bus master enable | yes | |
| BAR, doorbell pages | yes | |
| MSI-X vectors | yes, a share of a pool | the pool |
| QP, MR and CQ contexts | yes, in host pages given per function | |
| Port | | yes |
| QP Cache, Key Cache, TX scheduler, DMA engine | no source shows per-function copies | presumably |
| Address translation | through the IOMMU, by the VF's routing ID | the IOMMU |

## References

What a VF is comes from the kernel's SR-IOV guide; this book has no copy of the PCIe SR-IOV specification. The enable and disable order, per-function pages and per-VF vector counts are read from the mlx5 driver for NVIDIA ConnectX adapters. The isolation measurements are Kong et al.'s. That functions share the on-chip caches is this book's reading of the architecture: no source gives per-function cache partitioning for these adapters, and none rules it out.

{{< references >}}
