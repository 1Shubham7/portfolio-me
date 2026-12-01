---
title: "Why You Shouldn't Set CPU Limits in Kubernetes clusters"
description: "A CPU request is a weight the kernel only consults when the node is busy, and it already stops a neighbour from starving you. A CPU limit is a quota per 100 ms that freezes your container on an idle node, and the latency it adds hides inside a one-minute average. Why the usual advice is accurate requests and no CPU limits, why memory is the opposite, and the short list of cases where a CPU limit still belongs."
dateString: December 2026
draft: false
tags: ["Kubernetes", "CPU", "cgroups", "Performance", "DevOps", "SRE"]
weight: 2
cover:
    image: "/blog/cpu-limits/cpu-limits.png"
---

Every Deployment template I have ever copied has the same four lines: a CPU request, a CPU limit, a memory request, a memory limit. Then someone says "we dropped our CPU limits and p99 went down", and the people who filled in the template from habit, me included, cannot say why that would work. The title is a little stronger than the truth: the honest version is that CPU limits are usually harmful, with a short list of exceptions at the end.

## Two people and a water bottle
