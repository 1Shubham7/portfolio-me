---
title: "Ceph for Kubernetes Engineers"
description: "On a cloud, a PVC turns into an EBS volume and you never ask how. On bare metal somebody has to be EBS, and that somebody is usually Ceph, run by Rook. What an OSD is, why a placement group is a box of data and not a group of disks, what up, down, in and out mean, what a PVC becomes inside Ceph, what happens minute by minute when a server dies and how that looks from kubectl, and what you pay for all of it."
dateString: December 2026
draft: false
tags: ["Ceph", "Kubernetes", "Storage", "Rook", "DevOps", "SRE"]
weight: 2
cover:
    image: "/blog/ceph/ceph.png"
---

`kubectl get pvc` says `Bound`, and on a cloud that is where the question ends. The StorageClass points at EBS, the volume follows the pod to whichever node it lands on, and the disks behind it are Amazon's problem. On bare metal there is no EBS. Something has to turn the disks in your servers into volumes that survive a dead node, and the usual answer is Ceph.

[NEED: one sentence on where you run or plan to run Ceph, for example Hetzner dedicated servers, if that is true of you. Delete this marker otherwise.]

I learned Ceph by asking five questions: what is an OSD, what does Ceph actually do, what happens when a server goes down, what is a PG, and what do up, down, in and out mean. That is the order I asked them in, and it is the wrong one. I got to dead servers before I knew what a PG was, and then I needed the PG explained twice. This post is those answers, in the order I wish I had asked.

## Three things the cloud gave you for free

Ceph takes the disks in a set of ordinary servers and presents them as one storage system. It decides which disks each piece of data lives on, keeps several copies, and makes new copies when a disk or a server dies. It hands that storage out in three shapes, and you already know all three by their AWS names.

| Type | Ceph component | Comparable to | In Kubernetes |
| :-- | :-- | :-- | :-- |
| Block | RBD | EBS | ReadWriteOnce PVCs: databases, anything with one writer |
| File | CephFS | EFS, NFS | ReadWriteMany PVCs: a directory shared by several pods |
| Object | RGW | S3, with an S3-compatible API | backups, logs, Loki chunks |

Underneath, all three are the same thing: objects stored on OSDs. An RBD volume is a pile of objects, a CephFS file is a pile of objects, and an S3 object is, less surprisingly, also objects.

