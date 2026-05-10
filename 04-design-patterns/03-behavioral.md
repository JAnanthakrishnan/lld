← [Structural Patterns](02-structural.md) | [Next: Concurrency Patterns →](04-concurrency.md)

# Section 4.3 — Behavioral Design Patterns

Behavioral patterns focus on communication between objects, responsibility distribution, and control flow. They help you define how objects interact and distribute work, making code more flexible and maintainable. In interviews, expect questions about observer/pub-sub systems, state machines, and middleware chains—patterns that model real systems.

---

## 1. Observer Pattern

### The Problem

You're building a stock portfolio tracker. Multiple components (price alert, analytics dashboard, portfolio display) need to react when stock prices change. The naive approach couples everything to the `StockPrice` class:

```python
# ❌ NAIVE: Tight coupling, hard to extend
class StockPrice:
    def __init__(self, symbol: str, price: float):
        self.symbol = symbol
        self.price = price
        self.alert_service = AlertService()
        self.dashboard = Dashboard()
        self.portfolio = Portfolio()
    
    def update_price(self, new_price: float):
        self.price = new_price
        self.alert_service.on_price_change(self.symbol, new_price)
        self.dashboard.on_price_change(self.symbol, new_price)
        self.portfolio.on_price_change(self.symbol, new_price)
        # Add another observer? Modify StockPrice every time!
```

**Problems:** Adding observers requires changing `StockPrice` → violates Open/Closed Principle. Testing is hard. Memory leaks if observers aren't removed.

### Real-World Analogy

Imagine a magazine. You (subscriber) give your address to the publisher (observable). When a new issue comes out, the publisher notifies all subscribers automatically without knowing details about each subscriber or what they'll do with the magazine.

### Step-by-Step Derivation

1. **Define observer interface:** What should observers implement?
2. **Store observers:** Keep a list of subscribers
3. **Notify:** When state changes, notify all observers
4. **Decouple:** Publisher doesn't know observer types

### ASCII Structure Diagram

```
┌─────────────────┐
│   Observable    │
├─────────────────┤
│ observers: []   │
│ attach(obs)     │
│ detach(obs)     │──┐
│ notify_all()    │  │
└─────────────────┘  │
        △            │
        │            ▼
        │      ┌──────────────┐
        │      │  Observer    │
        │      ├──────────────┤
        │      │ update()     │
        │      └──────────────┘
        │            △
        │      ┌─────┴─────────────┐
        │      │                   │
        │   ┌──────────┐    ┌─────────────┐
        │   │ Alert    │    │ Dashboard   │
        │   │ Observer │    │ Observer    │
        │   └──────────┘    └─────────────┘
        │
        ├─ (notifies)
```

### Full Python Implementation

```python
from typing import Protocol, list, Any
from abc import ABC, abstractmethod
import threading
from weakref import WeakSet

# ✅ OBSERVER PROTOCOL (Type-safe)
class Observer(Protocol):
    """Any object that can be notified of price changes."""
    def update(self, subject: 'Stock', **kwargs) -> None:
        ...

# Concrete Observers using ABC for clarity
class AlertObserver(ABC):
    @abstractmethod
    def update(self, subject: 'Stock', **kwargs) -> None:
        pass

class PriceAlertService(AlertObserver):
    def __init__(self):
        self.threshold = 100.0
    
    def update(self, subject: 'Stock', **kwargs) -> None:
        if subject.price > self.threshold:
            print(f"🚨 ALERT: {subject.symbol} exceeds ${self.threshold}: ${subject.price}")

class DashboardDisplay(AlertObserver):
    def __init__(self):
        self.last_symbols = set()
    
    def update(self, subject: 'Stock', **kwargs) -> None:
        self.last_symbols.add(subject.symbol)
        print(f"📊 Dashboard: {subject.symbol} = ${subject.price}")

class AnalyticsCollector(AlertObserver):
    def __init__(self):
        self.history = []
    
    def update(self, subject: 'Stock', **kwargs) -> None:
        self.history.append({'symbol': subject.symbol, 'price': subject.price})

# ✅ OBSERVABLE
class Stock:
    def __init__(self, symbol: str, price: float):
        self.symbol = symbol
        self.price = price
        self._observers: WeakSet = WeakSet()
        self._lock = threading.RLock()
    
    def attach(self, observer: AlertObserver) -> None:
        """Subscribe an observer."""
        with self._lock:
            self._observers.add(observer)
            print(f"✓ Observer attached: {observer.__class__.__name__}")
    
    def detach(self, observer: AlertObserver) -> None:
        """Unsubscribe an observer."""
        with self._lock:
            self._observers.discard(observer)
            print(f"✓ Observer detached: {observer.__class__.__name__}")
    
    def notify_all(self, **kwargs) -> None:
        """Notify all observers of state change."""
        with self._lock:
            for observer in list(self._observers):
                observer.update(self, **kwargs)
    
    def set_price(self, new_price: float) -> None:
        """Update price and notify observers."""
        if self.price != new_price:
            old_price = self.price
            self.price = new_price
            self.notify_all(old_price=old_price, reason="market_update")

# Usage
def demo_observer():
    stock = Stock("AAPL", 150.0)
    
    alert = PriceAlertService()
    dashboard = DashboardDisplay()
    analytics = AnalyticsCollector()
    
    stock.attach(alert)
    stock.attach(dashboard)
    stock.attach(analytics)
    
    stock.set_price(155.0)  # Notifies all
    stock.set_price(98.0)   # Dashboard and analytics updated, alert quiet
    stock.detach(alert)
    stock.set_price(160.0)  # Alert not notified
```

### Pythonic Alternatives

**1. Using `signal` module (Django-style):**

```python
from typing import Callable

class SignalBasedStock:
    def __init__(self, symbol: str, price: float):
        self.symbol = symbol
        self.price = price
        self.price_changed: list[Callable] = []
    
    def connect(self, callback: Callable[[str, float], None]) -> None:
        self.price_changed.append(callback)
    
    def set_price(self, new_price: float) -> None:
        self.price = new_price
        for callback in self.price_changed:
            callback(self.symbol, new_price)

# Usage
stock = SignalBasedStock("AAPL", 150.0)
stock.connect(lambda sym, price: print(f"{sym}: ${price}"))
stock.set_price(155.0)
```

**2. Context managers for temporary observation:**

```python
from contextlib import contextmanager

class ObservableState:
    def __init__(self, initial):
        self.value = initial
        self.observers = []
    
    @contextmanager
    def observe(self, callback):
        self.observers.append(callback)
        try:
            yield
        finally:
            self.observers.remove(callback)

state = ObservableState(10)
with state.observe(lambda v: print(f"Value: {v}")):
    state.value = 20  # Just assignment, caller handles notification
```

### Tradeoffs & When NOT to Use

| Aspect | Tradeoff |
|--------|----------|
| **Memory** | WeakSet prevents cycles but adds complexity. Strong refs leak if detach() forgotten. |
| **Performance** | Notifying many observers can be slow. Branch prediction misses in tight loops. |
| **Ordering** | Notification order undefined (set). Use list if order matters. |
| **Thread-safety** | Locks needed; can cause deadlock if observer calls back into observable. |
| **Testing** | Easy to mock observers; hard to test ordering/timing across threads. |

**Don't use Observer if:**
- You have 2-3 tightly coupled objects (just call methods directly)
- Events are one-time (use callbacks/futures instead)
- Performance is critical with thousands of observers
- You need guaranteed ordering (use explicit polling loop)

### ELI10

"The Observer pattern is like a group chat. You (observer) join a chat (observable). When something happens (state change), the chat notifies everyone at once without caring who's listening."

### Interview Recognition & Production Use

**Recognition clues:**
- "We need multiple subsystems to react to events"
- "How do we make this loosely coupled?"
- "Can we add new listeners without modifying core code?"

**Production:**
- Django signals (post_save, pre_delete)
- Event emitters in Node.js/TypeScript
- GUI frameworks (button clicks, value changes)
- MVC/MVVM pattern (model → view observers)

---

## 2. Strategy Pattern

### The Problem

You're building an e-commerce pricing engine. Different customers get different discounts: VIP (20%), bulk (5% per 10 items), seasonal (flat $5 off). The naive approach uses `if/elif` chains:

```python
# ❌ NAIVE: Violates Open/Closed Principle
def calculate_price(base_price: float, customer_type: str, quantity: int) -> float:
    if customer_type == "vip":
        return base_price * 0.8
    elif customer_type == "bulk" and quantity > 10:
        return base_price * (1 - quantity // 10 * 0.05)
    elif customer_type == "seasonal":
        return base_price - 5.0
    else:
        return base_price
    # Adding Platinum tier? Modify this function!
```

**Problems:** Hard to extend, mixed responsibilities, difficult to test each discount independently.

### Real-World Analogy

Strategies are like travel modes to the airport: drive (fastest but expensive), take a bus (cheap but slow), or use a taxi (balance). You choose the strategy based on conditions, but the trip algorithm stays the same—you still "get to airport."

### Step-by-Step Derivation

1. **Extract algorithm variants:** Each strategy is a different way to do the same thing
2. **Define common interface:** All strategies implement the same contract
3. **Pass strategy at runtime:** Let caller choose strategy
4. **Decouple client from algorithms:** Client doesn't know strategy details

### ASCII Structure Diagram

```
┌────────────────────┐
│      Context       │─────┐
│  (PricingEngine)   │     │
├────────────────────┤     │
│ strategy ◄─────────┼─┐   │
│ calculate()        │ │   │
└────────────────────┘ │   │
                       │   ▼
                  ┌────────────────┐
                  │   Strategy     │
                  │ (Protocol)     │
                  ├────────────────┤
                  │ calculate()    │
                  └────────────────┘
                       △
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────────┐  ┌──────────┐  ┌──────────┐
   │  VIP   │  │  Bulk    │  │ Seasonal │
   │Strategy│  │ Strategy │  │ Strategy │
   └────────┘  └──────────┘  └──────────┘
```

### Full Python Implementation

