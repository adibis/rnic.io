---
title: "Single-QP Rate-State Faults"
weight: 7
date: 2026-09-12
publishDate: 2026-09-12
draft: false
description: "A malformed Congestion Notification Packet isn't a new failure mode this Part has to invent a story for -- it's an ordinary malformed packet, caught the same way any other one is. What's genuinely open is quieter: what a rate limiter's own gate is actually for, once the QP behind it can no longer send anything at all."
prev: /congestion/the-rate-control-state-machine
next: /congestion/multi-flow-cnp-arbitration
metaDescription: "A malformed CNP is caught like any other bad packet. The open question is what a rate limiter does once its QP is in ERROR and can no longer send."
seoTitle: "Rate-Limiter Faults on a Single QP"
---

## Overview

Every other chapter in this Part assumed correct operation: a real Congestion Notification Packet, correctly formed, arriving for a QP that exists and is still sending. This chapter asks what happens when either of those assumptions fails for exactly one QP -- and finds that most of it isn't a new problem this Part has to solve on its own.

## Locator

![The master RNIC block diagram with Rate Limiter highlighted and every other block dimmed -- this chapter covers what happens to one QP's own entry when something goes wrong, not a separate fault-handling structure.](/images/congestion/07-single-qp-rate-state-faults-locator.svg)

[The Rate Control State Machine](/congestion/the-rate-control-state-machine) covered correct-case recovery. This chapter is what happens when a CNP isn't correct, or the QP it targets isn't in a state to use it.

## Block diagram

![Two failure paths, neither owned by this Part. An unallocated DestQP or an unknown opcode is dropped the same way any other packet's would be, the opcode case as Soft-RoCE does it; a CNP's PSN, always zero, must not go through the RC sequence check at all. A QP already in ERROR still receives CNPs addressed to it, but its rate-limiter gate has nothing left to protect, since Single-QP Error Handling's own flush has already stopped this QP from sending anything a rate limiter could pace.](/images/congestion/07-single-qp-rate-state-faults-block.svg)

## Deep walkthrough

**Part of a malformed CNP is an old problem, part is not.** [CNP Generation](/congestion/cnp-generation) named CNP's exact wire format: a specific opcode, a PSN forced to zero, a `DestQP` naming the flow being throttled. A `DestQP` that doesn't correspond to any QP this adapter has allocated is the failure [The QP Table](/qp/the-qp-table)'s unallocated-index handling already covers for any packet. The PSN is different. A CNP isn't part of its QP's packet sequence -- its PSN is always zero -- so the PSN check [RX Pipeline](/rx/) applies to RC traffic can't be what validates it; run through that check, nearly every CNP would look out of sequence. Which BTH fields a reaction point actually checks on a CNP is not something this book's sources state. The opcode case has a concrete reference point: Soft-RoCE drops any packet whose opcode has no entry in its table, silently and before any other check {{< cite "linux-rxe-unknown-opcode" >}} -- and since Soft-RoCE implements no congestion control, the CNP opcode is one of those.

> [!CAUTION] Gotcha
> Don't go looking for a congestion-control-specific packet-validation chapter for the `DestQP` case -- the general answer already covers it. The PSN case is the opposite trap: reusing the RC sequence check for a CNP would be a bug, not a shortcut.

**A CNP for a real QP that's already in ERROR -- addressed, but with nothing left to protect.** [Single-QP Error Handling](/qp/single-qp-error-handling) already established that a QP in ERROR flushes every queued Work Request and stops sending anything new at all. A CNP can still arrive naming that QP's number -- nothing about the wire or the sender knows the destination has faulted -- and nothing about receiving it is itself invalid. But the rate limiter's entire purpose is pacing *future* transmission, and a QP in ERROR has none coming. The CNP's rate cut and reaction-factor update, if applied at all, would have no QP behavior left to actually pace.

> [!IMPORTANT] Food for Thought
> No source this book found says whether a real implementation bothers to apply the rate cut anyway, to a QP that's already stopped sending, or simply drops a CNP addressed to a faulted QP as a cheap no-op. Both are defensible: applying it costs nothing observable and keeps the logic uniform; skipping it saves a write to state nothing will ever read again before the QP is destroyed or reset. Which would you build, and would your answer change if this rate-limiter entry might outlive the fault, waiting to be reused by a future QP at the same number?

**What this chapter is not.** It isn't [Mid-Transaction Rate-State Reset](/congestion/mid-transaction-rate-state-reset)'s subject -- that chapter, closing this Part, covers what happens to this state specifically when a QP transition (RESET, or destruction) is issued while rate-limiter state is live, the same shape [Mid-Transaction QP Reset](/qp/mid-transaction-qp-reset) already asked of QP context generally. This chapter is narrower: a single QP's rate-limiter entry encountering a fault condition while the QP itself is otherwise untouched by a reset or teardown request.

**Where this connects.** Both paths this chapter named terminate outside this Part: rejecting a CNP for an unallocated QP is [The QP Table](/qp/the-qp-table)'s general mechanism, and what ERROR does to a QP's outstanding work at all is [Single-QP Error Handling](/qp/single-qp-error-handling)'s. This chapter's own contribution is naming that neither needs a congestion-control-specific variant, while the PSN check does need one -- what's genuinely this Part's own open question is the narrower one above: whether a rate cut addressed to an already-faulted QP is applied or discarded.

## References

No IETF or IBTA standard, and no source this book found, addresses malformed-CNP rejection or rate-cut handling for an already-faulted QP as congestion-control-specific concerns. The unknown-opcode drop is cited to Soft-RoCE's receive path; the rest of this chapter reasons from [RX Pipeline](/rx/)'s and [Single-QP Error Handling](/qp/single-qp-error-handling)'s general mechanisms.

{{< references >}}
