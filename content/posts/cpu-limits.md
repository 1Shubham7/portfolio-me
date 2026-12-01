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

Someone says "we dropped our CPU limits and p99 went down", and it is hard to say why that should work. We set `limits.cpu` because the resources block has a slot for it. The title is a little stronger than the truth: the honest version is that CPU limits are usually harmful, with a short list of exceptions at the end.

## Two people and a water bottle

[Robusta's 2022 post](https://home.robusta.dev/blog/stop-using-cpu-limits) has the analogy most people know. Two people share a bottle that refills to 3 litres a day, and each needs 1 litre to survive. With nothing set, the greedy one drinks it all. With limits, the day one of them falls ill the spare litre sits in the bottle and cannot be touched. With requests only, the greedy one is stopped once only the reserved litre remains, and either can drink the spare whenever it is there. Both survive.

CPU behaves like the bottle. A millisecond of core time nobody used in this period does not carry over to the next one; it is gone. A limit does not save it for later. It only makes sure nobody drinks it.

## What the two numbers become on the node

The kubelet turns the two fields into two different kernel mechanisms, and the difference between them is the argument. [The millicores post](/millicores/) has the arithmetic, so this is only the shape.

`requests.cpu` becomes `cpu.shares` on cgroup v1 or `cpu.weight` on v2. It is a relative weight, and the kernel consults it only when two cgroups want the same CPU. On a busy node the core's time is split in proportion to requests. On an idle node the weight does nothing and any pod can use whatever is free. That alone is the protection against a noisy neighbour: however much the pod next door wants, it cannot push you below your share, because a ratio does not run out.

`limits.cpu` becomes a CFS bandwidth quota, `cpu.max` on v2, a budget of CPU time in every 100 ms period. The [kernel docs](https://docs.kernel.org/scheduler/sched-bwc.html) say it in one sentence: "Throttled threads will not be able to run again until the next period when the quota is replenished." Nothing in that checks whether anyone else wanted the CPU; the quota applies on an idle node just the same.

## Throttled with seven cores idle

Take `limits.cpu: 1` on a pod that runs eight threads, on an 8-core node. The quota is 100 ms of CPU time per 100 ms period. Eight threads running in parallel spend 100 ms of CPU time in 12.5 ms of wall-clock time. The bucket is empty, every thread in the container stops, and nothing runs for the remaining 87.5 ms. If no other pod wanted the CPU, seven cores' worth of time in that window was thrown away for the sake of a number in a manifest.

Now a request arrives at millisecond 13 that needs 15 ms of CPU. It cannot start until millisecond 100 and finishes around 115. A 15 ms request took just over 100 ms, and every request that arrived during the freeze did the same. That is what moves p99, and the kernel did it on a machine with seven cores idle for the whole window.

## The graph says 30 percent

Most services do not burst every period like that. They sit mostly idle, a batch of requests lands, eight threads wake up, the bucket empties in 12.5 ms, the container freezes, the batch drains, and the pod goes quiet again. Average that over a minute and the CPU graph can read 30% of the limit while a good share of the periods inside that minute ended in a freeze. The dashboard is not wrong. It is measuring the wrong thing.

The right things are two cAdvisor counters: `container_cpu_cfs_throttled_periods_total`, the number of 100 ms periods in which the container was throttled, against `container_cpu_cfs_periods_total`, the number of periods there were. kube-prometheus ships an alert on the ratio, [`CPUThrottlingHigh`](https://github.com/prometheus-operator/kube-prometheus/blob/main/manifests/kubernetesControlPlane-prometheusRule.yaml), which fires at severity `info` when more than 25% of the periods in a 5 minute window were throttled, sustained for 15 minutes. If it has ever fired on a pod whose CPU graph looked calm, this is what it was telling you. With no Prometheus to hand, `cat /sys/fs/cgroup/cpu.stat` inside the container gives the same ratio as `nr_throttled` over `nr_periods`.

Older kernels also throttled cgroups that had not used their quota, because per-CPU slices expired unused instead of going back to the pool. Dave Chiluk at Indeed [tracked it down](https://engineering.indeedblog.com/blog/2019/12/cpu-throttling-regression-fix/), and the fix landed in Linux 5.4 and the 4.14, 4.19 and 5.3 stable series. The throttling above is not that bug. It is the quota doing exactly what it says.

## Memory is the opposite

None of this transfers to memory. CPU is compressible: taking it away makes a process slower and nothing else. Memory is not. The kernel cannot take back a page a process holds without killing the process, which is the whole subject of [the node eviction post](/node-eviction/). So memory needs a limit, and the same advice sets the memory request equal to the limit, which keeps the pod out of the overcommitted band where a neighbour's growth gets you killed.

## Where a CPU limit still belongs

The one that will actually bite you is the runtime. HotSpot has computed `Runtime.availableProcessors()` from the cgroup quota divided by the period since JDK 10 ([JDK-8146115](https://bugs.openjdk.org/browse/JDK-8146115), later backported to 8), so on any recent JDK a JVM with no limit on a 64-core node sizes itself for 64 cores. Older builds had the opposite problem: with no quota to read, HotSpot fell back to `cpu.shares`, so `requests.cpu: 250m` and no limit meant one processor, until [JDK-8281181](https://bugs.openjdk.org/browse/JDK-8281181) took shares out of the count. That fix shipped in 17.0.5 and 11.0.17 in October 2022, in JDK 19 onward, and Oracle lists it in 8u361; 17.0.4 and 11.0.16 still count shares. Go joined in [1.25](https://go.dev/doc/go1.25#container-aware-gomaxprocs): on Linux, `GOMAXPROCS` now defaults to the cgroup CPU limit when that is lower than the logical CPU count, and the release notes say outright that the request is not considered. Drop the limit on one of these and set `GOMAXPROCS` or `-XX:ActiveProcessorCount` yourself.

The static CPU manager is the other hard requirement. [The docs](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/) give exclusive cores only to containers that are both in a Guaranteed pod and have integer CPU requests, and Guaranteed means [requests equal to limits](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) for every container. If you want a core to yourself, the limit is the price.

Then there is predictability, which I find weaker but not wrong. A pod with no limit runs as fast as its neighbours allow, so it benchmarks well on a quiet node and slows down as the node fills up. The [Kubernetes blog's reply](https://kubernetes.io/blog/2023/11/16/the-case-for-kubernetes-resource-limits/) frames it as a trade, opportunistic speed against knowing what you will get, and some teams would rather know.

The last two are really one case, someone else's number being enforced. Everything above rests on requests being accurate, which is Robusta's second recommendation and the hard one. In a cluster where tenants set requests badly or not at all, the weights are wrong and the limit is the fallback, which is why a ResourceQuota on `limits.cpu` rejects pods that do not set one and a LimitRange fills in a default. A customer who pays for 2 vCPU is the same case from the other side: you may owe them exactly 2, not a burst to 8.

## Ending notes

Set a CPU request on everything and make it accurate. Do not set a CPU limit unless you are one of the cases above. Set memory requests equal to memory limits. That is the whole of it.

In an existing cluster, start with the pods throttled for nothing: a high throttled-period ratio next to an average CPU well under the limit. The ratio is one query:

```promql
sum by (namespace, pod, container) (increase(container_cpu_cfs_throttled_periods_total{container!=""}[5m]))
/
sum by (namespace, pod, container) (increase(container_cpu_cfs_periods_total{container!=""}[5m]))
```

Put the same pod's `container_cpu_usage_seconds_total` rate beside it. Where the first is high and the second is nowhere near the limit, the limit is doing nothing except throttling.

Thanks for your time :)
