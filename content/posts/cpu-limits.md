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

Most people have read [Robusta's post](https://home.robusta.dev/blog/stop-using-cpu-limits) from 2022, and its analogy is worth repeating. Two people share a magical bottle that produces 3 litres a day, and each needs 1 litre to survive. With no requests and no limits, the greedy one drinks everything and the other dies of thirst. With limits, each is capped at 1 litre, so the day one of them falls ill and needs more, the spare litre sits in the bottle and cannot be touched. With requests only, the greedy one is stopped when a single litre remains, because that litre is reserved, and either of them can drink the spare whenever it is there. Both survive.

CPU behaves like the bottle. A millisecond of core time nobody used in this period does not carry over to the next one; it is gone. A limit does not save it for later. It only makes sure nobody drinks it.

## What the two numbers become on the node

The kubelet turns the two fields into two different kernel mechanisms, and that difference is the whole argument. [The millicores post](/millicores/) has the arithmetic, so this is only the shape.

`requests.cpu` becomes `cpu.shares` on cgroup v1 or `cpu.weight` on v2. It is a relative weight, and the kernel consults it only when two cgroups want the same CPU. On a busy node the core's time is split in proportion to requests. On an idle node the weight does nothing and any pod can use whatever is free. That alone is the protection against a noisy neighbour: however much the pod next door wants, it cannot push you below your share, because a ratio does not run out.

`limits.cpu` becomes a CFS bandwidth quota, `cpu.max` on v2, a budget of CPU time in every 100 ms period. The [kernel docs](https://docs.kernel.org/scheduler/sched-bwc.html) put it in one sentence: once the quota is spent, the group's threads are throttled and will not run again until the next period refills it. The kernel does not first check whether anyone else wanted the CPU. The quota applies on a node that is doing nothing else.

## Throttled with seven cores idle

Take `limits.cpu: 1` on a pod that runs eight threads, on an 8-core node. The quota is 100 ms of CPU time per 100 ms period. Eight threads running in parallel spend 100 ms of CPU time in 12.5 ms of wall-clock time. The bucket is empty, every thread in the container stops, and nothing runs for the remaining 87.5 ms. If no other pod wanted the CPU, seven cores' worth of time in that window was thrown away for the sake of a number in a manifest.

Now a request arrives at millisecond 13 that needs 15 ms of CPU. It cannot start until millisecond 100 and finishes around 115. A 15 ms request took just over 100 ms, and every request that arrived during the freeze did the same. That is what moves p99, and the kernel did it on a machine that was idle for 87% of the window.

## The graph says 30 percent

Most services do not burst every period like that. They sit mostly idle, a batch of requests lands, eight threads wake up, the bucket empties in 12 ms, the container freezes, the batch drains, and the pod goes quiet again. Average that over a minute and the CPU graph can read 30% of the limit while a good share of the periods inside that minute ended in a freeze. The dashboard is not wrong. It is measuring the wrong thing.

The right things are two cAdvisor counters: `container_cpu_cfs_throttled_periods_total`, the number of 100 ms periods in which the container was throttled, against `container_cpu_cfs_periods_total`, the number of periods there were. kube-prometheus ships an alert on the ratio, [`CPUThrottlingHigh`](https://github.com/prometheus-operator/kube-prometheus/blob/main/manifests/kubernetesControlPlane-prometheusRule.yaml), which fires at severity `info` when more than 25% of the periods in a 5 minute window were throttled, sustained for 15 minutes. If it has ever fired on a pod whose CPU graph looked calm, this is what it was telling you.

Older kernels also throttled cgroups that had not used their quota, because unused per-CPU slices expired early; Indeed's engineers [tracked it down](https://engineering.indeedblog.com/blog/2019/12/cpu-throttling-regression-fix/), and the fix landed in Linux 5.4 and was backported to the 4.14, 4.19 and 5.3 stable series. The throttling in the walk-through above is not that bug. It is the quota doing exactly what it says.

## Memory is the opposite

None of this transfers to memory. CPU is compressible: taking it away makes a process slower and nothing else. Memory is not. The kernel cannot take back a page a process holds without killing the process, which is the whole subject of [the node eviction post](/node-eviction/). So memory needs a limit, and a request equal to it keeps the pod out of the overcommitted band where a neighbour's growth gets you killed. Robusta says the same: memory limits always, memory requests always, and equal.

## Where "useless" goes too far

Pinned CPUs. The static CPU manager hands out exclusive cores, and [the docs](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/) say only containers that are both in a Guaranteed pod and have integer CPU requests get them. Guaranteed means [requests equal to limits](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) for every container. If you want a core to yourself, the limit is the price.

Runtimes that size themselves from the limit. HotSpot has computed `availableProcessors` from the cgroup quota divided by the period since JDK 10 ([JDK-8146115](https://bugs.openjdk.org/browse/JDK-8146115), later backported to 8), so a JVM with no limit on a 64-core node sizes itself for 64 cores. Go joined in [1.25](https://go.dev/doc/go1.25#container-aware-gomaxprocs): on Linux, `GOMAXPROCS` now defaults to the cgroup CPU bandwidth limit when that is lower than the logical CPU count, and the release notes say outright that the runtime does not consider the request. Drop the limit on one of these and set `GOMAXPROCS` or `-XX:ActiveProcessorCount` yourself.

Predictable performance. A pod with no limit runs as fast as its neighbours allow, which means it can pass a load test on a quiet node and be slower in production. The [Kubernetes blog's reply](https://kubernetes.io/blog/2023/11/16/the-case-for-kubernetes-resource-limits/) makes this case: no limits trades predictability for opportunistic speed. Some teams would rather know.

Requests you cannot trust. The whole argument rests on accurate requests, Robusta's second recommendation, and that is the hard one. In a multi-tenant cluster where tenants set requests badly or not at all, a limit is the safety net, which is why a ResourceQuota on `limits.cpu` rejects pods that do not set one and a LimitRange exists to fill in a default.

Billing. If a customer pays for 2 vCPU, you may be obliged to give them exactly 2 and not a burst to 8.

## Ending notes

Set a CPU request on everything and make it accurate. Do not set a CPU limit unless you are on the list above. Set memory requests equal to memory limits. That is the whole of it.

If you are cleaning this up across existing clusters, start with the pods paying the latency cost for no benefit: a high throttled-period ratio next to an average CPU well under the limit. The ratio is one query:

```promql
sum by (namespace, pod, container) (increase(container_cpu_cfs_throttled_periods_total{container!=""}[5m]))
/
sum by (namespace, pod, container) (increase(container_cpu_cfs_periods_total{container!=""}[5m]))
```

Put the same pod's `container_cpu_usage_seconds_total` rate beside it. Where the first is high and the second is nowhere near the limit, the limit is doing nothing except throttling.

Thanks for your time :)
