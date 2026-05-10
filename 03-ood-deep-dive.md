← [Design Principles](02-design-principles.md) | [Next: Design Patterns →](04-design-patterns/00-overview.md)

# Section 3: Object-Oriented Design Deep Dive

Welcome to the advanced OOD section. This isn't theory—it's how real systems fail and succeed. We'll focus on relationships, invariants, side effects, and Python-specific tools that separate "I passed the interview" from "I actually know how to build systems."

---

## 3.1 Class Relationships

When an interviewer asks "what are class relationships?", they want to know if you can model real-world complexity. Here are five fundamental relationships:

### 3.1.1 Association: "Uses-A" Relationship

**What it is**: One class temporarily uses another without strong coupling.

```python
from typing import List

class Employee:
    def __init__(self, name: str):
        self.name = name

class Department:
    def __init__(self, name: str):
        self.name = name
        self.employees: List[Employee] = []
    
    def hire(self, employee: Employee) -> None:
        self.employees.append(employee)
        print(f"{employee.name} hired to {self.name}")

```

# Usage
dept = Department("Engineering")
emp = Employee("Alice")
dept.hire(emp)  # Association: Department uses Employee
**Key trait**: Employee exists independently. Department just borrows it.
### 3.1.2 Dependency: "Temporarily Uses" Relationship
**What it is**: A class needs another class only temporarily, often as a parameter.
```python
from typing import Protocol
class PaymentProcessor(Protocol):
    def process(self, amount: float) -> bool: ...
class Order:
    def __init__(self, item_name: str, price: float):
        self.item_name = item_name
        self.price = price
    
    def checkout(self, processor: PaymentProcessor) -> bool:
        # Temporary dependency on PaymentProcessor
        # We don't own it, we just use it
        return processor.process(self.price)
class StripeProcessor:
    def process(self, amount: float) -> bool:
        print(f"Charging ${amount} via Stripe")
        return True
```

# Usage
order = Order("Laptop", 999.99)
stripe = StripeProcessor()
order.checkout(stripe)  # Dependency: Order depends on PaymentProcessor
**Key trait**: No ownership. Passed in as needed.
### 3.1.3 Aggregation: "Has-A" with Shared Lifecycle
**What it is**: One class contains another, but the contained object can exist independently.
**Bad example first**:
```python
```

# DON'T do this - looks like aggregation but isn't clear
class Team:
    def __init__(self):
        self.members = []
    
    def add_member(self, member) -> None:
        self.members.append(member)
**Good example**:
```python
from typing import List
from dataclasses import dataclass
@dataclass
class Person:
    name: str
    role: str
@dataclass
class Team:
    name: str
    members: List[Person]  # Aggregation: Team has People
    
    def add_member(self, person: Person) -> None:
        self.members.append(person)
    
    def remove_member(self, person: Person) -> None:
        if person in self.members:
            self.members.remove(person)
```

# Usage
alice = Person("Alice", "Engineer")
bob = Person("Bob", "Manager")
team = Team("Platform", [alice])
team.add_member(bob)
# Alice can exist without Team
print(alice.name)  # "Alice" - still exists
**Key trait**: Member exists before and after Team. Team is a container, not a creator/owner.
### 3.1.4 Composition: "Has-A" with Owned Lifecycle
**What it is**: One class owns and creates another. If parent dies, child dies.
**Bad example first**:
```python
```

# DON'T do this - no clear lifecycle
class Car:
    def __init__(self):
        self.engine = None  # Maybe initialized, maybe not
**Good example**:
```python
from dataclasses import dataclass
@dataclass
class Engine:
    horsepower: int
    
    def start(self) -> None:
        print(f"Engine with {self.horsepower}hp starting...")
@dataclass
class Car:
    make: str
    model: str
    engine: Engine  # Composition: Car owns Engine
    
    def __init__(self, make: str, model: str, hp: int):
        self.make = make
        self.model = model
        self.engine = Engine(hp)  # Car creates and owns engine
        print(f"{make} {model} created with engine")
    
    def drive(self) -> None:
        self.engine.start()
```

# Usage
car = Car("Toyota", "Camry", 200)
car.drive()
# Car is destroyed: engine is also destroyed (in garbage collection)
del car  # Engine cleanup happens
**Key trait**: Child is created by parent, dies with parent.
### 3.1.5 Inheritance: "Is-A" Relationship
**Bad example first** (violates Liskov):
```python
```

# DON'T do this
class Bird:
    def fly(self) -> str:
        return "flying"
class Penguin(Bird):
    def fly(self) -> str:
        raise NotImplementedError("Penguins can't fly!")  # WRONG!
**Good example**:
```python
from abc import ABC, abstractmethod
class Animal(ABC):
    @abstractmethod
    def move(self) -> str: ...
class Bird(Animal):
    def move(self) -> str:
        return "flying"
class Penguin(Animal):
    def move(self) -> str:
        return "swimming"
```

# Usage
animals: list[Animal] = [Bird(), Penguin()]
for animal in animals:
    print(animal.move())  # No surprises
**Key trait**: Subclass IS-A valid specialization of superclass (Liskov Substitution Principle).
### 3.1.6 ASCII Diagram: Relationship Types
┌─────────────────────────────────────────────────────────────┐
│ CLASS RELATIONSHIPS AT A GLANCE                              │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  1. ASSOCIATION (uses-a, loose coupling)                   │
│     ┌──────────────┐        ┌──────────────┐                │
│     │ Department   │ ----→  │  Employee    │                │
│     └──────────────┘        └──────────────┘                │
│     Temporary relationship, no ownership                      │
│                                                               │
│  2. DEPENDENCY (temporarily uses)                          │
│     ┌──────────────┐        ┌──────────────┐                │
│     │ Order        │ - - →  │  Processor   │                │
│     └──────────────┘        └──────────────┘                │
│     Passed in, not stored                                    │
│                                                               │
│  3. AGGREGATION (has-a, shared lifecycle)                   │
│     ┌──────────────┐        ┌──────────────┐                │
│     │ Team         │ ◊----→ │  Person      │                │
│     └──────────────┘        └──────────────┘                │
│     Parent can be destroyed without killing child            │
│                                                               │
│  4. COMPOSITION (has-a, owned lifecycle)                    │
│     ┌──────────────┐        ┌──────────────┐                │
│     │ Car          │ ♦----→ │  Engine      │                │
│     └──────────────┘        └──────────────┘                │
│     Child destroyed when parent is destroyed                │
│                                                               │
│  5. INHERITANCE (is-a)                                      │
│      ▲                                                        │
│      │                                                        │
│     ┌┴─────────────┐                                         │
│     │ Animal (ABC) │                                         │
│     └────┬────┬────┘                                         │
│          │    │                                              │
│      ┌───┴──┐ └───┬───┐                                     │
│      │      │     │   │                                      │
│    Dog    Cat   Bird Penguin                                │
│                                                               │
└─────────────────────────────────────────────────────────────┘
### 3.1.7 Interview: What Interviewers Want to Hear
When asked "What are class relationships?", say this:
> "There are five main relationships. **Association** is the loosest—one class uses another temporarily without ownership. **Dependency** is even more temporary—we only need it within a method. **Aggregation** means we have a collection of objects that can exist independently—think a Team containing People. **Composition** is stronger—we own and create what we contain, like a Car creating its Engine. **Inheritance** is 'is-a'—but the key is Liskov Substitution: a subclass must be usable anywhere the parent is used.
>
> The key insight: looser coupling is better. Start with association/dependency, use composition carefully for ownership, avoid inheritance unless truly 'is-a', and be explicit about lifecycle management."
---
## 3.2 Aggregation vs Composition: Lifecycle Matters
The difference seems subtle but affects everything: memory, testing, and system design.
### 3.2.1 Real-World Analogy
**Composition: Car and Engine**
- A car manufactures its own engine
- The engine is born when the car is born
- The engine dies when the car dies
- You can't take the engine to another car (it's hardwired)
**Aggregation: University and Department**
- The university contains departments
- Departments existed before this university instance
- If the university closes, departments can transfer to another university
- Departments are independent entities that aggregate into a university
### 3.2.2 Python Implementation: Composition
```python
from dataclasses import dataclass
from typing import Optional
@dataclass
class Engine:
    displacement_cc: int
    fuel_type: str
    
    def __init__(self, displacement_cc: int, fuel_type: str):
        self.displacement_cc = displacement_cc
        self.fuel_type = fuel_type
        print(f"Engine created: {displacement_cc}cc, {fuel_type}")
    
    def __del__(self):
        print(f"Engine destroyed: {self.displacement_cc}cc")
class Car:
    def __init__(self, make: str, model: str):
        self.make = make
        self.model = model
        self.engine = Engine(2000, "gasoline")  # Car OWNS engine
        print(f"Car created: {make} {model}")
    
    def __del__(self):
        print(f"Car destroyed: {self.make} {self.model}")
        # Engine will be garbage collected too
```

# Usage
car = Car("Toyota", "Camry")
print("---")
del car  # Both car and engine destroyed
# Output:
# Engine created: 2000cc, gasoline
# Car created: Toyota Camry
# ---
# Car destroyed: Toyota Camry
# Engine destroyed: 2000cc
### 3.2.3 Python Implementation: Aggregation
```python
from dataclasses import dataclass
from typing import List
@dataclass
class Department:
    name: str
@dataclass
class Professor:
    name: str
    department: Optional[Department] = None
    
    def __del__(self):
        print(f"Professor {self.name} destroyed")
@dataclass
class University:
    name: str
    departments: List[Department]
    professors: List[Professor]
    
    def add_professor(self, prof: Professor) -> None:
        self.professors.append(prof)
        print(f"Professor {prof.name} joined {self.name}")
    
    def __del__(self):
        print(f"University {self.name} destroyed")
        # Professors are NOT destroyed with university
```

# Usage
prof1 = Professor("Dr. Smith")
prof2 = Professor("Dr. Johnson")
dept = Department("CS")
uni = University("MIT", [dept], [prof1, prof2])
print("---")
del uni  # University destroyed, but professors still exist
print("---")
print(f"Professor still exists: {prof1.name}")
# Output:
# ---
# University MIT destroyed
# ---
# Professor still exists: Dr. Smith
# (Later when the program ends, professors are destroyed)
### 3.2.4 How Python's Garbage Collector Affects Semantics
Python uses reference counting with cycle detection. This affects composition/aggregation:
```python
from weakref import ref
from typing import Optional
class ComposedChild:
    def __init__(self, name: str):
        self.name = name
    
    def __del__(self):
        print(f"Child {self.name} destroyed")
class ComposedParent:
    def __init__(self, name: str):
        self.name = name
        self.child = ComposedChild("child1")  # Strong reference
class AggregatedChild:
    def __init__(self, name: str):
        self.name = name
    
    def __del__(self):
        print(f"AggregatedChild {self.name} destroyed")
class AggregatedParent:
    def __init__(self, name: str):
        self.name = name
        self.children_refs: list[ref] = []
    
    def add_child(self, child: AggregatedChild) -> None:
        self.children_refs.append(ref(child))  # Weak reference
```

