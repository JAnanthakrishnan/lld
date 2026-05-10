← [OOD Deep Dive](../03-ood-deep-dive.md) | [Next: Creational Patterns →](01-creational.md)

# Section 4.0 — Design Patterns Overview

> **"A design pattern is a recurring solution to a recurring problem in a recurring context."**
> — But more importantly: a pattern is a NAME for a design decision you've probably already made instinctively.

---

## What Design Patterns Actually Are

Design patterns are NOT:
- Magic recipes to memorize and apply
- The only way to solve problems
- Required in every design
- A sign of seniority (overusing them is a sign of insecurity)

Design patterns ARE:
- **Vocabulary** — shared names for common solutions
- **Tradeoff documentation** — each pattern has known costs and benefits
- **Decision shortcuts** — if you recognize the problem shape, you can skip re-deriving the solution
- **Communication tools** — "I used Observer here" is faster than explaining the whole mechanism

## How to Think About Patterns in Interviews

### The Pattern Derivation Mindset

**Never say**: "I'll use the Strategy pattern here."
**Instead say**: "I notice we have multiple algorithms that vary independently from the class that uses them. This suggests I should extract them behind a common interface — this is essentially the Strategy pattern."

This shows you're **deriving** the pattern from the problem, not **applying** it from memory.

### The Three Questions

Before using any pattern, ask yourself:

1. **What problem does this solve?** (If you can't name the problem, you don't need the pattern)
2. **What's the simpler alternative?** (If a dict or a function works, use that instead)
3. **What does this cost me?** (More classes? More indirection? More complexity?)

---

## Pattern Catalog Quick Reference

### Creational Patterns — "How objects get created"

| Pattern | Problem It Solves | When to Use | Python Idiom |
|---------|-------------------|-------------|--------------|
| **Singleton** | Need exactly one instance globally | Config, connection pools, loggers | Module-level instance or `__new__` |
| **Factory Method** | Subclasses decide which class to instantiate | When creation logic varies by type | `@classmethod` or standalone function |
| **Abstract Factory** | Families of related objects | Themed UI, cross-platform, DB dialects | Protocol + factory functions |
| **Builder** | Complex object construction with many optional params | Objects with 5+ optional fields | `dataclass` + fluent builder |
| **Prototype** | Create objects by cloning existing ones | When creation is expensive | `copy.deepcopy()` |

### Structural Patterns — "How objects are composed"

| Pattern | Problem It Solves | When to Use | Python Idiom |
|---------|-------------------|-------------|--------------|
| **Adapter** | Incompatible interfaces need to work together | Integrating third-party libraries | Wrapper class or function |
| **Bridge** | Decouple abstraction from implementation | When both vary independently | Composition with Protocol |
| **Composite** | Treat individual objects and groups uniformly | Tree structures (UI, file systems) | Recursive data structures |
| **Decorator** | Add behavior dynamically without subclassing | Logging, caching, auth wrappers | `functools.wraps` or class wrapper |
| **Facade** | Simplify a complex subsystem | Providing a clean API over messy internals | High-level class delegating to subsystems |
| **Flyweight** | Share common state to save memory | Large numbers of similar objects | `__slots__`, shared instances, interning |
| **Proxy** | Control access to an object | Lazy loading, access control, caching | `__getattr__` delegation |

### Behavioral Patterns — "How objects communicate"

| Pattern | Problem It Solves | When to Use | Python Idiom |
|---------|-------------------|-------------|--------------|
| **Observer** | One-to-many dependency notification | Event systems, UI updates, pub/sub | Callback lists, `signal` libraries |
| **Strategy** | Swap algorithms at runtime | Multiple ways to do the same thing | Functions or Protocol implementations |
| **State** | Object behavior changes based on internal state | Order lifecycle, game states, workflows | Enum + dispatch or state classes |
| **Command** | Encapsulate a request as an object | Undo/redo, task queues, macro recording | Callable objects, closures |
| **Chain of Responsibility** | Pass request along a chain of handlers | Middleware, validation, event processing | List of handlers with `next` |
| **Mediator** | Reduce chaotic dependencies between objects | Chat rooms, air traffic control | Central coordinator class |
| **Memento** | Capture and restore object state | Undo, snapshots, save games | `dataclass` snapshot + history stack |
| **Template Method** | Define algorithm skeleton, let subclasses fill steps | Frameworks, ETL pipelines | ABC with concrete + abstract methods |
| **Visitor** | Add operations to objects without changing them | Compilers, AST walkers, exporters | Double dispatch, `functools.singledispatch` |
| **Iterator** | Sequential access without exposing internals | Custom collections | `__iter__` + `__next__`, generators |
| **Interpreter** | Evaluate sentences in a language | DSLs, expression parsers, rule engines | Recursive descent, AST evaluation |

