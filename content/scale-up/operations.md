---
title: "Operations"
weight: 5
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "Stores, loads and two kinds of atomic, all in one 12-byte header. The list is shorter than RDMA's, and the atomics go further: one command can add a whole array at the destination."
prev: /scale-up/the-command-interface
next: /scale-up/packing-small-transactions
homeSummary: "The request header field by field, and atomics that sum arrays in remote memory."
metaDescription: "Operations in a scale-up endpoint: the Unified Local 12-byte request header, writes, reads, atomic opcodes and data types, and how they compare with RDMA's."
seoTitle: "Scale-Up Operations: Unified Local Request Header and Atomics"
---

## Overview

A scale-up endpoint carries five operations: nothing, write, read, atomic and fetching atomic {{< cite "sue-t-v1" "§7.2.1" >}}. They share one request header of 12 bytes. There is no SEND, no write that also notifies the receiver, and no message larger than a packet. What the list gains over RDMA is in the atomics, which work on many data types and can update a whole array in one command.

## Block diagram

![The Unified Local request header drawn bit by bit. The 12-byte form holds ac, mm, a 6-bit opcode, version, dc, ie, an 8-bit job ID and a 12-bit length in its first word, then two more length bits, the extension length and a 60-bit address. The 8-byte form keeps the first word and replaces the rest with a signed 32-bit offset. After the header, a write carries an optional extension and data, a read only the extension, and an atomic an extension, a 4-byte atomic header and an operand.](/images/scale-up/05-operations-block.svg)

## Deep walkthrough

**One header, field by field.** These are the fields of the 12-byte form {{< cite "uec-v11" "Table 3-12" >}}:

| Field | Bits | Purpose |
|---|---|---|
| `ac` | 1 | the address is compressed to an offset |
| `mm` | 1 | another request follows in this packet |
| `opcode` | 6 | the operation |
| `ver` | 2 | version |
| `dc` | 1 | answer only when the data is visible to everyone |
| `ie` | 1 | the sender knows that this data is bad |
| `JobID` | 8 | selects the address space |
| `request_length`, `rle` | 12 + 2 | length in bytes |
| `ehl` | 2 | extension header of 0, 4, 8 or 16 bytes |
| `address` | 60 | offset into the region the job identifier names |

An RDMA WRITE needs a 12-byte transport header and a 16-byte RETH for the same job, and gets a 64-bit address, a 32-bit key and a 32-bit length ([What Is RoCEv2](/overview/what-is-rocev2)). The comparison is not quite even. The RoCEv2 header also holds a sequence number and a queue pair number. Here those belong to the reliability header, which is paid once for each packet and not for each request.

**The 8-byte form.** A later request in the same packet may set `ac` and send a signed 32-bit offset from the request before it {{< cite "uec-v11" "Table 3-13" >}}. It drops three fields to fit, and each one has a consequence:

- The full address goes, so a target more than about 2 GB away needs the long form.
- The two extra length bits go, so the longest transfer is 4,095 bytes. A 4,096-byte burst needs the long form {{< cite "sue-t-v1" "§8.4.2.2" >}}.
- The extension length goes, so the request uses the same extension size as the last long header {{< cite "uec-v11" "§3.4.3.3" >}}.

**Length and padding.** A length of zero is legal. The field reaches 16 KB less one byte, but all the data in a packet must fit the configured payload limit {{< cite "uec-v11" "§3.4.3.3" >}}. The specification allows limits of 1, 2, 4 or 8 KB {{< cite "uec-v11" "§3.4.2.11" >}}. If a request's data does not end on a 4-byte boundary, zeros fill the gap before the next header {{< cite "uec-v11" "§3.4.3.3" >}}. A packet of sixteen 1-byte stores therefore carries about three times as much padding as data.

**Write.** Address, length, data. SUE-T's simplest designs offer only this and non-fetching atomics {{< cite "sue-t-v1" "§7.2.1" >}}, or writes alone {{< cite "sue-t-v1" "§7.8" >}}.

**Read.** Address and length. The data returns inside the acknowledgement packet, so the answers to all reads in one packet must fit in one packet too. If they do not, the far side refuses every request in the packet, including the writes {{< cite "uec-v11" "§3.4.3.3" >}}. The sender has to add up the sizes before it packs, which is why the packing limit counts returned data separately ([Packing Small Transactions](/scale-up/packing-small-transactions)).

**Atomic.** The sender supplies operands, and the far side combines them with what is in memory. A 4-byte atomic header after the request names the operation and the data type. The length divided by the size of the type gives the number of elements {{< cite "uec-v11" "§3.4.3.5" >}}. One 256-byte command can add 64 integers of 32 bits to 64 others in the far accelerator's memory, or 128 numbers in bf16, the 16-bit float common in training, if the far side supports it.

That suits one of the main things these networks are for. An all-reduce sums gradients from many accelerators ([One All-Reduce, Four Hosts](/overview/one-all-reduce)). With writes, each accelerator stores its data in a buffer at the destination, and a core there reads it back and adds. With atomics, the far endpoint or its memory system adds the data as it arrives, and the buffer and the extra pass over it are not needed.

> [!CAUTION] Gotcha
> Atomic means atomic for each element {{< cite "uec-v11" "§3.4.9.2" >}}. Two accelerators that each add a 128-element array to the same place will produce the right sums. Someone reading the array in the middle may see the first half with both contributions and the second half with one.