# Usage
parent = ComposedParent("p1")
del parent  # Child destroyed with parent
print("---")
child = AggregatedChild("c1")
parent2 = AggregatedParent("p2")
parent2.add_child(child)
del parent2  # Child still exists
print(f"Child still there: {child.name}")
**Key insight**: In Python, use weak references for aggregation to prevent accidental circular references.
### 3.2.5 When the Distinction Matters in Interviews (and When It Doesn't)
**Matters:**
- When designing persistent entities (databases, microservices)
- When lifetime management affects memory/resources
- When you're designing for testability (aggregation is easier to mock)
**Doesn't really matter:**
- Most everyday Python code (garbage collection handles it)
- When explaining to non-technical stakeholders
- In quick prototypes
**Interview answer**:
> "Composition means strong ownership—the child can't exist outside the parent. Aggregation is looser—children are independent. In Python, the distinction is less critical than in C++ because of garbage collection, but it matters for API design. I'd use composition when the child is truly part of the parent (Car-Engine), and aggregation when the child is independent (University-Department)."
---
## 3.3 Dependency vs Association
These two are often confused. Here's the difference:
### 3.3.1 Association: Field/Collection
```python
from dataclasses import dataclass
from typing import List
@dataclass
class Person:
    name: str
@dataclass
class Company:
    name: str
    employees: List[Person]  # ASSOCIATION: stored field
    
    def get_team_size(self) -> int:
        return len(self.employees)
```

**Traits**:
- Stored as a field
- Long-lived
- Can be queried multiple times
- Part of the state
### 3.3.2 Dependency: Parameter/Temporary
```python
from typing import Protocol
class Logger(Protocol):
    def log(self, msg: str) -> None: ...
@dataclass
class DataProcessor:
    data: str
    
    def process(self, logger: Logger) -> str:  # DEPENDENCY: parameter
        logger.log("Starting processing")
        result = self.data.upper()
        logger.log("Done")
        return result
```

**Traits**:
- Passed as parameter
- Short-lived (just for the method)
- Not stored
- Not part of the state
### 3.3.3 How to Identify Which You Need
**Ask these questions:**
1. **Does the class need this object for its entire lifetime?** → Association
2. **Does it only need it for a specific operation?** → Dependency
3. **Can you test the class without this object?** → Dependency
4. **Must you initialize this object in `__init__`?** → Association
5. **Can you pass it in as a parameter?** → Dependency
**Example: Building a Report Generator**
```python
from dataclasses import dataclass
from typing import Protocol
class Database(Protocol):
    def query(self, sql: str) -> list: ...
class Formatter(Protocol):
    def format(self, data: list) -> str: ...
@dataclass
class ReportGenerator:
    name: str
    db: Database  # ASSOCIATION: we always need the database
    
    def generate_report(self, formatter: Formatter) -> str:  # DEPENDENCY
        # We only need formatter for this operation
        data = self.db.query("SELECT * FROM metrics")
        return formatter.format(data)
```

# The database is part of ReportGenerator's identity
# The formatter is just a tool for one job
---
## 3.4 Mutable vs Immutable Objects
This is about design intent, not just language features.
### 3.4.1 Why Immutability is a Design Choice
Mutable objects are convenient but dangerous:
```python
from dataclasses import dataclass
```

# BAD: Mutable by default
@dataclass
class Money:
    amount: float
    currency: str
price = Money(99.99, "USD")
discounted_price = price
discounted_price.amount = 49.99  # OOPS! Changed original too!
print(price.amount)  # 49.99 (surprised!) 
# This is a reference, not a copy
assert price is discounted_price
Immutable objects prevent this:
```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Money:
    amount: float
    currency: str
price = Money(99.99, "USD")
```

# discounted_price = price
# discounted_price.amount = 49.99  # ERROR! frozen=True prevents mutation
# Instead, create new:
discounted_price = Money(49.99, price.currency)
print(price.amount)  # Still 99.99
### 3.4.2 Python Tools for Immutability
**Tool 1: @dataclass(frozen=True)**
```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Point:
    x: float
    y: float
    
    def move(self, dx: float, dy: float) -> 'Point':
        return Point(self.x + dx, self.y + dy)
p1 = Point(0, 0)
```

# p1.x = 5  # ERROR: frozen=True
p2 = p1.move(5, 10)
print(p1)  # Point(x=0, y=0)
print(p2)  # Point(x=5, y=10)
**Tool 2: NamedTuple**
```python
from typing import NamedTuple
class Point(NamedTuple):
    x: float
    y: float
    
    def move(self, dx: float, dy: float) -> 'Point':
        return Point(self.x + dx, self.y + dy)
p1 = Point(0, 0)
```

# p1.x = 5  # ERROR: NamedTuple is immutable
p2 = p1.move(5, 10)
**Tool 3: __slots__ for memory efficiency**
```python
from dataclasses import dataclass
@dataclass(frozen=True, slots=True)  # Python 3.10+
class Coordinate:
    lat: float
    lon: float
```

# __slots__ prevents __dict__, saves memory
c = Coordinate(40.7128, -74.0060)
# c.new_attr = "test"  # ERROR: no __dict__
### 3.4.3 When to Use Mutable vs Immutable
| Scenario | Use Mutable | Use Immutable |
|----------|------------|---------------|
| Value Object (Money, Point) | ❌ | ✅ |
| Entity (User, Order) | ✅ | ❌ |
| Passed as parameter | ⚠️ Risky | ✅ Safe |
| Used as dict key | ❌ | ✅ |
| Cached/Reused | ❌ | ✅ |
| Performance-critical (many copies) | ✅ | ⚠️ |
| Multi-threaded access | ✅ With locks | ✅ Safe |
### 3.4.4 Thread Safety Implications
**Mutable + Multi-threaded = Disaster**
```python
from dataclasses import dataclass
import threading
@dataclass
class BankAccount:
    balance: float
account = BankAccount(100.0)
def withdraw(amount: float) -> None:
    current = account.balance
    # Thread 1 here: current = 100
    # Context switch to Thread 2
    # Thread 2: current = 100 (reads same value!)
    # Context switch back to Thread 1
    account.balance = current - amount  # balance = 100 - 50 = 50
    # Thread 2 also does: balance = 100 - 30 = 70
    # Result: only one withdrawal was subtracted!
threads = [
    threading.Thread(target=withdraw, args=(50,)),
    threading.Thread(target=withdraw, args=(30,))
]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(account.balance)  # Should be 20, but might be 50 or 70!
```

**Immutable + Multi-threaded = Safe**
```python
from dataclasses import dataclass
import threading
@dataclass(frozen=True)
class Money:
    amount: float
class SafeBankAccount:
    def __init__(self, initial: float):
        self.balance = Money(initial)
    
    def withdraw(self, amount: float) -> bool:
        # No race condition: we create a new Money object
        new_balance = self.balance.amount - amount
        if new_balance >= 0:
            self.balance = Money(new_balance)
            return True
        return False
```

# Even with threading, Money objects can't be corrupted
### 3.4.5 Performance: Copy-on-Write vs In-Place
**Immutable (copy-on-write)**:
- Every change creates a new object
- Memory overhead
- But: string interning, cached hashes, structural sharing (in functional languages)
```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Version:
    number: int
```

# Copy-on-write: creates new object
v1 = Version(1)
v2 = Version(2)  # New object
# Memory: both objects stored
**Mutable (in-place)**:
- Changes modify existing object
- Single object in memory
- But: harder to reason about, thread-unsafe
```python
@dataclass
class MutableVersion:
    number: int
v = MutableVersion(1)
v.number = 2  # Modifies in-place
```

# Memory: still one object
**Interview answer**:
> "For value objects and domain concepts, immutability is better—it prevents bugs and makes the code more predictable. Immutable objects are always thread-safe, can be cached, and used as dictionary keys. The memory overhead is usually worth it. For mutable entities like User or Order, mutability is necessary to track state changes, but we must be careful with thread safety."
---
## 3.5 Entity vs Value Object (Domain-Driven Design)
This distinction is crucial in real system design.
### 3.5.1 Entity: Identity Matters
An Entity is defined by its identity, not its attributes. Two users with the same email are different entities.
```python
from dataclasses import dataclass
from uuid import UUID, uuid4
@dataclass
class User:
    id: UUID  # Identity
    email: str
    name: str
    
    def __eq__(self, other: object) -> bool:
        if not isinstance(other, User):
            return NotImplemented
        return self.id == other.id  # Only id matters for equality
    
    def __hash__(self) -> int:
        return hash(self.id)
```

# Two users with same data but different ids are different
user1 = User(uuid4(), "alice@example.com", "Alice")
user2 = User(uuid4(), "alice@example.com", "Alice")
assert user1 != user2  # Different identities
### 3.5.2 Value Object: Value Matters
A Value Object is defined by its attributes. Two Money objects with $100 USD are identical.
```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Money:
    amount: float
    currency: str
    
    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Money):
            return NotImplemented
        return self.amount == other.amount and self.currency == other.currency
    
    def __hash__(self) -> int:
        return hash((self.amount, self.currency))
```

# Two Money objects with same value are identical
money1 = Money(100.0, "USD")
money2 = Money(100.0, "USD")
assert money1 == money2  # Same value objects are equal
assert money1 is not money2  # But different objects in memory
### 3.5.3 Real-World Examples
```python
from dataclasses import dataclass
from datetime import datetime
from uuid import UUID, uuid4
from enum import Enum
```

# ENTITIES
@dataclass
class Order:
    id: UUID  # Identity
    user_id: UUID
    created_at: datetime
    total: float
    
    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Order):
            return NotImplemented
        return self.id == other.id
    
    def __hash__(self) -> int:
        return hash(self.id)
@dataclass
class Product:
    sku: str  # Identity
    name: str
    price: float
    
    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Product):
            return NotImplemented
        return self.sku == other.sku
    
    def __hash__(self) -> int:
        return hash(self.sku)
# VALUE OBJECTS
@dataclass(frozen=True)
class Address:
    street: str
    city: str
    state: str
    zip_code: str
    
    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Address):
            return NotImplemented
        return (self.street == other.street and 
                self.city == other.city and 
                self.state == other.state and 
                self.zip_code == other.zip_code)
    
    def __hash__(self) -> int:
        return hash((self.street, self.city, self.state, self.zip_code))