```python
from typing import Protocol
from dataclasses import dataclass
from abc import ABC, abstractmethod

# ✅ STRATEGY PROTOCOL
class DiscountStrategy(Protocol):
    """All strategies must implement calculate_discount()."""
    def calculate_discount(self, base_price: float, **context) -> float:
        ...

# Concrete Strategies
class NoDiscount:
    def calculate_discount(self, base_price: float, **context) -> float:
        return base_price

class VIPDiscount:
    def __init__(self, discount_percent: float = 20.0):
        self.discount_percent = discount_percent
    
    def calculate_discount(self, base_price: float, **context) -> float:
        return base_price * (1 - self.discount_percent / 100)

class BulkDiscount:
    def __init__(self, tier_size: int = 10, discount_per_tier: float = 0.05):
        self.tier_size = tier_size
        self.discount_per_tier = discount_per_tier
    
    def calculate_discount(self, base_price: float, quantity: int = 1, **context) -> float:
        tiers = quantity // self.tier_size
        total_discount = tiers * self.discount_per_tier
        return base_price * (1 - min(total_discount, 0.50))  # Cap at 50%

class TimeBasedDiscount:
    def __init__(self, fixed_amount: float):
        self.fixed_amount = fixed_amount
    
    def calculate_discount(self, base_price: float, **context) -> float:
        return max(base_price - self.fixed_amount, 0)

class CompositeDiscount:
    """Stack multiple strategies (best-of or cumulative)."""
    def __init__(self, strategies: list[DiscountStrategy], mode: str = "best"):
        self.strategies = strategies
        self.mode = mode  # "best" or "cumulative"
    
    def calculate_discount(self, base_price: float, **context) -> float:
        if self.mode == "best":
            return min(s.calculate_discount(base_price, **context) for s in self.strategies)
        else:  # cumulative
            price = base_price
            for strategy in self.strategies:
                price = strategy.calculate_discount(price, **context)
            return price

# ✅ CONTEXT
@dataclass
class PricingEngine:
    """Applies a strategy to calculate final price."""
    strategy: DiscountStrategy
    
    def price(self, base_price: float, **context) -> float:
        """Calculate final price using the strategy."""
        return self.strategy.calculate_discount(base_price, **context)

# Usage
def demo_strategy():
    print("=== STRATEGY PATTERN ===")
    
    base_price = 100.0
    
    # Single strategies
    vip_engine = PricingEngine(VIPDiscount(20))
    bulk_engine = PricingEngine(BulkDiscount(tier_size=10, discount_per_tier=0.05))
    seasonal_engine = PricingEngine(TimeBasedDiscount(5))
    
    print(f"Base: ${base_price}")
    print(f"VIP price: ${vip_engine.price(base_price)}")
    print(f"Bulk (qty=25): ${bulk_engine.price(base_price, quantity=25)}")
    print(f"Seasonal: ${seasonal_engine.price(base_price)}")
    
    # Composite: best discount
    best_discount = PricingEngine(
        CompositeDiscount([
            VIPDiscount(15),
            BulkDiscount(10, 0.05),
            TimeBasedDiscount(8)
        ], mode="best")
    )
    print(f"Best of 3: ${best_discount.price(base_price, quantity=20)}")
```

### Pythonic Alternatives

**1. Functions as strategies (simplest):**

```python
def vip_discount(price: float) -> float:
    return price * 0.8

def bulk_discount(price: float, quantity: int) -> float:
    return price * (1 - (quantity // 10) * 0.05)

def apply_pricing(base_price: float, discount_fn, **kwargs) -> float:
    return discount_fn(base_price, **kwargs)

# Usage
final = apply_pricing(100, vip_discount)
print(final)  # 80.0
```

**2. Dictionary dispatch:**

```python
strategies = {
    "vip": lambda p: p * 0.8,
    "bulk": lambda p, q: p * (1 - q // 10 * 0.05),
    "seasonal": lambda p: p - 5,
}

def get_price(base: float, strategy: str, **kwargs) -> float:
    return strategies[strategy](base, **kwargs)
```

### Tradeoffs & When NOT to Use

| Aspect | Consideration |
|--------|----------------|
| **Simplicity** | Functions often sufficient; don't over-engineer |
| **State** | Strategies with state need classes; functions can't hold config |
| **Reuse** | Class-based strategies are more reusable |
| **Testing** | Easier to mock function-based strategies |

**Don't use Strategy if:**
- Only 1-2 algorithms (just use conditional logic)
- Strategies share state (use State pattern instead)
- Algorithm selection is static (hardcode at compile time)

### ELI10

"The Strategy pattern is like a restaurant menu. Different pricing strategies are different recipes (menu items). You pick which recipe (strategy) to use, but the chef (pricing engine) doesn't care—they execute whatever recipe you hand them."

### Interview Recognition & Production Use

**Recognition clues:**
- "Different algorithms for the same problem"
- "We want to swap algorithms without changing client code"
- "Which algorithm depends on runtime conditions"

**Production:**
- Payment processing (Stripe vs PayPal vs crypto)
- Sorting algorithms (quicksort vs merge sort vs heap sort)
- Compression strategies (gzip vs brotli vs none)
- Authentication (OAuth vs JWT vs API key)

---

## 3. State Pattern

### The Problem

You're building an order management system. Orders transition: PENDING → CONFIRMED → SHIPPED → DELIVERED. Each state has different valid actions. The naive approach uses flags:

```python
# ❌ NAIVE: State tangled with logic
class Order:
    def __init__(self, order_id: str):
        self.order_id = order_id
        self.state = "PENDING"
    
    def confirm(self):
        if self.state == "PENDING":
            self.state = "CONFIRMED"
        else:
            raise ValueError("Can't confirm from this state")
    
    def ship(self):
        if self.state == "CONFIRMED":
            self.state = "SHIPPED"
        else:
            raise ValueError("Can't ship from this state")
    
    def cancel(self):
        if self.state in ["PENDING", "CONFIRMED"]:  # Can cancel from some states
            self.state = "CANCELLED"
        else:
            raise ValueError("Can't cancel once shipped")
```

**Problems:** Complex if/else chains, scattered state logic, hard to add new states.

### Real-World Analogy

Traffic lights change behavior based on state: Red means "stop," yellow means "prepare," green means "go." Each state has its own rules and transitions. A light doesn't contain all behavior at once—it changes state and behaves accordingly.

### Step-by-Step Derivation

1. **Identify states:** What are the distinct configurations?
2. **Transitions:** How do states change?
3. **State-specific behavior:** What actions are valid in each state?
4. **Encapsulate state:** Move state logic into state classes
5. **Context delegates:** Order delegates to current state

### ASCII Structure Diagram

```
┌─────────────────┐
│     Context     │
│    (Order)      │
├─────────────────┤
│ state ◄─────────┼──┐
│ confirm()       │  │
│ ship()          │  │
│ cancel()        │  │
└─────────────────┘  │
                     ▼
              ┌──────────────┐
              │    State     │
              │ (Abstract)   │
              ├──────────────┤
              │ confirm()    │
              │ ship()       │
              │ cancel()     │
              └──────────────┘
                     △
        ┌────────────┼────────────┐
        │            │            │
    ┌─────────┐ ┌─────────┐ ┌─────────┐
    │PENDING  │ │CONFIRMED│ │ SHIPPED │
    │State    │ │State    │ │State    │
    └─────────┘ └─────────┘ └─────────┘
```

### Full Python Implementation

```python
from enum import Enum
from abc import ABC, abstractmethod
from typing import Optional
from dataclasses import dataclass
from datetime import datetime

# ✅ STATE INTERFACE
class OrderState(ABC):
    """Base class for all order states."""
    
    @abstractmethod
    def confirm(self, order: 'Order') -> None:
        pass
    
    @abstractmethod
    def ship(self, order: 'Order') -> None:
        pass
    
    @abstractmethod
    def cancel(self, order: 'Order') -> None:
        pass
    
    @abstractmethod
    def __repr__(self) -> str:
        pass

# Concrete States
class PendingState(OrderState):
    def confirm(self, order: 'Order') -> None:
        print(f"✓ Order {order.order_id} confirmed")
        order.state = ConfirmedState()
    
    def ship(self, order: 'Order') -> None:
        raise ValueError("Cannot ship a pending order")
    
    def cancel(self, order: 'Order') -> None:
        print(f"✗ Order {order.order_id} cancelled")
        order.state = CancelledState()
    
    def __repr__(self) -> str:
        return "PENDING"

class ConfirmedState(OrderState):
    def confirm(self, order: 'Order') -> None:
        raise ValueError("Order already confirmed")
    
    def ship(self, order: 'Order') -> None:
        print(f"📦 Order {order.order_id} shipped")
        order.state = ShippedState()
    
    def cancel(self, order: 'Order') -> None:
        print(f"✗ Order {order.order_id} cancelled")
        order.state = CancelledState()
    
    def __repr__(self) -> str:
        return "CONFIRMED"

class ShippedState(OrderState):
    def confirm(self, order: 'Order') -> None:
        raise ValueError("Order already confirmed")
    
    def ship(self, order: 'Order') -> None:
        raise ValueError("Order already shipped")
    
    def cancel(self, order: 'Order') -> None:
        raise ValueError("Cannot cancel shipped order")
    
    def __repr__(self) -> str:
        return "SHIPPED"

class DeliveredState(OrderState):
    def confirm(self, order: 'Order') -> None:
        raise ValueError("Order already delivered")
    
    def ship(self, order: 'Order') -> None:
        raise ValueError("Order already delivered")
    
    def cancel(self, order: 'Order') -> None:
        raise ValueError("Cannot cancel delivered order")
    
    def __repr__(self) -> str:
        return "DELIVERED"

class CancelledState(OrderState):
    def confirm(self, order: 'Order') -> None:
        raise ValueError("Cannot confirm cancelled order")
    
    def ship(self, order: 'Order') -> None:
        raise ValueError("Cannot ship cancelled order")
    
    def cancel(self, order: 'Order') -> None:
        raise ValueError("Order already cancelled")
    
    def __repr__(self) -> str:
        return "CANCELLED"

# ✅ CONTEXT
@dataclass
class Order:
    order_id: str
    state: OrderState
    created_at: datetime = None
    
    def __post_init__(self):
        if self.created_at is None:
            self.created_at = datetime.now()
    
    def confirm(self) -> None:
        self.state.confirm(self)
    
    def ship(self) -> None:
        self.state.ship(self)
    
    def cancel(self) -> None:
        self.state.cancel(self)
    
    def __repr__(self) -> str:
        return f"Order({self.order_id}, {self.state})"

# Usage
def demo_state():
    print("=== STATE PATTERN ===")
    
    order = Order("ORD-001", PendingState())
    print(order)  # Order(ORD-001, PENDING)
    
    order.confirm()  # ✓ Order ORD-001 confirmed
    print(order)     # Order(ORD-001, CONFIRMED)
    
    order.ship()     # 📦 Order ORD-001 shipped
    print(order)     # Order(ORD-001, SHIPPED)
    
    try:
        order.cancel()  # ✗ Cannot cancel shipped order
    except ValueError as e:
        print(f"ERROR: {e}")
```

### Pythonic Alternatives

**1. Using Enum + dict dispatch:**

```python
from enum import Enum

class OrderStatus(Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"

class SimpleOrder:
    def __init__(self, order_id: str):
        self.order_id = order_id
        self.status = OrderStatus.PENDING
    
    def confirm(self):
        allowed = {OrderStatus.PENDING}
        if self.status not in allowed:
            raise ValueError(f"Cannot confirm from {self.status}")
        self.status = OrderStatus.CONFIRMED
    
    def ship(self):
        allowed = {OrderStatus.CONFIRMED}
        if self.status not in allowed:
            raise ValueError(f"Cannot ship from {self.status}")
        self.status = OrderStatus.SHIPPED

# Simple state machine: use when you have few states and actions
```

