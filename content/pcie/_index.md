---
title: "PCIe Host Interface"
weight: 12
description: "Every arrow in this book that reaches host memory crosses PCIe. This topic covers the adapter's side of that boundary: what the host sees of the adapter, what a crossing costs, which ordering the adapter relies on, and what each kind of PCIe reset or error does to every queue pair at once."
icon: server
cascade:
  type: docs
metaDescription: "The RDMA NIC as a PCIe device: BARs and doorbells, read and write costs, relaxed ordering, SR-IOV, function level reset, hot reset and AER recovery."
seoTitle: "The RDMA NIC's PCIe Host Interface"
homeSummary: "BARs and doorbells, what a crossing costs, ordering, SR-IOV, and resets."
---

Every other part of this book charges some step "a PCIe round trip" and moves on. The QP Cache misses over PCIe, the WQE fetch reads over PCIe, the CQE lands over PCIe, and a reset of one queue pair is a reset of state the adapter holds behind PCIe. This topic opens that boundary from the adapter's side. It does not teach PCIe itself: link training, packet formats and switch behavior belong to the PCIe specification, which is not freely available and which this book does not cite. What it covers is what the adapter exposes as a PCIe function, what each kind of crossing costs it, the ordering it relies on to make a completion mean something, how one adapter becomes many functions under SR-IOV, and what a function level reset, a hot reset, a link going down or an error report does to every queue pair, memory region and completion queue at once.

## Chapters

{{< section-cards >}}
