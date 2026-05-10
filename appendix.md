# Appendix — Quick Reference & Cheat Sheets

> One-page summaries for last-minute revision before interviews.

---

## A. Design Pattern Decision Flowchart

```
Need to create objects?
├── One instance only? → Singleton
├── Family of related objects? → Abstract Factory
├── Complex object step-by-step? → Builder
├── Choose subclass at runtime? → Factory Method
└── Clone existing object? → Prototype

Need to compose/structure objects?
├── Tree/hierarchy? → Composite
├── Add behavior without subclassing? → Decorator
├── Simplify a complex subsystem? → Facade
├── Incompatible interface? → Adapter
├── Control access? → Proxy
├── Decouple abstraction from impl? → Bridge
└── Share fine-grained objects? → Flyweight

Need to manage behavior/communication?
├── React to state changes? → Observer
├── Object behavior changes with state? → State
├── Swap algorithms at runtime? → Strategy
├── Sequence of handlers? → Chain of Responsibility
├── Encapsulate action as object? → Command
├── Traverse collection uniformly? → Iterator
├── Centralize complex interactions? → Mediator
├── Save/restore state? → Memento
├── Define a skeleton algorithm? → Template Method
└── Add operations to class hierarchy? → Visitor
```

## B. Pattern → Problem Mapping

| Pattern | LLD Problems Where It Appears |
|---------|-------------------------------|
| **Strategy** | Parking Lot (pricing), Rate Limiter (algorithms), Cache (eviction), Food Delivery (assignment), Ride Sharing (matching/pricing) |
| **State** | Elevator (movement), Food Delivery (order), ATM (machine state), BookMyShow (booking flow) |
| **Observer** | Notification System, Elevator (floor arrival), Ride Sharing (driver updates), Game Lobby (room events) |
| **Factory** | Notification System (channel factory), Logging (handler factory), Cache (eviction policy) |
| **Builder** | Parking Lot (lot construction), Notification (message builder) |
| **Singleton** | Logging Framework, Cache System, Rate Limiter |
| **Command** | Chess (move undo), Elevator (floor requests), Shopping Cart (actions) |
| **Decorator** | Cache (TTL wrapping), Logging (handler decoration), Rate Limiter (layered) |
| **Chain of Responsibility** | Logging (log levels), Rate Limiter (multi-layer), Notification (fallback channels) |
| **Composite** | File Storage (directory tree), Splitwise (group structure) |
| **Template Method** | ATM (transaction flow), Food Delivery (order processing) |
| **Mediator** | Elevator (controller), Game Lobby (lobby service), Ride Sharing (dispatch) |
| **Proxy** | Cache (access control), File Storage (permission checks) |
| **Iterator** | Snake & Ladder (player turns), Chess (board traversal) |

## C. SOLID Quick Reference

| Principle | One-Liner | Violation Smell | Fix |
|-----------|-----------|-----------------|-----|
| **S**ingle Responsibility | One class, one reason to change | God class, 500+ line class | Extract classes by responsibility |
| **O**pen/Closed | Extend behavior without modifying source | `if/elif` chains for types | Strategy/Template Method pattern |
| **L**iskov Substitution | Subtypes must be substitutable | Override that throws exception | Redesign hierarchy, use composition |
| **I**nterface Segregation | No client depends on unused methods | Empty method implementations | Split into focused Protocols |
| **D**ependency Inversion | Depend on abstractions, not concretions | `import ConcreteClass` in business logic | Inject via Protocol/ABC |

## D. Python OOD Cheat Sheet

### Dataclass vs NamedTuple vs attrs vs Pydantic

| Feature | `@dataclass` | `NamedTuple` | `attrs` | `Pydantic` |
|---------|-------------|--------------|---------|------------|
| **Mutability** | Mutable (default) | Immutable | Both | Mutable |
| **Validation** | None | None | Validators | Rich validation |
| **Performance** | Good | Best | Good | Slower (v1) |
| **Serialization** | Manual | Tuple unpacking | Manual | Built-in JSON |
| **Use case** | Domain entities | Value objects | Complex models | API boundaries |
| **Interview pick** | ✅ Default choice | Value objects | Skip | Skip |

### Protocol vs ABC

```python
# Protocol — structural (duck) typing, no inheritance needed
class Notifier(Protocol):
    def send(self, msg: str) -> bool: ...

# ABC — nominal typing, forces inheritance
class Notifier(ABC):
    @abstractmethod
    def send(self, msg: str) -> bool: ...
```