**2. Using `transitions` library (complex state machines):**

```python
# Requires: pip install transitions
from transitions import Machine

states = ['pending', 'confirmed', 'shipped', 'delivered', 'cancelled']

order = Machine(model=None, states=states, initial='pending')
order.add_transition('confirm', 'pending', 'confirmed')
order.add_transition('ship', 'confirmed', 'shipped')
order.add_transition('deliver', 'shipped', 'delivered')
order.add_transition('cancel', ['pending', 'confirmed'], 'cancelled')

order.confirm()
print(order.state)  # confirmed
```

### Tradeoffs & When NOT to Use

| Aspect | Consideration |
|--------|----------------|
| **Complexity** | Classes needed for each state; boilerplate if many states |
| **State data** | Enum-based simpler if no state-specific data |
| **Transitions** | Full State pattern more flexible; Enum better for rigid flows |
| **Testing** | State classes easy to test individually |

**Don't use State if:**
- Only 2-3 states with simple transitions (use Enum)
- No state-specific behavior (use status flag)
- Transitions are fixed at compile time (use Enum)

### ELI10

"The State pattern is like a video game character. The character's health determines what it can do: 'healthy' can run, 'weak' can only walk, 'dead' can't move. The character doesn't need to know all behaviors—it just follows its current state's rules."

### Interview Recognition & Production Use

**Recognition clues:**
- "Object behavior changes based on internal state"
- "We have a workflow/state machine"
- "Different actions available in different states"

**Production:**
- Order workflows (e-commerce)
- User account states (trial → paid → suspended)
- Game states (playing → paused → game over)
- Workflow engines (Airflow DAG states)
- Payment processing (pending → authorized → captured)

---

## 4. Command Pattern

### The Problem

Building a document editor with undo/redo. The naive approach ties each command to the UI:

```python
# ❌ NAIVE: Commands scattered, no undo
class DocumentEditor:
    def __init__(self):
        self.text = ""
    
    def bold_selection(self, start: int, end: int):
        # Logic buried here
        self.text = self.text[:start] + f"**{self.text[start:end]}**" + self.text[end:]
    
    def italic_selection(self, start: int, end: int):
        self.text = self.text[:start] + f"*{self.text[start:end]}*" + self.text[end:]
    
    # No way to undo! No log of actions!
```

**Problems:** Commands tightly coupled to UI, no history, no undo/redo, no logging.

### Real-World Analogy

A restaurant kitchen uses order tickets. Instead of customers yelling at the chef, a waiter writes a command (ticket) and puts it in a queue. The chef reads tickets and executes them. Tickets can be queued, logged, cancelled, replayed.

### Step-by-Step Derivation

1. **Encapsulate request:** Wrap action + parameters in an object
2. **Command interface:** All commands implement execute/undo
3. **Invoker:** Executes command objects, maintains history
4. **Receiver:** Object that performs the actual work
5. **Queue/Log:** Store commands for replay, undo, audit

### ASCII Structure Diagram

```
┌──────────┐
│ Invoker  │─────┬────────────────┐
│(Button,  │     │                │
│Keyboard) │     ▼                ▼
└──────────┘  ┌─────────┐  ┌─────────────┐
              │ Command │  │ History &   │
              │ Queue   │  │ Undo Stack  │
              └─────────┘  └─────────────┘
                   │
                   ▼
            ┌─────────────────┐
            │   Command Base  │
            │ execute()/undo()│
            └─────────────────┘
                   △
        ┌──────────┼──────────┐
        │          │          │
   ┌────────┐ ┌────────┐ ┌──────────┐
   │  Bold  │ │Italic  │ │InsertText│
   │Command │ │Command │ │Command   │
   └────────┘ └────────┘ └──────────┘
        │         │          │
        └─────────┴──────────┘
             │
             ▼
        ┌──────────────┐
        │ Receiver:    │
        │ Document     │
        └──────────────┘
```

### Full Python Implementation

```python
from abc import ABC, abstractmethod
from typing import Any, list
from dataclasses import dataclass
import copy

# ✅ COMMAND INTERFACE
class Command(ABC):
    """All commands must implement execute and undo."""
    
    @abstractmethod
    def execute(self) -> None:
        pass
    
    @abstractmethod
    def undo(self) -> None:
        pass

# Receiver: The object being manipulated
@dataclass
class Document:
    content: str = ""
    cursor_pos: int = 0
    
    def insert_text(self, text: str, pos: int) -> None:
        self.content = self.content[:pos] + text + self.content[pos:]
        self.cursor_pos = pos + len(text)
    
    def apply_formatting(self, start: int, end: int, format_type: str) -> None:
        """Apply bold, italic, or underline."""
        if format_type == "bold":
            wrapper = "**"
        elif format_type == "italic":
            wrapper = "*"
        elif format_type == "underline":
            wrapper = "__"
        else:
            return
        
        text = self.content[start:end]
        self.content = self.content[:start] + wrapper + text + wrapper + self.content[end:]
        self.cursor_pos = end + 2 * len(wrapper)
    
    def delete(self, start: int, end: int) -> None:
        self.content = self.content[:start] + self.content[end:]
        self.cursor_pos = start

# Concrete Commands
class InsertTextCommand(Command):
    def __init__(self, document: Document, text: str, pos: int):
        self.document = document
        self.text = text
        self.pos = pos
    
    def execute(self) -> None:
        self.document.insert_text(self.text, self.pos)
    
    def undo(self) -> None:
        self.document.delete(self.pos, self.pos + len(self.text))

class FormatCommand(Command):
    def __init__(self, document: Document, start: int, end: int, format_type: str):
        self.document = document
        self.start = start
        self.end = end
        self.format_type = format_type
        self.original_content = None
    
    def execute(self) -> None:
        self.original_content = self.document.content
        self.document.apply_formatting(self.start, self.end, self.format_type)
    
    def undo(self) -> None:
        self.document.content = self.original_content

class MacroCommand(Command):
    """Composite: executes multiple commands."""
    def __init__(self, commands: list[Command]):
        self.commands = commands
    
    def execute(self) -> None:
        for cmd in self.commands:
            cmd.execute()
    
    def undo(self) -> None:
        for cmd in reversed(self.commands):
            cmd.undo()

# ✅ INVOKER
class DocumentEditor:
    def __init__(self, document: Document):
        self.document = document
        self.history: list[Command] = []
        self.undo_stack: list[Command] = []
    
    def execute_command(self, command: Command) -> None:
        command.execute()
        self.history.append(command)
        self.undo_stack.clear()  # Clear redo stack after new action
    
    def undo(self) -> None:
        if not self.history:
            print("Nothing to undo")
            return
        
        command = self.history.pop()
        command.undo()
        self.undo_stack.append(command)
        print(f"✓ Undid: {command.__class__.__name__}")
    
    def redo(self) -> None:
        if not self.undo_stack:
            print("Nothing to redo")
            return
        
        command = self.undo_stack.pop()
        command.execute()
        self.history.append(command)
        print(f"✓ Redid: {command.__class__.__name__}")
    
    def get_history_log(self) -> list[str]:
        """Audit log of all actions."""
        return [cmd.__class__.__name__ for cmd in self.history]

# Usage
def demo_command():
    print("=== COMMAND PATTERN ===")
    
    doc = Document()
    editor = DocumentEditor(doc)
    
    # Execute commands
    editor.execute_command(InsertTextCommand(doc, "Hello ", 0))
    print(f"Doc: '{doc.content}'")
    
    editor.execute_command(InsertTextCommand(doc, "World", 6))
    print(f"Doc: '{doc.content}'")
    
    editor.execute_command(FormatCommand(doc, 0, 5, "bold"))
    print(f"Doc: '{doc.content}'")
    
    # Undo
    editor.undo()
    print(f"After undo: '{doc.content}'")
    
    editor.undo()
    print(f"After undo: '{doc.content}'")
    
    # Redo
    editor.redo()
    print(f"After redo: '{doc.content}'")
    
    # Macro command
    macro = MacroCommand([
        InsertTextCommand(doc, "!", len(doc.content)),
        FormatCommand(doc, 0, len(doc.content), "italic")
    ])
    editor.execute_command(macro)
    print(f"After macro: '{doc.content}'")
    
    print(f"History: {editor.get_history_log()}")
```

### Pythonic Alternatives

**1. Closures as lightweight commands:**

```python
class Document:
    def __init__(self):
        self.content = ""
        self.history = []
    
    def add_command(self, cmd_name: str, execute_fn, undo_fn):
        def command():
            execute_fn()
            self.history.append(undo_fn)
        return command

doc = Document()
cmd = doc.add_command(
    "insert",
    lambda: setattr(doc, 'content', doc.content + "Hello"),
    lambda: setattr(doc, 'content', "")
)
```

**2. Using `functools.partial` for command binding:**

```python
from functools import partial

def apply_formatting(doc, start, end, fmt):
    doc.content = f"{fmt}({doc.content[start:end]})"

doc = Document()
bold_cmd = partial(apply_formatting, doc, 0, 5, "**")
bold_cmd()  # Execute
```

### Tradeoffs & When NOT to Use

| Aspect | Consideration |
|--------|----------------|
| **Memory** | Every command object stored; large history = memory pressure |
| **Undo depth** | Limited undo stack if memory constrained |
| **Command state** | Mutable commands can cause issues (deep copy if needed) |
| **Learning curve** | Requires understanding multiple classes |

**Don't use Command if:**
- Simple fire-and-forget actions (just call functions)
- No need for undo/redo (extra complexity)
- High-volume commands (object creation overhead)

### ELI10

"The Command pattern wraps actions into objects so you can store them, replay them, or undo them. Like writing everything you do on a note card—you can read the card later, repeat it, or throw it away."

### Interview Recognition & Production Use

**Recognition clues:**
- "We need undo/redo functionality"
- "We need to queue/schedule actions"
- "We need an audit log"
- "We need to batch operations (macro)"

**Production:**
- Text editors (undo/redo)
- Task queues (Celery, async tasks)
- Transactional logs (databases)
- API request/response logging
- Git-style command history

---

## 5. Chain of Responsibility Pattern

### The Problem

You're building an HTTP request pipeline. Requests must go through: auth → rate limiting → logging → handler. The naive approach nests function calls:

```python
# ❌ NAIVE: Deeply nested, hard to reorder
def handle_request(request):
    auth_result = check_auth(request)
    if not auth_result:
        return "Unauthorized"
    
    rate_limit_result = check_rate_limit(request.user)
    if not rate_limit_result:
        return "Rate limited"
    
    log_request(request)
    
    return process_business_logic(request)
    # Hard to skip middleware, reorder, or add new ones
```

