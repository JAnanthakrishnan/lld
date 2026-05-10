← [README](README.md) | [Next: Design Principles →](02-design-principles.md)

# Section 1 — Foundations of Low Level Design

> **"The goal of LLD is not to write code that works. It's to write code that can change."**

This section builds the mental framework you need before touching any design pattern or solving any interview problem. Every concept here is foundational — skip it, and you'll be pattern-matching instead of thinking.

---

## 1.1 What is LLD?

### Definition from First Principles

**Low Level Design (LLD)** is the process of translating a set of requirements into a concrete object-oriented structure — classes, interfaces, relationships, and interactions — that can be implemented directly in code.

Think of it this way:
- **Requirements** tell you *what* the system should do
- **HLD** tells you *which services/databases/queues* you need
- **LLD** tells you *which classes, methods, and relationships* implement the logic inside each service

In an interview, when someone says "design a parking lot system," they're asking you to:
1. Identify the entities (ParkingLot, Vehicle, Spot, Ticket, Gate)
2. Define their attributes and behaviors
3. Define how they relate to each other
4. Write clean, extensible Python code that models this

### What Interviewers Mean by "Design This at a Low Level"

They want to see:
- **Class decomposition**: Can you break a problem into well-defined objects?
- **Relationship modeling**: Do your objects talk to each other cleanly?
- **Extensibility**: If requirements change tomorrow, how much code breaks?
- **Tradeoff awareness**: Did you choose simplicity over flexibility (or vice versa) deliberately?

