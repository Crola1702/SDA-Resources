# Consistent hashing: study guide


This guide follows the same arc as the video: the problem and its cost model, the naive solution that fails, the hash ring, virtual nodes, a real-world calculation, and the code.

## 1. The problem and the cost model

We have 12 keys (think of 12 blog posts, `post:1` to `post:12`) and 3 cache servers. Every key must live on exactly one server, and every client must be able to compute where a key lives without asking anyone.

Servers join and leave all the time (scaling, crashes, maintenance). So the cost we care about is:

> **cost = number of keys that move when a server is added or removed.**

Every key that moves is a cache miss, and every cache miss is a read that the database behind the cache has to answer again.

![The problem: 12 keys, 3 servers, and the cost model](images/01-problem.png)

## 2. The naive way: `hash(key) % N`

The obvious answer is to hash the key and take the remainder modulo the number of servers. It spreads keys well, and lookup is one line of code.

The trouble starts when `N` changes. Going from 3 to 4 servers changes almost every remainder. In the lesson's example, **9 of the 12 keys move (75 percent)**. This is not bad luck: for any hash, `h % 3` and `h % 4` agree only for 3 values out of every 12 (the pattern repeats every 12), so three quarters of all keys move.

![Modulo: 9 of 12 keys change server when N goes from 3 to 4](images/02-modulo.png)

## 3. The hash ring

Consistent hashing changes the picture:

1. Draw a circle of positions (0 to 359 in the lesson; real systems use 0 to 2^32 or more).
2. Hash every **server name** onto the circle with the same hash function used for keys.
3. Hash every **key** onto the circle.
4. **Lookup rule:** walk clockwise from the key; the first server you meet owns it. Walking past the top (359 back to 0) is allowed.

Each server therefore owns the stretch of the circle *behind* it (counter-clockwise up to the previous server).

![Lookup: each key belongs to the first server clockwise](images/03-ring.png)

### Adding a server

When server D joins at position 306, it takes over only the stretch between its predecessor (C at 276) and itself. Only the keys in that stretch move, and they all move to D. In the example, **2 of 12 keys move** (compare 9 of 12 with modulo). The other ten keys never notice.

![Adding D: only the keys in D's stretch move](images/04-add-node.png)

### Removing a server

Removal is the mirror image: when B crashes, its keys simply continue clockwise to the next server (A). Again only 2 keys move, and nothing else is reshuffled.

![Removing B: only B's keys move, to the next server](images/05-remove-node.png)

## 4. Virtual nodes

With one point per server the stretches are uneven, so the load is uneven: in the example B owns 40 percent of the ring and A only 26 percent (a gap of 14 percentage points).

The fix is **virtual nodes**: hash each server many times (`server-A`, `server-A/1`, `server-A/2`, ...). Each server owns many small stretches that average out:

| Virtual nodes per server | Shares (A / B / C) | Gap (max minus min) |
|---|---|---|
| 1 | 26 / 40 / 34 percent | 14 points |
| 3 | 38 / 27 / 34 percent | 11 points |
| 10 | 35 / 33 / 32 percent | 3 points |

Real systems use hundreds of virtual nodes per server, and a more powerful server can simply be given more of them.

![More virtual nodes give a fairer load](images/06-virtual-nodes.png)

## 5. Real world: resizing a cache cluster

Simplified calculation (keys and requests spread evenly): a cache cluster of 10 servers grows to 11. It holds 1,000,000 hot keys, serves 20,000 reads per second, and 98 percent of reads hit the cache.

- **Modulo:** a key keeps its server only when `h % 10 == h % 11`, which happens for 10 values out of every 110. So 10 of every 11 keys move: about **909,000 keys**.
- **Ring:** the new server takes only its own stretch, about 1 of every 11 keys: about **91,000 keys**.

What the database sees, in reads per second:

| Situation | Database reads per second | Times normal |
|---|---|---|
| Before the resize | 400 | 1 |
| Right after a modulo resize | about 18,200 | about 46 |
| Right after a ring resize | about 2,200 | about 5.5 |

With an assumed database limit of about 5,000 reads per second, the modulo resize causes a stampede that can take the database down; the ring resize does not. In general, **adding a server to a ring of N servers moves about 1/N of the keys**.

![Database load after the resize](images/07-database.png)

## 6. The code

A minimal `HashRing` keeps the server points in a sorted list and uses binary search:

```python
class HashRing:
    def __init__(self):
        self.points = []

    def add(self, node):
        insort(self.points, (h(node), node))

    def lookup(self, key):
        pos = h(key)
        i = bisect_left(self.points, (pos, ""))
        i %= len(self.points)
        return self.points[i][1]
```

- `add` hashes the server name and inserts the point in sorted order (`bisect.insort`).
- `lookup` hashes the key, finds the first server point at or after it with `bisect_left`, and the modulo wraps an index past the end back to 0 (the walk past position 359).
- `remove` (not traced in the video) is the reverse of `add`: `self.points.remove((h(node), node))`.
- Virtual nodes only change `add` and `remove`: insert `vnodes` points per server instead of one.

In the video, the trace adds A, B and C, looks up `post:1` (position 299, past the last server at 276, so the index wraps to 0 and the key belongs to B), then adds D at 306 and looks up `post:1` again: now it belongs to D.

![Tracing lookup: the index wraps past the last server](images/08-code-trace.png)

## Self-check

1. Why does `hash(key) % N` move about three quarters of the keys when N goes from 3 to 4? What fraction moves when N goes from 10 to 11?
2. State the lookup rule of a hash ring. What does "wrapping around" mean, and which line of the code implements it?
3. A new server lands on the ring. Which keys move, and to which server?
4. Why does a ring with one point per server give uneven load, and how do virtual nodes fix it?
5. How would you give a server with twice the memory twice the load?
6. In the real-world example, why does the database survive the ring resize but not the modulo resize? Redo the 18,200 and 2,200 calculations.
