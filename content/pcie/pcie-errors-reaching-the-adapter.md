---
title: "PCIe Errors Reaching the Adapter"
weight: 7
date: 2026-12-22
publishDate: 2026-12-22
draft: false
description: "PCIe sorts errors into ones hardware fixes, ones that spoil a single transaction, and ones that spoil the link. The host's recovery protocol lets a driver keep running after the middle kind. ConnectX's driver never does: any uncorrectable error unloads the whole function and resets it, so one bad completion costs every queue pair."
prev: /pcie/hot-reset-link-disable-and-link-down
metaDescription: "How PCIe AER errors reach an RDMA NIC: correctable, non-fatal and fatal errors, the error-recovery callbacks, and why one bad DMA read resets every QP."
seoTitle: "PCIe Errors and AER Recovery on an RDMA NIC"
---

## Overview

A PCIe device that detects an error sends an error message to the root port above it. The root port logs the message in its Advanced Error Reporting (AER) registers and raises an interrupt, and the host's error-recovery code takes over {{< cite "linux-doc-pcieaer" >}}. That code walks every driver below the failing port through a fixed protocol: tell each driver, let it quiesce, reset if anyone needs it, then resume {{< cite "linux-doc-pci-error-recovery" >}}. This chapter follows an error from the adapter's side through that protocol, and shows what it costs the adapter's queue pairs.

## Locator

![The master RNIC block diagram with DMA Engine and PCIe Host Interface highlighted: a DMA that fails on the PCIe side becomes an error the host's recovery code acts on.](/images/pcie/07-pcie-errors-reaching-the-adapter-locator.svg)

## Block diagram

{{< flow "pcie-errors" >}}

## Deep walkthrough

**Three classes of error.** Correctable errors are fixed by hardware with no loss of data; software only logs them. Uncorrectable errors are split by what they spoil. A non-fatal error makes one transaction unreliable while the link stays fully functional. A fatal error makes the link itself unreliable {{< cite "linux-doc-pcieaer" >}}. A completion that never arrives for a read the adapter issued, or one that arrives carrying poisoned data, is by its nature one transaction lost on a working link. Whether it is reported as non-fatal or fatal depends on how the platform programs that error's severity.

**The adapter's own failure comes first.** An uncorrectable error on a DMA read is, before it is anything else, a DMA that did not finish. [Single-Burst Fault Handling](/dma/single-burst-fault-handling) covers that case from the transport's side, as far as any source allows: the operation fails as a whole, whatever part of it already moved stays moved, and the queue pair goes to ERROR. What PCIe adds is a second, separate consequence: the error is also reported up to the root port, where the host may act on the whole function.

**The recovery protocol.** The host first calls each affected driver's error-detected callback. That is the synchronization point: the driver must stop issuing I/O, may clean up, and must not touch the device. It answers whether it can recover without a reset, needs a reset, or gives up {{< cite "linux-doc-pci-error-recovery" >}}. For a non-fatal error a reset is optional: if every driver says it can recover, the reset is skipped, and one driver asking for a reset overrides the rest. For a fatal error it is not: the link is assumed unreliable, and a reset is performed whatever the drivers answer. The reset is a Secondary Bus Reset at the port above the device that reported the error, which for an adapter that is an endpoint resets just the adapter, or an FLR for a device integrated into the root complex {{< cite "linux-doc-pcieaer" >}}.

> [!NOTE] Concept
> The protocol is built so that a non-fatal error can cost one transaction and nothing else. Whether it does is up to the driver's answer in error detected.

**ConnectX always asks for the reset.** NVIDIA's driver answers error detected the same way every time. It puts the device into its error state, unloads every interface on the function, drains its health work and disables the PCI device, then answers "needs reset", or "disconnect" if the channel has failed permanently {{< cite "linux-mlx5-err-detected" >}}. It never answers "can recover". A non-fatal error that spoiled one DMA read therefore costs every queue pair, memory region and completion queue on the function, and through the bus reset, on every other function of the adapter.

> [!CAUTION] Gotcha
> Entering the error state is what triggers [Hot Reset, Link Disable and Link Down](/pcie/hot-reset-link-disable-and-link-down)'s software flush for kernel queue pairs and the fatal event for user-space ones {{< cite "linux-mlx5-ib-internal-error" >}} {{< cite "rdmacore-mlx5-fatal-state" >}}. An application sees the same thing after a non-fatal PCIe error on its adapter as after the PCIe link going down: every queue pair ends, and it starts again from creation.

**Slot reset and resume.** After the bus reset the host calls the driver's slot-reset callback. ConnectX re-enables the device, restores bus mastering and config space, and then waits for firmware to show "vital signs": it reads the health counter in the initialization segment every 50 ms, up to 100 times, until the value is neither zero nor all ones and has changed since the last read {{< cite "linux-mlx5-slot-reset" >}}. That is the health counter [The Adapter as a PCIe Function](/pcie/the-adapter-as-a-pcie-function) introduced, used as a heartbeat. If it ticks, the driver answers "recovered", and the resume callback reloads the function from scratch {{< cite "linux-mlx5-slot-reset" >}}. Nothing about the old queue pairs survives the reload; software rebuilds them like new ones.

> [!TIP] Why
> Why would a driver take the whole function down for one bad transaction? Because a DMA read that failed on PCIe leaves the adapter's internal state in a condition the host cannot inspect: which queue pair it belonged to, how far the transfer had got, whether firmware handled it. Reloading puts the adapter in a known state at the cost of everything it held. This is this book's reading of the choice; the driver does not explain it.

**Reads of a frozen device.** Between the error and the reset, the device may not be reachable at all. On platforms that isolate the slot, reads return all ones and writes are dropped {{< cite "linux-doc-pci-error-recovery" >}}. A driver that reads the health counter during that window and gets all ones has learned the slot is frozen, which is why [The Adapter as a PCIe Function](/pcie/the-adapter-as-a-pcie-function) treats all ones as "no answer" rather than as a value.

**Where this topic ends.** Every chapter here has been about one boundary: the adapter as a PCIe function, what crossing it costs, the order it keeps, how SR-IOV multiplies it, and what each kind of reset or error at it does to the queue pairs behind it. What none of them could do is let the adapter report its own loss across a link that is gone. That falls to host software, and on the far side of every connection, to the peer's retry timer.

## Interface reference

| Error class | What it spoils | Reset required by the host | What ConnectX does |
|---|---|---|---|
| Correctable | nothing; hardware fixed it | no | logged only |
| Uncorrectable, non-fatal | one transaction | only if a driver asks | asks: unload, reset, reload |
| Uncorrectable, fatal | the link | always | unload, reset, reload |
| Permanent channel failure | the device | — | disconnect |

## References

The error classes, the root port's role, the recovery callbacks and when a reset is mandatory are read from the kernel's AER and PCI error-recovery documentation; this book has no copy of the PCIe specification. ConnectX's error-detected, slot-reset and resume behavior, and the error-state flush, are read from the mlx5 driver, and the user-space fatal mark from rdma-core. What an adapter does internally to the queue pair whose DMA read failed is covered, as far as any source allows, in Single-Burst Fault Handling.

{{< references >}}
