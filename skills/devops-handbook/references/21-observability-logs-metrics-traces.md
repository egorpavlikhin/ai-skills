# Observability: logs, metrics, traces and wide events

[Back to the guide](index.md)

This chapter covers the telemetry a team collects to understand a running system. It explains logs, metrics, traces and wide events. It covers OpenTelemetry as the common pipe for all of them. It then covers the three forces that decide most observability bills: cardinality, sampling and retention. The last part compares a self-hosted stack with a Datadog-style vendor. Telemetry is the raw material for everything later in this volume. Read [Alert design](22-alert-design.md) for what to page on. Read [SLOs and error budgets](23-slos-and-error-budgets.md) for how to turn request metrics into reliability targets. Read [Cloud cost management](31-cloud-cost-management.md) for the wider cost picture.

## The four shapes of telemetry

Each signal answers a different question at a different price. Pick the signal by the question.

| Signal | Answers | Cost driver | Typical retention |
|---|---|---|---|
| Metrics | Is something wrong right now? How does today compare with last month? | Number of unique label combinations (series) | Months to years |
| Logs | What exactly happened in this process at this moment? | Bytes ingested and bytes indexed | Days to weeks hot, longer in archive |
| Traces | Where did the time go across services for one request? | Spans kept after sampling | Days to a few weeks |
| Wide events | Which slice of users or requests is affected, along any dimension? | Events stored times columns per event | Days to weeks |
| Profiles | Which code path burns the CPU or memory? | Sample rate and number of processes | Days |

