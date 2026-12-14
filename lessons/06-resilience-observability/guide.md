# Resilience and observability: study guide


The guide follows the arc of the video: a slow checkout with a cost model, designing for failure (fault tolerance versus high availability, redundancy, cascading failure, fault tolerance strategies), monitoring versus observability, the three telemetry signals, finding the slow span in code, and SLOs with error budgets.

## 1. The problem and the cost model

At 9 pm some users say checkout is slow. Not all of them, only some. Every service looks green and nobody knows where to look.

> **cost = minutes until we find and fix the cause.**

Two skills cut that cost: **resilience** keeps the system working when parts fail; **observability** shows what is going on inside.

![Checkout is slow, and nobody knows why](images/01-problem.png)

## 2. Design for failure: fault tolerance vs high availability

Cloud Native Patterns: in the cloud, failure is the rule, not the exception, so we design for it.

- **Fault tolerance:** users notice nothing; the fault is hidden completely (for example, an active replica takes over transparently).
- **High availability:** short interruptions are accepted, as long as the system recovers quickly.

Availability is counted in nines:

| Availability | Downtime per year |
|---|---|
| 99 % | 3.65 days |
| 99.9 % | 8.76 hours |
| 99.99 % | 52.6 minutes |

**Redundancy buys nines.** Two independent replicas at 99 % fail together only 0.01 x 0.01 of the time: 1 - 0.0001 = **99.99 %** (simplified: independent failures).

![Fault tolerance, high availability and the nines](images/02-ft-ha.png)

## 3. Cascading failure and fault tolerance strategies

Redundancy has a trap. Four replicas share the load at **70 %** of capacity each. One dies: its load moves to the other three, now at **93 %**. Under that pressure a second one fails, and the last two would need **140 %**: they fall over too. Each failure makes the next more likely.

Strategies that stop the spread:

- **Timeouts:** never wait forever.
- **Bulkheads:** separate pools of threads or connections, so one slow part cannot sink everything.
- **Fallbacks / graceful degradation:** a cached or simpler answer instead of an error page.
- **Load shedding:** under overload, reject some work early and fast so the rest is served well.
- Plus the patterns from lesson 05: circuit breakers, retries with backoff and jitter, rate limiting, health checks.

![Cascading failure](images/03-cascade.png)
![Fault tolerance strategies](images/04-strategies.png)

## 4. Monitoring vs observability

- **Monitoring** answers questions you knew to ask in advance: dashboards and alerts on error rate, CPU, latency ("is the error rate high?").
- **Observability** lets you ask new questions nobody predicted, by exploring rich telemetry ("why only these users?").

Our dashboards were green because the question was new. That is why we need observability.

![Monitoring versus observability](images/05-monitoring.png)

## 5. The three signals

**Logs.** One structured event per line, with named fields instead of free text, so a machine can search and filter it:

```json
{"level": "warn", "msg": "payment slow", "trace_id": "a1f3", "user": 1042, "ms": 2010}
```

The **trace id** joins the line to everything else in the same request.

**Metrics.** Numbers measured over time. The SRE book's **four golden signals**: latency, traffic, errors, saturation. Watch **percentiles, not averages**: 100 requests, 95 at 100 ms and 5 at 2,000 ms give an average of **195 ms** (it describes nobody), a median (p50) of **100 ms**, and a p99 of **2,000 ms** (real users waiting). Cloud Native Patterns 11.2 covers pulling and pushing metrics.

**Traces.** A trace follows one request through every service. Each step is a **span** with a start and a duration; spans nest (checkout calls orders, orders calls payments). Every call passes the trace id along in its headers, so spans from different services join into one picture. **OpenTelemetry** is the vendor-neutral open standard to produce logs, metrics and traces; backends such as Zipkin or Jaeger display traces.

![Structured logs](images/06-logs.png)
![Percentiles, not averages](images/07-percentiles.png)
![A distributed trace](images/08-trace.png)

## 6. Finding the slow span: self time

The longest bar is checkout, but checkout mostly waits for the spans inside it. What matters is **self time**: a span's duration minus the time spent in its children.

```python
def self_time(spans):
    own = {name: ms for name, parent, ms in spans}
    for name, parent, ms in spans:
        if parent:
            own[parent] -= ms
    return own
```

| Span | Duration | Self time |
|---|---|---|
| checkout | 1200 ms | 100 ms |
| orders | 1100 ms | 70 ms |
| inventory | 80 ms | 80 ms |
| payments | 950 ms | 80 ms |
| fraud | 870 ms | **870 ms** |

The fraud check is the slow span. In the story, its log lines (found by the same trace id) show a slow call for some card types, which is why only some users are affected.

![Self time in code](images/09-self-time.png)

## 7. SLOs and error budgets

From the SRE book:

- **SLI** (indicator): what we measure, as users feel it. Example: the share of checkouts faster than 1 s.
- **SLO** (objective): the target, for example **99.9 %** over 30 days.
- **Error budget:** what is left, **0.1 %**. 100 % is the wrong target: users cannot tell the difference and it costs too much.

With 2,000,000 checkouts a month the budget is **2,000** failed checkouts (in time terms, 0.1 % of 30 days is 43.2 minutes). One bad deploy that fails 1,500 checkouts spends **75 %** of the month's budget in one evening. The rule replaces the argument: budget left, ship features; budget gone, slow down and fix reliability.

![SLO and error budget](images/10-slo.png)

## Self-check

1. What is the difference between fault tolerance and high availability? Give an example of each.
2. How much downtime per 30 days does 99.95 % allow? And per year?
3. Five replicas run at 60 % each. How many can fail before the survivors pass 100 %?
4. Name four fault tolerance strategies and the failure each one contains.
5. Why can monitoring miss a problem that observability finds? Use the slow checkout as the example.
6. 1,000 requests: 980 at 50 ms and 20 at 3 s. Compute the average, the median and the p99. Which one would you alert on?
7. Compute the self time of each span: a (500 ms) calls b (300 ms) and c (150 ms); b calls d (250 ms).
8. Your SLO is 99.5 % over 30 days with 400,000 requests. How big is the error budget, and what should the team do when it is spent?
