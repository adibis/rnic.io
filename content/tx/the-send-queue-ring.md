---
title: "The Send Queue Ring"
weight: 2
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Posting a Work Request doesn't move a single byte -- it writes a WQE into a ring in host memory and rings a doorbell. This chapter is the ring itself: how it wraps around without a modulo, how a shared index survives being touched by both an untrusted process and a privileged hardware pipeline, and the optimization that hands the adapter a WQE without a fetch."
prev: /tx/the-wqe-and-the-send-queue-descriptor
next: /tx/wqe-prefetch
metaDescription: "The RDMA Send Queue ring: posting WQEs, the doorbell, producer and consumer indices, wrapping by masking, the N-1 rule, and BlueFlame."
seoTitle: "The RDMA Send Queue Ring and Doorbell"
---

## Overview

A Send Queue's WQEs live in a ring in host memory -- a fixed-size, circular buffer software writes into and hardware reads from, tracked by a producer index (software's next write position) and a consumer index (the oldest entry hardware hasn't finished with). Hardware's read position runs ahead of the consumer index: a fetched WQE keeps its slot until it completes, because a retransmission may still need it. The kernel's software RoCEv2 engine shows the split plainly: on a retry its requester rewinds the read position to the consumer index and resends from there {{< cite "linux-rxe-req-retry" >}}, while the consumer index advances only as WQEs complete. Posting a Work Request writes a WQE into the ring at the producer index and advances it; it does not, by itself, move any data. A separate act -- ringing the doorbell -- is what actually tells hardware new work exists.

## Locator

![The master RNIC block diagram with Host Memory / Descriptor Rings and WQE Fetch / TX Scheduler both highlighted -- this chapter covers the ring itself and the doorbell that tells the fetch stage it has new work.](/images/tx/02-the-send-queue-ring-locator.svg)

[The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor) covered what one entry contains. This chapter covers the structure holding every entry for one Send Queue, and how hardware learns a new one exists.

## Block diagram

![An 8-slot Send Queue ring wrapping back to slot 0, with a consumer index and producer index each pointing into the ring and the slots between them shaded amber as posted-but-unfetched, captioned with the N-1 usable-capacity rule; below it, two notification paths to WQE Fetch -- an ordinary producer-index write through an MMIO doorbell register, and a dashed BlueFlame path copying a small WQE's bytes into a UAR buffer along with the notification, so the adapter needn't fetch it from the ring.](/images/tx/02-the-send-queue-ring-block.svg)

{{< flow "sq-ring" >}}

## Deep walkthrough

**Ring structure -- addressed by index, wrapped by masking, not modulo.** A ring's private tracking state needs, at minimum, a buffer pointer and size, an element size, and a way to wrap an index back to the start once it runs off the end. Constraining the slot count to a power of two lets that wrap happen as a bitwise AND against a fixed mask rather than a division -- `(index + 1) & index_mask`. Both public implementations make that trade: the mlx5 user-space provider rounds every send queue up to a power of two {{< cite "rdmacore-mlx5-sq-ring" >}} and masks its posting counter to find the slot {{< cite "rdmacore-mlx5-wqe-index" >}}, and Soft-RoCE advances its indices with exactly that AND {{< cite "linux-rxe-queue-full" >}}.

**The off-by-one a ring of wrapped indices needs.** If the indices are stored already wrapped, a ring where the producer index equals the consumer index is *empty* -- which means a ring with N slots can only ever hold N-1 posted-but-unconsumed entries, because filling all N would wrap the producer index back onto the consumer index, indistinguishable from empty. Soft-RoCE takes exactly this route: its header states that a queue's capacity "is one less than the number of element slots", its full test is `((prod + 1 - cons) & mask) == 0`, and it sizes each queue to one slot more than requested before rounding up {{< cite "linux-rxe-queue-design" >}} {{< cite "linux-rxe-queue-init" >}}. The other resolution keeps free-running counters wider than the ring and masks them only to address a slot: the difference between them is the occupancy, and all N slots are usable. The mlx5 provider counts this way -- the queue is full when head minus tail reaches the number of WQEs it can post {{< cite "rdmacore-mlx5-wq-overflow" >}}.

> [!NOTE] Concept
> With wrapped indices, a ring of N slots holds at most N-1 entries: filling all N would make producer-equals-consumer mean both "full" and "empty". Counters that run free and are masked only to address a slot avoid the ambiguity, and the lost slot, by keeping the occupancy as their difference.

**Producer and consumer indices are shared, cross-privilege state, with synchronization consequences that follow directly.** The producer index lives in memory a user-space process writes directly (kernel bypass, the same fact [What Is RDMA](/overview/what-is-rdma) opened this book with), and whoever consumes the ring can't trust it. Soft-RoCE, which consumes the ring in the kernel, says so in its own header: the user's index is not trusted, so it's masked before use to keep reads in bounds, and the consumer's own index is kept in a private copy, publishing to the shared one only when it changes, because the user could overwrite the shared value {{< cite "linux-rxe-queue-design" >}}. Reads of the other side's index are acquire loads and updates of its own are release stores {{< cite "linux-rxe-queue-producer" >}} -- ordering, not a lock, because a lock would reintroduce exactly the per-operation kernel involvement RDMA's model exists to remove. A hardware adapter splits the bookkeeping differently. The mlx5 provider keeps both counters in user space: its head advances on post, and its tail advances when software polls the completion for that WQE {{< cite "rdmacore-mlx5-sq-tail" >}}. The adapter learns the head from a doorbell record in host memory and the doorbell write, and a write barrier orders the WQE before the doorbell record and the record before the doorbell {{< cite "rdmacore-mlx5-post-send-db" >}}. The adapter's own fetch position is internal to it.

**Ringing the doorbell -- a measured mechanism, not a black box.** Kong et al. (NSDI 2023) model this step's PCIe cost directly: "To post a work request, users need to ring the RNIC's doorbell through memory-mapped IO (MMIO). Each MMIO has a fixed aligned size 64-byte" {{< cite "husky-nsdi23" "p. 18" >}}. What the mlx5 provider actually writes, in the ordinary case, is eight bytes -- the start of the WQE's control segment, which names its position in the ring {{< cite "rdmacore-mlx5-post-send-db" >}}. From there the adapter fetches the WQE from host memory, resolves the context it needs (this QP's live state, an SGE's `lkey`) against on-chip caches -- falling back to a host-memory fetch on a miss, exactly the cost [QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) already quantified -- and only then builds a packet. The same paper's diagram of the adapter draws a "TX Pipeline (Processing Unit)" and an "RX Pipeline (Processing Unit)" as separate blocks sharing the caches between them {{< cite "husky-nsdi23" "p. 5" >}}, the same split this book's master diagram makes.

{{% details title="Aside: BlueFlame -- a named, non-standard optimization" closed="false" %}}
Mellanox's BlueFlame hands the adapter a whole WQE along with the notification, so the adapter needn't fetch it. The WQE is still written into the ring first; then, instead of the eight-byte doorbell, the mlx5 provider copies the whole WQE, in 64-byte pieces, into a BlueFlame buffer in the UAR (User Access Region -- device memory mapped for direct user-space access) {{< cite "rdmacore-mlx5-post-send-db" >}}. "Small" has a precise meaning: the provider takes this path only when the post call carries a single WQE and that WQE fits in half the device's BlueFlame register, the two halves alternating between posts {{< cite "rdmacore-mlx5-bf-regs" >}}. The kernel reports the register's size only on systems where write-combining works {{< cite "linux-mlx5-bf-reg-size" >}}, and an environment setting turns the path off {{< cite "rdmacore-mlx5-bf-env" >}}. The copy takes care: it avoids the C library's memory copy because string-move instructions "do not guarantee order of copying" {{< cite "rdmacore-mlx5-bf-copy" >}}, and it flushes the CPU's write-combining buffers while still holding the lock, or two CPUs' doorbells could reach the adapter in the wrong order {{< cite "rdmacore-mlx5-post-send-db" >}}. No standard defines any of this, and other vendors' equivalents needn't work the same way.
{{% /details %}}

**What happens next.** A doorbell ring (BlueFlame or ordinary) is where this chapter's job ends and the fetch side begins: getting that referenced WQE, or several WQEs ahead of when they're strictly needed, actually resident on-chip is [WQE Prefetch](/tx/wqe-prefetch)'s subject next.

> [!TIP] Why
> A ring buffer addressed by masking rather than modulo, and a capacity rule that never lets producer and consumer collide ambiguously, are both instances of the same design principle: pay a small, fixed cost (a power-of-two size, and either one lost slot or counters wider than the ring) to make every subsequent operation cheap and branch-free, rather than handling the ambiguous case explicitly on every single push and pop. BlueFlame makes a related trade at a different layer: copying the WQE into a UAR alongside the doorbell costs more CPU-side work per post (a larger, write-combined MMIO write) in exchange for sparing the adapter its fetch of the WQE across PCIe for small, latency-sensitive messages -- a trade that only pays off when the message is small enough that the extra CPU-side copy is cheaper than the PCIe fetch it avoids, which is exactly why it exists as an optional path rather than replacing the ordinary ring entirely.

[WQE Prefetch](/tx/wqe-prefetch) is next: what happens between a doorbell ring and a WQE actually being on-chip and ready for the pipeline to build a packet from.

## References

No standard defines a send queue's ring, its doorbell or write-combining mechanisms like BlueFlame. The ring discipline is cited to the two implementations whose code is public, the kernel's software RoCEv2 engine and the mlx5 user-space provider, and the doorbell's cost to Kong et al.'s measurements.

{{< references >}}