**Problems:** Middleware tightly coupled, hard to compose, order is fixed.

### Real-World Analogy

A warehouse approval process: your request goes to Supervisor → Manager → Director, each looking at it and deciding "approve," "reject," or "pass to next person." If someone approves, the chain stops.

### Step-by-Step Derivation

1. **Handler interface:** Each handler can process or pass
2. **Chain building:** Link handlers together
3. **Request propagation:** Pass request down the chain
4. **Exit strategy:** Handler can stop chain or continue

### ASCII Structure Diagram

```
Request
  │
  ▼
┌──────────────────┐
│ Handler 1        │     ┌────────────┐
│ (Auth)           │────▶│ Response   │
└──────────────────┘     │ (if done)  │
  │ (not done)           └────────────┘
  ▼
┌──────────────────┐
│ Handler 2        │     ┌────────────┐
│ (RateLimit)      │────▶│ Response   │
└──────────────────┘     │ (if done)  │
  │ (not done)           └────────────┘
  ▼
┌──────────────────┐
│ Handler 3        │     ┌────────────┐
│ (Logging)        │────▶│ Response   │
└──────────────────┘     │ (if done)  │
  │ (not done)           └────────────┘
  ▼
┌──────────────────┐
│ Handler 4        │     ┌────────────┐
│ (Business Logic) │────▶│ Response   │
└──────────────────┘     └────────────┘
```

### Full Python Implementation

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Optional, Any
import time

# ✅ REQUEST OBJECT
@dataclass
class Request:
    path: str
    method: str
    user_id: Optional[str] = None
    headers: dict = None
    
    def __post_init__(self):
        if self.headers is None:
            self.headers = {}

@dataclass
class Response:
    status: int
    body: str

# ✅ HANDLER INTERFACE
class Middleware(ABC):
    """Base middleware class."""
    
    def __init__(self):
        self.next_handler: Optional[Middleware] = None
    
    def set_next(self, handler: 'Middleware') -> 'Middleware':
        """Add next handler in chain."""
        self.next_handler = handler
        return handler
    
    def handle(self, request: Request) -> Response:
        """Process request or pass to next."""
        processed = self.process(request)
        
        if processed is not None:
            return processed  # Stop chain
        
        if self.next_handler:
            return self.next_handler.handle(request)  # Continue
        
        # End of chain
        return Response(500, "No handler processed request")
    
    @abstractmethod
    def process(self, request: Request) -> Optional[Response]:
        """Return Response to stop chain, None to continue."""
        pass

# Concrete Middleware
class AuthMiddleware(Middleware):
    def __init__(self, valid_tokens: set[str]):
        super().__init__()
        self.valid_tokens = valid_tokens
    
    def process(self, request: Request) -> Optional[Response]:
        token = request.headers.get("Authorization")
        if token not in self.valid_tokens:
            return Response(401, "Unauthorized: Invalid token")
        request.user_id = "user_" + token[:4]
        return None  # Continue to next

class RateLimitMiddleware(Middleware):
    def __init__(self, max_requests_per_min: int = 60):
        super().__init__()
        self.max_requests = max_requests_per_min
        self.requests = {}
    
    def process(self, request: Request) -> Optional[Response]:
        user_id = request.user_id or "anonymous"
        now = time.time()
        
        if user_id not in self.requests:
            self.requests[user_id] = []
        
        # Remove old requests outside window
        self.requests[user_id] = [t for t in self.requests[user_id] if now - t < 60]
        
        if len(self.requests[user_id]) >= self.max_requests:
            return Response(429, "Rate limit exceeded")
        
        self.requests[user_id].append(now)
        return None  # Continue

class LoggingMiddleware(Middleware):
    def process(self, request: Request) -> Optional[Response]:
        print(f"📝 {request.method} {request.path} (user: {request.user_id})")
        return None  # Continue

class ValidationMiddleware(Middleware):
    def __init__(self, valid_paths: set[str]):
        super().__init__()
        self.valid_paths = valid_paths
    
    def process(self, request: Request) -> Optional[Response]:
        if request.path not in self.valid_paths:
            return Response(404, "Path not found")
        return None  # Continue

# ✅ FINAL HANDLER
class BusinessLogicHandler(Middleware):
    def process(self, request: Request) -> Optional[Response]:
        return Response(200, f"Success: {request.path}")

# ✅ BUILDER
class PipelineBuilder:
    def __init__(self):
        self.first: Optional[Middleware] = None
        self.current: Optional[Middleware] = None
    
    def add_middleware(self, middleware: Middleware) -> 'PipelineBuilder':
        if self.first is None:
            self.first = middleware
            self.current = middleware
        else:
            self.current = self.current.set_next(middleware)
        return self
    
    def build(self) -> Middleware:
        return self.first

# Usage
def demo_chain_of_responsibility():
    print("=== CHAIN OF RESPONSIBILITY ===")
    
    # Build pipeline
    pipeline = (PipelineBuilder()
        .add_middleware(AuthMiddleware({"token_abc123", "token_xyz789"}))
        .add_middleware(RateLimitMiddleware(max_requests_per_min=100))
        .add_middleware(LoggingMiddleware())
        .add_middleware(ValidationMiddleware({"/api/users", "/api/orders"}))
        .add_middleware(BusinessLogicHandler())
        .build())
    
    # Test requests
    req1 = Request("/api/users", "GET", headers={"Authorization": "token_abc123"})
    res1 = pipeline.handle(req1)
    print(f"Response: {res1.status} {res1.body}\n")
    
    req2 = Request("/api/invalid", "GET", headers={"Authorization": "token_abc123"})
    res2 = pipeline.handle(req2)
    print(f"Response: {res2.status} {res2.body}\n")
    
    req3 = Request("/api/users", "GET", headers={"Authorization": "invalid"})
    res3 = pipeline.handle(req3)
    print(f"Response: {res3.status} {res3.body}")

```

### Pythonic Alternatives

**1. Decorator-style (simplest):**

```python
def auth_required(handler):
    def wrapper(request):
        if "token" not in request.headers:
            return Response(401, "Unauthorized")
        return handler(request)
    return wrapper

def rate_limit(handler):
    def wrapper(request):
        # Check rate limit
        return handler(request)
    return wrapper

@rate_limit
@auth_required
def handle_request(request):
    return Response(200, "OK")
```

**2. List of handlers (functional chain):**

```python
def process_request(request, handlers):
    for handler in handlers:
        result = handler(request)
        if result is not None:
            return result
    return Response(500, "No handler")

handlers = [auth_check, rate_limit_check, log_request, business_logic]
response = process_request(request, handlers)
```

### Tradeoffs & When NOT to Use

| Aspect | Consideration |
|--------|----------------|
| **Complexity** | Chain objects add boilerplate; decorators simpler for linear chains |
| **Dynamic chains** | Easy to reorder/skip handlers dynamically |
| **Debugging** | Hard to trace where request was stopped |
| **Performance** | Each handler adds call overhead |

**Don't use Chain if:**
- Only 1-2 handlers (just call functions)
- Handlers aren't independent (static order)
- Performance is critical (decorator overhead)

### ELI10

"The Chain of Responsibility is like a relay race. The baton (request) passes from runner to runner (handler). Each runner checks if they should stop or pass it on. If a runner catches it, they don't need to pass it further."

### Interview Recognition & Production Use

**Recognition clues:**
- "Middleware pipeline"
- "Request goes through multiple stages"
- "Early exit if condition met"
- "Can skip or reorder stages"

**Production:**
- Web framework middleware (Django, FastAPI, Express)
- Logging handlers (Python logging module)
- Authentication pipelines
- Approval workflows
- Event processing pipelines

---

## 6. Mediator Pattern

### The Problem

In a multi-player chat room, users communicate directly: each user listens to all others, creating N-to-N coupling. If you remove a user, everyone must update listeners. The naive approach:

```python
# ❌ NAIVE: N-to-N direct communication
class User:
    def __init__(self, name: str):
        self.name = name
        self.friends = []
    
    def send_message(self, msg: str):
        for friend in self.friends:
            friend.receive_message(self.name, msg)
    
    def add_friend(self, user: 'User'):
        self.friends.append(user)
        user.friends.append(self)  # Back-reference!
    
    def leave(self):
        for friend in self.friends:
            friend.friends.remove(self)  # Update all friends!
```

**Problems:** Tightly coupled, adding user requires updating all others, removing user is error-prone.

### Real-World Analogy

Air Traffic Control: Pilots don't talk to each other directly—they communicate through ATC. ATC decides who can take off, land, which altitude to use. One central authority coordinates N planes without them directly talking.

### Step-by-Step Derivation

1. **Central mediator:** One object coordinates all communication
2. **Objects notify mediator:** Instead of notifying each other
3. **Mediator coordinates:** Mediator decides what to do
4. **Decoupling:** Objects only know about mediator, not each other

### ASCII Structure Diagram

```
    ┌──────────────┐
    │   Mediator   │
    │  (ChatRoom)  │
    └──────────────┘
      △     △     △
      │     │     │
   ┌──┘     │     └──┐
   │        │        │
   ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│User 1│ │User 2│ │User 3│
└──────┘ └──────┘ └──────┘

