---
title: "Hot Reset, Link Disable and Link Down"
weight: 6
date: 2026-12-22
publishDate: 2026-12-22
draft: false
description: "A hot reset takes every function below a port at once; disabling the link takes the link too. Either way the adapter cannot write a single completion afterwards, so whatever flushing happens is done by host software pretending to be the adapter, and only for the queue pairs that software can see."
prev: /pcie/function-level-reset-with-queue-pairs-live
next: /pcie/pcie-errors-reaching-the-adapter
metaDescription: "Hot reset, Secondary Bus Reset and link disable on an RDMA NIC: reset scopes, timing, firmware activation by link toggle, and software flush completions."
seoTitle: "Hot Reset and Link Down on an RDMA NIC"
---

## Overview

A function level reset spares the link and every other function. The resets in this chapter spare neither. A hot reset, triggered by setting Secondary Bus Reset in the port above the adapter, resets every function below that port: the PF and every VF. Setting Link Disable in that port goes one step further and takes the link down. A link can also go down on its own. In all three cases every queue pair on the adapter is lost together, and the adapter cannot report it, because reporting means writing CQEs across the link.

## Locator

![The master RNIC block diagram with PCIe Host Interface, QP Table, MR / Key Table and CQ Storage highlighted: a hot reset or link loss clears all of them for every function at once.](/images/pcie/06-hot-reset-link-disable-and-link-down-locator.svg)

## Block diagram

![Three nested reset scopes drawn over the adapter. The innermost, dashed in indigo, holds one VF: a function level reset. Around the PF, both VFs and the adapter-wide state of firmware and on-chip caches, dashed in amber, is a hot reset through Secondary Bus Reset: the whole adapter. Outermost, dashed in red, is link disable or a surprise link down, which takes the link too. On the host side the root port holds the Secondary Bus Reset and Link Disable bits; the adapter driver uses one or the other to activate firmware, and once in its error state writes flush completions itself for kernel queue pairs, while a user-space context gets only a fatal event.](/images/pcie/06-hot-reset-link-disable-and-link-down-block.svg)

## Deep walkthrough

**Hot reset: one bit in the port above.** The kernel resets a bus by setting the Secondary Bus Reset bit in the bridge control register of the port above it, holding it for 2 ms against the 1 ms minimum it cites, and clearing it {{< cite "linux-pci-sbr" >}}. Every device on that bus is left in its power-on state. The wait that follows depends on link speed. For ports no faster than 5 GT/s the kernel waits at least 100 ms. For faster ports it first waits for the Data Link Layer Link Active bit, which means the link has trained again, and then for the device. Either way it allows at least a second before calling a silent device broken, and longer if the device keeps answering with Request Retry Status {{< cite "linux-pci-wait-secondary-bus" >}}.

> [!NOTE] Concept
> Scope is the difference between the resets, not mechanism. An FLR resets one function. A hot reset resets every function on the bus below a port, which for an SR-IOV adapter means the PF and every VF, whichever virtual machines own them. Link disable resets the same set and also drops the link.

**Link disable: the link itself goes.** The port above the adapter has a Link Disable bit in its Link Control register. NVIDIA's ConnectX driver uses it to reset the adapter when new firmware has to be activated. It saves and locks the config space of every function on the bus, sets Link Disable, waits 500 ms, clears it, polls the port until Data Link Layer Link Active comes back, then reads the adapter's Device ID until firmware answers config cycles again. Finally it restores every function's config space {{< cite "linux-mlx5-link-toggle" >}}. Adapters that advertise support can be reset by a hot reset instead, and the driver picks between the two methods {{< cite "linux-mlx5-sync-reset" >}}.

> [!WARNING] Analogy
> A link toggle is like power-cycling one slot without cutting its power: the adapter's firmware restarts and every function goes back to its power-on state, while the rest of the machine runs on.

**A link that goes down by itself.** A link can also fail with no software asking: a surprise removal, a link that stops training, or a port that contains an error by disabling its link. The kernel's error-recovery documentation describes the last case: on platforms with Downstream Port Containment, "the link to the sub-hierarchy with the faulting device is disabled," and every device below it becomes inaccessible {{< cite "linux-doc-pci-error-recovery" >}}. [PCIe Errors Reaching the Adapter](/pcie/pcie-errors-reaching-the-adapter) follows what happens after.

**The adapter cannot flush, so the driver does.** [Single-QP Error Handling](/qp/single-qp-error-handling) relies on the adapter completing every outstanding work request with a flush-in-error status. With the link down or the adapter in reset, no CQE can cross. On ConnectX the kernel driver handles this by imitation. When the device enters its error state, as it does on the error path the next chapter follows, the driver walks every queue pair, finds each one whose send or receive queue has work outstanding, and calls the completion handler of each completion queue involved {{< cite "linux-mlx5-ib-internal-error" >}}. When software then polls one of those CQs, the driver does not read the ring, which the adapter cannot write. It manufactures a flush-in-error completion for each outstanding work request from its own copy of the queue, in order {{< cite "linux-mlx5-ib-sw-comp" >}}. The same event is reported to every consumer as a fatal device error {{< cite "linux-mlx5-ib-fatal-event" >}}.

> [!CAUTION] Gotcha
> The imitation covers queue pairs the kernel driver owns. A user-space process with its own queue pairs, polling CQ rings mapped into its own memory, gets the fatal device event, and the ConnectX user-space provider marks its context fatal {{< cite "rdmacore-mlx5-fatal-state" >}}. Its completion polling path does not consult that mark, so the CQs stop producing entries. An application that waits for flush completions after a fatal event waits forever; it has to treat the event itself as the end of every queue pair it owns.

**What the peers see.** The same as after an FLR, multiplied: every RC queue pair on every function goes silent, and each peer finds out when its own retries run out, as [Function Level Reset with Queue Pairs Live](/pcie/function-level-reset-with-queue-pairs-live) describes.

> [!TIP] Why
> Why reset firmware through the link rather than through a register? A firmware restart reinitializes the adapter's PCIe side too. Doing it through the port above makes the restart a reset the host causes and waits for, rather than a device that vanishes, and saving and restoring every function's config space around it keeps the operating system's view of those functions intact. This is this book's reading of the sequence; the driver does not state its reasons.

**What happens next.** A hot reset and a link toggle are things software chooses. The most common reason a host resets an adapter it did not plan to is an error report. [PCIe Errors Reaching the Adapter](/pcie/pcie-errors-reaching-the-adapter) shows how one turns into the other.

## Interface reference

| Reset | Triggered by | Scope | Link | Who reports lost work |
|---|---|---|---|---|
| Function level reset | Initiate FLR in the function's Device Control | one function | stays up | nobody |
| Hot reset | Secondary Bus Reset in the port above | every function below the port | retrains | for kernel QPs, the driver's software flush once it is in its error state; for user-space QPs, only the fatal event |
| Link disable | Link Disable in the port above | every function below the port | down, then retrains | the same |
| Surprise link down, containment | the hardware | every function below the port | down | the same |

## References

The Secondary Bus Reset timing, the 100 ms and Data Link Layer Link Active waits and the one-second floor are read from the Linux PCI core; Downstream Port Containment from its error-recovery documentation (citing PCIe r7.0 §6.2.11). The link toggle, the hot-reset alternative, the software flush and the fatal event are read from the mlx5 driver for NVIDIA ConnectX adapters, and the user-space fatal mark from rdma-core's ConnectX provider. Whether other vendors' drivers imitate flushes the same way is not covered here.

{{< references >}}
