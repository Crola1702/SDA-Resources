# Replication and quorums: study guide


The guide follows the arc of the video: one database and its cost model, why replicate, leader and followers, synchronous versus asynchronous replication, replication lag, failover, multi-leader conflicts, leaderless writes, quorums, and read repair in code.

## 1. The problem and the cost model

The shop keeps every order in one database on one machine. When its disk fails, every checkout fails until a backup is restored, and the orders written since the last backup are gone.

> **cost = writes we lose + requests that fail or read stale data, when a node dies.**

![One database, one machine](images/01-problem.png)

Replication keeps a copy of the same data on several machines (replicas). It buys three things:

- **Availability:** the system keeps working when one machine dies.
- **Latency:** a copy can sit close to the users, in their region.
- **Read throughput:** more machines answer more reads.

Copying data once is easy. Keeping every copy in step while the data changes is the hard part, and the rest of the lesson is about that.

## 2. Leader and followers

The most common design (PostgreSQL, MySQL, MongoDB, Kafka) has one **leader**. Every write goes to the leader, which writes it locally and sends the change to the **followers** through a **replication log**. Followers apply the changes in the same order and end with the same data. Reads can go to any replica, so adding followers scales reads.

![Leader and followers](images/02-leader.png)

## 3. Synchronous or asynchronous

When does the leader tell the client the write is done?

| | Waits for | Latency in the example | Risk |
|---|---|---|---|
| Synchronous | a follower's confirmation | 2 ms + 40 ms = **42 ms** | a dead follower blocks every write |
| Asynchronous | only its own disk | **2 ms** (21 times faster) | if the leader dies before shipping, a confirmed write is lost |

The common middle way: **one synchronous follower, the rest asynchronous**. Then at least two nodes always hold every confirmed write.

![Synchronous versus asynchronous replication](images/03-sync-async.png)

## 4. Replication lag

Asynchronous followers are always a little behind. Ana posts a comment at t = 0; the follower applies it at t = 0.8 s; she reloads at t = 0.3 s, the read goes to the follower, and her comment is missing. Lag is usually under a second but can grow to minutes under load or network trouble.

Two guarantees fix the worst cases:

- **Read your own writes:** read what the user just changed from the leader (for example for one minute after a change).
- **Monotonic reads:** send each user to the same replica, so a later read never shows older data than an earlier one.

![Replication lag: reading your own writes](images/04-lag.png)

## 5. Failover

When the leader dies, a follower is promoted (failover). The others detect the failure with a timeout, choose the most up to date follower, and redirect writes. Three traps:

1. Writes the old leader never shipped are lost.
2. The timeout is hard to choose: too short gives needless failovers, too long a long outage.
3. If the old leader returns still believing it leads, two nodes accept writes: **split brain**. Preventing it needs consensus (lesson 10).

![Failover and its traps](images/05-failover.png)

## 6. Multi-leader replication

With users on two continents, a leader per region keeps writes local. Each leader replicates to the other. The price is **write conflicts**: Eva renames a document to "Q3 plan" in Europe while Sam renames it to "Q3 roadmap" in the US; both succeed locally and disagree when they replicate.

- **Last write wins:** keep the newest timestamp; the other write is silently lost.
- **Merge or ask:** keep both versions and merge them in code or let the user decide.
- **Avoid conflicts:** route all writes for one record to the same leader.

![Resolving write conflicts](images/06-conflicts.png)

## 7. Leaderless replication

Dynamo-style stores (Amazon Dynamo, Cassandra) have no leader. The client sends each write to all replicas; with C down, A and B confirm, and 2 of 3 is enough, so the write succeeds without any failover. When C returns it holds an old version, so reads must cope with stale replicas.

![Leaderless write with one replica down](images/07-leaderless.png)

## 8. Quorums: w + r > n

- **n:** replicas that store each value
- **w:** confirmations a write waits for
- **r:** replicas a read asks

If **w + r > n**, every read set overlaps every write set, so at least one replica in every read has the latest write. The lesson's source checks this by brute force for n = 3 and n = 5 (every combination of write set and read set).

- n = 5, w = 3, r = 3: the sets always share a replica, and the system tolerates 2 replicas down for writes and 2 for reads.
- n = 5, w = 2, r = 2: a write to {1, 2} and a read of {4, 5} share nothing, so the read is stale.

| n = 3 | w + r | Result |
|---|---|---|
| w = 2, r = 2 | 4 > 3 | always fresh, tolerates 1 down (the usual choice) |
| w = 3, r = 1 | 4 > 3 | always fresh, but one dead replica blocks writes |
| w = 1, r = 3 | 4 > 3 | always fresh, but one dead replica blocks reads |
| w = 1, r = 1 | 2 <= 3 | fastest, may be stale |

Quorums are not a perfect guarantee: concurrent writes, writes that fail halfway, and sloppy quorums can still produce stale reads. Linearizability (lesson 09) needs more than a quorum.

![Write set and read set overlap](images/08-quorum.png)

## 9. Read repair in code

```python
def read(replicas, key, r):
    answers = []
    for rep in replicas:
        if len(answers) == r:
            break
        answers.append((rep["data"][key], rep))
    newest = max(v for v, _ in answers)
    for v, rep in answers:
        if v < newest:
            rep["data"][key] = newest
    return newest
```

Values are `(version, value)` pairs. A and B hold `(2, "book, pen")`; C missed the write and holds `(1, "book")`. The read reaches C and B first, takes the maximum version, writes version 2 back to C, and returns version 2. Data that is read often heals itself; data nobody reads is fixed by a background **anti-entropy** process that compares replicas.

![Read repair traced: C gets version 2](images/09-read-repair.png)

## Self-check

1. Name the three reasons to replicate. Which one does a single extra follower in the same rack not give you?
2. Why is asynchronous replication 21 times faster in the example, and what exactly can it lose?
3. Ana's comment disappears after a reload. Explain why, and give two ways to fix it.
4. Describe split brain. Why can a timeout alone not prevent it?
5. Two leaders accept conflicting titles. What does last write wins lose?
6. For n = 5, list every (w, r) pair with w + r > n where both reads and writes survive one replica down.
7. In the read repair code, which line fixes C, and what fixes data that is never read?
