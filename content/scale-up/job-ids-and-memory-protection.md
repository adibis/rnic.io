---
title: "Job IDs and Memory Protection"
weight: 11
date: 2026-12-15
publishDate: 2026-12-15
draft: false
description: "RDMA protects memory with a key for every region. A scale-up request carries no key, only an 8-bit number that says which job it belongs to. The protection is coarser, and it depends on who is allowed to write that number."
prev: /scale-up/what-an-acknowledgement-means
next: /scale-up/from-rnic-to-scale-up-endpoint
homeSummary: "What replaces the rkey, and whom it trusts."
metaDescription: "How scale-up networks protect memory: the 8-bit JobID in Ultra Ethernet's Unified Local profile, who sets it, how it is checked, and how it compares with RDMA rkeys."
seoTitle: "JobID vs rkey: Memory Protection in Scale-Up Networks"
---

## Overview

An RDMA request proves its right to touch memory with a 32-bit `rkey`, issued by the owner of that memory for one region. A scale-up request has no such field. It carries an address and an 8-bit job identifier, and the identifier selects the address space in which the address is read. The far side knows which job is asking, and nothing about which program or for what purpose. Everything finer is left to the accelerator's own memory system.

## Locator

![The scale-up endpoint's master block diagram with the unpacker and the command interface highlighted. The job identifier of a received command is checked between the two, and a sent command is given its identifier in the command interface.](/images/scale-up/11-job-ids-and-memory-protection-locator.svg)

## Block diagram

![A request from job 3 with offset 0x2000 and no key looks up a table with one row per job, each holding a base and a size. Job 3's row gives base 0x40000 and 32 KB, so the access goes to 0x42000. If the job has no row, or the offset is past the end, the command gets an error.](/images/scale-up/11-job-ids-and-memory-protection-block.svg)

## Deep walkthrough

**What the identifier is.** A job is an application that may run on many accelerators at once. The system that starts jobs gives each one a number, much as a network operator assigns a VXLAN identifier, and two jobs running at the same time in one reachable network must not share a number {{< cite "uec-v11" "§3.4.2.3.1" >}}. Ultra Ethernet's scale-out headers give it 24 bits {{< cite "uec-v11" "Table 3-9" >}}. In the Unified Local header the field is 8 bits {{< cite "uec-v11" "Table 3-12" >}}, so there are 256 values at most.

That is a limit on how finely a scale-up network can be shared. It is loose for a rack that runs one training job. It is tighter for a pod of a thousand accelerators rented out a few at a time.

**What the identifier does.** Ultra Ethernet allows two ways to keep jobs apart {{< cite "uec-v11" "§3.4.2.3" >}}. The simpler one lets a single job use an endpoint. The other gives each job a base address, as in the diagram. There the identifier selects the context in which the address is interpreted, and the address starts from the base of that context {{< cite "uec-v11" "§3.4.4.1.4" >}}. Address 0x2000 from job 3 and address 0x2000 from job 7 are two different places. A job cannot name another job's memory by accident or by guessing, because no address it can write leads there.

With only one job, the context is then the whole address space of the node {{< cite "uec-v11" "§3.4.4.1.4" >}}, and the check reduces to a comparison with one stored number.

**What counts as a check.** Every access must be validated against the job {{< cite "uec-v11" "§3.4.2.4.1" >}}. The specification rules out one shortcut by name. It is not enough to confirm that the identifier is one of those in use on this endpoint. The check has to connect this job with this memory, either because the identifier is part of the address, as above, or by a list on each buffer {{< cite "uec-v11" "§3.4.2.4.1" >}}.

> [!CAUTION] Gotcha
> The same specification requires implementations to offer an option that opens a buffer to any job, which turns the check off for that buffer {{< cite "uec-v11" "§3.4.4.2" >}}. Whether this reaches Unified Local is not clear, because the rules for its addressing also say that the target must use the job for isolation {{< cite "uec-v11" "§3.4.2.3" >}}. Where the option exists and is set by mistake, it exposes the buffer to everyone on the network, and nothing on the wire looks different.

**The number is only as good as whoever writes it.** An `rkey` is hard to guess, at least in principle. A job identifier is not secret at all: there are 256 of them. The protection comes from stopping a program from choosing its own. The identifier has to be inserted or verified by a trusted layer at the sender {{< cite "uec-v11" "§3.4.2.4.1" >}}, at the highest level of privilege in the reachable network. On a virtualized machine that means the hypervisor and not the guest {{< cite "uec-v11" "§3.4.8.1" >}}.

The receiver cannot tell whether this was done. It sees a number in a header. One endpoint in the network that lets software write the field can read and write the memory of any job on every other.

The sender's address needs the same protection {{< cite "uec-v11" "§3.4.8.1" >}}, since the receiver uses it to decide which connection a packet belongs to.

**Where the number is kept.** SUE-T suggests one convenient place. The identifier can be configured into a connection's state, inserted into every request at the sender and compared at the receiver {{< cite "sue-t-v1" "§8.4.2.2" >}}. A program then has no field to lie in, but it may still have a choice. On AXI the transaction ID selects the connection, so whoever controls that ID also picks the job. The step from program to transaction ID has to be trusted as well.

The receiver needs its copy from somewhere, too. If the first packet opened the connection, the only identifier at hand is the one in that packet, and comparing a number with itself proves nothing. The value has to be set up in advance, or the connection bound to a job when it opens and that job checked against the memory.

The cost is in connections and in queues. Each connection serves a single job, so two jobs talking to the same peer need two, each with a transmit queue of its own. Commands from different jobs cannot share a packet.

If connections are shared between jobs, the identifier has to arrive with each command over the interface. Something in the accelerator must attach it, below the level that a program controls.

**Comparing it with a key.**

| | `rkey` in RoCEv2 | Job identifier in Unified Local |
|---|---|---|
| Size | 32 bits | 8 bits |
| Stands for | one registered region | one application |
| Created by | the memory's owner, at registration | the system that starts jobs |
| Reaches the sender | sent by the application | put in place by trusted hardware or system software |
| Security rests on | keeping it from others | nobody being able to forge it |
| Checks | region, bounds, read or write permission | which job, and what the implementation adds |
| Withdrawn by | deregistering the region | reconfiguring the endpoint or the job |
| A bad one | stops the queue pair | fails one command |

The RDMA column is covered in [The Key Table](/mr/the-key-table) and [Permission and Bounds Violations](/mr/permission-and-bounds-violations).

**What the job does not protect against.** Two programs in one job can write to each other's memory, as far as this check goes. So can a bug. An RDMA application can register a buffer as read-only, or register only the part that a peer needs. Nothing in a Unified Local request expresses such a limit. The profile's error codes do include one for a write to read-only memory {{< cite "uec-v11" "Table 3-25" >}}, so an implementation may keep permissions at the far side and enforce them. How it records them is outside both specifications. SUE-T places registration and protection domains outside the endpoint {{< cite "sue-t-v1" "§7.1" >}}.

In practice the second layer is the accelerator's own page tables. A command that passes the job check is an ordinary access on the far bus, and the memory system there can refuse it like any other.

**What a refusal looks like.** Ultra Ethernet has separate codes for the ways to fail {{< cite "uec-v11" "Table 3-25" >}}:

| Return code | Meaning |
|---|---|
| `RC_BAD_JOB_ID` | no such job at this endpoint |
| `RC_PERM_VIOLATION` | the job exists and may not use this memory |
| `RC_BAD_ADDR` | the address is outside the region |
| `RC_OP_VIOLATION` | this kind of access is not allowed there |

SUE-T's own list is shorter: success, undeliverable and eight codes for vendors {{< cite "sue-t-v1" "§7.2.1" >}}. An endpoint that follows that list reports all four as one, or uses vendor codes. The sender learns that a command failed and may not learn why.

In both cases the error belongs to one command, and the connection carries on {{< cite "uec-v11" "§3.4.6.4.2" >}}. An RNIC responds to the same mistake by moving the queue pair to its error state. The difference follows from who shares what. A queue pair belongs to the application that made the mistake. A scale-up connection may belong to several, and closing it would punish the others.

**Reusing a number.** With 256 values, numbers come back into use. A store from an old job may still be in the network, or waiting to be resent, when its number is given to a new one. It would arrive with a valid identifier and an address that means something else. The system that assigns numbers has to make sure the old job's traffic is gone first. That takes three steps, in order:

1. Stop the old job on every accelerator, so that no new command carries its number.
2. Close its connections. A normal close waits until every packet has been acknowledged ([Connections Between Accelerators](/scale-up/connections-between-accelerators)).
3. Drain the far side. An acknowledged store may still be waiting in a receive buffer or on the far bus, depending on [what the ACK meant](/scale-up/what-an-acknowledgement-means).

Stopping after the second step is the easy mistake. A connection that closed in an error gives no assurance even about the second.

[Mid-Transaction Deregistration](/mr/mid-transaction-deregistration) covers the same hazard for an RNIC, where a key is withdrawn while requests that carry it are in flight.

**What it does not hide.** A job identifier separates jobs that share a network. It does not encrypt anything. Whoever can read the wire can read the data and the identifier, and whoever can inject frames can write both. Ultra Ethernet has an optional encryption layer, which needs a header and an authentication tag on every packet {{< cite "uec-v11" "§3.4.2.4.2, §3.7" >}}. Inside one rack, the usual position is that the cables are trusted.

> [!WARNING] Analogy
> The job identifier works like an address space identifier in a TLB. It lets entries from different processes sit side by side, and a process cannot name another's pages because the hardware adds the identifier to every lookup. Only the operating system can change it. If a program could, the isolation would be gone.

> [!TIP] Why
> A key for each region costs a table entry for each region, a cache in front of that table, and 4 bytes in every request. It pays when strangers share a network and hand out access piece by piece. A scale-up network usually runs one application across all its accelerators, set up by one system. Protection between applications is still needed, and protection within one is mostly a matter for its own software. One byte is enough for that, as long as a trusted layer writes it.

> [!IMPORTANT] Food for Thought
> A cloud provider wants to rent out single accelerators in a pod of 1,024. Are 256 job numbers a limit on the whole pod, or could two tenants who can never reach each other use the same one? What would the switches have to guarantee?

**What happens next.** That completes the tour of the endpoint: interface, operations, packing, connections, recovery, receive path, acknowledgement and protection. [From RNIC to Scale-Up Endpoint](/scale-up/from-rnic-to-scale-up-endpoint) sets it beside the RNIC, block by block.

## References

The identifier, the rules for assigning and checking it, and the error codes are Ultra Ethernet's. The option to keep it with the connection is SUE-T's. A table of base and size for each job is this book's example of an implementation, and Ultra Ethernet leaves the lookup to the vendor. The comparison with an `rkey`, the trust placed in the transaction ID, the hazard of reusing a number and its remedy, and the remarks on tenants are this book's reasoning.

{{< references >}}
