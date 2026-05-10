← [Overview](00-overview.md) | [Next: Elevator →](02-elevator.md)

# Parking Lot System

> The "Hello World" of LLD interviews. Deceptively simple — the depth comes from concurrency, pricing strategies, and extensibility.

---

## Requirements

### Functional Requirements
1. Multi-level parking lot with different spot sizes (compact, regular, large)
2. Support different vehicle types (motorcycle, car, truck)
3. Entry/exit through gates with ticket issuance
4. Automated spot assignment based on vehicle type
5. Hourly pricing with different rates per vehicle/spot type
6. Display board showing available spots per level
7. Payment processing at exit

### Non-Functional Requirements
- Thread-safe: multiple vehicles entering/exiting simultaneously
- Extensible: easy to add new vehicle types, pricing rules
- O(1) or O(log n) spot lookup

---

## Domain Modeling

### Entities
```
Vehicle (motorcycle, car, truck)
ParkingLot → contains Levels → contains Spots
Gate (entry/exit)
Ticket (vehicle + spot + timestamps)
Payment (ticket + amount)
DisplayBoard (availability per level)
PricingStrategy (hourly rates)
```

### Relationships
```
ParkingLot ◆──── Level ◆──── Spot
Vehicle ────── Ticket ────── Spot
Gate ────── ParkingLot
DisplayBoard ────── ParkingLot
PricingStrategy ────── ParkingLot
```

---

## Class Diagram (ASCII)

```
┌─────────────────┐       ┌──────────────────┐
│   ParkingLot    │       │  DisplayBoard    │
├─────────────────┤       ├──────────────────┤
│ levels          │◄──────│ parking_lot      │
│ entry_gates     │       │ show_available() │
│ exit_gates      │       └──────────────────┘
│ pricing         │
├─────────────────┤       ┌──────────────────┐
│ park(vehicle)   │       │ PricingStrategy  │
│ unpark(ticket)  │       ├──────────────────┤
│ get_available() │       │ calculate(ticket)│
└────────┬────────┘       └──────────────────┘
         │ 1:N
┌────────▼────────┐
│     Level       │
├─────────────────┤
│ spots           │
│ level_number    │
├─────────────────┤
│ find_spot(type) │
│ free_spot(spot) │
└────────┬────────┘
         │ 1:N
┌────────▼────────┐       ┌──────────────────┐
│      Spot       │       │    Vehicle       │
├─────────────────┤       ├──────────────────┤
│ spot_id         │◄──────│ license_plate    │
│ spot_type       │       │ vehicle_type     │
│ vehicle (opt)   │       └──────────────────┘
│ is_available    │
├─────────────────┤       ┌──────────────────┐
│ assign(vehicle) │       │    Ticket        │
│ free()          │       ├──────────────────┤
│ fits(vtype)     │       │ vehicle          │
└─────────────────┘       │ spot             │
                          │ entry_time       │
                          │ exit_time        │
                          └──────────────────┘
```

---

## Implementation

