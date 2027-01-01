---
title: "Moving from Loki to OpenObserve: What I Loved and What Bit Me"
description: "OpenObserve v1.3.0 in HA mode on a three-node kind cluster, from someone who runs Loki and Prometheus. A failed install with two causes, where the bytes go between the WAL and the bucket, what happens when both ingesters are killed, VRL pipelines, the OTel collector chart, alerts, and four HTTP 200 replies that did not mean what I assumed they meant."
dateString: December 2026
draft: true
tags: ["OpenObserve", "Kubernetes", "Logging", "Observability", "OpenTelemetry", "DevOps", "SRE"]
weight: 2
cover:
    image: "/blog/openobserve/openobserve.png"
---

I have run Loki for central logging across multiple clusters. The last time the choice of a central logging tool was mine to make, I compared Loki, OpenObserve and Elasticsearch. A few hard requirements decided it, SSO among them, and Loki integrates well with Grafana, so we chose Loki.

Since then I have started using OpenObserve (O2 from here on) for central logging. I am writing this post to share what I loved about it coming from Loki, and what surprised me.

Here is one of the surprises. I sent two log lines to a stream called `payments_raw`. The reply was this:

```json
{"code":200,"status":[{"name":"payments_raw","successful":2,"failed":0}]}
```

Then I queried `payments_raw` and it had no new rows. The two lines were fine. They were sitting in a different stream, because seconds earlier I had saved a pipeline on `payments_raw`, and while wiring it by hand I had lost the one node that keeps a copy in the source stream. The ingest API reply is the same either way.

That was one of eight things that surprised me. I wanted real output behind everything in this post, so I installed O2 v1.3.0 in HA mode on a fresh kind cluster and ran thirteen small experiments against it over about sixteen hours, with my Loki and Prometheus habits intact.

The lab: a laptop with 12 cores and 31 GB of RAM, Docker 29.10.2, kind v0.29.0 with node image `kindest/node:v1.33.1`, one control plane and two workers, Helm v3.20.1. All the data is fake, including the bank.

## The vocabulary, translated

Most of O2's nouns have a Loki or Elasticsearch counterpart. One of them has a counterpart with the same name that means something else.

| OpenObserve | Nearest thing you know | Where it differs |
| :-- | :-- | :-- |
| Organization | Loki tenant | It is in the URL path, not a header |
| Stream | Elasticsearch index | Not a Loki stream. It is a named table with a schema |
| Ingester, with a WAL on a PVC | Loki ingester | Same job. In my crash test the write was in one ingester's WAL, not both |
| Parquet files in object storage | Loki chunks | Columnar, one column per field |
| Querier, compactor | Loki querier, compactor | Same names |
| Router | Loki gateway | Also serves the UI |
| Postgres | Nothing in Loki | O2 keeps metadata in a database |
| NATS | Roughly the ring | Cluster coordination, and a queue |
| Function and pipeline | Elasticsearch ingest pipeline | Written in VRL, built on a canvas |

The stream row is the one to slow down on. In Loki a stream is one combination of label values, and you spend real effort keeping the number of them small. In O2 a stream is a table you name in the ingest URL. `payments` is a stream. Every pod log in my cluster ended up in one stream called `default`, with the pod name as an ordinary column.

## One pod first, then the HA chart

There are two charts. `openobserve/openobserve-standalone` is one StatefulSet pod with one PVC: `ZO_LOCAL_MODE: "true"`, storage on disk, metadata in SQLite, `ZO_NODE_ROLE: all`. It was up in about 90 seconds, and it is the right way to check that the thing runs at all.

Read its values file before you install it anywhere that matters. It ships a default root password, `Complexpass#123`, and it has `ZO_TELEMETRY: "true"` pointing at `https://e1.zinclabs.dev`. I overrode both.

