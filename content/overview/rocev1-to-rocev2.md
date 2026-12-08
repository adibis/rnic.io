---
title: "RoCEv1 → RoCEv2"
weight: 3
date: 2026-09-04
publishDate: 2026-09-04
draft: false
description: "RoCEv1 could only run inside one Ethernet broadcast domain. RoCEv2 fixed that by wrapping the exact same transport headers in a real IP/UDP packet — and that one change put a header-construction datapath in the NIC that RoCEv1 hardware never needed."
prev: /overview/what-is-rocev2
next: /overview/operation-catalog
metaDescription: "RoCEv1 vs RoCEv2: RoCEv2 wraps the same InfiniBand transport headers in IP and UDP so they route beyond one Ethernet domain, and what that adds to the NIC."
seoTitle: "RoCEv1 vs RoCEv2"
---

RoCEv1 was InfiniBand's network and transport headers framed directly inside Ethernet: an Ethernet header carrying EtherType `0x8915`, then InfiniBand's own 40-byte Global Route Header -- optional on an InfiniBand fabric, required on RoCE {{< cite "linux-roce-grh-required" >}} -- then the same Base Transport Header, extended headers, and ICRC this book has already opened up {{< cite "linux-mlx4-roce-header" >}}. The Global Route Header is laid out like an IPv6 header, but behind an EtherType no IP router forwards -- so two RoCEv1 endpoints have to sit in the same Ethernet broadcast domain, the same L2 segment or VLAN. RoCEv2 keeps every one of the transport headers unchanged and replaces the Global Route Header with a real IP header, plus a UDP header, under an ordinary IP EtherType. That sounds like a small packaging change. It isn't -- it's the difference between a NIC whose headers only ever cross Ethernet switches and one that has to build and parse headers that IP routers read and rewrite on every hop.

## RoCEv1: correct inside one broadcast domain, and nowhere else

A RoCEv1 frame has exactly one job for its Ethernet header to do: get the frame to the right MAC address on the local segment. Everything RDMA actually cares about — which QP, which PSN, which memory region — lives inside the InfiniBand headers that follow it, addressed by InfiniBand global identifiers rather than anything an IP router understands. That's a spare encapsulation, and it's also the whole problem: an Ethernet switch forwards on MAC address within a broadcast domain, and stops being able to help the moment two RDMA endpoints are separated by an IP router, which is the normal shape of anything larger than a single-switch RDMA fabric. RoCEv1 fabrics were, as a direct consequence, built as flat, single-broadcast-domain islands — workable at small scale, a hard ceiling at datacenter scale.

## RoCEv2: the same transport, a routable envelope

RoCEv2's fix doesn't touch the transport layer at all — the BTH, RETH, AETH, and every opcode this book catalogs next are byte-for-byte the same mechanism. What changes is everything around them: Ethernet header → IP header (v4 or v6) → UDP header → the unmodified IB transport headers → payload → ICRC. A receiver tells the two apart by exactly that: an IPv4 header, or an IPv6-shaped header whose next header is UDP, is RoCEv2; anything else is RoCEv1's Global Route Header {{< cite "linux-roce-net-type" >}}. The UDP destination port is fixed at `4791` {{< cite "linux-roce-udp-port" >}}, IANA-assigned specifically for RoCEv2, so a receiving stack knows to hand the payload to the RDMA transport layer instead of anywhere else. The UDP source port carries no real port semantics at all — RoCEv2 doesn't listen on it — its job is to give network devices something to hash on. ECMP and LAG forwarding typically hash the standard 5-tuple, source port included, and without varying entropy there, every packet between the same pair of RDMA endpoints would hash to the same path and lose all the benefit of a multi-path fabric. The port is varied per QP, not per packet, so one QP's packets still share a path and arrive in order {{< cite "linux-rxe-src-port" >}}. Because the packet is now real IP, it's routable the same way: standard IP routing and ECMP carry it across as many hops as a normal IP flow, which is the entire point — a RoCEv2 fabric is not confined to one broadcast domain the way RoCEv1 was.

## Side by side

![RoCEv1's packet stack (Ethernet, a required GRH, BTH plus payload, ICRC, FCS -- no IP, one broadcast domain only) next to RoCEv2's (the same BTH-plus-payload block unchanged, now wrapped in IPv4/IPv6 and UDP, routable and ECMP-hashable, carrying DSCP/ECN for DCQCN). The BTH block itself never changes between the two.](/images/overview/03-rocev1-v2-compare.svg)

| | RoCEv1 | RoCEv2 |
|---|---|---|
| Carried over | Ethernet directly (EtherType `0x8915`) | UDP/IP over Ethernet (UDP dst port `4791`) |
| Routable across L3 | No — one broadcast domain only | Yes — standard IP routing and ECMP |
| Congestion signaling available | Layer 2 only: PFC, and QCN within one L2 domain | PFC, plus IP-header ECN/DSCP -- what DCQCN reacts to |
| BTH/transport semantics | Identical to native InfiniBand | Identical to native InfiniBand -- unchanged from RoCEv1 |
| PSN, ACK/NAK, retry | Identical | Identical |

Everything below the transport header changes; nothing in it does. A NIC's PSN tracking, retry logic, and opcode handling don't know or care which envelope carried the BTH that reached them.

## What this actually demands of the hardware

State this plainly rather than skate past it: RoCEv1 silicon already built a Global Route Header, but nothing on the path ever read or rewrote it except the far endpoint. RoCEv2 silicon builds real IP and UDP headers on every packet, in both directions — on transmit, an IP header (source/destination address, protocol field, and for IPv4 a header checksum) and a UDP header (fixed destination port, entropy-bearing source port, length) in front of the unchanged IB transport headers; on receive, parse and validate that same IP/UDP framing before the transport-layer parsing this book covers elsewhere even begins. And because routers now do rewrite some of those fields in flight — time-to-live, the ECN bits, the IPv4 checksum — the ICRC has to be computed with them masked out. That's a new pipeline stage with its own datapath — header construction and, for IPv4, checksum computation on transmit; header parsing and validation on receive — not simply "a bigger header to skip over."

One more consequence of that IP header, flagged here without unpacking it yet: IP headers carry ECN bits, and because RoCEv2 carries one, those bits are available end-to-end for network devices to mark under congestion. That's the entry point DCQCN builds on — a NIC's congestion-control engine reacting to ECN marks it can only see because the packet is carrying an IP header in the first place. The layer-2 alternative, QCN, identifies flows by MAC address, and in an IP-routed network "the original Ethernet header is not preserved as the packet travels," so a congested switch can't tell whom to notify {{< cite "dcqcn-sigcomm15" "p. 4" >}}; DCQCN needs only standard RED and ECN from the switches {{< cite "dcqcn-sigcomm15" "p. 2" >}}. [Congestion Control Engine](/congestion/) covers what a NIC actually does with that signal; the point here is just that RoCEv2's routability fix is also what makes that signal exist on the wire at all.

The next article works through every operation this transport actually carries — the full opcode catalog, and what each one specifically requires the hardware to do.

## References

The transport layer is the InfiniBand specification's {{< cite "ibta-vol1-r121" >}} and RoCEv2 its annex {{< cite "ibta-rocev2" >}}, over IP {{< cite "rfc791" >}} and UDP {{< cite "rfc768" >}}. The two encapsulations are read from the ConnectX-3 driver, which builds both, and from the RDMA core's test that tells them apart; why QCN stops at layer 2 is from the DCQCN paper.

{{< references >}}
