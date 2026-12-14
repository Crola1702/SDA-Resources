# Consistency and the CAP theorem: study guide


The guide follows the arc of the video: the last concert ticket during a network partition, linearizability, eventual consistency, causality, a ladder of guarantees, the CAP theorem and why "pick two" misleads, the partition scenario in code, what happens when it heals, PACELC, and choosing a guarantee per kind of data.

## 1. The problem and the cost model

A concert's ticket inventory has three replicas: A and B in Europe, C in the United States. One ticket is left. The link across the ocean fails: both regions are up but cannot talk to each other (a **network partition**). Lea in Europe and Max in the US both try to buy the ticket.

> **cost = wrong answers (stale reads, an oversold ticket) versus requests we refuse.**

Every option pays one of the two. The lesson names both sides.

![The last ticket, three replicas, two regions](images/01-problem.png)

## 2. Linearizability

The strongest guarantee: the system behaves **as if there were only one copy** of the data, and every operation takes effect at one instant between its start and its end.

The timeline in the video: Alice writes x = 1 during [1 s, 5 s]. Bob reads during the write and gets 1 (allowed). Carol starts her read after Bob's read has finished and gets 0 from a replica that is behind. That breaks linearizability: **once any read has returned the new value, every later read must return it too.**

![A timeline that is not linearizable](images/02-linearizable.png)

It matters wherever clients race for something that must exist only once: locks and leader election, uniqueness (usernames, seats), money and stock. The price is coordination: each operation must reach a majority of replicas, so it is slower and stops when no majority is reachable.

## 3. Eventual consistency

The weakest useful guarantee: **if writes stop, all replicas end with the same value.** Nothing is promised about when. Replica A shows 120 likes and B 118; once the two missing likes arrive, both show 120. In exchange, every replica answers at once from its own data: cheap, fast and always available. It is a good fit for likes, view counts and feeds.

![Eventual consistency: replicas converge](images/03-eventual.png)

## 4. Causality

Ana asks "Is the concert sold out?" and Ben, after reading it, answers "No, one ticket left!". The answer depends on the question. If the two messages travel through different replicas, Carla can see the answer before the question. **Causal consistency** forbids that: if one write depends on another, every reader sees them in that order. Unrelated writes may still appear in any order, which makes causal consistency much cheaper than linearizability.

![Causality: an answer never before its question](images/04-causal.png)

## 5. A ladder of guarantees

From stronger and slower to weaker and faster:

1. **Linearizable:** one copy, the latest value, always.
2. **Causal:** nobody sees an effect before its cause (an answer before its question).
3. **Read your writes, monotonic reads:** per-user guarantees from the replication lesson.
4. **Eventual:** replicas agree once writes stop.

The higher the step, the more coordination and latency it costs.

![A ladder of consistency guarantees](images/05-ladder.png)

## 6. The CAP theorem

- **C**onsistency: here it means linearizability.
- **A**vailability: every request that reaches a working node gets an answer.
- **P**artition tolerance: the system keeps working when the network splits.

"Pick any two" is misleading. Partitions are not a choice: cables are cut and switches fail. The real statement: **while a partition lasts, each request gets a consistent answer or an answer, not both.** When the network is fine, you can have both. Kleppmann also points out that CAP is narrow: one consistency model, one kind of fault, and nothing about latency or crashed nodes.

![CAP: partitions are not optional](images/06-cap.png)

## 7. The partition in code

```python
def buy(replica, reachable, mode):
    if mode == "CP" and reachable < QUORUM:
        return "error: try again later"
    if replica["stock"] == 0:
        return "sold out"
    replica["stock"] -= 1
    return "sold"
```

With n = 3, a quorum is 2. During the partition the European side reaches 2 replicas (a majority), the US side only itself.

| Mode | Europe (Lea) | US (Max) | Outcome |
|---|---|---|---|
| AP | sold | sold | both answered, the ticket is **oversold by 1** and must be fixed later |
| CP | sold | error: try again later | correct, but Max is refused |

Same code, one setting: AP stays available and risks wrong answers; CP stays correct and refuses on the minority side.

![AP sells twice, CP refuses on the minority side](images/07-partition-code.png)

## 8. When the partition heals

When the network heals, the AP replicas exchange what they did while apart. Both stocks agree at 0, so nothing looks wrong, but the history holds two sales for one ticket. Someone must **detect** the double sale (compare the sales recorded on both sides), **decide** which sale wins by a known rule (for example the earlier one), and **compensate** the other buyer: refund Max, apologize, offer something, as airlines do with overbooked flights. AP does not remove the cost; it moves it from an error today to a repair process tomorrow.

![When the partition heals](images/08-heal.png)

## 9. PACELC

Daniel Abadi's extension: **if Partition, choose A or C; Else, choose Latency or Consistency.** Even on a perfect day, a consistent read for Max must reach the majority in Europe (80 ms) instead of his local replica (2 ms), 40 times slower on every read. Dynamo-style stores such as Cassandra lean towards availability and low latency (PA/EL); Google's Spanner pays latency for consistency (PC/EC).

![PACELC: latency versus consistency](images/09-pacelc.png)

## 10. Choose per kind of data

| Data | Guarantee |
|---|---|
| seat and ticket stock | linearizable (CP) |
| payments, usernames, locks | linearizable (CP) |
| shopping cart | available, merge later (AP), as in Amazon's Dynamo |
| likes, views, feeds | eventual (AP) |

For each piece of data compare the cost of a wrong answer with the cost of a refused request, and pick the cheaper failure.

![Choosing per kind of data](images/10-choosing.png)

## Self-check

1. In the timeline, why is Bob's read allowed to return 1 while Carol's read of 0 breaks linearizability?
2. What does eventual consistency promise, and what does it not promise?
3. Why is "pick any two of C, A and P" misleading? Restate CAP correctly.
4. In the partition code, why can Europe still sell in CP mode while the US cannot?
5. Your product shows a seat map. Which mode would you choose for the seat itself and which for the "people viewing" counter?
6. What does PACELC add to CAP? Redo the 80 ms versus 2 ms comparison.
