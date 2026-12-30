---
title: "The Scale-Up Endpoint"
weight: 14
ownBook: true
sidebar:
  hideFromTree: true
description: "Accelerators in the same rack load from and store to each other's memory over a network of their own. This book asks what the endpoint of that network has to be, measured against an RNIC."
icon: chip
cascade:
  type: docs
metaDescription: "The scale-up network endpoint for AI accelerators, compared with an RDMA NIC: ESUN, SUE-T and Ultra Ethernet's Unified Local profile."
seoTitle: "Scale-Up Network Endpoints for AI Accelerators"
---

The [RDMA book](/overview/) on this site describes a scale-out endpoint: an RNIC that carries RoCEv2 between machines, across a routed network. Accelerators inside one rack or pod are joined by a second network, built for a different job. This book covers the endpoint of that network, and it asks the same questions as the RNIC chapters: what state it keeps, how it recovers a lost packet, and what it means when it says an operation is done.

The worked example is Ethernet. ESUN defines the fabric, Ultra Ethernet's Unified Local profile defines the transport, and SUE-T defines the endpoint built around that transport. Each chapter starts from what an RNIC does and covers what changes.

## The endpoint, in one picture

Chapters about one part of the endpoint open with this diagram, with that part lit. The left edge is the accelerator and the right edge is the wire. Amber blocks hold state, and dashed ones are optional. Blocks with a chapter are clickable.

<div class="master-diagram-wrap rnic-themed-svg">
{{< inline-svg "static/images/scale-up/00-master-diagram-linked.svg" "The scale-up endpoint master block diagram: the command interface, transmit queues, scheduler, reliability, connection state and Ethernet port between an accelerator and the wire" >}}
</div>

## Chapters

{{< section-cards >}}
