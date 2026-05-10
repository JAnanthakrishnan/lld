← [Creational Patterns](01-creational.md) | [Next: Behavioral Patterns →](03-behavioral.md)

# Section 4.2 — Structural Design Patterns

**Structural patterns** address how to compose objects and classes into larger structures, making those structures flexible and efficient. They focus on relationships between entities, clarifying how to use composition and inheritance to build resilient systems.

**Interview Context**: You'll be asked to design integrations, APIs, layering, or object composition. Structural patterns shine here. Expect: "How would you add logging to all methods without modifying them?" (Decorator) or "How do you integrate three third-party payment systems?" (Adapter).

---

## 1. Adapter Pattern

### The Problem

You're building an order system. Your code expects payment processors to have:

```python
class PaymentProcessor:
    def process_payment(self, amount: float) -> bool:
        pass
```

But you integrate a third-party library that has:

```python
# Third-party library—you can't modify it
class StripePaymentGateway:
    def charge(self, cents: int) -> dict:
        return {"status": "success", "charge_id": "ch_123"}
```

**Naive Approach** (Wrong):
```python
processor = StripePaymentGateway()
if processor.process_payment(100.0):  # ❌ AttributeError: no such method
    pass
```

### Real-World Analogy

A USB-C to USB-A adapter lets you connect old USB-A devices to new USB-C ports. The adapter doesn't change the port or the device—it translates between them.

### Intuition-First Explanation

**Evolution**:
1. **Bad**: Modify the third-party library (can't—it's external).
2. **Worse**: Copy the library and modify it (maintenance nightmare).
3. **Good**: Create a wrapper (adapter) that translates the interface.

The adapter makes the incompatible interface compatible *without changing either party*.

### ASCII Structure Diagram

```
┌─────────────────┐
│   Your Code     │
│  (expects this) │
└────────┬────────┘
         │ uses
         │
    ┌────▼────────────────┐
    │ PaymentProcessAdapter│
    │   (target interface) │
    └────┬─────────────────┘
         │ wraps/delegates
         │
    ┌────▼─────────────────┐
    │ StripeGateway        │
    │ (incompatible source) │
    └──────────────────────┘
```

### Full Python Implementation

**Class Adapter (Composition)**:

```python
from typing import Protocol

# Target interface (what your code expects)
class PaymentProcessor(Protocol):
    def process_payment(self, amount: float) -> bool:
        """Process payment in dollars."""
        ...

# Adaptee (third-party, incompatible)
class StripePaymentGateway:
    def charge(self, cents: int) -> dict:
        """Charge amount in cents."""
        return {"status": "success", "charge_id": "ch_123"}

# Adapter
class StripePaymentAdapter:
    def __init__(self, stripe_gateway: StripePaymentGateway):
        self.gateway = stripe_gateway
    
    def process_payment(self, amount: float) -> bool:
        """Adapt dollars to cents and delegate."""
        cents = int(amount * 100)
        result = self.gateway.charge(cents)
        return result["status"] == "success"

# Usage
stripe = StripePaymentGateway()
adapter = StripePaymentAdapter(stripe)

# Now it works with your interface
if adapter.process_payment(50.0):
    print("✓ Payment processed")
```

**Inheritance Adapter** (less flexible):

```python
class StripePaymentAdapterInheritance(StripePaymentGateway):
    """Adapter via inheritance (not recommended—tightly couples)."""
    
    def process_payment(self, amount: float) -> bool:
        cents = int(amount * 100)
        result = self.charge(cents)
        return result["status"] == "success"
```

**Function Adapter** (for simple cases):

```python
def adapt_stripe_processor(gateway: StripePaymentGateway) -> PaymentProcessor:
    """Higher-order function adapter."""
    def process_payment(amount: float) -> bool:
        cents = int(amount * 100)
        result = gateway.charge(cents)
        return result["status"] == "success"
    return process_payment

# Usage
adapted = adapt_stripe_processor(stripe)
if adapted(50.0):
    print("✓ Payment processed")
```

### Pythonic Alternatives

**1. Duck Typing** (when you control the interfaces):
```python
# Don't create an adapter—just use the object directly if behavior matches
payment_system = StripePaymentGateway()
payment_system.charge(5000)  # Works if your code is flexible
```

**2. Monkey-patching** (for prototyping, NOT production):
```python
# Dynamically add method to third-party class (evil, but sometimes tempting)
StripePaymentGateway.process_payment = lambda self, amount: self.charge(int(amount * 100))
```

**3. Generics + Type Variables** (for multiple adapters):
```python
from typing import TypeVar, Generic

T = TypeVar('T')

class StandardAdapter(Generic[T]):
    def __init__(self, adaptee: T):
        self.adaptee = adaptee

class PaymentAdapter(StandardAdapter['StripePaymentGateway']):
    def process_payment(self, amount: float) -> bool:
        cents = int(amount * 100)
        return self.adaptee.charge(cents)["status"] == "success"
```

### Tradeoffs, Anti-Patterns, Thread-Safety

| Aspect | Notes |
|--------|-------|
| **Composition vs. Inheritance** | Use composition (wrapping). Inheritance couples you tightly to the adaptee. |
| **Multiple Adapters** | Use a Factory to manage many adapters for many incompatible systems. |
| **Thread-Safety** | If adaptee is shared across threads, ensure it's thread-safe. Adapter doesn't add thread-safety. |
| **Anti-Pattern: Over-Adapting** | Don't create adapters for things under your control. Redesign instead. |
| **Performance** | Adapter adds a thin method-call layer. Negligible overhead. |

### Similar Patterns Differentiation

| Pattern | Purpose | Key Difference |
|---------|---------|-----------------|
| **Adapter** | Make incompatible interfaces work together | Post-hoc; works with existing code |
| **Bridge** | Decouple abstraction from implementation | Upfront design; both vary independently |
| **Facade** | Simplify a complex subsystem | Provides a single, coarser API |
| **Proxy** | Control access to another object | May add behavior (caching, auth), not just translate interface |

### ELI10 (Explain Like I'm 10)

Imagine you have LEGO bricks that only connect to other LEGO bricks. Your friend has bricks from a different brand. An adapter is like a special connector piece that lets you attach any brick to any other brick.

### Interview Recognition & Derivation

**Recognizing Adapter**:
- "We need to integrate third-party payment/auth/storage system X."
- "This library doesn't match our interface."
- "Can we make this work without modifying either side?"

**How to Derive It**:
1. Identify the target interface (what you need).
2. Identify the adaptee interface (what you have).
3. Create a wrapper that translates one to the other.
4. Favor composition over inheritance.

### Production Use Cases

```python
# Real-world: Integrating multiple payment gateways
class PaymentGatewayFactory:
    _adapters: dict[str, type] = {}
    
    @classmethod
    def register(cls, name: str, adapter_class: type) -> None:
        cls._adapters[name] = adapter_class
    
    @classmethod
    def create(cls, name: str, config: dict) -> PaymentProcessor:
        adapter_class = cls._adapters.get(name)
        if not adapter_class:
            raise ValueError(f"Unknown adapter: {name}")
        return adapter_class(config)

PaymentGatewayFactory.register("stripe", StripePaymentAdapter)
PaymentGatewayFactory.register("paypal", PayPalPaymentAdapter)

# Usage
processor = PaymentGatewayFactory.create("stripe", {"api_key": "..."})
processor.process_payment(100.0)
```

---

## 2. Bridge Pattern

### The Problem

You're building a notification system. Messages can be sent via **Email** or **SMS**. Messages can be **Text** or **HTML**.

**Naive Approach** (Combinatorial Explosion):

```python
# ❌ Cartesian product of interfaces: 2 × 2 = 4 classes
class EmailTextNotification:
    pass

class EmailHtmlNotification:
    pass

class SmsTextNotification:
    pass

class SmsHtmlNotification:
    pass

# Adding a new channel (Push)? Now you need 6 classes total. Nightmare.
```

**What Happens**: You end up with **m channels × n formats = m×n classes**. The abstraction (channel/format) is **tightly coupled** to the implementation.

### Real-World Analogy

A remote control (abstraction) works with multiple TVs (implementations). The remote doesn't change based on the TV brand. Both can evolve independently: new remotes, new TVs, they still work together.

### Intuition-First Explanation

**Evolution**:
1. **Bad**: Implement every combination as a separate class.
2. **Better**: Use inheritance hierarchies (still coupled).
3. **Good**: **Decouple** the abstraction from the implementation. Let both vary independently.

Bridge creates two separate hierarchies:
- **Abstraction hierarchy**: What the client uses (Notification types).
- **Implementation hierarchy**: How it's done (Channels).

### ASCII Structure Diagram

```
Abstraction Hierarchy       Implementation Hierarchy
────────────────────────    ──────────────────────
Notification                Channel
     │                            │
     ├─ EmailNotif      ├─ EmailChannel
     └─ SmsNotif        └─ SmsChannel

Notification holds a reference to Channel (composition).
Notification defines high-level operations.
Channel defines low-level sending details.
```