### Concurrency Patterns — "How objects coordinate in parallel"

| Pattern | Problem It Solves | When to Use | Python Idiom |
|---------|-------------------|-------------|--------------|
| **Producer-Consumer** | Decouple data production from processing | Task queues, event processing | `queue.Queue`, `asyncio.Queue` |
| **Thread Pool** | Manage a fixed set of worker threads | Parallel I/O, batch processing | `concurrent.futures.ThreadPoolExecutor` |
| **Read-Write Lock** | Allow concurrent reads, exclusive writes | Caches, shared state | `threading.RLock` or custom RWLock |
| **Future/Promise** | Represent a value that will be available later | Async operations, parallel tasks | `concurrent.futures.Future`, `asyncio.Task` |
| **Reactor** | Handle multiple I/O sources with single thread | Event-driven servers | `asyncio` event loop, `selectors` |
| **Actor Model** | Isolated actors communicate via messages | Distributed systems, game entities | `multiprocessing` + queues |
| **Event Loop** | Cooperative multitasking | Async I/O, GUI frameworks | `asyncio.run()`, `uvloop` |
| **CQRS** | Separate read and write models | Read-heavy systems, event sourcing | Separate read/write repositories |
| **Pub/Sub** | Decouple publishers from subscribers | Event-driven architecture, notifications | `asyncio.Queue` fan-out, Redis Pub/Sub |

---

## Pattern Decision Flowchart

```
START: What problem are you solving?
│
├─ "I need to create objects"
│   ├─ "Only one instance ever" ──────────────── Singleton
│   ├─ "Type decided at runtime" ────────────── Factory Method
│   ├─ "Family of related objects" ──────────── Abstract Factory
│   ├─ "Complex construction, many params" ──── Builder
│   └─ "Clone existing object" ──────────────── Prototype
│
├─ "I need to structure/compose objects"
│   ├─ "Incompatible interfaces" ────────────── Adapter
│   ├─ "Abstraction + implementation vary" ──── Bridge
│   ├─ "Tree structure, uniform treatment" ──── Composite
│   ├─ "Add behavior without subclassing" ───── Decorator
│   ├─ "Simplify complex subsystem" ─────────── Facade
│   ├─ "Too many similar objects (memory)" ──── Flyweight
│   └─ "Control access to an object" ────────── Proxy
│
├─ "I need objects to communicate"
│   ├─ "Notify many when one changes" ───────── Observer
│   ├─ "Swap algorithm at runtime" ──────────── Strategy
│   ├─ "Behavior changes with state" ────────── State
│   ├─ "Encapsulate action as object" ───────── Command
│   ├─ "Chain of handlers processes request" ── Chain of Responsibility
│   ├─ "Reduce N-to-N to N-to-1" ───────────── Mediator
│   ├─ "Save and restore state" ─────────────── Memento
│   ├─ "Algorithm skeleton with variable steps" Template Method
│   ├─ "Add operations without changing class" ─ Visitor
│   ├─ "Iterate custom collection" ──────────── Iterator
│   └─ "Parse/evaluate a language" ──────────── Interpreter
│
└─ "I need concurrent coordination"
    ├─ "Decouple production from consumption" ── Producer-Consumer
    ├─ "Manage worker threads/processes" ──────── Thread Pool
    ├─ "Concurrent reads, exclusive writes" ──── Read-Write Lock
    ├─ "Represent future result" ─────────────── Future/Promise
    ├─ "Handle many I/O sources" ─────────────── Reactor
    ├─ "Isolated actors, message passing" ─────── Actor Model
    ├─ "Cooperative multitasking" ─────────────── Event Loop
    ├─ "Separate read/write models" ──────────── CQRS
    └─ "Decouple publishers/subscribers" ──────── Pub/Sub
```

---

## How to Recognize Patterns in Interviews

| If the interviewer says... | Think about... |
|---------------------------|---------------|
| "What if we need to support different types of X?" | Strategy or Factory |
| "How would you add new behavior without modifying existing code?" | Decorator or Strategy |
| "What happens when X changes and Y needs to know?" | Observer |
| "This object goes through different stages" | State |
| "We need to undo/redo operations" | Command + Memento |
| "Simplify this complex API" | Facade |
| "Multiple validators/handlers in sequence" | Chain of Responsibility |
| "Handle thousands of concurrent connections" | Reactor / Event Loop |
| "Process tasks asynchronously" | Producer-Consumer + Thread Pool |

