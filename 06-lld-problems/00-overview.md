← [Concurrency](../05-concurrency.md) | [Next: Parking Lot →](01-parking-lot.md)

# Section 6 — Real-World LLD Problems

Low-Level Design (LLD) interviews test your ability to translate business requirements into scalable, maintainable code. This section walks through 18 problems organized by difficulty, with a systematic approach to solving any LLD challenge.

## How to Approach Any LLD Problem

### Step-by-Step Framework

**1. Requirements Clarification (5 minutes)**
- What are the core user actions?
- What constraints exist (scale, time, concurrency)?
- What failure modes matter?
- Clarify ambiguities with the interviewer

**2. Entity Identification**
- Extract nouns → candidate classes (User, Order, Payment)
- Extract verbs → candidate methods (create, cancel, process)
- Identify relationships (1:1, 1:N, M:N)

**3. Class Design**
- Define responsibilities (single, focused)
- Establish relationships (composition, inheritance)
- Identify key attributes and state

**4. Core API Definition**
- Write method signatures first
- Specify return types and exceptions
- Handle edge cases in method contracts

**5. Implementation**
- Code the most critical classes first
- Build core workflows end-to-end
- Add error handling and validation

**6. Extensibility Planning**
- How would the design handle new features?
- What patterns support future changes?
- Where are the extension points?

**7. Concurrency & Scale**
- Identify shared mutable state
- Apply locking, atomic operations, queues
- Consider race conditions and deadlocks

### Template for Every Problem

```
## Requirements
### Functional Requirements
- Feature A
- Feature B

### Non-Functional Requirements
- Scalability
- Latency
- Consistency

## Domain Modeling
### Entities
### Relationships

## Class Diagram
[ASCII or conceptual description]

## Implementation
[Key classes with code]

## Design Patterns Applied
- Pattern 1: reason
- Pattern 2: reason

## Concurrency Concerns
- Thread-safety approach
- Locking strategy

## Extensibility
- How to add new features
- Plugin points

## Tradeoffs
- Choice A vs Choice B
- Why we chose Choice A

## Common Follow-up Questions
- Q1: How would you...?
- Q2: What if scale increased...?
```

## Problem Difficulty Tiers

### Tier 1 — Full Depth (8 problems)

| # | Problem | Key Patterns | Key Challenges | File |
|---|---------|--------------|----------------|------|
| 1 | Parking Lot | Strategy, State, Factory | Multi-level, vehicle types, pricing, concurrency | [01-parking-lot.md](01-parking-lot.md) |
| 2 | Elevator System | State, Command, Strategy | Scheduling algorithms, multiple cars, concurrency | [02-elevator.md](02-elevator.md) |
| 3 | BookMyShow | Strategy, Observer, State | Seat locking, concurrent bookings, payment | [03-bookmyshow.md](03-bookmyshow.md) |
| 4 | Splitwise | Strategy, Composite | Debt simplification, expense splitting, graph algorithms | [04-splitwise.md](04-splitwise.md) |
| 5 | Notification System | Observer, Strategy, Chain of Responsibility | Multi-channel delivery, templates, rate limiting | [05-notification-system.md](05-notification-system.md) |
| 6 | Rate Limiter | Strategy (Token Bucket, Sliding Window) | Algorithm trade-offs, precision, distributed | [06-rate-limiter.md](06-rate-limiter.md) |
| 7 | Cache System | Strategy (LRU, LFU), Proxy | Eviction policies, O(1) operations, thread-safety | [07-cache-system.md](07-cache-system.md) |
| 8 | Food Delivery App | State, Observer, Strategy | Real-time tracking, order lifecycle, matching | [08-food-delivery.md](08-food-delivery.md) |

### Tier 2 — Detailed (6 problems)

| # | Problem | Key Patterns | Key Challenges | File |
|---|---------|--------------|----------------|------|
| 9 | Ride Sharing App | State, Observer, Strategy | Driver matching, dynamic pricing, real-time | [09-ride-sharing.md](09-ride-sharing.md) |
| 10 | ATM | State, Command | Transaction safety, concurrency, card + cash handling | [10-atm.md](10-atm.md) |
| 11 | Logging Framework | Chain of Responsibility, Strategy, Singleton | Log levels, multiple handlers, formatting | [11-logging-framework.md](11-logging-framework.md) |
| 12 | Online Shopping Cart | State, Strategy, Observer | Inventory, pricing rules, checkout flow | [12-shopping-cart.md](12-shopping-cart.md) |
| 13 | Chess | State, Strategy, Composite | Move validation, game rules, piece hierarchy | [13-chess.md](13-chess.md) |
| 14 | Kafka-like Message Queue | Producer-Consumer, Observer | Partitions, consumer groups, ordering | [14-kafka-queue.md](14-kafka-queue.md) |