### Full Python Implementation

```python
from abc import ABC, abstractmethod
from typing import Protocol

# Implementation hierarchy (low-level details)
class NotificationChannel(ABC):
    """How to send."""
    
    @abstractmethod
    def send_message(self, message: str, recipient: str) -> bool:
        pass

class EmailChannel(NotificationChannel):
    def send_message(self, message: str, recipient: str) -> bool:
        print(f"📧 Email to {recipient}: {message}")
        return True

class SmsChannel(NotificationChannel):
    def send_message(self, message: str, recipient: str) -> bool:
        print(f"📱 SMS to {recipient}: {message}")
        return True

class PushChannel(NotificationChannel):
    def send_message(self, message: str, recipient: str) -> bool:
        print(f"🔔 Push to {recipient}: {message}")
        return True

# Abstraction hierarchy (what client uses)
class Notification(ABC):
    """What to send."""
    
    def __init__(self, channel: NotificationChannel):
        self.channel = channel
    
    @abstractmethod
    def notify(self, recipient: str) -> bool:
        pass

class TextNotification(Notification):
    def __init__(self, channel: NotificationChannel, content: str):
        super().__init__(channel)
        self.content = content
    
    def notify(self, recipient: str) -> bool:
        return self.channel.send_message(self.content, recipient)

class HtmlNotification(Notification):
    def __init__(self, channel: NotificationChannel, content: str):
        super().__init__(channel)
        self.html_content = content
    
    def notify(self, recipient: str) -> bool:
        plain_text = self._strip_html(self.html_content)
        return self.channel.send_message(plain_text, recipient)
    
    def _strip_html(self, html: str) -> str:
        # Simplified; use BeautifulSoup or html2text in production
        import re
        return re.sub(r'<[^>]+>', '', html)

# Usage: Independent variation
email_channel = EmailChannel()
sms_channel = SmsChannel()

text_email = TextNotification(email_channel, "Hello via email")
text_email.notify("user@example.com")

html_sms = HtmlNotification(sms_channel, "<b>Important!</b> SMS update")
html_sms.notify("+1234567890")

# Add new channel—no new Notification subclasses needed!
push_channel = PushChannel()
text_push = TextNotification(push_channel, "Notification")
text_push.notify("device-id")
```

### Pythonic Alternatives

**1. Composition Over Inheritance** (already shown above):
Bridge is the composition approach. Preferred.

**2. Mixins** (for cross-cutting concerns):
```python
class TextFormattingMixin:
    def format(self) -> str:
        return self.content

class HtmlFormattingMixin:
    def format(self) -> str:
        return self._strip_html(self.html_content)

class EmailChannelMixin:
    def send(self, message: str) -> bool:
        return self.channel.send_message(message, self.recipient)

class TextEmailNotification(TextFormattingMixin, EmailChannelMixin):
    pass
```

**3. Strategy Pattern** (similar, but used for algorithms):
```python
class FormattingStrategy(Protocol):
    def format(self, content: str) -> str:
        ...

class TextFormatter:
    def format(self, content: str) -> str:
        return content

class HtmlFormatter:
    def format(self, content: str) -> str:
        return self._strip_html(content)

class FlexibleNotification:
    def __init__(self, channel: NotificationChannel, formatter: FormattingStrategy):
        self.channel = channel
        self.formatter = formatter
```

### Tradeoffs, Anti-Patterns, Thread-Safety

| Aspect | Notes |
|--------|-------|
| **Complexity** | Bridge adds indirection. Use only when you truly have two axes of variation. |
| **Over-Engineering** | Don't use Bridge for simple single-hierarchy problems. |
| **Thread-Safety** | Each channel implementation should be thread-safe. Bridge doesn't enforce it. |
| **Anti-Pattern: Leaky Abstraction** | Don't expose channel-specific details in the Notification interface. |
| **Performance** | Virtual method calls (abstraction + implementation) = slight call overhead. Negligible. |

### Similar Patterns Differentiation

| Pattern | Structure | Purpose |
|---------|-----------|---------|
| **Bridge** | Two hierarchies (abstraction + implementation) | Decouple for independent variation |
| **Adapter** | Wrapper around incompatible class | Make interfaces compatible |
| **Strategy** | Strategy object passed to context | Select algorithm at runtime |
| **Composite** | Tree of objects (all same type) | Treat container and leaf uniformly |

### ELI10

Imagine a teacher (abstraction) can teach math or English (implementations). The teacher doesn't change; the subject does. A student learns math from "the teacher," not "the math teacher" or "the English teacher."

### Interview Recognition & Derivation

**Recognizing Bridge**:
- "We have N channels and M formats."
- "Adding new channels shouldn't require new format classes."
- "Abstraction and implementation should evolve independently."

**How to Derive It**:
1. Identify the two axes of variation (e.g., channel type + message format).
2. Create separate hierarchies for each.
3. Compose them: abstraction holds a reference to implementation.

### Production Use Cases

```python
from enum import Enum

class VisualizationDevice(NotificationChannel):
    """Example: render charts on different devices."""
    pass

class BrowserDevice(VisualizationDevice):
    def send_message(self, message: str, recipient: str) -> bool:
        print(f"🌐 Browser {recipient}: {message}")
        return True

class MobileDevice(VisualizationDevice):
    def send_message(self, message: str, recipient: str) -> bool:
        print(f"📱 Mobile {recipient}: {message}")
        return True

class ChartNotification(Notification):
    def __init__(self, device: VisualizationDevice, chart_data: dict):
        super().__init__(device)
        self.chart_data = chart_data
    
    def notify(self, recipient: str) -> bool:
        chart_str = self._render_chart(self.chart_data)
        return self.channel.send_message(chart_str, recipient)
    
    def _render_chart(self, data: dict) -> str:
        return f"Chart: {data}"

# Usage
browser = BrowserDevice()
mobile = MobileDevice()

chart_notify_browser = ChartNotification(browser, {"sales": [100, 200, 300]})
chart_notify_browser.notify("user1")

chart_notify_mobile = ChartNotification(mobile, {"sales": [100, 200, 300]})
chart_notify_mobile.notify("user2")
```

---

## 3. Composite Pattern

### The Problem

You're building a file system. Files have names and sizes. Directories contain files and other directories.

**Naive Approach** (Treating them differently):

```python
class File:
    def get_size(self) -> int:
        return self.size

class Directory:
    def get_total_size(self) -> int:
        total = 0
        for item in self.items:
            if isinstance(item, File):
                total += item.get_size()
            elif isinstance(item, Directory):
                total += item.get_total_size()  # Recursive, but client must handle this
        return total

# Client code is messy
if isinstance(obj, File):
    size = obj.get_size()
else:
    size = obj.get_total_size()
```

**Problem**: Client must know different interfaces for File vs. Directory. Not scalable.

### Real-World Analogy

A file system is a tree: files are leaves, directories are branches. Yet, both respond to `get_size()` the same way (uniform interface).

### Intuition-First Explanation

**Evolution**:
1. **Bad**: Different methods for leaves (files) and composites (directories).
2. **Better**: Duck typing—make both respond to the same interface.
3. **Good**: Composite pattern—treat leaves and composites uniformly.

Composite lets you compose objects into tree structures and treat individual objects and compositions uniformly.

### ASCII Structure Diagram

```
Component (interface)
    │
    ├─ Leaf (File)        ← No children
    │   └─ get_size()
    │
    └─ Composite (Directory)  ← Can have children
        ├─ get_size() [aggregates children]
        ├─ add(child)
        ├─ remove(child)
        └─ items: list[Component]

Usage: Works recursively.
dir.add(File)
dir.add(Directory)  ← Can nest infinitely
```

### Full Python Implementation

```python
from abc import ABC, abstractmethod
from typing import Protocol

# Component (common interface)
class FileSystemObject(ABC):
    def __init__(self, name: str):
        self.name = name
    
    @abstractmethod
    def get_size(self) -> int:
        """Get total size (recursive for composites)."""
        pass
    
    @abstractmethod
    def display(self, indent: int = 0) -> None:
        """Display tree structure."""
        pass

# Leaf
class File(FileSystemObject):
    def __init__(self, name: str, size: int):
        super().__init__(name)
        self._size = size
    
    def get_size(self) -> int:
        return self._size
    
    def display(self, indent: int = 0) -> None:
        print("  " * indent + f"📄 {self.name} ({self._size} bytes)")

# Composite
class Directory(FileSystemObject):
    def __init__(self, name: str):
        super().__init__(name)
        self.children: list[FileSystemObject] = []
    
    def add(self, obj: FileSystemObject) -> None:
        self.children.append(obj)
    
    def remove(self, obj: FileSystemObject) -> None:
        self.children.remove(obj)
    
    def get_size(self) -> int:
        """Recursively sum children."""
        return sum(child.get_size() for child in self.children)
    
    def display(self, indent: int = 0) -> None:
        print("  " * indent + f"📁 {self.name}/")
        for child in self.children:
            child.display(indent + 1)

# Usage: Uniform interface
root = Directory("root")
home_dir = Directory("home")
user_dir = Directory("user")

file1 = File("document.txt", 1024)
file2 = File("image.png", 2048)
file3 = File("code.py", 512)

user_dir.add(file1)
user_dir.add(file3)

home_dir.add(user_dir)

root.add(home_dir)
root.add(file2)

# Uniform interface: works for both files and directories
print(f"Total size: {root.get_size()} bytes")  # 3584 bytes
root.display()

# ✓ Output:
# Total size: 3584 bytes
# 📁 root/
#   📁 home/
#     📁 user/
#       📄 document.txt (1024 bytes)
#       📄 code.py (512 bytes)
#   📄 image.png (2048 bytes)
```