Users talk ONLY to Mediator
Mediator coordinates messages
```

### Full Python Implementation

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import dict, list, Optional
from datetime import datetime
import threading

# ✅ MEDIATOR INTERFACE
class ChatRoomMediator(ABC):
    @abstractmethod
    def send_message(self, sender_name: str, message: str) -> None:
        pass
    
    @abstractmethod
    def add_user(self, user: 'ChatUser') -> None:
        pass
    
    @abstractmethod
    def remove_user(self, user: 'ChatUser') -> None:
        pass

# ✅ COLLEAGUE INTERFACE
class ChatUser(ABC):
    def __init__(self, name: str, mediator: ChatRoomMediator):
        self.name = name
        self.mediator = mediator
        self.mediator.add_user(self)
    
    @abstractmethod
    def send(self, message: str) -> None:
        """Send message through mediator."""
        pass
    
    @abstractmethod
    def receive(self, sender: str, message: str) -> None:
        """Receive message from mediator."""
        pass

# ✅ CONCRETE MEDIATOR
@dataclass
class ChatMessage:
    timestamp: datetime
    sender: str
    content: str

class ConcreteChatRoom(ChatRoomMediator):
    def __init__(self, name: str):
        self.name = name
        self.users: dict[str, ChatUser] = {}
        self.message_history: list[ChatMessage] = []
        self.lock = threading.RLock()
    
    def add_user(self, user: ChatUser) -> None:
        with self.lock:
            self.users[user.name] = user
            print(f"✓ {user.name} joined {self.name}")
            self._broadcast_system_message(f"{user.name} joined")
    
    def remove_user(self, user: ChatUser) -> None:
        with self.lock:
            if user.name in self.users:
                del self.users[user.name]
                print(f"✓ {user.name} left {self.name}")
                self._broadcast_system_message(f"{user.name} left")
    
    def send_message(self, sender_name: str, message: str) -> None:
        with self.lock:
            sender = self.users.get(sender_name)
            if not sender:
                print(f"ERROR: {sender_name} not in room")
                return
            
            # Store in history
            msg_obj = ChatMessage(datetime.now(), sender_name, message)
            self.message_history.append(msg_obj)
            
            # Broadcast to all (including sender for echo)
            for user in self.users.values():
                if user.name != sender_name:
                    user.receive(sender_name, message)
            
            print(f"💬 {sender_name}: {message}")
    
    def _broadcast_system_message(self, message: str) -> None:
        for user in self.users.values():
            user.receive("[SYSTEM]", message)
    
    def get_history(self, limit: int = 10) -> list[ChatMessage]:
        with self.lock:
            return self.message_history[-limit:]

# ✅ CONCRETE COLLEAGUES
class ConcreteUser(ChatUser):
    def __init__(self, name: str, mediator: ChatRoomMediator):
        self.inbox: list[ChatMessage] = []
        super().__init__(name, mediator)
    
    def send(self, message: str) -> None:
        self.mediator.send_message(self.name, message)
    
    def receive(self, sender: str, message: str) -> None:
        msg = ChatMessage(datetime.now(), sender, message)
        self.inbox.append(msg)

# ✅ ALTERNATIVE: Admin user with power
class AdminUser(ChatUser):
    def send(self, message: str) -> None:
        self.mediator.send_message(f"{self.name} [ADMIN]", message)
    
    def receive(self, sender: str, message: str) -> None:
        print(f"[{self.name} inbox] {sender}: {message}")

# Usage
def demo_mediator():
    print("=== MEDIATOR PATTERN ===")
    
    # Create chat room (mediator)
    room = ConcreteChatRoom("Python-Dev-Room")
    
    # Create users (colleagues)
    alice = ConcreteUser("Alice", room)
    bob = ConcreteUser("Bob", room)
    charlie = ConcreteUser("Charlie", room)
    admin = AdminUser("Moderator", room)
    
    print()  # Whitespace
    
    # Send messages through mediator
    alice.send("Hello everyone!")
    bob.send("Hi Alice!")
    charlie.send("Hey all!")
    
    print()
    
    # Check inboxes
    print(f"Alice inbox: {len(alice.inbox)} messages")
    for msg in alice.inbox[:2]:
        print(f"  {msg.sender}: {msg.content}")
    
    print()
    
    # Remove user
    bob_left = bob
    room.remove_user(bob_left)
    
    alice.send("Bob left us!")
    bob_left.send("Oops, I'm not in the room")  # Will fail

# ✅ ADVANCED: Selective broadcasting (groups)
class GroupChatRoom(ConcreteChatRoom):
    def __init__(self, name: str):
        super().__init__(name)
        self.groups: dict[str, set[str]] = {}
    
    def create_group(self, group_name: str) -> None:
        self.groups[group_name] = set()
    
    def add_to_group(self, user_name: str, group_name: str) -> None:
        if group_name in self.groups:
            self.groups[group_name].add(user_name)
    
    def send_group_message(self, sender_name: str, group_name: str, message: str) -> None:
        """Send only to group members."""
        with self.lock:
            if group_name not in self.groups:
                print(f"ERROR: Group {group_name} doesn't exist")
                return
            
            for user_name in self.groups[group_name]:
                if user_name != sender_name and user_name in self.users:
                    self.users[user_name].receive(sender_name, f"[{group_name}] {message}")
```

### Pythonic Alternatives

**1. When Observer is enough (simpler):**

Mediator and Observer are similar. Use Observer if:
- No central decision-making needed
- Just broadcast to all listeners

```python
from typing import Callable

class SimpleEventBus:
    def __init__(self):
        self.listeners: dict[str, list[Callable]] = {}
    
    def subscribe(self, event: str, callback: Callable):
        if event not in self.listeners:
            self.listeners[event] = []
        self.listeners[event].append(callback)
    
    def publish(self, event: str, data: any):
        if event in self.listeners:
            for callback in self.listeners[event]:
                callback(data)

bus = SimpleEventBus()
bus.subscribe("user_joined", lambda name: print(f"{name} joined"))
bus.publish("user_joined", "Alice")
```

**2. Using `dataclasses` + event system:**

```python
@dataclass
class UserJoinedEvent:
    user_name: str
    timestamp: datetime

class EventMediator:
    def __init__(self):
        self.handlers = {}
    
    def register(self, event_type, handler):
        if event_type not in self.handlers:
            self.handlers[event_type] = []
        self.handlers[event_type].append(handler)
    
    def emit(self, event):
        for handler in self.handlers.get(type(event), []):
            handler(event)
```

### Mediator vs Observer

When to use each:

| Aspect | Mediator | Observer |
|--------|----------|----------|
| **Complexity** | Central coordinator | Simple broadcast |
| **Logic** | Mediator makes decisions | Observers independent |
| **Coupling** | All → Mediator (hub) | All → Observer independently |
| **Use** | Chat room, ATC, game lobby | Stock price changes, events |

### Tradeoffs & When NOT to Use

| Aspect | Consideration |
|--------|----------------|
| **Complexity** | Mediator becomes a "god object" if too much logic |
| **Single point of failure** | Mediator breaks = whole system breaks |
| **Testing** | Need to test mediator + all colleagues |
| **Debugging** | Hard to trace message flow |

**Don't use Mediator if:**
- Only 2 objects communicating (just call each other)
- No central decision-making (use Observer)
- Colleagues have independent existence (Observer better)

### ELI10

"The Mediator pattern is like a switchboard operator. Instead of phones calling each other, they call the operator. The operator figures out who should talk to whom and connects calls accordingly. Nobody talks directly; everything goes through the operator."

### Interview Recognition & Production Use

**Recognition clues:**
- "Many objects need to communicate"
- "Reduce N-to-N dependencies"
- "Central coordinator for complex interactions"
- "Each peer needs different behavior"

**Production:**
- Chat rooms / messaging systems
- Air traffic control systems
- Game lobbies (matchmaking mediator)
- Dialog boxes with complex interactions
- Publisher-subscriber systems
- Workflow engines (mediator coordinates task transitions)

---

## Pattern Recognition Quick Reference

| Pattern | Problem | Solution | Production |
|---------|---------|----------|-----------|
| **Observer** | Multiple subsystems need event notifications | Observers subscribe; observable broadcasts | Django signals, GUI frameworks |
| **Strategy** | Algorithm selection at runtime | Encapsulate algorithms; pass strategy | Payment gateways, sorting |
| **State** | Object behavior depends on state | State classes with transition logic | Order workflows, game states |
| **Command** | Need to queue, log, undo actions | Wrap actions in command objects | Undo/redo, task queues |
| **Chain of Responsibility** | Pass request through handlers | Link handlers; each processes or skips | HTTP middleware, logging |
| **Mediator** | Reduce N-to-N dependencies | Central coordinator (hub) | Chat rooms, ATC, lobbies |

---

## Interview Tips

1. **Recognize the problem first:** "This is a state machine" → State pattern
2. **Mention tradeoffs:** Patterns aren't one-size-fits-all
3. **Show Python idioms:** Use functions, protocols, and Enum when simpler
4. **Think about production:** "This works in LLD but might need async/threading in real code"
5. **Ask clarifying questions:** "How many observers?" "Concurrent access?" "Undo depth?"# 7. Memento

## Problem Statement
How do you capture and restore an object's internal state without violating encapsulation? Traditional snapshot approaches expose private fields; Memento pattern encapsulates state changes into immutable, opaque objects.

## Real-World Analogy
**Save game in a video game.** When you hit "Save," the game captures current player position, inventory, quest status, health—everything needed to resume later. You can't modify that save file directly (it's read-only for the game); you can only load it. Multiple saves exist independently.

## Python Implementation

```python
from dataclasses import dataclass
from collections import deque
from typing import Optional

@dataclass(frozen=True)
class EditorMemento:
    """Immutable snapshot of text editor state."""
    content: str
    cursor_position: int
    
    def __repr__(self) -> str:
        return f"EditorMemento(pos={self.cursor_position}, len={len(self.content)})"


class TextEditor:
    """Originator: creates mementos and restores from them."""
    
    def __init__(self) -> None:
        self._content: str = ""
        self._cursor: int = 0
    
    def type_text(self, text: str) -> None:
        """Insert text at cursor position."""
        self._content = self._content[:self._cursor] + text + self._content[self._cursor:]
        self._cursor += len(text)
    
    def delete(self, count: int = 1) -> None:
        """Delete `count` characters before cursor."""
        if self._cursor > 0:
            self._content = self._content[:self._cursor - count] + self._content[self._cursor:]
            self._cursor = max(0, self._cursor - count)
    
    def move_cursor(self, position: int) -> None:
        """Move cursor to absolute position."""
        self._cursor = max(0, min(position, len(self._content)))
    
    def save(self) -> EditorMemento:
        """Capture current state (no side effects)."""
        return EditorMemento(content=self._content, cursor_position=self._cursor)
    
    def restore(self, memento: EditorMemento) -> None:
        """Restore from memento."""
        self._content = memento.content
        self._cursor = memento.cursor_position
    
    def get_state(self) -> tuple[str, int]:
        """For display/inspection."""
        return self._content, self._cursor


class UndoRedoHistory:
    """Caretaker: manages undo/redo stacks."""
    
    def __init__(self, max_undo: int = 50, max_redo: int = 50) -> None:
        self._undo_stack: deque[EditorMemento] = deque(maxlen=max_undo)
        self._redo_stack: deque[EditorMemento] = deque(maxlen=max_redo)
    
    def save_state(self, memento: EditorMemento) -> None:
        """Push to undo stack; clear redo when new action occurs."""
        self._undo_stack.append(memento)
        self._redo_stack.clear()
    
    def undo(self) -> Optional[EditorMemento]:
        """Pop from undo; push to redo."""
        if self._undo_stack:
            memento = self._undo_stack.pop()
            return memento
        return None
    
    def redo(self) -> Optional[EditorMemento]:
        """Pop from redo; push to undo."""
        if self._redo_stack:
            memento = self._redo_stack.pop()
            return memento
        return None
    
    def can_undo(self) -> bool:
        return bool(self._undo_stack)
    
    def can_redo(self) -> bool:
        return bool(self._redo_stack)


# Full working example
def demo_memento() -> None:
    """Demonstrate undo/redo with Memento pattern."""
    editor = TextEditor()
    history = UndoRedoHistory()
    
    # Initial state
    history.save_state(editor.save())
    
    # User types
    editor.type_text("Hello")
    print(f"After typing 'Hello': {editor.get_state()}")
    history.save_state(editor.save())
    
    editor.type_text(" World")
    print(f"After typing ' World': {editor.get_state()}")
    history.save_state(editor.save())
    
    # Undo
    if history.can_undo():
        memento = history.undo()
        editor.restore(memento)
        history._redo_stack.append(memento)
        print(f"After undo: {editor.get_state()}")
    
    # Undo again
    if history.can_undo():
        memento = history.undo()
        editor.restore(memento)
        history._redo_stack.append(memento)
        print(f"After second undo: {editor.get_state()}")
    
    # Redo
    if history.can_redo():
        memento = history.redo()
        editor.restore(memento)
        history._undo_stack.append(memento)
        print(f"After redo: {editor.get_state()}")


if __name__ == "__main__":
    demo_memento()
```

