---
title: "The Rate Limiter Table"
weight: 2
date: 2026-09-12
publishDate: 2026-09-12
draft: false
description: "QP Capacity and Timing left this question open before this Part even existed: does a Rate Limiter entry behave like the QP Table's hard-allocated row, or like the Replay Buffer's dual-natured mix of hard quota and soft cache? The answer turns out to be the simpler of the two -- and the more interesting question is whether this table is even a separate structure at all."
prev: /congestion/rate-limiter-context
next: /congestion/caching
metaDescription: "Is an RNIC's rate-limiter table hard-allocated per QP like the QP Table, or quota plus cache like the Replay Buffer? And is it a separate structure at all?"
seoTitle: "The RNIC Rate Limiter Table"
---

## Overview

Every field the previous chapter named belongs to one QP: an entry addressed the same way [The QP Table](/qp/the-qp-table)'s own entries are, by the QP number assigned once at creation and held fixed for that QP's life. This chapter covers that addressing, takes up an open question from [QP Capacity and Timing](/qp/qp-capacity-and-timing) about what kind of resource this actually is, and names a real possibility this book can't rule out: that "the Rate Limiter Table" isn't a separate structure from the QP Table at all.

## Locator

![The master RNIC block diagram with Rate Limiter highlighted and every other block dimmed -- this chapter covers the storage structure itself, not the fields inside one entry.](/images/congestion/02-the-rate-limiter-table-locator.svg)

[Rate-Limiter Context](/congestion/rate-limiter-context) covered what's inside one entry. This chapter is about how a QP number finds the right one, and what kind of resource this actually is.

## Block diagram

![A QP number indexing directly into a Rate Limiter entry, drawn the same way The QP Table's own lookup is -- with a dashed outline around both boxes asking whether they're actually two separate tables sharing one index, or two logical views of the same physical row.](/images/congestion/02-the-rate-limiter-table-block.svg)

## Deep walkthrough

**Addressed by QP number -- what the sources support.** The DCQCN paper keeps its state per "flow" without defining a flow for an IP-routed network beyond noting that the IP five-tuple would have to serve {{< cite "dcqcn-sigcomm15" "p. 4" >}}. Broadcom's white paper is more specific about the signal: CNPs "are associated with RoCE connections, providing fine-grained, per-connection congestion notification information" {{< cite "voloshin-broadcom23" "p. 3" >}}. A reaction point that hears about congestion per connection naturally keeps its reaction state per connection, which for RC and UC means per QP -- the same granularity [The QP Table](/qp/the-qp-table) uses. [RoCEv1 → RoCEv2](/overview/rocev1-to-rocev2)'s point about the UDP source port fits the same picture: it varies between connections sharing an endpoint pair precisely so their paths, and so their congestion, can differ. No vendor documents the table's layout, though.

This reasoning is scoped to RC/UC specifically, the same way this book's own transport scope generally is -- it assumes one fixed peer per QP, set once at INIT→RTR. A UD QP has no such fixed peer at all: [QP Context](/qp/qp-context) already established that a UD QP "names its destination per-message rather than once at connection setup," with "no destination-QP field even." Whether or how UD traffic's congestion state is tracked per-QP, per-destination, or some other granularity entirely is a question this chapter's argument doesn't reach and doesn't claim to.

> [!CAUTION] Gotcha
> Don't confuse "addressed the same way as the QP Table" with "the same size." The QP number names an entry, but nothing requires one per QP to exist: if state is kept only for flows being rate limited, as DCQCN's description suggests, the number of live entries can be far smaller than the number of QPs.

**[QP Capacity and Timing](/qp/qp-capacity-and-timing)'s open question -- what DCQCN's wording suggests.** That chapter left open whether a Rate Limiter entry behaves like the QP Table's hard-allocated row, reserved whether or not the QP is doing anything, or like the Replay Buffer's dual nature, a logical quota with a smaller on-chip working set. DCQCN's description leans toward the second. Its reaction point keeps "one timer and one counter for each flow that is being rate limited," plus a little other state such as α, maintained on the NIC die {{< cite "dcqcn-sigcomm15" "p. 5" >}}. A flow at line rate, never cut or fully recovered, needs none of it -- flows start at line rate {{< cite "dcqcn-sigcomm15" "p. 5" >}} -- so the state that has to be on chip scales with the flows currently being limited, not with every QP that exists. [Caching](/congestion/caching), next, takes up what that implies; no vendor states how its adapters actually allocate it.

**A real possibility this book can't rule out: this may not be a separate table at all.** Every field in this Part's own Context chapter is small -- two rates, one reaction factor, a timer, a byte counter, and two stage counts -- and every one of them is addressed by the exact same QP number [The QP Table](/qp/the-qp-table)'s own entries already use. Nothing about that requires a second, independent storage structure sitting elsewhere in the adapter: a real implementation could just as easily extend each QP Table row with these additional fields directly, the same physical entry serving both purposes. This book draws "Rate Limiter" as its own box, the same way the master diagram does, because it's a cleaner way to teach the mechanism in isolation -- not because any source confirms real silicon keeps it physically separate from QP context.

> [!WARNING] Analogy
> This is the same physical-versus-logical distinction [Key Caching](/mr/key-caching) already drew for contexts: QP, CQ and memory-region contexts are covered in separate chapters, yet on NVIDIA adapters, as Kong et al. describe them, they compete for lines of one ICM cache. Whether rate-limiter state rides in that cache as part of a QP's context, in a structure of its own, or somewhere else entirely is not something any source this book found settles.

**Where this gets checked.** One place asks this table a question, unlike [The QP Table](/qp/the-qp-table)'s two: the TX side, at the point [Rate-Limiter Context](/congestion/rate-limiter-context) already named -- before a scheduled WQE is allowed to proceed toward becoming a packet. There's no RX-side lookup against this specific table the way an arriving packet's destination QP number drives a QP Table lookup on receipt; the RX side's own relationship to congestion control is [CNP Generation](/congestion/cnp-generation)'s subject, not a lookup against this structure.

**What happens when a lookup doesn't resolve.** A QP that exists but was never enabled for congestion control is not the same failure shape as [The QP Table](/qp/the-qp-table)'s unallocated-index case -- there's no malformed or stale packet involved, just a QP that isn't opted into rate limiting at all. Whether such a QP has no entry, a disabled-by-default entry, or is simply exempted from the rate-check gate entirely is a question this chapter defers to [Enabling Congestion Control](/congestion/enabling-congestion-control), which covers the software-to-hardware handoff this table's entries actually come from.

**What this table is not.** Its job, whatever its physical shape, is holding this Part's own five fields, addressed by QP number. It has nothing to do with whether a CNP has actually arrived recently -- that's [Rate-Limiter Context](/congestion/rate-limiter-context)'s own field, already covered, not a separate lookup structure of its own.

## References

No IETF or IBTA standard governs Rate Limiter storage or addressing. The per-connection granularity of congestion notification is cited to Broadcom's white paper, and the per-flow, on-die state to the DCQCN paper; the table's physical layout is not published.

{{< references >}}