**Iteration and Search**:

```python
class Directory(FileSystemObject):
    # ... previous code ...
    
    def find_files_by_extension(self, ext: str) -> list[File]:
        """Find all files with extension (recursive)."""
        results = []
        for child in self.children:
            if isinstance(child, File):
                if child.name.endswith(ext):
                    results.append(child)
            elif isinstance(child, Directory):
                results.extend(child.find_files_by_extension(ext))
        return results
    
    def __iter__(self):
        """Make directory iterable (depth-first)."""
        yield self
        for child in self.children:
            if isinstance(child, Directory):
                yield from child
            else:
                yield child

# Usage
py_files = root.find_files_by_extension(".py")
for obj in root:
    print(obj.name)
```

### Pythonic Alternatives

**1. Generator-based Traversal** (avoids storing structure):
```python
def walk_directory(path: str):
    """Python's os.walk is a generator-based composite traverse."""
    import os
    for dirpath, dirnames, filenames in os.walk(path):
        for filename in filenames:
            yield os.path.join(dirpath, filename)
```

**2. Dataclass Tree** (simpler when no behavior needed):
```python
from dataclasses import dataclass

@dataclass
class TreeNode:
    name: str
    size: int = 0
    children: list['TreeNode'] = None
    
    def __post_init__(self):
        if self.children is None:
            self.children = []
    
    def get_size(self) -> int:
        return self.size + sum(child.get_size() for child in self.children)
```

**3. Generic Tree** (reusable structure):
```python
from typing import TypeVar, Generic

T = TypeVar('T')

class TreeNode(Generic[T]):
    def __init__(self, value: T):
        self.value = value
        self.children: list['TreeNode[T]'] = []
    
    def add(self, child: 'TreeNode[T]') -> None:
        self.children.append(child)
    
    def traverse(self) -> list[T]:
        results = [self.value]
        for child in self.children:
            results.extend(child.traverse())
        return results
```

### Tradeoffs, Anti-Patterns, Thread-Safety

| Aspect | Notes |
|--------|-------|
| **Simplicity** | Client code becomes much simpler (no type checks). |
| **Performance** | Recursive traversal can be slow for deep trees. Use iterators. |
| **Memory** | Stores entire tree in memory. For large trees, consider lazy loading. |
| **Type Safety** | Use `isinstance()` checks when you need leaf-specific behavior. It's OK. |
| **Thread-Safety** | Tree modifications must be synchronized if accessed from multiple threads. |
| **Anti-Pattern: Type Checking Everywhere** | If you're checking `isinstance()` constantly, Composite may not be the right choice. |

### Similar Patterns Differentiation

| Pattern | Structure | Behavior |
|---------|-----------|----------|
| **Composite** | Tree (leaves + nodes) | Uniform treatment, recursive |
| **Adapter** | Linear (one wraps one) | Translates interfaces |
| **Decorator** | Linear (wraps and adds) | Adds behavior dynamically |
| **Proxy** | Linear (controls access) | Manages access, not necessarily recursive |

### ELI10

A folder in your computer can contain files AND other folders. You can get the total size of a folder (which includes everything inside). You don't think about "folder size vs. file size"—both are just objects in the tree.

### Interview Recognition & Derivation

**Recognizing Composite**:
- "We have a tree structure."
- "Leaves and branches need to be treated uniformly."
- "We need to recursively aggregate/compute properties."

**How to Derive It**:
1. Identify the component interface (what both leaves and composites must support).
2. Implement leaves (no children).
3. Implement composites (hold children, delegate/aggregate).
4. Client uses the common interface.

### Production Use Cases

```python
# Real-world: Organization hierarchy (employees)
class Employee(FileSystemObject):
    def __init__(self, name: str, salary: float):
        super().__init__(name)
        self.salary = salary
    
    def get_size(self) -> int:
        """Return salary (for demonstration)."""
        return int(self.salary)
    
    def display(self, indent: int = 0) -> None:
        print("  " * indent + f"👤 {self.name} (${self.salary})")

class Department(FileSystemObject):
    def __init__(self, name: str):
        super().__init__(name)
        self.members: list[FileSystemObject] = []
    
    def add(self, member: FileSystemObject) -> None:
        self.members.append(member)
    
    def get_size(self) -> int:
        """Total department budget."""
        return sum(member.get_size() for member in self.members)
    
    def display(self, indent: int = 0) -> None:
        print("  " * indent + f"🏢 {self.name}")
        for member in self.members:
            member.display(indent + 1)

# Usage
ceo = Employee("Alice", 200000)
dev_lead = Employee("Bob", 150000)
junior_dev = Employee("Carol", 80000)

dev_dept = Department("Engineering")
dev_dept.add(dev_lead)
dev_dept.add(junior_dev)

hr_person = Employee("Diana", 70000)
hr_dept = Department("HR")
hr_dept.add(hr_person)

company = Department("ACME Corp")
company.add(ceo)
company.add(dev_dept)
company.add(hr_dept)

print(f"Total payroll: ${company.get_size()}")  # 500000
company.display()
```

---

## 4. Decorator Pattern

### The Problem

You're building a coffee shop app. You have a basic `Coffee` costing $3. Customers can add:
- Milk (+$0.50)
- Chocolate (+$0.75)
- Whipped cream (+$1.00)

**Naive Approach** (Combinatorial Explosion):

```python
# ❌ 2^3 = 8 coffee classes needed!
class CoffeePlain:
    def cost(self) -> float:
        return 3.0

class CoffeeWithMilk:
    def cost(self) -> float:
        return 3.0 + 0.50

class CoffeeWithMilkAndChocolate:
    def cost(self) -> float:
        return 3.0 + 0.50 + 0.75

# Adding a new topping? Redo the grid. Unmaintainable.
```

### Real-World Analogy

Putting on clothes: T-shirt (base), then a jacket (decoration), then a hat (more decoration). Each layer adds functionality without changing the original.

### Intuition-First Explanation

**Evolution**:
1. **Bad**: Create a class for every combination.
2. **Better**: Use inheritance (but creates rigid hierarchies).
3. **Good**: Decorator—wrap objects dynamically to add behavior.

Decorator adds responsibilities to objects dynamically, offering a flexible alternative to subclassing.

### ASCII Structure Diagram

```
Component (interface)
    │
    ├─ ConcreteComponent (Coffee)
    │
    └─ Decorator (abstract, implements Component)
        ├─ ConcreteDecoratorA (MilkDecorator)
        │   └─ component: Component
        ├─ ConcreteDecoratorB (ChocolateDecorator)
        │   └─ component: Component
        └─ ConcreteDecoratorC (WhippedCreamDecorator)
            └─ component: Component

Usage: Wrapping/stacking
coffee = Coffee()
coffee = MilkDecorator(coffee)
coffee = ChocolateDecorator(coffee)
cost = coffee.cost()  # $4.25
```

### Full Python Implementation

**Class-Based Decorators** (traditional):