@dataclass(frozen=True)
class DateRange:
    start: datetime
    end: datetime
    
    def __post_init__(self):
        if self.start > self.end:
            raise ValueError("start must be before end")
    
    def duration_days(self) -> int:
        return (self.end - self.start).days
# Usage
addr1 = Address("123 Main St", "NYC", "NY", "10001")
addr2 = Address("123 Main St", "NYC", "NY", "10001")
assert addr1 == addr2 and addr1 is not addr2  # Value objects
order1 = Order(uuid4(), uuid4(), datetime.now(), 99.99)
order2 = Order(order1.id, order1.user_id, order1.created_at, 99.99)
assert order1 == order2 and order1 is order2  # Wait, same object?
# No, different Order objects but same identity
order1b = Order(order1.id, uuid4(), datetime.now(), 200.0)
assert order1 == order1b  # Same id = same order
### 3.5.4 How to Decide Which to Use
┌─────────────────────────────────────────────────────────┐
│ ENTITY vs VALUE OBJECT DECISION TREE                    │
├─────────────────────────────────────────────────────────┤
│                                                          │
│ Q1: Does it have a unique identity?                    │
│     YES → Entity (User, Order, Account)                │
│     NO → Might be Value Object                         │
│                                                          │
│ Q2: Do two instances with same data = same thing?      │
│     YES → Value Object (Money, Address)                │
│     NO → Entity                                         │
│                                                          │
│ Q3: Is it immutable in the domain?                     │
│     YES → Value Object (DateRange, Color)              │
│     NO → Entity                                         │
│                                                          │
│ Q4: Will it be used as a key?                          │
│     YES → Value Object (frozen=True)                   │
│     NO → Could be either                               │
│                                                          │
└─────────────────────────────────────────────────────────┘
### 3.5.5 Interview Walk-Through
**Scenario**: Design a hotel booking system.
**Your answer**:
> "I'd have Entities for Hotel, Room, and Booking—each needs a unique identity to track them. For Booking specifically, I'd track the ID even though I also want to be able to retrieve it by confirmation code.
>
> For Value Objects, I'd use DateRange for check-in to check-out, Address for the hotel location, Price for nightly rate, and GuestInfo for name/email/phone.
>
> This distinction matters because Entities need a database ID and change over time (booking status changes), while Value Objects are immutable and can be compared by value. When I update a Room's Address, I can just replace the object. When I update a Booking's status, I update the Entity and increment a version or create an audit log."
---
## 3.6 Rich Domain Model vs Anemic Domain Model
This is about where behavior lives.
### 3.6.1 Anemic Domain Model (Anti-Pattern)
```python
from dataclasses import dataclass
```

# Pure data, no behavior
@dataclass
class User:
    id: int
    name: str
    email: str
    is_premium: bool
# Behavior is elsewhere (service layer)
class UserService:
    def upgrade_to_premium(self, user: User, payment_token: str) -> bool:
        # Service handles the business logic
        if not self._process_payment(user, payment_token):
            return False
        user.is_premium = True
        return True
    
    def _process_payment(self, user: User, token: str) -> bool:
        # Payment logic
        return True
# Problems:
# 1. User doesn't know how to upgrade itself
# 2. Business rules scattered across services
# 3. Hard to test (domain logic tangled with service logic)
# 4. Anemic models encourage big services
### 3.6.2 Rich Domain Model (Better)
```python
from dataclasses import dataclass
from enum import Enum
from datetime import datetime, timedelta
class SubscriptionStatus(Enum):
    FREE = "free"
    PREMIUM = "premium"
    PREMIUM_CANCELLED = "premium_cancelled"
@dataclass
class User:
    id: int
    name: str
    email: str
    subscription_status: SubscriptionStatus
    premium_expiry: datetime | None = None
    
    def upgrade_to_premium(self, payment_token: str, processor: 'PaymentProcessor') -> bool:
        """Business logic lives on the User"""
        if self.subscription_status == SubscriptionStatus.PREMIUM:
            raise ValueError("Already premium")
        
        # Process payment
        if not processor.process(self.email, payment_token, 9.99):
            return False
        
        # Update state
        self.subscription_status = SubscriptionStatus.PREMIUM
        self.premium_expiry = datetime.now() + timedelta(days=30)
        return True
    
    def cancel_subscription(self) -> None:
        """Business logic: cancellation"""
        if self.subscription_status != SubscriptionStatus.PREMIUM:
            raise ValueError("Not a premium subscriber")
        
        self.subscription_status = SubscriptionStatus.PREMIUM_CANCELLED
        # Refund logic could go here
    
    def has_premium_access(self) -> bool:
        """Query: is the user currently able to use premium features?"""
        if self.subscription_status != SubscriptionStatus.PREMIUM:
            return False
        if self.premium_expiry is None:
            return False
        return datetime.now() < self.premium_expiry
```

# Benefits:
# 1. User knows its own rules
# 2. Encapsulation: UserService doesn't need to know subscription logic
# 3. Testable: test User in isolation
### 3.6.3 When Anemic Models Are Actually Fine
Anemic models are acceptable when they're **Anemic By Design** (not by accident):
```python
from dataclasses import dataclass
from typing import Any
```

# DTO: Data Transfer Object for API boundaries
@dataclass
class UserDTO:
    id: int
    name: str
    email: str
    is_premium: bool
# This is fine! DTOs are meant to be dumb data containers
# They transfer data across service boundaries
def fetch_user_from_api() -> UserDTO:
    # Comes from external API
    return UserDTO(
        id=1,
        name="Alice",
        email="alice@example.com",
        is_premium=True
    )
# Response model for API responses
@dataclass
class CreateUserResponse:
    user_id: int
    created_at: str
    status: str
# API responses can be anemic—they're serialization, not domain
**The key**: Anemic models are OK for DTOs and API responses (cross-boundary data). Bad when they're your core domain objects.
### 3.6.4 Evolving from Anemic to Rich
```python
from dataclasses import dataclass
```

# BEFORE: Anemic
@dataclass
class BankAccount:
    id: int
    balance: float
# Service handles logic
class AccountService:
    def withdraw(self, account: BankAccount, amount: float) -> bool:
        if amount > account.balance:
            return False
        account.balance -= amount
        return True
# AFTER: Rich
@dataclass
class BankAccount:
    id: int
    balance: float
    
    def can_withdraw(self, amount: float) -> bool:
        """Invariant check"""
        return amount > 0 and amount <= self.balance
    
    def withdraw(self, amount: float) -> None:
        """Business operation"""
        if not self.can_withdraw(amount):
            raise ValueError(f"Cannot withdraw {amount}")
        self.balance -= amount
    
    def deposit(self, amount: float) -> None:
        """Business operation"""
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self.balance += amount
# Now the service is simpler:
class AccountService:
    def __init__(self, repository):
        self.repository = repository
    
    def withdraw(self, account_id: int, amount: float) -> None:
        account = self.repository.get(account_id)
        account.withdraw(amount)  # Logic on domain
        self.repository.save(account)
### 3.6.5 Adding Behavior to Dataclasses
```python
from dataclasses import dataclass, field
from typing import List
from datetime import datetime
@dataclass
class OrderItem:
    product_id: int
    quantity: int
    unit_price: float
    
    def subtotal(self) -> float:
        return self.quantity * self.unit_price
@dataclass
class Order:
    id: int
    user_id: int
    items: List[OrderItem] = field(default_factory=list)
    created_at: datetime = field(default_factory=datetime.now)
    status: str = "pending"
    
    def add_item(self, item: OrderItem) -> None:
        if self.status != "pending":
            raise ValueError("Cannot add items to completed order")
        self.items.append(item)
    
    def total(self) -> float:
        return sum(item.subtotal() for item in self.items)
    
    def can_confirm(self) -> bool:
        return len(self.items) > 0 and self.total() > 0
    
    def confirm(self) -> None:
        if not self.can_confirm():
            raise ValueError("Order cannot be confirmed")
        self.status = "confirmed"
```

# Usage
order = Order(id=1, user_id=100)
order.add_item(OrderItem(product_id=50, quantity=2, unit_price=25.0))
order.add_item(OrderItem(product_id=51, quantity=1, unit_price=99.99))
print(order.total())  # 149.99
if order.can_confirm():
    order.confirm()
**Interview answer**:
> "I use Rich Domain Models—business logic lives on the domain objects, not in services. This makes the code more maintainable and testable. Services orchestrate; domains decide. However, I accept anemic DTOs at API boundaries—that's their job. The key is distinguishing between the two."
---
## 3.7 DTOs (Data Transfer Objects)
DTOs are dumb by design—they solve a specific problem.
### 3.7.1 What DTOs Are and Why They Exist
**Problem**: Your domain model (Rich, full of logic) becomes messy when serializing to JSON.
```python
from dataclasses import dataclass
from datetime import datetime
@dataclass
class Order:
    id: int
    user_id: int
    items: list  # Complex objects
    total: float
    created_at: datetime
    status: str
    
    def total(self) -> float:
        # Business logic
        pass
```

# When serializing to JSON, what do you include?
# - user_id? (internal ID, maybe don't expose)
# - items? (Complex nested objects, hard to serialize)
# - status? (Enum, needs conversion)
# - created_at? (datetime, needs formatting)
**Solution**: Use a DTO for the API response:
```python
from dataclasses import dataclass
from typing import List
from datetime import datetime
@dataclass  # Anemic by design
class OrderItemDTO:
    product_id: int
    product_name: str  # Denormalized for API
    quantity: int
    price: float
@dataclass  # Anemic by design
class OrderDTO:
    id: int
    order_items: List[OrderItemDTO]
    total: float
    created_at_iso: str  # Pre-formatted
    status: str
```

# Now it's easy to serialize:
import json
# json.dumps(order_dto.__dict__)  # Works!
### 3.7.2 Python: dataclass as DTO
```python
from dataclasses import dataclass, asdict
from typing import Optional
@dataclass
class UserDTO:
    id: int
    username: str
    email: str
    profile_picture_url: Optional[str] = None
```

# Simple to create
user_dto = UserDTO(id=1, username="alice", email="alice@ex.com")
# Simple to serialize
import json
json.dumps(asdict(user_dto))
# Output: {"id": 1, "username": "alice", "email": "alice@ex.com", ...}
### 3.7.3 Pydantic BaseModel as DTO
Pydantic adds validation, making it better for API boundaries:
```python
from pydantic import BaseModel, EmailStr, HttpUrl
from typing import Optional
class UserDTO(BaseModel):
    id: int
    username: str
    email: EmailStr  # Validates email format
    profile_url: Optional[HttpUrl] = None
```

