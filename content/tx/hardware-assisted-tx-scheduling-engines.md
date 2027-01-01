---
title: "Hardware-Assisted TX Scheduling Engines"
weight: 7
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Queue Pair Management asked whether an eviction policy runs as fixed silicon, a programmable engine, or a software trap. This chapter asks the same question of TX scheduling -- and unlike Queue Pair Management's version, it has dated, concrete evidence that at least some shipped RNICs sit at the software-driven end of that spectrum, not by choice so much as by not having built the alternative yet."
prev: /tx/multi-qp-tx-scheduling
next: /tx/mid-transaction-tx-reset
metaDescription: "Fixed silicon, a programmable engine or software: what runs TX scheduling in an RNIC, with dated evidence that some shipped NICs rely on software."
seoTitle: "Hardware-Assisted TX Scheduling Engines"
---

## Overview

A scheduling decision that has to run on every single arbitration between ready QPs can be hardwired at design time, built as a programmable engine a driver can retune without a hardware respin, or pushed out to software entirely. [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) already worked through this exact spectrum for cache eviction, and that reasoning applies here without needing to be re-derived -- what this chapter adds is dated, concrete evidence for where actual deployments have sat on it, not just the abstract tradeoff.

## Locator

![The master RNIC block diagram with WQE Fetch / TX Scheduler highlighted -- the same target as Multi-QP TX Scheduling, this chapter asks what hardware actually runs the policy that chapter named.](/images/tx/07-hardware-assisted-tx-scheduling-engines-locator.svg)

[Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) named the real candidate policies -- round-robin, weighted round-robin, priority. This chapter asks what actually executes whichever one a given design picks, the same fixed/programmable/software-driven question [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) already asked of QP Cache eviction.

## Block diagram