```python
from abc import ABC, abstractmethod

# Component interface
class Coffee(ABC):
    @abstractmethod
    def cost(self) -> float:
        pass
    
    @abstractmethod
    def description(self) -> str:
        pass

# Concrete component
class SimpleCoffee(Coffee):
    def cost(self) -> float:
        return 3.0
    
    def description(self) -> str:
        return "Coffee"

# Abstract decorator (implements Coffee, wraps Coffee)
class CoffeeDecorator(Coffee):
    def __init__(self, coffee: Coffee):
        self.coffee = coffee
    
    def cost(self) -> float:
        return self.coffee.cost()
    
    def description(self) -> str:
        return self.coffee.description()

# Concrete decorators
class MilkDecorator(CoffeeDecorator):
    def cost(self) -> float:
        return self.coffee.cost() + 0.50
    
    def description(self) -> str:
        return self.coffee.description() + ", milk"

class ChocolateDecorator(CoffeeDecorator):
    def cost(self) -> float:
        return self.coffee.cost() + 0.75
    
    def description(self) -> str:
        return self.coffee.description() + ", chocolate"

class WhippedCreamDecorator(CoffeeDecorator):
    def cost(self) -> float:
        return self.coffee.cost() + 1.00
    
    def description(self) -> str:
        return self.coffee.description() + ", whipped cream"

# Usage
coffee = SimpleCoffee()
print(f"Cost: ${coffee.cost()}, Description: {coffee.description()}")
# Output: Cost: $3.0, Description: Coffee

coffee = MilkDecorator(coffee)
print(f"Cost: ${coffee.cost()}, Description: {coffee.description()}")
# Output: Cost: $3.5, Description: Coffee, milk

coffee = ChocolateDecorator(coffee)
print(f"Cost: ${coffee.cost()}, Description: {coffee.description()}")
# Output: Cost: $4.25, Description: Coffee, milk, chocolate

coffee = WhippedCreamDecorator(coffee)
print(f"Cost: ${coffee.cost()}, Description: {coffee.description()}")
# Output: Cost: $5.25, Description: Coffee, milk, chocolate, whipped cream
```

**Function-Based Decorators** (Python idiom):

```python
from functools import wraps
from typing import Callable

# Function decorator for adding logging
def log_calls(func: Callable) -> Callable:
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"→ Calling {func.__name__} with args={args}, kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"← {func.__name__} returned {result}")
        return result
    return wrapper

# Function decorator for timing
def timeit(func: Callable) -> Callable:
    @wraps(func)
    def wrapper(*args, **kwargs):
        import time
        start = time.time()
        result = func(*args, **kwargs)
        elapsed = time.time() - start
        print(f"⏱ {func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

# Function decorator for caching
def memoize(func: Callable) -> Callable:
    cache = {}
    @wraps(func)
    def wrapper(*args, **kwargs):
        key = (args, tuple(kwargs.items()))
        if key not in cache:
            cache[key] = func(*args, **kwargs)
            print(f"💾 Cached {func.__name__}({args})")
        else:
            print(f"♻ Using cache for {func.__name__}({args})")
        return cache[key]
    return wrapper

# Usage
@log_calls
@timeit
def expensive_operation(n: int) -> int:
    import time
    time.sleep(0.1)
    return n ** 2

result = expensive_operation(5)
# Output:
# → Calling expensive_operation with args=(5,), kwargs={}
# ⏱ expensive_operation took 0.1005s
# ← expensive_operation returned 25

@memoize
def fibonacci(n: int) -> int:
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

fib_5 = fibonacci(5)  # Computes with memoization
```

**Class Decorators** (decorate methods):

```python
class AuthDecorator:
    """Adds authentication check to methods."""
    
    def __init__(self, user_role: str = None):
        self.user_role = user_role
    
    def __call__(self, func: Callable) -> Callable:
        @wraps(func)
        def wrapper(*args, **kwargs):
            if self.user_role != "admin":
                raise PermissionError(f"User {self.user_role} not authorized")
            return func(*args, **kwargs)
        return wrapper

@AuthDecorator(user_role="admin")
def delete_user(user_id: int) -> None:
    print(f"Deleting user {user_id}")

delete_user(123)  # ✓ Works

class RateLimitDecorator:
    """Limit function calls."""
    
    def __init__(self, max_calls: int, time_window: int):
        self.max_calls = max_calls
        self.time_window = time_window
        self.call_times = []
    
    def __call__(self, func: Callable) -> Callable:
        @wraps(func)
        def wrapper(*args, **kwargs):
            import time
            now = time.time()
            # Remove old calls outside the window
            self.call_times = [t for t in self.call_times if now - t < self.time_window]
            
            if len(self.call_times) >= self.max_calls:
                raise RuntimeError(f"Rate limit exceeded: {self.max_calls} calls per {self.time_window}s")
            
            self.call_times.append(now)
            return func(*args, **kwargs)
        return wrapper

@RateLimitDecorator(max_calls=3, time_window=10)
def api_endpoint() -> str:
    return "Success"

# Can call 3 times per 10 seconds
api_endpoint()  # ✓
api_endpoint()  # ✓
api_endpoint()  # ✓
api_endpoint()  # ❌ RateLimitError
```

### Pythonic Alternatives

**1. Context Managers** (for scoped behavior):
```python
from contextlib import contextmanager

@contextmanager
def log_time(operation: str):
    import time
    start = time.time()
    print(f"Starting {operation}")
    try:
        yield
    finally:
        elapsed = time.time() - start
        print(f"Finished {operation} in {elapsed:.4f}s")

# Usage
with log_time("database query"):
    # do something

# Output:
# Starting database query
# Finished database query in 0.0021s
```

**2. Descriptor Protocol** (for attribute access):
```python
class LoggedProperty:
    def __init__(self, func):
        self.func = func
    
    def __get__(self, obj, objtype=None):
        print(f"Getting {self.func.__name__}")
        return self.func(obj)

class MyClass:
    @LoggedProperty
    def name(self):
        return "Alice"

obj = MyClass()
print(obj.name)  # Output: Getting name
                 #         Alice
```

**3. Aspect-Oriented Programming** (with libraries):
```python
# Using aspectlib library
import aspectlib

def log_aspect(call_obj):
    print(f"Before: {call_obj}")
    return True

with aspectlib.weave('mymodule.function', log_aspect):
    # function calls are logged
    pass
```

### Tradeoffs, Anti-Patterns, Thread-Safety

| Aspect | Notes |
|--------|-------|
| **Flexibility** | Add behavior at runtime without changing classes. Excellent. |
| **Stacking** | Can wrap deeply. Be careful of performance. |
| **Debugging** | Multiple layers make stack traces harder to read. Use `__wrapped__` attribute. |
| **Type Checking** | Decorators can break type hints. Use type-correct signatures. |
| **Thread-Safety** | If decorators use mutable state (like caches), synchronize access. |
| **Anti-Pattern: Decorator Hell** | Don't stack too many decorators. Consider composition. |
| **Anti-Pattern: Side Effects in Decorators** | Don't do I/O or have side effects in decorator definitions. Keep pure. |

### Similar Patterns Differentiation

| Pattern | Purpose | Application |
|---------|---------|-------------|
| **Decorator** | Add behavior dynamically, at runtime | Logging, caching, validation |
| **Adapter** | Make incompatible interfaces work | Third-party integrations |
| **Proxy** | Control access to another object | Lazy loading, caching, auth |
| **Strategy** | Select algorithm at runtime | Algorithm switching |

### ELI10

Imagine wrapping a gift box in wrapping paper. The box's contents don't change, but you've added wrapping (decoration). You can add more wrapping, bows, ribbons—all without changing what's inside.

### Interview Recognition & Derivation

**Recognizing Decorator**:
- "Add logging/timing/caching to all methods without modifying them."
- "Dynamically add features."
- "Avoid combinatorial explosion of subclasses."

**How to Derive It**:
1. Identify the component (what you want to decorate).
2. Create a decorator that wraps it (composition, not inheritance).
3. Decorator implements the same interface as the component.
4. Decorator forwards to the component and adds behavior.

### Production Use Cases

```python
# Real-world: Logging, caching, and timing for database queries
from functools import wraps
from typing import TypeVar, Callable, Any

T = TypeVar('T')

def db_transaction(func: Callable[..., T]) -> Callable[..., T]:
    """Wrap function in database transaction."""
    @wraps(func)
    def wrapper(*args, **kwargs) -> T:
        # Begin transaction
        print("BEGIN TRANSACTION")
        try:
            result = func(*args, **kwargs)
            print("COMMIT")
            return result
        except Exception as e:
            print("ROLLBACK")
            raise

    return wrapper

def cache_result(ttl: int = 3600):
    """Cache function result for TTL seconds."""
    def decorator(func: Callable[..., T]) -> Callable[..., T]:
        cache = {}
        cache_time = {}
        
        @wraps(func)
        def wrapper(*args, **kwargs) -> T:
            import time
            key = (args, tuple(kwargs.items()))
            now = time.time()
            
            if key in cache and now - cache_time[key] < ttl:
                print(f"♻ Cache hit: {func.__name__}")
                return cache[key]
            
            print(f"→ Computing: {func.__name__}")
            result = func(*args, **kwargs)
            cache[key] = result
            cache_time[key] = now
            return result
        
        return wrapper
    
    return decorator

@db_transaction
@cache_result(ttl=60)
def get_user(user_id: int) -> dict:
    import time
    time.sleep(0.1)  # Simulate DB query
    return {"id": user_id, "name": f"User {user_id}"}

# Usage
user = get_user(1)  # Computes, caches, wraps in transaction
user = get_user(1)  # Uses cache
```

---

## 5. Facade Pattern

### The Problem

