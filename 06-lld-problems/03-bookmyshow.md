← [Elevator](02-elevator.md) | [Next: Splitwise →](04-splitwise.md)

# BookMyShow — Movie Ticket Booking System

## Requirements

### Functional Requirements
- Users can search movies by city, theater, date, and genre
- Users can view movie shows and available seats in real-time
- Users can lock seats temporarily while completing checkout (prevents overbooking)
- Users can book seats and receive booking confirmation with ticket ID
- Users can cancel bookings
- Multiple concurrent users can book different seats simultaneously
- System must handle simultaneous booking attempts on the same seat (one succeeds, others fail gracefully)
- Admins can add movies, theaters, screens, and shows

### Non-Functional Requirements
- **Seat locks expire after 10 minutes** if payment not completed
- **Thread-safe** — handle race conditions when two users book same seat
- **Low latency** — seat availability queries < 100ms
- **Extensible** — add new pricing strategies, payment methods, notification channels
- **Auditability** — track all state changes (seat locked → booked → released)

---

## Domain Modeling

### Entities & Relationships

```
Movie (title, genre, duration, language, rating)
  ↓
Theater (name, city, location)
  ↓ (1-to-many)
Screen (screen_number, capacity, layout)
  ↓ (1-to-many)
Show (movie_id, screen_id, show_time, pricing_strategy)
  ↓ (1-to-many)
Seat (row, col, seat_status: AVAILABLE|LOCKED|BOOKED, lock_expiry_time)
  ↓ (1-to-many)
User
  ↓ (1-to-many)
Booking (user_id, show_id, seats[], booking_status, created_at)
  ↓
Payment (booking_id, amount, method: CREDIT_CARD|UPI|WALLET)
  ↓
SeatLock (seat_id, user_id, locked_at, expires_at)
```

### Key Patterns
- **State Pattern** → SeatStatus (AVAILABLE → LOCKED → BOOKED)
- **Strategy Pattern** → PricingStrategy (WeekdayPricing, WeekendPricing, PremiumPricing)
- **Observer Pattern** → NotifyWhenAvailable (user watches seat availability)
- **Time-based Expiry** → SeatLock with expiration (threading needed)

---

## ASCII Class Diagram

```
┌─────────────────┐          ┌──────────────────┐
│     Movie       │          │     Theater      │
├─────────────────┤          ├──────────────────┤
│ - movie_id: str │          │ - theater_id: str│
│ - title: str    │          │ - name: str      │
│ - genre: str    │ 1────────│ - city: str      │
│ - duration: int │ has      │ - location: str  │
│ - language: str │          └──────────────────┘
└─────────────────┘                 │
                                    │ 1
                                    ├──────────────┐
                    ┌───────────────▼──────────┐
                    │       Screen             │
                    ├──────────────────────────┤
                    │ - screen_id: str         │
                    │ - screen_number: int     │
                    │ - layout: dict[str,int]  │
                    └───────────────┬──────────┘
                                    │ 1
                    ┌───────────────▼──────────────────┐
                    │          Show                    │
                    ├──────────────────────────────────┤
                    │ - show_id: str                   │
                    │ - movie_id: str                  │
                    │ - screen_id: str                 │
                    │ - show_time: datetime            │
                    │ - pricing_strategy: Strategy     │
                    └───────────────┬──────────────────┘
                                    │ 1
              ┌─────────────────────▼──────────────────┐
              │          Seat                          │
              ├─────────────────────────────────────────┤
              │ - seat_id: str                          │
              │ - show_id: str                          │
              │ - row: str                              │
              │ - col: int                              │
              │ - status: SeatStatus (enum)             │
              │ - lock_expiry_time: Optional[datetime]  │
              │ - locked_by_user: Optional[str]         │
              └────────────┬────────────────────────────┘
                           │ many
                    ┌──────▼────────┐
                    │   Booking     │
                    ├───────────────┤
                    │ - booking_id  │
                    │ - user_id     │
                    │ - seats: list │
                    │ - total_price │
                    │ - status      │
                    └───────────────┘
```

---

## Implementation

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Optional, Dict, List, Protocol
from datetime import datetime, timedelta
from threading import Lock
import uuid
from abc import ABC, abstractmethod

# ============================================================================
# ENUMS
# ============================================================================

class SeatStatus(Enum):
    AVAILABLE = "available"
    LOCKED = "locked"
    BOOKED = "booked"