| Aspect | Protocol | ABC |
|--------|----------|-----|
| Inheritance required | No | Yes |
| Runtime checking | No (unless @runtime_checkable) | Yes |
| When to use | Flexible interfaces, 3rd-party compat | Enforce contract, template methods |
| Interview default | ✅ Prefer for Strategy/Observer | Use for Template Method |

### Thread Safety Patterns

```python
import threading
from collections import OrderedDict

# Pattern 1: Lock per resource
class SafeCounter:
    def __init__(self):
        self._count = 0
        self._lock = threading.Lock()
    
    def increment(self) -> int:
        with self._lock:
            self._count += 1
            return self._count

# Pattern 2: RLock for reentrant methods
class SafeCache:
    def __init__(self):
        self._data: OrderedDict[str, str] = OrderedDict()
        self._lock = threading.RLock()
    
    def get_or_compute(self, key: str, factory) -> str:
        with self._lock:
            if key not in self._data:
                self._data[key] = factory()  # may call get() internally
            return self._data[key]

# Pattern 3: Event for signaling
stop_event = threading.Event()
def worker():
    while not stop_event.is_set():
        stop_event.wait(timeout=1.0)  # check every second

# Pattern 4: Condition for producer-consumer
class BoundedBuffer:
    def __init__(self, capacity: int):
        self._buffer: list = []
        self._capacity = capacity
        self._cond = threading.Condition()
    
    def put(self, item):
        with self._cond:
            while len(self._buffer) >= self._capacity:
                self._cond.wait()
            self._buffer.append(item)
            self._cond.notify()
    
    def get(self):
        with self._cond:
            while not self._buffer:
                self._cond.wait()
            item = self._buffer.pop(0)
            self._cond.notify()
            return item
```

## E. Concurrency Decision Matrix

| Scenario | Tool | Why |
|----------|------|-----|
| Shared mutable state | `threading.Lock` | Mutual exclusion |
| Read-heavy, write-rare | `threading.RLock` or `ReadWriteLock` | Allow concurrent reads |
| Producer-consumer | `queue.Queue` or `Condition` | Built-in blocking |
| Periodic tasks | `threading.Timer` or `sched` | Scheduled execution |
| I/O-bound concurrency | `asyncio` | No thread overhead |
| CPU-bound parallelism | `multiprocessing` | Bypass GIL |
| Fire-and-forget tasks | `concurrent.futures.ThreadPoolExecutor` | Simple API |
| Need cancellation | `threading.Event` | Cooperative shutdown |
| Multiple locks needed | Always acquire in consistent order | Prevent deadlock |

## F. Interview Time Management (45 min)

| Phase | Time | Activities |
|-------|------|------------|
| **1. Clarify** | 0-5 min | Restate problem, ask scope questions, state assumptions |
| **2. Requirements** | 5-8 min | List functional + non-functional requirements |
| **3. Domain Model** | 8-15 min | Identify entities, relationships, enums, value objects |
| **4. Class Design** | 15-25 min | Draw class diagram, define interfaces, assign responsibilities |
| **5. Core Code** | 25-38 min | Implement key classes, show patterns in action |
| **6. Discuss** | 38-45 min | Tradeoffs, concurrency, extensibility, testing strategy |

### RADIO Framework (Quick Version)

```
R — Requirements: clarify scope, actors, scale
A — Architecture: high-level components and their interactions
D — Data Model: entities, attributes, relationships
I — Interface Design: APIs, method signatures, protocols
O — Optimize: patterns, concurrency, extensibility, tradeoffs
```

## G. Common Pitfalls Checklist

### Design Phase
- [ ] Started coding without clarifying requirements
- [ ] Missed identifying key domain entities
- [ ] Overcomplicating with unnecessary patterns
- [ ] No clear separation of concerns

### Implementation Phase
- [ ] God class (doing too many things)
- [ ] Primitive obsession (using str/int instead of value objects)
- [ ] Hardcoded values instead of Enums
- [ ] Missing type hints
- [ ] No thread safety on shared mutable state
- [ ] Mutable default arguments in dataclasses (use `field(default_factory=list)`)

### Communication Phase
- [ ] Not explaining WHY a pattern was chosen
- [ ] Not discussing alternatives/tradeoffs
- [ ] Not mentioning extensibility points
- [ ] Silence while thinking (narrate your thought process!)

## H. Amazon Leadership Principles → LLD Mapping