### Tier 3 — Concise + Extensible (4 problems)

| # | Problem | Key Patterns | Key Challenges | File |
|---|---------|--------------|----------------|------|
| 15 | Tic Tac Toe | State, Strategy | Game loop, win detection, extensibility | [15-tic-tac-toe.md](15-tic-tac-toe.md) |
| 16 | Snake and Ladder | State, Command | Board generation, game mechanics, dice | [16-snake-and-ladder.md](16-snake-and-ladder.md) |
| 17 | File Storage System | Composite, Strategy, Proxy | Tree structure, permissions, search | [17-file-storage.md](17-file-storage.md) |
| 18 | Multiplayer Game Lobby | State, Observer, Mediator | Matchmaking, room management, chat | [18-game-lobby.md](18-game-lobby.md) |

## Common Interviewer Expectations by Problem Type

**State Management Problems** (Elevator, ATM)
- Clear state transitions and explicit State pattern
- Handling of invalid transitions (what if elevator tries to go up from top floor?)
- Proper encapsulation of state logic

**Booking & Reservation Systems** (BookMyShow, Food Delivery)
- Concurrency and atomicity of reservations
- Race condition handling for limited inventory
- Clean separation of booking logic from payment

**Calculation & Splitting** (Splitwise)
- Graph algorithms for debt simplification
- Clean domain model representing transactions
- Edge cases: circular debts, multiple currencies

**Infrastructure Components** (Rate Limiter, Cache, Kafka Queue)
- Performance characteristics: time and space complexity
- Data structure choices and trade-offs
- Algorithmic correctness under edge cases

**Games** (Chess, Tic Tac Toe, Snake & Ladder)
- Clean OOP with proper encapsulation
- Game rule enforcement without leaking logic
- Extensibility for new rules or variants

## How to Practice

**Timed Design Sprint** (45 minutes)
1. Requirements (5 min): Write down constraints
2. Domain Model (10 min): Draw entities and relationships
3. Class Design (15 min): Define classes and APIs
4. Implementation (10 min): Code the critical path
5. Review (5 min): Check for patterns and extensibility

**Deliberate Practice Loop**
- Solve problem from scratch (no peeking)
- Build end-to-end core workflow first
- Compare your solution with reference
- Identify what you missed or did better
- Explain your design out loud to catch gaps

**Progressive Difficulty**
- Start with Tier 3 (concise problems) to build rhythm
- Move to Tier 2 (detailed patterns) to deepen design
- Attack Tier 1 (full depth) for interview confidence

## Section Summary

**ELI10**: LLD problems ask "How would you build X?" You design classes, methods, and interactions that work correctly, remain extensible, and handle edge cases.

**Interview Perspective**: Interviewers value clear thinking (ask clarifying questions), systematic design (follow a framework), pragmatic trade-offs (explain your choices), and clean code (demonstrate fundamentals).

**Common Mistakes**
- Jumping to code without requirements clarification
- Over-engineering for hypothetical scale
- Ignoring concurrency in shared-state systems
- Rigid designs that break with small requirement changes
- Not discussing tradeoffs

**Mental Model**: Think of LLD as translating a real-world domain into object-oriented code. Entities become classes, processes become methods, and relationships become references. Good design balances simplicity with extensibility.

**Revision Checklist**
- [ ] Do I follow a consistent framework for every problem?
- [ ] Do I ask clarifying questions before designing?
- [ ] Are my requirements clearly documented (functional + non-functional)?
- [ ] Have I identified all major entities?
- [ ] Are class responsibilities single and focused?
- [ ] Have I considered concurrency where needed?
- [ ] Are design patterns applied with purpose (not forced)?
- [ ] Have I considered edge cases?
- [ ] Is my code readable and maintainable?
- [ ] Can I explain every design decision and its tradeoff?

---

← [Concurrency](../05-concurrency.md) | [Next: Parking Lot →](01-parking-lot.md)