## When to Use
- **Undo/redo functionality** in editors, spreadsheets, IDEs
- **Transaction rollback** in databases or state machines
- **Checkpoint systems** in games or simulations
- **Multiple independent snapshots** of mutable objects

## When NOT to Use
- Objects with enormous state (memory overhead). Consider storing only deltas instead.
- Immutable objects (no need—just keep references).
- Real-time systems where capturing state is expensive; profile first.

## Memory Considerations
- **Deque maxlen**: Limit undo/redo depth to prevent unbounded memory growth
- **Frozen dataclass**: Ensures safety but hashing/freezing has compute cost
- **Lazy snapshots**: For large objects, snapshot only changed fields (delta pattern)

## ELI10
Imagine you're playing with building blocks. Before you do something risky (like building a tall tower), you take a photo of what it looks like now. If your tower falls, you can look at the photo and rebuild it. Memento pattern = taking photos of your work so you can go back to old versions.

## Interview Tips
- Explain originator (object), caretaker (manager), memento (snapshot)
- Discuss memory trade-offs (vs. storing deltas or only latest state)
- Mention frozen dataclass prevents accidental mutation
- Compare to serialization: **Memento is fast, in-memory; serialization is durable, external**

---

# 8. Template Method

## Problem Statement
You have an algorithm with fixed high-level steps but variable implementations of those steps. Subclasses should implement specific steps without repeating the skeleton.

## Real-World Analogy
**Cooking a recipe.** The recipe structure is fixed: gather ingredients → prep → cook on heat → plate. But the exact ingredients, prep method, and cooking time vary by dish. The cookbook author defines the skeleton; each recipe fills in the details.

## Python Implementation

```python
from abc import ABC, abstractmethod
from typing import Any


class DataProcessor(ABC):
    """Template Method: defines algorithm skeleton."""
    
    def process(self, source: str) -> list[dict]:
        """
        Main algorithm—subclasses override extract/transform/load steps.
        Hook methods: before_extract, after_transform (optional customization).
        """
        self._log_start(source)
        
        raw = self._extract(source)
        self._log_extracted(len(raw))
        
        raw = self._before_transform(raw)  # Hook
        cleaned = self._transform(raw)
        cleaned = self._after_transform(cleaned)  # Hook
        
        self._load(cleaned)
        self._log_complete(len(cleaned))
        
        return cleaned
    
    @abstractmethod
    def _extract(self, source: str) -> list[dict]:
        """Subclass must implement: how to read data."""
        pass
    
    @abstractmethod
    def _transform(self, data: list[dict]) -> list[dict]:
        """Subclass must implement: how to clean data."""
        pass
    
    # Hooks: optional customization points
    def _before_transform(self, data: list[dict]) -> list[dict]:
        return data
    
    def _after_transform(self, data: list[dict]) -> list[dict]:
        return data
    
    def _load(self, data: list[dict]) -> None:
        """Optional override: base implementation just logs."""
        print(f"[DEFAULT] Loaded {len(data)} records")
    
    # Utility methods (not meant for override)
    def _log_start(self, source: str) -> None:
        print(f"[LOG] Starting process: {source}")
    
    def _log_extracted(self, count: int) -> None:
        print(f"[LOG] Extracted {count} items")
    
    def _log_complete(self, count: int) -> None:
        print(f"[LOG] Process complete: {count} items")


class CSVProcessor(DataProcessor):
    """Concrete implementation: CSV-specific extraction & transformation."""
    
    def _extract(self, source: str) -> list[dict]:
        # In real world: parse CSV file
        print(f"  → Parsing CSV: {source}")
        return [
            {"name": "alice", "age": "30"},
            {"name": "bob", "age": "25"},
        ]
    
    def _transform(self, data: list[dict]) -> list[dict]:
        """Uppercase names, convert age to int."""
        return [
            {
                "name": row["name"].upper(),
                "age": int(row["age"])
            }
            for row in data
        ]
    
    def _load(self, data: list[dict]) -> None:
        """Override to store in database."""
        print(f"  → Storing {len(data)} records in CSV database")


class JSONProcessor(DataProcessor):
    """Concrete implementation: JSON-specific extraction & transformation."""
    
    def _extract(self, source: str) -> list[dict]:
        print(f"  → Parsing JSON: {source}")
        return [
            {"name": "CHARLIE", "age": 35},
            {"name": "DIANA", "age": 28},
        ]
    
    def _transform(self, data: list[dict]) -> list[dict]:
        """Lowercase names, keep age as-is."""
        return [
            {
                "name": row["name"].lower(),
                "age": row["age"]
            }
            for row in data
        ]
    
    def _after_transform(self, data: list[dict]) -> list[dict]:
        """Hook: add processing timestamp."""
        import datetime
        for row in data:
            row["processed_at"] = datetime.datetime.now().isoformat()
        return data


class XMLProcessor(DataProcessor):
    """Concrete implementation: XML parsing."""
    
    def _extract(self, source: str) -> list[dict]:
        print(f"  → Parsing XML: {source}")
        return [{"name": "eve", "age": "40"}]
    
    def _transform(self, data: list[dict]) -> list[dict]:
        return [{k: str(v).title() for k, v in row.items()} for row in data]


# Full working example
def demo_template_method() -> None:
    """Show how different processors follow same algorithm skeleton."""
    processors = [
        CSVProcessor(),
        JSONProcessor(),
        XMLProcessor(),
    ]
    
    for processor in processors:
        print(f"\n{'='*50}")
        result = processor.process(f"data.{processor.__class__.__name__.lower()}")
        print(f"Result: {result}\n")


if __name__ == "__main__":
    demo_template_method()
```

## When to Use
- **ETL pipelines**: Extract, Transform, Load structure is fixed; data source varies
- **Test frameworks**: Setup, execute, teardown skeleton; test logic varies
- **Game engine loops**: Initialize, update, render order is fixed; implementations vary
- **Request processing**: Parse, validate, authenticate, execute skeleton is fixed

