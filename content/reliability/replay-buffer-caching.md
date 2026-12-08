---
title: "Replay Buffer Caching"
weight: 4
date: 2026-09-09
publishDate: 2026-09-09
draft: false
description: "Every other cached resource in this book competes for the same shared SRAM. The Replay Buffer is no exception, and its own working set is shaped by something neither the QP Cache nor the Key Cache has to think about: how fast acknowledgments actually come back."
prev: /reliability/message-completion-and-the-msn
next: /reliability/the-retry-and-rnr-timeout-state-machines
metaDescription: "An RNIC's Replay Buffer shares on-chip SRAM with every other cache, and its working set is set by how fast ACKs come back."
seoTitle: "Replay Buffer Caching in RDMA NICs"
---

## Overview

[QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) both established the same fact for two different resources: a real adapter's on-chip SRAM is small, shared, and expensive, and every structure with a working set larger than what fits on-chip pays a measurable cost when it doesn't fit. The Replay Buffer is a third instance of exactly that question, with one wrinkle the other two don't share -- its working set isn't shaped by how many distinct QPs or memory regions a workload happens to touch, but by how long an entry has to survive before an acknowledgment retires it.

## Locator

![The master RNIC block diagram with the Replay Buffer highlighted in front of its backing store, in the same visual family as QP Caching and Key Caching's own locator treatment.](/images/reliability/04-replay-buffer-caching-locator.svg)

[The Replay Buffer](/reliability/the-replay-buffer) covered what this structure holds and how it's addressed. This chapter covers where it actually lives while a QP's outstanding requests wait on acknowledgment.

## Block diagram

![Where retransmission state could live: the adapter's on-chip SRAM as Kong et al. describe NVIDIA adapters, with an ICM cache for QP, CQ and MR contexts and a separate MTT/MPT cache, and a dashed slot for per-packet retransmission state no vendor publishes; below it, Soft-RoCE keeping no replay store and rebuilding from the Send Queue, and SRNIC sizing a table to the bandwidth-delay product and then removing it -- captioned with the bandwidth-delay product as what sizes the working set](/images/reliability/04-replay-buffer-caching-block.svg)

## Deep walkthrough

**Where retransmission state could live, and what's published.** [Key Caching](/mr/key-caching) described NVIDIA adapters as Kong et al. do: an ICM cache where QP, CQ and memory-region contexts compete for the same lines, and a separate MTT/MPT cache for translations. Retransmission state appears in neither description, and no vendor publishes whether its adapters keep any per-packet retransmission state on chip, or where. The published designs keep as little as they can. Soft-RoCE keeps none beyond the QP's PSN pointers: a retry rebuilds packets from the WQEs still in the Send Queue {{< cite "linux-rxe-req-retry" >}}. SRNIC's model of a selective-repeat RNIC sizes a per-QP Outstanding Request Table to the bandwidth-delay product -- 500 entries of 24 bytes for a 100 Gbps, 40 µs path, 11.7 KB per QP and 114.4 MB for 10K QPs {{< cite "srnic-nsdi23" "p. 5–6" >}} -- against the roughly 2 MB of on-chip memory it cites for a Mellanox RNIC, and so removes the table, carrying its fields in packet headers instead {{< cite "srnic-nsdi23" "p. 8–9" >}}. Per-packet replay state is expensive enough that the one design to account for it chose not to cache it at all.

**What actually determines this working set's size, and why it's not like the other two.** A QP Cache's working set is shaped by how many distinct QPs are actively carrying traffic; a Key Cache's is shaped by how many distinct memory regions are actively being touched. Both are, roughly, a function of how much a workload has open at once. A Replay Buffer's working set is shaped by something else entirely: not how many QPs exist, but how many packets each one currently has outstanding and unacknowledged -- which is itself a function of round-trip time -- the reason SRNIC sizes its table to the bandwidth-delay product {{< cite "srnic-nsdi23" "p. 5–6" >}}. A connection to a nearby peer with fast, frequent acknowledgments keeps very little replay state resident at any moment, because entries retire almost as quickly as they're created. A connection to a distant peer, or one whose acknowledgments arrive in batches rather than promptly, keeps substantially more outstanding at once, for the same volume of application traffic. Two workloads sending identical amounts of data can put very different pressure on this specific cache, purely because of the network path between them, not because of anything the application itself is doing differently.

**What a miss actually costs here.** [QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) both describe a miss as a lookup that fails to resolve on-chip, falling through to a backing-store fetch before the pipeline can proceed. A Replay Buffer miss has the same shape but a different moment of impact: it isn't discovered on the fast path of ordinary traffic, since nothing about sending a new packet or receiving an in-order acknowledgment needs to consult this structure at all except to retire an entry. It's discovered specifically when a timer expires or a NAK arrives and a retransmission has to read an entry back to rebuild the packet -- meaning a Replay Buffer miss adds backing-store latency to a path that has, by definition, already been slow enough to trigger a timeout. A cache miss on this structure compounds a connection that's already having a bad time, rather than adding a small tax to an otherwise-healthy one.

**What happens next.** This chapter has established what the Replay Buffer's working set depends on, and how little of it published designs keep on chip. What happens when that working set can't fit at all -- not a transient miss, but sustained pressure against provisioned capacity -- is [Replay Buffer Capacity and Backpressure](/reliability/replay-buffer-capacity-and-backpressure)'s subject, several chapters ahead once this part's other machinery is in place.

> [!NOTE] Concept
> A QP Cache's working set is sized by how many QPs are active; a Key Cache's by how many memory regions are touched. A Replay Buffer's working set is sized by neither -- it's a function of round-trip time. Two workloads sending identical data can put very different pressure on this specific cache, purely because of the network path between them.

> [!TIP] Why
> Sizing on-chip capacity for this structure against a fixed number of QPs, the way a naive design might reason about the QP Cache, would badly misjudge the actual working set here, because two identical QP counts can produce wildly different replay-buffer pressure depending purely on path latency to each QP's peer. A design that instead sizes against typical round-trip time for its expected deployment -- a datacenter fabric with microsecond-scale RTTs needs far less resident replay state per QP than a longer-haul deployment would -- is reasoning about the right variable, as SRNIC's bandwidth-delay sizing does, even though no vendor states what its adapters provision. The tradeoff is the one every on-chip structure pays: generous headroom for this resource competes against headroom for everything else in the same SRAM budget, and a design tuned for one deployment's typical latency profile may fit a very different one poorly.

## References

No IETF or IBTA standard governs on-chip replay storage or its working set. The cache organisation is Kong et al.'s description of NVIDIA adapters, cited in Key Caching; the sizing of per-packet retransmission state is SRNIC's, and the rebuild-from-the-Send-Queue design is the kernel's software RoCEv2 engine's. What any commercial adapter keeps on chip for retransmission is not published.

{{< references >}}