You're building an order processing system. Several subsystems are involved:
- **InventoryService**: Check stock, reserve items.
- **PaymentService**: Process payments, handle refunds.
- **ShippingService**: Calculate shipping, schedule delivery.

**Naive Approach** (Client handles all):

```python
# ❌ Client must coordinate all subsystems
inventory.reserve_item("SKU-123", 2)
if not inventory.is_available("SKU-123", 2):
    print("Out of stock")
    raise

payment.charge_card(card, 100.0)
if payment.last_status != "success":
    inventory.release_item("SKU-123", 2)
    raise

shipping.calculate_cost("NYC")
shipping.schedule_delivery("NYC", "2-day")

# Messy. Client knows too much.
```

### Real-World Analogy

A travel agent handles flights, hotels, and car rentals. You just tell the agent your destination; they coordinate everything.

### Intuition-First Explanation

**Evolution**:
1. **Bad**: Client orchestrates all subsystems directly (tight coupling).
2. **Better**: Add helper methods (but ad-hoc).
3. **Good**: Facade—single entry point that coordinates subsystems.

Facade provides a unified, simplified interface to a set of interfaces in a subsystem.

### ASCII Structure Diagram

```
Client
  │
  └─► Facade (unified interface)
       │
       ├─► SubsystemA (Inventory)
       ├─► SubsystemB (Payment)
       └─► SubsystemC (Shipping)

Facade hides complexity. Client communicates with one object.
```

### Full Python Implementation

```python
from dataclasses import dataclass
from typing import Protocol
from enum import Enum

# Subsystems

@dataclass
class InventoryItem:
    sku: str
    quantity: int
    reserved: int = 0

class InventoryService:
    def __init__(self):
        self.items = {"SKU-123": InventoryItem("SKU-123", 100)}
    
    def reserve_item(self, sku: str, quantity: int) -> bool:
        if sku not in self.items:
            return False
        item = self.items[sku]
        if item.quantity - item.reserved < quantity:
            return False
        item.reserved += quantity
        return True
    
    def release_item(self, sku: str, quantity: int) -> bool:
        if sku in self.items:
            self.items[sku].reserved = max(0, self.items[sku].reserved - quantity)
            return True
        return False

class PaymentStatus(Enum):
    PENDING = "pending"
    SUCCESS = "success"
    FAILED = "failed"

@dataclass
class Payment:
    amount: float
    status: PaymentStatus

class PaymentService:
    def __init__(self):
        self.payments: list[Payment] = []
    
    def charge_card(self, card_token: str, amount: float) -> bool:
        # Simulate payment processing
        payment = Payment(amount, PaymentStatus.SUCCESS)
        self.payments.append(payment)
        return payment.status == PaymentStatus.SUCCESS
    
    def refund(self, amount: float) -> bool:
        payment = Payment(amount, PaymentStatus.SUCCESS)
        self.payments.append(payment)
        return True

@dataclass
class Shipment:
    destination: str
    cost: float
    method: str  # "2-day", "overnight", etc.

class ShippingService:
    def __init__(self):
        self.rates = {"NYC": 5.00, "LA": 8.00, "Chicago": 6.00}
    
    def calculate_shipping_cost(self, destination: str) -> float:
        return self.rates.get(destination, 10.00)
    
    def schedule_delivery(self, destination: str, method: str) -> Shipment:
        cost = self.calculate_shipping_cost(destination)
        return Shipment(destination, cost, method)

# ===== FACADE =====

@dataclass
class OrderItem:
    sku: str
    quantity: int
    price_per_unit: float

@dataclass
class Order:
    order_id: str
    items: list[OrderItem]
    status: str
    total: float

class OrderFacade:
    """Simplified interface for order processing."""
    
    def __init__(self):
        self.inventory = InventoryService()
        self.payment = PaymentService()
        self.shipping = ShippingService()
        self.orders: dict[str, Order] = {}
    
    def place_order(
        self,
        order_id: str,
        items: list[OrderItem],
        card_token: str,
        destination: str,
        shipping_method: str = "standard"
    ) -> Order:
        """
        Single method to place an order.
        Coordinates inventory, payment, and shipping.
        """
        
        # Step 1: Reserve inventory
        for item in items:
            if not self.inventory.reserve_item(item.sku, item.quantity):
                raise ValueError(f"Item {item.sku} not available in requested quantity")
        
        # Step 2: Calculate total
        subtotal = sum(item.price_per_unit * item.quantity for item in items)
        shipping_cost = self.shipping.calculate_shipping_cost(destination)
        total = subtotal + shipping_cost
        
        # Step 3: Process payment
        if not self.payment.charge_card(card_token, total):
            # Rollback: release inventory
            for item in items:
                self.inventory.release_item(item.sku, item.quantity)
            raise RuntimeError("Payment failed")
        
        # Step 4: Schedule shipping
        shipment = self.shipping.schedule_delivery(destination, shipping_method)
        
        # Step 5: Create order
        order = Order(
            order_id=order_id,
            items=items,
            status="confirmed",
            total=total
        )
        self.orders[order_id] = order
        
        print(f"✓ Order {order_id} placed successfully")
        print(f"  Items: {[f'{item.sku}×{item.quantity}' for item in items]}")
        print(f"  Total: ${total:.2f}")
        print(f"  Shipping: {shipping_method} to {destination} (${shipping_cost:.2f})")
        
        return order

# Usage
facade = OrderFacade()

items = [
    OrderItem("SKU-123", 2, 50.0),
]

try:
    order = facade.place_order(
        order_id="ORD-001",
        items=items,
        card_token="card_abc123",
        destination="NYC",
        shipping_method="2-day"
    )
except Exception as e:
    print(f"❌ Order failed: {e}")

# ✓ Output:
# ✓ Order ORD-001 placed successfully
#   Items: ['SKU-123×2']
#   Total: $105.00
#   Shipping: 2-day to NYC ($5.00)
```

### Pythonic Alternatives

**1. Class Methods** (simpler facade):
```python
class OrderService:
    @classmethod
    def create_order(cls, order_data: dict) -> Order:
        """Factory method as simplified facade."""
        inventory = InventoryService()
        payment = PaymentService()
        # ... orchestration
        return Order(...)
```

**2. Builder Pattern** (fluent interface):
```python
class OrderBuilder:
    def __init__(self):
        self.order = Order(...)
    
    def with_items(self, items: list) -> 'OrderBuilder':
        self.order.items = items
        return self
    
    def with_shipping(self, destination: str) -> 'OrderBuilder':
        self.order.destination = destination
        return self
    
    def build(self) -> Order:
        return self.order

# Usage
order = (OrderBuilder()
    .with_items([...])
    .with_shipping("NYC")
    .build())
```

**3. Dependency Injection** (explicit subsystems):
```python
class OrderFacade:
    def __init__(
        self,
        inventory: InventoryService,
        payment: PaymentService,
        shipping: ShippingService
    ):
        self.inventory = inventory
        self.payment = payment
        self.shipping = shipping
    
    def place_order(self, ...):
        # Same logic, but subsystems are injected
        pass
```

### Tradeoffs, Anti-Patterns, Thread-Safety

| Aspect | Notes |
|--------|-------|
| **Complexity Hiding** | Facade hides complexity, but doesn't eliminate it. Good for consumer simplicity. |
| **Flexibility** | Clients can still access subsystems directly if needed. Facade is optional. |
| **Testing** | Facade can be mocked easily. Subsystems can be mocked independently. |
| **Over-Simplification** | Don't hide too much. Clients should understand what happens. |
| **Thread-Safety** | Each subsystem must be thread-safe. Facade doesn't add thread-safety. |
| **Anti-Pattern: God Facade** | Don't put all orchestration in one facade. Keep it focused. |

### Similar Patterns Differentiation

| Pattern | Purpose | Scope |
|---------|---------|-------|
| **Facade** | Simplify subsystem interface | Many subsystems → one interface |
| **Adapter** | Make incompatible interfaces compatible | One component → one adapter |
| **Bridge** | Decouple abstraction from implementation | Two hierarchies vary independently |
| **Proxy** | Control access to one object | One object + one proxy |

### ELI10

Imagine a restaurant. You don't need to know how the kitchen works (subsystems: grill, prep station, fryer). You just tell the waiter your order, and they coordinate everything.

### Interview Recognition & Derivation

**Recognizing Facade**:
- "We have a complex system with many subsystems."
- "Clients shouldn't know internal details."
- "We want to simplify the public API."

**How to Derive It**:
1. Identify the subsystems.
2. Identify common workflows (e.g., "place order").
3. Create a facade class with methods for each workflow.
4. Facade orchestrates subsystems; client uses facade.

### Production Use Cases

