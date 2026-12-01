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