```python
from dataclasses import dataclass, field
from datetime import datetime
from decimal import Decimal
from enum import Enum, auto
from typing import Protocol
import threading
import uuid


# ─── Enums ───────────────────────────────────────────────

class VehicleType(Enum):
    MOTORCYCLE = auto()
    CAR = auto()
    TRUCK = auto()

class SpotType(Enum):
    COMPACT = auto()    # fits motorcycle
    REGULAR = auto()    # fits motorcycle, car
    LARGE = auto()      # fits motorcycle, car, truck


# ─── Value Objects ───────────────────────────────────────

VEHICLE_TO_SPOT_COMPATIBILITY: dict[VehicleType, list[SpotType]] = {
    VehicleType.MOTORCYCLE: [SpotType.COMPACT, SpotType.REGULAR, SpotType.LARGE],
    VehicleType.CAR: [SpotType.REGULAR, SpotType.LARGE],
    VehicleType.TRUCK: [SpotType.LARGE],
}


@dataclass(frozen=True)
class Vehicle:
    license_plate: str
    vehicle_type: VehicleType


# ─── Spot (Thread-Safe) ─────────────────────────────────

class Spot:
    """Represents a single parking spot. Thread-safe assignment."""

    def __init__(self, spot_id: str, spot_type: SpotType, level: int) -> None:
        self.spot_id = spot_id
        self.spot_type = spot_type
        self.level = level
        self._vehicle: Vehicle | None = None
        self._lock = threading.Lock()

    @property
    def is_available(self) -> bool:
        return self._vehicle is None

    @property
    def vehicle(self) -> Vehicle | None:
        return self._vehicle

    def fits(self, vehicle_type: VehicleType) -> bool:
        return self.spot_type in VEHICLE_TO_SPOT_COMPATIBILITY[vehicle_type]

    def try_assign(self, vehicle: Vehicle) -> bool:
        """Atomically try to assign a vehicle. Returns True if successful."""
        with self._lock:
            if self._vehicle is not None:
                return False
            if not self.fits(vehicle.vehicle_type):
                return False
            self._vehicle = vehicle
            return True

    def free(self) -> Vehicle | None:
        """Free the spot and return the vehicle that was parked."""
        with self._lock:
            vehicle = self._vehicle
            self._vehicle = None
            return vehicle


# ─── Level ───────────────────────────────────────────────

class Level:
    def __init__(self, level_number: int, spots: list[Spot]) -> None:
        self.level_number = level_number
        self._spots = spots

    def find_available_spot(self, vehicle_type: VehicleType) -> Spot | None:
        """Find first available spot that fits the vehicle type."""
        # Prefer spots that are the tightest fit (compact before regular before large)
        compatible = VEHICLE_TO_SPOT_COMPATIBILITY[vehicle_type]
        for preferred_type in compatible:
            for spot in self._spots:
                if spot.spot_type == preferred_type and spot.is_available:
                    return spot
        return None

    def get_availability(self) -> dict[SpotType, int]:
        """Return count of available spots per type."""
        counts: dict[SpotType, int] = {t: 0 for t in SpotType}
        for spot in self._spots:
            if spot.is_available:
                counts[spot.spot_type] += 1
        return counts


# ─── Ticket ──────────────────────────────────────────────

@dataclass
class Ticket:
    ticket_id: str
    vehicle: Vehicle
    spot: Spot
    entry_time: datetime
    exit_time: datetime | None = None

    @property
    def duration_hours(self) -> Decimal:
        end = self.exit_time or datetime.now()
        seconds = (end - self.entry_time).total_seconds()
        # Round up to nearest hour
        hours = Decimal(str(seconds)) / Decimal("3600")
        return hours.quantize(Decimal("1"), rounding="ROUND_CEILING")


# ─── Pricing Strategy ───────────────────────────────────

class PricingStrategy(Protocol):
    def calculate(self, ticket: Ticket) -> Decimal: ...


class HourlyPricing:
    """Simple hourly rate based on vehicle type."""

    RATES: dict[VehicleType, Decimal] = {
        VehicleType.MOTORCYCLE: Decimal("2.00"),
        VehicleType.CAR: Decimal("5.00"),
        VehicleType.TRUCK: Decimal("10.00"),
    }

    def calculate(self, ticket: Ticket) -> Decimal:
        rate = self.RATES[ticket.vehicle.vehicle_type]
        return rate * ticket.duration_hours


class WeekendSurchargePricing:
    """Hourly pricing with weekend surcharge."""

    def __init__(self, base: PricingStrategy, surcharge: Decimal = Decimal("1.5")) -> None:
        self._base = base
        self._surcharge = surcharge

    def calculate(self, ticket: Ticket) -> Decimal:
        base_cost = self._base.calculate(ticket)
        if ticket.entry_time.weekday() >= 5:  # Saturday=5, Sunday=6
            return base_cost * self._surcharge
        return base_cost


class TieredPricing:
    """First 2 hours at base rate, then 1.5x after."""

    RATES: dict[VehicleType, Decimal] = {
        VehicleType.MOTORCYCLE: Decimal("2.00"),
        VehicleType.CAR: Decimal("5.00"),
        VehicleType.TRUCK: Decimal("10.00"),
    }

    def calculate(self, ticket: Ticket) -> Decimal:
        hours = ticket.duration_hours
        rate = self.RATES[ticket.vehicle.vehicle_type]
        if hours <= 2:
            return rate * hours
        base = rate * Decimal("2")
        overtime = rate * Decimal("1.5") * (hours - Decimal("2"))
        return base + overtime


# ─── Display Board ───────────────────────────────────────

class DisplayBoard:
    """Shows real-time availability. Observes ParkingLot state."""

    def __init__(self, parking_lot: "ParkingLot") -> None:
        self._lot = parking_lot

    def show(self) -> dict[int, dict[SpotType, int]]:
        availability: dict[int, dict[SpotType, int]] = {}
        for level in self._lot._levels:
            availability[level.level_number] = level.get_availability()
        return availability


# ─── Parking Lot (Facade) ───────────────────────────────

class ParkingLotFullError(Exception):
    pass


class InvalidTicketError(Exception):
    pass


@dataclass
class Payment:
    ticket: Ticket
    amount: Decimal
    paid_at: datetime = field(default_factory=datetime.now)


class ParkingLot:
    """Main facade. Coordinates parking operations."""

    def __init__(
        self,
        name: str,
        levels: list[Level],
        pricing: PricingStrategy,
    ) -> None:
        self.name = name
        self._levels = levels
        self._pricing = pricing
        self._active_tickets: dict[str, Ticket] = {}
        self._lock = threading.Lock()

    def park(self, vehicle: Vehicle) -> Ticket:
        """
        Assign a spot and issue a ticket.
        Thread-safe: spot.try_assign is atomic.
        """
        for level in self._levels:
            spot = level.find_available_spot(vehicle.vehicle_type)
            if spot is not None and spot.try_assign(vehicle):
                ticket = Ticket(
                    ticket_id=str(uuid.uuid4()),
                    vehicle=vehicle,
                    spot=spot,
                    entry_time=datetime.now(),
                )
                with self._lock:
                    self._active_tickets[ticket.ticket_id] = ticket
                return ticket

        raise ParkingLotFullError(
            f"No available spot for {vehicle.vehicle_type.name}"
        )

    def unpark(self, ticket_id: str) -> Payment:
        """Process exit: calculate payment, free spot."""
        with self._lock:
            ticket = self._active_tickets.pop(ticket_id, None)

        if ticket is None:
            raise InvalidTicketError(f"Ticket {ticket_id} not found")

        ticket.exit_time = datetime.now()
        amount = self._pricing.calculate(ticket)
        ticket.spot.free()

        return Payment(ticket=ticket, amount=amount)

    def get_availability(self) -> dict[int, dict[SpotType, int]]:
        return {
            level.level_number: level.get_availability()
            for level in self._levels
        }


# ─── Factory for Building a ParkingLot ──────────────────

class ParkingLotBuilder:
    """Fluent builder for constructing a ParkingLot."""

    def __init__(self, name: str) -> None:
        self._name = name
        self._levels: list[Level] = []
        self._pricing: PricingStrategy = HourlyPricing()

    def add_level(
        self,
        compact: int = 0,
        regular: int = 0,
        large: int = 0,
    ) -> "ParkingLotBuilder":
        level_num = len(self._levels)
        spots: list[Spot] = []
        for i in range(compact):
            spots.append(Spot(f"L{level_num}-C{i}", SpotType.COMPACT, level_num))
        for i in range(regular):
            spots.append(Spot(f"L{level_num}-R{i}", SpotType.REGULAR, level_num))
        for i in range(large):
            spots.append(Spot(f"L{level_num}-G{i}", SpotType.LARGE, level_num))
        self._levels.append(Level(level_num, spots))
        return self

    def with_pricing(self, pricing: PricingStrategy) -> "ParkingLotBuilder":
        self._pricing = pricing
        return self

    def build(self) -> ParkingLot:
        return ParkingLot(self._name, self._levels, self._pricing)


# ─── Usage Example ───────────────────────────────────────

def main() -> None:
    lot = (
        ParkingLotBuilder("Downtown Garage")
        .add_level(compact=10, regular=20, large=5)
        .add_level(compact=10, regular=20, large=5)
        .with_pricing(WeekendSurchargePricing(HourlyPricing()))
        .build()
    )

    car = Vehicle("ABC-123", VehicleType.CAR)
    truck = Vehicle("XYZ-789", VehicleType.TRUCK)

    ticket1 = lot.park(car)
    ticket2 = lot.park(truck)

    print(f"Car parked at spot {ticket1.spot.spot_id}")
    print(f"Truck parked at spot {ticket2.spot.spot_id}")
    print(f"Availability: {lot.get_availability()}")

    payment = lot.unpark(ticket1.ticket_id)
    print(f"Car payment: ${payment.amount}")
```

