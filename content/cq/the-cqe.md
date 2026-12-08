---
title: "The CQE"
weight: 1
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "A WQE is deliberately thin: hardware produces everything downstream of it. A CQE runs that discipline in reverse -- it's hardware's own report of what actually happened, and on a failed completion, most of it isn't even required to be trustworthy. This chapter is the field list, and the one status check that decides which fields you're allowed to read at all."
next: /cq/the-completion-queue
metaDescription: "The fields of an RDMA Completion Queue Entry, and the status check that decides which of them can be trusted when a completion fails."
seoTitle: "The RDMA CQE: Completion Entry Fields"
---

## Overview

A Completion Queue Entry (CQE) is the completed counterpart to a WQE: hardware's report to software that a Work Request finished, landing in a Completion Queue rather than the Send or Receive Queue that produced the request in the first place. [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor) already established that a WQE is deliberately thin, carrying nothing hardware alone produces -- no BTH, no PSN, no ICRC. A CQE is that same discipline run in the opposite direction: it's what hardware tells software once its own side of the work is actually done, and not one field more.

> [!NOTE] Concept
> A WQE describes a request before anything has happened. A CQE describes an outcome after everything has. They sit on opposite ends of the same operation, in different rings, written by different sides of the software/hardware boundary.

## Locator

![The master RNIC block diagram with CQ Storage highlighted and every other block dimmed -- this chapter covers what one ring entry actually contains, not the ring structure itself.](/images/cq/01-the-cqe-locator.svg)

Every field below lives inside one entry of the Completion Queue -- the structure a later chapter in this Part covers. This chapter is about what's in that entry, not the ring holding it.

## Block diagram

![Eight CQE fields split into two groups by a real, sourced rule: WR ID, completion status, local QP number, and vendor error syndrome are valid on every completion regardless of outcome; completion opcode, byte count, the immediate-data/invalidated-rkey union, and flags are valid only when the completion status is SUCCESS -- everything in the second group is unspecified on a failed completion.](/images/cq/01-the-cqe-block.svg)

## Deep walkthrough

**What the standard actually requires, versus what a software-facing shape makes concrete.** IBTA-V1 specifies a Work Completion's required content at a semantic level, tied to outcome rather than opcode: a successful completion must report what happened and how much data moved; a failed one must report that it failed and enough context to say why, at whatever granularity the implementation chooses to expose. It does not specify a C struct, a field order, or a byte layout -- the same standard/software-shape distinction [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor) already drew for Work Requests applies here without modification.

**The software-facing shape, field by field.** The verbs completion descriptor, `ibv_wc`, carries eight fields that matter for RC {{< cite "rdmacore-ibv-wc" >}}: the WR ID matching this completion back to the Work Request that produced it, a completion status naming success or a specific failure kind, the local QP number this completion belongs to, a vendor error syndrome, a completion opcode, a byte count, an immediate-data-or-invalidated-rkey union, and a flags field saying whether the immediate or invalidated-rkey value is present {{< cite "rdmacore-wc-valid" >}}. Four of those eight -- WR ID, status, QP number, and the syndrome -- are the only ones a failed completion is required to leave trustworthy. The other four only mean something once status confirms the operation actually succeeded.

> [!CAUTION] Gotcha
> Reading a failed completion's byte count, opcode, or immediate-data field as if it were meaningful is a real, easy mistake. It isn't defined on failure. Check status first, always -- everything else about a CQE is downstream of that one field.

**Why this book is confident about the failure-side rule specifically.** This isn't a hedge invented to sound careful -- it's a directly documented software-interface guarantee: "If the completion status is other than IBV_WC_SUCCESS, only the following attributes are valid: wr_id, status, qp_num, and vendor_err" {{< cite "rdmacore-wc-valid" >}}. [Single-QP Error Handling](/qp/single-qp-error-handling) already established the trigger side of this -- hardware flushes both of a faulted QP's queues, "generating a real CQE for each entry, even though none of them succeeded." This chapter's contribution is the other half: what those flush-generated CQEs are actually allowed to say, and what they aren't.