They do NOT want:
- Database schemas (that's HLD)
- API endpoint definitions (that's API design)
- Infrastructure diagrams (that's system architecture)
- A working production system (you have 45 minutes)

### The Core Question LLD Answers

> "Given these requirements, what classes do I need, what does each class do, and how do they collaborate?"

```python
# This is LLD thinking in action:
# Requirement: "Users can book movie tickets"

# Step 1: Identify entities
# User, Movie, Show, Seat, Booking, Theater, Screen

# Step 2: Assign responsibilities
# User → has profile, can make bookings
# Movie → has title, duration, genre
# Show → connects Movie to Screen at a specific time
# Seat → belongs to Screen, has row/number/type
# Booking → connects User to Show and Seats

# Step 3: Define relationships
# Theater --contains--> Screen --hosts--> Show --plays--> Movie
# User --makes--> Booking --reserves--> Seat(s) for a Show
```

---

## 1.2 LLD vs HLD vs System Architecture vs OOD vs Clean Architecture

One of the most common confusions in interviews. Here's how they differ:

### Comparison Table

| Aspect | LLD | HLD | System Architecture | OOD | Clean Architecture |
|--------|-----|-----|--------------------|----|-------------------|
| **Focus** | Classes, objects, methods | Services, databases, APIs | Infrastructure, scaling, reliability | Object relationships & behavior | Layered dependency structure |
| **Abstraction** | Low (code-level) | High (system-level) | Very high (infra-level) | Medium (design-level) | Medium (structure-level) |
| **Output** | Class diagrams, code | Architecture diagrams | Deployment diagrams | Object models | Dependency flow diagrams |
| **Key Question** | "What classes do I need?" | "What services do I need?" | "How does it scale/deploy?" | "How do objects interact?" | "How do layers depend on each other?" |
| **Interview Type** | LLD/Machine Coding | System Design | System Design (senior) | LLD | LLD (advanced) |
| **Python Artifacts** | Classes, Protocols, dataclasses | FastAPI services, message queues | Docker, K8s, load balancers | ABC hierarchies, composition | Repository pattern, use cases |
| **Time Horizon** | Minutes (implement now) | Hours (plan services) | Days (plan infrastructure) | Minutes (design objects) | Hours (design layers) |

### How They Relate

```
System Architecture (broadest)
    └── High Level Design
            └── Low Level Design
                    └── Object-Oriented Design (is a TOOL for LLD)
                            └── Clean Architecture (is a PATTERN for LLD)
```

**OOD** is a subset of LLD — it's the thinking tool you use during LLD. LLD also includes concerns like concurrency, state management, and API design that go beyond pure OOD.

**Clean Architecture** is a specific approach to organizing LLD output — it prescribes how dependencies should flow between layers. You might use Clean Architecture principles during LLD, but LLD doesn't require it.

### What Level of Detail is Expected

| Interview Type | Expected Depth |
|---------------|---------------|
| **LLD Interview (45 min)** | 5-10 classes, key methods implemented, relationships clear, 1-2 patterns applied |
| **Machine Coding (90 min)** | Working code, tests, extensibility demonstrated, 3-5 patterns |
| **System Design** | Services, databases, APIs — NOT individual classes |

> **Interview Insight**: If asked "design X," always clarify: "Are you looking for the class-level design (LLD) or the service-level architecture (HLD)?" This shows maturity.

---

## 1.3 How Interviewers Evaluate LLD Interviews

### What They Look For

Interviewers mentally evaluate on 5 axes:

```
1. DECOMPOSITION     — Did you break it into sensible, cohesive classes?
2. MODELING          — Do relationships between objects make sense?
3. EXTENSIBILITY     — Can new features be added without rewriting?
4. CODE QUALITY      — Is the code clean, typed, readable?
5. COMMUNICATION     — Did you explain your thinking? Did you discuss tradeoffs?
```

### Green Flags vs Red Flags

| Green Flag 🟢 | Red Flag 🔴 |
|--------------|------------|
| Asks clarifying questions first | Starts coding immediately |
| Identifies 5-8 classes, each with clear responsibility | Creates 1-2 God classes that do everything |
| Uses composition and interfaces | Deep inheritance hierarchies for no reason |
| Discusses tradeoffs: "I chose X over Y because..." | Makes decisions without explaining why |
| Mentions thread-safety when relevant | Ignores concurrency entirely |
| Writes clean Python with type hints | Writes Java-style Python or pseudo-code |
| Handles edge cases proactively | Only handles happy path |
| Says "in production, I'd also consider..." | Over-engineers everything in the interview |
| Adapts design when requirements change | Rigid design that needs rewriting for any change |
| Names classes after domain concepts | Names classes `Manager`, `Handler`, `Processor`, `Helper` |

### Approximate Scoring Rubric

Most Amazon-style interviews score on a 1-4 scale:

| Score | Description | What It Means |
|-------|------------|--------------|
| 1 — Strong No Hire | Cannot decompose the problem | Missing fundamental OOD skills |
| 2 — Lean No Hire | Can decompose, but design is rigid or messy | Needs more experience |
| 3 — Lean Hire | Good decomposition, clean code, discusses tradeoffs | Meets the bar |
| 4 — Strong Hire | Excellent design, handles extensions gracefully, proactive edge cases | Raises the bar |

### Amazon Leadership Principles in LLD

| Leadership Principle | How It Shows in LLD |
|---------------------|-------------------|
| **Ownership** | Thinks about edge cases, error handling, production concerns |
| **Dive Deep** | Can implement any class fully when asked, explains internals |
| **Bias for Action** | Makes decisions, doesn't waffle — "I'll use Strategy here because..." |
| **Insist on Highest Standards** | Clean code, good naming, type hints, no shortcuts |
| **Have Backbone** | Defends design choices when challenged (politely) |

---

## 1.4 Core Tradeoffs in LLD

Every LLD decision involves tradeoffs. The mark of a senior engineer is not avoiding tradeoffs but *choosing them deliberately and communicating them clearly*.

### Flexibility vs Simplicity

**The tension**: More flexible designs use abstractions (interfaces, strategy patterns). Simpler designs use direct implementations. Flexibility adds indirection that makes code harder to follow.

```python
# SIMPLE — direct, easy to understand, but not flexible
class NotificationService:
    def notify(self, user_id: str, message: str) -> None:
        # Hardcoded to email
        smtp_client = SmtpClient()
        smtp_client.send(user_id, message)


# FLEXIBLE — extensible, but more complex
from typing import Protocol

class NotificationChannel(Protocol):
    def send(self, user_id: str, message: str) -> None: ...

class EmailChannel:
    def send(self, user_id: str, message: str) -> None:
        SmtpClient().send(user_id, message)

class SMSChannel:
    def send(self, user_id: str, message: str) -> None:
        TwilioClient().send(user_id, message)

class NotificationService:
    def __init__(self, channel: NotificationChannel) -> None:
        self._channel = channel
    
    def notify(self, user_id: str, message: str) -> None:
        self._channel.send(user_id, message)
```

> **Interview Takeaway**: Start simple. If the interviewer asks "now support SMS too," that's your signal to introduce the abstraction.

### Extensibility vs Overengineering

```python
# OVERENGINEERED — built for 10 use cases when only 1 exists
class NotificationService:
    def __init__(
        self,
        channel_factory: ChannelFactory,
        rate_limiter: RateLimiter,
        template_engine: TemplateEngine,
        retry_policy: RetryPolicy,
        circuit_breaker: CircuitBreaker,
        metrics_collector: MetricsCollector,
    ) -> None:
        # ... 6 dependencies for sending a simple notification?
        pass


# RIGHT-SIZED — handles the current requirement with room to grow
class NotificationService:
    def __init__(self, channel: NotificationChannel) -> None:
        self._channel = channel
    
    def notify(self, user_id: str, message: str) -> None:
        self._channel.send(user_id, message)
        # Rate limiting, retries, metrics can be added when needed
        # through decorators or middleware — not upfront
```

### Performance vs Maintainability

```python
# PERFORMANT but hard to maintain
class ParkingLot:
    def find_spot(self, vehicle_type: int) -> int:
        # Bit manipulation for O(1) spot finding
        # Uses a bitmask where each bit represents a spot
        mask = self._available_masks[vehicle_type]
        return (mask & -mask).bit_length() - 1  # Lowest set bit


# MAINTAINABLE but less performant
class ParkingLot:
    def find_spot(self, vehicle_type: VehicleType) -> Spot | None:
        """Find first available spot matching vehicle type."""
        for level in self._levels:
            for spot in level.spots:
                if spot.is_available and spot.fits(vehicle_type):
                    return spot
        return None
```

> **Interview Takeaway**: In an LLD interview, always choose maintainability unless the interviewer specifically asks about performance optimization.

### Reusability vs Readability

```python
# REUSABLE but hard to understand
def process_entities(
    entities: list[T],
    filter_fn: Callable[[T], bool],
    transform_fn: Callable[[T], R],
    aggregate_fn: Callable[[list[R]], S],
) -> S:
    return aggregate_fn([transform_fn(e) for e in entities if filter_fn(e)])


# READABLE but problem-specific
def get_total_revenue_from_active_orders(orders: list[Order]) -> Decimal:
    active_orders = [o for o in orders if o.status == OrderStatus.ACTIVE]
    revenues = [o.total_amount for o in active_orders]
    return sum(revenues, Decimal("0"))
```

### Tradeoff Comparison Table

| Tradeoff | Favor Left When... | Favor Right When... | Interview Default |
|----------|-------------------|--------------------|--------------------|
| **Flexibility** vs **Simplicity** | Requirements will change | Requirements are fixed | Start simple, add flexibility when asked |
| **Extensibility** vs **Overengineering** | Multiple variations exist | Only one implementation needed | Build for 1, design for 2 |
| **Performance** vs **Maintainability** | Hot path, latency-critical | Business logic, correctness matters | Maintainability (almost always) |
| **Reusability** vs **Readability** | Shared library, framework code | Application-specific logic | Readability |

---

## 1.5 Cohesion and Coupling

Two of the most important concepts in LLD. Every design decision you make either improves or worsens these.

### What is Cohesion?

**Cohesion** measures how strongly related the responsibilities within a single class are. High cohesion means a class does one thing well. Low cohesion means a class is a grab-bag of unrelated functionality.

```python
# LOW COHESION — this class does 4 unrelated things
class UserManager:
    def create_user(self, name: str, email: str) -> User: ...
    def send_welcome_email(self, user: User) -> None: ...     # Email concern
    def generate_report(self, users: list[User]) -> str: ...   # Reporting concern
    def validate_password(self, password: str) -> bool: ...    # Validation concern


# HIGH COHESION — each class has a single, focused purpose
class UserRepository:
    """Manages user persistence."""
    def create(self, name: str, email: str) -> User: ...
    def find_by_id(self, user_id: str) -> User | None: ...
    def find_by_email(self, email: str) -> User | None: ...

class EmailService:
    """Handles all email-related operations."""
    def send_welcome(self, user: User) -> None: ...
    def send_password_reset(self, user: User) -> None: ...

class PasswordValidator:
    """Validates password strength."""
    def validate(self, password: str) -> bool: ...
    def check_strength(self, password: str) -> PasswordStrength: ...
```

**How to test cohesion**: Can you describe what a class does in ONE sentence without using "and"? If not, it's doing too much.

### What is Coupling?

**Coupling** measures how dependent two classes are on each other. Low coupling means you can change one class without breaking another. High coupling means changes cascade.

### Types of Coupling (Worst to Best)

| Type | Description | Example | Severity |
|------|-------------|---------|----------|
| **Content coupling** | One class directly accesses another's internals | `order._items.append(item)` | Worst 🔴 |
| **Common coupling** | Two classes share global state | Both read/write a global `config` dict | Bad 🟠 |
| **Control coupling** | One class tells another HOW to behave via flags | `process(data, use_cache=True)` | Moderate 🟡 |
| **Stamp coupling** | Classes share a complex data structure | Passing entire `User` when only `email` is needed | Mild 🟢 |
| **Data coupling** | Classes share only simple data | `send_email(email: str, subject: str)` | Best ✅ |

```python
# CONTENT COUPLING (worst) — directly accessing internals
class OrderProcessor:
    def process(self, order: Order) -> None:
        # Reaching into Order's internal state — if Order changes, this breaks
        for item in order._items:  # Accessing private attribute!
            item._discount = 0.1   # Modifying another object's internals!


# DATA COUPLING (best) — communicating through clean interfaces
class OrderProcessor:
    def process(self, order: Order) -> None:
        # Uses Order's public interface — Order can change internals freely
        for item in order.get_items():
            item.apply_discount(Decimal("0.1"))
```

### Bad Example → Refactored Good Example

```python
# BAD: Low cohesion + High coupling
class EcommerceSystem:
    """Does everything — violates cohesion. Coupled to everything."""
    
    def __init__(self) -> None:
        self.db = PostgresDB()           # Hardcoded dependency
        self.email = SmtpEmailClient()   # Hardcoded dependency
        self.stripe = StripeClient()     # Hardcoded dependency
    
    def create_order(self, user_id: str, items: list[dict]) -> str:
        # Business logic
        total = sum(item["price"] * item["qty"] for item in items)
        
        # Persistence (different concern)
        order_id = self.db.execute(
            "INSERT INTO orders (user_id, total) VALUES (?, ?)",
            (user_id, total)
        )
        
        # Payment (different concern)
        self.stripe.charge(user_id, total)
        
        # Notification (different concern)
        user = self.db.execute("SELECT email FROM users WHERE id = ?", (user_id,))
        self.email.send(user["email"], f"Order {order_id} confirmed!")
        
        return order_id


# GOOD: High cohesion + Low coupling
from typing import Protocol
from dataclasses import dataclass
from decimal import Decimal

class PaymentGateway(Protocol):
    def charge(self, user_id: str, amount: Decimal) -> str: ...

class NotificationService(Protocol):
    def notify_order_confirmed(self, user: "User", order: "Order") -> None: ...

class OrderRepository(Protocol):
    def save(self, order: "Order") -> str: ...

@dataclass
class OrderItem:
    product_id: str
    price: Decimal
    quantity: int
    
    @property
    def subtotal(self) -> Decimal:
        return self.price * self.quantity

@dataclass
class Order:
    user_id: str
    items: list[OrderItem]
    
    @property
    def total(self) -> Decimal:
        return sum(item.subtotal for item in self.items)

class OrderService:
    """High cohesion: only handles order creation logic."""
    
    def __init__(
        self,
        repository: OrderRepository,
        payment: PaymentGateway,
        notifications: NotificationService,
    ) -> None:
        self._repository = repository
        self._payment = payment
        self._notifications = notifications
    
    def create_order(self, user: "User", items: list[OrderItem]) -> str:
        order = Order(user_id=user.id, items=items)
        order_id = self._repository.save(order)
        self._payment.charge(user.id, order.total)
        self._notifications.notify_order_confirmed(user, order)
        return order_id
```

**What changed**:
1. Each class has ONE focused responsibility (high cohesion)
2. Dependencies are injected via Protocols, not hardcoded (low coupling)
3. You can swap Stripe for PayPal without touching `OrderService`
4. You can test `OrderService` with fake implementations

### Python-Specific: How Modules and Packages Affect Coupling

```
# BAD module structure — everything imports everything
app/
    models.py      # User, Order, Product, Payment, Notification all here
    services.py    # Imports everything from models
    utils.py       # Also imports everything

# GOOD module structure — clear boundaries
app/
    users/
        models.py      # User, UserProfile
        repository.py  # UserRepository
        service.py     # UserService
    orders/
        models.py      # Order, OrderItem  
        repository.py  # OrderRepository
        service.py     # OrderService (imports users.models.User)
    payments/
        gateway.py     # PaymentGateway protocol
        stripe.py      # StripeGateway implementation
    notifications/
        service.py     # NotificationService
```

> **Rule of thumb**: If module A needs module B, but module B also needs module A, you have a coupling problem. Python will even give you a circular import error.

---

## 1.6 Composition vs Inheritance

This is arguably THE most important design decision in OOD. Get this wrong, and your design becomes brittle.

### The Core Insight

**Inheritance** says: "A child IS-A parent. It gets everything the parent has."
**Composition** says: "An object HAS-A collaborator. It delegates specific work to it."

### When Inheritance Works

Inheritance is right when:
- There is a genuine "is-a" relationship (a `Dog` IS-A `Animal`)
- The parent is stable and unlikely to change
- You need polymorphism (treat different types uniformly through a base type)
- The hierarchy is shallow (1-2 levels max)

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    """Genuine is-a: Circle IS-A Shape, Rectangle IS-A Shape."""
    
    @abstractmethod
    def area(self) -> float: ...
    
    @abstractmethod
    def perimeter(self) -> float: ...

class Circle(Shape):
    def __init__(self, radius: float) -> None:
        self._radius = radius
    
    def area(self) -> float:
        return 3.14159 * self._radius ** 2
    
    def perimeter(self) -> float:
        return 2 * 3.14159 * self._radius

class Rectangle(Shape):
    def __init__(self, width: float, height: float) -> None:
        self._width = width
        self._height = height
    
    def area(self) -> float:
        return self._width * self._height
    
    def perimeter(self) -> float:
        return 2 * (self._width + self._height)
```

### When Inheritance Becomes a Trap

The **fragile base class problem**: changing the parent breaks all children.

```python
# BAD: Inheritance for code reuse, not "is-a"
class DatabaseConnection:
    def connect(self) -> None: ...
    def disconnect(self) -> None: ...
    def execute_query(self, sql: str) -> list: ...

class UserService(DatabaseConnection):
    """UserService IS-A DatabaseConnection? No! It USES one."""
    
    def get_user(self, user_id: str) -> dict:
        return self.execute_query(f"SELECT * FROM users WHERE id = '{user_id}'")
    
    # Problem 1: UserService inherits connect(), disconnect() — leaky abstraction
    # Problem 2: Can't use a different database without changing the parent
    # Problem 3: What if UserService needs BOTH a DB and a cache? Can't inherit both.


# GOOD: Composition — UserService HAS-A database connection
class UserService:
    def __init__(self, db: DatabaseConnection) -> None:
        self._db = db
    
    def get_user(self, user_id: str) -> dict | None:
        results = self._db.execute_query(
            "SELECT * FROM users WHERE id = %s", (user_id,)
        )
        return results[0] if results else None
```

### The Diamond Problem in Python (MRO)

Python supports multiple inheritance, which creates the diamond problem:

```python
class A:
    def greet(self) -> str:
        return "Hello from A"

class B(A):
    def greet(self) -> str:
        return "Hello from B"

class C(A):
    def greet(self) -> str:
        return "Hello from C"

class D(B, C):
    pass  # Which greet() does D get?

d = D()
print(d.greet())  # "Hello from B" — Python uses C3 linearization (MRO)

# Check the resolution order:
print(D.__mro__)
# (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)
```

**MRO (Method Resolution Order)**: Python uses C3 linearization — it goes left-to-right through parent classes, depth-first, skipping classes it's already visited.

> **Interview takeaway**: If you need to explain MRO, say: "Python resolves methods by going left-to-right through the inheritance list, depth-first, removing duplicates. Class B comes before C because B is listed first in `class D(B, C)`."

### Composition Replacing Inheritance: Side-by-Side

```python
# INHERITANCE approach — rigid
class Animal:
    def __init__(self, name: str) -> None:
        self.name = name

class FlyingAnimal(Animal):
    def fly(self) -> str:
        return f"{self.name} is flying"

class SwimmingAnimal(Animal):
    def swim(self) -> str:
        return f"{self.name} is swimming"

# Problem: What about a Duck that can BOTH fly AND swim?
# Can't inherit from both FlyingAnimal and SwimmingAnimal cleanly
class Duck(FlyingAnimal, SwimmingAnimal):  # Diamond problem!
    pass


# COMPOSITION approach — flexible
from dataclasses import dataclass, field
from typing import Protocol

class FlyBehavior(Protocol):
    def fly(self) -> str: ...

class SwimBehavior(Protocol):
    def swim(self) -> str: ...

class CanFly:
    def fly(self) -> str:
        return "flying high!"

class CanSwim:
    def swim(self) -> str:
        return "swimming along!"

class CannotFly:
    def fly(self) -> str:
        return "can't fly, just flapping!"

@dataclass
class Animal:
    name: str
    fly_behavior: FlyBehavior
    swim_behavior: SwimBehavior
    
    def fly(self) -> str:
        return f"{self.name} is {self.fly_behavior.fly()}"
    
    def swim(self) -> str:
        return f"{self.name} is {self.swim_behavior.swim()}"

# Now creating a Duck is trivial:
duck = Animal("Donald", fly_behavior=CanFly(), swim_behavior=CanSwim())
penguin = Animal("Tux", fly_behavior=CannotFly(), swim_behavior=CanSwim())
```

### When to Break the "Favor Composition" Rule

Use inheritance when:
1. The relationship is genuinely "is-a" and won't change
2. The hierarchy is 1-2 levels deep maximum
3. You're using ABCs/Protocols to define a contract (this is GOOD inheritance)
4. Python's `Exception` hierarchy — subclass for custom exceptions
5. Framework requirements (e.g., Django models must inherit from `Model`)

---

## 1.7 Interfaces and Abstractions in Python

Python doesn't have Java-style `interface` keyword. Instead, it offers three mechanisms, each with different tradeoffs.

### Option 1: ABC (Abstract Base Class) — Nominal Subtyping

```python
from abc import ABC, abstractmethod

class PaymentProcessor(ABC):
    """Explicit contract: any subclass MUST implement process_payment."""
    
    @abstractmethod
    def process_payment(self, amount: Decimal) -> str:
        """Process a payment and return transaction ID."""
        ...
    
    @abstractmethod
    def refund(self, transaction_id: str) -> bool:
        """Refund a transaction."""
        ...

class StripeProcessor(PaymentProcessor):
    def process_payment(self, amount: Decimal) -> str:
        return f"stripe_txn_{amount}"
    
    def refund(self, transaction_id: str) -> bool:
        return True

# This FAILS at instantiation time — forgot to implement refund
class BrokenProcessor(PaymentProcessor):
    def process_payment(self, amount: Decimal) -> str:
        return "test"
    # Missing refund() — TypeError raised when trying to instantiate!
```

**Pros**: Enforced at instantiation time (fails fast), clear documentation of contract
**Cons**: Requires explicit inheritance (`class X(PaymentProcessor)`), couples implementation to interface

### Option 2: Protocol — Structural Subtyping

```python
from typing import Protocol

class PaymentProcessor(Protocol):
    """Structural contract: any class with these methods qualifies."""
    
    def process_payment(self, amount: Decimal) -> str: ...
    def refund(self, transaction_id: str) -> bool: ...

class StripeProcessor:
    """Note: does NOT inherit from PaymentProcessor!"""
    
    def process_payment(self, amount: Decimal) -> str:
        return f"stripe_txn_{amount}"
    
    def refund(self, transaction_id: str) -> bool:
        return True

def checkout(processor: PaymentProcessor, amount: Decimal) -> str:
    # StripeProcessor matches the Protocol structurally
    # No inheritance needed — just has the right methods
    return processor.process_payment(amount)

checkout(StripeProcessor(), Decimal("99.99"))  # Works!
```

**Pros**: No coupling — implementor doesn't need to know about the Protocol. Matches Python's duck typing philosophy.
**Cons**: Errors caught by type checker (mypy), not at runtime. Easy to miss a method.

### Option 3: Duck Typing — No Explicit Contract

```python
# No interface at all — just call the methods and trust they exist
def checkout(processor, amount):
    return processor.process_payment(amount)

# Works with ANY object that has process_payment()
# But: no documentation, no type checking, no IDE autocomplete
```

**Pros**: Maximum flexibility, zero overhead
**Cons**: No safety net, errors only at runtime, poor discoverability

### Comparison Table: ABC vs Protocol vs Duck Typing

| Aspect | ABC | Protocol | Duck Typing |
|--------|-----|----------|-------------|
| **Coupling** | Tight (must inherit) | None (structural) | None |
| **Error Detection** | Instantiation time | Type-check time (mypy) | Runtime |
| **Self-documenting** | Yes (clear hierarchy) | Yes (explicit contract) | No |
| **Python Idiom Level** | Moderate | Very Pythonic | Most Pythonic |
| **When to Use** | Frameworks, plugins | Library APIs, DI | Internal code, small projects |
| **IDE Support** | Excellent | Good (with mypy) | Poor |
| **Type Hints** | Full support | Full support | None |

### Interview Guidance

> "In an LLD interview, I'd use **Protocol** for defining contracts between major components because it gives us structural typing without coupling. I'd use **ABC** only if I need shared default implementations or if the interviewer expects Java-style interfaces. I'd avoid pure duck typing because it makes the design harder to communicate."

---

## 1.8 Duck Typing, Protocols, and ABCs — Deep Dive

### Duck Typing Philosophy

> "If it walks like a duck and quacks like a duck, it's a duck."

In Python, you don't check the type — you check the behavior:

```python
# Duck typing in action: any object with a read() method works
def process_data(source) -> str:
    data = source.read()  # Don't care what source IS, only what it CAN DO
    return data.upper()

# All of these work:
import io
process_data(io.StringIO("hello"))  # StringIO has read()
process_data(open("file.txt"))      # File objects have read()

class CustomReader:
    def read(self) -> str:
        return "custom data"

process_data(CustomReader())         # Custom class with read() works too
```

### When Duck Typing Breaks Down

```python
# Problem: Typos cause runtime errors, not compile-time errors
class DatabaseReader:
    def raed(self) -> str:  # Typo! Should be "read"
        return "data"

# This only fails when you actually call it — maybe in production at 3am
process_data(DatabaseReader())  # AttributeError: 'DatabaseReader' has no attribute 'read'
```

### Protocol: The Best of Both Worlds

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Readable(Protocol):
    def read(self) -> str: ...

def process_data(source: Readable) -> str:
    """Now tools (mypy, IDE) can check that source has read()."""
    return source.read().upper()

class DatabaseReader:
    def raed(self) -> str:  # Typo!
        return "data"

# mypy catches this: "DatabaseReader" is not compatible with "Readable"
# Because DatabaseReader has raed(), not read()

# Runtime check also works:
isinstance(DatabaseReader(), Readable)  # False — missing read()
```

### The Same Problem Solved Three Ways

**Problem**: Build a notification system that sends through different channels.

```python
# === Approach 1: Duck Typing ===
class EmailSender:
    def send(self, recipient: str, message: str) -> None:
        print(f"Email to {recipient}: {message}")

class SmsSender:
    def send(self, recipient: str, message: str) -> None:
        print(f"SMS to {recipient}: {message}")

def notify(sender, recipient: str, message: str) -> None:
    sender.send(recipient, message)  # No type safety


# === Approach 2: Protocol ===
from typing import Protocol

class NotificationChannel(Protocol):
    def send(self, recipient: str, message: str) -> None: ...

class EmailSender:  # No inheritance needed
    def send(self, recipient: str, message: str) -> None:
        print(f"Email to {recipient}: {message}")

def notify(sender: NotificationChannel, recipient: str, message: str) -> None:
    sender.send(recipient, message)  # Type-safe, but no coupling


# === Approach 3: ABC ===
from abc import ABC, abstractmethod

class NotificationChannel(ABC):
    @abstractmethod
    def send(self, recipient: str, message: str) -> None: ...

class EmailSender(NotificationChannel):  # Must inherit
    def send(self, recipient: str, message: str) -> None:
        print(f"Email to {recipient}: {message}")

def notify(sender: NotificationChannel, recipient: str, message: str) -> None:
    sender.send(recipient, message)  # Type-safe + enforced at instantiation
```

### When to Use Each

| Scenario | Best Choice | Why |
|----------|------------|-----|
| Quick script, small team | Duck typing | Speed over safety |
| Library/API boundary | Protocol | Decoupled, documented, type-safe |
| Plugin system with registration | ABC | Need enforcement + shared defaults |
| Framework extension points | ABC | Users need clear contract |
| Internal service interfaces | Protocol | Clean, Pythonic, testable |
| Test doubles/mocks | Protocol or Duck typing | Don't want test code coupled to ABC |

---

## 1.9 Encapsulation and Polymorphism in Python

### Encapsulation in Python

Python's approach to encapsulation is convention-based, not enforced:

| Convention | Meaning | Access |
|-----------|---------|--------|
| `name` | Public | Anyone |
| `_name` | Protected (by convention) | Internal use; external use discouraged |
| `__name` | Name-mangled (pseudo-private) | Accessible as `_ClassName__name` |

```python
class BankAccount:
    def __init__(self, owner: str, balance: Decimal) -> None:
        self.owner = owner              # Public — anyone can read/write
        self._transactions: list = []   # Protected — internal bookkeeping
        self.__balance = balance        # Name-mangled — harder to access
    
    @property
    def balance(self) -> Decimal:
        """Read-only access to balance through a property."""
        return self.__balance
    
    def deposit(self, amount: Decimal) -> None:
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")
        self.__balance += amount
        self._transactions.append(("deposit", amount))
    
    def withdraw(self, amount: Decimal) -> None:
        if amount > self.__balance:
            raise ValueError("Insufficient funds")
        self.__balance -= amount
        self._transactions.append(("withdraw", amount))

account = BankAccount("Alice", Decimal("1000"))
print(account.balance)      # Works — property provides read access
# account.__balance          # AttributeError — name mangled
# account._BankAccount__balance  # Works but DON'T — violates encapsulation
```

### Property Decorators for Controlled Access

```python
from dataclasses import dataclass

@dataclass
class Temperature:
    """Encapsulation with validation through properties."""
    _celsius: float = 0.0
    
    @property
    def celsius(self) -> float:
        return self._celsius
    
    @celsius.setter
    def celsius(self, value: float) -> None:
        if value < -273.15:
            raise ValueError("Temperature below absolute zero!")
        self._celsius = value
    
    @property
    def fahrenheit(self) -> float:
        """Computed property — no backing field needed."""
        return self._celsius * 9/5 + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value: float) -> None:
        self.celsius = (value - 32) * 5/9  # Reuses celsius validation

temp = Temperature()
temp.celsius = 100
print(temp.fahrenheit)  # 212.0
temp.celsius = -300     # ValueError: Temperature below absolute zero!
```

### Polymorphism in Python

**Polymorphism** = treating different types uniformly through a common interface.

```python
# Polymorphism through Protocol (structural)
from typing import Protocol

class Drawable(Protocol):
    def draw(self) -> str: ...

class Circle:
    def draw(self) -> str:
        return "Drawing a circle ⭕"

class Square:
    def draw(self) -> str:
        return "Drawing a square ⬜"

class Triangle:
    def draw(self) -> str:
        return "Drawing a triangle 🔺"

def render_all(shapes: list[Drawable]) -> None:
    """Polymorphism: doesn't care about concrete types."""
    for shape in shapes:
        print(shape.draw())  # Each shape knows how to draw itself

render_all([Circle(), Square(), Triangle()])
```

**Runtime polymorphism** — different behavior based on actual type:

```python
from abc import ABC, abstractmethod

class Discount(ABC):
    @abstractmethod
    def calculate(self, price: Decimal) -> Decimal: ...

class NoDiscount(Discount):
    def calculate(self, price: Decimal) -> Decimal:
        return price

class PercentageDiscount(Discount):
    def __init__(self, percent: Decimal) -> None:
        self._percent = percent
    
    def calculate(self, price: Decimal) -> Decimal:
        return price * (1 - self._percent / 100)

class FlatDiscount(Discount):
    def __init__(self, amount: Decimal) -> None:
        self._amount = amount
    
    def calculate(self, price: Decimal) -> Decimal:
        return max(Decimal("0"), price - self._amount)

# Usage: the caller doesn't know or care which discount type
def apply_discount(price: Decimal, discount: Discount) -> Decimal:
    return discount.calculate(price)

apply_discount(Decimal("100"), PercentageDiscount(Decimal("20")))  # 80
apply_discount(Decimal("100"), FlatDiscount(Decimal("15")))        # 85
```

---

## 1.10 Dependency Management

### What is a Dependency?

A **dependency** exists when class A needs class B to function. The question is: *how tightly is A coupled to B?*

```python
# HARD DEPENDENCY — A creates B internally
class OrderService:
    def __init__(self) -> None:
        self._db = PostgresDatabase()    # Hard dependency — can't swap
        self._mailer = SmtpMailer()      # Hard dependency — can't test

# SOFT DEPENDENCY — A receives B from outside
class OrderService:
    def __init__(self, db: Database, mailer: Mailer) -> None:
        self._db = db       # Injected — can swap implementations
        self._mailer = mailer  # Injected — can use fakes in tests
```

### Dependency Injection in Python

**Constructor injection** (most common, most recommended):

```python
from typing import Protocol

class UserRepository(Protocol):
    def find_by_id(self, user_id: str) -> "User | None": ...
    def save(self, user: "User") -> None: ...

class EmailService(Protocol):
    def send(self, to: str, subject: str, body: str) -> None: ...

class UserService:
    """Dependencies are injected through the constructor."""
    
    def __init__(
        self,
        user_repo: UserRepository,
        email_service: EmailService,
    ) -> None:
        self._repo = user_repo
        self._email = email_service
    
    def register_user(self, name: str, email: str) -> "User":
        user = User(name=name, email=email)
        self._repo.save(user)
        self._email.send(
            to=email,
            subject="Welcome!",
            body=f"Hi {name}, welcome aboard!",
        )
        return user
```

### Why DI Matters for Testing

```python
# WITHOUT DI — untestable (needs real DB, real email server)
class UserService:
    def __init__(self) -> None:
        self._repo = PostgresUserRepository()  # Needs a running Postgres!
        self._email = SmtpEmailService()       # Sends real emails!
    
    def register_user(self, name: str, email: str) -> User:
        # How do you test this without a database and SMTP server?
        ...


# WITH DI — easily testable
class UserService:
    def __init__(self, user_repo: UserRepository, email_service: EmailService) -> None:
        self._repo = user_repo
        self._email = email_service

# Test with fakes:
class FakeUserRepository:
    def __init__(self) -> None:
        self._users: dict[str, User] = {}
    
    def find_by_id(self, user_id: str) -> User | None:
        return self._users.get(user_id)
    
    def save(self, user: User) -> None:
        self._users[user.id] = user

class FakeEmailService:
    def __init__(self) -> None:
        self.sent_emails: list[tuple[str, str, str]] = []
    
    def send(self, to: str, subject: str, body: str) -> None:
        self.sent_emails.append((to, subject, body))

# Now testing is trivial:
def test_register_user() -> None:
    repo = FakeUserRepository()
    email = FakeEmailService()
    service = UserService(repo, email)
    
    user = service.register_user("Alice", "alice@example.com")
    
    assert repo.find_by_id(user.id) is not None
    assert len(email.sent_emails) == 1
    assert email.sent_emails[0][0] == "alice@example.com"
```

> **Interview Takeaway**: Always inject dependencies. It makes your design testable, swappable, and clearly communicates what a class needs to function.

---

## 1.11 Domain Modeling and Object Modeling

### How to Identify Entities from Requirements

**The Nouns-and-Verbs technique:**
1. Read the requirements
2. Highlight every **noun** — these are candidate classes
3. Highlight every **verb** — these are candidate methods
4. Filter: which nouns represent real domain concepts? Which verbs represent meaningful operations?

### Walk-Through: Modeling a Library System

**Requirements:**
> "A library has books organized on shelves. Members can borrow and return books. Each member can borrow up to 5 books at a time. Books can be reserved if currently borrowed. Librarians manage inventory and handle overdue fines."

**Step 1: Extract Nouns**
- Library, Book, Shelf, Member, Librarian, Fine, Reservation

**Step 2: Extract Verbs**
- Borrow, Return, Reserve, Manage inventory, Handle fines

**Step 3: Map to Classes**

```python
from dataclasses import dataclass, field
from datetime import datetime, timedelta
from decimal import Decimal
from enum import Enum, auto
from typing import Protocol

class BookStatus(Enum):
    AVAILABLE = auto()
    BORROWED = auto()
    RESERVED = auto()

@dataclass
class Book:
    """Entity — identity matters (each physical book is unique)."""
    isbn: str
    title: str
    author: str
    book_id: str  # Unique physical copy ID
    status: BookStatus = BookStatus.AVAILABLE
    
    def is_available(self) -> bool:
        return self.status == BookStatus.AVAILABLE

@dataclass
class Member:
    """Entity — identity matters."""
    member_id: str
    name: str
    email: str
    borrowed_books: list[Book] = field(default_factory=list)
    MAX_BOOKS: int = 5
    
    def can_borrow(self) -> bool:
        return len(self.borrowed_books) < self.MAX_BOOKS
    
    def borrow(self, book: Book) -> None:
        if not self.can_borrow():
            raise ValueError(f"Member {self.name} has reached max borrow limit")
        if not book.is_available():
            raise ValueError(f"Book {book.title} is not available")
        book.status = BookStatus.BORROWED
        self.borrowed_books.append(book)
    
    def return_book(self, book: Book) -> None:
        if book not in self.borrowed_books:
            raise ValueError(f"Book {book.title} was not borrowed by {self.name}")
        book.status = BookStatus.AVAILABLE
        self.borrowed_books.remove(book)

@dataclass
class Reservation:
    """Value object — the combination of member + book + time defines it."""
    member: Member
    book: Book
    reserved_at: datetime = field(default_factory=datetime.now)
    expires_at: datetime = field(default=None)
    
    def __post_init__(self) -> None:
        if self.expires_at is None:
            self.expires_at = self.reserved_at + timedelta(days=3)
    
    def is_expired(self) -> bool:
        return datetime.now() > self.expires_at

class Library:
    """Aggregate root — manages the collection of books and operations."""
    
    def __init__(self, name: str) -> None:
        self.name = name
        self._books: dict[str, Book] = {}
        self._members: dict[str, Member] = {}
        self._reservations: list[Reservation] = []
    
    def add_book(self, book: Book) -> None:
        self._books[book.book_id] = book
    
    def register_member(self, member: Member) -> None:
        self._members[member.member_id] = member
    
    def borrow_book(self, member_id: str, book_id: str) -> None:
        member = self._members[member_id]
        book = self._books[book_id]
        member.borrow(book)
    
    def return_book(self, member_id: str, book_id: str) -> None:
        member = self._members[member_id]
        book = self._books[book_id]
        member.return_book(book)
        self._fulfill_reservation(book)
    
    def reserve_book(self, member_id: str, book_id: str) -> Reservation:
        member = self._members[member_id]
        book = self._books[book_id]
        if book.is_available():
            raise ValueError("Book is available — just borrow it!")
        reservation = Reservation(member=member, book=book)
        self._reservations.append(reservation)
        return reservation
    
    def _fulfill_reservation(self, book: Book) -> None:
        for reservation in self._reservations:
            if reservation.book == book and not reservation.is_expired():
                book.status = BookStatus.RESERVED
                # Notify the member...
                break
```

### Entity vs Value Object

| Aspect | Entity | Value Object |
|--------|--------|-------------|
| **Identity** | Has unique ID | Defined by attributes |
| **Equality** | Compared by ID | Compared by value |
| **Mutability** | Usually mutable | Usually immutable |
| **Examples** | User, Order, Book | Money, Address, DateRange |
| **Python** | `dataclass` with `id` field | `frozen=True` dataclass or `NamedTuple` |

```python
# VALUE OBJECT — defined by its attributes, immutable
@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str
    
    def __add__(self, other: "Money") -> "Money":
        if self.currency != other.currency:
            raise ValueError("Cannot add different currencies")
        return Money(self.amount + other.amount, self.currency)

# Two Money objects with same amount and currency are THE SAME
assert Money(Decimal("10"), "USD") == Money(Decimal("10"), "USD")


# ENTITY — defined by its identity
@dataclass
class User:
    user_id: str
    name: str
    email: str
    
    def __eq__(self, other: object) -> bool:
        if not isinstance(other, User):
            return NotImplemented
        return self.user_id == other.user_id  # Identity-based equality

# Two Users with same ID are the same, even if other fields differ
u1 = User("user-1", "Alice", "alice@old.com")
u2 = User("user-1", "Alice Smith", "alice@new.com")
assert u1 == u2  # Same user, different data
```

---

## 1.12 UML Basics for Interviews

### What You Actually Need

You don't need full UML certification. In LLD interviews, you need:
1. **Class boxes** with attributes and methods
2. **Relationship arrows** between classes
3. The ability to sketch quickly and clearly

### ASCII-Art Class Diagram

```
┌──────────────────────────────┐
│         ParkingLot           │
├──────────────────────────────┤
│ - name: str                  │
│ - levels: list[Level]        │
│ - entry_gates: list[Gate]    │
├──────────────────────────────┤
│ + find_spot(type): Spot|None │
│ + park(vehicle): Ticket      │
│ + unpark(ticket): Payment    │
└──────────────────────────────┘
          │ 1
          │ has many
          │ *
┌──────────────────────────────┐
│           Level              │
├──────────────────────────────┤
│ - level_number: int          │
│ - spots: list[Spot]          │
├──────────────────────────────┤
│ + find_available(type): Spot │
│ + get_occupancy(): float     │
└──────────────────────────────┘
```

### Relationship Types in ASCII

```
Association (uses):        ClassA ────────── ClassB
Aggregation (has-a):       ClassA ◇───────── ClassB  (shared lifecycle)
Composition (owns):        ClassA ◆───────── ClassB  (owned lifecycle)
Inheritance (is-a):        ClassA ──────────▷ ClassB  (A inherits from B)
Dependency (uses briefly): ClassA ╌╌╌╌╌╌╌╌╌▷ ClassB  (temporary use)
Implementation:            ClassA ╌╌╌╌╌╌╌╌╌▷ «interface» B
```

### How to Sketch in Interviews

1. **Start with 3-5 core classes** (boxes with names only)
2. **Draw relationships** (arrows between boxes)
3. **Add key attributes** (2-3 per class)
4. **Add key methods** (2-4 per class)
5. **Don't draw every class** — focus on the most important ones

> **Interview Tip**: "Let me sketch the class relationships first, then I'll dive into the implementation of the most critical class."

---

## 1.13 Thinking in Objects and Responsibilities

### CRC Cards (Class-Responsibility-Collaborator)

A CRC card is a simple tool for assigning responsibilities:

```
┌──────────────────────────────────────────────┐
│ Class: OrderService                          │
├──────────────────────────────────────────────┤
│ Responsibilities:            Collaborators:  │
│ - Create orders              OrderRepository │
│ - Validate order items       PaymentService  │
│ - Calculate totals           NotificationSvc │
│ - Coordinate checkout flow   InventoryService│
└──────────────────────────────────────────────┘
```

### How to Assign Responsibilities: GRASP Patterns

**GRASP** (General Responsibility Assignment Software Patterns) — lightweight principles for deciding which class should do what.

| Pattern | Principle | Example |
|---------|-----------|---------|
| **Creator** | B creates A if B contains/aggregates A | `Order` creates `OrderItem` |
| **Information Expert** | Assign responsibility to the class with the data | `Order` calculates its own total (it has the items) |
| **Low Coupling** | Assign to minimize dependencies | Use DI, not hardcoded constructors |
| **High Cohesion** | Keep focused, related responsibilities together | `PaymentService` handles only payment |
| **Controller** | A non-UI object handles system events | `OrderController` coordinates the flow |

### Walk-Through: Decomposing "User places an order" into Objects

**Requirement**: "A user adds items to a cart, applies a coupon, and checks out. The system processes payment, reduces inventory, and sends a confirmation email."

**Step 1: Identify actors and actions**
- Actor: User
- Actions: add to cart, apply coupon, checkout

**Step 2: Identify objects (nouns)**
- Cart, CartItem, Coupon, Order, Payment, Inventory, Email

**Step 3: Assign responsibilities using GRASP**

```python
@dataclass
class CartItem:
    """Information Expert: knows its own subtotal."""
    product_id: str
    name: str
    price: Decimal
    quantity: int
    
    @property
    def subtotal(self) -> Decimal:
        return self.price * self.quantity

class Cart:
    """Creator: creates CartItems. Information Expert: knows total."""
    
    def __init__(self) -> None:
        self._items: list[CartItem] = []
        self._coupon: Coupon | None = None
    
    def add_item(self, product_id: str, name: str, price: Decimal, qty: int) -> None:
        self._items.append(CartItem(product_id, name, price, qty))
    
    def apply_coupon(self, coupon: "Coupon") -> None:
        self._coupon = coupon
    
    @property
    def total(self) -> Decimal:
        raw_total = sum(item.subtotal for item in self._items)
        if self._coupon:
            return self._coupon.apply(raw_total)
        return raw_total

class CheckoutService:
    """Controller: coordinates the checkout flow."""
    
    def __init__(
        self,
        payment: "PaymentService",
        inventory: "InventoryService",
        notifications: "NotificationService",
        order_repo: "OrderRepository",
    ) -> None:
        self._payment = payment
        self._inventory = inventory
        self._notifications = notifications
        self._orders = order_repo
    
    def checkout(self, user: "User", cart: Cart) -> "Order":
        # 1. Validate inventory
        self._inventory.reserve_items(cart.items)
        
        # 2. Process payment
        txn_id = self._payment.charge(user, cart.total)
        
        # 3. Create order
        order = Order(user=user, items=cart.items, total=cart.total, txn_id=txn_id)
        self._orders.save(order)
        
        # 4. Send confirmation
        self._notifications.send_order_confirmation(user, order)
        
        return order
```

---

## 1.14 Common LLD Interview Pitfalls

### 1. Starting to Code Too Early

**What happens**: You jump into writing a `ParkingLot` class before understanding the requirements. Then the interviewer says "oh, we also need multiple levels and different vehicle types" and your design needs a rewrite.

**Fix**: Spend 5 minutes on requirements and entity identification before writing any code.

### 2. Not Clarifying Requirements

**What happens**: You assume "parking lot" means ground-level, single entry, cars only. The interviewer wanted multi-level, multiple entries, motorcycles/trucks/cars, handicapped spots.

**Fix**: Ask 2-3 questions: "What types of vehicles?" "How many levels?" "Do we need real-time availability?"

### 3. God Class / God Method

**What happens**: You create `ParkingLotSystem` that handles parking, payment, ticketing, display, and vehicle tracking all in one class.

```python
# GOD CLASS — does everything
class ParkingLotSystem:
    def park(self, vehicle) -> None: ...
    def unpark(self, ticket) -> None: ...
    def process_payment(self, ticket) -> None: ...
    def display_availability(self) -> None: ...
    def send_notification(self, user) -> None: ...
    def generate_report(self) -> None: ...
    def manage_rates(self) -> None: ...
```

**Fix**: Each responsibility = a separate class. `ParkingLot`, `PaymentService`, `DisplayBoard`, `NotificationService`.

### 4. Ignoring Extensibility

**What happens**: Interviewer asks "what if we add electric vehicle charging spots?" and your entire `Spot` class needs rewriting because vehicle type was hardcoded.

**Fix**: Use enums for types, Strategy/Protocol for variable behavior. Ask yourself: "What's likely to change?"

### 5. Over-Engineering

**What happens**: You introduce AbstractFactory, Observer, Mediator, and Singleton for a parking lot. The interviewer says "that's... a lot of patterns."

**Fix**: Start with the simplest design that works. Add patterns only when the requirement demands them.

### 6. Not Discussing Tradeoffs

**What happens**: You pick a design and implement it without ever saying "I chose this approach because X, at the cost of Y."

**Fix**: Every design decision should come with: "I'm choosing X over Y because [reason]. The tradeoff is [downside]."

### 7. Failing to Think About Concurrency

**What happens**: Two users try to park in the last available spot simultaneously. Your design doesn't handle this.

```python
# RACE CONDITION
if spot.is_available():        # Thread A checks: True
    # Thread B also checks: True (same spot!)
    spot.assign(vehicle)       # Thread A assigns
    # Thread B also assigns — two cars, one spot!
```

**Fix**: Mention thread-safety. Use atomic operations or locks where needed:

```python
import threading

class Spot:
    def __init__(self) -> None:
        self._lock = threading.Lock()
        self._vehicle: Vehicle | None = None
    
    def try_assign(self, vehicle: Vehicle) -> bool:
        """Atomic spot assignment — thread-safe."""
        with self._lock:
            if self._vehicle is not None:
                return False
            self._vehicle = vehicle
            return True
```

### 8. Not Considering Error Handling

**What happens**: Every method assumes happy path. No handling for invalid input, not-found entities, or failed operations.

**Fix**: At minimum, handle: "what if the entity doesn't exist?" and "what if the operation fails?" Use exceptions for exceptional cases, return types for expected outcomes.

```python
# Handle expected failures with return types
def find_spot(self, vehicle_type: VehicleType) -> Spot | None:
    """Returns None if no spot is available — this is expected, not exceptional."""
    for level in self._levels:
        spot = level.find_available(vehicle_type)
        if spot is not None:
            return spot
    return None

# Handle unexpected failures with exceptions
def park(self, vehicle: Vehicle) -> Ticket:
    """Raises ValueError for invalid vehicles — this is exceptional."""
    if vehicle.license_plate == "":
        raise ValueError("Vehicle must have a license plate")
    spot = self.find_spot(vehicle.vehicle_type)
    if spot is None:
        raise ParkingLotFullError("No available spots for this vehicle type")
    spot.try_assign(vehicle)
    return Ticket(vehicle=vehicle, spot=spot)
```

---

## Section 1 — Summary

### ELI10 Summary

Imagine you're building with LEGO. 

**LLD** is figuring out which LEGO pieces you need and how they snap together. You don't care about what the building looks like from far away (that's HLD — architecture). You care about: which pieces exist, what each piece does, and how they connect.

Good LEGO design means:
- Each piece has ONE job (a wheel is a wheel, a door is a door)
- Pieces snap together easily but can be swapped (you can replace a red door with a blue one)
- If you need to add a new room, you don't have to rebuild the whole house

Bad LEGO design means:
- One giant piece tries to be the whole house (God class)
- Pieces are glued together permanently (tight coupling)
- Adding anything new means breaking something else (no extensibility)

### Interview Perspective

When interviewers test LLD fundamentals, they're evaluating:

1. **Can you decompose?** — Break a vague problem into concrete classes with clear responsibilities
2. **Do you know your tools?** — ABC vs Protocol vs duck typing, dataclass vs regular class
3. **Can you think about tradeoffs?** — Not just "what" but "why" and "at what cost"
4. **Is your Python idiomatic?** — Type hints, Protocols, properties, clean naming
5. **Do you think about change?** — What happens when requirements evolve?

### Common Mistakes

1. ❌ Starting to code before understanding the problem
2. ❌ Creating a single class that does everything (God class)
3. ❌ Using deep inheritance hierarchies instead of composition
4. ❌ Ignoring Python idioms (writing Java-style Python)
5. ❌ Not using type hints
6. ❌ Hardcoding dependencies instead of injecting them
7. ❌ Never discussing tradeoffs
8. ❌ Over-engineering with patterns before they're needed
9. ❌ Forgetting about thread-safety in concurrent scenarios
10. ❌ Not asking clarifying questions about requirements

### Mental Model / Intuition

Think of LLD as **constructing a team of specialists**:

```
Requirements → "What problems need solving?"
Classes      → "Who are my specialists?"
Methods      → "What can each specialist do?"
Interfaces   → "What language do they speak to each other?"
Composition  → "Who works with whom?"
```

Each specialist (class):
- Has ONE job (Single Responsibility)
- Doesn't need to know how their colleagues work internally (Encapsulation)
- Can be replaced by someone equally qualified (Polymorphism)
- Gets their tools handed to them, doesn't go find them (Dependency Injection)

### Revision Checklist

Before your interview, verify you can answer these:

- [ ] Can I explain LLD vs HLD in one sentence each?
- [ ] Can I identify 5-8 classes from a one-paragraph requirement?
- [ ] Can I explain the difference between ABC, Protocol, and duck typing?
- [ ] Can I write a Python class with proper encapsulation (properties, private attributes)?
- [ ] Can I refactor an inheritance hierarchy into composition?
- [ ] Can I explain Python's MRO (Method Resolution Order)?
- [ ] Can I implement dependency injection without a framework?
- [ ] Can I write a test using fake dependencies?
- [ ] Can I explain what cohesion and coupling mean with examples?
- [ ] Can I identify and fix a God class?
- [ ] Can I draw a simple class diagram (boxes and arrows)?
- [ ] Can I assign responsibilities using the Information Expert principle?
- [ ] Can I name 3 tradeoffs and explain when to favor each side?
- [ ] Can I explain how Python modules/packages affect coupling?
- [ ] Can I list 5 LLD interview red flags to avoid?
- [ ] Can I identify race conditions in a design and suggest fixes?
- [ ] Can I explain entity vs value object with examples?
- [ ] Can I write a frozen dataclass for a value object?
- [ ] Can I use the nouns-and-verbs technique to extract classes from requirements?
- [ ] Can I explain CRC cards and GRASP patterns at a high level?

---

← [README](README.md) | [Next: Design Principles →](02-design-principles.md)
