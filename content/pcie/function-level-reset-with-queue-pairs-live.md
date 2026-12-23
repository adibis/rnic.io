---
title: "Function Level Reset with Queue Pairs Live"
weight: 5
date: 2026-12-22
publishDate: 2026-12-22
draft: false
description: "A function level reset returns one PCIe function to its power-on state while its siblings keep running. For an RDMA function that means every queue pair, memory region and completion queue it held is gone, with no flush, no completion and no message to the peers on the other end of its connections."
prev: /pcie/sr-iov-one-adapter-many-functions
next: /pcie/hot-reset-link-disable-and-link-down
metaDescription: "What a PCIe function level reset does to an RDMA NIC's queue pairs: the kernel's FLR sequence, the 100 ms wait, readiness polling, and silent peers."
seoTitle: "Function Level Reset on an RDMA NIC"
---

## Overview

Function level reset (FLR) is the narrowest reset PCIe offers: one function goes back to its power-on state, and every other function on the same device carries on. Under SR-IOV it is how a virtual function is wiped between owners. [Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) covered resetting one queue pair while the adapter keeps running and can flush it. An FLR resets the function that holds every queue pair at once, and the adapter's part of that function is not there afterwards to flush anything.

## Locator

![The master RNIC block diagram with PCIe Host Interface, QP Table, MR / Key Table and CQ Storage highlighted: a function level reset clears everything the function held in each of them.](/images/pcie/05-function-level-reset-with-queue-pairs-live-locator.svg)

## Block diagram

{{< flow "pcie-flr" >}}

## Deep walkthrough

**Who asks for an FLR.** The common requester for a virtual function is VFIO, the kernel layer that hands devices to virtual machines. It resets a function when it takes the device for a guest, after first clearing bus mastering so the saved state does not include it, and again when the guest lets go {{< cite "linux-vfio-reset" >}}. FLR is one of several methods the kernel can use for a function reset. By default it tries them in a fixed order: device-specific first, then ACPI, then FLR, then a power-management reset, and last a reset of the whole bus {{< cite "linux-pci-reset-methods" >}}.

**Step 1: silence the function.** Before the reset the kernel gives the bound driver a chance to prepare, if it registered a hook for that; otherwise it only logs that it is resetting. It saves the function's config space, then writes the Command register with everything off except legacy interrupt disable, which "prevents the device from being Bus Master, preventing DMA from the device including MSI/MSI-X interrupts" {{< cite "linux-pci-save-disable" >}}. VFIO clears bus mastering itself before its resets {{< cite "linux-vfio-reset" >}}. Either way, from here the function cannot start a DMA or raise an interrupt.

**Step 2: wait for reads in flight.** Clearing bus mastering stops new requests; it does not recall ones already sent. A read the function issued before the cut is still waiting for its completion. The kernel polls the function's Transactions Pending bit until it clears, and if it does not clear in time, logs the fact and resets anyway {{< cite "linux-pci-flr" >}}. An RDMA function's pending reads are the reads [What a PCIe Crossing Costs](/pcie/what-a-pcie-crossing-costs) described: context fetches, WQE fetches, gathers of send data.

**Step 3: reset, then wait 100 ms.** The kernel sets Initiate FLR in the function's Device Control register. It then sleeps 100 ms, quoting the PCIe specification's rule that "a device must complete an FLR within 100ms, but may silently discard requests while the FLR is in progress" {{< cite "linux-pci-flr" >}}.

**Step 4: poll until the function answers.** A function that is still initializing may answer config reads with Request Retry Status, or not at all, which the host sees as all ones. The kernel reads the Vendor ID or Command register in a loop, doubling its delay each time, and if the function still has not answered after a second it may retrain the link once and start over {{< cite "linux-pci-dev-wait" >}}. It then restores the saved config space. A caller that resets a function without that save and restore has to reprogram MSI, bus mastering, BARs and decoding itself {{< cite "linux-pci-reset-methods" >}}. Neither path restores anything the adapter held above config space.

