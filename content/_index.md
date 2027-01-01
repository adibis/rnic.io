---
title: rnic.io
type: docs
layout: hextra-home
seoTitle: "RNIC: RDMA NIC Architecture, Block by Block"
metaDescription: "An open-source, datasheet-depth guide to RDMA NIC hardware, from RoCEv2 and Queue Pairs to reliability, DMA and scale-up fabrics, with playable walks."
---

<div class="rnic-home-hero rnic-home-bleed not-prose">
<div class="rnic-home-inner rnic-home-split">
<div>
<p class="rnic-home-badge">A hardware-level guide to RDMA NICs</p>
<h1>RDMA NIC architecture, block by block</h1>
<p class="rnic-home-lede">Most writing on RDMA stops at &ldquo;the hardware handles it.&rdquo; This book opens the RNIC: every table, cache, state machine and pipeline stage between a Work Request and the wire. Then run a transfer through it yourself in Verboce, a RoCEv2 simulator in your browser.</p>
<div class="rnic-home-cta">
<a class="rnic-home-btn" href="overview/">Start reading &rarr;</a>
<a class="rnic-home-btn rnic-home-btn-alt" href="verboce/">Try the simulator &rarr;</a>
</div>
<p class="rnic-home-stats">{{< home-stats >}}</p>
</div>
<a class="rnic-home-shot" href="verboce/write/">
<img src="/images/verboce/hero.webp" width="1400" height="669" alt="Verboce near the end of one RDMA WRITE: the last packet passes through the blocks of host b's NIC into memory, and an ACK leaves for host a.">
<span>Verboce, near the end of one RDMA WRITE</span>
</a>
</div>
</div>

<section class="rnic-home-section not-prose">
<div class="rnic-home-label-row">
<h2 class="rnic-home-label">RDMA</h2>
<p class="rnic-home-sublabel">In reading order, from what RDMA asks of a NIC to the last address translation</p>
</div>

{{< home-parts >}}
</section>

<section class="rnic-home-band rnic-home-bleed not-prose">
<div class="rnic-home-inner">
<div class="rnic-home-label-row">
<h2 class="rnic-home-label">The whole adapter</h2>
<p class="rnic-home-sublabel">Every block is a chapter. Click one to open it.</p>
</div>
<div class="master-diagram-wrap rnic-themed-svg rnic-home-map">
{{< inline-svg "static/images/overview/00-master-diagram-linked.svg" "The RNIC master block diagram: every hardware block between a Work Request and the wire, each one a link to the chapter that covers it" >}}
</div>
</div>
</section>

<section class="rnic-home-section not-prose">
<div class="rnic-home-label-row">
<h2 class="rnic-home-label">Scale-up</h2>
<p class="rnic-home-sublabel">The other network: <a href="scale-up/">the endpoint that joins accelerators inside a rack</a>, measured against the RNIC</p>
</div>

{{< home-chapters "/scale-up" >}}
</section>

<section class="rnic-home-band rnic-home-bleed not-prose">
<div class="rnic-home-inner">
<div class="rnic-home-label-row">
<h2 class="rnic-home-label">The whole endpoint</h2>
<p class="rnic-home-sublabel">The scale-up endpoint, from the accelerator to the wire. Click a block to open its chapter.</p>
</div>
<div class="master-diagram-wrap rnic-themed-svg rnic-home-map">
{{< inline-svg "static/images/scale-up/00-master-diagram-linked.svg" "The scale-up endpoint master block diagram: the command interface, transmit queues, scheduler, reliability, connection state and Ethernet port between an accelerator and the wire, each block with a chapter a link to it" >}}
</div>
</div>
</section>

<section class="rnic-home-section not-prose">
<div class="rnic-home-label-row">
<h2 class="rnic-home-label">Step-through walks</h2>
<p class="rnic-home-sublabel">Each packet's headers, each block's state, and a question to answer before the next step</p>
</div>

<div class="rnic-home-walks">
{{< home-walk page="/overview/one-transaction-start-to-finish" flow="one-transaction" title="One RDMA Write, start to finish" >}}A WRITE with Immediate through both adapters, both hosts and a switch.{{< /home-walk >}}
{{< home-walk page="/overview/one-all-reduce" flow="allreduce" title="A ring all-reduce" >}}Four hosts summing their buffers, hop by hop, in the RDMA operations NCCL issues.{{< /home-walk >}}
{{< home-walk page="/reliability/go-back-n-retransmission" flow="go-back-n" title="A lost packet" >}}One packet dropped, a NAK, and go-back-N resending three.{{< /home-walk >}}
{{< home-walk page="/qp/qp-caching" flow="qp-cache-miss" title="A QP Cache miss" >}}A miss, a dirty write-back, and the evicted QP missing again moments later.{{< /home-walk >}}
{{< home-walk page="/congestion/cnp-generation" flow="incast" title="Two senders, one port" >}}ECN marks, CNPs and two rate cuts at a congested switch port.{{< /home-walk >}}
{{< home-walk page="/dma/the-gather-path" flow="sge-gather" title="Gather and scatter" >}}One SEND read from three buffers and written into two.{{< /home-walk >}}
{{< home-walk page="/scale-up/from-rnic-to-scale-up-endpoint" flow="scale-up-walk" title="One scale-up store" >}}A store from one accelerator into another's memory, and the operational ACK that answers it.{{< /home-walk >}}
{{< home-walk page="/scale-up/reliability-without-a-replay-buffer" flow="scale-up-loss" title="A lost packet, two ways" >}}Packet 6 lost twice: once resent from a retransmit buffer, once failing with its connection.{{< /home-walk >}}
{{< home-walk page="/scale-up/packing-small-transactions" flow="scale-up-packing" title="Packing small stores" >}}Three 256-byte stores for one accelerator leaving in a single 834-byte packet.{{< /home-walk >}}
</div>
</section>

{{< recent-posts >}}
