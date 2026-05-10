← [Patterns Overview](00-overview.md) | [Next: Structural Patterns →](02-structural.md)

# Section 4.1 — Creational Design Patterns

Creational patterns solve **"How do we create complex objects without getting tangled up in the details of their construction?"**

The naive approach: just call constructors everywhere. The problem: constructors become rigid, interdependent, hard to test, and your code screams "I don't know how to initialize this thing cleanly."

Creational patterns are about **decoupling the creation logic from the use logic**. You're answering: *Where* do objects come from? *When* do they get created? *Who* decides which type to create?

---

## 1. Singleton

### The Problem

Some objects **must exist in exactly one instance**. A database connection pool, a configuration manager, a logger.

**Naive approach:**
```python
class Database:
    def __init__(self, host: str):
        self.host = host
        self.connection = self._connect()
    
    def _connect(self):
        return f"Connected to {self.host}"

# In main.py
db1 = Database("localhost")

# In another module
db2 = Database("localhost")  # Oops. Now we have TWO separate databases.
                            # Memory leak. Double connections. Inconsistent state.
```

This breaks because anyone can create as many instances as they want. You lose the guarantee of "one source of truth."

### Real-World Analogy

A country has **one national bank**. You don't create a new national bank every time you need to check your balance. There's a single, globally known institution. Everyone goes to that one place. It's a singleton in the real world.

### Intuition-First Explanation

You need to make it **impossible** to create multiple instances. The pattern evolves:

1. **Bad:** Global variable (everyone can overwrite it)
2. **Better:** Hide the constructor, provide a controlled entry point
3. **Best:** Make sure that entry point always returns the same object

```python
# Step 1: Hide constructor (Python doesn't enforce private, but we signal intent)
class Database:
    _instance: 'Database | None' = None
    
    def __init__(self, host: str):
        self.host = host
    
    @classmethod
    def get_instance(cls, host: str = "localhost") -> 'Database':
        if cls._instance is None:
            cls._instance = cls(host)
        return cls._instance

# Now usage:
db1 = Database.get_instance()
db2 = Database.get_instance()
print(db1 is db2)  # True. Same object. Problem solved.
```

But wait—**thread safety**. What if two threads call `get_instance()` at the exact same time, both see `_instance is None`, and both create an object?

### Structure

```
┌─────────────────────────────────────────┐
│         Singleton Class                 │
├─────────────────────────────────────────┤
│ - _instance: Singleton | None (private) │
│                                         │
│ + get_instance() -> Singleton           │
│   (controls creation, returns same obj) │
└─────────────────────────────────────────┘
         │
         │ manages (single)
         ↓
    Singleton Object
    (only one exists)
```

### Python Implementation (FULL, WORKING CODE)

**Approach 1: Module-level Singleton (Pythonic & Recommended)**
```python
# database.py
from typing import Optional

class _DatabaseImpl:
    """Internal implementation. Not instantiated directly."""
    def __init__(self, host: str) -> None:
        self.host = host
        self.is_connected: bool = False
    
    def connect(self) -> None:
        print(f"Connecting to {self.host}...")
        self.is_connected = True
    
    def query(self, sql: str) -> str:
        if not self.is_connected:
            raise RuntimeError("Not connected")
        return f"Result of: {sql}"

# The singleton instance—created once when module loads
db: _DatabaseImpl = _DatabaseImpl("localhost")
db.connect()

# Users import the singleton, not the class
# Usage:
# from database import db
# db.query("SELECT * FROM users")
```

**Why this works:** Python modules are singletons themselves. When you `import database`, the module code runs once. `db` is created once and lives for the program's lifetime. No class trickery needed.

---

**Approach 2: `__new__` Singleton (explicit, with thread-safety)**
```python
from threading import Lock
from typing import Optional

class Database:
    _instance: Optional['Database'] = None
    _lock: Lock = Lock()
    
    def __new__(cls, host: str = "localhost") -> 'Database':
        # Double-checked locking pattern
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:  # Check again inside lock
                    instance = super().__new__(cls)
                    cls._instance = instance
        return cls._instance
    
    def __init__(self, host: str = "localhost") -> None:
        # __init__ is called every time, but we guard initialization
        if not hasattr(self, '_initialized'):
            self.host = host
            self.is_connected: bool = False
            self._initialized = True
    
    def connect(self) -> None:
        print(f"Connecting to {self.host}...")
        self.is_connected = True
    
    def query(self, sql: str) -> str:
        if not self.is_connected:
            raise RuntimeError("Not connected")
        return f"Result of: {sql}"

# Usage:
db1 = Database("localhost")
db2 = Database("localhost")
print(db1 is db2)  # True
```

**Thread-safe?** The lock ensures only one thread can create the instance. The second check (inside the lock) prevents race conditions.

---

**Approach 3: Metaclass Singleton (advanced, rarely needed)**
```python
from threading import Lock
from typing import Optional

class SingletonMeta(type):
    """Metaclass that makes any class a singleton."""
    _instances: dict[type, object] = {}
    _lock: Lock = Lock()
    
    def __call__(cls, *args, **kwargs) -> object:
        if cls not in cls._instances:
            with cls._lock:
                if cls not in cls._instances:
                    instance = super().__call__(*args, **kwargs)
                    cls._instances[cls] = instance
        return cls._instances[cls]

class Database(metaclass=SingletonMeta):
    def __init__(self, host: str = "localhost") -> None:
        if not hasattr(self, '_initialized'):
            self.host = host
            self._initialized = True
    
    def query(self, sql: str) -> str:
        return f"Result of: {sql}"

# Usage:
db1 = Database("localhost")
db2 = Database("anywhere-else")  # Ignored; db2 is still the first instance
print(db1 is db2)  # True
```

---

### Pythonic Alternatives

**Use module-level instances 99% of the time.** It's simpler, clearer, and matches Python idiom:

```python
# config.py
import os

class Config:
    debug: bool = os.getenv("DEBUG") == "true"
    database_url: str = os.getenv("DATABASE_URL", "localhost")

# other_module.py
from config import Config
print(Config.debug)  # Direct access, no .get_instance() noise
```

**For dependency injection (testability):**
```python
from dataclasses import dataclass
from typing import Protocol

class DatabaseProtocol(Protocol):
    def query(self, sql: str) -> str: ...

@dataclass
class Application:
    db: DatabaseProtocol  # Injected. Easy to mock in tests.
    
    def run(self) -> None:
        result = self.db.query("SELECT * FROM users")
        print(result)

# In tests:
class MockDatabase:
    def query(self, sql: str) -> str:
        return "mocked result"

app = Application(db=MockDatabase())
```

### Tradeoffs & Anti-Patterns

**When to use Singleton:**
- Global state that MUST be shared (connection pool, logger, config)
- You need lazy initialization (create on first access)
- Thread-safety is critical