# Validation happens on creation
try:
    user_dto = UserDTO(
        id=1,
        username="alice",
        email="not-an-email",  # Validation fails
    )
except Exception as e:
    print(f"Validation error: {e}")
# Serialization is built-in
user_dto = UserDTO(id=1, username="alice", email="alice@ex.com")
user_dto.model_dump_json()  # Perfect for API responses
### 3.7.4 When to Use DTOs vs Domain Objects
| Scenario | Use DTO | Use Domain |
|----------|---------|-----------|
| API response/request | ✅ | ❌ |
| Cross-service communication | ✅ | ⚠️ |
| Database persistence | ❌ | ✅ |
| Business logic | ❌ | ✅ |
| Mapping from ORM | ✅ | ❌ |
| Internal service code | ❌ | ✅ |
### 3.7.5 Mapping Between Layers
```python
from dataclasses import dataclass
```

# Domain object (rich, full of logic)
@dataclass
class User:
    id: int
    email: str
    password_hash: str
    created_at: str
    
    def verify_password(self, password: str) -> bool:
        # Domain logic
        pass
# DTO for API response
@dataclass
class UserDTO:
    id: int
    email: str
    created_at: str
# Mapper
class UserMapper:
    @staticmethod
    def to_dto(user: User) -> UserDTO:
        """Domain → DTO (for API response)"""
        return UserDTO(
            id=user.id,
            email=user.email,
            created_at=user.created_at,
            # Note: password_hash is NOT included
        )
    
    @staticmethod
    def to_domain(user_dto: UserDTO, password_hash: str) -> User:
        """DTO → Domain (for API request)"""
        return User(
            id=user_dto.id,
            email=user_dto.email,
            password_hash=password_hash,
            created_at=user_dto.created_at,
        )
# Usage
user = User(id=1, email="alice@ex.com", password_hash="...", created_at="2024-01-01")
response_dto = UserMapper.to_dto(user)
print(response_dto)  # UserDTO with no password
**Interview answer**:
> "DTOs are intentionally simple—no business logic. They live at service boundaries (API, messaging, database) and make serialization explicit. When mapping between layers, I'm strict about what data flows where. Domain objects are internal; DTOs are the contract with the outside world."
---
## 3.8 Builders
When `__init__` has too many parameters, use a Builder.
### 3.8.1 The Problem: Too Many Parameters
```python
from dataclasses import dataclass
from typing import Optional
@dataclass
class DatabaseConnection:
    host: str
    port: int
    username: str
    password: str
    database: str
    ssl_enabled: bool = False
    connection_timeout: int = 30
    read_timeout: int = 30
    max_retries: int = 3
    retry_backoff: float = 1.0
    pool_size: int = 10
    log_level: str = "INFO"
```

# Creating an instance is painful:
conn = DatabaseConnection(
    host="localhost",
    port=5432,
    username="admin",
    password="secret",
    database="mydb",
    ssl_enabled=True,
    connection_timeout=60,
    read_timeout=45,
    max_retries=5,
    retry_backoff=2.0,
    pool_size=20,
    log_level="DEBUG"
)
# Which parameter is which? Easy to mix up.
### 3.8.2 Solution 1: dataclass with default_factory
```python
from dataclasses import dataclass, field
from typing import Optional
@dataclass
class DatabaseConfig:
    host: str
    port: int
    username: str
    password: str
    database: str
    ssl_enabled: bool = False
    connection_timeout: int = 30
    read_timeout: int = 30
    max_retries: int = 3
    retry_backoff: float = 1.0
    pool_size: int = 10
    log_level: str = "INFO"
```

# Keyword arguments help
config = DatabaseConfig(
    host="localhost",
    port=5432,
    username="admin",
    password="secret",
    database="mydb",
    ssl_enabled=True,
    connection_timeout=60,
)
# Better, but still verbose for defaults
### 3.8.3 Solution 2: Fluent Builder Pattern
```python
from dataclasses import dataclass
@dataclass
class DatabaseConfig:
    host: str
    port: int
    username: str
    password: str
    database: str
    ssl_enabled: bool = False
    connection_timeout: int = 30
    read_timeout: int = 30
    max_retries: int = 3
    retry_backoff: float = 1.0
    pool_size: int = 10
    log_level: str = "INFO"
class DatabaseConfigBuilder:
    def __init__(self, host: str, port: int, username: str, password: str, database: str):
        self.host = host
        self.port = port
        self.username = username
        self.password = password
        self.database = database
        self.ssl_enabled = False
        self.connection_timeout = 30
        self.read_timeout = 30
        self.max_retries = 3
        self.retry_backoff = 1.0
        self.pool_size = 10
        self.log_level = "INFO"
    
    def with_ssl(self, enabled: bool = True) -> 'DatabaseConfigBuilder':
        self.ssl_enabled = enabled
        return self  # Return self for chaining
    
    def with_connection_timeout(self, timeout: int) -> 'DatabaseConfigBuilder':
        self.connection_timeout = timeout
        return self
    
    def with_read_timeout(self, timeout: int) -> 'DatabaseConfigBuilder':
        self.read_timeout = timeout
        return self
    
    def with_max_retries(self, retries: int) -> 'DatabaseConfigBuilder':
        self.max_retries = retries
        return self
    
    def with_pool_size(self, size: int) -> 'DatabaseConfigBuilder':
        self.pool_size = size
        return self
    
    def with_log_level(self, level: str) -> 'DatabaseConfigBuilder':
        self.log_level = level
        return self
    
    def build(self) -> DatabaseConfig:
        return DatabaseConfig(
            host=self.host,
            port=self.port,
            username=self.username,
            password=self.password,
            database=self.database,
            ssl_enabled=self.ssl_enabled,
            connection_timeout=self.connection_timeout,
            read_timeout=self.read_timeout,
            max_retries=self.max_retries,
            retry_backoff=self.retry_backoff,
            pool_size=self.pool_size,
            log_level=self.log_level,
        )
```

# Usage: Beautiful and readable!
config = (DatabaseConfigBuilder("localhost", 5432, "admin", "secret", "mydb")
    .with_ssl()
    .with_connection_timeout(60)
    .with_read_timeout(45)
    .with_max_retries(5)
    .with_pool_size(20)
    .with_log_level("DEBUG")
    .build())
### 3.8.4 When to Use Builder vs Factory vs __init__
┌─────────────────────────────────────────────────┐
│ CREATION METHOD DECISION TABLE                   │
├─────────────────────────────────────────────────┤
│                                                  │
│ __init__:                                        │
│ - Simple objects (< 3 parameters)               │
│ - All parameters required                       │
│ - Example: Point(x=1, y=2)                      │
│                                                  │
│ Factory Function:                                │
│ - Complex creation logic                        │
│ - Multiple strategies                           │
│ - Example: create_user_from_json()              │
│                                                  │
│ Builder:                                         │
│ - Many optional parameters                      │
│ - Readability matters                           │
│ - Example: DatabaseConfigBuilder                │
│                                                  │
│ Dataclass with defaults:                        │
│ - Many parameters but simple                    │
│ - No complex logic                              │
│ - Example: @dataclass class Config: ...          │
│                                                  │
└─────────────────────────────────────────────────┘
---
## 3.9 Fluent APIs and Method Chaining
Fluent APIs make code read like prose.
### 3.9.1 What Fluent APIs Look Like
```python
```

# Fluent API example (SQL-like)
query = (Query("users")
    .select("id", "name", "email")
    .where("age", ">", 18)
    .order_by("created_at", "DESC")
    .limit(10))
result = query.execute()
### 3.9.2 How to Implement (return self)
```python
from typing import List, Callable, Any
class QueryBuilder:
    def __init__(self, table: str):
        self.table = table
        self._selects: List[str] = ["*"]
        self._wheres: List[tuple] = []
        self._order: tuple | None = None
        self._limit: int | None = None
    
    def select(self, *columns: str) -> 'QueryBuilder':
        self._selects = list(columns)
        return self  # KEY: return self for chaining
    
    def where(self, column: str, operator: str, value: Any) -> 'QueryBuilder':
        self._wheres.append((column, operator, value))
        return self
    
    def order_by(self, column: str, direction: str = "ASC") -> 'QueryBuilder':
        self._order = (column, direction)
        return self
    
    def limit(self, num: int) -> 'QueryBuilder':
        self._limit = num
        return self
    
    def build_sql(self) -> str:
        sql = f"SELECT {', '.join(self._selects)} FROM {self.table}"
        
        if self._wheres:
            where_clauses = [f"{col} {op} '{val}'" for col, op, val in self._wheres]
            sql += " WHERE " + " AND ".join(where_clauses)
        
        if self._order:
            sql += f" ORDER BY {self._order[0]} {self._order[1]}"
        
        if self._limit:
            sql += f" LIMIT {self._limit}"
        
        return sql
```

# Usage
query = (QueryBuilder("users")
    .select("id", "name", "email")
    .where("age", ">", 18)
    .order_by("created_at", "DESC")
    .limit(10))
print(query.build_sql())
# SELECT id, name, email FROM users WHERE age > '18' ORDER BY created_at DESC LIMIT 10
### 3.9.3 When Method Chaining is Good vs When It Hurts Readability
**Good for method chaining:**
- Logical sequence of operations
- Each step is clear
- Modifies same object
```python
```

# Good: clear sequence
result = (UserBuilder()
    .with_name("Alice")
    .with_email("alice@ex.com")
    .with_premium()
    .build())
**Bad for method chaining:**
- Deep nesting (hard to read)
- Complex logic per step
- Unrelated operations
```python
```

# BAD: too much logic
result = (processor
    .validate_input(data)
    .transform_schema(schema)
    .apply_filters(filters)
    .cache_result()
    .serialize_json()
    .compress_gzip()
    .authenticate()
    .log_metrics())
