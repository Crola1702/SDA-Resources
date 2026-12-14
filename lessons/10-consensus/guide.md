# Consensus: study guide


The guide follows the arc of the video: split brain and its cost model, what consensus is, why majorities work, Raft (roles, terms, randomized timeouts, voting in code, log replication), ZooKeeper as a coordination service with a lock recipe, fencing tokens, and Byzantine faults.

## 1. The problem and the cost model

The replication lesson promoted a follower when the leader stopped answering. Suppose the leader freezes for 15 s (a long garbage collection pause). After a 10 s timeout the followers promote F1. Then the old leader wakes up, does not know it was replaced, and keeps accepting writes. Two nodes accept writes: **split brain**, and data on one side is lost or corrupted.

> **cost = moments when two nodes both believe they are in charge.** We want zero.

![Split brain: two leaders](images/01-problem.png)

## 2. What consensus is

Several nodes propose values and must agree on one:

- **Agreement:** every node decides the same value.
- **Integrity:** a node decides once; the decision is final.
- **Termination:** every node that keeps running eventually decides.

Many problems are consensus in disguise: leader election, locks, unique names, atomic commit. Known algorithms: Paxos (the first practical one), Raft (designed to be understandable), Zab (ZooKeeper), Viewstamped Replication.

![Consensus: agree on one value, for good](images/02-what.png)

## 3. Majorities always overlap

Consensus decides by majority. With 5 nodes a majority is 3, and any two majorities share at least one node (3 + 3 > 5; the source checks every pair). That shared node will not vote for two different outcomes, so two different decisions are impossible. It is the quorum rule from the replication lesson.

| Nodes | Majority | Crashes survived |
|---|---|---|
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

A cluster of n nodes survives (n - 1) / 2 crashes, which is why clusters have an odd size: 4 nodes survive only 1 crash, like 3.

![Two majorities of five share a node](images/03-majority.png)

## 4. Raft: roles, terms, elections

- **Follower:** listens to the leader's heartbeats.
- **Candidate:** a follower that heard nothing before its timeout; it asks for votes.
- **Leader:** a candidate with votes from a majority; it sends heartbeats and the log.

Time is split into **terms** (1, 2, 3, ...), numbers that only grow. Each election starts a new term, and each node votes at most once per term, so a term never has two leaders.

**Randomized timeouts.** In the example S1, leader of term 1, crashes. The followers' timeouts are random between 150 and 300 ms (S2 260, S3 170, S4 230, S5 290). S3 wakes first, starts term 2, votes for itself and asks the others. Randomness makes it unlikely that two candidates split the votes.

![Randomized election timeouts](images/04-timeouts.png)

## 5. Voting in code

```python
def request_vote(node, term, candidate):
    if term < node["term"]:
        return False
    if term > node["term"]:
        node["term"], node["voted"] = term, None
    if node["voted"] in (None, candidate):
        node["voted"] = candidate
        return True
    return False
```

| Request | Answer | Why |
|---|---|---|
| S2 asked by S3, term 2 | yes | newer term: S2 moves to term 2 and votes |
| S4 asked by S3, term 2 | yes | same |
| S5 asked by S3, term 2 | yes | S3 now has 4 of 5 votes (with its own): leader of term 2 |
| S4 asked by S5, term 2 | no | S4 already voted in term 2 |
| S2 asked by old S1, term 1 | no | older term: rejected at the first check |

The first check is how terms fence off the old leader: every Raft message carries its term, and anything from an older term is rejected, so the frozen leader from section 1 cannot do damage. This is simplified: real Raft also refuses a candidate whose log is behind the voter's log.

![Voting traced: once per term](images/05-vote-code.png)

## 6. Log replication

Every write becomes a log entry. The leader S3 appends entry 3 (`x = 5`) and sends it to the followers. S2 and S4 store it; S5 is slow and S1 is down. The entry is on 3 of 5 nodes, a majority, so it is **committed** and the client gets its answer. Any future leader needs votes from a majority, which includes a node holding entry 3; together with the log check in the vote, a committed entry is never lost. S5 and S1 catch up later.

![Entry 3 committed on a majority](images/06-log.png)

## 7. ZooKeeper: consensus as a service

Writing a correct consensus algorithm is hard, so most teams use a coordination service. ZooKeeper runs on 3 or 5 nodes and uses Zab internally; etcd (used by Kubernetes) uses Raft. ZooKeeper offers:

- a small replicated tree of **znodes**, every change agreed by consensus;
- **ephemeral** znodes, deleted when the session of the client that created them dies;
- **sequential** znodes with increasing numbers, and **watches** that notify on changes.

Kafka (before KRaft) and HBase built leader election, locks and configuration on these pieces.

**Lock recipe.** Each client creates an ephemeral sequential node under `/lock` (n-0000000007 for c1, ...08 for c2, ...09 for c3). The smallest number holds the lock; every other client watches the node just before its own, forming a fair queue. If c1 crashes, its session ends, its node disappears, c2's watch fires and c2 holds the lock.

![A lock with ZooKeeper](images/07-zk-lock.png)

## 8. Fencing tokens

A lock holder can freeze like the old leader and wake after its lock expired. c1 got the lock with token 7, froze, and lost its session; c2 got the lock with token 8 and wrote to the storage with it. When c1 wakes and writes with token 7, the storage has already seen 8 and rejects it. A lock alone cannot stop a client that does not know it lost the lock: **the resource must check the token**. ZooKeeper's sequence numbers (or its transaction id) serve as tokens.

![Fencing tokens: token 7 rejected after 8](images/08-fencing.png)

## 9. Byzantine faults

So far nodes could crash or be slow, but never lie. A **Byzantine** fault is a node that sends wrong or conflicting messages: a bug, corrupted memory, or an attacker.

- Crash faults: 2f + 1 nodes survive f faults (3 nodes for 1).
- Byzantine faults: 3f + 1 nodes (4 nodes for 1), plus more messages per decision.

Inside one company's data center all nodes run our code on our machines, so Raft, Zab and Paxos assume nobody lies. Byzantine tolerance is used where parties distrust each other (blockchains) or a flipped bit is fatal (aircraft). Ordinary systems use cheaper defenses: checksums, input validation and authentication.

![Byzantine faults need 3f + 1 nodes](images/09-byzantine.png)

## Self-check

1. Describe split brain in the frozen leader example. Why does a longer timeout not fix it?
2. Why must any two majorities of 5 nodes share a node? How many crashes do 3, 4, 5 and 6 nodes survive?
3. Why are election timeouts random?
4. Walk through `request_vote` for: a request with an older term; a newer term; the same term after voting for someone else.
5. Entry 3 is on S2, S3 and S4. Why can S5 not become leader without it, once the log check is in place?
6. Explain the ZooKeeper lock recipe. Why watch the previous node and not the lock holder?
7. Why does a lock need a fencing token, and who checks it?
8. How many nodes do you need to survive two Byzantine nodes? Why do most databases not bother?
