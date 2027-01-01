---
title: "One Transaction, Start to Finish"
weight: 5
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "Every mechanism in this book gets its own chapter, in isolation. This is the one place they run together — one RDMA Write, start to finish, with a map of exactly which later chapter owns each stage it passes through."
prev: /overview/operation-catalog/atomics
next: /overview/one-all-reduce
metaDescription: "One RoCEv2 RDMA Write with Immediate traced through both NICs, packet by packet and block by block, with the chapter that covers each stage."
seoTitle: "RDMA Write with Immediate, Start to Finish"
---

The articles before this one built the pieces separately: what RDMA demands of hardware that a conventional NIC never had to provide ([What Is RDMA](/overview/what-is-rdma)), the exact byte layout of a RoCEv2 packet ([What Is RoCEv2](/overview/what-is-rocev2)), why that layout carries an IP/UDP header at all ([RoCEv1 → RoCEv2](/overview/rocev1-to-rocev2)), and every operation a Queue Pair can issue, each walked across both hosts on its own page ([The Operation Catalog](/overview/operation-catalog)). None of them followed one operation through every stage of the hardware, front to back, or said which part of this book owns each stage. This article does exactly that — one RDMA Write with Immediate, from an application posting a Work Queue Element to the completion landing back in that same application's Completion Queue — and names, at every stage, which later part of this book owns that stage in depth. Nothing here is explained fully; that's deliberate. This article is a map, not a chapter.

{{< flow "one-transaction" >}}

## Bring-up: everything that has to exist first