# BETTER: break it up
validated = processor.validate_input(data)
transformed = processor.transform_schema(transformed, schema)
filtered = processor.apply_filters(transformed, filters)
cached = cache_service.store(filtered)
serialized = serializer.to_json(cached)
compressed = compressor.gzip(serialized)
authenticated = auth.verify(compressed)
logged = metrics.record(authenticated)
### 3.9.4 Python Builder with Method Chaining Example
```python
from dataclasses import dataclass
from typing import Optional
from enum import Enum
class PizzaSize(Enum):
    SMALL = "small"
    MEDIUM = "medium"
    LARGE = "large"
@dataclass
class Pizza:
    size: PizzaSize
    toppings: list[str]
    extra_cheese: bool
    stuffed_crust: bool
    
    def describe(self) -> str:
        desc = f"{self.size.value.upper()} pizza"
        if self.toppings:
            desc += f" with {', '.join(self.toppings)}"
        if self.extra_cheese:
            desc += " (extra cheese)"
        if self.stuffed_crust:
            desc += " (stuffed crust)"
        return desc
class PizzaBuilder:
    def __init__(self) -> None:
        self.size = PizzaSize.MEDIUM
        self.toppings: list[str] = []
        self.extra_cheese = False
        self.stuffed_crust = False
    
    def size(self, size: PizzaSize) -> 'PizzaBuilder':
        self.size = size
        return self
    
    def add_topping(self, topping: str) -> 'PizzaBuilder':
        self.toppings.append(topping)
        return self
    
    def with_extra_cheese(self) -> 'PizzaBuilder':
        self.extra_cheese = True
        return self
    
    def with_stuffed_crust(self) -> 'PizzaBuilder':
        self.stuffed_crust = True
        return self
    
    def build(self) -> Pizza:
        return Pizza(
            size=self.size,
            toppings=self.toppings,
            extra_cheese=self.extra_cheese,
            stuffed_crust=self.stuffed_crust,
        )
```

# Usage
pizza = (PizzaBuilder()
    .size(PizzaSize.LARGE)
    .add_topping("pepperoni")
    .add_topping("mushrooms")
    .with_extra_cheese()
    .with_stuffed_crust()
    .build())
print(pizza.describe())
---
## 3.10 Invariants
An invariant is a condition that must always be true.
### 3.10.1 What Class Invariants Are
```python
from dataclasses import dataclass
```

# Example: BankAccount invariant
# "balance must never be negative"
@dataclass
class BadBankAccount:
    balance: float
# Problem: no enforcer
account = BadBankAccount(-50.0)  # Oops! Broken invariant
### 3.10.2 How to Enforce Invariants in Python
**Method 1: __init__ validation**
```python
from dataclasses import dataclass
@dataclass
class BankAccount:
    balance: float
    
    def __init__(self, balance: float):
        if balance < 0:
            raise ValueError("Balance cannot be negative")
        self.balance = balance
```

# Usage
try:
    account = BankAccount(-50)
except ValueError as e:
    print(f"Error: {e}")
account = BankAccount(100)  # OK
**Method 2: __post_init__ with dataclass**
```python
from dataclasses import dataclass
@dataclass
class BankAccount:
    balance: float
    
    def __post_init__(self):
        if self.balance < 0:
            raise ValueError("Balance cannot be negative")
        if self.balance > 1_000_000:
            raise ValueError("Balance cannot exceed $1M")
account = BankAccount(100)  # OK
```

**Method 3: Property with setter**
```python
class BankAccount:
    def __init__(self, initial_balance: float):
        self._balance = 0.0
        self.balance = initial_balance  # Use setter
    
    @property
    def balance(self) -> float:
        return self._balance
    
    @balance.setter
    def balance(self, value: float) -> None:
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value
    
    def withdraw(self, amount: float) -> None:
        self.balance -= amount  # Setter enforces invariant
account = BankAccount(100)
account.withdraw(50)  # OK, balance = 50
try:
    account.withdraw(60)  # Error: balance would be negative
except ValueError as e:
    print(f"Error: {e}")
```

### 3.10.3 When Invariants Should Throw vs Fail Gracefully
**Throw (programming error)**:
```python
@dataclass
class DateRange:
    start: str
    end: str
    
    def __post_init__(self):
        # This should NEVER happen if code is correct
        if self.start > self.end:
            raise ValueError("start must be before end")
        # This is a programming error; programmer should fix it
```

**Fail gracefully (business logic)**:
```python
@dataclass
class PaymentProcessor:
    def process(self, amount: float, account: BankAccount) -> bool:
        # This can happen in normal operation
        if amount > account.balance:
            return False  # Graceful failure, not an exception
        
        account.balance -= amount
        return True
```

### 3.10.4 Example: BankAccount with Balance Invariant
```python
from dataclasses import dataclass
@dataclass
class Money:
    amount: float
    currency: str
    
    def __post_init__(self):
        if self.amount < 0:
            raise ValueError("Money amount cannot be negative")
@dataclass
class BankAccount:
    account_number: str
    balance: Money
    owner: str
    
    def __post_init__(self):
        # Invariants
        if not self.account_number or len(self.account_number) < 8:
            raise ValueError("Invalid account number")
        if not self.owner:
            raise ValueError("Owner is required")
    
    def can_withdraw(self, amount: float) -> bool:
        """Check invariant before action"""
        return amount > 0 and amount <= self.balance.amount
    
    def withdraw(self, amount: float) -> None:
        """Enforce invariant during action"""
        if not self.can_withdraw(amount):
            raise ValueError(f"Cannot withdraw {amount}")
        self.balance.amount -= amount
        # Invariant still holds: balance >= 0
    
    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self.balance.amount += amount
```

# Usage
try:
    account = BankAccount(
        account_number="12345678",
        balance=Money(100.0, "USD"),
        owner="Alice"
    )
    
    account.withdraw(50)  # OK, invariant holds
    print(f"Balance: {account.balance.amount}")  # 50
    
    account.withdraw(60)  # Error: violates invariant
except ValueError as e:
    print(f"Error: {e}")
---
## 3.11 Side Effects
Side effects make code hard to reason about and test.
### 3.11.1 What Side Effects Are
A side effect is anything that modifies state outside the function:
```python
```

# Side effects:
# - Modifying a global variable
# - Modifying a parameter
# - Printing to console
# - Writing to file
# - Making network request
# - Modifying database
counter = 0
def impure_increment() -> int:
    global counter  # Side effect: modifies global
    counter += 1
    print(f"Counter is now {counter}")  # Side effect: prints
    return counter
# Same input, different output each time
impure_increment()  # 1
impure_increment()  # 2
impure_increment()  # 3
### 3.11.2 Pure Functions vs Impure Functions
**Pure function: no side effects**
```python
def pure_add(a: int, b: int) -> int:
    """Side-effect free, always returns same output for same input"""
    return a + b
assert pure_add(2, 3) == 5
assert pure_add(2, 3) == 5  # Predictable
```

**Impure function: has side effects**
```python
class BankAccount:
    def __init__(self, balance: float):
        self.balance = balance
        self.transaction_log = []
    
    def impure_withdraw(self, amount: float) -> float:
        """Side effect: modifies self and logs"""
        self.balance -= amount
        self.transaction_log.append(f"Withdrew {amount}")
        return self.balance
account = BankAccount(100)
result1 = account.impure_withdraw(10)  # 90
result2 = account.impure_withdraw(10)  # 80 - same input, different output!
```

### 3.11.3 How to Minimize Side Effects in Class Design
**Bad: side effects everywhere**
```python
class OrderProcessor:
    def __init__(self):
        self.db = Database()
        self.email_service = EmailService()
        self.logger = Logger()
    
    def process_order(self, order_id: int) -> None:
        # Multiple side effects tangled together
        order = self.db.get_order(order_id)  # DB side effect
        order.status = "processed"
        self.db.update(order)  # DB side effect
        self.email_service.send(order.customer_email, f"Order {order_id} processed")  # Side effect
        self.logger.log(f"Processed order {order_id}")  # Side effect
        # Hard to test, hard to reason about
```

**Good: separate pure logic from side effects**
```python
from dataclasses import dataclass
from enum import Enum
class OrderStatus(Enum):
    PENDING = "pending"
    PROCESSED = "processed"
    SHIPPED = "shipped"
@dataclass
class Order:
    id: int
    status: OrderStatus
    customer_email: str
    items: list
```

# Pure logic: no side effects
def can_process_order(order: Order) -> bool:
    """Pure function: no side effects"""
    return order.status == OrderStatus.PENDING and len(order.items) > 0
def mark_order_processed(order: Order) -> Order:
    """Pure function: returns new order, doesn't modify"""
    return Order(
        id=order.id,
        status=OrderStatus.PROCESSED,
        customer_email=order.customer_email,
        items=order.items,
    )
# Impure orchestrator: handles side effects
class OrderProcessor:
    def __init__(self, db, email_service, logger):
        self.db = db
        self.email_service = email_service
        self.logger = logger
    
    def process_order(self, order_id: int) -> None:
        # Fetch order (side effect)
        order = self.db.get_order(order_id)
        
        # Pure logic
        if not can_process_order(order):
            return
        
        processed_order = mark_order_processed(order)
        
        # Save (side effect)
        self.db.update(processed_order)
        
        # Notify (side effect)
        self.email_service.send(
            processed_order.customer_email,
            f"Order {order_id} processed"
        )
        
        # Log (side effect)
        self.logger.log(f"Processed order {order_id}")
# Now testing is easier:
# - Test can_process_order: no setup needed
# - Test mark_order_processed: no mocks needed
# - Test process_order: mock db, email, logger
### 3.11.4 Command-Query Separation (CQS)
**Command**: Does something, has side effects, returns void
```python
class BankAccount:
    def __init__(self, balance: float):
        self.balance = balance
    
    def withdraw(self, amount: float) -> None:
        """Command: does something (modifies balance), returns void"""
        self.balance -= amount
```

**Query**: Returns something, no side effects
```python
class BankAccount:
    def get_balance(self) -> float:
        """Query: returns something, no side effects"""
        return self.balance
```

**Always separate them:**
```python
class BankAccount:
    def __init__(self, balance: float):
        self.balance = balance
    
    # Command (mutator): modifies state
    def deposit(self, amount: float) -> None:
        self.balance += amount
    
    # Query (accessor): reads state
    def get_balance(self) -> float:
        return self.balance
    
    # Query: checks without modifying
    def can_withdraw(self, amount: float) -> bool:
        return amount <= self.balance
```

# Usage
account = BankAccount(100)
account.deposit(50)  # Command
print(account.get_balance())  # Query
if account.can_withdraw(30):  # Query
    account.withdraw(30)  # Command
**Never mix them:**
```python
class BadBankAccount:
    def __init__(self, balance: float):
        self.balance = balance
    
    # BAD: Query that also modifies
    def get_and_reset_balance(self) -> float:
        """This violates CQS - looks like query but modifies!"""
        result = self.balance
        self.balance = 0
        return result
account = BadBankAccount(100)
balance_before_query = account.get_and_reset_balance()
```