## When NOT to Use
- The algorithm has too many variable steps, making the template convoluted
- Steps are truly independent (use **Strategy** instead—it's simpler)
- Steps are rarely reused; inheritance is overkill

## Strategy vs. Template Method
| Aspect | Strategy | Template Method |
|--------|----------|-----------------|
| **Composition** | Injected at runtime | Subclass inherit |
| **Flexibility** | Change algorithms dynamically | Fixed at class definition |
| **When** | Multiple interchangeable behaviors | Fixed skeleton, variable steps |

## ELI10
It's like a recipe card. The author writes: "1. Prep ingredients 2. Cook 3. Plate." You fill in the blanks: "prep = cut vegetables, cook = boil 10 min, plate = put on blue dish." Different people make different dishes but follow the same steps.

## Interview Tips
- Explain the skeleton method vs. abstract steps
- Mention hook methods for optional customization
- Discuss why it's called "inversion of control"—the base class calls subclass methods
- Contrast with Strategy: Template Method = inheritance-based, Strategy = composition-based

---

# 9. Visitor

## Problem Statement
You need to perform operations on a complex object structure (AST, tree, graph) without modifying the object classes themselves. Adding each new operation would pollute the object classes.

## Real-World Analogy
**A visitor to a museum.** The paintings, sculptures, statues are fixed. But you can have different types of visitors: an art critic (writes reviews), a restorer (notes damage), a security guard (checks safety). The artwork doesn't change; the *visitor* behavior changes.

## Python Implementation: Modern (functools.singledispatch)

```python
from functools import singledispatch
from dataclasses import dataclass
from typing import Union


@dataclass
class Number:
    """Terminal node: represents a number."""
    value: float


@dataclass
class Add:
    """Binary operator: addition."""
    left: "Expr"
    right: "Expr"


@dataclass
class Multiply:
    """Binary operator: multiplication."""
    left: "Expr"
    right: "Expr"


@dataclass
class Subtract:
    """Binary operator: subtraction."""
    left: "Expr"
    right: "Expr"


# Union type for all expression types (Python 3.10+ style)
Expr = Union[Number, Add, Multiply, Subtract]


# Visitor 1: Evaluate the expression
@singledispatch
def evaluate(expr: Expr) -> float:
    """Base case: unknown type."""
    raise TypeError(f"Cannot evaluate {type(expr)}")


@evaluate.register(Number)
def _(expr: Number) -> float:
    return expr.value


@evaluate.register(Add)
def _(expr: Add) -> float:
    return evaluate(expr.left) + evaluate(expr.right)


@evaluate.register(Multiply)
def _(expr: Multiply) -> float:
    return evaluate(expr.left) * evaluate(expr.right)


@evaluate.register(Subtract)
def _(expr: Subtract) -> float:
    return evaluate(expr.left) - evaluate(expr.right)


# Visitor 2: Pretty-print the expression
@singledispatch
def to_string(expr: Expr) -> str:
    raise TypeError(f"Cannot stringify {type(expr)}")


@to_string.register(Number)
def _(expr: Number) -> str:
    return str(expr.value)


@to_string.register(Add)
def _(expr: Add) -> str:
    return f"({to_string(expr.left)} + {to_string(expr.right)})"


@to_string.register(Multiply)
def _(expr: Multiply) -> str:
    return f"({to_string(expr.left)} * {to_string(expr.right)})"


@to_string.register(Subtract)
def _(expr: Subtract) -> str:
    return f"({to_string(expr.left)} - {to_string(expr.right)})"


# Visitor 3: Complexity analysis
@singledispatch
def complexity(expr: Expr) -> int:
    """Count operations in expression tree."""
    raise TypeError(f"Cannot analyze {type(expr)}")


@complexity.register(Number)
def _(expr: Number) -> int:
    return 0  # Leaf node


@complexity.register(Add)
def _(expr: Add) -> int:
    return 1 + complexity(expr.left) + complexity(expr.right)


@complexity.register(Multiply)
def _(expr: Multiply) -> int:
    return 1 + complexity(expr.left) + complexity(expr.right)


@complexity.register(Subtract)
def _(expr: Subtract) -> int:
    return 1 + complexity(expr.left) + complexity(expr.right)


# Full working example
def demo_visitor() -> None:
    """Build AST and apply multiple visitors."""
    # (3 + 4) * (5 - 2)
    expr: Expr = Multiply(
        left=Add(left=Number(3), right=Number(4)),
        right=Subtract(left=Number(5), right=Number(2))
    )
    
    print(f"Expression: {to_string(expr)}")
    print(f"Evaluation: {evaluate(expr)}")
    print(f"Complexity: {complexity(expr)} operations")
    
    # (3 + 4) * (5 - 2) = 7 * 3 = 21
    # Complexity: 3 operations (1 add, 1 subtract, 1 multiply)


if __name__ == "__main__":
    demo_visitor()
```

## Classic Double-Dispatch Visitor (Traditional)

```python
from abc import ABC, abstractmethod


class Visitor(ABC):
    """Abstract visitor interface."""
    @abstractmethod
    def visit_number(self, expr: "Number") -> Any:
        pass
    
    @abstractmethod
    def visit_add(self, expr: "Add") -> Any:
        pass
    
    @abstractmethod
    def visit_multiply(self, expr: "Multiply") -> Any:
        pass


class Expr(ABC):
    """Abstract expression with accept method."""
    @abstractmethod
    def accept(self, visitor: Visitor) -> Any:
        pass


class Number(Expr):
    def __init__(self, value: float):
        self.value = value
    
    def accept(self, visitor: Visitor) -> Any:
        return visitor.visit_number(self)


class Add(Expr):
    def __init__(self, left: Expr, right: Expr):
        self.left = left
        self.right = right
    
    def accept(self, visitor: Visitor) -> Any:
        return visitor.visit_add(self)


class Multiply(Expr):
    def __init__(self, left: Expr, right: Expr):
        self.left = left
        self.right = right
    
    def accept(self, visitor: Visitor) -> Any:
        return visitor.visit_multiply(self)


class EvaluateVisitor(Visitor):
    def visit_number(self, expr: Number) -> float:
        return expr.value
    
    def visit_add(self, expr: Add) -> float:
        return expr.left.accept(self) + expr.right.accept(self)
    
    def visit_multiply(self, expr: Multiply) -> float:
        return expr.left.accept(self) * expr.right.accept(self)


class StringVisitor(Visitor):
    def visit_number(self, expr: Number) -> str:
        return str(expr.value)
    
    def visit_add(self, expr: Add) -> str:
        return f"({expr.left.accept(self)} + {expr.right.accept(self)})"
    
    def visit_multiply(self, expr: Multiply) -> str:
        return f"({expr.left.accept(self)} * {expr.right.accept(self)})"
```

## Comparison: singledispatch vs. Double Dispatch

| Aspect | `singledispatch` | Double Dispatch |
|--------|-----------------|-----------------|
| **Code** | Cleaner, modern Python | Verbose, explicit |
| **Extension** | Add `@func.register` | Subclass Visitor |
| **Readability** | High—one function per op | Medium—interfaces + classes |
| **Python idiom** | Yes—Pythonic | Yes—classic OOP |

## When to Use
- **AST interpretation**: Evaluate, print, analyze, transform syntax trees
- **Game entities**: Different visitors = AI, rendering, collision, serialization
- **Report generation**: Same object structure, different output formats
- **Compiler passes**: Parse once, multiple passes (type checking, optimization, code gen)

## When NOT to Use
- Few operations on stable object structure (just add methods)
- Object structure changes frequently (visitors become brittle)
- Simple cases; overhead not worth it (use if/elif instead)

## ELI10
Imagine a toy zoo with plastic animals. You can send different people to visit: a painter (paints each animal), a counter (counts all animals), a photographer (takes pictures). The animals don't change; the visitors do different things with them. Visitor pattern = send different visitors to do different jobs.

## Interview Tips
- Explain double dispatch: first dispatch on visitor, second dispatch on element type
- Mention Python's `singledispatch` is easier and more Pythonic than traditional pattern
- Discuss AST use case (compiler design interview gold)
- Note: this is "run-time polymorphism"—behavior varies based on object type at runtime

---

# 10. Iterator

## Problem Statement
Clients need sequential access to elements in a collection without knowing the underlying data structure (list, tree, linked list, etc.). Hide complexity; provide uniform interface.

## Real-World Analogy
**TV remote with next/previous buttons.** You don't need to know how episodes are stored on the server. Press "next," channel switches. Press "back," it goes back. The iterator abstracts the storage.

## Python Implementation

```python
from typing import Iterator, Iterable, Generic, TypeVar, Optional
from dataclasses import dataclass


T = TypeVar("T")


class LinkedListNode(Generic[T]):
    """Single node in a linked list."""
    def __init__(self, value: T, next_node: Optional["LinkedListNode[T]"] = None):
        self.value: T = value
        self.next: Optional[LinkedListNode[T]] = next_node


class LinkedList(Iterable[T]):
    """Singly linked list with iterator support."""
    
    def __init__(self):
        self._head: Optional[LinkedListNode[T]] = None
    
    def append(self, value: T) -> None:
        """Add element to end."""
        if not self._head:
            self._head = LinkedListNode(value)
        else:
            current = self._head
            while current.next:
                current = current.next
            current.next = LinkedListNode(value)
    
    def __iter__(self) -> Iterator[T]:
        """Return iterator—no state stored in list itself."""
        current = self._head
        while current:
            yield current.value
            current = current.next
    
    def __len__(self) -> int:
        count = 0
        for _ in self:
            count += 1
        return count
    
    def __repr__(self) -> str:
        return f"LinkedList({list(self)})"


class ReverseIterator(Iterator[T]):
    """Custom iterator: traverse list in reverse (requires indexing)."""
    
    def __init__(self, items: list[T]):
        self._items = items
        self._index = len(items)
    
    def __iter__(self) -> "ReverseIterator[T]":
        return self
    
    def __next__(self) -> T:
        if self._index == 0:
            raise StopIteration
        self._index -= 1
        return self._items[self._index]


class PaginatedResults(Iterable[dict]):
    """Lazy-load results from API page-by-page."""
    
    def __init__(self, fetch_page_func, page_size: int = 10):
        self._fetch_page = fetch_page_func
        self._page_size = page_size
    
    def __iter__(self) -> Iterator[dict]:
        """Yield items one by one, fetching pages as needed."""
        page = 0
        while True:
            results = self._fetch_page(page, self._page_size)
            if not results:
                break
            yield from results
            page += 1


# Full working example
def demo_iterator() -> None:
    """Show various iterator patterns."""
    
    # Example 1: Linked list iterator
    print("=== Linked List ===")
    ll: LinkedList[str] = LinkedList()
    for word in ["alice", "bob", "charlie"]:
        ll.append(word)
    
    print(f"List: {ll}")
    print(f"Iterate: {', '.join(ll)}")
    
    # Example 2: Reverse iterator
    print("\n=== Reverse Iteration ===")
    items = ["one", "two", "three"]
    reverse_iter = ReverseIterator(items)
    print(f"Reverse: {', '.join(reverse_iter)}")
    
    # Example 3: Paginated API results
    print("\n=== Paginated Results ===")
    
    def fake_api_fetch(page: int, page_size: int) -> list[dict]:
        """Simulate API that returns 3 items per page."""
        start = page * page_size
        all_items = [{"id": i, "name": f"Item {i}"} for i in range(7)]
        return all_items[start:start + page_size]
    
    paginated = PaginatedResults(fake_api_fetch, page_size=3)
    print(f"Paginated items: {len(list(paginated))} total")
    
    for i, item in enumerate(paginated, 1):
        print(f"  {i}. {item}")


if __name__ == "__main__":
    demo_iterator()
```

## When to Use
- **Collection traversal**: Hide linked list vs. array vs. tree complexity
- **Lazy evaluation**: Disk/network I/O; fetch only when needed (generators)
- **Custom ordering**: Reverse, filtered, sorted views without copying data
- **Stateful traversal**: Track position; multiple iterators on same collection

## When NOT to Use
- Simple list/array; just use Python's built-in iteration
- Real-time modifications; concurrent changes break iteration state

## Why Python Makes This Trivial
Python generators (`yield`) eliminate boilerplate. Compare:
- **Manual**: `__iter__`, `__next__`, `StopIteration`
- **Generator**: just `yield` in `__iter__`, Python handles the rest

```python
# Manual (verbose)
def __iter__(self):
    return iter(self._items)

# Generator (Pythonic)
def __iter__(self):
    for item in self._items:
        yield item
```

## ELI10
It's like a book chapter iterator. You read page by page without knowing how many pages total or where they're stored. Each time you call "next page," you get the next one. The book handles the complexity; you just read.

## Interview Tips
- Mention lazy evaluation / generators for memory efficiency
- Discuss `__iter__` + `__next__` protocol
- Note that Python's `yield` is syntactic sugar for iterator pattern
- Contrast with traditional stateful iterator (explicit state tracking)

---

# 11. Interpreter

## Problem Statement
You need to evaluate simple domain-specific language (DSL) expressions. Rather than hand-rolling a parser, encapsulate grammar rules as classes.

## Real-World Analogy
**Evaluating a boolean filter expression.** Rule: "is_admin AND (age > 18 OR has_special_permission)". Parse this into a tree, then evaluate against a user object.

## Python Implementation

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Any


class Expression(ABC):
    """Abstract expression node."""
    
    @abstractmethod
    def interpret(self, context: dict[str, Any]) -> bool:
        """Evaluate expression in given context."""
        pass


@dataclass
class Variable(Expression):
    """Terminal: a named variable."""
    name: str
    
    def interpret(self, context: dict[str, Any]) -> bool:
        value = context.get(self.name, False)
        return bool(value)


@dataclass
class Literal(Expression):
    """Terminal: a boolean constant."""
    value: bool
    
    def interpret(self, context: dict[str, Any]) -> bool:
        return self.value


@dataclass
class And(Expression):
    """Binary operator: AND."""
    left: Expression
    right: Expression
    
    def interpret(self, context: dict[str, Any]) -> bool:
        return self.left.interpret(context) and self.right.interpret(context)


@dataclass
class Or(Expression):
    """Binary operator: OR."""
    left: Expression
    right: Expression
    
    def interpret(self, context: dict[str, Any]) -> bool:
        return self.left.interpret(context) or self.right.interpret(context)


@dataclass
class Not(Expression):
    """Unary operator: NOT."""
    expr: Expression
    
    def interpret(self, context: dict[str, Any]) -> bool:
        return not self.expr.interpret(context)


@dataclass
class GreaterThan(Expression):
    """Binary comparison: >."""
    left_var: str
    right_val: Any
    
    def interpret(self, context: dict[str, Any]) -> bool:
        left = context.get(self.left_var)
        return left > self.right_val if left is not None else False


@dataclass
class LessThan(Expression):
    """Binary comparison: <."""
    left_var: str
    right_val: Any
    
    def interpret(self, context: dict[str, Any]) -> bool:
        left = context.get(self.left_var)
        return left < self.right_val if left is not None else False


@dataclass
class Equals(Expression):
    """Binary comparison: ==."""
    left_var: str
    right_val: Any
    
    def interpret(self, context: dict[str, Any]) -> bool:
        left = context.get(self.left_var)
        return left == self.right_val


# Full working example
def demo_interpreter() -> None:
    """Build and evaluate boolean expressions."""
    
    # Rule: is_admin AND (age > 18 OR has_vip)
    rule = And(
        left=Variable("is_admin"),
        right=Or(
            left=GreaterThan("age", 18),
            right=Variable("has_vip")
        )
    )
    
    # Test cases
    test_cases = [
        {"is_admin": True, "age": 30, "has_vip": False},  # Passes: admin + age > 18
        {"is_admin": False, "age": 25, "has_vip": True},  # Passes: has VIP
        {"is_admin": False, "age": 16, "has_vip": False},  # Fails: not admin, age < 18, no VIP
        {"is_admin": True, "age": 10, "has_vip": False},  # Passes: admin (age irrelevant)
    ]
    
    for i, context in enumerate(test_cases, 1):
        result = rule.interpret(context)
        print(f"Test {i}: {context} → {result}")
    
    print("\n--- Complex Rule with NOT ---")
    # Rule: NOT(is_banned) AND (is_member OR is_admin)
    complex_rule = And(
        left=Not(Variable("is_banned")),
        right=Or(
            left=Variable("is_member"),
            right=Variable("is_admin")
        )
    )
    
    contexts = [
        {"is_banned": False, "is_member": True, "is_admin": False},  # Passes
        {"is_banned": True, "is_member": True, "is_admin": False},   # Fails: banned
        {"is_banned": False, "is_member": False, "is_admin": True},  # Passes
    ]
    
    for i, ctx in enumerate(contexts, 1):
        result = complex_rule.interpret(ctx)
        print(f"Context {i}: {ctx} → {result}")


if __name__ == "__main__":
    demo_interpreter()
```

## When to Use
- **Filter/rule DSLs**: "Show me records where status=active AND (priority>5 OR is_starred)"
- **Simple expressions**: Boolean logic, arithmetic, comparisons
- **Plugin systems**: Users write configuration files; interpret at runtime
- **Query builders**: GraphQL, SQL WHERE clauses, search filters

## When NOT to Use
- **Complex grammars** (full programming languages): Use proper parser generators (ply, lark)
- **Performance-critical**: Interpreter is slow; compile to bytecode instead
- **One-off evaluation**: Just use `eval()` or lambda (but security risk—avoid)

## Regex & Parser Generators vs. Interpreter

| Approach | Use Case |
|----------|----------|
| **Interpreter** | Simple expressions; grammar fits in classes |
| **Regex** | String matching; not expression tree evaluation |
| **Parser (ply/lark)** | Complex grammar; full language (Python, SQL) |

## ELI10
It's like a translator. Someone writes "IF (is_tall) AND (likes_basketball) THEN give ball". The translator (interpreter) breaks it into pieces: check is_tall, check likes_basketball, combine with AND. Then looks at a person and says "yes" or "no."

## Interview Tips
- Discuss grammar representation (AST, tree of objects)
- Mention context as the "environment" for variable lookup
- Compare interpreter vs. parser: **Interpreter evaluates; parser builds AST**
- Note: this scales to simple DSLs; real languages need parser generators
- Discuss visitor pattern as complementary: Visitor *operates* on AST; Interpreter *evaluates* AST

---

## Section 4.3 — Summary: Behavioral Patterns

### All 11 Behavioral Patterns Reference Table

| Pattern | Intent | Key Idea | Python Idiom |
|---------|--------|----------|--------------|
| **Observer** | Notify multiple objects of state change | Pub/sub, event listeners | `@property`, callbacks |
| **Strategy** | Encapsulate interchangeable algorithms | Swap implementations | Function objects, lambdas |
| **State** | Alter behavior when internal state changes | State machines | Dataclass state + dispatch |
| **Command** | Encapsulate requests as objects | Undo/redo, queuing | Callable classes, `__call__` |
| **Chain of Responsibility** | Pass request along chain of handlers | Middleware, routing | Linked list of handlers |
| **Mediator** | Decouple components via central hub | Event bus, router | Event dispatcher |
| **Memento** | Capture & restore object state | Snapshots, save/load | Frozen dataclass, deque |
| **Template Method** | Define algorithm skeleton, let subclasses fill steps | Fixed structure, variable steps | ABC + `@abstractmethod` |
| **Visitor** | Perform operations without modifying objects | AST traversal, multiple operations | `singledispatch`, double dispatch |
| **Iterator** | Sequential access to collection elements | Lazy evaluation, pagination | `__iter__`, `yield` |
| **Interpreter** | Evaluate simple domain-specific language | Expression trees, rules | ABC hierarchy, tree eval |

---

### ELI10 Summary

**Behavioral patterns answer: "How do objects interact and delegate responsibility?"**

1. **Observer**: "Multiple friends subscribe to your news channel."
2. **Strategy**: "Choose different ways to travel (car, bus, bike) before starting."
3. **State**: "Traffic light changes behavior based on color (red=stop, green=go)."
4. **Command**: "Save actions as objects so you can undo/redo them."
5. **Chain of Responsibility**: "Ask your friend; if they don't know, they ask their friend."
6. **Mediator**: "Airport control tower talks to all planes instead of planes talking to each other."
7. **Memento**: "Take a photo before risky action; restore from photo if it fails."
8. **Template Method**: "Recipe skeleton fixed; each recipe fills in the blanks."
9. **Visitor**: "Different visitors do different things with same museum (paintings don't change)."
10. **Iterator**: "Press 'next' on remote; don't care how episodes are stored."
11. **Interpreter**: "Evaluate filter rules: 'is_admin AND age > 18'."

---

### Interview Perspective

#### What interviewer is testing:
1. **Responsibility distribution**: Which object should own which behavior?
2. **Decoupling**: How to reduce coupling between classes?
3. **Real-world mapping**: Can you explain patterns with concrete examples?
4. **Trade-offs**: When to use inheritance vs. composition?

#### Strong answerer traits:
- Explains pattern in 1–2 sentences before code
- Provides real-world analogy (Observer = pub/sub, State = traffic light)
- Shows when NOT to use (avoids over-engineering)
- Discusses trade-offs (performance, memory, complexity)
- Uses Python idioms (`yield`, `dataclass`, `@abstractmethod`, `singledispatch`)

#### Red flags:
- "I'll use inheritance for everything" (State, Strategy need composition)
- Forgets about Python's generators (Iterator should mention `yield`)
- Can't name 1–2 real-world patterns ("I've never seen this in real code")
- Over-complicated examples (keep them under 20 lines)

---

### Common Mistakes

1. **Observer vs. Mediator**: Observer is broadcast; Mediator is hub-and-spoke routing
2. **State vs. Strategy**: State *changes behavior based on internal state*; Strategy is *injected and stable*
3. **Command vs. Strategy**: Command encapsulates *requests*; Strategy encapsulates *algorithms*
4. **Template Method vs. Strategy**: Template Method uses *inheritance*; Strategy uses *composition*
5. **Visitor vs. double dispatch**: Visitor is *explicit operation registry*; double dispatch is implicit *method binding*
6. **Iterator vs. Iterable**: Iterator *has state*; Iterable *creates iterators* (don't confuse roles)
7. **Interpreter vs. Strategy**: Interpreter *evaluates AST*; Strategy *swaps algorithms*

---

### Mental Models

#### "Responsibility Assignment" Flow
```
Do I need to notify multiple objects?  → Observer
Do I need to swap algorithms?          → Strategy
Does behavior depend on internal state? → State
Do I need to undo/redo?                → Command
Do I need to decouple communicators?   → Chain of Responsibility or Mediator
Do I need to restore state?            → Memento
Do I need a fixed algorithm skeleton?  → Template Method
Do I need multiple operations on objects? → Visitor
Do I need sequential access?           → Iterator
Do I need to evaluate expressions?     → Interpreter
```

#### "Grain Size" View
- **Coarse**: Observer (broadcast), Mediator (hub routing), Template Method (algorithm skeleton)
- **Medium**: State, Strategy, Command, Chain of Responsibility
- **Fine**: Memento (snapshots), Visitor (tree traversal), Iterator (element access), Interpreter (expression eval)

---

### Revision Checklist: Behavioral Patterns

- [ ] **Observer**: Can explain pub/sub analogy; knows when to use weak references
- [ ] **Strategy**: Can show composition over inheritance; explains runtime swapping
- [ ] **State**: Can map to state machine; knows State ≠ Strategy
- [ ] **Command**: Implements `__call__`; understands undo/redo stacks
- [ ] **Chain of Responsibility**: Handles request → pass pattern; knows middleware apps
- [ ] **Mediator**: Explains centralized communication; knows when it becomes bottleneck
- [ ] **Memento**: Frozen dataclass for immutability; discusses memory limits
- [ ] **Template Method**: ABC + `@abstractmethod`; explains "inversion of control"
- [ ] **Visitor**: Can code `singledispatch` version *and* classical double dispatch
- [ ] **Iterator**: Knows `__iter__` + `yield`; explains lazy evaluation advantage
- [ ] **Interpreter**: Builds expression tree; evaluates via recursive `interpret(context)`
- [ ] **Distinguishes**: Observer vs. Mediator, State vs. Strategy, Template Method vs. Strategy
- [ ] **Real-world**: Has 2–3 concrete examples per pattern from personal projects
- [ ] **Pythonic idioms**: Uses dataclass, ABC, `@abstractmethod`, `singledispatch`, generators
- [ ] **Trade-offs**: Can list pros/cons (memory, performance, coupling, complexity)

---

### Quick Comparison Matrix

| Pattern | Inheritance? | Composition? | Runtime Swappable? | Stateful? |
|---------|:---:|:---:|:---:|:---:|
| Observer | No | Yes | Yes | Yes (subscribers) |
| Strategy | No | Yes | Yes | No |
| State | Yes | Yes | Yes | Yes (internal) |
| Command | No | Yes | Yes | Yes (request) |
| Chain of Responsibility | No | Yes | Yes | Yes (position) |
| Mediator | No | Yes | No | Yes (state) |
| Memento | No | Yes | No | Yes (snapshots) |
| Template Method | Yes | No | No | No |
| Visitor | No | Yes | No | Yes (context) |
| Iterator | No | Yes | No | Yes (position) |
| Interpreter | No | Yes | No | Yes (context) |

---

← [Structural Patterns](02-structural.md) | [Next: Concurrency Patterns →](04-concurrency.md)