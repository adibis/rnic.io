---
title: "Mid-Transaction CQ Reset"
weight: 7
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Mid-Transaction TX Reset already gathered the citation this chapter needed before this Part even had a name: destroying a QP doesn't guarantee its CQEs get cleaned out of the Completion Queue it reported to. This closing chapter is what that leaves behind, and the one real dispute about whether a shared CQ's own cleanup path can be trusted not to touch a QP that never asked to be reset at all."
prev: /cq/event-and-multi-cq-arbitration
metaDescription: "Destroying a QP does not guarantee its CQEs are cleaned out of a shared Completion Queue. What that leaves behind, and whether CQ cleanup is safe."
seoTitle: "Resetting a Completion Queue Mid-Transaction"
---

## Overview

[Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) closed [Queue Pair Management](/qp/) by naming completion reporting as one of the things a QP reset has to reconcile, without resolving it -- flagging directly that a DMA write's outcome "might" still be watched for "if completion reporting... hasn't itself been told the QP is gone." This chapter is where that gets resolved, closing this Part the same way: what a torn-down QP leaves behind in a Completion Queue it no longer exists to report to.

## Locator

![The master RNIC block diagram with CQ Storage highlighted and every other block dimmed -- this chapter covers what a torn-down QP leaves behind in this structure.](/images/cq/07-mid-transaction-cq-reset-locator.svg)

Every earlier chapter in this Part assumed the QPs feeding a Completion Queue stay alive. This chapter is what happens when one of them doesn't.

## Block diagram

![Two sequences compared directly. Recommended: a QP is moved to ERROR, its CQEs are drained from a Completion Queue it shares with another QP, and only then is it destroyed -- leaving the shared CQ clean, with only the other QP's entry remaining. Skipped: the same QP is destroyed directly, without draining, which the specification says may leave its CQEs sitting in the shared ring -- and if that QP's number gets reused by a new QP later, the leftover entries read as if they belong to it. A closing note states the sourced IBTA-V1 practice this compares against, and the dispute over mlx5's cleanup, which removes the destroyed QP's entries by moving the other QP's entry in place.](/images/cq/07-mid-transaction-cq-reset-block.svg)

## Deep walkthrough

**The documented practice, cited directly rather than reasoned toward.** [Mid-Transaction TX Reset](/tx/mid-transaction-tx-reset) already gathered this citation while covering a different part of this same problem. IBTA-V1 §10.2.4.4, as Tom Talpey quoted it on the linux-rdma list, warns that "Destroying a QP does not guarantee that CQEs of that QP are deallocated from the CQ upon destruction," and calls it "good programming practice to modify the QP into the Error state and retrieve the relevant CQEs prior to destroying the QP" {{< cite "linux-rdma-qp-reset-thread" >}}. The same section recommends retrieving them before resizing the CQ or attaching a new QP to it, "in order to avoid CQ overflow" {{< cite "linux-rdma-qp-reset-thread" >}}. That's this chapter's starting fact, not an inference -- the standard names the risk and the recommended practice in the same breath.

**Why "doesn't guarantee deallocation" matters specifically when a CQ is shared.** [The Completion Queue](/cq/the-completion-queue) already established that one CQ routinely serves many QPs at once, with no per-entry ownership beyond a field inside the CQE itself. A destroyed QP's undrained CQEs don't vanish just because the QP that produced them no longer exists -- they sit in that shared ring exactly where they were written, indistinguishable in kind from any other entry, until something polls them out.

> [!CAUTION] Gotcha
> This is the same shape of hazard [The QP Table](/qp/the-qp-table) already named for QP numbers themselves: a freed identifier, reissued to something new, with old state still capable of being misread as belonging to the new owner. There, the risk was a stale packet naming a reused QP number. Here, it's a leftover CQE, sitting in a *shared* structure that outlives the QP that wrote it, at risk of being read as if it belonged to whichever QP that same number gets reissued to next.

**The real, documented dispute this chapter doesn't get to resolve.** One shipped stack does deallocate a destroyed QP's entries, and that's where the dispute lives. NVIDIA's user-space provider, on destroying a QP, locks the QP's completion queues and sweeps each one backwards from the producer index, dropping entries that carry the destroyed QP's number and "copying older entries on top of them" {{< cite "rdmacore-mlx5-destroy-qp" >}} {{< cite "rdmacore-mlx5-cq-clean" >}} -- so other QPs' unpolled entries in a shared CQ are moved in place. The kernel driver does the same for its own QPs when one is reset {{< cite "linux-mlx5-reset-cq-clean" >}}. In the linux-rdma thread above, Talpey objected that completion queues are routinely shared and "Erasing entries from them is disastrous to the other QPs," and called the reset-time clean a bug {{< cite "linux-rdma-qp-reset-thread" >}}. [Mid-Transaction TX Reset](/tx/mid-transaction-tx-reset) already surfaced this as a forward-pointer to this Part; this chapter is where it lands, and it lands as an open question -- this book has no source confirming whether the compaction is safe for every consumer of a shared CQ.

**What this means for the recommended sequence in practice.** Draining before destroying is the documented mitigation, but it only protects the CQEs belonging to the QP being destroyed -- it says nothing about whether the *destruction step itself*, once initiated, is guaranteed not to disturb neighboring entries in a shared CQ that belong to unrelated, still-active QPs. Software following the recommended practice correctly still depends on the implementation's cleanup path -- and on mlx5 that path rewrites the shared ring underneath every other QP's unpolled entries.

> [!IMPORTANT] Food for Thought
> If you were verifying a real implementation's QP-destruction path, how would you actually test whether it protects a shared Completion Queue's other entries correctly -- and would you trust a test that never happened to trigger the race, given how narrow the window between "drain completes" and "destruction runs" might be?

**The other direction: destroying the CQ itself while QPs still point at it.** Everything above is about a QP going away while the Completion Queue it reported to survives. [Creating a Completion Queue](/cq/creating-a-completion-queue) left the reverse case as this chapter's own subject: what has to be true of a CQ's *own* destruction while Queue Pairs are still associated with it. The verbs interface answers this one plainly, by refusing the request: destroying a CQ "fails if any queue pair is still associated with this CQ" {{< cite "rdmacore-destroy-cq" >}}, so every associated QP has to be destroyed first. This is a harder guarantee than the QP-side case above -- not a documented best practice software can choose to skip, but a precondition the interface enforces before it will act at all.

**Where this leaves the Part, and the book's own QP-reset story.** [Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) posed its open question about a QP undergoing RESET specifically -- returning to INIT for reuse, not being destroyed. [Mid-Transaction TX Reset](/tx/mid-transaction-tx-reset) already drew that line carefully on the TX side: IBTA-V1 §10.2.4.4 governs QP *destruction*, not "a hardware-enforced precondition on the RESET transition," because "a QP being reset for reuse is a different act from a QP being destroyed outright." Everything this chapter has covered inherits that same scope -- it answers what a *destroyed* QP leaves behind in a Completion Queue, and what destroying a CQ itself requires. The RESET-for-reuse case [Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) actually asked about -- whether completion reporting has been told a QP is gone, mid-reset, before something downstream keeps watching for its status -- is not the same question, and this book has not found a source that resolves it. This Part closes here without pretending a destroy-scoped answer also settles the reset-scoped one.

## References

The drain-before-destroy recommendation is IBTA-V1 §10.2.4.4 as quoted on the linux-rdma list, where the dispute over erasing shared-CQ entries also took place. The cleanup itself is read from NVIDIA's user-space provider and kernel driver, and the CQ-destruction precondition from the verbs manual page.

{{< references >}}
