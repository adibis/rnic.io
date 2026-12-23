---
title: "The Adapter as a PCIe Function"
weight: 1
date: 2026-12-22
publishDate: 2026-12-22
draft: false
description: "To the host, everything this book describes is one PCIe function: a configuration space, a window of device memory, and permission to write into host memory. Doorbells, commands, DMA and interrupts are all built from those three things, and a reset or error that takes one of them away takes the rest with it."
next: /pcie/what-a-pcie-crossing-costs
metaDescription: "What the host sees of an RDMA NIC: config space, bus mastering, BAR 0's initialization segment and doorbell pages, and MSI-X interrupts as memory writes."
seoTitle: "The RDMA NIC as a PCIe Function"
---

## Overview

The host does not see queue pairs, a QP Cache or a DMA engine. It sees one PCIe function: a configuration space it reads and writes, a range of device memory it maps (a base address register, or BAR), and a permission bit that lets the function issue reads and writes of its own into host memory. Every mechanism the rest of this book describes reaches the host through one of those three. A doorbell is a write into the BAR. A command to install a queue pair is a descriptor in host memory announced by a write into the BAR. A DMA, a CQE and an interrupt are all writes or reads the function issues under that permission bit.

The link from the adapter ends, on the host side, at a root port of the host's root complex: the part of the host that connects the processors and memory to the PCIe fabric {{< cite "neugebauer-sigcomm18" "§1" >}}. The root complex turns the CPU's accesses to the adapter into PCIe requests, and turns the adapter's requests into memory reads and writes. Later chapters name it whenever it, rather than the adapter, decides what happens.

## Locator

![The master RNIC block diagram with PCIe Host Interface highlighted, sitting between DMA Engine and the System IOMMU: every transfer between the adapter and host memory crosses it.](/images/pcie/01-the-adapter-as-a-pcie-function-locator.svg)

The block stands between DMA Engine and the System IOMMU because that is the order a DMA takes: out of the adapter, across the link, then through the root complex, where a system IOMMU translates it if one is present.

## Block diagram

![The host on the left with the CPU and driver, host memory holding rings, CQs, the command queue and context backing pages, and the interrupt controller; the PCIe link as a lane in the middle; the adapter on the right as one PCIe function with its config space, a BAR 0 holding the initialization segment and the doorbell pages, and the DMA engine and event queues. The CPU's config reads and writes and its MMIO writes into BAR 0 cross the link toward the adapter; the DMA engine's reads and writes and its MSI-X writes cross it toward the host. Clearing bus master enable stops both DMA and MSI-X.](/images/pcie/01-the-adapter-as-a-pcie-function-block.svg)

## Deep walkthrough

**Configuration space: two enables before anything works.** Before a driver touches the adapter it enables the function, which turns on memory decoding so the BAR answers, and then sets bus mastering, which allows the function to issue requests of its own {{< cite "linux-mlx5-pci-init" >}}. These are two bits in the Command register, and they gate opposite directions. Memory decoding governs the host reaching the adapter. Bus mastering governs the adapter reaching the host.

> [!NOTE] Concept
> Bus master enable is the adapter's permission to start a transaction. Every DMA read of a ring or context, every write of data or a CQE, and every MSI-X interrupt is a transaction the function starts, so all of them stop together when the bit is clear. The kernel clears it before resetting a function for this reason {{< cite "linux-pci-save-disable" >}}.

**BAR 0, first page: the initialization segment.** On NVIDIA's ConnectX adapters the first thing the driver maps is the start of BAR 0 {{< cite "linux-mlx5-pci-init" >}}. That region is a fixed layout: the firmware revision, the address of a command queue in host memory, a command doorbell, an "initializing" flag the driver waits on, a health buffer, and a free-running health counter {{< cite "linux-mlx5-init-seg" >}}. The command path has the same shape as a send queue: the driver writes a command descriptor into a queue in host memory, then writes the command doorbell to tell firmware it is there. On these adapters, every resource-creation step this book has described as software handing something to hardware, from [Installing a QP](/qp/installing-a-qp) to [Registering a Memory Region](/mr/registering-a-memory-region), travels this path. The health counter is the one field the host reads to learn whether firmware is alive at all; [PCIe Errors Reaching the Adapter](/pcie/pcie-errors-reaching-the-adapter) shows recovery waiting on it.