---

## How to Derive Patterns Naturally (The Derivation Method)

Instead of memorizing patterns, follow this process:

1. **Start with the simplest possible solution** (usually if/elif or a dictionary)
2. **Identify the pain point** (what changes frequently? what's duplicated? what's hard to test?)
3. **Apply a design principle** (SRP, OCP, DIP) to fix the pain
4. **Recognize the shape** — you've just derived a pattern!

### Example: Deriving Strategy Pattern

```python
# Step 1: Simplest solution
class ShippingCalculator:
    def calculate(self, weight: float, method: str) -> float:
        if method == "ground":
            return weight * 1.5
        elif method == "air":
            return weight * 3.0
        elif method == "express":
            return weight * 5.0 + 10.0
        # Adding a new method = modifying this class (OCP violation)

# Step 2: Pain point — every new shipping method requires modifying this class

# Step 3: Apply OCP — make it open for extension, closed for modification

# Step 4: Extract the varying part behind an interface
from typing import Protocol

class ShippingStrategy(Protocol):
    def calculate(self, weight: float) -> float: ...

class GroundShipping:
    def calculate(self, weight: float) -> float:
        return weight * 1.5

class AirShipping:
    def calculate(self, weight: float) -> float:
        return weight * 3.0

class ShippingCalculator:
    def __init__(self, strategy: ShippingStrategy) -> None:
        self._strategy = strategy
    
    def calculate(self, weight: float) -> float:
        return self._strategy.calculate(weight)

# Step 5: Recognize — this IS the Strategy pattern!
# You didn't memorize it; you derived it from a real problem.
```

---

## Patterns to Know Cold vs Patterns to Know Conceptually

### Must implement fluently (asked in 80%+ of LLD interviews):
1. **Strategy** — the most common pattern in LLD interviews
2. **Observer** — event-driven systems
3. **Factory Method** — object creation
4. **Singleton** — shared resources
5. **Decorator** — adding behavior
6. **State** — lifecycle management

### Should understand well (asked in 30-50% of interviews):
7. **Builder** — complex construction
8. **Command** — action encapsulation
9. **Chain of Responsibility** — middleware/validation
10. **Facade** — API simplification
11. **Adapter** — integration
12. **Composite** — tree structures

### Good to know conceptually (asked occasionally):
13. **Proxy** — access control
14. **Bridge** — abstraction separation
15. **Template Method** — algorithm framework
16. **Mediator** — coordination
17. **Memento** — state snapshots
18-23. All concurrency patterns

---

## Section 4.0 — Summary

### ELI10 Summary

Design patterns are like cooking recipes: 
- Each recipe solves a specific cooking problem (how to make bread rise, how to thicken a sauce)
- You don't need to know every recipe — just the ones for what you cook regularly
- The best chefs don't follow recipes blindly — they understand WHY each step exists
- Sometimes the simplest approach (boiling water) is better than a fancy technique

### Interview Perspective

Interviewers want to see:
- You can **recognize** when a pattern fits (not force it)
- You can **derive** the pattern from the problem (not recite it)
- You can **explain the tradeoff** (what does this pattern cost?)
- You know **Pythonic alternatives** (sometimes a function is better than a class)

### Mental Model

```
PROBLEM → PRINCIPLE → PATTERN

"Multiple shipping methods" → "Open for extension" → Strategy
"Object with many states"  → "Single responsibility" → State
"Notify on changes"        → "Low coupling"         → Observer
```

### Revision Checklist

- [ ] Can I name the 4 categories of design patterns?
- [ ] Can I identify the top 6 patterns I must know cold?
- [ ] Can I derive Strategy pattern from a problem (not from memory)?
- [ ] Can I explain when NOT to use a pattern?
- [ ] Can I list the Pythonic alternative for at least 3 patterns?
- [ ] Can I use the decision flowchart to pick a pattern for a given problem?
- [ ] Can I explain the difference between Strategy and State?
- [ ] Can I explain the difference between Decorator and Proxy?
- [ ] Can I explain the difference between Factory Method and Abstract Factory?
- [ ] Do I start with the simplest solution before reaching for patterns?

---

← [OOD Deep Dive](../03-ood-deep-dive.md) | [Next: Creational Patterns →](01-creational.md)