---

## Design Patterns Applied

| Pattern | Where | Why |
|---------|-------|-----|
| **Strategy** | `PricingStrategy` | Different pricing rules swappable at runtime |
| **Decorator** | `WeekendSurchargePricing` wraps base pricing | Add behavior (surcharge) without modifying base |
| **Builder** | `ParkingLotBuilder` | Complex construction with many optional params |
| **Facade** | `ParkingLot` class | Single entry point hiding Level/Spot complexity |
| **Template** | Spot assignment tries tightest fit first | Algorithm skeleton: iterate compatible types in order |

## Concurrency Concerns

1. **Spot assignment**: `Spot.try_assign()` uses a per-spot lock — multiple threads can try different spots simultaneously
2. **Ticket tracking**: `_active_tickets` dict protected by a lot-level lock
3. **Race condition avoided**: Even if `find_available_spot` returns the same spot to two threads, only one `try_assign` will succeed
4. **Display board**: Read-only; eventual consistency is acceptable

## Extensibility Discussion

| Change Request | Impact |
|---------------|--------|
| Add electric vehicle spots | New `SpotType.EV`, update compatibility map — no class changes |
| Add valet parking | New `ValetService` class, calls `ParkingLot.park()` internally |
| Add reservation system | New `Reservation` entity + pre-assigned spots |
| Add dynamic pricing | New `DynamicPricing(PricingStrategy)` — pluggable |
| Multiple payment methods | Add `PaymentMethod` Strategy — separate from parking logic |