![Who runs TX scheduling: the same fixed-function/programmable/software-driven spectrum used elsewhere in this book, with evidence at each point -- SRNIC's round-robin scheduler fixed in its FPGA logic, NVIDIA's firmware-tuned QoS policy and the scheduling tree of weighted arbiters the mlx5 driver configures, and Justitia's tokens and shapers in the RDMA driver. A separate box below marks IEEE 802.1Qaz (ETS) as the same shape of policy one level up, sharing the port between traffic classes while QPs within a class still contend](/images/tx/07-hardware-assisted-tx-scheduling-engines-block.svg)

## Deep walkthrough

**The spectrum itself -- not re-derived, cross-referenced.** [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) already worked through the full latency-versus-flexibility tradeoff between fixed-function hardware, a programmable hardware engine, and a software-driven trap, for QP Cache eviction. Every word of that reasoning -- fixed silicon is fastest and least flexible; a programmable engine is the realistic middle ground most designs reach for; a software trap on every decision reintroduces exactly the round-trip RDMA hardware offload exists to remove -- applies to TX scheduling without modification. This chapter doesn't re-argue it a second time; it applies the same spectrum to a different decision (whose WQE gets the pipeline next, not which cache line gets evicted) and grounds where real evidence actually places it.

**The middle of the spectrum -- vendor-confirmed and software-configured.** [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) already named NVIDIA's account that its adapters run an internal QoS scheduling policy, and that the fix for a measured anomaly was a firmware upgrade retuning that policy rather than a hardware redesign {{< cite "husky-nsdi23" "p. 19" >}}. The mlx5 driver shows what the programmable part looks like from outside. The firmware exposes a tree of scheduling elements -- arbiters, virtual ports, traffic classes, groups of send queues, rate limiters -- each linked to a parent and carrying a bandwidth share and a maximum average rate, and each arbiter set to deficit-weighted round-robin, plain round-robin, ETS or traffic-class arbitration {{< cite "linux-mlx5-sched-elements" >}}; the driver builds that tree with a firmware command, for instance one weighted arbiter per group of virtual ports {{< cite "linux-mlx5-esw-tsar" >}}. Per-QP pacing is there too, for the QP types the adapter supports -- raw-packet QPs, and UD and UC where the capability is set, not RC {{< cite "linux-mlx5-pp-qpts" >}} -- with every paced QP pointing at an entry in one bounded table of rates, shared among QPs asking for the same rate {{< cite "linux-mlx5-rl-table" >}}. What isn't public is how arbitration among individual QPs inside those elements works; the tree configures shares between groups, not the order of one QP's WQEs against another's.

**The software-driven end.** Zhang et al. built Justitia in software, and present that as a strength: "Justitia works on existing RDMA NICs that do not have programmable packet schedulers" {{< cite "justitia-arxiv19" "p. 12" >}}. They also explain why a link scheduler alone wouldn't do. Titan and Loom "improve performance isolation on conventional NICs by programming on-NIC packet schedulers", but that "only schedules a single resource: the outgoing link" {{< cite "justitia-arxiv19" "p. 12" >}}, not the caches and processing units [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) found contended. Justitia's answer is a daemon handing out tokens round-robin, or by weight, enforced by shapers "implemented in the RDMA driver" {{< cite "justitia-arxiv19" "p. 7" >}} -- the software-driven end of the spectrum, chosen for portability across adapters rather than forced by the lack of anything on them.

**The fixed-function end.** SRNIC's send-queue scheduler sits here: round-robin over ready queues, wired into its scheduling logic, with weighted round-robin or strict priority available only by changing that policy module {{< cite "srnic-nsdi23" "p. 8" >}}. On an FPGA prototype that's a rebuild rather than a respin, but the policy is still a property of the hardware, not a setting. No shipping ASIC vendor documents scheduling this rigid, and the mlx5 evidence above points the other way.

**A standard for one level of it.** IEEE 802.1Qaz's Enhanced Transmission Selection defines bandwidth sharing between traffic classes: some classes served by strict priority, the rest sharing what's left by configured percentages {{< cite "ieee-8021qaz" >}}. An adapter implements it on its own transmit port, not just a switch: the mlx5 Ethernet driver's ETS handler maps priorities to traffic classes, groups them, and programs each class's bandwidth share into the adapter {{< cite "linux-mlx5-dcbnl-ets" >}}. But ETS arbitrates between traffic classes. Every QP sharing a class -- which a QP joins through its priority -- still competes inside it, and that per-QP arbitration is this chapter's subject.

> [!CAUTION] Gotcha
> Configuring ETS doesn't schedule QPs. It divides the port between traffic classes; QPs that share a class still contend with one another exactly as [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) describes.

**Deficit Round Robin -- the algorithm behind a weighted share.** Shreedhar and Varghese's deficit round-robin gives each queue a counter that gains a quantum each round and is spent on the bytes it sends, so queues sending variable-length packets get their fair share in constant work per packet {{< cite "shreedhar-ton96" >}}. It's the arbitration type the mlx5 firmware names first among its scheduling elements' choices, as deficit-weighted round-robin {{< cite "linux-mlx5-sched-elements" >}}.

**Arbitrating among thousands of mostly idle QPs.** Every policy above chooses among QPs that currently have ready work. An adapter can be tracking many thousands of QP contexts, most of them idle at any instant, and a scheduler that walked them all each cycle would waste most of its time. SRNIC publishes the answer it chose: eligibility is tracked per QP in the QP context -- whether the send queue has work, whether congestion control has granted credit, whether it's already queued -- and events update it: a doorbell, a credit update, the queue being scheduled. Only a QP with both work and credit joins a ready queue of QP numbers, which is all the scheduler walks {{< cite "srnic-nsdi23" "p. 8" >}}. At two bytes per entry, 10,000 send queues need 19.5 KB {{< cite "srnic-nsdi23" "p. 8" >}}.

> [!IMPORTANT] Food for Thought
> SRNIC's ready queue is plain round-robin, and its state lives in each QP's context. What would a weighted or deficit-based policy add to that per-QP state, and where would you keep a per-QP deficit counter so the scheduler doesn't have to fetch a context it may have evicted just to decide whether that QP goes next?

**What happens next.** This chapter closes the scheduling question this part opened with [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) and continued through [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling). What's left is a question orthogonal to all of it: what happens to a WQE caught mid-fetch, mid-build, or mid-schedule when the QP it belongs to resets underneath it.

> [!TIP] Why
> The same design tension [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) named applies here, with evidence at each point. A vendor building toward NVIDIA's position -- a firmware-tunable policy and a software-configured scheduling tree -- can fix a measured fairness problem without a hardware respin, at the cost of building and validating that programmability. A design like SRNIC's fixes one policy in logic and keeps the state small. Justitia shows the software end works on any adapter, but only reaches what software can see: it shapes how much each application sends, after the adapter's internal resources have already been shared out. Neither position is free, and the evidence shows each one in use rather than a single answer.

[Mid-Transaction TX Reset](/tx/mid-transaction-tx-reset) closes this part: what happens to a WQE caught mid-fetch, mid-build, or mid-schedule when its owning QP resets underneath it.

## References

No standard governs what hardware runs a QP scheduling policy; IEEE 802.1Qaz standardizes only the traffic-class level above it. The sources are NVIDIA's account reported by Kong et al., the scheduling interfaces the mlx5 driver programs, SRNIC's published scheduler, Justitia's software scheduler, and the deficit round-robin algorithm.

{{< references >}}