Before any operation can move, four objects have to exist and one handshake has to complete. The application registers a Memory Region against the buffer it intends to write into — pinning the pages and handing the adapter a virtual-to-physical mapping along with an `lkey`/`rkey` pair encoding what's allowed against that memory (owned by [Memory Region / Key Table](/mr/)'s [*Registering a Memory Region*](/mr/registering-a-memory-region)). It creates a Completion Queue to receive completion notifications ([Completion Queue / Event Management](/cq/)). It creates a Queue Pair and drives it through the hardware-enforced sequence RESET → INIT → RTR → RTS, supplying at each transition the specific attributes that transition requires — destination QP number and path MTU at INIT→RTR, retry count and ACK timeout at RTR→RTS {{< cite "linux-qp-state-table" >}} ([Queue Pair Management](/qp/)'s [*Installing a QP*](/qp/installing-a-qp) and [*QP State Machine*](/qp/qp-state-machine)). Only once the QP reports RTS can it send anything at all. Everything that follows assumes this has already happened on both ends of the connection.

## The send path: a WQE becomes a packet

The application posts a Work Request describing an RDMA Write with Immediate: a local scatter-gather entry naming the source bytes and their `lkey`, a remote address and `rkey` naming where those bytes should land, and a 32-bit immediate value the receiver will see without having to inspect the payload. Posting doesn't move data — it writes a descriptor into a ring in host memory and rings a doorbell, an architectural producer-index write telling the adapter that new work exists (the exact mechanism is vendor-specific; on ConnectX it is a doorbell record in host memory followed by a write to a doorbell register mapped into the process {{< cite "rdmacore-mlx5-post-send-db" >}}). Fetching that descriptor off the ring and managing the ring itself is [TX Pipeline](/tx/)'s opening concern (*TX Pipeline*).

Before the adapter spends any further effort on this WQE, one gate has to pass: [Congestion Control Engine](/congestion/)'s rate limiter decides whether this QP's turn to dispatch a packet has actually come, pacing *when* a WQE proceeds rather than holding a packet that's already been built — a scheduling-side gate this walkthrough passes through without stopping to examine, since [Congestion Control Engine](/congestion/) owns what that gate is actually doing.

Once dispatched, the adapter needs the sending QP's live context — its current PSN, its negotiated path, its state — and getting that context on-chip cheaply, or paying for a miss when it isn't already cached, is the whole subject of [Queue Pair Management](/qp/)'s [*The QP Table*](/qp/the-qp-table) and [*QP Caching*](/qp/qp-caching). The adapter also has to validate the local scatter-gather entry against its `lkey` before it's allowed to read the source bytes at all — the same Key Table that [Memory Region / Key Table](/mr/) spends its first three chapters on, consulted here from the sending side rather than the receiving side.

With permission and context both resolved, the adapter builds the wire packet: a Base Transport Header carrying the opcode, the destination QP, and the PSN drawn from the QP's live send-sequence state; an RDMA Extended Transport Header carrying the remote address, `rkey`, and length (present here because this message fits in one packet — a longer message would carry RETH only on its first packet, per [The Operation Catalog](/overview/operation-catalog/rdma-write)); the immediate value; and the payload itself, closed out with the invariant CRC described in [What Is RoCEv2](/overview/what-is-rocev2). Because this is a Reliable Connection operation, the adapter also can't simply forget the packet once it's sent: a copy has to be held somewhere until it's acknowledged, and a retry timer has to start. That holding structure — the replay buffer — and the timer it's paired with belong entirely to [Reliability Engine](/reliability/).

## The wire

What actually goes out the port — Ethernet, then IP, then UDP to the fixed RoCEv2 destination port, then the InfiniBand transport headers just assembled, then payload, then ICRC — is exactly the packet [What Is RoCEv2](/overview/what-is-rocev2) already described field by field. This article doesn't re-derive it; it just confirms that the packet built above is a real instance of that shape, now in flight.

The adapter is only part of the trip. Here is the same Write with the hosts and the switch drawn in, counting every PCIe crossing on both sides:

{{< flow "system-write" >}}

## The receive path: a packet becomes bytes in memory

On the far side, the RX pipeline ([RX Pipeline](/rx/)) parses the Ethernet, IP, UDP, and BTH layers off the wire and reads the destination QP number out of the BTH — which drives the same kind of QP Table/Cache lookup [Queue Pair Management](/qp/) covers, now performed on the receiving QP instead of the sending one. [RX Pipeline](/rx/) also owns a decision this walkthrough deliberately doesn't resolve: exactly where in the pipeline the incoming PSN gets compared against that QP's next-expected PSN, and what happens to a packet that arrives out of order. Assume, for this walkthrough, that the packet arrives in order and the check passes.

With the packet accepted, its RETH is resolved against the receiver's Key Table: the `rkey` has to map to a valid Memory Region, the requested write has to fall within that region's registered bounds, and the region's permission bits have to allow a remote write at all — three separate ways this step can fail {{< cite "linux-rxe-check-rkey" >}}, each owned by [Memory Region / Key Table](/mr/)'s [*Permission and Bounds Violations*](/mr/permission-and-bounds-violations). Only once all three pass does the [DMA Engine](/dma/) translate the target virtual address and actually place the payload in host memory, translating page by page through the region's own mapping, since a registered region's pages needn't be physically contiguous {{< cite "linux-rxe-write-data-in" >}}.

Because this operation carries an immediate value, it does something a plain RDMA Write does not: it consumes a Receive Request the application posted in advance on its receive queue {{< cite "linux-rxe-check-resource" >}}, and it generates a receive-side completion carrying that immediate value — the application learns data arrived, and what the sender wanted it to know about that arrival, without having posted any work request that names the write itself. Generating that completion, and everything about how a Completion Queue holds and reports it, is [Completion Queue / Event Management](/cq/)'s entire subject.

## The acknowledgment closes the loop

A Reliable Connection can't leave the sender in the dark. The receiver owes an acknowledgment, a Base Transport Header plus an ACK Extended Transport Header carrying a syndrome byte and a message sequence number, built and sent back the same way any other packet is — through the same TX path this walkthrough already crossed once, just carrying no payload. When that ACK reaches the original sender, two separate things happen, not one: the reliability engine ([Reliability Engine](/reliability/), again) matches it against the outstanding replay-buffer entry by PSN, retires that entry, and disarms the retry timer that was armed when the packet first went out — and, separately, the acknowledgment tells the sender's Work Request logic that this specific operation is done -- in the specification's model through the AETH's message sequence number ([Message Completion and the MSN](/reliability/message-completion-and-the-msn)), and in Soft-RoCE by the ACK's PSN reaching this request's last packet {{< cite "linux-rxe-comp-check-psn" >}} -- which is what actually lets a send-side completion land in the sender's own Completion Queue if the application asked to be signaled for it ([Completion Queue / Event Management](/cq/), once more) — the last event in the sequence, and the one the application was actually waiting to observe.

## What just happened, seen from above

One operation, and the QP Table/Cache pattern from [Queue Pair Management](/qp/) got consulted twice — once on each end. The Key Table from [Memory Region / Key Table](/mr/) got consulted twice as well, once to validate a local read and once to validate a remote write, by two different pieces of hardware on two different machines. The replay buffer from [Reliability Engine](/reliability/) held state for the entire round trip and nothing else in this walkthrough held state anywhere near that long. That's not a coincidence specific to RDMA Write — it's the same storage-structure-plus-working-set shape showing up in more than one place in this single transaction, and it shows up again, differently dressed, in several of the parts this walkthrough only named in passing. Watch for it as you read: [QP Caching](/qp/qp-caching), [Key Caching](/mr/key-caching) and the congestion engine's [Caching](/congestion/caching) chapter each answer the same table-plus-working-set question for their own structure, so the rest of this book reads as a pattern applied repeatedly rather than unrelated subsystems that happen to sit next to each other on the same die.

The same transaction, followed block by block across the master diagram -- each step links to the chapter that owns it:

{{< flow "chip-walk" >}}

> [!IMPORTANT] Food for Thought
> This walkthrough touched the QP Table/Cache pattern ([Queue Pair Management](/qp/)) and the Key Table ([Memory Region / Key Table](/mr/)) without dwelling on either, and named the replay buffer ([Reliability Engine](/reliability/)) as the structure holding state for the entire round trip. Based only on what this one transaction actually touched, which other parts of this book are likely to face the same table-plus-working-set-plus-eviction question?

## References

The packet and its rules are the InfiniBand specification's {{< cite "ibta-vol1-r121" >}} and its RoCEv2 annex {{< cite "ibta-rocev2" >}}. The QP transition attributes are read from the kernel's state table, the doorbell from rdma-core's ConnectX provider, and the responder's checks, placement and the sender's completion from Soft-RoCE.

{{< references >}}
