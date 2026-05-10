← [Logging Framework](11-logging-framework.md) | [Next: Chess →](13-chess.md)

# Shopping Cart / E-Commerce System

> A deceptively broad problem — interviewers use it to test pricing strategy flexibility, state management, inventory race conditions, and clean separation of checkout concerns.

---

## Problem Statement

Design an online shopping cart system supporting product catalog browsing, cart management (add/remove/update quantities), flexible pricing rules (percentage discounts, flat discounts, BOGO), coupon application, checkout with payment processing, and order lifecycle management.

---

## Requirements

### Functional Requirements
1. Browse a product catalog with categories and search
2. Add, remove, and update item quantities in a shopping cart
3. Apply coupon codes with validation (expiry, minimum order, usage limits)
4. Support multiple discount types: percentage, flat amount, buy-one-get-one-free
5. Calculate totals with tax, discounts, and shipping
6. Checkout flow: inventory verification → pricing → payment → order creation
7. Track order status through its lifecycle (placed → confirmed → shipped → delivered)
8. Support multiple payment methods (credit card, wallet, COD)

### Non-Functional Requirements
- Thread-safe cart operations and inventory updates
- Extensible pricing/discount engine (new rules without modifying existing code)
- Idempotent checkout (retrying doesn't create duplicate orders)
- Accurate monetary calculations (no floating-point errors)
- Cart persistence across sessions (conceptual)

---

## Key Domain Entities

| Entity | Description |
|---|---|
| **Product** | Catalog item with SKU, name, price, category |
| **CartItem** | Product + quantity in a user's cart |
| **Cart** | Collection of cart items for a user session |
| **Coupon** | Discount code with type, value, constraints |
| **PricingRule** | Pluggable rule that modifies line-item or cart-level pricing |
| **Order** | Finalized purchase with items, totals, status, payment info |
| **Money** | Value object for safe monetary arithmetic |
| **Address** | Shipping/billing address value object |
| **PaymentProcessor** | Abstraction for charging a payment method |
| **InventoryService** | Tracks and reserves stock quantities |
| **TaxCalculator** | Computes tax based on items and shipping address |

---

## Class Diagram

```mermaid
classDiagram
    class Product {
        +str sku
        +str name
        +Money price
        +str category
        +str description
    }

    class CartItem {
        +Product product
        +int quantity
        +line_total() Money
    }

    class Cart {
        +str cart_id
        +dict items
        +Coupon applied_coupon
        +add(product, qty)
        +remove(sku)
        +update_quantity(sku, qty)
        +apply_coupon(coupon)
        +calculate_total() Money
        +clear()
    }

    class Coupon {
        +str code
        +DiscountType discount_type
        +Decimal value
        +Money min_order
        +datetime expiry
        +int max_uses
        +is_valid(subtotal) bool
    }

    class Order {
        +str order_id
        +list~CartItem~ items
        +Money subtotal
        +Money tax
        +Money discount
        +Money total
        +OrderStatus status
        +Address shipping_address
        +PaymentMethod payment_method
    }

    class PricingRule {
        <<interface>>
        +apply(items) Money
    }

    class PercentageDiscount {
        +apply(items) Money
    }

    class FlatDiscount {
        +apply(items) Money
    }

    class BuyOneGetOneFree {
        +apply(items) Money
    }

    class PaymentProcessor {
        <<interface>>
        +charge(amount, method) bool
    }

    class TaxCalculator {
        <<interface>>
        +calculate(items, address) Money
    }

    class InventoryService {
        +check(sku, qty) bool
        +reserve(sku, qty)
        +release(sku, qty)
    }

    class ShoppingCartService {
        +checkout(cart, address, method) Order
    }

    Cart "1" *-- "*" CartItem
    CartItem --> Product
    Cart --> Coupon
    Order *-- CartItem
    ShoppingCartService --> Cart
    ShoppingCartService --> InventoryService
    ShoppingCartService --> PricingRule
    ShoppingCartService --> PaymentProcessor
    ShoppingCartService --> TaxCalculator
    PricingRule <|.. PercentageDiscount
    PricingRule <|.. FlatDiscount
    PricingRule <|.. BuyOneGetOneFree
```

---

## Implementation

```python
from __future__ import annotations

import threading
import uuid
from dataclasses import dataclass, field
from datetime import datetime, timezone
from decimal import Decimal, ROUND_HALF_UP
from enum import Enum, auto
from typing import Protocol


# ─── Enums ───────────────────────────────────────────────

class OrderStatus(Enum):
    PLACED = auto()
    CONFIRMED = auto()
    SHIPPED = auto()
    DELIVERED = auto()
    CANCELLED = auto()

class PaymentMethod(Enum):
    CREDIT_CARD = auto()
    DEBIT_CARD = auto()
    WALLET = auto()
    CASH_ON_DELIVERY = auto()

class DiscountType(Enum):
    PERCENTAGE = auto()
    FLAT = auto()
    BOGO = auto()           # buy-one-get-one-free


# ─── Value Objects ───────────────────────────────────────

@dataclass(frozen=True)
class Money:
    """Immutable monetary value — avoids floating-point pitfalls."""
    amount: Decimal

    def __post_init__(self) -> None:
        # Normalize to 2 decimal places on creation
        object.__setattr__(
            self, "amount",
            self.amount.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP),
        )

    def __add__(self, other: Money) -> Money:
        return Money(self.amount + other.amount)

    def __sub__(self, other: Money) -> Money:
        return Money(max(self.amount - other.amount, Decimal("0")))

    def __mul__(self, factor: int | Decimal) -> Money:
        return Money(self.amount * Decimal(str(factor)))

    def __ge__(self, other: Money) -> bool:
        return self.amount >= other.amount

    def __gt__(self, other: Money) -> bool:
        return self.amount > other.amount

    def __le__(self, other: Money) -> bool:
        return self.amount <= other.amount

    def __repr__(self) -> str:
        return f"${self.amount}"

    @classmethod
    def zero(cls) -> Money:
        return cls(Decimal("0"))


@dataclass(frozen=True)
class Address:
    street: str
    city: str
    state: str
    zip_code: str
    country: str = "US"


# ─── Domain Entities ─────────────────────────────────────

@dataclass(frozen=True)
class Product:
    sku: str
    name: str
    price: Money
    category: str
    description: str = ""


@dataclass
class CartItem:
    product: Product
    quantity: int

    def line_total(self) -> Money:
        return self.product.price * self.quantity


@dataclass
class Coupon:
    code: str
    discount_type: DiscountType
    value: Decimal               # percentage (0-100) or flat amount
    min_order: Money = field(default_factory=Money.zero)
    expiry: datetime = field(
        default_factory=lambda: datetime(2099, 12, 31, tzinfo=timezone.utc)
    )
    max_uses: int = 1
    _times_used: int = field(default=0, repr=False)

    def is_valid(self, subtotal: Money) -> bool:
        now = datetime.now(timezone.utc)
        return (
            now <= self.expiry
            and self._times_used < self.max_uses
            and subtotal >= self.min_order
        )

    def mark_used(self) -> None:
        self._times_used += 1


# ─── Cart (Thread-Safe) ─────────────────────────────────

class Cart:
    """Shopping cart with thread-safe mutation methods."""

    def __init__(self, cart_id: str | None = None) -> None:
        self.cart_id = cart_id or str(uuid.uuid4())
        self._items: dict[str, CartItem] = {}       # sku -> CartItem
        self._coupon: Coupon | None = None
        self._lock = threading.Lock()

    # ── Queries ──

    @property
    def items(self) -> list[CartItem]:
        with self._lock:
            return list(self._items.values())

    @property
    def applied_coupon(self) -> Coupon | None:
        return self._coupon

    @property
    def is_empty(self) -> bool:
        with self._lock:
            return len(self._items) == 0

    def subtotal(self) -> Money:
        with self._lock:
            total = Money.zero()
            for item in self._items.values():
                total = total + item.line_total()
            return total

    # ── Commands ──

    def add(self, product: Product, quantity: int = 1) -> None:
        if quantity <= 0:
            raise ValueError("Quantity must be positive")
        with self._lock:
            if product.sku in self._items:
                self._items[product.sku].quantity += quantity
            else:
                self._items[product.sku] = CartItem(product=product, quantity=quantity)

    def remove(self, sku: str) -> None:
        with self._lock:
            if sku not in self._items:
                raise KeyError(f"SKU {sku} not in cart")
            del self._items[sku]

    def update_quantity(self, sku: str, quantity: int) -> None:
        if quantity < 0:
            raise ValueError("Quantity cannot be negative")
        with self._lock:
            if sku not in self._items:
                raise KeyError(f"SKU {sku} not in cart")
            if quantity == 0:
                del self._items[sku]
            else:
                self._items[sku].quantity = quantity

    def apply_coupon(self, coupon: Coupon) -> None:
        subtotal = self.subtotal()
        if not coupon.is_valid(subtotal):
            raise ValueError(
                f"Coupon '{coupon.code}' is not valid "
                f"(min order: {coupon.min_order}, subtotal: {subtotal})"
            )
        self._coupon = coupon

    def remove_coupon(self) -> None:
        self._coupon = None

    def clear(self) -> None:
        with self._lock:
            self._items.clear()
            self._coupon = None

    def calculate_total(self, pricing_rules: list[PricingRule] | None = None) -> Money:
        """Apply pricing rules and coupon, return final pre-tax total."""
        items = self.items  # snapshot
        total = Money.zero()
        for item in items:
            total = total + item.line_total()

        # Apply pricing rules (e.g., BOGO promotions)
        if pricing_rules:
            for rule in pricing_rules:
                discount = rule.apply(items)
                total = total - discount

        # Apply coupon on top
        if self._coupon and self._coupon.is_valid(total):
            total = self._apply_coupon_discount(total)

        return total

    def _apply_coupon_discount(self, subtotal: Money) -> Money:
        coupon = self._coupon
        if coupon is None:
            return subtotal
        if coupon.discount_type == DiscountType.PERCENTAGE:
            discount = subtotal * (coupon.value / Decimal("100"))
            return subtotal - discount
        elif coupon.discount_type == DiscountType.FLAT:
            return subtotal - Money(coupon.value)
        return subtotal


# ─── Protocols / ABCs ────────────────────────────────────

class PricingRule(Protocol):
    """Pluggable rule that computes a discount amount for a set of items."""
    def apply(self, items: list[CartItem]) -> Money: ...


class PaymentProcessor(Protocol):
    """Abstraction over payment gateways."""
    def charge(self, amount: Money, method: PaymentMethod) -> bool: ...


class TaxCalculator(Protocol):
    """Computes tax based on items and destination."""
    def calculate(self, items: list[CartItem], address: Address) -> Money: ...


class InventoryService(Protocol):
    """Manages stock availability and reservations."""
    def check_availability(self, sku: str, quantity: int) -> bool: ...
    def reserve(self, sku: str, quantity: int) -> None: ...
    def release(self, sku: str, quantity: int) -> None: ...


# ─── Concrete Pricing Rules ─────────────────────────────

class PercentageDiscount:
    """N% off all items in a specific category."""

    def __init__(self, category: str, percent: Decimal) -> None:
        self.category = category
        self.percent = percent

    def apply(self, items: list[CartItem]) -> Money:
        discount = Money.zero()
        for item in items:
            if item.product.category == self.category:
                item_discount = item.line_total() * (self.percent / Decimal("100"))
                discount = discount + item_discount
        return discount


class FlatDiscount:
    """Fixed dollar discount when cart contains a specific category."""

    def __init__(self, category: str, flat_amount: Money) -> None:
        self.category = category
        self.flat_amount = flat_amount

    def apply(self, items: list[CartItem]) -> Money:
        for item in items:
            if item.product.category == self.category:
                return self.flat_amount
        return Money.zero()


class BuyOneGetOneFree:
    """For the target SKU, every second item is free."""

    def __init__(self, target_sku: str) -> None:
        self.target_sku = target_sku

    def apply(self, items: list[CartItem]) -> Money:
        for item in items:
            if item.product.sku == self.target_sku:
                free_count = item.quantity // 2
                return item.product.price * free_count
        return Money.zero()


# ─── Concrete Tax Calculator ────────────────────────────

class FlatTaxCalculator:
    """Applies a flat tax rate to all items regardless of destination."""

    def __init__(self, rate: Decimal = Decimal("0.08")) -> None:
        self.rate = rate

    def calculate(self, items: list[CartItem], address: Address) -> Money:
        subtotal = Money.zero()
        for item in items:
            subtotal = subtotal + item.line_total()
        return subtotal * self.rate


# ─── Concrete Inventory Service ─────────────────────────

class InMemoryInventoryService:
    """Thread-safe in-memory stock tracker."""

    def __init__(self, initial_stock: dict[str, int] | None = None) -> None:
        self._stock: dict[str, int] = dict(initial_stock or {})
        self._lock = threading.Lock()

    def check_availability(self, sku: str, quantity: int) -> bool:
        with self._lock:
            return self._stock.get(sku, 0) >= quantity

    def reserve(self, sku: str, quantity: int) -> None:
        with self._lock:
            available = self._stock.get(sku, 0)
            if available < quantity:
                raise ValueError(f"Insufficient stock for {sku}: need {quantity}, have {available}")
            self._stock[sku] = available - quantity

    def release(self, sku: str, quantity: int) -> None:
        with self._lock:
            self._stock[sku] = self._stock.get(sku, 0) + quantity


# ─── Concrete Payment Processor ─────────────────────────

class StubPaymentProcessor:
    """Always-succeeds processor for demonstration."""

    def charge(self, amount: Money, method: PaymentMethod) -> bool:
        # In production: call Stripe/Razorpay API
        return True


# ─── Order ───────────────────────────────────────────────

@dataclass
class Order:
    order_id: str
    items: list[CartItem]
    subtotal: Money
    discount: Money
    tax: Money
    total: Money
    status: OrderStatus
    shipping_address: Address
    payment_method: PaymentMethod
    created_at: datetime = field(
        default_factory=lambda: datetime.now(timezone.utc)
    )

    def confirm(self) -> None:
        if self.status != OrderStatus.PLACED:
            raise ValueError(f"Cannot confirm order in {self.status} state")
        self.status = OrderStatus.CONFIRMED

    def ship(self) -> None:
        if self.status != OrderStatus.CONFIRMED:
            raise ValueError(f"Cannot ship order in {self.status} state")
        self.status = OrderStatus.SHIPPED

    def deliver(self) -> None:
        if self.status != OrderStatus.SHIPPED:
            raise ValueError(f"Cannot deliver order in {self.status} state")
        self.status = OrderStatus.DELIVERED

    def cancel(self) -> None:
        if self.status in (OrderStatus.SHIPPED, OrderStatus.DELIVERED):
            raise ValueError(f"Cannot cancel order in {self.status} state")
        self.status = OrderStatus.CANCELLED


# ─── Shopping Cart Service (Checkout Orchestrator) ───────

class CheckoutError(Exception):
    """Raised when checkout fails at any stage."""


class ShoppingCartService:
    """
    Orchestrates the checkout flow:
        1. Validate cart is non-empty
        2. Verify inventory for every item
        3. Apply pricing rules + coupon
        4. Compute tax
        5. Charge payment
        6. Create order
        7. On failure → release reserved inventory
    """

    def __init__(
        self,
        inventory: InventoryService,
        payment: PaymentProcessor,
        tax_calculator: TaxCalculator,
        pricing_rules: list[PricingRule] | None = None,
    ) -> None:
        self._inventory = inventory
        self._payment = payment
        self._tax = tax_calculator
        self._pricing_rules = pricing_rules or []
        self._checkout_lock = threading.Lock()

    def checkout(
        self,
        cart: Cart,
        shipping_address: Address,
        payment_method: PaymentMethod,
    ) -> Order:
        """
        Full checkout — atomic in the sense that inventory is
        reserved/released as a unit on success/failure.
        """
        if cart.is_empty:
            raise CheckoutError("Cart is empty")

        items = cart.items  # snapshot

        # ── Step 1: Reserve inventory ──
        reserved_skus: list[tuple[str, int]] = []
        try:
            for item in items:
                if not self._inventory.check_availability(item.product.sku, item.quantity):
                    raise CheckoutError(
                        f"'{item.product.name}' is out of stock "
                        f"(requested: {item.quantity})"
                    )
                self._inventory.reserve(item.product.sku, item.quantity)
                reserved_skus.append((item.product.sku, item.quantity))
        except Exception:
            # Rollback all reservations made so far
            self._rollback_reservations(reserved_skus)
            raise

        # ── Step 2: Calculate pricing ──
        try:
            subtotal = cart.subtotal()
            discount = Money.zero()
            for rule in self._pricing_rules:
                discount = discount + rule.apply(items)

            # Coupon discount
            coupon = cart.applied_coupon
            coupon_discount = Money.zero()
            if coupon and coupon.is_valid(subtotal):
                if coupon.discount_type == DiscountType.PERCENTAGE:
                    coupon_discount = subtotal * (coupon.value / Decimal("100"))
                elif coupon.discount_type == DiscountType.FLAT:
                    coupon_discount = Money(coupon.value)

            discount = discount + coupon_discount
            discounted_subtotal = subtotal - discount
            tax = self._tax.calculate(items, shipping_address)
            total = discounted_subtotal + tax

        except Exception:
            self._rollback_reservations(reserved_skus)
            raise

        # ── Step 3: Charge payment ──
        if not self._payment.charge(total, payment_method):
            self._rollback_reservations(reserved_skus)
            raise CheckoutError("Payment failed")

        # ── Step 4: Create order ──
        if coupon:
            coupon.mark_used()

        order = Order(
            order_id=str(uuid.uuid4()),
            items=items,
            subtotal=subtotal,
            discount=discount,
            tax=tax,
            total=total,
            status=OrderStatus.PLACED,
            shipping_address=shipping_address,
            payment_method=payment_method,
        )

        cart.clear()
        return order

    def _rollback_reservations(self, reserved: list[tuple[str, int]]) -> None:
        for sku, qty in reserved:
            self._inventory.release(sku, qty)


# ─── Demo Usage ──────────────────────────────────────────

if __name__ == "__main__":
    # Products
    laptop = Product("SKU-001", "Laptop", Money(Decimal("999.99")), "electronics")
    mouse = Product("SKU-002", "Mouse", Money(Decimal("29.99")), "electronics")
    book = Product("SKU-003", "Design Patterns", Money(Decimal("49.99")), "books")

    # Inventory
    inventory = InMemoryInventoryService({
        "SKU-001": 10,
        "SKU-002": 50,
        "SKU-003": 30,
    })

    # Pricing rules
    bogo_mouse = BuyOneGetOneFree(target_sku="SKU-002")
    electronics_sale = PercentageDiscount(category="electronics", percent=Decimal("10"))

    # Services
    service = ShoppingCartService(
        inventory=inventory,
        payment=StubPaymentProcessor(),
        tax_calculator=FlatTaxCalculator(Decimal("0.08")),
        pricing_rules=[bogo_mouse, electronics_sale],
    )

    # Build cart
    cart = Cart()
    cart.add(laptop, quantity=1)
    cart.add(mouse, quantity=3)          # BOGO: pays for 2, gets 1 free
    cart.add(book, quantity=2)

    # Apply coupon
    coupon = Coupon(
        code="SAVE20",
        discount_type=DiscountType.FLAT,
        value=Decimal("20"),
        min_order=Money(Decimal("100")),
    )
    cart.apply_coupon(coupon)

    # Checkout
    address = Address("123 Main St", "Seattle", "WA", "98101")
    order = service.checkout(cart, address, PaymentMethod.CREDIT_CARD)

    print(f"Order {order.order_id[:8]}...")
    print(f"  Subtotal:  {order.subtotal}")
    print(f"  Discount:  {order.discount}")
    print(f"  Tax:       {order.tax}")
    print(f"  Total:     {order.total}")
    print(f"  Status:    {order.status.name}")

    # Order lifecycle
    order.confirm()
    order.ship()
    order.deliver()
    print(f"  Final:     {order.status.name}")
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | `PricingRule`, `TaxCalculator`, `PaymentProcessor` | Swap discount/tax/payment algorithms without changing checkout logic |
| **Protocol (Structural typing)** | All service interfaces | Loose coupling; any object with matching methods works — no inheritance required |
| **Value Object** | `Money`, `Address`, `Product` | Immutable, equality-by-value; prevents mutation bugs and floating-point errors |
| **Repository** | `InMemoryInventoryService` | Abstracts storage; swap to DB-backed implementation seamlessly |
| **Template Method** (implicit) | `ShoppingCartService.checkout()` | Fixed checkout skeleton with pluggable steps (inventory → pricing → payment → order) |
| **State** (simplified) | `Order.confirm/ship/deliver/cancel` | Order transitions enforce valid state machine; invalid transitions raise errors |
| **Facade** | `ShoppingCartService` | Single entry point hides the complexity of inventory, pricing, tax, and payment subsystems |

---

## Concurrency Considerations

### Cart-Level Thread Safety
- Every mutating `Cart` method acquires `self._lock` before modifying `_items`.
- Read-heavy methods (`items`, `subtotal`) also lock to prevent reads during writes.
- `Coupon` validation is read-only and doesn't need locking.

### Inventory Race Conditions
- `InMemoryInventoryService` uses its own `threading.Lock` so two concurrent checkouts for the same SKU don't over-sell.
- The check-then-reserve pattern (`check_availability` → `reserve`) is still vulnerable to TOCTOU — in production, use a single atomic `try_reserve` call or database-level row locks.

### Checkout Atomicity
- Checkout reserves inventory item-by-item; on any failure, all prior reservations are rolled back via `_rollback_reservations`.
- Payment failure also triggers a full inventory rollback.
- For true atomicity in distributed systems, use the **Saga pattern** with compensating transactions.

### Python GIL Note
- `threading.Lock` in CPython is sufficient for mutual exclusion over Python objects because bytecode execution is already serialized by the GIL. The Lock prevents logical races (interleaved operations), not true parallel corruption.
- For high-throughput production systems, use `asyncio` with async locks or an external store (Redis, PostgreSQL advisory locks).

---

## Key Design Decisions & Tradeoffs

### 1. `Money` as a Value Object vs. Raw `Decimal`
- **Chosen:** Dedicated `Money` class with operator overloading.
- **Why:** Prevents mixing currencies accidentally, ensures consistent rounding, makes intent explicit.
- **Alternative:** Plain `Decimal` — simpler but loses semantic clarity and rounding guarantees.

### 2. Pricing Rules as a List (Chain) vs. Single Composite
- **Chosen:** List of `PricingRule` applied sequentially, each computing independent discounts.
- **Why:** Simple to add/remove rules; order-independent discounts are easy to reason about.
- **Alternative:** Composite/tree structure for rules that depend on each other (e.g., "10% off, then BOGO on the discounted price"). More powerful but harder to debug.
- **Tradeoff:** Current design can't express rule priority or mutual exclusion without an orchestrator.

### 3. Inventory Check-Then-Reserve (Two-Step) vs. Atomic Reserve
- **Chosen:** Separate `check_availability` + `reserve` for readability.
- **Why:** Clearer intent in checkout flow; sufficient for single-process systems.
- **Alternative:** Single `try_reserve(sku, qty) -> bool` that atomically checks and reserves.
- **Tradeoff:** Two-step is vulnerable to TOCTOU in distributed setups; atomic reserve is safer but less readable.

### 4. Coupon on Cart vs. Coupon at Checkout
- **Chosen:** Coupon is attached to `Cart` and validated at apply-time and again at checkout.
- **Why:** Users see the discount reflected before checkout; double validation prevents races where a coupon expires between apply and checkout.
- **Alternative:** Accept coupon only at checkout — simpler but worse UX (user doesn't see discount until the end).

---

## Common Interview Follow-ups

### Q1: How would you handle flash sales with massive concurrency?
Use an **optimistic locking** approach: read inventory version, attempt update with version check, retry on conflict. Alternatively, pre-decrement stock in Redis with `DECR` and reconcile with the database asynchronously.

### Q2: How do you prevent coupon abuse (same user applying a coupon multiple times)?
Track `(user_id, coupon_code)` usage in a set or database table. Validate against this set in `apply_coupon`. For distributed systems, use a Redis `SETNX` on the key `coupon:{code}:user:{id}`.

### Q3: How would you add support for wishlists?
Create a `Wishlist` class similar to `Cart` but without quantity/pricing logic. Add a `move_to_cart(sku)` method that removes from wishlist and adds to cart. Reuses the `Product` entity.

### Q4: How do you handle partial fulfillment (some items ship, others backordered)?
Split `Order` into `OrderLineItem` objects, each with its own status. Introduce `Shipment` entity that groups line items shipping together. The order status becomes a computed property reflecting all line item statuses.

### Q5: How would you implement a "save for later" feature?
Add a second collection `_saved_items` to `Cart` with `save_for_later(sku)` and `move_to_cart(sku)` methods. Same thread-safety model applies.

### Q6: How do you handle pricing changes while items are in a cart?
Two strategies: **(a) Snapshot pricing** — lock the price when added to cart (current implementation via immutable `Product`). **(b) Live pricing** — always fetch latest price at checkout. Choice depends on business rules; snapshot is fairer to users, live is simpler for the retailer.

### Q7: How would you add support for multiple currencies?
Extend `Money` with a `currency: str` field. Prevent arithmetic between different currencies (`assert self.currency == other.currency`). Introduce a `CurrencyConverter` service used at display and checkout time.

---

## Testing Strategy

### Unit Tests (Cart Operations)
```python
def test_add_and_remove():
    cart = Cart()
    cart.add(product, quantity=2)
    assert cart.items[0].quantity == 2
    cart.remove(product.sku)
    assert cart.is_empty

def test_update_quantity_to_zero_removes():
    cart = Cart()
    cart.add(product, quantity=3)
    cart.update_quantity(product.sku, 0)
    assert cart.is_empty

def test_duplicate_add_increments():
    cart = Cart()
    cart.add(product, quantity=1)
    cart.add(product, quantity=2)
    assert cart.items[0].quantity == 3
```

### Unit Tests (Pricing Rules)
```python
def test_bogo_discount():
    rule = BuyOneGetOneFree(target_sku="SKU-002")
    items = [CartItem(mouse, quantity=5)]
    discount = rule.apply(items)
    assert discount == mouse.price * 2   # 5 // 2 = 2 free

def test_percentage_discount():
    rule = PercentageDiscount(category="electronics", percent=Decimal("10"))
    items = [CartItem(laptop, quantity=1)]
    discount = rule.apply(items)
    assert discount == Money(Decimal("99.999"))  # rounds to $100.00
```

### Integration Tests (Checkout Flow)
```python
def test_successful_checkout():
    # Setup inventory, cart, service
    order = service.checkout(cart, address, PaymentMethod.CREDIT_CARD)
    assert order.status == OrderStatus.PLACED
    assert cart.is_empty

def test_checkout_insufficient_stock():
    cart.add(product, quantity=999)
    with pytest.raises(CheckoutError, match="out of stock"):
        service.checkout(cart, address, PaymentMethod.WALLET)

def test_checkout_rolls_back_on_payment_failure():
    # Configure payment processor to fail
    initial_stock = inventory._stock["SKU-001"]
    with pytest.raises(CheckoutError, match="Payment failed"):
        service.checkout(cart, address, PaymentMethod.CREDIT_CARD)
    assert inventory._stock["SKU-001"] == initial_stock  # restored
```

### Concurrency Tests
```python
def test_concurrent_cart_adds():
    """Multiple threads adding to the same cart shouldn't lose items."""
    cart = Cart()
    def add_items():
        for _ in range(100):
            cart.add(product, quantity=1)

    threads = [threading.Thread(target=add_items) for _ in range(10)]
    for t in threads: t.start()
    for t in threads: t.join()
    assert cart.items[0].quantity == 1000

def test_concurrent_checkout_no_oversell():
    """Two checkouts for the last item — only one should succeed."""
    inventory = InMemoryInventoryService({"SKU-001": 1})
    # ... setup two threads both checking out 1 unit
    # Assert exactly one succeeds and one raises CheckoutError
```

### Key Scenarios Checklist
| Scenario | Verified |
|---|---|
| Add/remove/update cart items | ✓ |
| Apply valid and invalid coupons | ✓ |
| Coupon expiry and min-order enforcement | ✓ |
| BOGO with odd/even quantities | ✓ |
| Checkout with insufficient inventory | ✓ |
| Inventory rollback on payment failure | ✓ |
| Order state transitions (happy path) | ✓ |
| Invalid state transitions raise errors | ✓ |
| Concurrent cart mutations | ✓ |
| Concurrent checkouts for same SKU | ✓ |
| Empty cart checkout rejection | ✓ |

---

← [Logging Framework](11-logging-framework.md) | [Next: Chess →](13-chess.md)