**BAR 0, the rest: doorbell pages.** The data-path doorbells live in the same BAR, as pages the driver can map into a process. The page number a process maps is computed straight from the BAR's base address {{< cite "linux-mlx5-uar-pfn" >}}. This is what lets [The Send Queue Ring](/tx/the-send-queue-ring)'s doorbell be an ordinary store from user space, with no system call: the CPU's memory management unit maps each doorbell page only into the process it was given to, so the page boundary is also the isolation boundary between processes ringing the same adapter. A small WQE copied into the doorbell page along with the notification, the BlueFlame path, is a larger write into the same page {{< cite "rdmacore-mlx5-post-send-db" >}}.

**MSI-X: an interrupt is a memory write.** A message-signaled interrupt is a write from the device to a special address, which the platform turns into a CPU interrupt. MSI-X supports more vectors per function than the original MSI and lets each one be configured independently {{< cite "linux-doc-msi" >}}, so different vectors can interrupt different CPUs. When an event queue needs attention, the adapter issues that vector's write. It travels the link like any other write the function starts, which is why clearing bus mastering silences interrupts too {{< cite "linux-pci-save-disable" >}}. Being a write also orders it: the interrupt cannot pass the data writes issued before it, so by the time the interrupt arrives the data it announces is in memory {{< cite "linux-doc-msi" >}}.

> [!WARNING] Analogy
> An MSI-X write is a CQE that reports nothing but its own arrival. The adapter writes a value it was given in advance to a host address it was given in advance, the same way [CQE Generation](/cq/cqe-generation) writes an entry into a ring it was told about at CQ creation.

**Why a device has only so many vectors.** [Event and Multi-CQ Arbitration](/cq/event-and-multi-cq-arbitration) treats many completion queues sharing one vector as the ordinary case. The budget explains why. A ConnectX function asks for one vector per port per online CPU plus one, then caps the request at the number of event queues the device has and at the number of vectors its MSI-X capability advertises {{< cite "linux-mlx5-irq-budget" >}}. Every one of those limits is small next to the number of completion queues an application can create.

> [!CAUTION] Gotcha
> A read from config space or BAR 0 that returns all ones is not a register value. It is what the host sees when the function did not answer: after a reset, during error recovery, or when the link is down {{< cite "linux-pci-dev-wait" >}} {{< cite "linux-doc-pci-error-recovery" >}}. A driver that reads the health counter and gets all ones has learned that the function is unreachable, not that firmware is busy.

**What happens next.** Every arrow in the block diagram is a packet on the link, and they do not cost the same. A doorbell is a write the CPU forgets as soon as it issues it; a context fetch is a read the adapter must wait for. [What a PCIe Crossing Costs](/pcie/what-a-pcie-crossing-costs) puts numbers on the difference.

## Interface reference

| What the host sees | What it carries | Direction |
|---|---|---|
| Config space, Command register | memory decoding, bus mastering | host → adapter |
| Config space, MSI-X capability | per-vector configuration | host programs, adapter uses |
| BAR 0, initialization segment | firmware revision, command queue address, command doorbell, health counter | host → adapter (health counter read back) |
| BAR 0, doorbell pages | send and receive doorbells, BlueFlame WQE copies; each process maps its own | host → adapter |
| Bus-mastered reads | rings, WQEs, contexts, gather data | adapter → host, reply returns |
| Bus-mastered writes | scatter data, CQEs, MSI-X | adapter → host, no reply |

## References

The Command register's two enables, the reset-time clearing of bus mastering, and the all-ones read of a function that did not answer are read from the Linux PCI core and its error-recovery documentation. The BAR 0 layout, the doorbell-page mapping and the vector budget are read from the mlx5 driver for NVIDIA ConnectX adapters; other vendors lay out their BARs differently, and no standard fixes an RDMA adapter's BAR contents.

{{< references >}}
