---
title: "TX Packet Build"
weight: 4
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Every other chapter in this part is about getting a WQE on-chip. This one is about what happens the instant it is: the stage that actually turns a fetched descriptor into the BTH/RETH packet this book described field by field back in Overview, and closes it out with an ICRC covering exactly the fields that survive the trip unchanged."
prev: /tx/wqe-prefetch
next: /tx/single-qp-pipeline-stalls
metaDescription: "How an RNIC turns a fetched WQE into a RoCEv2 packet: the BTH, RETH and payload, and the ICRC over the fields that never change in transit."
seoTitle: "RoCEv2 TX Packet Build and ICRC"
---

## Overview

This stage is the last step of a fetch-produce-issue sequence, run for RDMA specifically: everything the previous three chapters covered -- the WQE's fields, the ring holding it, the on-chip prefetch getting it there ahead of need -- exists to feed this one stage, turning a fetched WQE into the exact wire packet [What Is RoCEv2](/overview/what-is-rocev2) already described byte-for-byte. This is where a WQE's opcode and scatter-gather list actually become a Base Transport Header, a RETH if the opcode needs one, and a closing ICRC -- the concrete moment software's shape and hardware's wire shape finally converge.

> [!WARNING] Analogy
> A doorbell is the same kind of "kick" any command-queue-driven hardware engine responds to: fetch the descriptor, produce the fixed output format it requires, issue it.

## Locator

![The master RNIC block diagram with TX Packet Build highlighted -- this chapter is the one stage that actually produces the wire packet every other chapter in this book has described the shape of.](/images/tx/04-tx-packet-build-locator.svg)

[WQE Prefetch](/tx/wqe-prefetch) covered getting a WQE on-chip ahead of need. This chapter is what happens the instant it's needed: the stage that turns a fetched WQE into the wire packet [What Is RoCEv2](/overview/what-is-rocev2) already described field by field.

## Block diagram

