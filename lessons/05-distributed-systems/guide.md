# Introduction to distributed systems: study guide


The guide follows the arc of the video: why we distribute, the cost of every network hop, the eight fallacies, failure types, stateless apps, service discovery, retries (storms, backoff, jitter), the circuit breaker in code, rate limiting, externalized configuration and health checks.

## 1. Why distribute, and what it costs

One machine can only grow so far. Several machines give us **scale**, **availability** through redundant copies, and **independent deploys** for separate teams.

The price: one checkout request now crosses five services (gateway, orders, payments, fraud, notify), one after the other.

> **cost = the chance that one request succeeds.**

If each service alone works 99.9 % of the time, the chain works only if all five do:

0.999 x 0.999 x 0.999 x 0.999 x 0.999 = **0.995**

One service fails once in 1,000 requests; the chain fails once in **200**, five times as often (simplified: independent failures). Every hop is a chance to fail.

![One checkout crosses five services](images/01-problem.png)

## 2. The eight fallacies of distributed computing

L. Peter Deutsch and colleagues at Sun Microsystems listed eight false assumptions:

1. The network is reliable.
2. Latency is zero.
3. Bandwidth is infinite.
4. The network is secure.
5. The topology never changes.
6. There is only one administrator.
7. Transport cost is zero.
8. The network is homogeneous.

Each pattern below exists because one of these is false.

![The eight fallacies](images/02-fallacies.png)

## 3. Failure types

- **Crash:** the node stops.
- **Omission:** a message is lost.
- **Timing:** the answer comes, but too late.
- **Byzantine:** the node answers wrongly, by a bug or on purpose (the hardest to handle).

From the caller, a **dead service and a slow service look the same**. The caller cannot tell them apart, so every remote call needs a **timeout**.

![Failure types](images/03-failures.png)

## 4. Stateless apps, externalized state

Redundancy means many copies of the app behind a load balancer. If one copy keeps a user's cart in its own memory (a **stateful** app, often with sticky sessions), the cart dies with that copy.

Keep the apps **stateless**: move the state to a backing service, such as a session store or a database. Any copy can then serve any request and a copy can die without losing data. The state did not disappear; it moved to a service whose job is to keep it.

![Stateless apps, externalized state](images/04-stateless.png)

## 5. Service discovery

Copies come and go, so callers cannot hard-code addresses. Each copy registers in a **registry** when it starts; callers look services up **by name** and pick one copy (client-side load balancing). A dead copy drops out of the registry without anybody changing configuration.

![Service discovery](images/05-discovery.png)

## 6. Retries, retry storms, backoff and jitter

A retry often works, because many failures are short. But retries multiply:

- three layers that each try up to three times send 3 x 3 x 3 = **27** calls to the bottom service for one click, while it is already struggling. That is a **retry storm**.
- Retry in **one layer only**, and only **idempotent** calls (safe to repeat). Reading an order is safe; charging a card twice is not, unless the request carries a unique idempotency key.

Timing matters too. 1,000 clients fail at the same moment and retry with exponential backoff (base 4 s, so waits of 4, 8, 16 s):

- **Without jitter** every client waits the same time: waves of **1,000** requests in the same second (at 4 s and 12 s).
- **With full jitter** each wait is random between 0 and the backoff: the busiest second gets **381** retries (seeded simulation in the source). The same work arrives as a stream instead of waves; the book calls these "kind clients".

![Retry storm](images/06-retry-storm.png)
![Backoff with and without jitter](images/07-jitter.png)

## 7. Circuit breaker

A circuit breaker stops calling a service that is down:

- **Closed:** normal, calls go through. After 3 failures in a row it **opens**.
- **Open:** calls fail at once, without touching the sick service, which gets time to recover.
- **Half-open:** after 10 s, one trial call goes through. If it works the breaker closes; if it fails it opens again.

```python
def call(cb, request, now):
    if cb["state"] == "open":
        if now - cb["opened"] < 10:
            return "rejected"
        cb["state"] = "half-open"
    if request():
        cb["state"], cb["fails"] = "closed", 0
        return "ok"
    cb["fails"] += 1
    if cb["fails"] >= 3 or cb["state"] == "half-open":
        cb["state"], cb["opened"] = "open", now
    return "failed"
```

Calls at t = 0, 1, 2 fail (the breaker opens at t = 2); calls at t = 4 and 8 are rejected at once; at t = 13 it goes half-open, the trial works, and it closes. Failing fast is a feature: the caller can show a fallback instead of hanging.

![Circuit breaker states](images/08-breaker.png)
![The breaker in code](images/09-breaker-code.png)

## 8. Rate limiting with a token bucket

A token bucket holds up to 5 tokens and gains 1 token per second; each request takes one. 8 requests arrive at once: **5 pass, 3 get 429 Too Many Requests**. Two seconds later 2 tokens are back, so 2 of the next 3 requests pass. Bursts up to the capacity are allowed; the long-run rate is capped.

![Token bucket](images/10-rate-limit.png)

## 9. Externalized configuration and health checks

- **Externalized configuration:** build once, run the same artifact in dev, staging and prod; only the configuration (database address, credentials, feature flags) comes from outside. Twelve-Factor App, factor III "Config": store config in the environment, never in the code.
- **Health checks:** the platform keeps asking each copy how it is doing. **Liveness:** is the process alive? If not, restart it. **Readiness:** can it take traffic now (for example, has it reached its database)? If not, the load balancer stops sending it requests until it is ready.

![Externalized configuration](images/11-config.png)
![Health checks](images/12-health.png)

## Self-check

1. Six services at 99.9 % each are called in sequence. What is the availability of the chain, and one failure in how many requests?
2. Pick three fallacies and name a pattern from this lesson that defends against each.
3. Why can a caller not tell a crash from a timing failure? What does that imply for every remote call?
4. Your app keeps uploaded files on the local disk. What breaks when you run three copies, and how do you fix it?
5. Four layers each try twice (one retry). How many calls reach the bottom service? Where should the retry live instead?
6. Walk the circuit breaker code for calls at t = 0 (fail), 1 (fail), 2 (ok), 3 (fail). What is the state after each?
7. A token bucket has capacity 10 and refills 2 per second. 15 requests arrive at t = 0 and 6 at t = 3. How many pass each time?
8. What is the difference between liveness and readiness, and what does the platform do for each?