The HA chart, `openobserve/openobserve`, is a different animal. Its defaults, all in [its values file](https://github.com/openobserve/openobserve-helm-chart/blob/main/charts/openobserve/values.yaml), are `ZO_LOCAL_MODE: "false"`, `ZO_META_STORE: postgres`, and NATS as both cluster coordinator and queue store. Three more of its defaults decide your afternoon:

- `enterprise.enabled: true`. I set it to `false` to get the open source image, `o2cr.ai/openobserve/openobserve:v1.3.0`.
- `postgres.enabled: true`, which needs the CloudNativePG operator installed first. The chart README names cnpg-1.30.0.
- Bundled NATS with three replicas, and bundled MinIO switched off.

The storage rule will sound familiar from [the Loki checklist](/loki-production-checklist/). In HA mode the Parquet files have to be in object storage that every node can reach, and the PVCs that remain are not a substitute for it. The ingesters keep their WAL on one. The queriers and the scheduler keep a disk cache on theirs. NATS JetStream, Postgres and MinIO each have their own.

The first HA install failed, and it failed for two reasons at once. Nine minutes in, `helm --wait` gave up with `context deadline exceeded`. The MinIO pod was in `ImagePullBackOff` and the O2 pods were restarting in a loop.

### The bundled MinIO image is gone

The lab had no object storage, so I had turned on `minio.enabled: true`. The pull error:

```
unexpected status from HEAD request to https://quay.io/v2/minio/minio/manifests/RELEASE.2023-02-10T18-48-39Z: 401 Unauthorized
```

That is not a credentials problem on my side. `docker manifest inspect` said "no such manifest" for that tag, for `quay.io/minio/minio:latest`, and for the `quay.io/minio/mc` tag the chart uses. The chart offers a switch for a component whose image cannot be pulled.

The workaround is to bring your own. I left `minio.enabled: false`, ran a single-pod MinIO Deployment from `docker.io/bitnamilegacy/minio`, and pointed O2 at it:

```yaml
config:
  ZO_S3_PROVIDER: "minio"
  ZO_S3_SERVER_URL: "http://minio.openobserve.svc.cluster.local:9000"
  ZO_S3_REGION_NAME: "us-east-1"
  ZO_S3_BUCKET_NAME: "o2-lab"
```

The access key and secret go under `auth.ZO_S3_ACCESS_KEY` and `auth.ZO_S3_SECRET_KEY`. One MinIO pod on one PVC means the storage in this lab is not HA, whatever the rest of the cluster looks like.

### NATS wants the disk it asked for

The O2 pods were dying of something else, and that one was my own doing. I had shrunk the JetStream PVC from the chart's 20Gi to 1Gi. A router pod's log had the panic:

```
[COORDINATOR] Failed to init coordinator events: Error# jetstream error: no suitable peers for placement, insufficient storage (code 400, error code 10005)
```

There was nothing to gain from 1Gi anyway. kind's local-path provisioner does not reserve space, so a 20Gi claim costs nothing until something is written. I put the default back.

I fixed both before trying again, so I never saw what O2 does with a missing bucket alone. The second install had every pod `Running` in about 72 seconds, with one router and the scheduler each on their first restart. This is what was running:

| Component | Replicas | Kind | PVC |
| :-- | :-- | :-- | :-- |
| router | 2 | Deployment | none |
| ingester | 2 | StatefulSet | 2Gi each, WAL |
| querier | 2 | StatefulSet | 1Gi each, cache |
| compactor | 1 | Deployment | none |
| scheduler | 1 | StatefulSet | 1Gi, cache |
| NATS | 3 | StatefulSet | 20Gi each |
| nats-box | 1 | Deployment | none |
| Postgres | 2 | CloudNativePG cluster | 1Gi each |
| MinIO (mine) | 1 | Deployment | 5Gi |

That is fourteen pods and the CloudNativePG operator before the object storage, and before a single log line.

I also lowered `ZO_MAX_FILE_RETENTION_TIME` from 600 to 60, so I would not have to wait ten minutes to watch a file move. That setting comes back later.

## The first log needs no setup at all

This part is good. The stream list was empty:

```json
{"list":[],"total":0}
```

I posted a JSON array of three records to a stream that did not exist. This is the call, with one of the three shown:

```bash
curl -u "$O2_USER:$O2_PASSWORD" http://localhost:5080/api/default/payments/_json \
  -d '[{"level":"error","service":"checkout","order_id":"ORD-1003","amount":15.5,"currency":"EUR","message":"payment declined: insufficient funds"}]'
```

And the reply to all three:

```json
{"code":200,"status":[{"name":"payments","successful":3,"failed":0}]}
```

The stream now existed. Its name came from the URL, `/api/{org}/{stream}/_json`, and nothing else declared it. No index template, no mapping, no label design. O2 added a `_timestamp` in microseconds because I had not sent one.

One small thing to know: the stream's stats said `doc_num: 0` right after that, while the three rows were already searchable. The stats only catch up once Parquet files exist, and there were none yet.

Then I sent a record with a field the stream had never seen, `bank`, and another with `retry_count: 2`. I changed nothing by hand. The schema afterwards:

```
_timestamp   Int64
amount       Float64
bank         Utf8
currency     Utf8
level        Utf8
message      Utf8
order_id     Utf8
retry_count  Int64
service      Utf8
```

![The payments stream detail panel listing nine fields with their types, and message marked as a full text search field](/blog/openobserve/step2-schema.jpg)

The same schema in the UI, under Data, Streams, then the stream's detail icon. The UI says String, Int and Float where the API says Utf8, Int64 and Float64.

Old rows read as null in the new columns. Elasticsearch people will call this dynamic mapping. Coming from Loki it is the opposite of what you are used to: the fields are typed columns, and a number is a number. What I did not test is the unfriendly case, where a field that is already `Int64` arrives as a string. Do that before you trust it with real applications.

### Search is SQL

Search goes through `POST /api/default/_search?type=logs` or the Logs page with SQL Mode on. Four queries, all of which worked:

```sql
SELECT * FROM "payments" WHERE level = 'error';

SELECT level, count(*) AS total FROM "payments" GROUP BY level ORDER BY total DESC;

SELECT * FROM "payments" WHERE match_all('declined');

SELECT histogram(_timestamp, '1 minute') AS ts, count(*) AS total
FROM "payments" GROUP BY ts ORDER BY ts;
```

The second returned info 3, error 1, warn 1. `match_all` is the full-text search, the nearest thing to a Loki line filter, and it looks in the stream's full-text fields. `message` is one of them by default. `histogram` is what you would reach for where LogQL has `count_over_time`, and its buckets come back in UTC.

That second query is a real `GROUP BY` on a log field, with no parser stage in front of it.

![The Logs page in SQL mode running the level = 'error' query on the payments stream, with a histogram above six result rows](/blog/openobserve/step3-sql-search.jpg)

The first query on the Logs page. I took this screenshot at the end of the lab, so it also shows the four errors I sent for the alert test further down, and the UI shows my local time, not UTC.

## Where the bytes go

The O2 image has no shell:

```
exec: "ls": executable file not found in $PATH
```

Good for the attack surface, awkward for curiosity. I listed the ingester's PVC from outside, with `docker exec` into the kind node and `find` under `/var/local-path-provisioner/`, and I listed the bucket with `mc ls -r`.

I sent three logs at 23:52:40 UTC and watched.

| Time (UTC) | What existed |
| :-- | :-- |
| 23:52:48 | `wal/logs/3/default/logs/1798501960120519.wal` on ingester-0's PVC |
| 23:54:28 | A 2474-byte Parquet file on the same PVC, under `wal/files/default/logs/payments/3/2026/12/28/23/`, written at 23:54:18. Nothing new in MinIO |
| 23:55:21 | `files/default/logs/payments/2026/12/28/23/754346462950302924828e8.parquet` in MinIO, uploaded at 23:55:18. The local Parquet file was gone |

So there are two hops, and I had only expected one. The record sits in the WAL, becomes a Parquet file on the ingester's own disk, and then that file is uploaded and the local copy removed.

Setting `ZO_MAX_FILE_RETENTION_TIME=60` does not mean "in object storage within 60 seconds", and [the environment variable docs](https://openobserve.ai/docs/environment-variables/) never said it did: the setting is the maximum age of a WAL file or memtable, after which the memtable is written to disk. That is the first hop. The upload is a separate step. Even the first hop took about 98 seconds here, not 60, and the object was in the bucket about 2 minutes 38 seconds after ingest. When you size how much data lives only on an ingester PVC at any moment, measure it. Do not read it off the setting.

The bucket layout is `files/{org}/{stream_type}/{stream}/{yyyy}/{mm}/{dd}/{hh}/`. The organization is a path prefix, as a tenant is in Loki. For each Parquet file there is also a `.ttv` file under a separate prefix, `files/default/index/payments_logs/`, about 4.7KiB each here, which is larger than the 2.4KiB of data it belongs to. Three log lines are not a fair test of an index.

The WAL files look alarming at first. `ls` shows each one as 536870912 bytes, and there were three on one 2Gi PVC. `du -sh` on the directory said 148K. They are preallocated sparse files.

## Killing both ingesters

A WAL is only worth something if it replays. At 00:18:12 UTC I sent five logs with `service=crashtest`, got the 200, and in the same second did this:

```bash
kubectl -n openobserve delete pod o2-openobserve-ingester-0 o2-openobserve-ingester-1 \
  --grace-period=0 --force
```

Then I ran the same query repeatedly: `SELECT order_id, message FROM "payments" WHERE service = 'crashtest' ORDER BY order_id`.

| Time (UTC) | What happened |
| :-- | :-- |
| 00:18:13 | 5 rows. The old containers were still dying |
| 00:18:16 | Rollout complete, both pods `Running 1/1`, age 3s. Query returned 0 rows, HTTP 200, no error |
| 00:18:18 | ingester-0 logs `Found 4 wal files to replay` |
| 00:18:20 | 5 rows |

The replay, from ingester-0, trimmed to three of its lines:

```
INFO ingester: Found 4 wal files to replay
WARN ingester::wal: replay wal file: "./data/wal/logs/1/default/logs/1798503492969297.wal" done, json_size: 585, arrow_size: 1570, file_num: 1 batch_num: 1, took: 0 ms
INFO ingester: Replay wal files done
```

Nothing was lost. Five acknowledged records, both ingesters killed with no grace period in the same second, and all five back eight seconds later.

Two limits on what that proves. A forced pod delete kills the process and nothing else. The node stayed up and the PVC was never at risk, so this is replay after a process crash, not after losing a node or a disk.

The other limit is in the replay log itself. Of the four WAL files ingester-0 replayed, one had data in it, the `json_size: 585` above, and the other three were empty. ingester-1 found one WAL file and it was empty too. The five acknowledged records were on one ingester's PVC and, as far as this log shows, nowhere else. A Loki reader's next question is the replication factor. I did not look for a setting, so all I can report is what the replay log shows.

Then there is the row at 00:18:16. For a few seconds the query path answered with an empty result and a success status. A dashboard would have drawn a zero. Loki people know this shape of failure: a plausible answer with a hole in it.

I have a guess about the cause and it is a weak one. The pods were `1/1` two seconds before the replay ran, and the HA chart's values have `probes.ingester.enabled: false`. But the chart's own comment on that value says to turn it on "when clients write to the ingester Service directly and not through the router", and describes the readiness probe as deciding whether the Service hands an ingester new connections. My search went through the router and a querier. So the probe may well have nothing to do with it, and I did not rerun the test with it enabled to find out.

## Organizations, and the org I did not mean to create

Organizations are O2's tenants, and the open source image let me create a second one. The first try failed on the name:

```json
{"code":400,"message":"Only alphanumeric characters (A-Z, a-z, 0-9), spaces, and underscores are allowed"}
```

`fraud-team` is out, `fraud_team` is fine:

```json
{"identifier":"3O7nfqg7DG1JxI9fK5QbHSFLWOq","name":"fraud_team","org_type":"custom","service_account":null}
```

There are two things in that reply, a name and an identifier, and they are not the same string. The ingest URL wants the identifier. I used the name:

```
POST /api/fraud_team/payments/_json
{"code":200,"status":[{"name":"payments","successful":1,"failed":0}]}
```

That did not fail, and it did not go to the org I had created. It created a new organization whose identifier is `fraud_team`. The org list afterwards, as identifier, name, type:

```
_meta | _meta | custom
default | default | default
fraud_team | fraud_team | custom
3O7nfqg7DG1JxI9fK5QbHSFLWOq | fraud_team | custom
```

Two organizations with the same name, one of them made by a wrong path segment in a URL.

![The organization dropdown listing _meta, default and two entries named fraud_team, one with a long generated identifier beside it](/blog/openobserve/step6-org-dropdown.jpg)

This is documented, and it is narrower than it looks. [The organizations page](https://openobserve.ai/docs/user-guide/identity-and-access-management/organizations/) names the switch, `ZO_CREATE_ORG_THROUGH_INGESTION`, which is on by default, and says only the root user can create an org this way. A non-root user is supposed to get a 401. Every request in this lab was made as root, so the root case is the only one I can vouch for. If your shippers have their own accounts, test it with one of them.

Loki also creates a tenant the first time you write to it. The difference is that Loki has no "create tenant" call to give you the idea that tenants are things you create. O2 has one, it hands back an identifier, and root writing to an identifier O2 has never seen makes another org anyway.

The isolation is real. The same stream name, `payments`, in two orgs stayed separate: `default` had checkout 8 and crashtest 5, and the org I created on purpose had fraud-scoring 2.

The accidental org bit me once more. Later I saved a function in the UI while the org dropdown was still on it, and from `default` the function did not exist. Functions, pipelines and streams all belong to an org. When something you just saved is missing, look at the dropdown in the top right before anything else.

## Parsing with VRL

Not everything arrives as JSON. I sent plain text lines as a single field, `log`, to a new stream, `payments_raw`:

```
2026-12-29T00:40:02Z ERROR payment declined order_id=ORD-4002 reason=insufficient_funds
```

O2 functions are written in VRL, the language from Vector. My first version did not compile. The error, trimmed:

```
error[E103]: unhandled fallible assignment
3 │   .level = downcase(parsed.level)
  │   this expression is fallible because at least one argument's type cannot be verified to be valid
  │   update the expression to be infallible by adding a `!`: `downcase!(parsed.level)`
```

VRL will not let you call a function that can fail without saying what happens when it does. `parsed.level` might be undefined, so `downcase` might fail, so it refuses. The error tells you the fix, which I appreciated. The working version:

```
parsed, err = parse_regex(.log, r'^\S+ (?P<level>[A-Z]+) .*order_id=(?P<order_id>[A-Z]+-\d+)')
if err == null {
  .level = downcase!(parsed.level)
  .order_id = parsed.order_id
}
.
```

The lone `.` on the last line returns the event. There is a test endpoint, `POST /api/default/functions/test`, and I ran the function through it before saving. The matching line gained `level: "error"` and `order_id: "ORD-4002"`. A line that said `no structure here` passed through untouched, which is what the `if err == null` is for.

## The pipeline that emptied its source

A function does nothing until a pipeline uses it. Pipelines are built on a canvas in the UI, under Pipelines, New pipeline. Pick a source stream and the canvas gives you two nodes, already connected: the source, and a destination that points back at the same stream.

![A fresh pipeline canvas: the source stream and a default destination pointing back at it](/blog/openobserve/step8-default-destination.jpg)

That second node is what keeps the raw copy. [The real-time pipeline docs](https://openobserve.ai/docs/user-guide/data-processing/pipelines/create-and-use-real-time-pipeline/) say it is added automatically and that it is the reason ingested events keep landing in the source stream.

I did not know any of that when I built mine. The screenshot above is from a re-test I did afterwards, on a clean canvas, with the org dropdown on `fraud_team` and `payments` as the source. The first time, I wired everything by hand: source stream `payments_raw`, then `parse_payment`, then a second function `drop_card_number` (which is `del(.card_number)` followed by `.`), then destination stream `payments_clean`.

![The pipeline canvas: payments_raw into parse_payment, then drop_card_number, then payments_clean](/blog/openobserve/step8-pipeline-canvas.jpg)

The warning at the bottom of that screenshot is the canvas telling me a node can have only one incoming edge. I had connected the source to the function, and somewhere in the rewiring the default destination went. I do not remember deleting it on purpose. What I saved, according to `GET /api/default/pipelines`, was four nodes in a straight line and no destination for `payments_raw`.

The function nodes are labelled `[RAF]`, run after flattening. The node dialog also offers RBF, run before flattening. Saved, it shows up as a real-time pipeline in state Active:

![The pipelines list showing one active real-time pipeline on payments_raw](/blog/openobserve/step8-pipeline-saved.jpg)

Then the test from the top of this post. Two lines to `payments_raw`, each carrying `card_number: "4111-1111-1111-1111"`, and the reply naming `payments_raw` with `successful: 2`.

`payments_clean` had two rows with `level` and `order_id` and no `card_number`. The field is in neither stream's schema. That is what I built the pipeline for, and it worked.

`payments_raw` had zero new rows. It still held the three lines from before the pipeline existed and nothing else.

With a real-time pipeline on a stream, a record goes where the destination nodes say and nowhere else. Mine had one destination, so the record went to one place. For card numbers that is the right outcome, because a raw copy would still have them in it. But I got there by losing a node I did not know mattered.

What I object to is the reply. `{"name":"payments_raw","successful":2,"failed":0}` reads as "two records stored in payments_raw", and anything checking only that will believe the raw stream is being fed.

## The collector chart

So far everything was `curl`. For real pod logs there is `openobserve/openobserve-collector`, chart 0.12.1. It does not deploy collectors directly. It creates `OpenTelemetryCollector` custom resources, and the OpenTelemetry operator turns those into workloads, so the prerequisites are cert-manager and the operator (the README uses v1.13.1 and v0.161.0).

What you get is an agent DaemonSet, 3/3 here because it runs on the control plane node too, and a one-replica gateway StatefulSet, both on `opentelemetry-collector-contrib:0.166.0`. My whole values file was the cluster name and two exporters:

```yaml
k8sCluster: "o2-lab"
exporters:
  otlphttp/openobserve:
    endpoint: http://o2-openobserve-router.openobserve.svc.cluster.local:5080/api/default/
    headers:
      Authorization: "Basic <base64 of user:password>"
  otlphttp/openobserve_k8s_events:
    endpoint: http://o2-openobserve-router.openobserve.svc.cluster.local:5080/api/default/
    headers:
      Authorization: "Basic <base64 of user:password>"
      stream-name: k8s_events
```

The org is in the endpoint path. The stream is a header, and with no header the pod logs landed in a stream called `default`.

The agent's logs pipeline is a `filelog` receiver, then `memory_limiter`, `resourcedetection`, `attributes` and `k8sattributes`, then the `otlphttp` exporter. Its metrics pipeline reads `kubeletstats` and `hostmetrics`. The gateway does the cluster-wide work: Kubernetes events and objects into `k8s_events`, `k8s_cluster` metrics, Prometheus scrapes, and OTLP in.

Within minutes there were 289 metrics streams, and a logs stream with 73,423 records from the `openobserve` namespace, 38,234 from `kube-system` and 126 from `cert-manager`. A record from a Deployment's pod carries `k8s_namespace_name`, `k8s_pod_name`, `k8s_deployment_name`, `k8s_container_name`, `k8s_node_name`, `k8s_cluster`, `log_file_path` and `log_iostream`, with the line itself in `body`. None of it is new if you have read [how collectors build those fields](/log-collection-and-labels/): the log line does not carry them, the collector attaches them.

Not every record got them. 406 records in that same count had no `k8s_namespace_name` at all. I looked at their `log_file_path` and they were all from the control plane's static pods: etcd, kube-apiserver and kube-controller-manager. Their lines shipped anyway, without the fields you would search by.

![The Streams page: 304 streams, with default, k8s_events and the three payments streams in the logs tab](/blog/openobserve/step9-streams-list.jpg)

The Streams page at the end of the lab, about nine hours after the collector went in. By then the `default` stream had 944,130 records.

A detail I liked: the `filelog` receiver excludes `/var/log/pods/*/openobserve-ingester/*.log`, so the ingester's own logs are not shipped back into it.

One chart, and logs, metrics and events are all there with Kubernetes metadata attached. As a first day, that is very good. The next three sections are the fine print.

### One error, eight records

I deployed a busybox pod that prints, every 20 seconds, an INFO line and then an ERROR line followed by a seven-line Java-style stack trace. In O2 that was one record per line: 27 records for three loops, and eight of every nine belonged to a single error. This, for example, was a complete record:

```
Caused by: java.net.SocketTimeoutException: Read timed out
```

No order ID, no ERROR, nothing to tie it to the failure it belongs to. `match_all('ERROR')` found three records and none of them contained a trace.

The fix lives in the collector, as it does with any backend. In the agent's `filelog` operators, after the chart's `extract_metadata_from_filepath` operator, I added a router that sends only the demo app's files to a `recombine` operator and lets everything else straight through:

```yaml
- type: router
  id: multiline-router
  default: move-body
  routes:
  - output: java-recombine
    expr: attributes["log.file.path"] matches "^/var/log/pods/demo_stacktrace-app"
- type: recombine
  id: java-recombine
  combine_field: attributes.log
  is_first_entry: attributes.log matches "^\\d{4}-\\d{2}-\\d{2}T"
  source_identifier: attributes["log.file.path"]
  combine_with: "\n"
  output: move-body
```

`move-body` is not an ID the chart defines. The next operator in the chart's list is an unnamed `move` from `attributes.log` to `body`, and I added `id: move-body` to it so the router and the recombine had something to point at.

A line that starts with a timestamp begins a new record, and anything else is glued to the one before it. Afterwards the ERROR record's `body` held the whole trace, and a query for records matching both `SocketTimeoutException` and `ERROR` returned the full event.

![One expanded record on the Logs page whose body holds the ERROR line and the whole stack trace, followed by the k8s fields](/blog/openobserve/step10-recombined-trace.jpg)

Those two operators are not the whole values file. Helm replaces lists whole, so to add two entries to `operators` I had to repeat the chart's entire list, parsers and all, with mine in the middle. That copy is now mine to keep in step with the chart.

### A collector restart re-reads every file

The `helm upgrade` that added the recombine restarted the agent pods, and afterwards the counts were off. The `cert-manager` namespace had gone from 126 records to 252, with 126 distinct bodies. Every line, twice.

The rendered agent config explains it. The `filelog` receiver has `start_at: beginning`, and there is no `file_storage` extension anywhere in the config. [The receiver's README](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/filelogreceiver) says that without a storage extension it keeps its offsets in memory only. A new agent pod reads every file under `/var/log/pods` from the first byte and ships it all again.

It compounds. One of the demo app's INFO lines, for `ORD-7002`, existed twice after this restart and three times after the next restart that was able to deliver anything.

On a three-node lab that is a curiosity. On a real cluster it means a collector rollout re-sends whatever is still on each node's disk, and O2 stored the copies as new records. Before running this chart for real I would give the receiver checkpoint storage, which the default install does not.

### A wrong password, and everything stays green

I wanted to see what a broken credential looks like from the outside. Baseline lag between the app's newest line and O2 was 10 seconds. At 08:11:32 UTC I upgraded the collector with a wrong password in the Authorization header.

The newest demo log in O2 stayed at 08:11:22 while the lag went 73, 103, 133, 163 seconds. Every collector pod was `Running 1/1` with zero restarts. The app kept logging. Nothing in `kubectl get pods` would send you looking.

The agent's log had it, over and over:

```
error	internal/queue_sender.go:57	Exporting failed. Dropping data.	{... "error": "not retryable error: Permanent error: rpc error: code = Unauthenticated desc = error exporting items, request to http://o2-openobserve-router.openobserve.svc.cluster.local:5080/api/default/v1/logs responded with HTTP Status Code 401", "dropped_items": 1555}
```

"Dropping data" is meant literally. The exporter treats the 401 as not retryable, so nothing waits in the queue. The collector's own metrics on port 8888 say the same in numbers:

```
otelcol_exporter_send_failed_log_records{exporter="otlphttp/openobserve",...} 82762
otelcol_exporter_sent_log_records{exporter="otlphttp/openobserve",...} 0
otelcol_exporter_queue_size{data_type="logs",exporter="otlphttp/openobserve"} 0
```

A queue size of zero looks healthy on a dashboard. `send_failed` climbing while `sent` stays flat is the signal, and it is the alert I would write first. The O2 side agrees, in the router's access log: `"POST /api/default/v1/logs HTTP/1.1" 401` from `OpenTelemetry Collector Contrib/0.166.0`.

I fixed the password at 08:14:16 and by 08:15:40 the lag was 17 seconds. Then I checked for a line logged during the outage, `ORD-7015` at 08:13:02. It was there, once.

It was there by accident. The collector had dropped it. It came back only because the fix was a `helm upgrade`, the upgrade restarted the agents, and the restarted agents re-read every file from the beginning. The duplicate problem from the previous section is what rescued the outage data, and it duplicated the older lines again while doing it: `ORD-7002` was now at three copies.

## An alert, after an argument with the SSRF guard

For the alert I wanted a webhook I could read, so I ran a small Python `http.server` pod in a `demo` namespace that prints whatever is POSTed to it. An alert in O2 has three parts: a template (the body), a destination (the URL), and the alert itself. The template saved. The destination did not:

```json
{"code":400,"message":"Destination URL blocked by SSRF guard: Access to internal domain webhook-receiver.demo.svc.cluster.local is not allowed for security reasons"}
```

I understand why it exists. An alert destination is a URL that a user types and the server then calls. But on Kubernetes, a Service in the same cluster is an obvious first place to send an alert, and out of the box that is refused.

The HA chart's values list four settings for it: `ZO_SSRF_ALLOW_LOOPBACK`, `ZO_SKIP_SSRF_CHECKS`, `ZO_SSRF_ALLOWED_CIDRS` and `ZO_SSRF_ALLOWED_HOSTS`. I used the narrowest one that fit:

```yaml
config:
  ZO_SSRF_ALLOWED_HOSTS: "webhook-receiver.demo.svc.cluster.local"
```

Applying it was a `helm upgrade`, which rolled the O2 pods. After that the destination saved.

The alert is a scheduled SQL query, created with `POST /api/v2/default/alerts`. I got the request shapes from O2's own OpenAPI document, which it serves at `/api-doc/openapi.json`. The parts of the body that matter:

```json
{
  "name": "payments_error_count",
  "stream_name": "payments",
  "is_real_time": false,
  "query_condition": {
    "type": "sql",
    "sql": "SELECT count(*) AS error_count FROM \"payments\" WHERE level = 'error' HAVING count(*) >= 3"
  },
  "trigger_condition": {"period": 5, "operator": ">=", "threshold": 1, "frequency": 1, "frequency_type": "minutes"},
  "destinations": ["lab_webhook"],
  "row_template": "errors={error_count}"
}
```

Every minute, look at the last five. The threshold of 1 next to the `>= 3` is deliberate. The `HAVING` clause does the comparison, so the query returns a row only when there are three or more errors, and the trigger is on that row.

At 08:19:02 I sent four error logs. At 08:20:40 the receiver printed:

```json
{"alert":"payments_error_count","stream":"payments","org":"default","operator":">=","threshold":"1","count":"1","window_start":"2026-12-29T08:15:00","window_end":"2026-12-29T08:20:00","rows":"errors=4"}
```

The keys are mine, from the template. `count` is what I called `{alert_count}`, and `rows` is `{rows}`. `{alert_count}` is the number of rows the query returned, and the `HAVING` query returns one row, so `count` came through as 1, not 4. The number I cared about is in `rows`, by way of the row template. In Prometheus the alert expression's value is the value. Here, put what you need into the row template.

## Old data gets a 200 and is thrown away

Last experiment: backfill. I sent one event with a `_timestamp` two days in the past.

```json
{"code":200,"status":[{"name":"payments","successful":0,"failed":1,"error":"Too old data, only last 24 hours data can be ingested. Data discarded. You can adjust ingestion max time by setting the environment variable ZO_INGEST_ALLOWED_UPTO=<max_hours>"}]}
```

HTTP 200, `"code":200`, and `successful: 0`. The message is excellent. It says what happened, that the data is gone, and which variable to change. It is just in a place that a shipper checking the status code will never read.

A mixed batch of three events, two days old, 20 hours old and now, also got a 200, with `successful: 2, failed: 1` and the same text. A seven-day search afterwards showed the 20-hour-old event and the current one.

The 24 hours comes from the chart, which sets `ZO_INGEST_ALLOWED_UPTO: "24"`. The environment variable docs give the default outside the chart as 5 hours, so check which one you are running with.

Elasticsearch users will recognise this from the bulk API, which also answers 200 and puts per-item failures in the body. It still means that replaying old logs after an outage loses them with a success code, unless you raised `ZO_INGEST_ALLOWED_UPTO` beforehand or your client reads `failed`. I tested this on the `_json` endpoint only, so I cannot say what the OTLP path does with an old line.

## Ending notes

Looking back, four of the surprises are the same surprise. A write to an org that did not exist: 200. A write to a stream whose pipeline had lost its default destination: 200, naming the source. A write of data too old to keep: 200. A search while the ingesters were restarting: 200, zero rows. The first three are O2 doing what it was built to do, and two of them are in the docs. The fourth was a wrong answer for a few seconds. In all four the status code was no help. With this system you read the body.

The full list, for anyone about to do the same install:

1. The HA chart's bundled MinIO image cannot be pulled. Bring your own object storage.
2. As root, posting to an org identifier that does not exist creates a new org, with a 200. Documented, and on by default.
3. A real-time pipeline without its default destination stops writes to the source stream, and the ingest reply still names it. The canvas adds that destination for you. Do not lose it unless you mean to.
4. Rejected old data is an HTTP 200 with the failure in the body.
5. In-cluster alert webhooks are blocked by the SSRF guard until you set an environment variable.
6. Collector restarts duplicate logs: `start_at: beginning`, and no checkpoint storage in the rendered config.
7. A search during an ingester restart returned zero rows and no error for a few seconds.
8. `ZO_MAX_FILE_RETENTION_TIME=60` does not put Parquet in object storage after 60 seconds, and the docs never said it would.

Against that: I went from an empty stream list to searchable logs with one `curl` and no schema. New fields became typed columns without my help. Two ingesters killed at once lost nothing. SQL over log fields needed no parser stage, and one collector chart gave me logs, metrics and Kubernetes events with the metadata already attached.

If you try this yourself, do the crash test and the wrong-password test early.

Thanks for your time :)