# Expected: 100, but also modified state
balance_after_query = account.get_and_reset_balance()  # 0 - unexpected!
---
## 3.12 State Management
State is the hardest part of OOP. Let's master it.
### 3.12.1 State in Object-Oriented Design
State is all the data that defines an object at a point in time.
```python
from dataclasses import dataclass
from enum import Enum
class UserState(Enum):
    IDLE = "idle"
    LOADING = "loading"
    READY = "ready"
    ERROR = "error"
@dataclass
class User:
    id: int
    name: str
    state: UserState  # The state
    data: dict | None = None
    error: str | None = None
```

### 3.12.2 State Machines in Python: Enum-Based
**Simple state machine:**
```python
from enum import Enum
class TrafficLightState(Enum):
    RED = "red"
    YELLOW = "yellow"
    GREEN = "green"
class TrafficLight:
    def __init__(self):
        self.state = TrafficLightState.RED
    
    def next_state(self) -> None:
        # Define transitions
        transitions = {
            TrafficLightState.RED: TrafficLightState.GREEN,
            TrafficLightState.GREEN: TrafficLightState.YELLOW,
            TrafficLightState.YELLOW: TrafficLightState.RED,
        }
        self.state = transitions[self.state]
    
    def can_cross(self) -> bool:
        return self.state == TrafficLightState.GREEN
```

# Usage
light = TrafficLight()
print(light.can_cross())  # False
light.next_state()
print(light.can_cross())  # True
light.next_state()
print(light.can_cross())  # False
### 3.12.3 State Machine: Class-Based
```python
from abc import ABC, abstractmethod
from enum import Enum
class OrderState(ABC):
    """Base class for order states"""
    
    @abstractmethod
    def confirm(self, order: 'Order') -> None: ...
    
    @abstractmethod
    def ship(self, order: 'Order') -> None: ...
    
    @abstractmethod
    def cancel(self, order: 'Order') -> None: ...
class PendingState(OrderState):
    def confirm(self, order: 'Order') -> None:
        print("Order confirmed")
        order.state = ConfirmedState()
    
    def ship(self, order: 'Order') -> None:
        raise ValueError("Cannot ship: order not confirmed")
    
    def cancel(self, order: 'Order') -> None:
        print("Order cancelled")
        order.state = CancelledState()
class ConfirmedState(OrderState):
    def confirm(self, order: 'Order') -> None:
        raise ValueError("Already confirmed")
    
    def ship(self, order: 'Order') -> None:
        print("Order shipped")
        order.state = ShippedState()
    
    def cancel(self, order: 'Order') -> None:
        print("Order cancelled")
        order.state = CancelledState()
class ShippedState(OrderState):
    def confirm(self, order: 'Order') -> None:
        raise ValueError("Already shipped")
    
    def ship(self, order: 'Order') -> None:
        raise ValueError("Already shipped")
    
    def cancel(self, order: 'Order') -> None:
        raise ValueError("Cannot cancel: order already shipped")
class CancelledState(OrderState):
    def confirm(self, order: 'Order') -> None:
        raise ValueError("Order is cancelled")
    
    def ship(self, order: 'Order') -> None:
        raise ValueError("Order is cancelled")
    
    def cancel(self, order: 'Order') -> None:
        raise ValueError("Already cancelled")
class Order:
    def __init__(self, order_id: int):
        self.order_id = order_id
        self.state: OrderState = PendingState()
    
    def confirm(self) -> None:
        self.state.confirm(self)
    
    def ship(self) -> None:
        self.state.ship(self)
    
    def cancel(self) -> None:
        self.state.cancel(self)
```

# Usage
order = Order(1)
order.confirm()  # OK
order.ship()  # OK
# order.cancel()  # Error: Cannot cancel shipped order
### 3.12.4 How to Track and Transition State Safely
```python
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
class OrderStatus(Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"
@dataclass
class OrderStatusChange:
    """Immutable record of a state transition"""
    from_status: OrderStatus
    to_status: OrderStatus
    changed_at: datetime
    reason: str
@dataclass
class Order:
    id: int
    status: OrderStatus
    status_history: list[OrderStatusChange]
    
    def transition_to(self, new_status: OrderStatus, reason: str = "") -> None:
        """Safe state transition with history"""
        
        # Validate transition
        valid_transitions = {
            OrderStatus.PENDING: [OrderStatus.CONFIRMED, OrderStatus.CANCELLED],
            OrderStatus.CONFIRMED: [OrderStatus.SHIPPED, OrderStatus.CANCELLED],
            OrderStatus.SHIPPED: [OrderStatus.DELIVERED],
            OrderStatus.DELIVERED: [],
            OrderStatus.CANCELLED: [],
        }
        
        if new_status not in valid_transitions[self.status]:
            raise ValueError(
                f"Cannot transition from {self.status} to {new_status}"
            )
        
        # Record transition
        change = OrderStatusChange(
            from_status=self.status,
            to_status=new_status,
            changed_at=datetime.now(),
            reason=reason,
        )
        self.status_history.append(change)
        
        # Update status
        self.status = new_status
        print(f"Order {self.id}: {change.from_status.value} → {change.to_status.value}")
```

# Usage
order = Order(
    id=1,
    status=OrderStatus.PENDING,
    status_history=[],
)
order.transition_to(OrderStatus.CONFIRMED, "Customer confirmed")
order.transition_to(OrderStatus.SHIPPED, "Handed off to carrier")
order.transition_to(OrderStatus.DELIVERED, "Delivered")
# Print history
for change in order.status_history:
    print(f"{change.from_status.value} → {change.to_status.value}: {change.reason}")
### 3.12.5 Example: Order Lifecycle (PENDING → CONFIRMED → SHIPPED → DELIVERED)
```python
from enum import Enum
from dataclasses import dataclass
from datetime import datetime
class OrderStatus(Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
@dataclass
class Order:
    id: int
    customer_email: str
    items: list
    status: OrderStatus = OrderStatus.PENDING
    created_at: datetime | None = None
    confirmed_at: datetime | None = None
    shipped_at: datetime | None = None
    delivered_at: datetime | None = None
    
    def __post_init__(self):
        self.created_at = datetime.now()
    
    def confirm(self) -> None:
        if self.status != OrderStatus.PENDING:
            raise ValueError("Only pending orders can be confirmed")
        self.status = OrderStatus.CONFIRMED
        self.confirmed_at = datetime.now()
        print(f"Order {self.id} confirmed")
    
    def ship(self) -> None:
        if self.status != OrderStatus.CONFIRMED:
            raise ValueError("Only confirmed orders can be shipped")
        self.status = OrderStatus.SHIPPED
        self.shipped_at = datetime.now()
        print(f"Order {self.id} shipped")
    
    def deliver(self) -> None:
        if self.status != OrderStatus.SHIPPED:
            raise ValueError("Only shipped orders can be delivered")
        self.status = OrderStatus.DELIVERED
        self.delivered_at = datetime.now()
        print(f"Order {self.id} delivered")
    
    def get_lifecycle(self) -> dict:
        return {
            "created_at": self.created_at,
            "confirmed_at": self.confirmed_at,
            "shipped_at": self.shipped_at,
            "delivered_at": self.delivered_at,
        }
```

# Usage
order = Order(id=1, customer_email="alice@ex.com", items=["laptop"])
order.confirm()
order.ship()
order.deliver()
print(order.get_lifecycle())
---
## 3.13 Python-Specific: dataclasses Deep Dive
### 3.13.1 @dataclass Features
**frozen=True: immutability**
```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Point:
    x: float
    y: float
p = Point(1, 2)
```

# p.x = 5  # Error: cannot assign to frozen instance
**slots=True: memory efficiency (Python 3.10+)**
```python
from dataclasses import dataclass
@dataclass(slots=True)
class Point:
    x: float
    y: float
p = Point(1, 2)
```

# p.z = 3  # Error: Point object has no attribute 'z'
# __dict__ doesn't exist with slots
**field() with default_factory:**
```python
from dataclasses import dataclass, field
from typing import List, Dict
@dataclass
class User:
    name: str
    tags: List[str] = field(default_factory=list)
    metadata: Dict[str, str] = field(default_factory=dict)
user1 = User("Alice")
user2 = User("Bob")
user1.tags.append("admin")
print(user2.tags)  # [] - not shared!
```

**Comparison and hashing:**
```python
from dataclasses import dataclass
@dataclass(order=True)  # Enables <, >, <=, >=
class Person:
    name: str
    age: int
people = [
    Person("Alice", 30),
    Person("Bob", 25),
]
people.sort()
print(people)  # Sorted by name
```

### 3.13.2 When to Use dataclass vs Regular Class
| Feature | dataclass | Regular Class |
|---------|-----------|---------------|
| Simple data | ✅ | ❌ |
| __init__ generation | ✅ | ❌ |
| __repr__ generation | ✅ | ❌ |
| Complex logic | ✅ | ✅ |
| Inheritance | ✅ | ✅ |
| Performance | ✅ | ✅ |
### 3.13.3 Inheritance with dataclasses
```python
from dataclasses import dataclass
@dataclass
class Animal:
    name: str
@dataclass
class Dog(Animal):
    breed: str
dog = Dog(name="Rex", breed="Labrador")
print(dog)  # Dog(name='Rex', breed='Labrador')
```

### 3.13.4 dataclass as Value Object
```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Money:
    amount: float
    currency: str
money1 = Money(100, "USD")
money2 = Money(100, "USD")
assert money1 == money2
assert hash(money1) == hash(money2)
```

# Can use as dict key
prices = {money1: "price for $100 USD"}
---
## 3.14 Python-Specific: attrs and pydantic
### 3.14.1 attrs: What It Adds Over dataclass
`attrs` provides more control over field definition:
```python
import attr
@attr.s
class Point:
    x: float = attr.ib()
    y: float = attr.ib()
    
    @property
    def magnitude(self) -> float:
        return (self.x ** 2 + self.y ** 2) ** 0.5
p = Point(3, 4)
print(p.magnitude)  # 5.0
```

**validators:**

```python
import attr
@attr.s
class User:
    email: str = attr.ib()
    age: int = attr.ib()
    
    @age.validator
    def check_age(self, attribute, value):
        if value < 0 or value > 150:
            raise ValueError("Invalid age")
```

# User("alice@ex.com", -5)  # Error: Invalid age
**converters:**
```python
import attr
@attr.s
class Person:
    name: str = attr.ib()
    age: str = attr.ib(converter=int)  # Converts string to int
person = Person("Alice", "30")
print(person.age, type(person.age))  # 30 <class 'int'>
```