Four kinds of daemon make up the storage cluster itself. OSDs store the data. Monitors (MON) hold the [master copy of the cluster map](https://docs.ceph.com/en/latest/rados/configuration/mon-config-ref/), the document that says which daemons exist and which are alive, and they agree on it by majority. Managers (MGR) serve metrics and the dashboard. Metadata servers (MDS) exist only if you use CephFS.

You will rarely install any of this by hand. [Rook](https://rook.io/docs/rook/latest-release/Getting-Started/intro/) is the operator that deploys and upgrades Ceph from custom resources, so every one of those daemons is a pod in the `rook-ceph` namespace and the cluster is described in YAML like everything else you run.

With local disks, a pod's data lives on one node, and [the local storage post](/pv-shift/) is about how tightly that ties the pod to the node. If the node dies, the data is stuck on it. With Ceph the data is on several nodes, so the volume can be attached somewhere else. Local disks cannot give a [StatefulSet](/statefulsets/) that.

## An OSD is one disk and the daemon in front of it

OSD stands for Object Storage Daemon. It is the process that stores data, and you run one per physical disk, so a node with ten data disks runs ten `ceph-osd` processes. People say "OSD" for the daemon and the disk together, and so will I.

An OSD writes objects to its disk through a backend called BlueStore, which uses the raw block device with no filesystem in between. That is why [Rook's prerequisites](https://rook.io/docs/rook/latest-release/Getting-Started/Prerequisites/prerequisites/) ask for raw devices or partitions with nothing formatted on them. Beyond storing data, an OSD serves client reads and writes and copies data to other OSDs, both for ordinary replication and during recovery. OSDs also heartbeat each other and report a silent peer to the monitors, which matters later.

Under Rook each OSD is its own pod, named `rook-ceph-osd-<id>`. The Ceph CLI lives in the [toolbox](https://rook.io/docs/rook/latest-release/Troubleshooting/ceph-toolbox/), a Deployment called `rook-ceph-tools` that you add from Rook's example manifests:

```bash
kubectl -n rook-ceph exec -it deploy/rook-ceph-tools -- bash
```

Every `ceph` command in this post is run from that shell.

## A PG is a box of data, not a group of disks

This is the part I did not get the first time. I read "placement group", saw it listed next to three OSD numbers, and asked whether a PG was a collection of OSDs or of physical disks. It is neither. A PG is a collection of data. The disks are where the collection is kept.

The explanation that worked for me was moving house. You have 10,000 small items. You do not write down where each spoon is. You pack everything into 128 numbered boxes and keep track of the boxes.

- An item is an object, one piece of your data.
- A box is a PG.
- A room where boxes are kept is an OSD, one disk.

Ceph also keeps three identical copies of every box, each in a different room. With four rooms and three boxes it could look like this:

| | OSD 3 | OSD 7 | OSD 12 | OSD 15 |
| :-- | :-- | :-- | :-- | :-- |
| PG 1 | copy | copy | copy | |
| PG 2 | copy | | copy | copy |
| PG 3 | | copy | copy | copy |

Read across a row: one PG is stored on three OSDs, as three full copies. Read down a column: one OSD holds copies of many different PGs. If OSD 7 dies, PG 1 and PG 3 have each lost a copy and need a new one made somewhere else. PG 2 never had anything on OSD 7 and is not affected.

The boxes exist for the same reason they exist when you move. A cluster can hold hundreds of millions of objects, and the Ceph docs say plainly that [tracking placement per object is computationally expensive](https://docs.ceph.com/en/latest/rados/operations/placement-groups/). Every pool is cut into a set number of PGs, each object belongs to exactly one, and replication and recovery are done per PG. Ceph never asks "where are the copies of this object". It asks "where are the copies of this box".

A pool, since I just used the word, is a logical section of the cluster with its own rules: how many copies, spread across which failure domain. One pool for block volumes and others for CephFS is a typical split.

### What 2.1f means

PG IDs look like `2.1f`, and that was the other half of my confused follow-up. It is the label on one box: [the pool number, a period, and a hexadecimal number](https://docs.ceph.com/en/latest/rados/operations/monitoring-osd-pg/). `2` is the pool. `1f` is the PG's number inside that pool, and 1f in hex is 31. `2.1f` is box 31 in pool 2. You will mostly meet these in `ceph health detail`, when Ceph names the PG that has a problem.

### How an object finds its box, and the box finds its rooms

Two steps, and neither involves asking a server.

First, the object's name is hashed, and the hash [modulo the number of PGs in the pool](https://docs.ceph.com/en/umbrella/architecture/) gives the PG. Second, an algorithm called CRUSH takes the PG and the cluster map and computes which OSDs hold it, say 3, 7 and 12, picking them so the copies land in different failure domains. With a failure domain of `host`, that means three different servers.

The client does both steps itself. All it needs is the cluster map, which it gets from a monitor, and then it talks to the OSDs directly. [The CRUSH docs](https://docs.ceph.com/en/latest/rados/operations/crush-map/) put it as clients communicating with OSDs "directly rather than through a centralized server or broker". There is no lookup service in the data path to become the bottleneck. Who "the client" is in a Kubernetes cluster comes up under "What a PVC becomes".

The first OSD in the set is the primary. The client sends the write to it, the primary sends it on to the other two, and it reports success to the client only after it has confirmed the object was stored on them.

### How many boxes

Too few PGs and data spreads unevenly across disks. Too many and the OSDs spend memory and CPU tracking them. You mostly do not choose: the PG autoscaler is on by default for new pools and adjusts the count for you. The target it works toward is a number of PG copies per OSD, `mon_target_pg_per_osd`, which was [100 through the Tentacle release](https://docs.ceph.com/en/tentacle/rados/operations/placement-groups/) and became [200 in Umbrella](https://docs.ceph.com/en/latest/releases/umbrella/).

`ceph osd pool autoscale-status` shows each pool's PG count and what the autoscaler would change. `ceph pg map 2.1f` prints the OSDs holding one PG, as two lists. The `up` set is where CRUSH says the PG should be, and the `acting` set is the OSDs serving it right now.

## What a PVC becomes

Rook's [block storage example](https://rook.io/docs/rook/latest-release/Storage-Configuration/Block-Storage-RBD/block-storage/) is a pool and a StorageClass that points at it. Here it is with the CSI secret parameters and image options trimmed out; take those from Rook's page:

```yaml
apiVersion: ceph.rook.io/v1
kind: CephBlockPool
metadata:
  name: replicapool
  namespace: rook-ceph
spec:
  failureDomain: host
  replicated:
    size: 3
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: rook-ceph-block
# the prefix is the namespace the Rook operator runs in
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
  clusterID: rook-ceph
  pool: replicapool
  csi.storage.k8s.io/fstype: ext4
reclaimPolicy: Delete
allowVolumeExpansion: true
```

`size: 3` with `failureDomain: host` is the three-copies-in-three-rooms rule, with the extra condition that the three rooms are in three different servers. Rook's page notes the consequence: this sample needs OSDs on at least three different nodes.

A PVC against that class becomes one RBD image in `replicapool`. The image is [thin-provisioned](https://docs.ceph.com/en/latest/rbd/) and [split across many objects, 4 MB each by default](https://docs.ceph.com/en/latest/man/8/rbd/). Each of those objects hashes to its own PG. A 100Gi volume is not "on" three disks. Its pieces are scattered over the PGs of the pool, and through them over the OSDs, which is why losing one disk costs many volumes a little and no volume everything.

Between the PVC and the image sits Ceph CSI, which the Rook operator [enables automatically](https://rook.io/docs/rook/latest-release/Storage-Configuration/Ceph-CSI/ceph-csi-drivers/) as two sets of pods. The provisioner pods answer the PVC by creating the image. The node plugin is a [DaemonSet](https://github.com/ceph/ceph-csi/blob/devel/docs/rbd/deploy.md), and when a pod that uses the volume is scheduled, it [maps the image as a block device on that worker node](https://docs.ceph.com/en/latest/rbd/rbd-kubernetes/). A Linux host uses an RBD image through the kernel module, unless the StorageClass sets `mounter: rbd-nbd`. The client from the previous section is the node. The kernel on the machine where your pod runs is what fetches the cluster map, runs CRUSH and opens connections to the OSDs.

## Up or down, in or out

Every OSD has two states at once, and they are easy to blur.

Up or down: is it alive? `up` means the daemon is running and reachable. `down` means it is not, usually a failed disk, a crashed process or a server that is off.

In or out: should it hold data? `in` means CRUSH assigns PGs to it. `out` means CRUSH does not, and whatever it held gets moved or rebuilt on other OSDs.

In the house, up or down is whether you can open the door to the room right now. In or out is whether the room is on the list of places to put boxes.

| State | What it means | When you see it |
| :-- | :-- | :-- |
| up + in | working and holding data | normal |
| down + in | not responding, but Ceph expects it back, so nothing is rebuilt | a reboot, or the first minutes after a failure |
| down + out | Ceph stopped waiting and is rebuilding its copies elsewhere | a dead disk or server |
| up + out | healthy, and being emptied | you are removing the disk on purpose |

The gap between the second row and the third is a timer. An OSD that has been `down` for [`mon_osd_down_out_interval`, 600 seconds by default](https://docs.ceph.com/en/latest/rados/operations/monitoring-osd-pg/), is marked `out` by the monitors. A dying disk goes from up and in, to down and in, and ten minutes later to down and out.

`ceph -s` prints the counts on its `osd:` line. This is the services block from the example in [the Ceph monitoring docs](https://docs.ceph.com/en/latest/rados/operations/monitoring/), a three-OSD cluster with nothing wrong:

```
services:
  mon: 3 daemons, quorum a,b,c (age 2h)
  mgr: x(active, since 2h), standbys: y
  mds: 1/1 daemons up, 2 standby
  osd: 3 osds: 3 up (since 2h), 3 in (since 2h)
```

If the last line read 12 osds, 11 up and 12 in, one OSD would have died and Ceph would not have started rebuilding its data yet. `ceph osd tree` shows the same per OSD, grouped by host. This one is from [the docs page on monitoring OSDs and PGs](https://docs.ceph.com/en/latest/rados/operations/monitoring-osd-pg/), with one OSD down:

```
ID  CLASS  WEIGHT   TYPE NAME       STATUS  REWEIGHT  PRI-AFF
-1         2.00000  root default
-3         2.00000      host node1
 0    ssd  1.00000          osd.0       up   1.00000  1.00000
 1    ssd  1.00000          osd.1     down   1.00000  1.00000
```

[NEED: real output of `ceph -s`, `ceph osd tree` and `ceph pg map 2.1f` from a cluster you can reach, to replace the two examples quoted from the Ceph docs and to show the `up` and `acting` sets. Delete this marker if you have none.]

You can also set in and out by hand, with `ceph osd out 7` and `ceph osd in 7`.

## A server goes down

Assume three copies spread across hosts, and one host loses power.

Detection comes first. The OSDs on the other hosts stop getting heartbeats from the dead ones. After a [grace period of 20 seconds](https://docs.ceph.com/en/latest/rados/configuration/mon-osd-interaction/) they report it, and the monitors mark an OSD down once two OSDs on different hosts have said so. I/O to the affected PGs can pause during this window.

Failover is next. For every PG whose primary was on the dead host, a surviving copy takes over as primary. The PGs go through `peering`, where the remaining OSDs agree on the state of the box, and come back `active`. Clients get the new map and carry on. `ceph -s` now says `HEALTH_WARN`, with PGs `undersized` and `degraded`: two copies where the pool wants three.

Then nothing, for ten minutes. The host might only be rebooting, and re-creating all of its data for a machine that is back a few minutes later would be wasted work.

After that it is one of two things. If the host came back in time, its OSDs still hold their data and normally only need the writes they missed. That is `recovering`, and it is usually quick. If it stayed down, its OSDs go `out`, CRUSH gives their PGs new homes, and Ceph copies the data there. That is `backfilling`. It can take hours, and it adds disk and network load the whole time.

The PG states you will see through all of this:

| State | Meaning |
| :-- | :-- |
| active+clean | healthy, every copy in place |
| undersized | fewer copies than the pool is configured for |
| degraded | some objects do not have all their copies yet |
| peering | the OSDs are agreeing on the PG's state, and I/O waits |
| recovering, backfilling | copies are being synchronized or rebuilt |
| inconsistent | a scrub, the routine check in which [OSDs compare their copies of a PG](https://docs.ceph.com/en/umbrella/architecture/), found a mismatch |

`ceph health detail` names the affected PGs, and `ceph pg dump_stuck` lists the ones that have stayed in a bad state.

### With three nodes, nothing rebuilds

With exactly three hosts and a rule that says three copies on three different hosts, there is nowhere to put the third copy when one host dies. Backfill has no destination. The cluster runs on two copies until the host returns or you replace it. A fourth node, with enough free space to absorb one node's data, is what lets the cluster repair itself without waiting for a human.

### A second failure

If a second host dies before the first is repaired, some PGs are down to one copy. Pools have a setting for this, [`min_size`](https://docs.ceph.com/en/latest/rados/operations/pools/): the number of copies a PG needs before it will do I/O. For a pool of size 3 the [default works out to 2](https://docs.ceph.com/en/latest/rados/configuration/pool-pg-config-ref/). A PG with one copy left stops serving until a second copy exists. Nothing is lost, but an application whose volume has objects in that PG hangs, and a volume of any size has objects in a lot of PGs. The pools page warns that `min_size` of 1 in production risks data loss, so resist the urge when everything is hanging.

### Monitors and full disks

Monitors need a majority, so three monitors survive losing one. Lose two and there is no quorum. The remaining monitor [does not even answer `ceph status`](https://docs.ceph.com/en/latest/rados/troubleshooting/troubleshooting-mon/), nothing can agree on a new cluster map, and a client [has to get a current map from a monitor](https://docs.ceph.com/en/umbrella/architecture/) before it can read or write. Treat it as an outage of the whole cluster, with every OSD healthy. That is the reason to run three, on three different nodes.

Capacity is the other way to stop a cluster whose OSDs are all up. Ceph cares about how full each OSD is, not the cluster average. At [85% an OSD is `nearfull`](https://docs.ceph.com/en/latest/rados/configuration/mon-config-ref/) and you get a warning. At 90% it stops accepting backfill. At 95% it is `full`, and Ceph blocks writes to every pool that uses it, though reads still work. One overfull OSD can stop writes for everybody. `ceph osd df` shows usage and PG count per OSD, and that is the view to alert on.

### Planned maintenance

If you are rebooting a node on purpose, you do not want the ten-minute timer to fire. The [troubleshooting docs](https://docs.ceph.com/en/latest/rados/troubleshooting/troubleshooting-osd/) say the safer approach is to flag only what you are touching. For a whole host, use its name as `ceph osd tree` shows it:

```bash
ceph osd set-group noout <host>
ceph osd unset-group noout <host>
```

For a single OSD it is `ceph osd add-noout osd.7` and `ceph osd rm-noout osd.7`. There is also a cluster-wide `ceph osd set noout`. It works, but it stops every OSD in the cluster being marked out, including one that fails for real while you are busy with the reboot.

## The same failure, seen from kubectl

Ceph surviving the node is half the story. The pods that were on the node have their own problem, and it is a Kubernetes problem.

Kubernetes is slower to react, and on purpose. The controller manager allows a node [50 seconds of silence by default](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/) (`--node-monitor-grace-period`) before it marks it unhealthy and the `node.kubernetes.io/unreachable` taint goes on. A pod that does not set its own toleration for that taint [gets one automatically, with `tolerationSeconds=300`](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/), so an ordinary workload pod stays bound to the dead node for five more minutes. DaemonSet pods are the exception: theirs has no time limit, and they are never evicted for this. The workload pods are deleted when the five minutes are up, and the deletion cannot finish, because the kubelet that would confirm it is off. They sit in `Terminating`.

What you see next depends on what owns the pod.

A Deployment's ReplicaSet creates a replacement as soon as the old pod is terminating. The new pod is scheduled on a healthy node and stays in `ContainerCreating`, because the VolumeAttachment for its ReadWriteOnce volume still points at the dead node. `kubectl describe pod` shows a `FailedAttachVolume` warning saying the volume is already used by the old pod; [the attach/detach controller](https://github.com/kubernetes/kubernetes/blob/release-1.38/pkg/controller/volume/attachdetach/reconciler/reconciler.go) writes it. How the warning starts depends on your patch release. On 1.37 and 1.38 it starts with `Waiting for detach`. The change was backported, so 1.36 has it from 1.36.4 and 1.35 from 1.35.9. Every release before those, including all of 1.34, starts it with `Multi-Attach error`. That is the name older write-ups use, and the one you will still see on a cluster that is behind on patches.

It stays that way. The [node shutdown docs](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/) say that when a pod deletion "has not succeeded for 6 minutes" and the node is unhealthy, Kubernetes force detaches the volume, which reads like a six-minute wait. That is the docs' version. In the attach/detach controller, that clock starts only once no live pod claims the volume on the old node, and a pod that is merely marked for deletion counts as live until `IsPodTerminated` in [`pkg/volume/util/util.go`](https://github.com/kubernetes/kubernetes/blob/release-1.38/pkg/volume/util/util.go) says otherwise, which needs every one of its container statuses to stop saying running. The only thing that writes those statuses is the kubelet on the dead node. So the old pod keeps its claim, and the clock never starts. The six minutes are real, but [they come after someone force-deletes the old pod](https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/2268-non-graceful-shutdown/README.md). Rook's block storage page says the same under [Node Loss](https://rook.io/docs/rook/latest-release/Storage-Configuration/Block-Storage-RBD/block-storage/#node-loss): the volume "cannot automatically be mounted on another node".

A StatefulSet fails the same way, more quietly. The node shutdown page says its pods are stuck terminating because "the StatefulSet cannot create a new pod with the same name" while the old one exists, and that if the node never comes back they stay "stuck in terminating status on the shutdown node forever". There is no replacement pod, so there is no `FailedAttachVolume` event either. You see one pod in `Terminating` and nothing else.

Kubernetes is being careful for a good reason: from the control plane a dead node and an unreachable one look the same, and two nodes writing to the same ext4 filesystem is how you lose it. Once you are sure the node is really powered off, you say so:

```bash
kubectl taint nodes <node> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute
```

That force-deletes the pods and detaches their volumes immediately, and the replacements attach the same RBD images on healthy nodes. The "really powered off" part is not a formality. The docs require the node to be shut down or powered off, and a node in the middle of restarting does not count. They also leave removing the taint to you once the node has recovered.

The two systems run on different clocks. Ceph marks the OSDs down after about 20 seconds and keeps serving the data from the other copies. Kubernetes takes 50 seconds to notice and, on the default toleration, five more minutes to delete the pods. After that, Deployment or StatefulSet, the volume stays on the dead node until you tell Kubernetes the node is off.

## What you pay

Three copies means 30 TB of raw disk is about 10 TB of usable space, and less in practice, because a cluster that has to rebuild a dead node's data needs free room to put it.

Writes are slower too. One is acknowledged only after it has crossed the network to the other copies, and a local NVMe drive has no such hop.

The real price is operations. The [hardware recommendations](https://docs.ceph.com/en/latest/start/hardware-recommendations/) say the network has to carry client traffic plus replication and recovery traffic, and recovery is the one that is easy to forget when sizing. You need at least three nodes and want four. And you need someone who knows what `undersized+degraded` means and what not to do about it. EBS has those people too. You just never meet them.

So I would not make Ceph the default answer to "we have stateful pods". Look at what the pods are first. A database that replicates itself, Postgres under CloudNativePG for one, already keeps copies on other nodes and [promotes one of them when the primary fails](https://github.com/cloudnative-pg/cloudnative-pg/blob/main/docs/src/failover.md). Putting it on Ceph means paying the network hop on every write and storing three copies of each of its replicas, to buy a property it had. On a three-node cluster where databases like that are the only stateful workload, I would give them local disks and not run Ceph at all.

[NEED: confirm the paragraph above is your view: on three nodes with only self-replicating databases, local disks and no Ceph. Rewrite or delete it if not.]

Ceph is worth its cost when the workload cannot replicate itself: a single-instance application whose PVC has to follow it to another node, anything that needs ReadWriteMany, and S3. If you already run something that wants object storage, [Loki](/loki-production-checklist/) for example, RGW gives it an endpoint inside the cluster, and that is a good first reason to install it.

## Ending notes

Ceph gives bare metal the three things the cloud hands you for free. In exchange you have to be able to read its state, and most of that is two ideas. A PG is the unit Ceph replicates and repairs, so health is reported in PGs. And an OSD being `down` is a different fact from it being `out`, with ten minutes between the two. When a node dies, Ceph looks after the data, and the pods are still yours to move.

If you have a Rook cluster in front of you, three commands from the toolbox show most of the above:

```bash
ceph -s
ceph osd tree
ceph health detail
```

Run them on a healthy cluster first, so you know what normal looks like.

Thanks for your time :)