**The completion opcode has its own vocabulary -- it isn't just the Work Request's opcode echoed back.** [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor)'s opcode table covers what a *requester* posts: SEND, RDMA WRITE, RDMA READ, an atomic. On the send side, a completion opcode tracks that same namespace closely -- there's little reason for it to diverge, since the Work Request behind it is right there to describe. The receive side is where a completion opcode genuinely needs values with no WQE-side counterpart at all, because the Work Request behind a receive-side completion has no opcode to echo -- a receive request is just an ID and a list of buffers {{< cite "rdmacore-post-recv" >}}, and the operation that consumed it was chosen by the peer. A plain SEND arriving at the responder, or a WRITE carrying immediate data, produces a completion opcode that names *receiving* something, a value that never appears anywhere in the requester-side opcode table, because nothing on the requester side ever needed to express it.

> [!TIP] Why
> Giving receive-side completions their own distinct opcode values, rather than overloading the requester-side opcode set to also mean "this arrived," lets software tell a send-side completion from a receive-side one with a single cheap check. The verbs interface does exactly this: the receive opcodes start at bit 7, "so consumers can test if a completion is a receive by testing (opcode & IBV_WC_RECV)" {{< cite "rdmacore-wc-opcode" >}}. A shared QP posts to both a Send Queue and a Receive Queue, and its completions land in the same Completion Queue interleaved -- a polling loop has to sort that out fast, on every single entry it reads, so the opcode encoding is worth designing for that specific access pattern rather than treating "which opcode" as a flat, arbitrary enum.

**The immediate/invalidated-rkey union, reappearing on the other side of the wire.** [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor) already named this same union as something a *requester's* WQE can carry -- an immediate value, or an rkey to invalidate. This is where that value actually surfaces: not back to the requester that sent it, but to the *responder*, in the completion generated when that SEND or WRITE arrives, with a flag saying which of the two it holds {{< cite "rdmacore-wc-valid" >}}. Don't confuse it with the requester's `solicit` flag, which travels on the same packets but does something else: it asks the responder to raise a completion event, the subject of [Event and Multi-CQ Arbitration](/cq/event-and-multi-cq-arbitration).

**Where this is checked, and what happens next.** Nothing about reading a CQE is a free-for-all -- software has to check completion status before trusting any of the success-only fields, the same discipline this chapter has already named twice. Polling itself consumes a Completion Queue in strict producer/consumer order, the same shape [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor) already established for a Send Queue, covered in full by the next chapter in this Part rather than re-derived here. What decides whether a freshly-written CQE also wakes an application via an event, instead of waiting to be found by polling, is this Part's own event-arbitration chapter, later.

## Field reference

Every field a CQE carries, and the one condition that decides whether it's safe to read at all.

| Field | Carries | Valid when | Standard's role |
|---|---|---|---|
| **WR ID** | matches this completion back to the Work Request that produced it | always | architect's choice -- the same identifier [The WQE and the Send Queue Descriptor](/tx/the-wqe-and-the-send-queue-descriptor)'s WR ID field established, echoed back here |
| **completion status** | success, or which specific failure kind | always | the outcome being reportable is consistent with IBTA-V1's Work Completion semantics; the exact status vocabulary is a software-interface choice, not verified word-for-word against the standard's own text |
| **local QP number** | which QP this completion belongs to | always | software-interface choice |
| **vendor error syndrome** | implementation-specific detail, meaningful only on failure | always present; meaningful only on failure | software-interface choice -- no source ties a specific syndrome vocabulary to IBTA-V1's own text |
| **completion opcode** | which operation completed -- its own vocabulary, not the WQE's opcode echoed back | success only | reporting the semantic distinction is consistent with IBTA-V1's Work Completion semantics; this exact vocabulary is a software-interface choice |
| **byte count** | bytes actually transferred | success only | software-interface choice |
| **immediate data / invalidated rkey** | the same union field the requester's WQE carried | success only | mirrors the WQE-side union this chapter already cross-references, itself a field IBTA-V1 defines at the wire level |
| **flags** | which of the optional fields above this specific CQE actually carries | success only | architect's choice |

UD-only addressing fields (a source QP number, service-level and path routing detail for the arriving datagram) exist in real completion interfaces but sit outside this book's first-pass RC scope, the same boundary [QP Context](/qp/qp-context) already drew for UD-only QP fields.

## References

The field list, the failure-side validity rule, the flags and the receive-opcode encoding are from rdma-core's verbs documentation and header, the public Work Completion interface, not quoted from the IBTA specification, whose Work Completion semantics they are consistent with {{< cite "ibta-vol1-r121" >}}.

{{< references >}}