![A fetched WQE fanning out into BTH (opcode, dest QP, and PSN pulled in from QP Context), a conditional RETH carrying the WQE's own remote address and rkey on FIRST/ONLY packets only, and a payload segment either inline or DMA-read -- all three converging into an assembled packet that gets an ICRC computed last over its invariant fields before leaving as wire output.](/images/tx/04-tx-packet-build-block.svg)

## Deep walkthrough

**What this stage actually assembles, field by field, already specified elsewhere.** A Base Transport Header carries this WQE's opcode, a destination QP, and a PSN drawn from this QP's own live send-side counter -- advancing under hardware's own control, no software write involved, exactly as [QP Context](/qp/qp-context) already establishes. For RC and UC the destination QP is the one this QP fixed at INIT→RTR and never revisits per packet; a UD WQE names its own destination, which travels in a DETH alongside the source QP {{< cite "linux-rxe-init-req-packet" >}}. If the opcode requires one -- an RDMA Write on its first or only packet, or a Read request -- a RETH carries the remote virtual address, the `rkey` the WQE supplied, and the length of the whole remaining transfer, not just this packet's share {{< cite "linux-rxe-init-req-packet" >}}. This side doesn't resolve that `rkey` against anything: it's an opaque value naming a Memory Region on the *remote* peer, forwarded as-is, and the responder resolves it against its own Key Table on arrival, exactly as [The Key Table](/mr/the-key-table) describes -- the mirror image of the local `lkey` lookup this side performs for its own reads. None of these fields' shapes are new here -- [What Is RoCEv2](/overview/what-is-rocev2) already fixed every bit width and byte offset, and [The Operation Catalog](/overview/operation-catalog) already fixed which opcodes carry which extended headers. This chapter's job is narrower: a pipeline stage has to *produce* those already-specified shapes from a WQE's fields.

**Scope: a WQE-triggered request, not every packet this stage will ever build.** Everything above describes a packet this QP's own software posted a WQE for, drawing its own PSN forward under its own control. Two packet types this same stage builds don't follow that rule. An ACK carries an AETH, not a RETH, and is built and sent the same way any other packet is ([One Transaction, Start to Finish](/overview/one-transaction-start-to-finish)) -- but it isn't triggered by a WQE this QP posted, and it doesn't draw a new PSN from this QP's own counter at all. A `RDMA_READ_RESPONSE` is a sharper exception still: [The Operation Catalog](/overview/operation-catalog/rdma-read) already established that its PSN is "the requester's PSN space, continued from the original request, not a PSN of the responder's own choosing" -- the opposite of the WQE-triggered rule this chapter just described. Both are real packets this stage builds; neither is this chapter's subject. [Response Generation](/tx/response-generation) covers what triggers them, which PSN each carries, and how the AETH is built.

**The order a build has to follow.** No vendor describes this stage's internal microarchitecture -- whether BTH, RETH and payload assembly happen as one operation or several sub-stages, whether one unit builds every opcode or different opcodes route through different logic. The order is visible in the one public implementation that builds every byte itself, the kernel's software RoCEv2 engine. It sizes the packet before writing anything -- the opcode's header length, the payload, padding to a 4-byte boundary and the ICRC -- then writes the BTH and whichever extended headers the opcode carries {{< cite "linux-rxe-init-req-packet" >}}; adds the IP and UDP headers; and only then gathers the payload, copying it out of the WQE if it was inlined, or out of registered memory through the SGE's `lkey` otherwise {{< cite "linux-rxe-finish-packet" >}}. Whatever the silicon does, the dependency is the same: the stage can't finish before every input -- this QP's live PSN, the payload itself -- is available, which is the dependency [Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) picks up next.

**ICRC -- computed last, and only over what survives the trip.** The RoCEv2 annex defines the invariant CRC over the packet from the IP header on, with the fields a router may change in flight masked to ones {{< cite "ibta-rocev2" >}}. Soft-RoCE's implementation lists them: in IPv4 the time-to-live, type of service and header checksum, in IPv6 the traffic class, flow label and hop limit, plus the UDP checksum and a reserved byte of the BTH; the Ethernet header isn't covered at all {{< cite "linux-rxe-icrc-hdr" >}}. That's why the CRC has to come after every covered field has its final value -- a header built with a placeholder and patched afterward would need the CRC recomputed. Soft-RoCE computes it at the last possible moment, in the transmit path, right after one final check that the QP is still allowed to send {{< cite "linux-rxe-xmit-icrc" >}}. Whether an adapter computes it in one pass at the end or incrementally as the bytes stream out to the port, no vendor says.

**What happens next.** A built, ICRC-closed packet is what actually leaves the port -- the exact bytes [What Is RoCEv2](/overview/what-is-rocev2) described crossing the wire, now a real instance of that shape rather than a description of it. This chapter's job ends here; what happens if this stage never gets to run at all -- because the WQE feeding it stalled, or the QP feeding it reset mid-build -- belongs to the next two chapters, not this one.

> [!TIP] Why
> Fixing every wire-format field's shape and position at the specification level ([What Is RoCEv2](/overview/what-is-rocev2)), independent of how any given vendor's pipeline actually produces it, is what lets RoCEv2 interoperate across vendors at all -- two RNICs built by different companies, with completely different internal packet-build pipelines, only have to agree on the bytes that leave the port, not on how either of them assembles those bytes internally. That's why this chapter can state every field's shape with confidence while the assembly inside any one vendor's silicon stays undocumented -- the specification was only ever a contract about the wire, never a contract about the silicon producing it, and a vendor is free to build this stage as one monolithic unit or a dozen internal sub-stages as long as the packet that leaves matches the spec bit-for-bit.

[Single-QP Pipeline Stalls](/tx/single-qp-pipeline-stalls) is next: what happens when one of this stage's required inputs -- a resolved `rkey`, an available PSN, the payload itself -- isn't ready yet, and whether that stall touches any other QP sharing this same pipeline.

## References

The InfiniBand specification and its RoCEv2 annex define every header this stage builds and the fields the ICRC covers; the base specification's text is available only to IBTA members. The order of assembly is cited to the kernel's software RoCEv2 implementation, the one public engine that builds every byte itself.

{{< references >}}