**When NOT to use (it's an anti-pattern if):**
- You're using Singleton just to avoid passing parameters (use dependency injection instead)
- Business logic depends on Singleton state (hard to test, couples code tightly)
- You have multiple instances would make sense in different contexts (Singleton prevents that)

**Thread-safety gotchas:**
```python
# WRONG: Not thread-safe on first call
class BadSingleton:
    _instance = None
    
    @classmethod
    def get_instance(cls):
        if cls._instance is None:
            cls._instance = cls()  # Race condition here!
        return cls._instance

# RIGHT: Use locks
class GoodSingleton:
    _instance = None
    _lock = Lock()
    
    @classmethod
    def get_instance(cls):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = cls()
        return cls._instance
```

**Memory profiling:**
- Singleton lives for the program's lifetime. Be sure you actually want that.
- In Python, the GIL means some thread-safety concerns are lessened (but not eliminated).

### Similar Patterns & Differentiation

- **Singleton vs. Factory Method:** Factory creates objects; Singleton ensures one object exists.
- **Singleton vs. Static Class:** Singleton is an object with state. Static class is just functions (no state).
- **Singleton vs. Module-level variable:** Functionally identical in Python. Module-level is simpler.

### ELI10 / Interview Recognition / How to Derive

**"Explain Singleton in simple terms:"**
> "Imagine a pizza restaurant that has only one cash register. Everyone must use that same register. You can't create new registers. That's a singleton—one object, used everywhere, guaranteed to be the same."

**Interview question:** *"How would you make a database connection pool a singleton? What about thread-safety?"*

**Answer strategy:**
1. Start with the problem: "Multiple instances = multiple connection pools = memory leak."
2. Propose module-level singleton: "In Python, that's the simplest."
3. Discuss thread-safety if pressed: "Use double-checked locking to avoid race conditions."
4. Mention alternatives: "Or use dependency injection to pass the pool where needed."

**How to derive from first principles:**
- Question: "What if I call `Database()` twice? I get two instances."
- Solution: "Hide the constructor, mediate through a factory method."
- Check: "Is it the same object every time?" (Yes = Singleton.)

---

## 2. Factory Method

### The Problem

You have a family of related constructors, and **you don't want the client to know which specific subclass to instantiate**.

**Naive approach:**
```python
class PaymentProcessor:
    def process(self, amount: float, method: str) -> str:
        if method == "credit_card":
            processor = CreditCardProcessor()
        elif method == "paypal":
            processor = PayPalProcessor()
        elif method == "crypto":
            processor = CryptoProcessor()
        else:
            raise ValueError(f"Unknown method: {method}")
        
        return processor.pay(amount)

# Problem: Every place that needs to choose a payment method must have this if/elif chain.
# Add a new payment method? Update every file that creates processors.
# Testing? Painful. You can't mock the decision logic.
```

### Real-World Analogy

A `CarFactory` doesn't ask you to decide "should I instantiate a `ToyotaCorolla` or `HondaCivic`?" You tell the factory: "I need a sedan." The factory decides which subclass to create based on criteria you don't need to think about.

### Intuition-First Explanation

Factory Method evolves from the problem:

1. **Bad:** Hard-coded `if/elif` chains or `type()` checks
2. **Better:** Delegate the "which class to create" decision to a method
3. **Best:** Subclasses override the factory method to create their own variants

```python
# Step 1: Move construction into a method
class PaymentProcessor:
    def process(self, amount: float) -> str:
        processor = self._create_processor()  # Delegate creation
        return processor.pay(amount)
    
    def _create_processor(self):
        raise NotImplementedError("Subclasses must implement")

# Step 2: Subclasses decide what to create
class CreditCardPaymentProcessor(PaymentProcessor):
    def _create_processor(self):
        return CreditCardProcessor()

class PayPalPaymentProcessor(PaymentProcessor):
    def _create_processor(self):
        return PayPalProcessor()

# Now client code:
processor = CreditCardPaymentProcessor()
result = processor.process(99.99)  # Creates CreditCardProcessor internally
```

But in Python, we usually use a simpler approach: **`@classmethod` factories and registration**.

### Structure

```
┌──────────────────────────────┐
│    Creator (Abstract)        │
├──────────────────────────────┤
│ + create_product()           │
│ + business_logic()           │
└──────────────────────────────┘
         △                    △
         │                    │
         │                    │
    (uses product)     (creates product)
         │                    │
         │                    │
┌───────────────────┐  ┌──────────────────┐
│ ConcreteCreator   │  │ Product          │
├───────────────────┤  ├──────────────────┤
│ + create_product()│  │ + operation()    │
└───────────────────┘  └──────────────────┘
                              △
                              │
                    ┌─────────┴──────────┐
                    │                    │
            ┌───────────────────┐  ┌──────────────┐
            │ ConcreteProductA  │  │ ConcreteB    │
            └───────────────────┘  └──────────────┘
```

### Python Implementation (FULL, WORKING CODE)

**Approach 1: `@classmethod` Factory (Simple & Pythonic)**
```python
from abc import ABC, abstractmethod

class PaymentMethod(ABC):
    """Product—abstract interface."""
    @abstractmethod
    def pay(self, amount: float) -> str:
        pass

class CreditCardPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via credit card"

class PayPalPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via PayPal"

class CryptoPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via crypto"

class PaymentProcessor:
    """Creator—contains factory method."""
    
    def __init__(self, method: PaymentMethod) -> None:
        self.method = method
    
    def process(self, amount: float) -> str:
        return self.method.pay(amount)
    
    @classmethod
    def create_for_method(cls, method_name: str) -> 'PaymentProcessor':
        """Factory method: determines which PaymentMethod to instantiate."""
        if method_name == "credit_card":
            return cls(CreditCardPayment())
        elif method_name == "paypal":
            return cls(PayPalPayment())
        elif method_name == "crypto":
            return cls(CryptoPayment())
        else:
            raise ValueError(f"Unknown method: {method_name}")

# Usage:
processor = PaymentProcessor.create_for_method("paypal")
print(processor.process(99.99))  # "Paid $99.99 via PayPal"
```

---

**Approach 2: Registry-Based Factory (Extensible)**
```python
from abc import ABC, abstractmethod
from typing import Type, Dict

class PaymentMethod(ABC):
    @abstractmethod
    def pay(self, amount: float) -> str:
        pass

class CreditCardPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via credit card"

class PayPalPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via PayPal"

class CryptoPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via crypto"

class PaymentMethodFactory:
    """Factory with registry: methods can register themselves."""
    _registry: Dict[str, Type[PaymentMethod]] = {}
    
    @classmethod
    def register(cls, name: str, payment_class: Type[PaymentMethod]) -> None:
        """Register a payment method."""
        cls._registry[name] = payment_class
    
    @classmethod
    def create(cls, method_name: str) -> PaymentMethod:
        """Factory method: creates registered payment method."""
        if method_name not in cls._registry:
            raise ValueError(f"Unknown method: {method_name}")
        return cls._registry[method_name]()

# Registration (can happen anywhere in the codebase)
PaymentMethodFactory.register("credit_card", CreditCardPayment)
PaymentMethodFactory.register("paypal", PayPalPayment)
PaymentMethodFactory.register("crypto", CryptoPayment)

# Later, a plugin adds a new payment method:
class ApplePayPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via Apple Pay"

PaymentMethodFactory.register("applepay", ApplePayPayment)

# Usage:
payment = PaymentMethodFactory.create("applepay")
print(payment.pay(50.0))  # "Paid $50.00 via Apple Pay"
```

**Why this rocks:** New payment methods don't require modifying the factory. They self-register. Perfect for plugins.

---

**Approach 3: Decorator-Based Registration (Most Pythonic)**
```python
from abc import ABC, abstractmethod
from typing import Type, Dict, TypeVar

T = TypeVar('T', bound='PaymentMethod')

# Global registry
PAYMENT_METHODS: Dict[str, Type['PaymentMethod']] = {}

class PaymentMethod(ABC):
    @abstractmethod
    def pay(self, amount: float) -> str:
        pass

def register_payment_method(name: str):
    """Decorator to register a payment method."""
    def decorator(cls: Type[T]) -> Type[T]:
        PAYMENT_METHODS[name] = cls
        return cls
    return decorator

@register_payment_method("credit_card")
class CreditCardPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via credit card"

@register_payment_method("paypal")
class PayPalPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via PayPal"

@register_payment_method("crypto")
class CryptoPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via crypto"

class PaymentProcessor:
    @staticmethod
    def create(method_name: str) -> PaymentMethod:
        if method_name not in PAYMENT_METHODS:
            raise ValueError(f"Unknown method: {method_name}")
        return PAYMENT_METHODS[method_name]()

# Usage:
processor = PaymentProcessor.create("paypal")
print(processor.create("crypto").pay(100.0))  # "Paid $100.00 via crypto"
```

Beautiful. Clear. Extensible.

---

### Pythonic Alternatives

**1. Use `__init_subclass__` for automatic registration:**
```python
from abc import ABC, abstractmethod
from typing import Dict, Type

class PaymentMethod(ABC):
    registry: Dict[str, Type['PaymentMethod']] = {}
    
    def __init_subclass__(cls, method_name: str | None = None, **kwargs):
        super().__init_subclass__(**kwargs)
        if method_name:
            cls.registry[method_name] = cls
    
    @abstractmethod
    def pay(self, amount: float) -> str:
        pass

class CreditCardPayment(PaymentMethod, method_name="credit_card"):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via credit card"

class PayPalPayment(PaymentMethod, method_name="paypal"):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via PayPal"

# Usage:
PaymentMethod.registry["credit_card"]().pay(50.0)
```

**2. Type hints + Literal for exhaustive checking:**
```python
from typing import Literal, Union
from abc import ABC, abstractmethod

class PaymentMethod(ABC):
    @abstractmethod
    def pay(self, amount: float) -> str:
        pass

PaymentMethodType = Literal["credit_card", "paypal", "crypto"]

def create_payment_method(method: PaymentMethodType) -> PaymentMethod:
    match method:
        case "credit_card":
            return CreditCardPayment()
        case "paypal":
            return PayPalPayment()
        case "crypto":
            return CryptoPayment()
        case _:
            raise ValueError(f"Unknown method: {method}")
```

Using `match` (Python 3.10+) is cleaner than `if/elif`.

### Tradeoffs & Anti-Patterns

**When to use Factory Method:**
- You have a family of related classes, and the client shouldn't care which
- You want to defer instantiation to subclasses
- You need to add new types without modifying existing code (open/closed principle)
- You're building a plugin system

**When NOT to use:**
- You have only one product type (overkill)
- The construction logic is trivial (`@classmethod` creates the object in one line)
- Tests don't require mocking the construction decision

**Common mistakes:**
```python
# WRONG: Factory method that returns different types
class PaymentFactory:
    @staticmethod
    def create(method: str):
        if method == "card":
            return CreditCardPayment()  # Returns CreditCardPayment
        else:
            return {"status": "failed"}  # Returns dict?!
        # Inconsistent return types. Caller can't predict what they get.

# RIGHT: All return the same interface
class PaymentFactory:
    @staticmethod
    def create(method: str) -> PaymentMethod:
        if method == "card":
            return CreditCardPayment()
        else:
            raise ValueError(f"Unknown method: {method}")
        # Type hint ensures return type. Caller knows what to expect.
```

### Similar Patterns & Differentiation

- **Factory Method vs. Abstract Factory:** Factory Method creates one product; Abstract Factory creates families of related products.
- **Factory Method vs. Builder:** Factory Method creates the object in one step; Builder constructs it step-by-step.
- **Factory Method vs. Simple constructor:** If you can just call `Foo()`, don't use Factory Method.

### ELI10 / Interview Recognition / How to Derive

**"What is Factory Method?"**
> "Imagine a restaurant menu. Instead of asking for 'a chicken sandwich with wheat bread and mustard, or a turkey sandwich with rye bread and mayo,' you just say 'I want the Lunch Special.' The restaurant (the factory) decides what to prepare. You don't know the details."

**Interview question:** *"How would you extend the payment system to add new payment methods without modifying existing code?"*

**Answer strategy:**
1. Problem: "Hard-coded `if/elif` means every new payment type requires code changes."
2. Solution: "Use a registry or decorator-based factory. New payment methods self-register."
3. Code: Show the decorator approach (most Pythonic).
4. Benefit: "Open/closed principle—open to extension, closed to modification."

---

## 3. Abstract Factory

### The Problem

You need to create **families of related objects** and ensure they work together. Example: a UI library that creates different components for different operating systems (Windows buttons, Mac buttons, Linux buttons—all different, but they're a cohesive family).

**Naive approach:**
```python
class Application:
    def __init__(self, os: str) -> None:
        if os == "windows":
            self.button = WindowsButton()
            self.menu = WindowsMenu()
            self.dialog = WindowsDialog()
        elif os == "mac":
            self.button = MacButton()
            self.menu = MacMenu()
            self.dialog = MacDialog()
        else:
            raise ValueError(f"Unknown OS: {os}")
    
    def run(self) -> None:
        self.button.click()
        self.menu.select()
        self.dialog.show()

# Problem: Application couples itself to specific OS implementations.
# Add iOS? Update Application. Add a new OS component type? Update everywhere.
# Testing? Nightmare. You can't mock an entire OS family.
```

### Real-World Analogy

Buying furniture for your home. You pick a style: "I want modern furniture." The furniture store (factory) ensures your sofa, chair, and table are all modern—not a modern sofa with a Victorian chair. The factory ensures **consistency within a family**.

### Intuition-First Explanation

Abstract Factory is **Factory Method applied to families**:

1. **Bad:** Hard-code which platform's components to create everywhere
2. **Better:** Create a factory that produces all components for a platform
3. **Best:** Pass the factory to the client; client doesn't care which platform

```python
# Step 1: Start with the family
class Button(ABC):
    @abstractmethod
    def click(self) -> str:
        pass

class Menu(ABC):
    @abstractmethod
    def select(self) -> str:
        pass

# Step 2: Create a factory that produces the entire family
class UIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button:
        pass
    
    @abstractmethod
    def create_menu(self) -> Menu:
        pass

# Step 3: Each platform has its own factory
class WindowsUIFactory(UIFactory):
    def create_button(self) -> Button:
        return WindowsButton()
    
    def create_menu(self) -> Menu:
        return WindowsMenu()

class MacUIFactory(UIFactory):
    def create_button(self) -> Button:
        return MacButton()
    
    def create_menu(self) -> Menu:
        return MacMenu()

# Step 4: Client receives a factory, doesn't know which OS
class Application:
    def __init__(self, factory: UIFactory) -> None:
        self.button = factory.create_button()
        self.menu = factory.create_menu()
    
    def run(self) -> None:
        print(self.button.click())
        print(self.menu.select())

# Usage:
factory = WindowsUIFactory()
app = Application(factory)
app.run()
```

### Structure

```
┌───────────────────────────┐
│  AbstractFactory          │
├───────────────────────────┤
│ + create_product_a()      │
│ + create_product_b()      │
└───────────────────────────┘
         △             △
         │             │
    ┌────┴──────────────┴────┐
    │                        │
┌─────────────────────┐  ┌──────────────────┐
│ConcreteFactoryA     │  │ConcreteFactoryB  │
├─────────────────────┤  ├──────────────────┤
│+create_product_a()  │  │+create_product_a()
│+create_product_b()  │  │+create_product_b()
└─────────────────────┘  └──────────────────┘
   │        │               │       │
   │        └──────┬────────┘       │
   │               │                │
   ↓           ┌───┴────┐           ↓
┌──────────┐   │         │     ┌─────────────┐
│ProductA1 │   │         │     │ProductB1    │
└──────────┘   │         │     └─────────────┘
           ┌───┴──┐  ┌───┴───┐
           │      │  │       │
        ┌──────┐┌──────┐┌──────┐
        │ProdA2││ProdB │┌ ProdB│
        └──────┘└──────┘└──────┘
              (all created as a family)
```

### Python Implementation (FULL, WORKING CODE)

**Approach 1: Abstract Base Class Factory**
```python
from abc import ABC, abstractmethod

# Product interfaces
class Button(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

class Menu(ABC):
    @abstractmethod
    def show(self) -> str:
        pass

# Concrete products - Windows family
class WindowsButton(Button):
    def render(self) -> str:
        return "Windows-style button with beveled edges"

class WindowsMenu(Menu):
    def show(self) -> str:
        return "Windows menu with File, Edit, Help"

# Concrete products - Mac family
class MacButton(Button):
    def render(self) -> str:
        return "Mac-style button with rounded corners"

class MacMenu(Menu):
    def show(self) -> str:
        return "Mac menu bar with Preferences, Quit"

# Abstract factory
class UIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button:
        pass
    
    @abstractmethod
    def create_menu(self) -> Menu:
        pass

# Concrete factories
class WindowsUIFactory(UIFactory):
    def create_button(self) -> Button:
        return WindowsButton()
    
    def create_menu(self) -> Menu:
        return WindowsMenu()

class MacUIFactory(UIFactory):
    def create_button(self) -> Button:
        return MacButton()
    
    def create_menu(self) -> Menu:
        return MacMenu()

# Client: depends on AbstractFactory, not concrete implementations
class Application:
    def __init__(self, factory: UIFactory) -> None:
        self.button = factory.create_button()
        self.menu = factory.create_menu()
    
    def render(self) -> None:
        print("Rendering application...")
        print(f"  {self.button.render()}")
        print(f"  {self.menu.show()}")

# Usage:
if True:  # Simulate OS detection
    factory: UIFactory = MacUIFactory()
else:
    factory: UIFactory = WindowsUIFactory()

app = Application(factory)
app.render()
# Output:
# Rendering application...
#   Mac-style button with rounded corners
#   Mac menu bar with Preferences, Quit
```

---

**Approach 2: Protocol-Based (Pythonic, no ABC inheritance needed)**
```python
from typing import Protocol

# Define families by protocol (no inheritance required)
class Button(Protocol):
    def render(self) -> str: ...

class Menu(Protocol):
    def show(self) -> str: ...

class UIFactory(Protocol):
    def create_button(self) -> Button: ...
    def create_menu(self) -> Menu: ...

# Concrete implementations (no explicit inheritance of protocols)
class WindowsButton:
    def render(self) -> str:
        return "Windows button"

class WindowsMenu:
    def show(self) -> str:
        return "Windows menu"

class WindowsUIFactory:
    def create_button(self) -> Button:
        return WindowsButton()
    
    def create_menu(self) -> Menu:
        return WindowsMenu()

class MacButton:
    def render(self) -> str:
        return "Mac button"

class MacMenu:
    def show(self) -> str:
        return "Mac menu"

class MacUIFactory:
    def create_button(self) -> Button:
        return MacButton()
    
    def create_menu(self) -> Menu:
        return MacMenu()

# Client: works with any factory matching UIFactory protocol
class Application:
    def __init__(self, factory: UIFactory) -> None:
        self.button = factory.create_button()
        self.menu = factory.create_menu()
    
    def render(self) -> None:
        print(self.button.render())
        print(self.menu.show())

# Usage:
factory = MacUIFactory()
app = Application(factory)
app.render()
```

---

**Approach 3: Configuration-Based Factory (Declarative)**
```python
from abc import ABC, abstractmethod
from dataclasses import dataclass

class Button(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

class Menu(ABC):
    @abstractmethod
    def show(self) -> str:
        pass

# Windows components
class WindowsButton(Button):
    def render(self) -> str:
        return "🪟 Windows button"

class WindowsMenu(Menu):
    def show(self) -> str:
        return "🪟 Windows menu"

# Mac components
class MacButton(Button):
    def render(self) -> str:
        return "🍎 Mac button"

class MacMenu(Menu):
    def show(self) -> str:
        return "🍎 Mac menu"

# Configuration: declare which component classes belong to which family
@dataclass
class UITheme:
    button_class: type[Button]
    menu_class: type[Menu]

# Registry of themes
THEMES = {
    "windows": UITheme(WindowsButton, WindowsMenu),
    "mac": UITheme(MacButton, MacMenu),
}

class Application:
    def __init__(self, theme_name: str) -> None:
        theme = THEMES[theme_name]
        self.button = theme.button_class()
        self.menu = theme.menu_class()
    
    def render(self) -> None:
        print(self.button.render())
        print(self.menu.show())

# Usage:
app = Application("mac")
app.render()
# Output:
# 🍎 Mac button
# 🍎 Mac menu
```

---

### Pythonic Alternatives

**1. Use `@dataclass` and named tuples for lightweight factories:**
```python
from dataclasses import dataclass
from typing import Type

@dataclass
class Button:
    style: str
    def render(self) -> str:
        return f"{self.style} button"

@dataclass
class Menu:
    style: str
    def show(self) -> str:
        return f"{self.style} menu"

@dataclass
class Theme:
    name: str
    button_style: str
    menu_style: str
    
    def create_button(self) -> Button:
        return Button(self.button_style)
    
    def create_menu(self) -> Menu:
        return Menu(self.menu_style)

# Usage:
mac_theme = Theme("mac", "rounded", "bar")
button = mac_theme.create_button()
```

**2. Use environment-based configuration:**
```python
import os
from abc import ABC, abstractmethod

class Button(ABC):
    @abstractmethod
    def render(self) -> str: ...

class WindowsButton(Button):
    def render(self) -> str:
        return "Windows button"

class MacButton(Button):
    def render(self) -> str:
        return "Mac button"

def get_button() -> Button:
    """Factory function: reads environment to decide which button."""
    os_type = os.getenv("OS_TYPE", "mac")
    if os_type == "windows":
        return WindowsButton()
    return MacButton()

# Usage:
button = get_button()
```

### Tradeoffs & Anti-Patterns

**When to use Abstract Factory:**
- You're building a system with multiple families of related objects
- Families must work together (you can't mix Windows buttons with Mac menus)
- You want to swap entire families at runtime
- You're shipping to multiple platforms/environments

**When NOT to use:**
- You have only one family (regular Factory Method is simpler)
- The family is so small it fits in a single class
- Selection logic is trivial

**Common mistakes:**
```python
# WRONG: Abstract Factory that's not actually a family
class BadFactory(ABC):
    @abstractmethod
    def create_user(self) -> User: pass
    
    @abstractmethod
    def create_post(self) -> Post: pass
    
    @abstractmethod
    def create_comment(self) -> Comment: pass
    # These aren't a family. They don't have variants by platform/environment.
    # Use regular Factory Method.

# RIGHT: Abstract Factory for a real family
class BadFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button: pass
    
    @abstractmethod
    def create_menu(self) -> Menu: pass
    # These IS a family: both have Windows, Mac, and Linux variants
    #  that must work together.
```

### Similar Patterns & Differentiation

- **Abstract Factory vs. Factory Method:** Abstract Factory creates families; Factory Method creates individual objects.
- **Abstract Factory vs. Builder:** Abstract Factory creates related sets; Builder constructs a complex single object step-by-step.

### ELI10 / Interview Recognition / How to Derive

**"Explain Abstract Factory:"**
> "A furniture company has different styles: modern, Victorian, rustic. When you order a 'Modern furniture set,' the factory gives you a modern sofa, modern chair, and modern table—all matching. You don't get a modern sofa with a Victorian chair. That's Abstract Factory—families of related things."

**Interview question:** *"Design a UI system that works on Windows, Mac, and Linux. How do you prevent creating Windows buttons with Mac menus?"*

**Answer strategy:**
1. Problem: "Different OSes need different UI implementations. Mixing them breaks the app."
2. Solution: "Abstract Factory. One factory per OS. Factory creates all components for that OS."
3. Code: Show the factory pattern.
4. Advantage: "Swap OS by swapping factories. New OS? New factory. Existing code unchanged."

---

## 4. Builder

### The Problem

Constructing complex objects with many options is a nightmare.

**Naive approach:**
```python
class Pizza:
    def __init__(self, size: str, crust: str, sauce: str, cheese: bool,
                 pepperoni: bool, mushrooms: bool, onions: bool,
                 sausage: bool, olives: bool, spinach: bool,
                 extra_cheese: bool):
        self.size = size
        self.crust = crust
        # ... 9 more assignments ...

# Creating a pizza:
pizza = Pizza("large", "stuffed", "marinara", True, True, False, True,
              False, False, False, True)
# What does True mean? Second topping? Fifth topping?
# This is unmaintainable.
```

### Real-World Analogy

Building a custom car at a dealership. You don't tell the dealer: "Give me a 2024 Honda Civic with these 47 options in this exact order." You use a form: "I want blue paint, leather seats, sunroof." The car-building process (Builder) handles assembling all the parts correctly.

### Intuition-First Explanation

Builder evolves from the problem:

1. **Bad:** Massive constructor with many optional parameters
2. **Better:** Keyword arguments (`**kwargs`)
3. **Best:** A builder object that constructs step-by-step, letting you see what's being built

```python
# Step 1: Too many parameters
class Pizza:
    def __init__(self, size, crust, sauce, cheese, pepperoni, ...):
        # This is bad

# Step 2: Use kwargs (Python style)
class Pizza:
    def __init__(self, **kwargs):
        self.size = kwargs.get("size", "medium")
        # ... Works, but you don't know what keys are valid

# Step 3: Use Builder (explicit, chainable)
class PizzaBuilder:
    def __init__(self):
        self.size = "medium"
        self.toppings = []
    
    def set_size(self, size: str) -> 'PizzaBuilder':
        self.size = size
        return self  # Return self for chaining
    
    def add_topping(self, topping: str) -> 'PizzaBuilder':
        self.toppings.append(topping)
        return self
    
    def build(self) -> Pizza:
        return Pizza(self.size, self.toppings)

# Usage: clear, chainable
pizza = (PizzaBuilder()
    .set_size("large")
    .add_topping("pepperoni")
    .add_topping("mushrooms")
    .build())
```

### Structure

```
┌───────────────────────────┐
│      Builder              │
├───────────────────────────┤
│ - part_a                  │
│ - part_b                  │
│ - part_c                  │
├───────────────────────────┤
│ + set_part_a()            │
│ + set_part_b()            │
│ + set_part_c()            │
│ + build() -> Product      │
│   (returns assembled obj) │
└───────────────────────────┘
         │
         │ constructs
         ↓
    ┌──────────┐
    │ Product  │
    ├──────────┤
    │ - part_a │
    │ - part_b │
    │ - part_c │
    └──────────┘
```

### Python Implementation (FULL, WORKING CODE)

**Approach 1: Classic Fluent Builder**
```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class Pizza:
    """The complex product being built."""
    size: str
    crust: str
    sauce: str
    toppings: list[str]
    cheese: bool
    extra_cheese: bool
    
    def describe(self) -> str:
        return (f"{self.size} {self.crust} pizza with {self.sauce} sauce, "
                f"toppings: {', '.join(self.toppings)}")

class PizzaBuilder:
    """Builder—constructs Pizza step-by-step."""
    
    def __init__(self) -> None:
        self._size: str = "medium"
        self._crust: str = "thin"
        self._sauce: str = "marinara"
        self._toppings: list[str] = []
        self._cheese: bool = True
        self._extra_cheese: bool = False
    
    def size(self, size: str) -> 'PizzaBuilder':
        """Set pizza size. Returns self for chaining."""
        if size not in ("small", "medium", "large"):
            raise ValueError(f"Invalid size: {size}")
        self._size = size
        return self  # Fluent interface
    
    def crust(self, crust: str) -> 'PizzaBuilder':
        """Set crust type."""
        if crust not in ("thin", "thick", "stuffed"):
            raise ValueError(f"Invalid crust: {crust}")
        self._crust = crust
        return self
    
    def sauce(self, sauce: str) -> 'PizzaBuilder':
        """Set sauce type."""
        if sauce not in ("marinara", "white", "bbq"):
            raise ValueError(f"Invalid sauce: {sauce}")
        self._sauce = sauce
        return self
    
    def add_topping(self, topping: str) -> 'PizzaBuilder':
        """Add a topping. Can chain multiple times."""
        self._toppings.append(topping)
        return self
    
    def add_toppings(self, toppings: list[str]) -> 'PizzaBuilder':
        """Add multiple toppings at once."""
        self._toppings.extend(toppings)
        return self
    
    def cheese(self, enabled: bool) -> 'PizzaBuilder':
        """Include cheese or not."""
        self._cheese = enabled
        return self
    
    def extra_cheese(self, enabled: bool) -> 'PizzaBuilder':
        """Add extra cheese."""
        self._extra_cheese = enabled
        return self
    
    def build(self) -> Pizza:
        """Build and return the Pizza."""
        return Pizza(
            size=self._size,
            crust=self._crust,
            sauce=self._sauce,
            toppings=self._toppings,
            cheese=self._cheese,
            extra_cheese=self._extra_cheese,
        )

# Usage:
pizza1 = (PizzaBuilder()
    .size("large")
    .crust("stuffed")
    .sauce("marinara")
    .add_topping("pepperoni")
    .add_topping("mushrooms")
    .cheese(True)
    .extra_cheese(True)
    .build())

print(pizza1.describe())
# Output: large stuffed pizza with marinara sauce, toppings: pepperoni, mushrooms

# Reuse builder for different pizza
pizza2 = (PizzaBuilder()
    .size("small")
    .add_topping("spinach")
    .add_topping("olives")
    .build())

print(pizza2.describe())
# Output: small thin pizza with marinara sauce, toppings: spinach, olives
```

---

**Approach 2: Director Pattern (Builder + Director)**
```python
from dataclasses import dataclass

@dataclass
class Pizza:
    size: str
    crust: str
    sauce: str
    toppings: list[str]

class PizzaBuilder:
    """Builder—provides methods to set parts."""
    
    def __init__(self) -> None:
        self._pizza_data: dict = {
            "size": "medium",
            "crust": "thin",
            "sauce": "marinara",
            "toppings": [],
        }
    
    def size(self, size: str) -> 'PizzaBuilder':
        self._pizza_data["size"] = size
        return self
    
    def crust(self, crust: str) -> 'PizzaBuilder':
        self._pizza_data["crust"] = crust
        return self
    
    def sauce(self, sauce: str) -> 'PizzaBuilder':
        self._pizza_data["sauce"] = sauce
        return self
    
    def add_topping(self, topping: str) -> 'PizzaBuilder':
        self._pizza_data["toppings"].append(topping)
        return self
    
    def build(self) -> Pizza:
        return Pizza(**self._pizza_data)

class PizzaDirector:
    """Director—knows how to build common pizza types."""
    
    def __init__(self, builder: PizzaBuilder) -> None:
        self.builder = builder
    
    def build_pepperoni(self) -> Pizza:
        """Build a pepperoni pizza."""
        return (self.builder
            .size("large")
            .crust("thick")
            .sauce("marinara")
            .add_topping("pepperoni")
            .add_topping("extra cheese")
            .build())
    
    def build_margherita(self) -> Pizza:
        """Build a margherita pizza."""
        return (self.builder
            .size("medium")
            .crust("thin")
            .sauce("marinara")
            .add_topping("basil")
            .add_topping("mozzarella")
            .build())
    
    def build_veggie(self) -> Pizza:
        """Build a veggie pizza."""
        return (self.builder
            .size("large")
            .crust("stuffed")
            .sauce("white")
            .add_topping("spinach")
            .add_topping("mushrooms")
            .add_topping("olives")
            .build())

# Usage:
builder = PizzaBuilder()
director = PizzaDirector(builder)

pepperoni = director.build_pepperoni()
print(f"Pepperoni: {pepperoni}")  # size=large, crust=thick, ...

# Or use builder directly for custom pizza
custom = (PizzaBuilder()
    .size("small")
    .add_topping("pineapple")  # Hawaiian pizza!
    .build())
```

The Director is optional—useful if you have many common construction patterns.

---

**Approach 3: Context Manager Builder (Auto-build)**
```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class Pizza:
    size: str
    crust: str
    toppings: list[str]

class PizzaBuilder:
    """Builder as a context manager. Auto-builds on exit."""
    
    def __init__(self) -> None:
        self._size: str = "medium"
        self._crust: str = "thin"
        self._toppings: list[str] = []
        self._pizza: Optional[Pizza] = None
    
    def __enter__(self) -> 'PizzaBuilder':
        """Enter context. Return self for use inside with block."""
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb) -> None:
        """Exit context. Auto-build if no exception."""
        if exc_type is None:
            self._pizza = Pizza(self._size, self._crust, self._toppings)
    
    def size(self, size: str) -> 'PizzaBuilder':
        self._size = size
        return self
    
    def crust(self, crust: str) -> 'PizzaBuilder':
        self._crust = crust
        return self
    
    def add_topping(self, topping: str) -> 'PizzaBuilder':
        self._toppings.append(topping)
        return self
    
    def get_pizza(self) -> Pizza:
        """Get the built pizza."""
        if self._pizza is None:
            raise RuntimeError("Pizza not yet built. Use in a 'with' block.")
        return self._pizza

# Usage:
with PizzaBuilder() as pb:
    pb.size("large").crust("stuffed").add_topping("pepperoni")

pizza = pb.get_pizza()
print(pizza)
```

---

### Pythonic Alternatives

**1. Use `@dataclass` with `field(default=...)`—often simpler:**
```python
from dataclasses import dataclass, field

@dataclass
class Pizza:
    size: str = "medium"
    crust: str = "thin"
    sauce: str = "marinara"
    toppings: list[str] = field(default_factory=list)
    cheese: bool = True
    extra_cheese: bool = False

# Usage: just call the constructor with named arguments
pizza = Pizza(size="large", crust="stuffed", toppings=["pepperoni", "mushrooms"])
```

This is often sufficient. No Builder needed.

---

**2. Use `pydantic.BaseModel` for validation + defaults:**
```python
from pydantic import BaseModel, Field

class Pizza(BaseModel):
    size: str = "medium"
    crust: str = "thin"
    toppings: list[str] = Field(default_factory=list)
    extra_cheese: bool = False
    
    def describe(self) -> str:
        return f"{self.size} {self.crust} pizza with {', '.join(self.toppings)}"

# Usage:
pizza = Pizza(size="large", toppings=["pepperoni"])
print(pizza.describe())
```

Pydantic adds validation. Better than plain dataclass for many cases.

---

**3. Use keyword-only arguments:**
```python
class Pizza:
    def __init__(self, *, size: str = "medium", crust: str = "thin",
                 toppings: list[str] | None = None) -> None:
        self.size = size
        self.crust = crust
        self.toppings = toppings or []

# Usage: keyword-only, self-documenting
pizza = Pizza(size="large", crust="stuffed", toppings=["pepperoni"])
```

### Tradeoffs & Anti-Patterns

**When to use Builder:**
- Object construction is complex (many parameters, many options)
- You want step-by-step construction with validation at each step
- You want to enforce a specific construction order
- You're building objects that need complex initialization logic

**When NOT to use:**
- Simple objects with a few parameters (just use `__init__` or `@dataclass`)
- All parameters are required (no optionality, so no need for Builder's flexibility)
- Objects are immutable and rarely constructed (overhead not worth it)

**Common mistakes:**
```python
# WRONG: Using Builder for a simple object
class Point:
    pass

class PointBuilder:
    def __init__(self):
        self.x = 0
        self.y = 0
    
    def x_coord(self, x):
        self.x = x
        return self
    
    def y_coord(self, y):
        self.y = y
        return self
    
    def build(self):
        return Point(self.x, self.y)

# Just use: Point(x=10, y=20) or @dataclass with defaults
```

**Performance:**
- Builder creates intermediate objects during construction. For hot paths, consider whether this overhead matters.
- In Python, it's usually negligible unless you're constructing millions of objects per second.

### Similar Patterns & Differentiation

- **Builder vs. Factory Method:** Factory Method creates the object; Builder constructs it step-by-step.
- **Builder vs. Abstract Factory:** Abstract Factory creates families; Builder constructs a complex single object.

### ELI10 / Interview Recognition / How to Derive

**"Explain Builder:"**
> "Imagine assembling a PC. You don't call a constructor with 47 parts as parameters. You add parts step-by-step: RAM, SSD, GPU. Each step is clear. At the end, you assemble everything into the final PC. That's Builder."

**Interview question:** *"How would you build a complex configuration object with 15 optional parameters?"*

**Answer strategy:**
1. Problem: "15 parameters in the constructor is unmaintainable and error-prone."
2. Solution: "Use a Builder. Call methods to set each part. Chain them. Call `build()` at the end."
3. Code: Show the fluent builder.
4. Benefit: "Code is self-documenting. You see exactly what's being configured."
5. Alternative: "In Python, `@dataclass` with default values often replaces the Builder pattern."

---

## 5. Prototype

### The Problem

Creating new objects by copying existing ones is sometimes faster or cleaner than constructing from scratch.

**Naive approach:**
```python
class Monster:
    def __init__(self, name: str, health: int, attacks: list[str]):
        self.name = name
        self.health = health
        self.attacks = attacks

# Creating lots of similar monsters:
goblin1 = Monster("Goblin", 10, ["slash", "bite"])
goblin2 = Monster("Goblin", 10, ["slash", "bite"])
goblin3 = Monster("Goblin", 10, ["slash", "bite"])
# Repetitive. What if the list of attacks is huge?

# Better: clone an existing one
goblin_template = Monster("Goblin", 10, ["slash", "bite"])
goblin1 = goblin_template  # Oops. Same object.
goblin2 = goblin_template
# All changes affect all goblins.
```

### Real-World Analogy

Photocopying documents. You have an original document. Instead of retyping it, you copy it. The copy is independent—you can edit it without affecting the original.

### Intuition-First Explanation

Prototype evolves from the problem:

1. **Bad:** Create new objects with constructors every time
2. **Better:** Clone an existing object (shallow copy)
3. **Best:** Deep clone so changes don't affect the original

```python
# Step 1: Just copy the reference (WRONG)
original = Monster("Goblin", 10, ["slash"])
clone = original  # Both point to the same object

# Step 2: Shallow copy
import copy
clone = copy.copy(original)
# Now clone and original are different objects.
# But if Monster has mutable fields (like attack list), they share the list!

# Step 3: Deep copy
clone = copy.deepcopy(original)
# Now clone and original are completely separate.
# Even mutable fields are copied.
```

### Structure

```
┌──────────────────────────┐
│  Prototype (original)    │
├──────────────────────────┤
│ + clone() -> Prototype   │
│   (returns a copy)       │
└──────────────────────────┘
         │
         │ clones
         ↓
  ┌─────────────────────────┐
  │ Prototype (copy)        │
  │ (independent object)    │
  └─────────────────────────┘
```

### Python Implementation (FULL, WORKING CODE)

**Approach 1: Use `copy.copy()` and `copy.deepcopy()`**
```python
import copy
from dataclasses import dataclass

@dataclass
class Attack:
    name: str
    damage: int

@dataclass
class Monster:
    name: str
    health: int
    attacks: list[Attack]
    
    def __repr__(self) -> str:
        attack_names = [a.name for a in self.attacks]
        return f"Monster({self.name}, hp={self.health}, attacks={attack_names})"

# Create a template monster
goblin_template = Monster(
    name="Goblin",
    health=10,
    attacks=[Attack("slash", 5), Attack("bite", 3)]
)

# Clone using shallow copy
goblin1_shallow = copy.copy(goblin_template)
goblin1_shallow.name = "Goblin1"
goblin1_shallow.health = 8

# Check: did the attack list also change?
print(f"Template attacks: {goblin_template.attacks}")
print(f"Goblin1 attacks: {goblin1_shallow.attacks}")
print(f"Same object? {goblin_template.attacks is goblin1_shallow.attacks}")
# Output: Same object? True (shallow copy doesn't copy nested mutable objects)

# Clone using deep copy
goblin2_deep = copy.deepcopy(goblin_template)
goblin2_deep.name = "Goblin2"
goblin2_deep.attacks[0].damage = 999  # Boost first attack

print(f"\nTemplate attacks: {goblin_template.attacks}")
print(f"Goblin2 attacks: {goblin2_deep.attacks}")
print(f"Same object? {goblin_template.attacks is goblin2_deep.attacks}")
# Output: Same object? False (deep copy creates independent copies)
```

**Key insight:** `copy.deepcopy()` recursively copies all nested objects. Use it when clones need to be truly independent.

---

**Approach 2: Custom `__copy__` and `__deepcopy__` methods**
```python
import copy
from typing import Any

class Monster:
    def __init__(self, name: str, health: int, attacks: list[str]) -> None:
        self.name = name
        self.health = health
        self.attacks = attacks  # List of attack names
    
    def __copy__(self) -> 'Monster':
        """Shallow copy: copy the object, but not the attacks list."""
        return Monster(self.name, self.health, self.attacks)
    
    def __deepcopy__(self, memo: dict[int, Any]) -> 'Monster':
        """Deep copy: copy everything, including the attacks list."""
        # memo prevents infinite recursion on circular references
        new_attacks = copy.deepcopy(self.attacks, memo)
        return Monster(self.name, self.health, new_attacks)
    
    def __repr__(self) -> str:
        return f"Monster({self.name}, hp={self.health}, attacks={self.attacks})"

# Usage:
template = Monster("Goblin", 10, ["slash", "bite"])

shallow = copy.copy(template)
shallow.name = "Weak Goblin"
shallow.attacks.append("scream")  # Modifies the shared list!

print(f"Template: {template}")
print(f"Shallow: {shallow}")
# Output shows template also has "scream" (shared list)

deep = copy.deepcopy(template)
deep.name = "Strong Goblin"
deep.attacks.append("power attack")  # Doesn't affect template

print(f"Template: {template}")
print(f"Deep: {deep}")
```

---

**Approach 3: Registry of Prototypes (Prototype Factory)**
```python
import copy
from typing import Protocol

class Cloneable(Protocol):
    def clone(self) -> 'Cloneable':
        """Return a deep copy of this object."""
        ...

class Monster:
    def __init__(self, name: str, health: int, attacks: list[str]) -> None:
        self.name = name
        self.health = health
        self.attacks = attacks
    
    def clone(self) -> 'Monster':
        """Return an independent clone."""
        return copy.deepcopy(self)
    
    def __repr__(self) -> str:
        return f"{self.name}(hp={self.health})"

class MonsterRegistry:
    """Registry of monster prototypes."""
    _prototypes: dict[str, Monster] = {}
    
    @classmethod
    def register(cls, key: str, prototype: Monster) -> None:
        """Register a prototype by key."""
        cls._prototypes[key] = prototype
    
    @classmethod
    def create(cls, key: str) -> Monster:
        """Create a clone of a registered prototype."""
        if key not in cls._prototypes:
            raise ValueError(f"Unknown prototype: {key}")
        return cls._prototypes[key].clone()
    
    @classmethod
    def list_available(cls) -> list[str]:
        """List available prototypes."""
        return list(cls._prototypes.keys())

# Register monster prototypes
goblin_proto = Monster("Goblin", 10, ["slash", "bite"])
orc_proto = Monster("Orc", 20, ["smash", "roar"])
dragon_proto = Monster("Dragon", 100, ["fire", "tail", "crush"])

MonsterRegistry.register("goblin", goblin_proto)
MonsterRegistry.register("orc", orc_proto)
MonsterRegistry.register("dragon", dragon_proto)

# Create monsters by cloning prototypes
goblin1 = MonsterRegistry.create("goblin")
goblin2 = MonsterRegistry.create("goblin")
dragon = MonsterRegistry.create("dragon")

print(f"Goblin1: {goblin1}")
print(f"Goblin2: {goblin2}")
print(f"Dragon: {dragon}")
print(f"Goblin1 is Goblin2? {goblin1 is goblin2}")  # False (independent clones)

# Available prototypes
print(f"Available: {MonsterRegistry.list_available()}")
```

Perfect for game engines: register monster templates, then clone them as needed.

---

### Pythonic Alternatives

**1. Factory function with default parameters:**
```python
def create_goblin(name: str = "Goblin", health: int = 10) -> Monster:
    return Monster(name, health, ["slash", "bite"])

def create_orc(name: str = "Orc", health: int = 20) -> Monster:
    return Monster(name, health, ["smash", "roar"])

# Usage:
goblin = create_goblin()
orc = create_orc(name="Brute Orc", health=30)
```

Simple factories often replace Prototype pattern.

---

**2. Use `dataclass` with `replace()`:**
```python
from dataclasses import dataclass, replace

@dataclass
class Monster:
    name: str
    health: int
    attacks: list[str]

template = Monster("Goblin", 10, ["slash"])
clone = replace(template, name="Goblin Clone")
# `replace()` creates a new object with specified fields changed
```

---

### Tradeoffs & Anti-Patterns

**When to use Prototype:**
- Creating objects by cloning is faster than constructing (e.g., expensive initialization)
- You have a registry of "templates" and need to spawn variants
- Object structure is complex and construction is error-prone
- Game development: clone monster/level/item templates

**When NOT to use:**
- Simple objects (just call the constructor)
- One-off objects (no cloning benefit)
- Performance isn't a bottleneck

**Common mistakes:**
```python
# WRONG: Not distinguishing shallow vs deep copy
games = MonsterRegistry.create("goblin")
games.attacks.append("screech")  # If shallow copy, modifies template!

# RIGHT: Use deepcopy
from copy import deepcopy
goblin = deepcopy(template)
goblin.attacks.append("screech")  # Template unaffected
```

**Performance:**
- `copy.deepcopy()` can be slow for large objects with many nested structures.
- Profile to ensure cloning is actually faster than construction.

### Similar Patterns & Differentiation

- **Prototype vs. Factory Method:** Factory Method decides which class to instantiate; Prototype clones an existing object.
- **Prototype vs. Builder:** Builder constructs step-by-step; Prototype copies an existing template.

### ELI10 / Interview Recognition / How to Derive

**"Explain Prototype:"**
> "You have a perfect pizza recipe (the prototype). Instead of inventing new recipes, you copy the recipe and make tweaks. The original stays safe, the copy is yours to modify."

**Interview question:** *"Design a game where you need to spawn 1000 monsters of various types. How would you avoid constructing each one from scratch?"*

**Answer strategy:**
1. Problem: "Creating 1000 monsters means 1000 constructor calls, expensive initialization."
2. Solution: "Register monster prototypes. Clone them to create instances."
3. Code: Show the registry pattern.
4. Benefit: "Fast spawning. Prototypes are pre-initialized."
5. Caution: "Use `deepcopy()` to avoid monsters affecting each other."

---

## Section 4.1 Summary

### Comparison Table: All 5 Creational Patterns

| **Pattern** | **Problem Solved** | **Mechanism** | **When to Use** | **Pythonic Alternative** |
|---|---|---|---|---|
| **Singleton** | Ensure exactly one instance | Hide constructor, control access | Global state (config, DB pool) | Module-level instance |
| **Factory Method** | Choose which class to instantiate | Delegation to factory method | Family of related constructors | `@classmethod`, decorator registry |
| **Abstract Factory** | Create families of related objects | Factory for families, not individuals | Multi-platform/multi-dialect systems | `Protocol`-based factories, config dict |
| **Builder** | Construct complex objects step-by-step | Accumulate parts, then build | Many optional parameters, step-by-step logic | `@dataclass` with defaults, `pydantic` |
| **Prototype** | Clone existing objects instead of constructing | `copy.deepcopy()`, registry | Object spawning with templates | Factory function with defaults |

---

### ELI10 Summary (Explain Like I'm 10)

- **Singleton:** There's one pizza shop in town. Everyone goes there. There can't be two.
- **Factory Method:** Tell the restaurant "I want lunch," and they decide if it's pasta or sandwich based on the season.
- **Abstract Factory:** You go to a furniture store and say "Modern," and everything you get matches—modern sofa, modern chair.
- **Builder:** Building a PC: you add RAM, then SSD, then GPU. Each step is clear. At the end, you have a PC.
- **Prototype:** You have a template pizza. Instead of inventing a new one, you copy it and tweak it.

---

### Interview Perspective

**Why these patterns matter in interviews:**

1. **Singleton:** Guarantees no duplicate resources (DB connections, config). Know thread-safety implications.
2. **Factory Method:** Shows understanding that "which class to create" is a design decision, not hardcoded.
3. **Abstract Factory:** Demonstrates thinking about families and consistency across related objects.
4. **Builder:** Shows you can handle complexity without a constructor with 20 parameters.
5. **Prototype:** Relevant for performance-critical systems (games, simulations) where cloning beats construction.

**Interview signals:**
- Don't over-apply patterns. Singleton for everything is a red flag.
- Know the Python idioms that replace them (module-level instances, `@classmethod`, `@dataclass`).
- Discuss tradeoffs and when NOT to use a pattern.
- Thread-safety matters (especially Singleton).

---

### Common Mistakes

1. **Singleton anti-pattern:** Using it to share state across modules. Use dependency injection instead.
2. **Factory complexity:** Creating factories for trivial objects. Just call the constructor.
3. **Abstract Factory overkill:** Using it when you have one family, not multiple families.
4. **Builder bloat:** Building simple objects with a complex builder. Use `@dataclass`.
5. **Prototype shallow vs. deep copy:** Not understanding the difference. Default to `deepcopy()` if unsure.

---

### Mental Model

```
CREATIONAL PATTERNS: When and How to Create Objects

┌─────────────────────────────────────────────────────────────────┐
│                    Creation Strategy                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Singleton: ONE instance (module-level or __new__)         │
│                                                                 │
│  2. Factory Method: Choose CLASS (registry, decorator)        │
│     → @classmethod, decorator dispatch                        │
│                                                                 │
│  3. Abstract Factory: Choose FAMILY (related classes)         │
│     → Protocol-based, config dict                             │
│                                                                 │
│  4. Builder: Construct STEP-BY-STEP (complex object)          │
│     → @dataclass defaults, Pydantic > Builder                │
│                                                                 │
│  5. Prototype: CLONE from template (fast spawning)            │
│     → factory function, Registry                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Revision Checklist: Yes/No Questions

1. **Singleton:**
   - [ ] Do you understand why module-level instances are the Pythonic singleton?
   - [ ] Can you explain double-checked locking and why it prevents race conditions?
   - [ ] Do you know when Singleton is an anti-pattern (hint: when hiding dependencies)?
   - [ ] Can you implement thread-safe singleton with locks?

2. **Factory Method:**
   - [ ] Can you distinguish between `@classmethod` factory and `__init__`?
   - [ ] Do you understand registry-based factories and how they allow plugins?
   - [ ] Can you explain when to use Factory Method vs. just calling a constructor?
   - [ ] Do you know the difference between Factory Method and Abstract Factory?

3. **Abstract Factory:**
   - [ ] Do you understand families of related objects?
   - [ ] Can you implement an Abstract Factory using Protocols (no inheritance)?
   - [ ] Can you explain when Abstract Factory is overkill?
   - [ ] Do you know the difference between Abstract Factory and Builder?

4. **Builder:**
   - [ ] Do you understand fluent interfaces (method chaining)?
   - [ ] Can you know when `@dataclass` with defaults replaces the Builder pattern?
   - [ ] Can you implement a context manager Builder that auto-builds?
   - [ ] Do you understand when Builder is unnecessary (simple objects)?

5. **Prototype:**
   - [ ] Do you understand the difference between `copy.copy()` and `copy.deepcopy()`?
   - [ ] Can you implement custom `__copy__` and `__deepcopy__` methods?
   - [ ] Do you understand prototype registry and when it's useful (game dev)?
   - [ ] Can you explain when Prototype is faster than construction?

6. **Python Idioms:**
   - [ ] Do you rely on Python idioms (module-level, `@classmethod`, `@dataclass`) instead of over-applying classical patterns?
   - [ ] Do you know about Pydantic as an alternative to Builder?
   - [ ] Can you use Protocols instead of ABCs for Interface-based design?

---

← [Patterns Overview](00-overview.md) | [Next: Structural Patterns →](02-structural.md)