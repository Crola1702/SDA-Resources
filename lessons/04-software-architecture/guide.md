# Introduction to software architecture: study guide


The guide follows the arc of the video: a food delivery app with a cost model, the layered architecture, layers versus tiers, technical versus domain partitioning, client-server, the four meanings of event-driven, microservices, how to choose a style, and event sourcing in code.

## 1. The problem and the cost model

We build a food delivery app: customers browse restaurants, place an order, track the courier and pay. The app changes every week, so:

> **cost = how many parts of the code one change touches.**

Every part touched means more people to coordinate, more to test and more to deploy.

![The problem and the cost model](images/01-problem.png)

## 2. Layered architecture

The layered (n-tiered) style is, in the book's words, the de facto standard for most applications. Components are organized in horizontal **layers**, one per technical concern:

| Layer | Job | Also called |
|---|---|---|
| Presentation | screens, requests | delivery mechanism |
| Business | business rules | business logic |
| Persistence | talks to the database | persistence |
| Database | stores the data | (data store) |

Some teams also name a **domain** layer: the entities and rules of the business that the other layers use (the center of Robert C. Martin's Clean Architecture).

- **Closed layers:** a request goes down through every layer and may not skip one.
- **Layers of isolation:** a change in one layer (for example, replacing the database) does not reach layers that do not depend on it.
- **Architecture sinkhole anti-pattern:** requests that pass through layers doing nothing but forwarding. Some of it is normal; if most requests do it, the style is a poor fit.

![Layered architecture](images/02-layered.png)

## 3. Layers are logical, tiers are physical

A **layer** says how the code is organized. A **tier** says where it runs. The same four layers can be deployed as:

- presentation, business and persistence in one unit, the database apart: **2 tiers**;
- presentation on its own (for example in the browser), business and persistence together, the database apart: **3 tiers**;
- all four in one unit, including an embedded database: **1 tier**.

A layered application is therefore not automatically a three-tier application.

![Same layers, different tiers](images/03-tiers.png)

## 4. Technical versus domain partitioning

Every domain (orders, restaurants, couriers, payments) has code in every layer. The top-level split decides what one change costs:

- **Technical partitioning** groups the code by technical concern: the layers. Adding tipping to payments needs a button, a rule, a query and a column: it touches **all 4 groups**.
- **Domain partitioning** groups the code by business domain (inspired by Domain-Driven Design). The same change stays inside **1 group**, payments: one part to change, one team to talk to.

Most changes follow a business workflow, so most changes cut across every layer in a technically partitioned system. Inside a domain you can still have layers; the question is only what the top-level split is. Conway's Law applies: the structure tends to mirror the team structure.

![Technical vs domain partitioning](images/04-partitioning.png)

## 5. Client-server

Many clients (web app, mobile app, restaurant tablet) send requests to one server, which owns the rules and the data. Each client asks and waits for the answer: **request/response**. It is simple, and it couples the caller to the answer and to the server being available. A layered application usually runs as the server.

![Client-server](images/05-client-server.png)

## 6. Event-driven: four different meanings

In an event-driven system a service announces that something happened and does not wait for anyone. Martin Fowler ("What do you mean by Event-Driven?", 2017, and his GOTO 2017 talk) points out that the term covers at least four patterns:

1. **Event notification.** Orders publishes a small event, `OrderPlaced #42`, and does not know who listens. Because the event carries only the id, each listener calls back for details: with 3 listeners (couriers, kitchen, billing) that is **3 calls back** for every event. Low coupling in code, but the overall flow is hard to see.
2. **Event-carried state transfer.** The event carries the data listeners need (address, items). **No calls back**; each listener keeps its own copy and keeps working when orders is down. Trade-off: the data lives in several places and copies can be briefly out of date.
3. **Event sourcing.** Store every event that changed the state, not the state itself. A wallet: deposit 50, pay 20, pay 15, deposit 10. The balance, **25**, is not stored; it is rebuilt by replaying the log. Replaying only the first two events gives the balance at that moment, **30**. You get an audit trail and time travel; the price is replays or snapshots for reads, and the log's events must stay readable forever.
4. **CQRS** (Command Query Responsibility Segregation). Commands go to a write model (here the event log); events update a separate read model shaped for the screens; queries only touch the read model. Reads are fast and simple; the read model may lag behind the writes. CQRS often goes with event sourcing, but not always.

When someone says "event-driven", ask which of the four they mean.

Richards and Ford also describe two topologies for event-driven systems: the **broker** topology (no central coordinator, events chain from processor to processor) and the **mediator** topology (a mediator orchestrates the steps of a workflow).

![Event notification: a small event, then a call back](images/06-notification.png)
![Event-carried state transfer](images/07-state-transfer.png)
![Event sourcing](images/08-event-sourcing.png)
![CQRS](images/09-cqrs.png)

## 7. Microservices

Take domain partitioning all the way and each domain becomes its own service:

- each service owns its data: no other service reads its database directly (a **bounded context**, from Domain-Driven Design);
- clients reach the services through an API gateway (API layer);
- each service is deployed and scaled on its own.

**Gain:** independence. Payments can ship tipping without waiting for anyone. **Price:** every call crosses the network (it can fail or be slow) and one transaction can no longer span two databases. That price is the topic of lesson 05, distributed systems.

![Microservices](images/10-microservices.png)

## 8. Choosing a style

Everything is a trade-off (lesson 01). Start from the top three architectural characteristics:

| Style | Strengths | Costs |
|---|---|---|
| Layered | simple, cheap to start | changes ripple across layers; deployed and scaled as one unit |
| Event-driven | responsive, decoupled, scales well | hard to test and to follow a request; eventual consistency |
| Microservices | independent deploys, scaling and teams | network, data consistency, operational cost |

![Choosing a style](images/11-choosing.png)

## 9. Event sourcing in code

```python
def replay(events):
    balance = 0
    for kind, amount in events:
        if kind == "deposit":
            balance += amount
        else:
            balance -= amount
    return balance
```

`replay([("deposit", 50), ("pay", 20), ("pay", 15), ("deposit", 10)])` returns 25; with only the first two events it returns 30. The video runs this exact code under a tracer. A new event only appends to the log; nothing is overwritten.

![Tracing replay over the wallet's events](images/12-code.png)

## Self-check

1. Name the four standard layers and the job of each. What does "closed layer" mean, and what does it buy you?
2. Draw the same four layers deployed as one, two and three tiers.
3. List three changes to the food delivery app and count the parts each touches with technical and with domain partitioning.
4. Why does event notification create calls back, and how does event-carried state transfer remove them? What does it cost?
5. Replay deposit 30, pay 10, deposit 5, pay 20. What is the balance after each event?
6. Is CQRS the same as event sourcing? Explain with the write model and the read model.
7. Pick a style for a small internal tool with two developers, and for a platform with ten teams. Justify each with three characteristics.