## Tradeoff Analysis

| Decision | Chosen | Alternative | Why |
|----------|--------|-------------|-----|
| Per-spot locks | ✅ Fine-grained | Lot-level lock | Higher concurrency — spots are independent |
| Linear spot search | ✅ Simple O(n) | Indexed by type O(1) | Good enough for most lots; optimize if profiled |
| String ticket IDs | ✅ UUID | Sequential int | No collision, no coordination needed |
| Tight-fit preference | ✅ Compact→Regular→Large | First available | Better space utilization |

## What Junior Engineers Do Wrong

1. **God class**: Single `ParkingLot` class with all logic — pricing, spot search, payment, display
2. **No concurrency**: Race conditions when two cars try to park in last spot
3. **Hardcoded pricing**: `if vehicle == "car": rate = 5` inside the main class
4. **String-typed everything**: `vehicle_type = "car"` instead of enum
5. **No ticket abstraction**: Just return spot number, losing entry time and vehicle info

## What Senior Engineers Optimize For

1. **Strategy pattern for pricing** — the #1 extensibility point
2. **Thread-safe spot assignment** — the obvious concurrency concern
3. **Builder for complex construction** — parking lots have many config params
4. **Enum types** — type-safe, IDE-friendly, no magic strings
5. **Clean separation**: ParkingLot doesn't know about pricing internals

## Common Follow-up Questions

1. **"How would you handle reserved spots?"** — Add `Reservation` entity with expiry; reserved spots skip availability check
2. **"What about electric vehicle charging?"** — New spot type with `ChargingPort` composition; `EVPricingStrategy` adds charging cost
3. **"How would you scale this to multiple lots?"** — `ParkingLotManager` facade over multiple `ParkingLot` instances; redirect based on availability
4. **"How would you handle the display board updating in real-time?"** — Observer pattern: spots notify board on state change
5. **"What if a ticket is lost?"** — Look up by license plate from active tickets; charge max daily rate as penalty

---

### ELI10
A parking lot is like a big shelf with different-sized boxes. When a toy (car) comes in, we find a box that fits, give a receipt (ticket), and charge based on how long it stays.

### Interview Perspective
Interviewers use this to test: Can you decompose into classes? Can you handle concurrency (spot assignment)? Can you make pricing extensible (Strategy pattern)? Can you use a Builder for complex construction?

### Revision Checklist
- [ ] Can I identify the 6+ entities in a parking lot system?
- [ ] Can I implement thread-safe spot assignment?
- [ ] Can I swap pricing strategies without changing ParkingLot?
- [ ] Can I explain why per-spot locks are better than a global lock?
- [ ] Can I handle follow-ups (reservations, EV charging, multiple lots)?

---

← [Overview](00-overview.md) | [Next: Elevator →](02-elevator.md)