> [!NOTE] Concept
> FLR resets the PCIe function, and an RDMA function's queue pairs, memory regions, completion queues and doorbell pages are all state of that function. After the reset the adapter holds none of them for this function. Everything a driver created through [Installing a QP](/qp/installing-a-qp) and [Registering a Memory Region](/mr/registering-a-memory-region) has to be created again.

**What the function's driver sees.** On NVIDIA's ConnectX adapters the driver registers error-recovery callbacks but no hook for an ordinary reset {{< cite "linux-mlx5-slot-reset" >}}. A reset requested while it is bound gets only the kernel's log line {{< cite "linux-pci-save-disable" >}}, and the driver's queue pairs disappear from the adapter without the driver being told. In the VFIO case this does not arise, because VFIO is the bound driver and resets the function exactly when no guest is using it.

> [!CAUTION] Gotcha
> No completion reports the queue pairs an FLR destroyed. [Single-QP Error Handling](/qp/single-qp-error-handling) relies on the adapter completing every outstanding work request with a flush-in-error status; after an FLR the adapter has no record of that work to flush. Software that needs to account for every posted work request has to do it from its own copy of the ring, not from the CQ.

**What the peers see.** An RC queue pair's other end lives on another machine and learns nothing from a PCIe reset on this one. Its requests stop being acknowledged. Its ACK timer expires, its retry count runs down, and its queue pair goes to ERROR with a retry-exceeded completion, the path [The Retry and RNR Timeout State Machines](/reliability/the-retry-and-rnr-timeout-state-machines) describes for a peer that vanished. How long that takes is the peer's configured timeout times its retry count, not anything this side controls. Packets that arrive for the reset function's old queue pairs find no context to match; this book found no source for what an adapter does with them, and treats the outcome, silence at the peer, as the observable fact.

**What the siblings see.** The reset is scoped to one function. The PF and other VFs keep their config space, their queue pairs and their traffic. If on-chip caches such as [QP Caching](/qp/qp-caching)'s are shared between functions, the adapter has to drop the reset function's entries from them too; how any adapter does that is not published.

> [!TIP] Why
> PCIe makes FLR narrow so that one tenant's function can be wiped without touching another's. The price is that the reset knows nothing about RDMA: it does not drain queue pairs, flush completions or tell peers. Those are left to software on both ends, because PCIe sits below the transport that owns them.

**What happens next.** An FLR spares the link and every other function. A hot reset or a link going down spares neither. [Hot Reset, Link Disable and Link Down](/pcie/hot-reset-link-disable-and-link-down) covers the wider resets.

## Interface reference

| Step | What the host does | Bound by |
|---|---|---|
| Prepare | driver's reset hook if registered, else a log line; save config space | — |
| Silence | write Command: memory, I/O and bus mastering off | — |
| Drain | poll Transactions Pending until clear | a timeout; reset proceeds regardless |
| Reset | set Initiate FLR | — |
| Wait | sleep 100 ms; the function may discard requests meanwhile | the specification's 100 ms rule |
| Ready | poll config reads, doubling the delay; may retrain the link once after 1 s | a longer readiness timeout |
| Restore | restore config space, which brings back BARs, MSI-X and bus mastering; the driver re-creates everything above PCIe | — |

## References

The reset sequence, its 100 ms rule (quoted from PCIe r4.0 §6.6.2 in the kernel's own comment), the readiness polling and the order of reset methods are read from the Linux PCI core; VFIO's resets around guest ownership from its PCI core. ConnectX's lack of a reset hook is read from the mlx5 driver. The peer-side consequence follows IBTA's retry rules as this book's Reliability Engine chapters already cite them. What an adapter does with packets for a reset function's old queue pairs, and how it purges shared caches, is not published for any adapter this book covers.

{{< references >}}