**Fetching atomic.** It also returns the old value, so the far side must hold data for a reply. For that reason it is limited to one element {{< cite "uec-v11" "§3.4.3.5" >}}. Compare-and-swap is a fetching atomic with two operands of up to 16 bytes each, always sent as exactly 32 bytes whatever the type {{< cite "uec-v11" "§3.4.3.5" >}}.

**What the atomics can compute.** {{< cite "uec-v11" "Table 3-27, Table 3-28" >}}

| | Scale-up (Unified Local) | RDMA Reliable Connection |
|---|---|---|
| Arithmetic | sum, difference, product, minimum, maximum | add |
| Logic | logical and bitwise and, or, exclusive or | none |
| Conditional | compare-and-swap with six comparisons, masked swap | compare-and-swap, equal only |
| Plain access | atomic read, atomic write | atomic write, as a later extension |
| Integers | 8 to 128 bits, signed and unsigned | 64 bits, unsigned |
| Floating point | 8-bit to long double, bf16, complex | none |
| Elements in one command | many, if nothing is returned | one |

RDMA's side of the table is in [Atomics](/overview/operation-catalog/atomics). Much of the left column is optional.

> [!CAUTION] Gotcha
> Ultra Ethernet requires only the integer types up to 64 bits, and not their product. Every floating-point operation is optional, bf16 sums included {{< cite "uec-v11" "Table 3-30" >}}. An endpoint can follow the profile and still refuse the one atomic a training job wants most. It answers an operation or a type it lacks with an error {{< cite "uec-v11" "Table 3-25" >}}, so software has to find out before it relies on one.

**Atomic with respect to what?** Atomics are consistent with other atomics to the same job and address {{< cite "uec-v11" "§3.4.9.5" >}}. An ordinary load or store to the same place has no such promise, so a program that mixes them must use the atomic read and atomic write operations {{< cite "uec-v11" "§3.4.9.2" >}}. The same goes for the far accelerator's own cores, unless the request sets a control bit that asks for coherence with the processor, which the far side may refuse {{< cite "uec-v11" "§3.4.9.2" >}}. RDMA leaves a similar gap between its atomics and the processor's own.

**How an operation fails.** Each has its own ways to be refused:

| Mistake | Result |
|---|---|
| an atomic whose length is not a multiple of its type | performed on no bytes, and reported {{< cite "uec-v11" "§3.4.3.5, Table 3-25" >}} |
| an atomic at an unaligned address | an error for this command {{< cite "uec-v11" "Table 3-25" >}} |
| reads that ask for more than one packet can return | every request in the packet fails {{< cite "uec-v11" "§3.4.3.3" >}} |
| a write whose data was damaged before it was sent | marked with `ie`, so that the far side does not trust it {{< cite "uec-v11" "§3.4.5.7" >}} |

All but the third fail alone. The connection stays open, and the other requests in the packet go ahead {{< cite "uec-v11" "§3.4.6.4.2" >}}.

The `ie` bit is how the FIFO interface's error signal could reach the far side. Dropping the command instead would leave a gap or a missing answer. Sending it marked keeps the numbering whole and makes the damage visible.

**What is missing, and why.** RDMA's SEND lets the receiver choose where data goes, which needs a receive queue and software to fill it. Memory transactions always carry an address, so the profile does not require SEND {{< cite "uec-v11" "Table 3-1" >}}. A write with immediate data tells the receiver's software that data has arrived. Nothing here does, and the usual substitute is a flag written after the data.

**Room for more.** Fifteen opcodes, 0x30 to 0x3E, are set aside for vendors {{< cite "sue-t-v1" "§7.2.1" >}}. The extension header adds up to 16 bytes that the endpoint carries without reading. Both work only between accelerators that agree on their meaning.

> [!NOTE] Concept
> The address in a request is an offset into a region chosen by the job identifier. It is not a physical address, and the sender does not learn one. [Job IDs and Memory Protection](/scale-up/job-ids-and-memory-protection) covers what stands between the two.

> [!TIP] Why
> RDMA's atomics were designed for locks and counters, where one 64-bit word is enough. These are for a network whose main customer adds arrays. Leaving out the returned value is what makes arrays possible: with nothing to send back, the far side keeps nothing for a reply, and the length is limited only by the packet.

> [!IMPORTANT] Food for Thought
> Floating-point addition is not associative, so the order in which contributions arrive can change the last bits of a sum. Sixteen accelerators each add to one array with non-fetching atomics. What would have to be fixed for two runs to give identical results, and what would it cost?

**What happens next.** A request of 8 or 12 bytes is small beside the headers a packet needs. [Packing Small Transactions](/scale-up/packing-small-transactions) shares those headers among several requests.

## References

The operations, header layout, atomic types and error codes are Ultra Ethernet's. SUE-T lists which of them it uses. The element counts, the padding example, the use of atomics for an all-reduce, and the reading of `ie` as the natural destination of the interface's error signal are this book's. The two specifications disagree on the response header: Ultra Ethernet's table adds up to 4 bytes {{< cite "uec-v11" "Table 3-4, Table 3-19" >}}, and SUE-T says 8 {{< cite "sue-t-v1" "§7.2.1" >}}.

{{< references >}}