```python
# Real-world: Database connection pool facade
from typing import Any

class DatabaseFacade:
    """Simplify database operations."""
    
    def __init__(self, db_url: str):
        self.connection_pool = ConnectionPool(db_url)
        self.query_builder = QueryBuilder()
        self.transaction_manager = TransactionManager(self.connection_pool)
    
    def execute_query(self, sql: str, params: dict = None) -> list[dict]:
        """Execute a query, handle connection pooling."""
        conn = self.connection_pool.get_connection()
        try:
            cursor = conn.cursor()
            cursor.execute(sql, params or {})
            return cursor.fetchall()
        finally:
            self.connection_pool.return_connection(conn)
    
    def with_transaction(self, func):
        """Execute function in a transaction."""
        return self.transaction_manager.run(func)

# Usage
db = DatabaseFacade("postgresql://...")
results = db.execute_query("SELECT * FROM users WHERE id = ?", {"id": 1})
```

---

## 6. Flyweight Pattern

### The Problem

You're building a game with a map of 1,000,000 tiles. Each tile has:
- Position (x, y) — mutable, unique per tile.
- Terrain type (grass, water, mountain) — immutable, shared.
- Sprite texture — large file, shared.

**Naive Approach** (Each Tile Stores Everything):

```python
# ❌ 1,000,000 tiles × 100 KB per tile = 100 GB memory!
class Tile:
    def __init__(self, x: int, y: int, terrain: str, sprite_data: bytes):
        self.x = x
        self.y = y
        self.terrain = terrain  # "grass", "water", "mountain"
        self.sprite_data = sprite_data  # Large image data

# Memory explosion
tiles = [Tile(x, y, "grass", load_sprite("grass.png")) for x in range(1000) for y in range(1000)]
```

### Real-World Analogy

In a book with 1,000 pages and 100 unique fonts, you don't store all 100 font files in each page. You store them once, and each page references them.

### Intuition-First Explanation

**Evolution**:
1. **Bad**: Store all state (mutable + immutable) in each object.
2. **Better**: Separate mutable (extrinsic) from immutable (intrinsic) state.
3. **Good**: Flyweight—share immutable state; keep mutable state outside.

Flyweight shares common state (intrinsic) across many objects, storing unique state (extrinsic) separately.

### ASCII Structure Diagram

```
Flyweight (shared, immutable)
    │
    ─── Terrain (sprite, name, cost) ← Shared across all tiles

Extrinsic State (unique, mutable)
    │
    ─── Position (x, y) ← Unique per tile

Tile holds reference to Flyweight + its own extrinsic state.
```

### Full Python Implementation

```python
from typing import Dict, Tuple
from dataclasses import dataclass

# Flyweight: Shared, immutable state
@dataclass(frozen=True)  # Immutable
class TerrainFlyweight:
    terrain_type: str
    sprite_path: str
    movement_cost: int
    
    def render(self) -> str:
        emoji = {
            "grass": "🌾",
            "water": "💧",
            "mountain": "⛰️",
        }.get(self.terrain_type, "?")
        return emoji

# Flyweight factory (ensures sharing)
class TerrainFactory:
    """Singleton factory for terrain flyweights."""
    
    _flyweights: Dict[str, TerrainFlyweight] = {}
    
    @classmethod
    def get_terrain(cls, terrain_type: str) -> TerrainFlyweight:
        if terrain_type not in cls._flyweights:
            # Create once
            flyweight = TerrainFlyweight(
                terrain_type=terrain_type,
                sprite_path=f"sprites/{terrain_type}.png",
                movement_cost={"grass": 1, "water": 3, "mountain": 5}.get(terrain_type, 1)
            )
            cls._flyweights[terrain_type] = flyweight
            print(f"+ Created flyweight for '{terrain_type}'")
        else:
            print(f"♻ Reusing flyweight for '{terrain_type}'")
        
        return cls._flyweights[terrain_type]
    
    @classmethod
    def flyweight_count(cls) -> int:
        return len(cls._flyweights)

# Tile: Holds reference to flyweight + extrinsic state
@dataclass
class Tile:
    x: int
    y: int
    terrain_flyweight: TerrainFlyweight
    
    @property
    def terrain_type(self) -> str:
        """Access shared state through flyweight."""
        return self.terrain_flyweight.terrain_type
    
    @property
    def movement_cost(self) -> int:
        """Access shared state through flyweight."""
        return self.terrain_flyweight.movement_cost
    
    def render(self) -> str:
        """Render tile using flyweight."""
        return self.terrain_flyweight.render()

# Game map
class GameMap:
    def __init__(self, width: int, height: int):
        self.width = width
        self.height = height
        self.tiles: Dict[Tuple[int, int], Tile] = {}
        self._build_map()
    
    def _build_map(self) -> None:
        import random
        for x in range(self.width):
            for y in range(self.height):
                terrain_type = random.choice(["grass", "water", "mountain"])
                flyweight = TerrainFactory.get_terrain(terrain_type)
                self.tiles[(x, y)] = Tile(x, y, flyweight)
    
    def get_tile(self, x: int, y: int) -> Tile:
        return self.tiles.get((x, y))
    
    def render(self) -> str:
        """Render map."""
        lines = []
        for y in range(self.height):
            line = ""
            for x in range(self.width):
                tile = self.get_tile(x, y)
                line += tile.render()
            lines.append(line)
        return "\n".join(lines)

# Usage
print("Creating 100×100 map (10,000 tiles)...")
game_map = GameMap(100, 100)

print(f"\n✓ Created {game_map.width * game_map.height} tiles")
print(f"✓ Using only {TerrainFactory.flyweight_count()} flyweight(s)")

print("\nSample map (10×10):")
small_map = GameMap(10, 10)
print(small_map.render())

# ✓ Output:
# + Created flyweight for 'grass'
# ♻ Reusing flyweight for 'grass'
# + Created flyweight for 'water'
# ♻ Reusing flyweight for 'water'
# + Created flyweight for 'mountain'
# ♻ Reusing flyweight for 'mountain'
# 
# ✓ Created 10000 tiles
# ✓ Using only 3 flyweight(s)
#
# Sample map (10×10):
# ⛰️🌾💧🌾⛰️💧🌾⛰️🌾🌾
# 💧🌾⛰️🌾💧⛰️🌾💧🌾⛰️
# ...
```

**Memory Optimization with `__slots__`**:

```python
# Reduce memory per Tile
@dataclass
class OptimizedTile:
    __slots__ = ('x', 'y', 'terrain_flyweight')
    
    x: int
    y: int
    terrain_flyweight: TerrainFlyweight

# Without __slots__: ~280 bytes per Tile
# With __slots__: ~56 bytes per Tile
# For 1M tiles: saves ~220 GB memory!
```

### Pythonic Alternatives

