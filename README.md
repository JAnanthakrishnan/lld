# Low Level System Design — Python Interview Master Reference

> **A comprehensive, interview-focused LLD masterclass for senior software engineering interviews (Amazon-style)**
> **Language: Python 3.11+ exclusively**
> **Last updated: May 2026**

---

## What This Is

This is a complete learning artefact — a single source of truth for revising Low Level Design concepts deeply, intuitively, and practically. It is designed for engineers who already know Python well, have software engineering experience, and want to strengthen their design intuition, architectural thinking, concurrency understanding, and interview articulation.

## Philosophy

- **Intuition over memorization** — Every concept is derived from first principles
- **"Why" over "what"** — Understanding motivation matters more than knowing definitions
- **Pain-first teaching** — Problems are presented before solutions; patterns are derived, not dictated
- **Production realism** — Examples reflect real systems, not textbook toys
- **Python-native** — Idiomatic Python 3.11+, type hints everywhere, no Java/C++ translations
- **Interview rigor** — Every section includes interviewer perspective, common traps, and articulation guidance

## Conventions Used Throughout

- All code uses **Python 3.11+** with full type hints
- `dataclasses`, `Protocol`, `ABC` used where appropriate
- `asyncio` used for async examples
- `threading` / `multiprocessing` used for concurrency examples
- Every major section ends with:
  - **ELI10** — Explain Like I'm 10
  - **Interview Perspective** — What interviewers look for
  - **Common Mistakes** — What candidates get wrong
  - **Mental Model** — Intuition anchors
  - **Revision Checklist** — Quick self-test before interviews

---

## Table of Contents

### Foundations & Principles

| # | Section | File | Description |
|---|---------|------|-------------|
| 1 | **Foundations of Low Level Design** | [01-foundations.md](01-foundations.md) | What LLD is, how it differs from HLD/architecture, how interviewers evaluate, core tradeoffs, cohesion/coupling, composition vs inheritance, interfaces, duck typing, Protocols, ABCs, encapsulation, polymorphism, dependency management, domain modeling, UML basics, thinking in objects |
| 2 | **Software Design Principles** | [02-design-principles.md](02-design-principles.md) | SOLID (deep dive into each), DRY, KISS, YAGNI, Separation of Concerns, Law of Demeter, Composition over Inheritance, Principle of Least Astonishment, Immutability, Defensive Programming — 14 principles fully treated |
| 3 | **Object-Oriented Design Deep Dive** | [03-ood-deep-dive.md](03-ood-deep-dive.md) | Class relationships, aggregation vs composition, entity vs value objects, rich vs anemic models, DTOs, builders, fluent APIs, invariants, state management, Python-specific: dataclasses, attrs, pydantic, descriptors, properties, metaclasses, mixins, Protocols |

### Design Patterns

| # | Section | File | Description |
|---|---------|------|-------------|
| 4.0 | **Patterns Overview** | [04-design-patterns/00-overview.md](04-design-patterns/00-overview.md) | Pattern catalog, decision flowchart, how to recognize and derive patterns |
| 4.1 | **Creational Patterns** | [04-design-patterns/01-creational.md](04-design-patterns/01-creational.md) | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| 4.2 | **Structural Patterns** | [04-design-patterns/02-structural.md](04-design-patterns/02-structural.md) | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| 4.3 | **Behavioral Patterns** | [04-design-patterns/03-behavioral.md](04-design-patterns/03-behavioral.md) | Observer, Strategy, State, Command, Chain of Responsibility, Mediator, Memento, Template Method, Visitor, Iterator, Interpreter |
| 4.4 | **Concurrency Patterns** | [04-design-patterns/04-concurrency.md](04-design-patterns/04-concurrency.md) | Producer-Consumer, Thread Pool, Read-Write Lock, Future/Promise, Reactor, Actor Model, Event Loop, CQRS, Pub/Sub |

### Concurrency & Runtime

| # | Section | File | Description |
|---|---------|------|-------------|
| 5 | **Concurrency, Async, Parallelism & Python Runtime** | [05-concurrency.md](05-concurrency.md) | Process vs thread, GIL deep dive, asyncio internals, async/await, coroutines, event loops, FastAPI concurrency model, uvicorn/gunicorn, threading vs multiprocessing vs async decision matrix, synchronization primitives, race conditions, deadlocks, timeline diagrams |

### Real-World Problems

| # | Section | File | Description |
|---|---------|------|-------------|
| 6 | **LLD Problems Overview** | [06-lld-problems/00-overview.md](06-lld-problems/00-overview.md) | Problem approach template, difficulty tiers, common interviewer expectations |

