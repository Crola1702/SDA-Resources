# Introduction to software design: study guide


The guide follows the arc of the video: a concrete problem with a cost model, the two kinds of requirements, architecture versus design, the architect's role, trade-offs, decisions, and a fitness function in code.

## 1. The problem: same features, different outcome

A concert venue wants a ticket app. The functional requirements are short: browse shows, pick a seat, pay by card, get the ticket by email. Two teams build it, and both apps pass every requirement in testing.

Then a famous band announces a show: **50,000 fans open the app in the first minute**, about 833 per second. Each app can check out **100 fans per second**.

The features are identical, but the two designs are not:

- **Team A: fans -> checkout.** Every request goes straight to checkout, with no queue in between. Above 100 requests per second, the extra requests time out.
- **Team B: fans -> waiting room -> checkout.** A **waiting room** (a queue) sits in front of checkout and admits fans at the rate checkout can handle, 100 per second.

The outcome on sale day follows from the designs:

- **Team A** serves 6,000 fans in the first minute (100 per second times 60 seconds) and the other **44,000 requests time out** (88 percent; simplified, retries are not modelled).
- **Team B** is not faster, but nobody is dropped and everyone gets a turn: all 50,000 fans are served in 500 seconds, **8 min 20 s**.

The cost model for the whole lesson:

> **A design is judged by how the system behaves under real forces (load, change, failure), not by which features exist.**

![Same features, two designs, very different outcome](images/01-problem.png)

## 2. Functional requirements vs architectural characteristics

- A **functional requirement** says *what* the system does (show the seat map, send the ticket by email, refund a cancelled show).
- An **architectural characteristic** (an "-ility") says *how well* it does it and under which forces (sell 50,000 tickets in a minute, keep card data safe, add a payment provider in days).

Fundamentals of Software Architecture gives three tests. An architectural characteristic:

1. specifies a consideration that is **not a feature of the domain**,
2. **influences some structural aspect** of the design,
3. is **critical or important** to the application's success.

![Sorting requirements into two columns](images/02-requirements.png)

Characteristics come in families:

| Family | Examples |
|---|---|
| Operational | availability, performance, scalability, elasticity |
| Structural | maintainability, extensibility, portability, testability |
| Cross-cutting | security, accessibility, privacy, legal |

You cannot maximize all of them: every one you support adds complexity. Keep a short list and have the stakeholders pick the **top three** in any order. For the ticket app, a reasonable top three is elasticity, security and simplicity.

![Families of architectural characteristics](images/03-families.png)

## 3. What is software architecture? Architecture vs design

Richards and Ford describe architecture with four dimensions:

- **Structure:** the architecture style (layered, microservices, ...).
- **Architectural characteristics:** the -ilities the system must support.
- **Architecture decisions:** rules the team must follow ("only the service layer may access the database").
- **Design principles:** guidelines rather than rules ("prefer asynchronous messaging between services").

![The four dimensions of software architecture](images/04-dimensions.png)

Architecture and design are not two boxes but **two ends of a spectrum**. To place a decision, ask: how many people does it affect, how long will it last, and how hard is it to undo? Naming a variable is pure design; splitting the system into services is architecture; adding a waiting room for on-sale days sits near the architecture end. This is the **Third Law of Software Architecture**: most architecture decisions are not binary but sit on a spectrum between extremes.

In this course, *software design* means the decisions about the structure of code and systems that keep future change cheap and keep the system fit for its characteristics. The tactical end is usually called design, the strategic end architecture.

![Architecture versus design is a spectrum](images/05-spectrum.png)

## 4. The role of the software architect

Richards and Ford list eight expectations of an architect: make architecture decisions; continually analyze the architecture; keep current with the latest trends; ensure compliance with decisions; diverse exposure and experience; have business domain knowledge; possess interpersonal skills; understand and navigate politics. Four are technical, four are about people and context.

![Eight expectations of an architect](images/06-architect.png)

**Technical breadth** is drawn as a knowledge triangle: the stuff you know, the stuff you know you do not know, and the stuff you do not know you do not know. Developers grow the top (depth); architects grow the middle (breadth). Knowing that a solution exists, and its trade-offs, matters more for an architect than mastering every tool.

## 5. Trade-offs: the least worst option

> **First Law of Software Architecture:** everything in software architecture is a trade-off.

Three ways to survive on-sale day, scored from 1 (poor) to 3 (good) against the top characteristics (illustrative scores):

| Option | Elasticity | Simplicity | Cost | Total |
|---|---|---|---|---|
| Scale servers up | 2 | 3 | 1 | 6 |
| Waiting room | 3 | 2 | 3 | 8 |
| Lottery | 3 | 1 | 2 | 6 |

The waiting room has the best total, but it still loses on simplicity: **no option wins every column**. Richards and Ford tell architects to aim for the *least worst* architecture, not the best one.

> **Second Law of Software Architecture:** why is more important than how.

![No option wins every column](images/07-tradeoffs.png)

## 6. Architecture decisions and ADRs

An **Architecture Decision Record (ADR)** is a short text document per decision. The basic structure has five sections, **Title, Status, Context, Decision, Consequences**, plus two the authors add: **Compliance** (how the decision is governed, manually or with fitness functions) and **Notes** (author, approval, dates). Status is typically proposed, accepted or superseded.

![An ADR for the waiting room](images/08-adr.png)

ADRs guard against three decision anti-patterns:

- **Covering Your Assets:** avoiding or deferring a decision out of fear of being wrong.
- **Groundhog Day:** the same decision is discussed again and again because nobody knows why it was made.
- **Email-Driven Architecture:** the decision is lost in an email thread nobody can find.

## 7. Code: a fitness function

Decisions drift unless something checks them. A **fitness function** is an automated check of an architectural characteristic or decision. This one enforces layering, where dependencies may only point downward (api, then service, then db):

```python
LAYER = {"api": 0, "service": 1, "db": 2}


def layer_violations(imports):
    broken = []
    for src, dst in imports:
        if LAYER[dst] < LAYER[src]:
            broken.append(f"{src} -> {dst}")
    return broken
```

With the imports `api -> service`, `service -> db` and `service -> api`, the function returns `["service -> api"]`: the service imports the api layer above it. Run in every build, the check fails the build and the layering decision cannot drift silently. Tools such as ArchUnit (Java) or import-linter (Python) do the same at scale.

![Tracing the fitness function](images/09-fitness.png)

## Self-check

1. Give two functional requirements and two architectural characteristics for an app you know. Apply the three tests to the characteristics.
2. Why did Team B survive on-sale day with the same checkout capacity as Team A? Redo the 6,000, 44,000 and 8 min 20 s calculations.
3. Name the four dimensions of software architecture and give an example of a decision and a design principle.
4. Place three decisions from your current project on the design-to-architecture spectrum. What questions did you ask?
5. What does "least worst architecture" mean, and why is there no best one?
6. Write a five-section ADR for a decision you made recently. Which anti-pattern would it have prevented?
7. What fitness function would protect the waiting-room decision?