| LP | How It Shows in LLD |
|----|---------------------|
| **Dive Deep** | Thorough requirements analysis, edge cases, concurrency details |
| **Invent and Simplify** | Elegant pattern choices, avoiding over-engineering |
| **Bias for Action** | Start with core design, iterate rather than perfect upfront |
| **Deliver Results** | Working code, complete solution within time |
| **Insist on High Standards** | Clean code, SOLID principles, proper abstractions |
| **Think Big** | Design for extensibility, discuss future features |
| **Earn Trust** | Explain tradeoffs honestly, acknowledge limitations |
| **Learn and Be Curious** | Show awareness of alternative approaches |

## I. Complete File Index

### Foundations & Principles
| # | File | Key Topics |
|---|------|------------|
| 1 | `01-foundations.md` | LLD vs HLD, GRASP, domain modeling, UML |
| 2 | `02-design-principles.md` | SOLID, DRY, KISS, YAGNI, Law of Demeter |
| 3 | `03-ood-deep-dive.md` | Relationships, value objects, Python specifics |

### Design Patterns
| # | File | Patterns Covered |
|---|------|-----------------|
| 4.0 | `04-design-patterns/00-overview.md` | Pattern catalog, decision flowchart |
| 4.1 | `04-design-patterns/01-creational.md` | Singleton, Factory, Abstract Factory, Builder, Prototype |
| 4.2 | `04-design-patterns/02-structural.md` | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| 4.3 | `04-design-patterns/03-behavioral.md` | Observer, Strategy, State, Command, CoR, Mediator, Template, Iterator, Visitor, Memento, Interpreter |
| 4.4 | `04-design-patterns/04-concurrency.md` | Producer-Consumer, Read-Write Lock, Thread Pool, Monitor, Active Object, Pub/Sub |

### Concurrency & Strategy
| # | File | Key Topics |
|---|------|------------|
| 5 | `05-concurrency.md` | GIL, threading, multiprocessing, asyncio |
| 7 | `07-interview-strategy.md` | RADIO framework, communication, LP mapping |

### LLD Problems (18)
| # | Problem | Tier | Key Patterns |
|---|---------|------|-------------|
| 1 | Parking Lot | 1 | Strategy, Builder, Factory |
| 2 | Elevator System | 1 | State, Strategy, Observer, Mediator |
| 3 | BookMyShow | 1 | State, Observer, Strategy |
| 4 | Splitwise | 1 | Strategy, Observer, Composite |
| 5 | Notification System | 1 | Factory, Observer, Builder, CoR |
| 6 | Rate Limiter | 1 | Strategy, Decorator, Singleton |
| 7 | Cache System | 1 | Strategy, Decorator, Proxy, Singleton |
| 8 | Food Delivery | 2 | State, Strategy, Observer, Mediator |
| 9 | Ride Sharing | 2 | Strategy, State, Observer, Mediator |
| 10 | ATM | 2 | State, Template Method, CoR |
| 11 | Logging Framework | 2 | Singleton, CoR, Factory, Decorator |
| 12 | Shopping Cart | 2 | Strategy, Observer, State |
| 13 | Chess Game | 2 | Command, Strategy, State |
| 14 | Message Queue (Kafka) | 2 | Observer, Strategy, Producer-Consumer |
| 15 | Tic Tac Toe | 3 | Strategy, Facade |
| 16 | Snake & Ladder | 3 | Iterator, State |
| 17 | File Storage | 3 | Composite, Proxy |
| 18 | Game Lobby | 3 | Observer, Mediator, Strategy |

---

## J. Revision Schedule

### Day Before Interview
1. Skim this appendix (30 min)
2. Re-read `07-interview-strategy.md` (20 min)
3. Practice one Tier 1 problem end-to-end (45 min)
4. Review pattern decision flowchart above

### 3-Day Sprint
| Day | Focus | Time |
|-----|-------|------|
| 1 | Sections 1-3, Pattern overview + Creational/Structural | 3-4 hrs |
| 2 | Behavioral/Concurrency patterns, Concurrency deep dive | 3-4 hrs |
| 3 | All Tier 1 problems (1-7), Interview strategy | 3-4 hrs |

### 1-Week Plan
| Day | Focus |
|-----|-------|
| Mon | Foundations + Design Principles |
| Tue | OOD Deep Dive + Creational/Structural Patterns |
| Wed | Behavioral + Concurrency Patterns |
| Thu | Concurrency Deep Dive + Tier 1 Problems 1-4 |
| Fri | Tier 1 Problems 5-7 + Tier 2 Problems 8-11 |
| Sat | Tier 2 Problems 12-14 + Tier 3 Problems 15-18 |
| Sun | Interview Strategy + Full Mock (pick 2 random problems) |

---

*Good luck! Remember: the interviewer wants to see your thought process, not a perfect solution.*