### 3.14.2 pydantic: Validation-Focused
Pydantic is built for API boundaries:
```python
from pydantic import BaseModel, EmailStr, field_validator
class User(BaseModel):
    id: int
    email: EmailStr
    age: int
    
    @field_validator("age")
    @classmethod
    def validate_age(cls, v):
        if v < 0 or v > 150:
            raise ValueError("Invalid age")
        return v
try:
    user = User(id=1, email="not-an-email", age=-5)
except Exception as e:
    print(f"Validation error: {e}")
user = User(id=1, email="alice@ex.com", age=30)
print(user.model_dump_json())
```

### 3.14.3 Decision Table: When to Use Which
| Use Case | dataclass | attrs | pydantic |
|----------|-----------|-------|----------|
| Simple domain objects | ✅ | ❌ | ❌ |
| With validators | ⚠️ (@post_init) | ✅ | ✅ |
| API requests/responses | ❌ | ❌ | ✅ |
| Performance-critical | ✅ | ⚠️ | ⚠️ |
| Type checking | ✅ | ✅ | ✅ |
| Immutability | ✅ | ✅ | ⚠️ |
---
## 3.15 Python-Specific: Descriptors and Properties
### 3.15.1 Descriptor Protocol (__get__, __set__, __delete__)
Descriptors control attribute access:
```python
class PositiveInt:
    """Descriptor: enforces positive integers"""
    
    def __set_name__(self, owner, name):
        self.name = f"_{name}"
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, self.name, None)
    
    def __set__(self, obj, value):
        if not isinstance(value, int) or value <= 0:
            raise ValueError(f"{self.name} must be a positive integer")
        setattr(obj, self.name, value)
class Person:
    age = PositiveInt()
    
    def __init__(self, name, age):
        self.name = name
        self.age = age  # Triggers __set__
person = Person("Alice", 30)
print(person.age)  # 30
```

# person.age = -5  # Error: must be positive integer
### 3.15.2 property Decorator
The most commonly used descriptor:
```python
class Temperature:
    def __init__(self, celsius: float):
        self._celsius = celsius
    
    @property
    def celsius(self) -> float:
        """Getter: read-only access"""
        return self._celsius
    
    @property
    def fahrenheit(self) -> float:
        """Computed property"""
        return self._celsius * 9/5 + 32
    
    @property
    def kelvin(self) -> float:
        """Another computed property"""
        return self._celsius + 273.15
temp = Temperature(0)
print(temp.celsius)      # 0
print(temp.fahrenheit)   # 32
print(temp.kelvin)       # 273.15
```

**Setter:**
```python
class BankAccount:
    def __init__(self, balance: float):
        self._balance = balance
    
    @property
    def balance(self) -> float:
        return self._balance
    
    @balance.setter
    def balance(self, value: float) -> None:
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value
account = BankAccount(100)
account.balance = 50  # OK
```

# account.balance = -10  # Error
### 3.15.3 When Descriptors Are Useful
- **Validation**: enforce constraints on assignment
- **Lazy loading**: compute value only when accessed
- **Computed attributes**: derive from other fields
```python
class LazyProperty:
    """Descriptor: lazy-loaded value"""
    
    def __init__(self, func):
        self.func = func
        self.name = func.__name__
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        
        # Compute and cache the value
        value = self.func(obj)
        setattr(obj, self.name, value)
        return value
class DataManager:
    def __init__(self, data_source: str):
        self.data_source = data_source
    
    @LazyProperty
    def large_dataset(self):
        """Expensive computation, lazy-loaded"""
        print(f"Loading data from {self.data_source}...")
        return list(range(1_000_000))
manager = DataManager("database")
print("Manager created (data not loaded)")
print(len(manager.large_dataset))  # Loads now
print(len(manager.large_dataset))  # Cached, no reload
```

---
## 3.16 Python-Specific: Metaclasses (Only Where Genuinely Useful)
Metaclasses are rarely needed, but here are real use cases:
### 3.16.1 What Metaclasses Are (Classes of Classes)
```python
```

# Regular class
class Dog:
    pass
dog = Dog()
type(dog)  # <class '__main__.Dog'>
type(Dog)  # <class 'type'> - Dog is an instance of the 'type' metaclass
# Custom metaclass
class Meta(type):
    def __new__(mcs, name, bases, dct):
        print(f"Creating class {name}")
        return super().__new__(mcs, name, bases, dct)
class Animal(metaclass=Meta):
    pass
# Output: Creating class Animal
### 3.16.2 One Practical Example: Plugin Registry
```python
from typing import Type
class PluginRegistry(type):
    """Metaclass: auto-registers subclasses"""
    
    plugins = {}
    
    def __new__(mcs, name, bases, dct):
        cls = super().__new__(mcs, name, bases, dct)
        
        # Register non-base classes
        if bases:  # Skip the base class itself
            plugin_name = dct.get("plugin_name", name)
            mcs.plugins[plugin_name] = cls
            print(f"Registered plugin: {plugin_name}")
        
        return cls
class Processor(metaclass=PluginRegistry):
    """Base class for plugins"""
    
    def process(self) -> str:
        raise NotImplementedError
class UpperCaseProcessor(Processor):
    plugin_name = "upper"
    
    def process(self, text: str) -> str:
        return text.upper()
class LowercaseProcessor(Processor):
    plugin_name = "lower"
    
    def process(self, text: str) -> str:
        return text.lower()
```

# Auto-registered!
print(PluginRegistry.plugins)
# {'upper': <class '__main__.UpperCaseProcessor'>, 'lower': ...}
# Use the registry
def get_processor(name: str) -> Processor:
    processor_class = PluginRegistry.plugins.get(name)
    if not processor_class:
        raise ValueError(f"Unknown processor: {name}")
    return processor_class()
upper = get_processor("upper")
print(upper.process("hello"))  # HELLO
### 3.16.3 Why You Almost Never Need Them
Metaclasses are hard to reason about. Use alternatives:
```python
```

# Instead of metaclass registry...
from typing import Dict, Type
# Use a simple registry dict
class ProcessorRegistry:
    _processors: Dict[str, Type] = {}
    
    @classmethod
    def register(cls, name: str):
        def decorator(processor_cls):
            cls._processors[name] = processor_cls
            return processor_cls
        return decorator
    
    @classmethod
    def get(cls, name: str):
        return cls._processors.get(name)
@ProcessorRegistry.register("upper")
class UpperCaseProcessor:
    def process(self, text: str) -> str:
        return text.upper()
# Clearer and simpler!
processor = ProcessorRegistry.get("upper")()
print(processor.process("hello"))  # HELLO
---
## 3.17 Python-Specific: Mixins and Multiple Inheritance
Mixins add orthogonal functionality to classes.
### 3.17.1 How Mixins Work in Python
```python
class Serializable:
    """Mixin: add JSON serialization"""
    
    def to_json(self) -> str:
        import json
        return json.dumps(self.__dict__)
    
    @classmethod
    def from_json(cls, json_str: str):
        import json
        data = json.loads(json_str)
        return cls(**data)
class Loggable:
    """Mixin: add logging"""
    
    def log(self, message: str) -> None:
        print(f"[LOG {self.__class__.__name__}] {message}")
class User(Serializable, Loggable):
    def __init__(self, id: int, name: str):
        self.id = id
        self.name = name
user = User(1, "Alice")
user.log("User created")
print(user.to_json())
```

### 3.17.2 MRO (Method Resolution Order) with super()
```python
class A:
    def method(self):
        print("A")
class B(A):
    def method(self):
        print("B")
        super().method()
class C(A):
    def method(self):
        print("C")
        super().method()
class D(B, C):
    def method(self):
        print("D")
        super().method()
d = D()
d.method()
```

# Output: D, B, C, A
# MRO:
print(D.__mro__)
# (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)
### 3.17.3 Good Mixins: Orthogonal Capabilities
```python
from datetime import datetime
import json
class TimestampMixin:
    """Adds creation/update timestamps"""
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.created_at = datetime.now()
        self.updated_at = datetime.now()
    
    def mark_updated(self) -> None:
        self.updated_at = datetime.now()
class SerializableMixin:
    """Adds JSON serialization"""
    
    def to_dict(self) -> dict:
        return {
            k: v.isoformat() if isinstance(v, datetime) else v
            for k, v in self.__dict__.items()
        }
class DatabaseMixin:
    """Adds database tracking"""
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.id = None
        self.db_synced = False
class User(TimestampMixin, SerializableMixin, DatabaseMixin):
    def __init__(self, name: str, email: str):
        super().__init__()
        self.name = name
        self.email = email
user = User("Alice", "alice@ex.com")
user.mark_updated()
print(user.to_dict())
```

### 3.17.4 Bad Mixins: Diamond Inheritance
```python
```

# DON'T do this
class Base:
    pass
class A(Base):
    def method(self): return "A"
class B(Base):
    def method(self): return "B"
class C(A, B):  # Which method()?
    pass
c = C()
print(c.method())  # Depends on MRO, confusing!
### 3.17.5 Alternative: Composition with Protocol
```python
from typing import Protocol
class Serializable(Protocol):
    """Protocol: anything with to_json can be serialized"""
    def to_json(self) -> str: ...
class Loggable(Protocol):
    """Protocol: anything with log can be logged"""
    def log(self, msg: str) -> None: ...
class User:
    def __init__(self, name: str):
        self.name = name
    
    def to_json(self) -> str:
        import json
        return json.dumps({"name": self.name})
    
    def log(self, msg: str) -> None:
        print(f"[User] {msg}")
def save_to_database(obj: Serializable) -> None:
    """Works with any Serializable object"""
    json_data = obj.to_json()
    # Save to DB
def audit_operation(obj: Loggable, operation: str) -> None:
    """Works with any Loggable object"""
    obj.log(f"Operation: {operation}")
user = User("Alice")
save_to_database(user)
audit_operation(user, "created")
```

---
## 3.18 Python-Specific: Protocol-Based Design
Protocols enable structure subtyping (duck typing with type safety).
### 3.18.1 Structural Subtyping Revisited at Advanced Level
```python
from typing import Protocol
class PaymentProcessor(Protocol):
    """Protocol: anything with this method matches"""
    def process(self, amount: float) -> bool: ...
class StripeProcessor:
    def process(self, amount: float) -> bool:
        print(f"Processing ${amount} with Stripe")
        return True
class PayPalProcessor:
    def process(self, amount: float) -> bool:
        print(f"Processing ${amount} with PayPal")
        return True
def checkout(processor: PaymentProcessor, amount: float) -> None:
    """Works with ANY object that has process()"""
    if processor.process(amount):
        print("Payment successful")
```

