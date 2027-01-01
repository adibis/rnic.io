---
title: "Key Cache Eviction Policy"
weight: 7
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "The Key Cache carries the QP Cache's eviction-policy question unchanged, plus one the QP Cache never faced: on shipped hardware, a neighbour that keeps deregistering memory regions can halve your bandwidth and nearly triple your translation miss rate -- and the vendor's explanation isn't the one the measurements first suggested."
prev: /mr/shared-mr-arbitration
next: /mr/hardware-assisted-key-cache-eviction
metaDescription: "Key Cache eviction in an RNIC: the per-entry policy question, and why a neighbour's MR deregistrations degrade translation-cache hit rates."
seoTitle: "RDMA Key Cache Eviction Policy"
---

## Overview

[Key Caching](/mr/key-caching) established that translations are cached on-chip in front of the Key Table, beside the context cache [Queue Pair Management](/qp/)'s QP contexts live in and drawing on the same small SRAM budget, with a measured miss cost once a workload touches more regions than fit. [Shared-MR Arbitration](/mr/shared-mr-arbitration) covered what happens when multiple QPs reference one live entry at the same time. This chapter asks what happens when an entry has to leave that cache. Ordinary capacity pressure needs a policy to pick a victim, exactly as the QP Cache did. Deregistration adds a second departure the QP Cache never had -- a key retired out from under its cached copy -- and, measured on real hardware, a third effect that's easy to mistake for it: a neighbour's deregistrations degrading *your* translation hit rate.

## Locator

![The master RNIC block diagram with MR/Key Table and Key Cache highlighted -- this chapter covers what decides which cached translation gets evicted, and the separate mass-invalidation trigger deregistration causes.](/images/mr/07-key-cache-eviction-policy-locator.svg)

## Block diagram

![Two side-by-side panels: capacity pressure, where an Eviction Policy weighs recency, priority, and dashed error-state input to pick one victim slot in a full Key Cache and write it back to the MR/Key Table if dirty; and deregistration, where a neighbour's deregister() call retires one key's entry while the others stay, and the same calls pass through the adapter's scheduler, which serves them first, so a victim's work waits behind them -- 96.6 to 48.0 Gbps and an MTT miss rate of 17.2% to 49.1% in Kong et al.'s ConnectX-5 measurement, with the cause as NVIDIA's analysis gives it.](/images/mr/07-key-cache-eviction-policy-block.svg)

{{< flow "shared-cache" >}}

## Deep walkthrough

**The ordinary case: picking a victim.** When the cache is full and a translation not currently resident needs servicing, something already cached has to leave first, and [Eviction Policy](/qp/eviction-policy) already worked through the three shapes that decision can take: LRU (evict whichever cached translation has gone longest untouched), priority-weighted (let software pin translations belonging to latency-sensitive connections against eviction), and error-weighted (evict translations tied to MRs or QPs already showing trouble first, on the theory that they're cheaper to re-fetch than to keep). Every word of that chapter's reasoning about the tradeoff — recency as an imperfect predictor, priority weights needing an external owner, error-weighting coupling the cache to state it doesn't otherwise track — applies to MTT/MPT entries without modification. The mechanism doesn't change just because the cached object is a translation instead of a QP context.

**A second reason an entry leaves: its key is retired.** Deregistration has to make the adapter stop honoring the key, wherever a copy of its entry lives. The mlx5 driver does it with a single targeted update to that one key, marking it free {{< cite "linux-mlx5-revoke-mr" >}}; the adapter then has to treat any cached copy of the entry as gone. How it does that -- invalidating the one entry in place, or something coarser -- isn't documented.

**What deregistration measurably does to everyone else.** Kong et al. measured it on an NVIDIA ConnectX-5. A victim connection running alone reached 96.6 Gbps at a 17.2% MTT cache miss rate; with a neighbour repeatedly *registering* MRs it barely moved, to 95.9 Gbps at 22.9%; with a neighbour repeatedly *deregistering* MRs it fell to 48.0 Gbps at 49.1% {{< cite "husky-nsdi23" "p. 6" >}}. The asymmetry is the finding: registration and deregistration are both control-plane calls, but only teardown reached across into another tenant's data path.

The tempting explanation is that a deregistration flushes the whole translation cache -- clearing every tenant's entries to be sure no stale one survives -- and that is what the authors first speculated {{< cite "husky-nsdi23" "p. 6" >}}. NVIDIA's own analysis, which the same paper reports, is different: deregistration operations get higher priority in the adapter's internal QoS scheduling than other work, so a stream of them is serviced ahead of the victim's traffic and drives up its cache misses; the proposed remedy is lowering that priority, not changing what gets invalidated {{< cite "husky-nsdi23" "p. 19" >}}. That's the account to build on: the vendor's explanation of its own hardware, given after the measurement, over a hypothesis offered before it.

> [!CAUTION] Gotcha
> Don't model deregistration as a cache flush. The measured damage is real, but on the one adapter where the vendor has explained it, the cause is scheduling priority: teardown work jumps the queue ahead of other tenants' operations. A design question about "how wide is the invalidation" may be the wrong question for the harm you're trying to prevent.

**What this means for "the" eviction policy.** Whichever of LRU, priority-weighted, or error-weighted policy governs ordinary capacity pressure, it isn't the whole story of who loses cache residency. How the adapter schedules control-plane work against data-plane work decides it too, and that's a knob outside the cache.

Beyond the deregistration measurements, this chapter shares [Queue Pair Management](/qp/)'s [*Eviction Policy*](/qp/eviction-policy) epistemic status: no public source describes which of the ordinary-case policies a real RNIC's key cache implements, or whether any implementation blends more than one. The patents that chapter cites describe policies for connection-context caches, not translation caches.

> [!TIP] Why
> A plausible reason to give deregistration high priority sits on the driver's side of the boundary: a deregistration call blocks the application until the adapter has stopped DMA to the key, and only then are the pages behind it unpinned and returned to the OS {{< cite "linux-mlx5-dereg-order" >}}. Servicing it quickly keeps that control path fast and bounds how long freed memory stays pinned. The cost lands elsewhere, on tenants whose operations wait behind it -- the same isolation-versus-latency tradeoff every shared scheduler faces, and one Kong et al.'s measurements show can be paid in half a link's bandwidth.

The next chapter turns to what hardware actually runs these mechanisms, and asks whether retiring keys changes where the answer should sit on the fixed-function/programmable/software-driven spectrum [Hardware-Assisted Key Cache Eviction](/mr/hardware-assisted-key-cache-eviction) opens with.

## References

No standard governs key-cache eviction or invalidation. The measurements are Kong et al.'s, on NVIDIA hardware, including the vendor's explanation of them; the key-retirement step is cited to the mlx5 driver.

{{< references >}}
