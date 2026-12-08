---
title: "Eviction Policy"
weight: 9
date: 2026-09-12
publishDate: 2026-09-12
draft: false
description: "Every other eviction chapter in this book starts from a confirmed working set with confirmed pressure. This one starts from Caching's own open question -- and finds that if a working-set cache does exist here, the same three familiar candidates apply, fixed or programmable, exactly the way they already have three times before."
prev: /congestion/multi-flow-cnp-arbitration
next: /congestion/mid-transaction-rate-state-reset
metaDescription: "If an RNIC caches per-QP rate-limiter state, which entry it evicts: LRU and the other familiar policies, fixed in silicon or programmable."
seoTitle: "Rate-Limiter Cache Eviction Policy"
---

## Overview

[Eviction Policy](/qp/eviction-policy), [Key Cache Eviction Policy](/mr/key-cache-eviction-policy), and [Replay Buffer Capacity and Backpressure](/reliability/replay-buffer-capacity-and-backpressure) each opened from a confirmed premise: a real, sourced working set, under real, sourced pressure. [Caching](/congestion/caching), this Part's own version of that chapter, couldn't offer the same premise -- whether rate-limiter state needs a working-set cache at all is still open. This chapter covers what eviction would look like if it does, and folds in the hardware-versus-software question [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) asks separately for its own resource, the same way [Replay Buffer Capacity and Backpressure](/reliability/replay-buffer-capacity-and-backpressure) already combined both questions into one chapter for the Replay Buffer.

## Locator

![The master RNIC block diagram with Rate Limiter highlighted and every other block dimmed -- this chapter covers what happens if this structure needs to reclaim a resident entry, conditional on Caching's own open question.](/images/congestion/09-eviction-policy-locator.svg)

[Caching](/congestion/caching) left open whether an on-chip working set exists here at all. This chapter is what decides which entry leaves, if one ever has to.

## Block diagram

![A conditional branch, not a confirmed pipeline: if every QP's entry stays resident, this chapter has no subject -- nothing is ever evicted because nothing is ever pressured. If state is kept only for rate-limited flows, or a bounded working set backs a larger table, the inputs Eviction Policy used for QP context apply again -- recency and priority -- plus a rate-limiter-specific one, whether a flow is still being limited, with the same fixed-versus-programmable question Hardware-Assisted Eviction Engines asked for QP context.](/images/congestion/09-eviction-policy-block.svg)

## Deep walkthrough

**This chapter's entire premise is conditional, and that has to be said plainly before anything else.** [Caching](/congestion/caching) laid out the possibilities without a source to settle between them: every QP's entry resident on chip permanently, state kept only for the flows currently being rate limited, as DCQCN's description suggests {{< cite "dcqcn-sigcomm15" "p. 5" >}}, or the working-set/backing-store split [QP Caching](/qp/qp-caching) and [Key Caching](/mr/key-caching) established for their own resources. In the first case nothing is ever pressured and this chapter has no subject. Everything below assumes one of the other two -- clearly labeled as conditional, not restated as settled fact.

> [!CAUTION] Gotcha
> Don't read the rest of this chapter as confirming that rate-limiter state gets evicted. It describes what eviction *would* look like, if [Caching](/congestion/caching)'s open question resolves the way [QP Caching](/qp/qp-caching)'s and [Key Caching](/mr/key-caching)'s already did. No source this book found confirms it does.

**If a working set exists, the same inputs apply -- with one rate-limiter-specific one.** [Eviction Policy](/qp/eviction-policy) worked through three things a victim choice can weigh: recency alone, a software-assigned priority, and the reliability engine's own error state. The first two carry over unchanged. The third has a natural counterpart here: whether a flow is being rate limited at all. A flow that has climbed back to line rate with no CNP in a long while holds state DCQCN would not need to keep, since a fresh flow starts at line rate anyway {{< cite "dcqcn-sigcomm15" "p. 5" >}} -- the cheapest possible victim, because evicting it loses nothing that matters.

> [!WARNING] Analogy
> This is the same move [Eviction Policy](/qp/eviction-policy) made with retry and RNR counters: the best eviction signal is often state the block already keeps for its own purpose. There it was the reliability engine's view of a QP's health; here it's the rate limiter's own view of whether a flow is still congested.

**A rate-limiter-specific wrinkle, worth naming even conditionally: what does evicting *this* entry actually cost?** [Eviction Policy](/qp/eviction-policy) already established that evicting a QP context costs a future cache miss, plus a write-back first if the context changed since it was fetched -- a PCIe cost, not a correctness problem. A rate-limiter entry changes constantly -- every timer expiry, byte-counter firing and CNP rewrites it -- so a cached one would almost always be dirty, and the write-back would be the norm rather than the exception. But refetching isn't quite free of consequence the way a QP context refetch is: a rate limiter that's momentarily lost its live current-rate and reaction-factor tracking has to resume *from* the refetched value, not recompute what it would have been had it stayed resident -- a QP evicted mid-recovery and later reinstated resumes wherever its last-written state left off, potentially stale relative to how long it was actually away.

> [!IMPORTANT] Food for Thought
> If eviction does apply here, a rate-limiter entry that's evicted and later reinstated resumes from a possibly-stale rate rather than one reflecting how much time has actually passed. Would you treat that staleness as harmless -- the next CNP or recovery cycle corrects it soon enough -- or would you want eviction policy for this specific resource to weigh recency differently than it does for QP context, where no such staleness exists?

**Hardware-assisted or software-driven -- the same question, folded in rather than split out.** [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines) asked, for QP context, whether victim selection runs as fixed silicon, a programmable engine, or a software trap, and found vendor patents describing the hardware-resident end and a programmable middle -- but no public description of which point any shipping chip uses. Nothing about rate-limiter state changes that question's shape, and this Part has no independent evidence pointing to a different answer for this resource, so this chapter folds the question in rather than manufacturing a second chapter's worth of content where the honest answer is "the same open question, unresolved here too."

**Where this connects.** Whether any of this chapter actually applies depends entirely on [Caching](/congestion/caching)'s own open question. What happens to this state -- evicted or resident, cached or not -- when the QP itself is reset or destroyed mid-transaction is [Mid-Transaction Rate-State Reset](/congestion/mid-transaction-rate-state-reset), closing this Part.

## References

No standard or source this book found confirms that rate-limiter state has an eviction policy at all. The per-limited-flow state and line-rate start are cited to the DCQCN paper; the rest of this chapter is conditional on [Caching](/congestion/caching)'s open question and reasons by analogy to [Eviction Policy](/qp/eviction-policy) and [Hardware-Assisted Eviction Engines](/qp/hardware-assisted-eviction-engines).

{{< references >}}