# Both work without inheritance
checkout(StripeProcessor(), 99.99)
checkout(PayPalProcessor(), 49.99)
### 3.18.2 Designing Systems Around Protocols
```python
from typing import Protocol
from abc import abstractmethod
class Storage(Protocol):
    """Protocol for storage systems"""
    def save(self, key: str, data: str) -> None: ...
    def load(self, key: str) -> str: ...
class CacheStorage:
    def __init__(self):
        self.cache = {}
    
    def save(self, key: str, data: str) -> None:
        self.cache[key] = data
    
    def load(self, key: str) -> str:
        return self.cache.get(key, "")
class FileStorage:
    def save(self, key: str, data: str) -> None:
        with open(f"/tmp/{key}", "w") as f:
            f.write(data)
    
    def load(self, key: str) -> str:
        try:
            with open(f"/tmp/{key}", "r") as f:
                return f.read()
        except FileNotFoundError:
            return ""
class Application:
    def __init__(self, storage: Storage):
        self.storage = storage  # Depends on protocol, not concrete class
    
    def save_user_data(self, user_id: str, data: str) -> None:
        self.storage.save(f"user_{user_id}", data)
    
    def load_user_data(self, user_id: str) -> str:
        return self.storage.load(f"user_{user_id}")
```

# Flexible: swap implementations easily
app_with_cache = Application(CacheStorage())
app_with_files = Application(FileStorage())
### 3.18.3 Runtime Checkable Protocols
```python
from typing import Protocol, runtime_checkable
@runtime_checkable
class Drawable(Protocol):
    def draw(self) -> None: ...
class Circle:
    def draw(self) -> None:
        print("Drawing circle")
circle = Circle()
print(isinstance(circle, Drawable))  # True!
```

### 3.18.4 Protocol Intersection (Combining Multiple Protocols)
```python
from typing import Protocol
class Drawable(Protocol):
    def draw(self) -> None: ...
class Resizable(Protocol):
    def resize(self, factor: float) -> None: ...
class Shape(Drawable, Resizable, Protocol):
    """Intersection: requires both Drawable and Resizable"""
    pass
class Rectangle:
    def draw(self) -> None:
        print("Drawing rectangle")
    
    def resize(self, factor: float) -> None:
        print(f"Resizing by {factor}")
def render_and_resize(shape: Shape) -> None:
    shape.draw()
    shape.resize(2.0)
render_and_resize(Rectangle())
```

---
## 3.19 Python-Specific: Monkey Patching Dangers
Monkey patching modifies objects at runtime. It's powerful but dangerous.
### 3.19.1 What Monkey Patching Is
```python
class Database:
    def query(self, sql: str) -> list:
        # Real database query
        pass
```

# Monkey patching: change behavior at runtime
Database.query = lambda self, sql: []  # Now always returns empty
db = Database()
print(db.query("SELECT * FROM users"))  # []
### 3.19.2 When People Do It (and Why It's Dangerous)
**Testing (common use case):**
```python
import unittest
from unittest.mock import patch
class UserService:
    def fetch_user(self, user_id: int) -> dict:
        # Call to database
        return {"id": user_id, "name": "Alice"}
class TestUserService(unittest.TestCase):
    @patch('UserService.fetch_user')
    def test_fetch_user(self, mock_fetch):
        # Monkey patching for testing (OK, it's testing)
        mock_fetch.return_value = {"id": 1, "name": "Bob"}
        
        service = UserService()
        result = service.fetch_user(1)
        assert result["name"] == "Bob"
```

**Library bugfixes (dangerous):**
```python
```

# In production code (DON'T do this!)
import datetime
# Monkey patch the datetime module
original_now = datetime.datetime.now
def patched_now():
    # Hard-coded time for "debugging"
    return datetime.datetime(2020, 1, 1)
datetime.datetime.now = patched_now
# Result: affects entire application, mysteriously confusing
### 3.19.3 Better Alternatives
**Dependency Injection:**
```python
class Clock:
    def now(self):
        import datetime
        return datetime.datetime.now()
class Logger:
    def __init__(self, clock):
        self.clock = clock
    
    def log(self, msg: str) -> None:
        print(f"[{self.clock.now()}] {msg}")
```

# For testing:
class FakeClock:
    def __init__(self, fixed_time):
        self.fixed_time = fixed_time
    
    def now(self):
        return self.fixed_time
import datetime
logger = Logger(FakeClock(datetime.datetime(2020, 1, 1)))
logger.log("test")  # Uses fake time
**Subclassing:**
```python
class Database:
    def query(self, sql: str) -> list:
        # Real database query
        pass
```

# For testing:
class FakeDatabase(Database):
    def query(self, sql: str) -> list:
        return [{"id": 1, "name": "Alice"}]
# Use FakeDatabase in tests instead of patching
**Wrappers/Decorators:**
```python
class DatabaseWrapper:
    def __init__(self, real_db):
        self.real_db = real_db
    
    def query(self, sql: str) -> list:
        # Wrap real database, can override behavior
        if sql.startswith("SELECT"):
            return self.real_db.query(sql)
        else:
            raise ValueError("Only SELECT allowed")
```

---
## Section 3 — Final Summary
### Comparison Table: Class Relationship Types
| Relationship | Notation | Ownership | Lifecycle | Example |
|---|---|---|---|---|
| Association | → | None | Independent | Company ↔ Employee |
| Dependency | ⇢ | None | Temporary | Order → PaymentProcessor |
| Aggregation | ◊→ | Shared | Independent | Team ◊→ Person |
| Composition | ♦→ | Strong | Owned | Car ♦→ Engine |
| Inheritance | ▲ | Hierarchical | Substitutable | Dog ▲ Animal |
### Comparison Table: Object Creation Tools
| Tool | Best For | Complexity | Type Safety |
|---|---|---|---|
| `__init__` | Simple objects | Low | High |
| dataclass | Data + behavior | Low | High |
| attrs | Validated data | Medium | High |
| pydantic | API boundaries | Medium | High |
| Builder | Complex objects | High | High |
| Factory | Multiple strategies | Medium | High |
### ELI10 (Explain Like I'm 10) Summary
**Classes**
</code>, think of each part as a LEGO piece. Some pieces connect temporarily (dependency), some live together (composition), some are like collections (aggregation).
**State**
- Objects have *state* (current data) and can *change* over time
- Track changes carefully so no invalid state sneaks in
**Design Choices**
- **Mutable vs Immutable**: Immutable objects (like frozen dataclass) are safer, mutable objects (regular classes) are more flexible
- **Rich vs Anemic**: Put business logic ON your domain objects, not in services
- **Protocols vs ABCs**: Protocols are more flexible (duck typing), ABCs are more explicit
**Rules**
1. Minimize side effects
2. Separate commands (do something) from queries (return something)
3. Enforce invariants in `__init__` or `__post_init__`
4. Use immutability for value objects, mutability for entities
5. DTOs at boundaries, domain objects internally
### Interview Perspective
**What Interviewers Want:**
1. **Can you model complex relationships?**
   - Know the five types (association, dependency, aggregation, composition, inheritance)
   - Understand when to use each
   - Recognize when you're overcomplicating things
2. **Do you understand state management?**
   - Can you reason about state changes?
   - Can you prevent invalid states?
   - Familiar with state machines?
3. **Can you write maintainable code?**
   - Domain logic lives on objects (rich model)
   - Side effects are isolated
   - Code is testable
   - Invariants are enforced
4. **Do you know Python specifics?**
   - dataclass vs attrs vs pydantic
   - When to use frozen vs mutable
   - Protocols for flexibility
   - Avoid monkey patching
**What NOT to Say:**
- "I use inheritance for everything" → ❌
- "State? I just mutate things" → ❌
- "Protocols are just ABCs" → ❌
- "I always use anemic models" → ❌
### Common Mistakes
1. **Over-engineering relationships**
   - Not every relationship needs to be explicit
   - Sometimes a simple parameter is better than composition
2. **Mixing concerns**
   - Business logic in services, not domain objects
   - Side effects mixed with pure logic
3. **Forgetting invariants**
   - Your `__init__` should validate, not trust
   - `__post_init__` is your friend
4. **Mutable value objects**
   - Money(100, "USD") should be immutable
   - Two people with same data should be equal
5. **Ignoring state transitions**
   - No validation that state changes are legal
   - Result: impossible states become possible
6. **Cycles in composition**
   - Parent → Child → Parent creates memory leaks in C++
   - In Python, use weak references if needed
### Mental Model
Think of OOD like designing an organization:
- **Entities** are people (users, employees)
- **Value Objects** are descriptions (money, address)
- **Rich models** mean people know their job (not just storing data)
- **Relationships** are like reporting structures
- **Invariants** are like business rules ("balance never negative")
- **State** is like employee status (hired → working → retired)
### Revision Checklist (Yes/No Questions)
**Relationships (5 questions)**
- [ ] Do I know the five relationship types and when to use each?
- [ ] Can I distinguish aggregation (shared lifecycle) from composition (owned lifecycle)?
- [ ] Do I understand why Liskov Substitution matters for inheritance?
- [ ] Can I draw ASCII diagrams of relationships without looking them up?
- [ ] Do I know that association/dependency are simpler and often better than inheritance?
**State & Invariants (4 questions)**
- [ ] Can I define invariants for my domain objects?
- [ ] Do I validate in `__init__` or `__post_init__`?
- [ ] Can I implement a state machine (enum-based or class-based)?
- [ ] Do I prevent invalid state transitions?
**Design Patterns (4 questions)**
- [ ] Can I build fluent APIs with method chaining?
- [ ] Do I know when to use Builder vs factory vs `__init__`?
- [ ] Can I distinguish Rich Domain Model from anemic DTO?
- [ ] Do I understand Command-Query Separation?
**Python-Specific (7 questions)**
- [ ] Do I know dataclass features (frozen, slots, field(), default_factory)?
- [ ] Can I choose between dataclass, attrs, and pydantic appropriately?
- [ ] Can I implement descriptors and know when they're useful?
- [ ] Do I use Protocols for flexibility instead of always inheriting from ABC?
- [ ] Can I design with protocols instead of concrete classes?
- [ ] Do I know why monkey patching is dangerous and alternatives?
- [ ] Can I identify and prevent mutable value objects?
**Side Effects & Testing (3 questions)**
- [ ] Can I separate pure logic from side effects?
- [ ] Do I follow Command-Query Separation?
- [ ] Can I test domain logic without mocking the world?
**Common Pitfalls (4 questions)**
- [ ] Do I avoid over-engineering with inheritance hierarchies?
- [ ] Do I resist the urge to patch/monkey-patch in production?
- [ ] Do I use weak references when needed in aggregation?
- [ ] Do I avoid mixing business logic into services?
---
← [Design Principles](02-design-principles.md) | [Next: Design Patterns →](04-design-patterns/00-overview.md)
