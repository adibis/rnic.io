---
title: "What a PCIe Crossing Costs"
weight: 2
date: 2026-12-22
publishDate: 2026-12-22
draft: false
description: "This book charges a QP Cache miss, a Key Cache miss and a WQE fetch 'a PCIe round trip' without saying what that is. It is a read, and a read waits for its reply. A CQE, a scatter and a doorbell are writes, and nothing waits for them. That one asymmetry explains half the design choices in the earlier parts."
prev: /pcie/the-adapter-as-a-pcie-function
next: /pcie/ordering-and-relaxed-ordering
metaDescription: "PCIe costs for an RDMA NIC: non-posted reads versus posted writes, header overhead, MPS and MRRS, measured DMA read latency, and why misses hurt."
seoTitle: "PCIe Read and Write Costs for an RDMA NIC"
---

## Overview

A PCIe crossing is one of two kinds. A memory write is posted: the sender issues it and moves on, with no reply. A memory read is non-posted: the sender issues a request and waits for one or more completions carrying the data back {{< cite "neugebauer-sigcomm18" "§3" >}}. Every QP Cache miss, Key Cache miss, rate-limiter miss and WQE fetch in this book is a read. Every scatter, CQE and MSI-X interrupt is a write, and so is every doorbell the CPU rings. The adapter waits on the first kind and never on the second.

## Locator

![The master RNIC block diagram with QP Cache, DMA Engine and PCIe Host Interface highlighted: a cache miss becomes a read the DMA engine issues across PCIe and must wait for.](/images/pcie/02-what-a-pcie-crossing-costs-locator.svg)

## Block diagram

{{< flow "pcie-cost" >}}

## Deep walkthrough

**What a byte costs on the link.** Every packet carries overhead before its payload. Neugebauer et al. count 24 bytes for a memory write or a read request with 64-bit addressing: 2 bytes of physical-layer framing, a 6-byte data-link header, a 4-byte common header and a 12-byte request header. A completion with data carries 20. A write is split into packets of at most the negotiated Maximum Payload Size (MPS), and a read asks for at most the Maximum Read Request Size (MRRS) per request, with the data returning in completions no larger than MPS. They give 256 or 512 bytes as typical MPS values and 512 bytes as typical for MRRS {{< cite "neugebauer-sigcomm18" "§3" >}}.

> [!NOTE] Concept
> A read costs bandwidth in both directions: the request travels one way and the completions travel the other {{< cite "neugebauer-sigcomm18" "§3" >}}. A 64-byte context fetch puts a 24-byte request on the adapter-to-host direction and 84 bytes on the host-to-adapter direction. A 64-byte CQE puts 88 bytes on the adapter-to-host direction and nothing on the other.

**What a read costs in time.** On one Intel Xeon E5 server they measured 64-byte DMA reads from an FPGA NIC with a minimum of 520 ns and a median of 547 ns, 99.9% of two million reads inside an 80 ns band. On a Xeon E3 of the same generation the minimum was lower, 493 ns, but the median was 1213 ns and the 99th percentile 5707 ns {{< cite "neugebauer-sigcomm18" "§6.1–6.2" >}}. A read that hits a line already in the last-level cache returns about 70 ns sooner than one served from DRAM {{< cite "neugebauer-sigcomm18" "§6.3" >}}. For a NIC loopback of a 128-byte packet, PCIe accounted for about 900 ns of a round trip near 1000 ns {{< cite "neugebauer-sigcomm18" "§2" >}}. These numbers are for the systems they measured; the point that carries over is that a read costs hundreds of nanoseconds, and that the root complex, not the adapter, decides how many.

> [!WARNING] Analogy
> A posted write is a store into a CPU's store buffer: it retires and the pipeline moves on. A non-posted read is a load that misses every cache: whatever depends on it stalls until the line comes back.

**What a read costs in concurrency.** A read holds a slot in the adapter until its completion returns. Neugebauer et al. work the consequence for a 40 Gb/s NIC: at line rate a 128-byte packet arrives about every 30 ns, so with about 900 ns of PCIe latency the NIC needs at least 30 DMAs in flight in each direction just to keep up, before counting descriptor fetches {{< cite "neugebauer-sigcomm18" "§2" >}}. This is the provisioning question [Ordering and Outstanding DMA Tracking](/dma/ordering-and-outstanding-dma-tracking) raised for the DMA engine's own slots, with a number attached.

**Why every cache in this book exists.** [QP Caching](/qp/qp-caching), [Key Caching](/mr/key-caching) and the rate limiter's [Caching](/congestion/caching) all keep a working set on chip because a miss is a read, and a read is the expensive kind of crossing. Kalia et al. put it in one line for ConnectX adapters: "a miss translates to a read over PCIe" {{< cite "kalia-atc16" "p. 6" >}}. The packet waiting on that miss waits out the full read latency above.

**Why the send path turns reads into writes.** [WQE Prefetch](/tx/wqe-prefetch) batches WQE reads so one request returns several WQEs and the latency is paid once per batch. Inline data in [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor) removes the gather read by copying the payload into the WQE. BlueFlame in [The Send Queue Ring](/tx/the-send-queue-ring) goes further: the CPU writes the WQE straight into the doorbell page, so the adapter never reads it at all {{< cite "rdmacore-mlx5-post-send-db" >}}. All three trade a read the adapter would wait on for work the CPU does with writes, which are posted and cost the CPU little.

> [!CAUTION] Gotcha
> Posted means the writer never learns when the write landed. That is why the adapter cannot tell an application, from PCIe alone, that its data is in memory, the gap [Ordering and Outstanding DMA Tracking](/dma/ordering-and-outstanding-dma-tracking) describes. Neugebauer et al. hit the same wall measuring write latency: a write cannot be timed directly, so they time a write followed by a read of the same address, relying on PCIe ordering to keep the read behind the write {{< cite "neugebauer-sigcomm18" "§4.1" >}}.

**What happens next.** A posted write being unacknowledged raises a second question besides latency: if the adapter writes data and then a CQE, both unacknowledged, what guarantees software sees them in that order? [Ordering and Relaxed Ordering](/pcie/ordering-and-relaxed-ordering) answers it.

## Interface reference

| Crossing | Kind | Overhead per packet | Who waits |
|---|---|---|---|
| Context, key or WQE fetch (a cache miss) | read request + completions | 24 B request, 20 B per completion | the adapter, for the full read latency |
| Gather of send data | read request + completions | 24 B request, 20 B per completion | the adapter |
| Scatter of received data | write | 24 B per MPS of data | nobody |
| CQE, event queue entry, MSI-X | write | 24 B | nobody |
| Doorbell, BlueFlame copy | write (from the CPU) | 24 B | nobody; the CPU moves on |

## References

The overhead figures, typical MPS and MRRS values and latency measurements come from Neugebauer et al.'s pcie-bench study, which models PCIe from the specification and measures it on real systems; this book has no copy of the PCIe specification. The cache-miss characterization is Kalia et al.'s, and BlueFlame is read from rdma-core's ConnectX provider.

{{< references >}}
