# Design patterns: study guide


The guide follows the arc of the video: a growing requirement with a cost model, two designs that fail, composition and the Strategy pattern (with traced code), the three pattern families, Inversion of Control and Dependency Injection, Return Early, and patterns you already use.

## 1. The problem and the cost model

An online shop notifies customers when an order is paid. Customers pick a **channel** (email, SMS, push) and a **format** (short, detailed). Product keeps adding channels and formats.

> **cost = classes we write or edit for every new requirement.**

**Idea one: one function with a branch per combination.** Three channels times two formats is six branches in a single `notify` function. Every new channel or format edits this one function, which everybody touches, and it only grows.

![The problem and the if/elif chain](images/01-problem.png)

**Idea two: a subclass per combination** (`EmailShortNotifier`, `SmsDetailedNotifier`, ...). Three channels and two formats need 6 subclasses. Add one channel (Slack) and one format (HTML) and you need 4 x 3 = **12**: six new classes for two small requests. The count multiplies.

![A subclass per combination: the count multiplies](images/02-inheritance.png)

## 2. The fix: composition and the Strategy pattern

Two design principles:

- **Identify the aspects that vary and separate them from what stays the same** (encapsulate what varies).
- **Favor composition over inheritance** ("HAS-A can be better than IS-A"). A third principle: program to an interface, not an implementation.

One `Notifier` *has* a channel and *has* a formatter. Each is a small object (or function) that can be swapped. This is the **Strategy pattern**: define a family of algorithms, encapsulate each one, and make them interchangeable.

| Channels x formats | Subclasses (c x f) | Composition (c + f) |
|---|---|---|
| 3 x 2 | 6 | 5 |
| 4 x 3 | 12 | 7 |
| 5 x 4 | 20 | 9 |

With composition a new channel is one new class, and no existing class is edited.

![Composition: classes add up instead of multiplying](images/03-strategy.png)

### The code, traced

```python
class Notifier:
    def __init__(self, channel, formatter):
        self.channel = channel
        self.formatter = formatter

    def notify(self, order):
        text = self.formatter(order)
        return self.channel(text)
```

The video runs this class with `Notifier(email, short)`: `notify({"id": 42})` returns `"email: Order 42 paid"`. Then it swaps the strategy at run time (`n.channel = sms`), and the same call returns `"sms: Order 42 paid"`. The `Notifier` code did not change. In Python a strategy can simply be a function; in Java or C# it is usually an interface with one method.

![Tracing Notifier.notify with swapped strategies](images/04-strategy-code.png)

## 3. Three families of patterns

The classic catalog (Gamma, Helm, Johnson and Vlissides, "Design Patterns", the "Gang of Four" book) sorts patterns into three families.

| Family | Question it answers | Examples |
|---|---|---|
| Creational | how objects are made | Factory Method and Abstract Factory, Singleton, Builder |
| Structural | how objects fit together | Decorator, Adapter and Facade, Composite |
| Behavioral | how objects share work | Strategy, Observer, Command, Iterator, State |

![The three families](images/05-families.png)

One example per family from the video:

- **Factory (creational):** `make_coffee("cappuccino")` returns a `Cappuccino`. The caller passes a name and gets an object; only the factory knows the concrete classes.
- **Adapter (structural):** converts one interface into the one the client expects (a UK plug into an EU socket). Neither side changes.
- **Decorator (structural):** wraps an object and keeps its interface, adding behavior around it: `retry(logged(email))` is still a channel. Behavior grows by stacking wrappers instead of writing subclasses.
- **Observer (behavioral):** an "order paid" event is published to every subscriber (receipt, stock, analytics). A new subscriber (loyalty points) just subscribes; the order code is untouched.

![Decorator: stacking wrappers with the same interface](images/06-decorator.png)

![Observer: one event, many listeners](images/07-observer.png)

## 4. Inversion of Control and Dependency Injection

If `Checkout` builds its own notifier (`self.notifier = Notifier(email, short)`), it is glued to email, and a test that runs checkout sends a real email. If it **receives** the notifier in its constructor, production wires the real one (`Checkout(Notifier(sms, short))`) and a test hands in a fake (`Checkout(FakeNotifier())`).

![Who creates the dependencies?](images/08-di.png)

Martin Fowler separates two ideas:

- **Inversion of Control (IoC)** is the broad principle: the framework calls your code, not the other way around ("don't call us, we'll call you"). Callbacks, event handlers and web frameworks calling your handlers are all IoC.
- **Dependency Injection (DI)** is one specific form of IoC for wiring objects: a separate assembler gives each object the dependencies it needs. Fowler names three styles: **constructor injection**, **setter injection** and **interface injection**.
- The alternative to DI is a **Service Locator**: a registry the object asks for its dependencies. Fowler compares both; the key difference is whether the object asks (locator) or is given (injection).

A DI container (Spring, Guice, ...) automates the assembler, but plain constructor parameters are already dependency injection.

## 5. Return Early

Nested `if`/`else` blocks hide the main path deep inside the function, and each `else` ends up far from its `if`:

```python
def ship(order):
    if order["paid"]:
        if order["in_stock"]:
            if order["address"]:
                return "shipped"
            else:
                return "no address"
        else:
            return "out of stock"
    else:
        return "not paid"
```

Return Early flips each test into a **guard clause** that returns at once. The nesting depth goes from 3 to 1, and the happy path is the last line at the left margin:

```python
def ship(order):
    if not order["paid"]:
        return "not paid"
    if not order["in_stock"]:
        return "out of stock"
    if not order["address"]:
        return "no address"
    return "shipped"
```

A refactor must not change behavior: the lesson runs both versions on all 8 combinations of inputs and they return the same value every time.

![Nested ifs versus guard clauses](images/09-return-early.png)

## 6. Real world: patterns you already use

| Pattern | Python example |
|---|---|
| Strategy | `sorted(users, key=by_age)`: the key function is a strategy |
| Iterator | `for song in playlist:` works on any object with `__iter__` and `__next__` |
| Decorator | `io.BufferedReader(io.FileIO(path))` adds buffering and keeps the file interface |
| Observer | `logger.addHandler(handler)`: one log call, every handler reacts |

![Patterns in the Python standard library](images/10-real-world.png)

## Self-check

1. With 5 channels and 4 formats, how many classes does the subclass-per-combination design need, and how many does composition need?
2. State the three design principles from this lesson and point to where each appears in the `Notifier` class.
3. Classify these patterns into the three families: Adapter, Builder, Command, Decorator, Iterator, Singleton.
4. What is the difference between Decorator and Adapter? Both wrap an object.
5. Explain IoC and DI in one sentence each. Is a DI container needed for dependency injection?
6. Why is constructor injection easier to test than a class that creates its own dependencies?
7. Rewrite a function from your own code with guard clauses. How do you prove that behavior did not change?
