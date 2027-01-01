---
title: "Hardware-Assisted Key Cache Eviction"
weight: 8
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Queue Pair Management asked what runs an eviction policy: fixed silicon, a programmable engine, or a trap to software. This chapter asks that question once, in one paragraph, and then asks a second one Queue Pair Management never had to: what runs the retirement of a key, and what does it cost the lookups running beside it."
prev: /mr/key-cache-eviction-policy
next: /mr/mid-transaction-deregistration
metaDescription: "What runs Key Cache eviction in an RNIC, fixed silicon, a programmable engine or software, and how retiring a key reaches the adapter."
seoTitle: "Hardware-Assisted Key Cache Eviction"
---

## Overview

[Key Cache Eviction Policy](/mr/key-cache-eviction-policy) named two ways an entry leaves the Key Cache: ordinary capacity-pressure eviction, which picks one victim translation at a time, and retirement on deregistration, which has to make a specific key stop resolving wherever a copy of it lives. This chapter asks what actually runs each one. The first question is identical to one this book has already answered; the second is new.

## Locator

![The master RNIC block diagram with the Key Cache highlighted, the same target as the Key Cache Eviction Policy chapter -- this chapter asks what hardware actually runs each mechanism.](/images/mr/08-hardware-assisted-key-cache-eviction-locator.svg)

## Block diagram

![Two panels: a smaller, desaturated copy of Queue Pair Management's fixed-function/programmable/software-driven eviction-engine spectrum on the left, captioned as identical and not re-derived; on the right, a deregister(key N) call reaching the Key Cache by one of two paths the drivers show -- mlx4's firmware command handing the MPT entry back to software, or mlx5's work request on the driver's key-update QP -- retiring only key N's slot, with an in-flight lookup token on that slot and a red question mark asking whether retirement waits for it; Soft-RoCE waits for every holder, and no hardware vendor documents its answer.](/images/mr/08-hardware-assisted-key-cache-eviction-block.svg)

## Deep walkthrough

**Capacity-pressure eviction runs on the same spectrum [Queue Pair Management](/qp/) already built.** [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) worked through the full fixed-function/programmable/software-driven tradeoff for the QP Cache, and because nothing about choosing a victim depends on whether the line holds a context or a translation, that entire analysis carries over to MTT/MPT eviction without modification: the same latency-versus-flexibility spectrum, the same reasoning about why a programmable-but-hardware-resident engine is the realistic middle ground most designs reach for, the same conclusion that a software trap on every miss reintroduces the round-trip RDMA hardware offload exists to remove. [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) is the one place it's argued, and it applies here exactly as written.

**Retiring a key is not a smaller version of eviction -- it's a different operation.** Ordinary eviction, however it's decided, always has the same shape: pick one occupied slot, write it back if dirty, free it, fill it with the incoming translation. Retirement has none of that shape. There's no incoming translation waiting for the space and no victim to choose; one specific key has to stop resolving -- its table entry and any cached copy of it -- before the pages behind it can be unpinned. Two driver generations from one vendor show two different paths for delivering that request to the adapter. mlx4 sends a firmware command that hands the protection-table entry back from hardware ownership to software, and the command fails if memory windows are still bound to the region {{< cite "linux-mlx4-hw2sw-mpt" >}}. mlx5 instead posts a work request on a dedicated QP the driver creates for memory-key updates {{< cite "linux-mlx5-umr-qp" >}}, marking the key free, and waits for it to complete {{< cite "linux-mlx5-revoke-mr" >}}. On mlx5, then, retirement travels the same send pipeline as ordinary work, scheduled against everything else the adapter is doing -- which is where, by NVIDIA's account, a stream of deregistrations got the priority that hurt a neighbour's throughput {{< cite "husky-nsdi23" "p. 19" >}}.

**What retirement has to coordinate with.** [Shared-MR Arbitration](/mr/shared-mr-arbitration) named the general problem: a lookup in flight against an entry that's being retired can, in principle, complete against a translation that's going away or be cut off partway through. [Mid-Transaction Deregistration](/mr/mid-transaction-deregistration) sharpens it for a DMA burst that has already resolved its translation. Software RoCE's answer is a full fence: deregistration first removes the key from the lookup index so nothing new can find it, then waits until every operation still holding the region has let go {{< cite "linux-rxe-cleanup" >}}. How hardware fences the same moment isn't documented; mlx5's driver labels the retirement step "Stop DMA" and releases the pinned pages only after it returns {{< cite "linux-mlx5-dereg-order" >}}, which says the adapter has finished with the key by then, not how it got there.

**Why this is the one place [Memory Region / Key Table](/mr/)'s hardware question is new.** [Queue Pair Management](/qp/)'s QP Cache never had to retire an entry that other connections depend on: tearing down a QP retires only that QP's own context, which no other QP looks up. A memory region's key is shared -- any number of QPs, local and remote, may present it -- and it can be deregistered while they still hold it, so the retirement path has to be correct against concurrent lookups, and -- as the measurements in [Key Cache Eviction Policy](/mr/key-cache-eviction-policy) show -- fast enough for its owner without starving everyone else. The eviction-engine question [Queue Pair Management](/qp/) answered stays answered here. The retirement-path question has no [Queue Pair Management](/qp/) analog to point back to.

> [!TIP] Why
> Sending retirement through a work request rather than a firmware command, as mlx5 does, buys throughput and ordering: the update queues behind and alongside other operations on the adapter's own pipeline instead of waiting on a slower command interface, and it completes like any other work request. The cost is that it competes with data traffic for that pipeline, and how the adapter prioritizes it becomes a tenant-isolation decision -- one NVIDIA's own analysis says it got wrong for a deregistration-heavy neighbour {{< cite "husky-nsdi23" "p. 19" >}}. A firmware command path keeps control work off the data pipeline at the price of command latency on every registration change; which tradeoff a given chip makes is visible only through its driver.

> [!IMPORTANT] Food for Thought
> If you had access to a real RNIC and wanted to find out whether deregistration fences against in-flight lookups, what would you actually measure? What experiment would distinguish "retirement waits for the burst" from "retirement runs through, and any torn-down read is undefined behavior that just happens not to fail in your test"?

[Mid-Transaction Deregistration](/mr/mid-transaction-deregistration) closes this part by taking the fencing question down to a single DMA burst: what happens to one transfer, already in progress, when the translation it depends on disappears out from under it mid-burst.

## References

No standard governs what hardware runs key-cache eviction or key retirement. The retirement paths are cited to the mlx4, mlx5 and Soft-RoCE drivers, and the scheduling consequence to Kong et al.'s report of NVIDIA's analysis.

{{< references >}}