Metrics are pre-aggregated numbers. A counter of requests by status code costs almost nothing per sample. A 2024 commenter put the Prometheus cost near one byte per sample, ignoring series overhead. That price lets you keep metrics for long-term capacity and traffic analysis. Tracing vendors often cap retention at a few weeks. [HN on why metrics stay cheap](https://news.ycombinator.com/item?id=39531882)

Logs are records written by code at a point in time. They are the oldest signal and the easiest to emit. They are also the easiest to make useless. A December 2025 commenter found that structured logs with a correlation ID usually narrowed a problem down fast. The failures that commenter saw were missing logs in an error branch and cost-driven cuts to log volume. A third failure was a new thread that dropped the correlation ID from its context. [HN on correlation IDs in practice](https://news.ycombinator.com/item?id=46347495)

Traces record the path of one request as a tree of spans. Each span has a start time, a duration, a parent and attributes. Traces show where time went between services. They are weak at answering "how many" questions unless the backend can aggregate spans.

Wide events are one rich record per unit of work. A request handler builds a single event with dozens or hundreds of fields and emits it at the end. Fields can include user ID, plan, region, build version, feature flags, cache hits, database time and the outcome. The idea grew out of Facebook's Scuba and the Honeycomb product. A December 2025 thread credited Charity Majors with popularizing the term. The same commenter noted that structured logs and traces can both carry wide events if the backend supports arbitrary queries. [HN on wide events and their origin](https://news.ycombinator.com/item?id=46347125)

Profiles sample stack traces continuously in production. A December 2025 commenter listed continuous profiling as the next step after logs, metrics and traces. That commenter suggested periodic thread dumps as a cheaper fallback. [HN on continuous profiling](https://news.ycombinator.com/item?id=46349198)

## Wide events versus the three pillars

The "three pillars" model treats logs, metrics and traces as separate products. The wide-event model treats them as views of one event stream. Practitioners argue about which model to build on.

The case for wide events is flexibility. You do not have to decide in advance which dimensions matter. An incident often hinges on a dimension nobody thought to put in a metric label. A June 2025 commenter described the trap of cutting logs at contract renewal time. Nobody knows which logs matter until something breaks that has never broken before. [HN on cutting logs before you know what matters](https://news.ycombinator.com/item?id=44339367)

The case against is cost and skill. A 2024 commenter who worked on Scuba inside and outside Meta called it very expensive. That commenter advised learning metrics and their statistics first. The comparison was one of the largest cloud machines for the event store versus a couple of cores for Prometheus. [HN on the cost of a Scuba-style store](https://news.ycombinator.com/item?id=39534340)

An October 2026 commenter proposed a hybrid. Put wide events in a cheap columnar store such as BigQuery for ad hoc questions. Keep alerting and SLO queries on aggregated metrics in Prometheus or Mimir. Those queries run every minute and need to be cheap. The commenter argued that most companies would save money with this split compared with cloud-provider logging plus log-based metrics. [HN on a hybrid of wide events and metrics](https://news.ycombinator.com/item?id=50235649)

The handbook's recommendation: start with RED metrics per service (rate, errors, duration) and one wide event per request. Add traces when a request crosses more than two or three services. Add profiles when CPU cost or tail latency becomes a business problem. Do not build three disconnected pipelines on day one.

## A worked structured-logging example

The example below emits one wide event per checkout request. It uses only the Python standard library. Every field is a key with a stable name. The event is written once in a `finally` block. Failures and successes therefore produce the same shape.

```python
import json, logging, sys, time, uuid

class JsonFormatter(logging.Formatter):
    def format(self, record):
        event = {"ts": round(record.created, 3), "level": record.levelname,
                 "msg": record.getMessage()}
        event.update(getattr(record, "fields", {}))
        return json.dumps(event, separators=(",", ":"))

log = logging.getLogger("checkout")
handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JsonFormatter())
log.addHandler(handler)
log.setLevel(logging.INFO)

def handle_checkout(user_id, cart):
    event = {"request.id": str(uuid.uuid4()), "user.id": user_id,
             "cart.items": len(cart), "app.version": "2026.12.1"}
    start = time.monotonic()
    try:
        event["payment.provider"] = "example-pay"
        if not cart:
            raise ValueError("empty cart")
        event["http.status_code"] = 200
    except ValueError as exc:
        event["http.status_code"] = 400
        event["error.type"] = type(exc).__name__
    finally:
        event["duration_ms"] = round((time.monotonic() - start) * 1000, 2)
        log.info("checkout finished", extra={"fields": event})

handle_checkout("u-1042", ["sku-1", "sku-2"])
handle_checkout("u-2077", [])
```

Running it prints two JSON lines. The second line carries `"http.status_code":400` and `"error.type":"ValueError"`. In production an OpenTelemetry log bridge adds the trace ID and span ID to each record. The log then links to the trace without extra code.

Three rules make this pattern hold up over time.

- **Agree on field names.** A December 2025 commenter described queries that must check `user.id`, `user_id`, `userID` and `buyer_id` at once. That commenter recommended a shared schema with a "related" field for entities that appear in several roles. OpenTelemetry semantic conventions are a good default schema. [HN on field-name sprawl](https://news.ycombinator.com/item?id=46347638)
- **Do not enrich with fresh lookups.** Another commenter in the same thread had seen logging code fetch extra metadata. That code caused slowdowns and errors when the data did not exist. Add only values the handler already holds. [HN on risky log enrichment](https://news.ycombinator.com/item?id=46348181)
- **Keep message templates constant.** Put variables in fields, not in the message string. Grouping by message then works. A commenter in that thread called template plus context the real meaning of structured logging. [HN on templates with context](https://news.ycombinator.com/item?id=46348219)

## OpenTelemetry: the common pipe

OpenTelemetry (OTel) defines APIs, SDKs, a wire protocol (OTLP) and a Collector. It lets you instrument once and choose a backend later. As of the snapshot, the specification status page lists tracing as stable for API, SDK and protocol. Metrics are stable for API and protocol, with the SDK marked mixed. The logs bridge API, SDK and protocol are stable. Profiles entered public alpha in March 2026. [OpenTelemetry specification status](https://opentelemetry.io/docs/specs/status/) · [OpenTelemetry profiles public alpha](https://opentelemetry.io/blog/2026/profiles-alpha/)

Language support lags the specification. The OpenTelemetry status page lists traces as stable in most languages. Logs are still in development for JavaScript, Python and Ruby. Metrics are still in development for Ruby and Swift. Check the page for your language before you commit. [OpenTelemetry status by language](https://opentelemetry.io/status/)

The August 2026 thread "OTel isn't going well" shows where practitioners split.

- One commenter liked the end result but called the SDKs a nightmare. That commenter disliked the heavy auto-instrumentation and deeply stateful abstractions. The model broke down for durable workflows whose steps run for days. [HN on OTel SDK pain](https://news.ycombinator.com/item?id=49397084)
- Another listed lingering vendor beta support and a large performance hit. That list also named cold-start penalties on serverless and the need for both gateway and edge collectors. [HN on OTel costs in production](https://news.ycombinator.com/item?id=49395846)
- A third reported that Python and Ruby SDK abstractions cost too much CPU. [HN on SDK overhead](https://news.ycombinator.com/item?id=49400018)
- A self-described observability geek called OTel fine. That commenter added two missing features locally. One marks spans as boring so the exporter drops them. The other downgrades errors that are expected. [HN on OTel being fine](https://news.ycombinator.com/item?id=49396182)
- One team tried to replace Datadog with OpenTelemetry and gave up on the glue work. Another commenter ran a gateway that exports to ClickHouse after leaving Datadog. That commenter had barely touched the setup in years. [HN on a failed Datadog replacement](https://news.ycombinator.com/item?id=49401661) · [HN on a stable gateway to ClickHouse](https://news.ycombinator.com/item?id=49397620)
- A commenter who uses contrib instrumentation warned that fixes are slow to land upstream. That commenter treats contrib packages as examples and writes their own instrumentation. [HN on contrib instrumentation risk](https://news.ycombinator.com/item?id=49405281)

The conditions are clear from these reports. OTel pays off when you send data to more than one backend or expect to switch backends. It pays off when you run several languages and want one propagation format. It hurts most in serverless functions and in Python or Ruby hot paths. In those places measure the overhead first. A team that runs only Prometheus metrics can keep the native exposition format. An April 2026 commenter never moved from scraping to OTLP push. The scrape endpoint worked and most projects already expose it. [HN on keeping Prometheus scraping](https://news.ycombinator.com/item?id=47789415)

## A worked OpenTelemetry Collector config

The config below runs as a gateway. Applications send OTLP to it. It drops health-check spans and debug logs. It keeps every error trace and every slow trace. It samples five percent of the rest. It then forwards each signal to its own backend.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 80
    spike_limit_percentage: 15
  filter/noise:
    error_mode: ignore
    trace_conditions:
      - span.name == "GET /healthz"
    log_conditions:
      - log.severity_number < SEVERITY_NUMBER_INFO
  tail_sampling:
    decision_wait: 10s
    num_traces: 200000
    policies:
      - name: keep-errors
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: keep-slow
        type: latency
        latency: {threshold_ms: 1500}
      - name: sample-the-rest
        type: probabilistic
        probabilistic: {sampling_percentage: 5}

exporters:
  otlphttp/traces:
    endpoint: https://traces.example.internal
    sending_queue:
      batch: {}
  otlphttp/logs:
    endpoint: https://logs.example.internal
    sending_queue:
      batch: {}
  prometheusremotewrite:
    endpoint: https://metrics.example.internal/api/v1/write

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, filter/noise, tail_sampling]
      exporters: [otlphttp/traces]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, filter/noise]
      exporters: [otlphttp/logs]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [prometheusremotewrite]
```

Points to check against the current component docs:

- **No `batch` processor.** The Collector README marks the `batch` processor deprecated for all signals as of November 24, 2026. It points to exporter-level batching through `sending_queue.batch` instead. Older tutorials still show `batch` in every pipeline. [Collector batch processor deprecation](https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/batchprocessor/README.md) · [Exporter sending queue settings](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/exporterhelper/README.md)
- **`memory_limiter` first.** The limiter refuses data before the process runs out of memory. Put it at the head of every pipeline.
- **Filter syntax.** The filter processor now takes `trace_conditions` and `log_conditions` lists of OTTL expressions. The README marks the processor alpha for traces, metrics and logs. [Collector filter processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/filterprocessor/README.md)
- **Tail sampling is stateful.** The tail sampling processor is beta for traces. It holds spans in memory until it decides. All spans of one trace must reach the same Collector instance. With several gateway replicas you need a load-balancing exporter tier keyed by trace ID in front. [Collector tail sampling processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md)

The handbook parsed this YAML with PyYAML. It did not run a Collector. Validate the config with the `validate` subcommand of your Collector build before you deploy it.

## Cardinality: the number that sets your bill

Cardinality is the count of unique label combinations for a metric. A metric `http_requests_total` with labels `method`, `route` and `status` might have 5 methods, 40 routes and 8 status codes. That is 1,600 series per instance. Add a `user_id` label with 200,000 users and the same metric becomes 320 million series. Every series costs memory in the time-series database. Vendors bill per series or per "custom metric".

A September 2024 commenter warned about Grafana Cloud and similar per-series billing. A Kubernetes cluster produced 1.8 million series in Prometheus with default exporters. One service doubled that because an engineer misunderstood labels and histograms. The commenter called any cost without a limit a major financial risk. [HN on a cardinality surprise](https://news.ycombinator.com/item?id=41500787)

Rules that keep cardinality bounded:

- Never put unbounded values in metric labels. User IDs, request IDs, email addresses, full URLs and error messages belong in logs, traces or wide events.
- Normalize routes. Use `/orders/{id}` as the label, not `/orders/81234`.
- Count histogram buckets. Each bucket is a series. Ten buckets times 1,600 combinations is 16,000 series.
- Drop labels you never query. Many exporters attach pod name, pod IP and container ID by default. Pod churn on Kubernetes multiplies these.
- Set a per-team series budget and alert when a deploy adds more than a few thousand new series.

Wide-event stores tolerate high cardinality better. They store each event as a row and scan columns at query time. The price moves from ingest to query. A June 2025 commenter working at petabyte scale said a single badly planned query could cost one to ten dollars. Simple string searches over unclustered data were the expensive case. [HN on query cost at petabyte scale](https://news.ycombinator.com/item?id=44337070)

Grafana took a different route. An August 2026 commenter described exporting every label and aggregating selectively at ingest. That commenter found the CPU and network cost acceptable even at high request rates. [HN on aggregating at ingest](https://news.ycombinator.com/item?id=49396212)

## Sampling and retention

Sampling cuts trace and log volume. The choice of sampler decides what you lose.

- **Head sampling** decides at the start of a request. It is cheap. It throws away errors at the same rate as successes.
- **Tail sampling** decides after the trace completes. It can keep every error and every slow request. It needs memory and trace-aware routing in the Collector.
- **Dynamic or adaptive sampling** keeps a share of events that depends on how common they are. A December 2025 commenter described a log pipeline that buckets each batch by a few fields. Busy buckets keep only the square root or logarithm of their count. It works because the input rate is always very high. [HN on adaptive log sampling](https://news.ycombinator.com/item?id=46349908)

Record the sample rate on every kept event. A backend that knows each event stands for 20 real events can still give correct counts.

Retention is the second lever. Many vendors charge little for ingestion and much more for indexing. A December 2025 commenter applied filters after logs reached Datadog for that reason. [HN on ingestion versus indexing cost](https://news.ycombinator.com/item?id=46347556) A June 2025 commenter preferred tools that send all logs to a cheap archive and only a sample to the fast store. Logs can then be pulled from the archive after an incident. That commenter argued that teams undercount the engineer time spent hunting for missing data. [HN on archive and rehydrate](https://news.ycombinator.com/item?id=44338725)

## Self-hosted stack versus a Datadog-style vendor

The self-hosted reference stack is Prometheus or a compatible store for metrics, Loki or a ClickHouse-based store for logs, Tempo or Jaeger for traces and Grafana for dashboards. As of the snapshot, the latest Prometheus release is 3.16.0 from November 2026. [Prometheus releases](https://github.com/prometheus/prometheus/releases)

### The vendor bill

Vendor bills grow along several axes at once. A 2024 commenter estimated a typical bill near 40,000 dollars a month for a smaller tech company. That total covered log ingestion and indexing, APM spans and monitors. [HN on a typical Datadog bill](https://news.ycombinator.com/item?id=40721071) Per-host pricing shapes architecture. One 2024 commenter said hourly host billing punished short-lived instances that the cloud billed by the second. An October 2025 commenter said sidecar containers counted as extra hosts. A service mesh would have doubled that commenter's bill. [HN on hourly host billing](https://news.ycombinator.com/item?id=39907454) · [HN on sidecars billed as hosts](https://news.ycombinator.com/item?id=45438010)

A January 2026 thread about a company blocked by Datadog quoted the company's post. The bills ran two to three times the expected cost of equivalent storage. The company used the platform mostly as a system of record for logs, metrics and traces. [HN on paying for unused workflows](https://news.ycombinator.com/item?id=46572342)

### The self-hosting cost

Self-hosting moves cost into engineer time and on-call. Reports split along team size and scale.

- A July 2025 commenter moved off Datadog with only a five-figure bill. That team found the Grafana, Prometheus and ClickHouse stack more flexible than the SaaS. [HN on a small-bill migration](https://news.ycombinator.com/item?id=44427323)
- A 2024 commenter argued that the 40,000 dollars a month would fund the whole stack plus most of a senior and a junior SRE. [HN on the engineer-time trade](https://news.ycombinator.com/item?id=40721489)
- A March 2025 commenter said Loki barely registered on the cost report beyond its S3 bucket. That deployment had replaced an expensive Elasticsearch cluster. [HN on cheap Loki](https://news.ycombinator.com/item?id=43409473) A June 2025 commenter found Loki and Grafana maddening to administer through Helm charts. Upgrades felt risky without a staging copy of the whole stack. [HN on Loki administration](https://news.ycombinator.com/item?id=44181215)
- A November 2025 commenter noted that Mimir is built for a scale most customers never reach. Running it without a dedicated cluster is probably overkill. [HN on Mimir's target scale](https://news.ycombinator.com/item?id=45935501)
- An August 2026 commenter runs the open-source stack for personal and consulting work. That commenter's employer chose Datadog anyway. Each self-hosted data source needs its own query language. Datadog offers one. [HN on query-language sprawl](https://news.ycombinator.com/item?id=49401802)
- A March 2026 commenter runs OpenTelemetry with ClickHouse and Grafana. That commenter now has an AI assistant write the dashboards and found the setup far cheaper than Datadog. [HN on OTel with ClickHouse in 2026](https://news.ycombinator.com/item?id=47399497)

A July 2025 commenter offered a rule of thumb. Plan the move to self-hosting when the monthly bill reaches about 10 percent of what a dedicated engineer costs. [HN on a 10 percent rule](https://news.ycombinator.com/item?id=44427251)

### Decision table

| Condition | Lean toward |
|---|---|
| Fewer than about 20 engineers, no one wants to run storage | A vendor, with OTel instrumentation to keep the exit open |
| Bill above roughly 10 percent of an engineer's cost and still growing | Plan a migration of the most expensive signal first |
| Data residency or regulated data in telemetry | Self-hosted or a vendor's bring-your-own-cloud offering |
| Heavy high-cardinality debugging needs | A columnar wide-event store, managed or ClickHouse-based |
| Already run Kubernetes and Prometheus well | Extend the existing stack |
| Short-lived hosts, many sidecars | Check the vendor's host billing model before you sign |

The handbook's recommendation: migrate one signal at a time. Logs are usually the biggest line item and the easiest to move. Instrument with OpenTelemetry first. Then dual-write for two to four weeks and compare query answers before you cut over.

## Debugging walkthrough: the telemetry gap during an incident

Symptom: checkout errors spike. The trace backend shows almost nothing for the failing pods.

1. **Check whether telemetry is being dropped.** A June 2025 commenter noted that much of the OTel stack defaults to best effort and drops data silently. That commenter found the drops through the collector's own logs. [HN on silent drops](https://news.ycombinator.com/item?id=44283815) Read the Collector's internal metrics for refused and dropped items. Look at `otelcol_exporter_enqueue_failed_*` counters for full queues.
2. **Check whether the process can export at all.** A crash-looping pod may never flush its SDK buffers. One June 2025 commenter pointed to a published migration that favored OTel for this case. The Collector read stdout and stderr even while the service failed to start. [HN on passive log capture](https://news.ycombinator.com/item?id=44336640) Keep a stdout log path as a fallback for startup failures.
3. **Check the sampler.** Head sampling at one percent can hide a rare failure entirely. Confirm the tail sampler's error policy is first in the list.
4. **Check context propagation.** A new thread pool or message queue hop drops the trace context unless the code copies it. Look for spans with no parent where a parent should exist.
5. **Fall back to metrics.** RED metrics from the load balancer still show the error rate and latency. Use them to bound the incident while the trace gap is fixed.

After the incident, add a synthetic check that sends one traced request through the pipeline every minute. Alert when that trace fails to appear in the backend within five minutes.

## Where practitioners disagree

- **OpenTelemetry everywhere versus native tools.** Choose OTel when you run several languages or want backend portability. Choose native Prometheus exposition and a vendor SDK when you have one backend and tight latency budgets. An August 2026 commenter wished the signals shared one annotation API. That commenter wanted to upgrade a metric to a trace at runtime instead. [HN on a unified instrumentation wish](https://news.ycombinator.com/item?id=49396130)
- **Wide events versus pre-aggregated metrics.** Wide events win for unknown questions and fast debugging of new failure modes. Metrics win for alerting, SLOs and long retention at low cost. Most teams need both.
- **Profiles now or later.** A March 2026 commenter asked how the OTel profiling signal compares with Grafana Pyroscope. That commenter called Pyroscope mature. A reply pointed out that OTel profiles can already be sent to Pyroscope. [HN on OTel profiles versus Pyroscope](https://news.ycombinator.com/item?id=47534567) · [HN on sending OTel profiles to Pyroscope](https://news.ycombinator.com/item?id=47535542) Adopt the alpha signal only where a profiler agent you trust already speaks it.
- **Semantic convention churn.** A March 2026 commenter said renamed OTel metric names broke most published dashboards. Pin the semantic convention version you emit and migrate on your own schedule. [HN on renamed metrics breaking dashboards](https://news.ycombinator.com/item?id=47538200)

## Checklist

- RED metrics exist for every service and every external dependency.
- No metric label holds an unbounded value such as a user ID or raw URL.
- Each request emits one structured event with agreed field names and a trace ID.
- The OTel Collector has `memory_limiter` first and uses exporter-level batching.
- Tail sampling keeps all error and slow traces and records the sample rate.
- Logs go to a cheap archive in full and to the fast index by policy.
- A synthetic traced request proves the pipeline works every minute.
- Telemetry spend is reported per team and per signal every month.
- The language SDK status for each signal was checked against the OpenTelemetry status page.