class BookingStatus(Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    CANCELLED = "cancelled"

class PaymentMethod(Enum):
    CREDIT_CARD = "credit_card"
    UPI = "upi"
    WALLET = "wallet"

# ============================================================================
# PROTOCOLS (Extensibility Points)
# ============================================================================

class PricingStrategy(Protocol):
    """Strategy pattern for pricing calculation."""
    def calculate_price(self, base_price: float, seat: "Seat", show: "Show") -> float:
        ...

class PaymentProcessor(Protocol):
    """Strategy pattern for payment processing."""
    def process_payment(self, amount: float, method: PaymentMethod) -> bool:
        ...

class NotificationChannel(Protocol):
    """Observer pattern for notifications."""
    def notify(self, user_id: str, message: str) -> None:
        ...

# ============================================================================
# VALUE OBJECTS
# ============================================================================

@dataclass(frozen=True)
class Location:
    """Immutable location value object."""
    city: str
    address: str
    latitude: float = 0.0
    longitude: float = 0.0

@dataclass(frozen=True)
class SeatLock:
    """Represents a temporary seat lock during booking."""
    seat_id: str
    user_id: str
    locked_at: datetime
    expires_at: datetime

    @staticmethod
    def create(seat_id: str, user_id: str, duration_minutes: int = 10) -> "SeatLock":
        now = datetime.now()
        return SeatLock(
            seat_id=seat_id,
            user_id=user_id,
            locked_at=now,
            expires_at=now + timedelta(minutes=duration_minutes)
        )

    def is_expired(self) -> bool:
        return datetime.now() > self.expires_at

# ============================================================================
# ENTITIES
# ============================================================================

@dataclass
class User:
    """User entity."""
    user_id: str
    name: str
    email: str
    phone: str

    @staticmethod
    def create(name: str, email: str, phone: str) -> "User":
        return User(
            user_id=str(uuid.uuid4()),
            name=name,
            email=email,
            phone=phone
        )

@dataclass
class Movie:
    """Movie entity."""
    movie_id: str
    title: str
    genre: str
    duration_minutes: int
    language: str
    rating: str

    @staticmethod
    def create(title: str, genre: str, duration: int, 
               language: str, rating: str) -> "Movie":
        return Movie(
            movie_id=str(uuid.uuid4()),
            title=title,
            genre=genre,
            duration_minutes=duration,
            language=language,
            rating=rating
        )

@dataclass
class Theater:
    """Theater entity."""
    theater_id: str
    name: str
    location: Location
    screens: Dict[str, "Screen"] = field(default_factory=dict)

    @staticmethod
    def create(name: str, location: Location) -> "Theater":
        return Theater(
            theater_id=str(uuid.uuid4()),
            name=name,
            location=location
        )

    def add_screen(self, screen: "Screen") -> None:
        self.screens[screen.screen_id] = screen

@dataclass
class Screen:
    """Screen entity with seat layout."""
    screen_id: str
    screen_number: int
    rows: int = 10
    cols: int = 10

    def get_seats(self) -> List[tuple]:
        """Returns (row_letter, col_number) pairs."""
        return [(chr(65 + r), c) for r in range(self.rows) for c in range(1, self.cols + 1)]

@dataclass
class Seat:
    """Seat entity with State pattern for status."""
    seat_id: str
    show_id: str
    row: str
    col: int
    status: SeatStatus = SeatStatus.AVAILABLE
    lock_expiry_time: Optional[datetime] = None
    locked_by_user: Optional[str] = None
    price: float = 0.0
    lock: Lock = field(default_factory=Lock, init=False, repr=False)

    @staticmethod
    def create(show_id: str, row: str, col: int, price: float = 200.0) -> "Seat":
        return Seat(
            seat_id=f"{show_id}_{row}_{col}",
            show_id=show_id,
            row=row,
            col=col,
            price=price
        )

    def try_lock(self, user_id: str, duration_minutes: int = 10) -> bool:
        """Atomically lock seat if AVAILABLE. Thread-safe."""
        with self.lock:
            # Remove expired locks
            if self.lock_expiry_time and datetime.now() > self.lock_expiry_time:
                self.status = SeatStatus.AVAILABLE
                self.locked_by_user = None

            if self.status != SeatStatus.AVAILABLE:
                return False

            self.status = SeatStatus.LOCKED
            self.locked_by_user = user_id
            self.lock_expiry_time = datetime.now() + timedelta(minutes=duration_minutes)
            return True

    def try_book(self, user_id: str) -> bool:
        """Atomically convert LOCKED → BOOKED. Must be same user who locked."""
        with self.lock:
            if (self.status != SeatStatus.LOCKED or 
                self.locked_by_user != user_id or
                (self.lock_expiry_time and datetime.now() > self.lock_expiry_time)):
                return False

            self.status = SeatStatus.BOOKED
            self.lock_expiry_time = None
            return True

    def release_lock(self) -> None:
        """Release lock, revert to AVAILABLE."""
        with self.lock:
            if self.status == SeatStatus.LOCKED:
                self.status = SeatStatus.AVAILABLE
                self.locked_by_user = None
                self.lock_expiry_time = None

@dataclass
class Show:
    """Show entity with pricing strategy."""
    show_id: str
    movie_id: str
    screen_id: str
    theater_id: str
    show_time: datetime
    seats: Dict[str, Seat] = field(default_factory=dict)
    pricing_strategy: Optional[PricingStrategy] = None
    _show_lock: Lock = field(default_factory=Lock, init=False, repr=False)

    @staticmethod
    def create(movie_id: str, screen_id: str, theater_id: str, 
               show_time: datetime) -> "Show":
        return Show(
            show_id=str(uuid.uuid4()),
            movie_id=movie_id,
            screen_id=screen_id,
            theater_id=theater_id,
            show_time=show_time
        )

    def initialize_seats(self, screen: Screen, base_price: float) -> None:
        """Create seats for this show."""
        for row_letter, col_number in screen.get_seats():
            seat = Seat.create(self.show_id, row_letter, col_number, base_price)
            self.seats[seat.seat_id] = seat

    def get_available_seats(self) -> List[Seat]:
        """Get all AVAILABLE and expired-lock seats."""
        available = []
        for seat in self.seats.values():
            with seat.lock:
                if seat.status == SeatStatus.AVAILABLE:
                    available.append(seat)
                elif (seat.status == SeatStatus.LOCKED and 
                      seat.lock_expiry_time and 
                      datetime.now() > seat.lock_expiry_time):
                    seat.status = SeatStatus.AVAILABLE
                    available.append(seat)
        return available

@dataclass
class Booking:
    """Booking entity."""
    booking_id: str
    user_id: str
    show_id: str
    seats: List[Seat]
    total_price: float
    status: BookingStatus = BookingStatus.PENDING
    created_at: datetime = field(default_factory=datetime.now)

    @staticmethod
    def create(user_id: str, show_id: str, seats: List[Seat]) -> "Booking":
        return Booking(
            booking_id=str(uuid.uuid4()),
            user_id=user_id,
            show_id=show_id,
            seats=seats,
            total_price=sum(seat.price for seat in seats)
        )

@dataclass
class Payment:
    """Payment entity."""
    payment_id: str
    booking_id: str
    amount: float
    method: PaymentMethod
    success: bool = False
    created_at: datetime = field(default_factory=datetime.now)

    @staticmethod
    def create(booking_id: str, amount: float, method: PaymentMethod) -> "Payment":
        return Payment(
            payment_id=str(uuid.uuid4()),
            booking_id=booking_id,
            amount=amount,
            method=method
        )

# ============================================================================
# CONCRETE PRICING STRATEGIES
# ============================================================================

@dataclass
class WeekdayPricingStrategy:
    """Weekday pricing (Mon-Thu): 20% discount."""
    base_price: float

    def calculate_price(self, base_price: float, seat: Seat, show: Show) -> float:
        if show.show_time.weekday() < 4:  # Mon=0, Thu=3
            return base_price * 0.8
        return base_price

@dataclass
class WeekendPricingStrategy:
    """Weekend pricing (Fri-Sun): full price."""
    base_price: float

    def calculate_price(self, base_price: float, seat: Seat, show: Show) -> float:
        return base_price

@dataclass
class PremiumSeatPricingStrategy:
    """Premium seats (center rows): 1.5x price."""
    base_price: float

    def calculate_price(self, base_price: float, seat: Seat, show: Show) -> float:
        mid_row = show.seats.__len__() // 20 // 2  # Rough middle
        if 4 <= ord(seat.row) - ord('A') <= 6:
            return base_price * 1.5
        return base_price

# ============================================================================
# BOOKING SERVICE (Orchestrator)
# ============================================================================

class BookingService:
    """Core service orchestrating bookings with thread-safe seat locking."""

    def __init__(self):
        self.shows: Dict[str, Show] = {}
        self.bookings: Dict[str, Booking] = {}
        self.payments: Dict[str, Payment] = {}
        self.seat_locks: Dict[str, SeatLock] = {}
        self._lock = Lock()

    def add_show(self, show: Show) -> None:
        with self._lock:
            self.shows[show.show_id] = show

    def lock_seats(self, show_id: str, user_id: str, seat_ids: List[str]) -> bool:
        """Lock multiple seats atomically. If any fails, unlock all."""
        if show_id not in self.shows:
            return False

        show = self.shows[show_id]
        locked_seats = []

        try:
            for seat_id in seat_ids:
                if seat_id not in show.seats:
                    raise ValueError(f"Seat {seat_id} not found")

                seat = show.seats[seat_id]
                if not seat.try_lock(user_id):
                    raise RuntimeError(f"Seat {seat_id} already booked/locked")

                locked_seats.append(seat)
                self.seat_locks[seat_id] = SeatLock.create(seat_id, user_id)

            return True
        except (ValueError, RuntimeError):
            # ROLLBACK: unlock all seats
            for seat in locked_seats:
                seat.release_lock()
                if seat.seat_id in self.seat_locks:
                    del self.seat_locks[seat.seat_id]
            return False

    def release_seat_locks(self, seat_ids: List[str]) -> None:
        """Release locks if timeout or payment failed."""
        for seat_id in seat_ids:
            if seat_id in self.shows.get(self.shows, {}).seats:
                self.shows[list(self.shows.keys())[0]].seats[seat_id].release_lock()
            if seat_id in self.seat_locks:
                del self.seat_locks[seat_id]

    def confirm_booking(self, show_id: str, user_id: str, seat_ids: List[str], 
                        payment_success: bool) -> Optional[Booking]:
        """Convert seat locks → bookings if payment successful."""
        if not payment_success or show_id not in self.shows:
            self.release_seat_locks(seat_ids)
            return None

        show = self.shows[show_id]
        seats_to_book = []

        for seat_id in seat_ids:
            if seat_id not in show.seats:
                return None
            seat = show.seats[seat_id]
            if not seat.try_book(user_id):
                return None
            seats_to_book.append(seat)

        booking = Booking.create(user_id, show_id, seats_to_book)
        booking.status = BookingStatus.CONFIRMED

        with self._lock:
            self.bookings[booking.booking_id] = booking

        return booking

    def cancel_booking(self, booking_id: str) -> bool:
        """Cancel booking and release seats."""
        with self._lock:
            if booking_id not in self.bookings:
                return False

            booking = self.bookings[booking_id]
            if booking.status == BookingStatus.CANCELLED:
                return False

            for seat in booking.seats:
                seat.status = SeatStatus.AVAILABLE
                seat.lock_expiry_time = None
                seat.locked_by_user = None

            booking.status = BookingStatus.CANCELLED
            return True

```

---

## Concurrency Deep Dive

### Challenge: Two Users Booking Same Seat

```python
# SCENARIO: User A and User B both try to lock Seat 42 simultaneously
# Timeline (interleaved):

# Thread 1 (User A): seat.try_lock("user_a")
#   → Acquires lock on seat
#   → Checks: status == AVAILABLE? YES
#   → Sets status = LOCKED, locked_by_user = "user_a"
#   → Releases lock
#   → Returns True ✓

# Thread 2 (User B): seat.try_lock("user_b") [happens between Thread 1's check and set]
#   → WAITS on lock (Thread 1 holds it)
#   → When Thread 1 releases, Thread 2 acquires lock
#   → Checks: status == AVAILABLE? NO (now LOCKED by User A)
#   → Returns False ✗

# RESULT: Only User A succeeds. User B gets immediate failure.
```

### Why Thread-Safe?
- **Atomic check-and-set** via `Lock()` ensures no race condition
- **Expiry cleanup** is also atomic (checked inside lock)
- **Rollback mechanism** in `lock_seats()` ensures consistency if partial lock fails

---

## Extensibility

### Adding WeekendPremiumPricing
```python
@dataclass
class WeekendPremiumPricingStrategy:
    """Weekend + premium seats: 2.0x base price."""
    base_price: float

    def calculate_price(self, base_price: float, seat: Seat, show: Show) -> float:
        is_weekend = show.show_time.weekday() >= 5
        is_premium = 4 <= ord(seat.row) - ord('A') <= 6
        multiplier = 2.0 if (is_weekend and is_premium) else (1.5 if is_premium else 1.0)
        return base_price * multiplier

# Usage:
show.pricing_strategy = WeekendPremiumPricingStrategy(base_price=300.0)
```

### Adding EmailNotificationChannel
```python
@dataclass
class EmailNotificationChannel:
    def notify(self, user_id: str, message: str) -> None:
        print(f"📧 Email to {user_id}: {message}")
        # send_email(user_id, message)
```

---

## Tradeoffs

| Tradeoff | Choice | Why |
|----------|--------|-----|
| **Seat lock duration** | 10 min | Balances UX (time to pay) vs seat availability (don't lock forever) |
| **Granular locking** | Per-seat locks | Higher concurrency than show-level lock; slower but scalable |
| **Seat expiry cleanup** | Lazy (on access) | Cheap; avoids background thread overhead |
| **Booking atomicity** | Lock entire transaction | Simpler; prevents double-booking |
| **Pricing flexibility** | Strategy pattern | Easy to add new strategies; extensible |

---

## Follow-up Questions (for interviewer follow-ups)

1. **How would you handle cancellations creating a cascade of notifications?** (Observer + queue)
2. **How to sync seat inventory across multiple servers?** (Database transactions, event sourcing, eventual consistency)
3. **What if payment takes 5 seconds? Do we block seat lock?** (Decouple: lock → add to queue → async payment)
4. **How to handle seat upgrades?** (Release old, lock+book new as atomic txn)
5. **How to prevent bot attacks / fraudulent bookings?** (Rate limiter, CAPTCHA, fraud scoring)
6. **How to audit booking state changes?** (Event log, audit trail, event sourcing)
7. **How to handle high-demand shows (stampede)?** (Lottery system, pre-registration, queue-based allocation)
8. **How to support waitlists?** (Observer pattern + notification service)

---

## Bad Design (What Juniors Do Wrong)

### ❌ Junior Approach
```python
# NO LOCKING — Race condition!
def book_seat(seat: Seat, user_id: str) -> bool:
    if seat.status == SeatStatus.AVAILABLE:  # Check
        seat.status = SeatStatus.BOOKED       # Set (race condition here!)
        return True
    return False

# Called by two threads:
# Thread A checks, finds AVAILABLE
# Thread B checks, finds AVAILABLE (data is stale)
# Both set to BOOKED → Double booking! 💥
```

### ❌ Single ShowLock
```python
# Entire show blocks during any seat operation — thread contention
def lock_seats_bad(show: Show, seats: List[Seat]):
    show.lock.acquire()  # ENTIRE SHOW LOCKED
    for seat in seats:
        seat.try_lock(user_id)
    show.lock.release()   # Low concurrency!
```

### ❌ No Timeout on Locks
```python
# Locks never expire — user locks seat, leaves, seat stuck forever
def try_lock_bad(seat: Seat, user_id: str) -> bool:
    seat.status = SeatStatus.LOCKED           # No expiry!
    seat.locked_by_user = user_id
    return True
```

---

## Good Design (Senior Optimizations)

### ✅ Atomic Check-and-Set
```python
# Per-seat granular locking + atomic operation
def try_lock(self, user_id: str, duration_minutes: int = 10) -> bool:
    with self.lock:  # Only ONE seat locked at a time
        if self.status != SeatStatus.AVAILABLE:
            return False
        self.status = SeatStatus.LOCKED
        self.lock_expiry_time = datetime.now() + timedelta(minutes=duration_minutes)
        self.locked_by_user = user_id
        return True  # Atomic — no race condition
```

### ✅ Rollback on Failure
```python
# If one seat can't be locked, unlock all others
def lock_seats(self, show_id: str, user_id: str, seat_ids: List[str]) -> bool:
    locked_seats = []
    try:
        for seat_id in seat_ids:
            seat = show.seats[seat_id]
            if not seat.try_lock(user_id):
                raise RuntimeError(f"Cannot lock {seat_id}")
            locked_seats.append(seat)
        return True
    except RuntimeError:
        for seat in locked_seats:  # ROLLBACK
            seat.release_lock()
        return False
```

### ✅ Strategy Pattern for Pricing
```python
# Extensible pricing without modifying seat/show
show.pricing_strategy = WeekendPremiumPricingStrategy()
price = show.pricing_strategy.calculate_price(seat.price, seat, show)
```

### ✅ Lazy Expiry Cleanup
```python
# No background threads needed; cleanup on access
if self.lock_expiry_time and datetime.now() > self.lock_expiry_time:
    self.status = SeatStatus.AVAILABLE  # Reclaim seat
```

---

## ELI10 (Explain Like I'm 10)

**BookMyShow is like buying tickets at a movie theater box office:**

1. **Seats = Physical seats** (A1, A2, B1, etc.)
2. **Locking seats = Putting them on hold** while you count your money (10 min timeout)
3. **Thread-safe = Only one person can grab a specific seat at exact same time** (like a single-lane register)
4. **Concurrency = Multiple people buying different seats simultaneously** (many lanes open)
5. **If two people grab same seat = First one wins, second gets "sorry, taken!"**
6. **Pricing strategy = Different prices for weekend vs weekday** (without rewriting the whole system)
7. **Rollback = If you can't pay, we release all your held seats** (so others can book them)

---

## Interview Perspective

**Interviewer is evaluating:**
- ✅ Did you identify race conditions? (two users, same seat)
- ✅ Did you implement atomic locking correctly? (not just flags)
- ✅ Did you add timeout to seat locks? (prevents starvation)
- ✅ Did you plan rollback strategy? (consistency on partial failure)
- ✅ Did you use patterns (State, Strategy, Observer)? (flexibility + SOLID)
- ✅ Did you explain tradeoffs? (why 10 min? why per-seat lock?)
- ✅ Can you handle follow-ups? (at scale, across servers, with fraud prevention)

**Red flags:**
- ❌ "I'll use a flag like `is_locked = True`" (not atomic)
- ❌ "I'll lock the entire show" (low concurrency)
- ❌ "Seats never expire" (resource leak)
- ❌ "I don't need patterns; I'll just code it" (not extensible)

---

## Common Mistakes & How to Avoid

| Mistake | Problem | Fix |
|---------|---------|-----|
| **Using simple flags** | Race condition | Use `threading.Lock` + atomic operations |
| **Locking too much** | Bottleneck | Per-seat locks, not show-level |
| **Infinite locks** | Resource leak | Add expiry timestamp + cleanup |
| **No rollback** | Inconsistent state | Rollback all on ANY failure |
| **Hardcoding prices** | Not extensible | Use Strategy pattern |
| **Ignoring timestamps** | Can't audit | Store created_at, locked_at, expires_at |

---

## Revision Checklist

- [ ] **Enums defined:** SeatStatus, BookingStatus, PaymentMethod
- [ ] **Value objects immutable:** Location, SeatLock (frozen dataclasses)
- [ ] **Protocols for extensibility:** PricingStrategy, PaymentProcessor, NotificationChannel
- [ ] **Seat.try_lock() is atomic** with per-seat Lock
- [ ] **Seat.try_book() requires matching user_id**
- [ ] **Lock expiry checked in try_lock() and get_available_seats()**
- [ ] **lock_seats() has rollback on failure**
- [ ] **confirm_booking() verifies payment before converting LOCKED → BOOKED**
- [ ] **cancel_booking() updates seat status** and booking status
- [ ] **Pricing strategies different** (weekday vs weekend vs premium)
- [ ] **All datetime fields** use datetime module
- [ ] **Type hints** on all parameters and return types
- [ ] **No mutable default args** (use field(default_factory=...))
- [ ] **Thread safety:** every mutable state has a lock
- [ ] **Handles concurrent access:** tested scenario with two users

---

## Mental Model

```
┌─────────────────────────────────────────────┐
│ BOOKING FLOW (with concurrency safety)      │
├─────────────────────────────────────────────┤
│ 1. User selects seats (Seat.status=search) │
│ 2. Call lock_seats() [ATOMIC per seat]      │
│    → Seat.status = LOCKED                   │
│    → lock_expiry = now + 10min              │
│ 3. User proceeds to payment                 │
│    ⏰ Lock holds seat for 10 min            │
│ 4. Payment result (success/fail):           │
│    ✓ CONFIRM: lock_seats → confirm_booking │
│      Seat.status = BOOKED                   │
│    ✗ FAIL: trigger release_seat_locks      │
│      Seat.status = AVAILABLE (freee!)      │
│ 5. If timeout (10 min passed):              │
│    Lazy: next user sees expired lock,       │
│    auto-reclaims seat                       │
└─────────────────────────────────────────────┘

CONCURRENCY PROTECTION:
  User A locks Seat42 ──┐
                        ├─→ Seat42.lock (only 1 thread at a time)
  User B tries Seat42 ──┘
  
  User A wins (first), User B gets rejected immediately.
```

---

← [Elevator](02-elevator.md) | [Next: Splitwise →](04-splitwise.md)