**1. Interning** (Python's string interning for small objects):
```python
# Python automatically interns small strings
a = "grass"
b = "grass"
print(a is b)  # True (same object in memory)

# For custom objects, implement __hash__ and use a set
class Terrain:
    _cache = {}
    
    def __new__(cls, terrain_type: str):
        if terrain_type not in cls._cache:
            instance = super().__new__(cls)
            cls._cache[terrain_type] = instance
        return cls._cache[terrain_type]
```

**2. Caching with functools**:
```python
from functools import lru_cache

@lru_cache(maxsize=128)
def get_terrain(terrain_type: str) -> TerrainFlyweight:
    return TerrainFlyweight(terrain_type, ...)

# Automatic memoization
```

**3. Weak References** (let garbage collector manage flyweights):
```python
import weakref

class WeakTerrainFactory:
    _flyweights = weakref.WeakValueDictionary()
    
    @classmethod
    def get_terrain(cls, terrain_type: str) -> TerrainFlyweight:
        if terrain_type not in cls._flyweights:
            flyweight = TerrainFlyweight(terrain_type, ...)
            cls._flyweights[terrain_type] = flyweight
        return cls._flyweights[terrain_type]
```

### Tradeoffs, Anti-Patterns, Thread-Safety

| Aspect | Notes |
|--------|-------|
| **Memory Savings** | Significant for large numbers of similar objects. Negligible for small object counts. |
| **Complexity** | Separating intrinsic/extrinsic state adds complexity. |
| **Thread-Safety** | Flyweights must be immutable and thread-safe. Use `frozen=True` with dataclass or `__slots__`. |
| **Immutability** | Flyweights must not be modified after creation. Use `@dataclass(frozen=True)`. |
| **Anti-Pattern: Shared Mutable State** | Never let flyweights hold mutable state. Use extrinsic state instead. |
| **Performance** | Flyweight lookup overhead vs. memory savings. Usually worth it for millions of objects. |

### Similar Patterns Differentiation

| Pattern | Approach | Use Case |
|---------|----------|----------|
| **Flyweight** | Share immutable state | Millions of similar objects |
| **Singleton** | One global instance | One unique object (logger, config) |
| **Pool Pattern** | Reuse objects (e.g., connection pool) | Expensive object creation |
| **Cache Pattern** | Store computed results | Expensive computation |

### ELI10

Imagine a library with 1,000 books all using 26 letters of the alphabet. You don't print the alphabet 1,000 times. You print it once and reference it in each book.

### Interview Recognition & Derivation

**Recognizing Flyweight**:
- "We're creating millions of similar objects."
- "Memory is a concern."
- "Much state is shared and immutable."

**How to Derive It**:
1. Identify immutable, shared state (intrinsic).
2. Identify mutable, unique state (extrinsic).
3. Create a flyweight class for intrinsic state.
4. Create a factory to ensure sharing.
5. Keep extrinsic state outside flyweight.

### Production Use Cases

```python
# Real-world: Web server handling thousands of concurrent requests
from enum import Enum

class HTTPStatus(Enum):
    """Immutable, shared status codes."""
    OK = (200, "OK")
    CREATED = (201, "Created")
    BAD_REQUEST = (400, "Bad Request")
    NOT_FOUND = (404, "Not Found")

class StatusFlyweight:
    """Shared immutable status information."""
    
    _cache = {}
    
    def __new__(cls, status: HTTPStatus):
        if status not in cls._cache:
            instance = super().__new__(cls)
            instance.code = status.value[0]
            instance.message = status.value[1]
            cls._cache[status] = instance
        return cls._cache[status]

class Response:
    """Request response with shared status flyweight."""
    
    __slots__ = ('body', 'status_flyweight', 'headers')
    
    def __init__(self, body: str, status: HTTPStatus, headers: dict = None):
        self.body = body
        self.status_flyweight = StatusFlyweight(status)
        self.headers = headers or {}
    
    def __str__(self) -> str:
        return f"HTTP {self.status_flyweight.code} {self.status_flyweight.message}\n{self.body}"

# Usage: 10,000 responses, 5 unique statuses
responses = [
    Response("OK", HTTPStatus.OK),
    Response("Created", HTTPStatus.CREATED),
    # All share the same flyweight objects
]
```

---

## 7. Proxy Pattern

### The Problem

You have a large image file (100 MB). Your UI loads 1,000 images. Loading all images upfront is slow.

**Naive Approach** (Load All Immediately):

```python
# ❌ Loads all images immediately—slow startup
class Image:
    def __init__(self, filename: str):
        self.data = load_image_file(filename)  # Slow!
    
    def display(self):
        render(self.data)

images = [Image(f"image_{i}.jpg") for i in range(1000)]  # Takes minutes
```

### Real-World Analogy

A college diploma is a proxy for your education. You don't need the actual diploma; showing it (the proxy) is proof enough.

### Intuition-First Explanation

**Evolution**:
1. **Bad**: Load everything immediately.
2. **Better**: Load on demand (lazy loading).
3. **Good**: Proxy—controls access to the real object, adding behavior (caching, lazy loading, access control).

Proxy provides a surrogate or placeholder for another object to control access to it.

### ASCII Structure Diagram

```
Subject (interface)
    │
    ├─ RealSubject (expensive/protected)
    │
    └─ Proxy (lightweight, controls access)
        │
        └─ subject: RealSubject (lazy-loaded)

Client uses Proxy as if it's the RealSubject.
```

### Full Python Implementation

**Lazy-Loading Proxy**:

```python
from abc import ABC, abstractmethod
from typing import Optional

# Subject interface
class Image(ABC):
    @abstractmethod
    def display(self) -> None:
        pass
    
    @abstractmethod
    def get_size(self) -> int:
        pass

# Real subject (expensive)
class RealImage(Image):
    def __init__(self, filename: str):
        self.filename = filename
        print(f"⏳ Loading image: {filename}")
        import time
        time.sleep(1)  # Simulate slow I/O
        self.data = f"Image data for {filename}"
    
    def display(self) -> None:
        print(f"🖼️  Displaying: {self.filename}")
    
    def get_size(self) -> int:
        return len(self.data)

# Proxy (lightweight)
class ImageProxy(Image):
    def __init__(self, filename: str):
        self.filename = filename
        self._real_image: Optional[RealImage] = None
    
    def _ensure_loaded(self) -> RealImage:
        """Lazy load the real image."""
        if self._real_image is None:
            self._real_image = RealImage(self.filename)
        return self._real_image
    
    def display(self) -> None:
        self._ensure_loaded().display()
    
    def get_size(self) -> int:
        return self._ensure_loaded().get_size()

# Usage
print("Creating proxy images...")
image1 = ImageProxy("large_image_1.jpg")
image2 = ImageProxy("large_image_2.jpg")
image3 = ImageProxy("large_image_3.jpg")
print("✓ Proxies created instantly (no loading yet)\n")

print("Displaying image 1...")
image1.display()  # ⏳ Loads now

print("\nDisplaying image 1 again...")
image1.display()  # ✓ No reload (cached)

print("\nDisplaying image 2...")
image2.display()  # ⏳ Loads now

# ✓ Output:
# Creating proxy images...
# ✓ Proxies created instantly (no loading yet)
#
# Displaying image 1...
# ⏳ Loading image: large_image_1.jpg
# 🖼️  Displaying: large_image_1.jpg
#
# Displaying image 1 again...
# 🖼️  Displaying: large_image_1.jpg
#
# Displaying image 2...
# ⏳ Loading image: large_image_2.jpg
# 🖼️  Displaying: large_image_2.jpg
```

**Caching Proxy**:

```python
from functools import lru_cache

class CachingProxy:
    """Proxy that caches method results."""
    
    def __init__(self, service):
        self.service = service
        self._cache = {}
    
    def __getattr__(self, name):
        # Intercept method calls
        if name.startswith('_'):
            return object.__getattribute__(self, name)
        
        attr = getattr(self.service, name)
        if callable(attr):
            def cached_call(*args, **kwargs):
                cache_key = (name, args, tuple(kwargs.items()))
                if cache_key not in self._cache:
                    self._cache[cache_key] = attr(*args, **kwargs)
                    print(f"💾 Cached: {name}{args}")
                else:
                    print(f"♻ Cache hit: {name}{args}")
                return self._cache[cache_key]
            return cached_call
        return attr

# Usage
class DataService:
    def fetch_user(self, user_id: int) -> dict:
        import time
        time.sleep(0.5)  # Simulate DB query
        return {"id": user_id, "name": f"User {user_id}"}

# Wrap with caching proxy
service = DataService()
cached_service = CachingProxy(service)

cached_service.fetch_user(1)  # Fetches
cached_service.fetch_user(1)  # Uses cache
cached_service.fetch_user(2)  # Fetches
```

**Access Control Proxy**:

```python
from typing import Protocol

class AuthService:
    def __init__(self, user_role: str):
        self.user_role = user_role

class ProtectedResource(Protocol):
    def read(self) -> str:
        ...
    
    def write(self, data: str) -> None:
        ...

class RealResource:
    def __init__(self, data: str):
        self._data = data
    
    def read(self) -> str:
        return self._data
    
    def write(self, data: str) -> None:
        self._data = data

class AccessControlProxy(ProtectedResource):
    """Proxy that enforces access control."""
    
    def __init__(self, resource: RealResource, auth: AuthService):
        self.resource = resource
        self.auth = auth
    
    def read(self) -> str:
        if self.auth.user_role in ["admin", "user"]:
            print(f"✓ {self.auth.user_role} allowed to read")
            return self.resource.read()
        raise PermissionError(f"{self.auth.user_role} cannot read")
    
    def write(self, data: str) -> None:
        if self.auth.user_role == "admin":
            print(f"✓ {self.auth.user_role} allowed to write")
            self.resource.write(data)
        else:
            raise PermissionError(f"{self.auth.user_role} cannot write")

# Usage
resource = RealResource("secret data")

admin_auth = AuthService("admin")
admin_proxy = AccessControlProxy(resource, admin_auth)
print(admin_proxy.read())  # ✓ Allowed
admin_proxy.write("new secret")  # ✓ Allowed

user_auth = AuthService("user")
user_proxy = AccessControlProxy(resource, user_auth)
print(user_proxy.read())  # ✓ Allowed
user_proxy.write("hack")  # ❌ PermissionError
```

**Virtual Proxy using `__getattr__`**:

```python
class SmartProxy:
    """Universal proxy using attribute interception."""
    
    def __init__(self, real_object_factory):
        self._real_object_factory = real_object_factory
        self._real_object = None
        self._access_count = 0
    
    def __getattr__(self, name):
        if self._real_object is None:
            print(f"🔨 Creating real object (lazy)")
            self._real_object = self._real_object_factory()
        
        self._access_count += 1
        print(f"📊 Access #{self._access_count}: {name}")
        
        attr = getattr(self._real_object, name)
        return attr

class ExpensiveObject:
    def __init__(self):
        print("⏳ ExpensiveObject initialized (slow)")
    
    def operation(self) -> str:
        return "Result"

# Usage
def create_expensive():
    import time
    time.sleep(1)
    return ExpensiveObject()

proxy = SmartProxy(create_expensive)
print("Proxy created (no real object yet)")
result = proxy.operation()  # Creates real object now
```

### Pythonic Alternatives

**1. Property Descriptors** (lazy loading):
```python
class LazyProperty:
    def __init__(self, func):
        self.func = func
        self.value = None
    
    def __get__(self, obj, objtype=None):
        if self.value is None:
            self.value = self.func(obj)
        return self.value

class Resource:
    @LazyProperty
    def expensive_data(self):
        print("Loading...")
        return "data"

res = Resource()
print(res.expensive_data)  # Lazy load
print(res.expensive_data)  # Cached
```

**2. Context Managers** (resource control):
```python
from contextlib import contextmanager

@contextmanager
def protected_resource(auth: AuthService):
    resource = RealResource()
    if auth.user_role != "admin":
        raise PermissionError
    try:
        yield resource
    finally:
        print("Resource cleanup")

# Usage
with protected_resource(AuthService("admin")) as res:
    data = res.read()
```

**3. Metaclasses** (class-level proxy):
```python
class LazyMeta(type):
    def __call__(cls, *args, **kwargs):
        print(f"Proxy: creating {cls.__name__}")
        return super().__call__(*args, **kwargs)
```

### Tradeoffs, Anti-Patterns, Thread-Safety

| Aspect | Notes |
|--------|-------|
| **Overhead** | Proxy adds method-call overhead. Negligible unless called billions of times. |
| **Complexity** | Extra indirection can make debugging harder. Keep proxies simple. |
| **Thread-Safety** | Lazy-loading proxies must synchronize initialization. Use `threading.Lock`. |
| **Cache Invalidation** | If using caching proxy, ensure cache stays valid. Hard problem. |
| **Anti-Pattern: Leaky Proxy** | Don't expose the real object through the proxy. Defeats the purpose. |
| **Type Hints** | Proxies can break type hints. Use `__getattr__` or `Protocol` to maintain typing. |

### Similar Patterns Differentiation

| Pattern | Purpose | Key Difference |
|---------|---------|-----------------|
| **Proxy** | Control access, lazy load, cache | Transparent replacement for real object |
| **Decorator** | Add behavior dynamically | Explicitly wraps (not transparent) |
| **Adapter** | Translate interfaces | Makes incompatible things work |
| **Facade** | Simplify subsystem | One interface to many subsystems |

### ELI10

Imagine a library card is a proxy for a library. The library is the real object—expensive, large—but the card is lightweight and gives you access to it.

### Interview Recognition & Derivation

**Recognizing Proxy**:
- "Lazy loading—create object only when accessed."
- "Caching—reuse expensive computations."
- "Access control—guard sensitive resources."

**How to Derive It**:
1. Identify the real object (expensive to create/access).
2. Identify the control behavior (lazy load, cache, authenticate).
3. Create a proxy with the same interface.
4. Proxy intercepts calls, adds control behavior, delegates to real object.

### Production Use Cases

```python
# Real-world: Database query proxy with connection pooling
import threading
from typing import Any

class DatabaseProxy:
    """Proxy for database connections with pooling and retry logic."""
    
    def __init__(self, connection_string: str, pool_size: int = 10):
        self.connection_string = connection_string
        self.pool_size = pool_size
        self._connections = []
        self._lock = threading.Lock()
    
    def execute_query(self, query: str, max_retries: int = 3) -> Any:
        """Execute query with retry and connection pooling."""
        for attempt in range(max_retries):
            try:
                with self._lock:
                    conn = self._get_connection()
                
                result = conn.execute(query)
                
                with self._lock:
                    self._return_connection(conn)
                
                return result
            except Exception as e:
                if attempt == max_retries - 1:
                    raise
                print(f"Retry {attempt + 1}/{max_retries} after: {e}")
    
    def _get_connection(self):
        """Get or create connection from pool."""
        if self._connections:
            return self._connections.pop()
        return self._create_connection()
    
    def _return_connection(self, conn):
        """Return connection to pool."""
        self._connections.append(conn)
    
    def _create_connection(self):
        """Create new database connection."""
        print(f"🔌 Creating connection to {self.connection_string}")
        # Actual DB connection code here
        return None

# Usage
db_proxy = DatabaseProxy("postgresql://localhost/mydb")
db_proxy.execute_query("SELECT * FROM users")
```

---

## Section 4.2 Summary

### Structural Patterns Comparison Table

| Pattern | Problem Solved | Structure | When to Use | Complexity |
|---------|----------------|-----------|------------|-----------|
| **Adapter** | Incompatible interfaces | Wrapper | Third-party integration | Low |
| **Bridge** | Tight coupling (abstraction + impl) | Two hierarchies | Multiple implementations of abstraction | Medium |
| **Composite** | Tree structures with mixed types | Tree of components | File systems, hierarchies | Medium |
| **Decorator** | Adding behavior dynamically | Linear wrapping | Logging, caching, cross-cutting concerns | Medium |
| **Facade** | Complex subsystems | Unified interface | Many subsystems → simple API | Low |
| **Flyweight** | Memory optimization | Shared state | Millions of similar objects | Medium |
| **Proxy** | Controlling access | Transparent replacement | Lazy loading, caching, access control | Medium |

### ELI10 Summary

1. **Adapter** — Universal connector for incompatible plugs.
2. **Bridge** — Teacher (abstraction) + Subject (implementation) evolve independently.
3. **Composite** — Folder can contain files and folders (uniform treatment).
4. **Decorator** — Wrapping gifts in paper (add layers without changing contents).
5. **Facade** — Travel agent coordinates flights, hotels, cars (one interface, many subsystems).
6. **Flyweight** — One alphabet, 1,000 books (share immutable state).
7. **Proxy** — Library card is proxy for library (control access).

### Interview Perspective

**What Interviewers Want to See**:
1. **Problem Recognition**: "This smells like Adapter/Bridge/Composite..."
2. **Tradeoffs**: "We could use X, but Y is better because..."
3. **Implementation**: Clean code, type hints, working examples.
4. **Pythonic**: Use composition, dataclasses, protocols, not just textbook patterns.
5. **Real-World Context**: "In production, we'd also handle..."

**Common Interview Questions**:
- "Design a payment processor that integrates 3 gateways." (Adapter)
- "How would you structure notifications with 5 channels and 3 formats?" (Bridge)
- "Build a file system tree." (Composite)
- "Add logging to all methods without modifying code." (Decorator)
- "Simplify this complex order-processing system." (Facade)
- "Optimize memory for a game with 1M tiles." (Flyweight)
- "Add lazy loading to fetch_user()." (Proxy)

### Common Mistakes

| Mistake | Fix |
|---------|-----|
| Over-using Adapter; breaking DIP | Use Adapter for external APIs only. Control your own interfaces. |
| Bridge as hierarchy over composition | Use composition, not inheritance. Bridge is about decoupling. |
| Composite with type checks everywhere | If checking `isinstance()` constantly, Composite may not fit. |
| Decorators with side effects | Keep decorators pure. Side effects in factory functions, not decorators. |
| Facade hiding too much | Facade should simplify, not hide. Clients should understand flow. |
| Flyweight with mutable state | Flyweights must be immutable. Keep mutable state outside. |
| Proxy exposing real object | Proxy should be transparent. Never leak the real object. |

### Mental Model

**Structural patterns** all address **composition** and **relationships**:
- **Adapter**: Make two things work together.
- **Bridge**: Keep two things independent.
- **Composite**: Many things as one.
- **Decorator**: Add to one thing over time.
- **Facade**: Hide many things behind one.
- **Flyweight**: Share common parts.
- **Proxy**: Control access to one thing.

**Decision Tree**:
1. Incompatible interfaces? → **Adapter**
2. Two axes of variation? → **Bridge**
3. Tree of objects? → **Composite**
4. Adding behavior dynamically? → **Decorator**
5. Simplifying complex subsystem? → **Facade**
6. Millions of similar objects? → **Flyweight**
7. Controlling access or lazy loading? → **Proxy**

### Revision Checklist

- [ ] **Adapter**: Can explain wrapping incompatible APIs; know class vs. function adapters.
- [ ] **Bridge**: Understand separation of abstraction + implementation; why inheritance fails.
- [ ] **Composite**: Can build a tree; understand recursive traversal; know when NOT to use it.
- [ ] **Decorator**: Fluent with functools.wraps; know class-based and function-based decorators.
- [ ] **Facade**: Can identify subsystems; know when to create facade vs. rely on duck typing.
- [ ] **Flyweight**: Understand intrinsic vs. extrinsic state; know `__slots__` optimization.
- [ ] **Proxy**: Know lazy loading, caching, access control variants; understand thread-safety.
- [ ] **Production Context**: For each pattern, know how to thread-safety, test, and scale.

---

← [Creational Patterns](01-creational.md) | [Next: Behavioral Patterns →](03-behavioral.md)
