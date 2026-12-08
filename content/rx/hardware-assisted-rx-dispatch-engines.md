---
title: "Hardware-Assisted RX Dispatch Engines"
weight: 7
date: 2026-09-09
publishDate: 2026-09-09
draft: false
description: "The receive path has a constraint the transmit side never faces: a packet already crossed the wire before this pipeline gets a say in when it arrives. This chapter asks the same fixed-versus-programmable question TX Pipeline asked of transmit scheduling, and finds a real structural reason the honest answer may differ."
prev: /rx/multi-qp-rx-arbitration
next: /rx/mid-transaction-rx-reset
metaDescription: "Fixed or programmable receive dispatch in an RNIC, and why a packet that has already crossed the wire constrains the answer more than on transmit."
seoTitle: "Hardware-Assisted RX Dispatch Engines"
---

## Overview

A dispatch decision that has to run on every single arrival competing for shared parsing and placement hardware can be hardwired at design time, built as a programmable engine, or pushed out to software. [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) already worked through this exact spectrum in full, and that reasoning applies here without needing to be re-derived. What this chapter adds is a real structural argument for where the receive side is likely to sit on it, distinct from the transmit side's answer -- not because less thought went into receive-side hardware, but because the receive side faces a constraint transmit scheduling does not.

## Locator

![The master RNIC block diagram with RX Parser / Reassembly highlighted -- the same target as Multi-QP RX Arbitration, this chapter asks what hardware actually runs the policy that chapter named.](/images/rx/07-hardware-assisted-rx-dispatch-engines-locator.svg)

[Multi-QP RX Arbitration](/rx/multi-qp-rx-arbitration) named the candidate policies. This chapter asks what actually executes whichever one a given design picks -- the same fixed-versus-programmable-versus-software-driven question [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) and [Hardware-Assisted TX Scheduling Engines](/tx/hardware-assisted-tx-scheduling-engines) already asked of two other resources.

## Block diagram

![The same three-position spectrum used in the two earlier hardware-assisted chapters -- fixed-function / programmable engine / software-driven -- redrawn for RX dispatch, with the software-driven position shown faded and a callout explaining why a wire-rate arrival gate resists the software-trap pattern the transmit side's own software-driven example used, and a footer noting that published receive-side designs use software and firmware only for exceptions.](/images/rx/07-hardware-assisted-rx-dispatch-engines-block.svg)

## Deep walkthrough

**The spectrum itself -- not re-derived, cross-referenced.** [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) already worked through the full latency-versus-flexibility tradeoff between fixed-function hardware, a programmable engine, and a software-driven trap. Every part of that reasoning -- fixed silicon is fastest and least flexible; a programmable engine is the realistic middle ground most designs reach for; a software trap on every decision reintroduces exactly the round-trip RDMA hardware offload exists to remove -- applies here as directly as it applied to transmit scheduling. This chapter does not re-argue it a second time; it applies the same spectrum to a different decision and reasons about where the receive side's own constraints are likely to place it.

**A constraint the transmit side never has to face.** [Multi-QP TX Scheduling](/tx/multi-qp-tx-scheduling) covered a decision hardware makes about work it already holds -- WQEs sitting in host memory, under no time pressure to be serviced within any fixed window, because nothing forces a Send Queue's ring to drain at any particular rate. This chapter's decision is not that shape of problem: a packet has already crossed the wire and arrived before this pipeline gets any say in the matter, and every packet's sequence-number check has to complete quickly enough that the shared parsing and placement hardware keeps pace with line rate rather than accumulating an ever-growing backlog. A dispatch decision on the receive side is under a real timing pressure the transmit-side scheduling decision simply does not share.

**Why that constraint argues against software on the common path, and not on every path.** [Hardware-Assisted TX Scheduling Engines](/tx/hardware-assisted-tx-scheduling-engines) documented transmit-side scheduling pushed entirely into software, built because the hardware it targeted had no programmable packet scheduler. On the receive side, a software trap on every arriving packet would put a round trip on a path that has to sustain line rate. The published designs that do use software on the receive side use it for exceptions only. SRNIC handles in-order packets in hardware and sends only the out-of-order ones to software on the host, which keeps the per-QP bitmaps in host memory; the design rests on loss being rare, so "most traffic is handled by hardware directly" {{< cite "srnic-nsdi23" "p. 9" >}}. NVIDIA described its UD and UC RNR handling as logic that "involves firmware", unlike RC's dedicated procedure {{< cite "husky-nsdi23" "p. 19" >}}, and that path was the one SR-IOV failed to isolate ([Single-QP RX Stalls](/rx/single-qp-rx-stalls)). The split those two sources share -- a fixed fast path, slower programmable or software handling for the rare case -- is the shape the timing argument predicts.

**What is and is not known about where real implementations sit.** This chapter has less public evidence than either earlier hardware-assisted chapter. [Hardware-Assisted TX Scheduling Engines](/tx/hardware-assisted-tx-scheduling-engines) could cite a vendor's statement that its internal scheduling priorities are set by firmware; nothing equivalent has been published about how an adapter chooses among QPs' arriving work. The evidence above places exception handling -- out-of-order packets, unreliable-transport RNR -- in software or firmware. Where the common-case dispatch decision sits, in fixed logic or in a programmable engine, no source this book found says. That is stated here as a reasoned expectation, not a sourced fact.

**What happens next.** This chapter closes the arbitration question this part opened with [Single-QP RX Stalls](/rx/single-qp-rx-stalls) and continued through [Multi-QP RX Arbitration](/rx/multi-qp-rx-arbitration). What remains is a question orthogonal to all of it: what happens to a packet caught mid-parse, mid-sequence-check, or mid-reassembly when the Queue Pair it belongs to resets underneath it.

> [!TIP] Why
> The same tension [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) and [Hardware-Assisted TX Scheduling Engines](/tx/hardware-assisted-tx-scheduling-engines) both named applies here with an additional real constraint layered on top: a receive-side dispatch decision has to keep pace with an arrival rate this pipeline does not control, which makes the software-driven end of the spectrum a structurally worse fit here than it was for transmit scheduling, where a working example shows it is viable; on the receive side, the published designs confine software and firmware to the exceptions. A vendor building fixed or narrowly-programmable receive-side dispatch hardware accepts less runtime flexibility in exchange for a dispatch decision that cannot become the bottleneck limiting how fast this pipeline can sustain line rate -- a trade the timing pressure above makes considerably more attractive here than it was for a transmit-side decision with no equivalent deadline.

[Mid-Transaction RX Reset](/rx/mid-transaction-rx-reset) is next: what happens to a packet caught mid-parse, mid-check, or mid-reassembly when its owning Queue Pair resets underneath it.

## References

No IETF or IBTA standard governs which hardware runs a receive-side dispatch policy; it is implementation-specific silicon and firmware design. SRNIC's paper is the source for an out-of-order path in host software, and Kong et al.'s Husky study for NVIDIA's account of firmware in UD and UC RNR handling. Where the common-case decision sits is this book's reasoning.

{{< references >}}