#### Tier 1 — Full Depth

| Problem | File |
|---------|------|
| Parking Lot | [06-lld-problems/01-parking-lot.md](06-lld-problems/01-parking-lot.md) |
| Elevator System | [06-lld-problems/02-elevator.md](06-lld-problems/02-elevator.md) |
| BookMyShow | [06-lld-problems/03-bookmyshow.md](06-lld-problems/03-bookmyshow.md) |
| Splitwise | [06-lld-problems/04-splitwise.md](06-lld-problems/04-splitwise.md) |
| Notification System | [06-lld-problems/05-notification-system.md](06-lld-problems/05-notification-system.md) |
| Rate Limiter | [06-lld-problems/06-rate-limiter.md](06-lld-problems/06-rate-limiter.md) |
| Cache System | [06-lld-problems/07-cache-system.md](06-lld-problems/07-cache-system.md) |
| Food Delivery App | [06-lld-problems/08-food-delivery.md](06-lld-problems/08-food-delivery.md) |

#### Tier 2 — Detailed

| Problem | File |
|---------|------|
| Ride Sharing App | [06-lld-problems/09-ride-sharing.md](06-lld-problems/09-ride-sharing.md) |
| ATM | [06-lld-problems/10-atm.md](06-lld-problems/10-atm.md) |
| Logging Framework | [06-lld-problems/11-logging-framework.md](06-lld-problems/11-logging-framework.md) |
| Online Shopping Cart | [06-lld-problems/12-shopping-cart.md](06-lld-problems/12-shopping-cart.md) |
| Chess | [06-lld-problems/13-chess.md](06-lld-problems/13-chess.md) |
| Kafka-like Message Queue | [06-lld-problems/14-kafka-queue.md](06-lld-problems/14-kafka-queue.md) |

#### Tier 3 — Concise + Extensible

| Problem | File |
|---------|------|
| Tic Tac Toe | [06-lld-problems/15-tic-tac-toe.md](06-lld-problems/15-tic-tac-toe.md) |
| Snake and Ladder | [06-lld-problems/16-snake-and-ladder.md](06-lld-problems/16-snake-and-ladder.md) |
| File Storage System | [06-lld-problems/17-file-storage.md](06-lld-problems/17-file-storage.md) |
| Multiplayer Game Lobby | [06-lld-problems/18-game-lobby.md](06-lld-problems/18-game-lobby.md) |

### Interview & Reference

| # | Section | File | Description |
|---|---------|------|-------------|
| 7 | **Interview Strategy** | [07-interview-strategy.md](07-interview-strategy.md) | How to approach LLD interviews, communication strategy, time management, Amazon-specific guidance, recovery strategies, strong vs weak examples |
| — | **Appendix** | [appendix.md](appendix.md) | Quick reference tables, pattern decision flowchart, concurrency decision matrix, complete revision checklist |

---

## Suggested Learning Path

### If you have **1 week**:
1. [Foundations](01-foundations.md) (Day 1)
2. [Design Principles](02-design-principles.md) (Day 2)
3. [Design Patterns — Creational + Structural](04-design-patterns/01-creational.md) (Day 3)
4. [Design Patterns — Behavioral](04-design-patterns/03-behavioral.md) (Day 4)
5. [Concurrency](05-concurrency.md) (Day 5)
6. [LLD Problems — Tier 1](06-lld-problems/) (Day 6-7)

### If you have **3 days**:
1. [Design Principles](02-design-principles.md) + [Patterns Overview](04-design-patterns/00-overview.md) (Day 1)
2. [Concurrency](05-concurrency.md) + [Interview Strategy](07-interview-strategy.md) (Day 2)
3. [LLD Problems — Top 5](06-lld-problems/) (Day 3)

### If you have **1 day**:
1. [Appendix — Quick Reference](appendix.md) + [Interview Strategy](07-interview-strategy.md) + 2-3 LLD Problems

---

## How to Use This Reference

- **First pass**: Read sections 1-3 sequentially to build foundations
- **Deep study**: Work through design patterns (Section 4) with hands-on coding
- **Practice**: Solve LLD problems (Section 6) under timed conditions (45 min each)
- **Review**: Use revision checklists at the end of each section
- **Day-before**: Read the [Appendix](appendix.md) quick reference and [Interview Strategy](07-interview-strategy.md)

---

*Built for engineers who want to derive solutions during interviews, not memorize patterns mechanically.*
