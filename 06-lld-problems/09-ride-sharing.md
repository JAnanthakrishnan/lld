← [Food Delivery](08-food-delivery.md) | [Next: ATM →](10-atm.md)

# Ride Sharing App

Design a ride-sharing system like Uber/Lyft supporting ride requests, driver matching, dynamic pricing, real-time tracking, and ratings.

## Requirements

**Core Features:**
- Riders can request rides specifying pickup/dropoff locations
- Drivers can accept/reject ride requests
- Smart matching algorithm to pair riders with nearby drivers
- Dynamic pricing based on demand and distance
- Complete trip lifecycle management (requested → matched → in-progress → completed)
- Rating system for both riders and drivers
- Real-time status updates

**Non-Functional:**
- Handle concurrent requests from multiple riders/drivers
- Support multiple matching strategies (nearest driver, fastest ETA, price optimization)
- Accurate distance/fare calculation
- Type-safe implementation with proper abstractions

---

## Entities & Implementation

```python
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Protocol, Optional, List, Tuple
from abc import ABC, abstractmethod
from queue import PriorityQueue
import threading
from math import sqrt

class RideStatus(Enum):
    REQUESTED = "requested"
    MATCHED = "matched"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    CANCELLED = "cancelled"

class DriverStatus(Enum):
    OFFLINE = "offline"
    ONLINE = "online"
    ON_RIDE = "on_ride"

class UserRole(Enum):
    RIDER = "rider"
    DRIVER = "driver"
    BOTH = "both"

@dataclass
class Location:
    """Geo-location with coordinates"""
    latitude: float
    longitude: float
    address: str = ""

    def distance_to(self, other: "Location") -> float:
        """Euclidean distance in km (simplified)"""
        dx = (self.latitude - other.latitude) * 111
        dy = (self.longitude - other.longitude) * 111
        return sqrt(dx*dx + dy*dy)

@dataclass
class User:
    """Base user class"""
    user_id: str
    name: str
    phone: str
    email: str
    current_location: Location
    rating: float = 5.0
    total_rides: int = 0

@dataclass
class Rider(User):
    """Rider extending User"""
    preferences: dict = field(default_factory=dict)

@dataclass
class Driver(User):
    """Driver with vehicle info"""
    vehicle_number: str
    vehicle_model: str
    status: DriverStatus = DriverStatus.OFFLINE
    current_ride: Optional["Ride"] = None
    completed_rides: int = 0
    earnings: float = 0.0

@dataclass
class Ride:
    """Ride request"""
    ride_id: str
    rider: Rider
    pickup: Location
    dropoff: Location
    requested_at: datetime = field(default_factory=datetime.now)
    driver: Optional[Driver] = None
    status: RideStatus = RideStatus.REQUESTED
    fare: float = 0.0
    driver_rating: Optional[float] = None
    rider_rating: Optional[float] = None

    def distance(self) -> float:
        return self.pickup.distance_to(self.dropoff)
```

## Pricing Strategy Pattern

```python
class PricingStrategy(Protocol):
    """Protocol for different pricing models"""
    def calculate_fare(self, ride: Ride) -> float:
        """Calculate fare based on ride details"""
        ...

@dataclass
class DistanceBasedPricing:
    """Base fare + per km charge"""
    base_fare: float = 50.0
    per_km_charge: float = 10.0
    per_minute_charge: float = 1.0

    def calculate_fare(self, ride: Ride) -> float:
        distance = ride.distance()
        return self.base_fare + (distance * self.per_km_charge)

@dataclass
class SurgeBasedPricing:
    """Dynamic pricing based on demand"""
    base_strategy: PricingStrategy
    surge_multiplier: float = 1.0

    def calculate_fare(self, ride: Ride) -> float:
        base_fare = self.base_strategy.calculate_fare(ride)
        return base_fare * self.surge_multiplier

    def update_surge_multiplier(self, demand_ratio: float):
        """Higher demand increases multiplier"""
        self.surge_multiplier = max(1.0, 1.0 + (demand_ratio - 1.0) * 0.5)
```

## Matching Strategy Pattern

```python
class MatchingStrategy(Protocol):
    """Protocol for ride-driver matching"""
    def find_best_driver(
        self, ride: Ride, available_drivers: List[Driver]
    ) -> Optional[Driver]:
        ...

@dataclass
class NearestDriverMatcher:
    """Match with geographically closest driver"""
    max_distance_km: float = 10.0

    def find_best_driver(
        self, ride: Ride, available_drivers: List[Driver]
    ) -> Optional[Driver]:
        closest_driver = None
        min_distance = self.max_distance_km

        for driver in available_drivers:
            dist = ride.pickup.distance_to(driver.current_location)
            if dist < min_distance:
                min_distance = dist
                closest_driver = driver
        return closest_driver

@dataclass
class PriceOptimizedMatcher:
    """Match considering driver acceptance probability"""
    pricing: PricingStrategy

    def find_best_driver(
        self, ride: Ride, available_drivers: List[Driver]
    ) -> Optional[Driver]:
        if not available_drivers:
            return None
        best_score = float('-inf')
        best_driver = None

        for driver in available_drivers:
            distance = ride.pickup.distance_to(driver.current_location)
            rating = driver.rating
            score = (rating / 5.0) - (distance / 10.0)

            if score > best_score:
                best_score = score
                best_driver = driver
        return best_driver
```

## State Pattern for Trip Lifecycle

```python
class RideState(ABC):
    """Abstract state for ride lifecycle"""
    @abstractmethod
    def request_ride(self, ride_context: "RideContext"):
        pass

    @abstractmethod
    def accept_ride(self, ride_context: "RideContext", driver: Driver):
        pass

    @abstractmethod
    def start_ride(self, ride_context: "RideContext"):
        pass

    @abstractmethod
    def complete_ride(self, ride_context: "RideContext"):
        pass

    @abstractmethod
    def cancel_ride(self, ride_context: "RideContext"):
        pass

class RequestedState(RideState):
    def request_ride(self, ctx): pass
    def accept_ride(self, ctx, driver):
        ctx.ride.driver = driver
        ctx.set_state(MatchedState())
    def start_ride(self, ctx): 
        raise ValueError("Cannot start before match")
    def complete_ride(self, ctx): 
        raise ValueError("Ride not in progress")
    def cancel_ride(self, ctx):
        ctx.ride.status = RideStatus.CANCELLED
        ctx.set_state(CancelledState())

class MatchedState(RideState):
    def request_ride(self, ctx): pass
    def accept_ride(self, ctx, driver): pass
    def start_ride(self, ctx):
        ctx.ride.status = RideStatus.IN_PROGRESS
        ctx.set_state(InProgressState())
    def complete_ride(self, ctx): 
        raise ValueError("Ride not started")
    def cancel_ride(self, ctx):
        ctx.ride.status = RideStatus.CANCELLED
        ctx.set_state(CancelledState())

class InProgressState(RideState):
    def request_ride(self, ctx): pass
    def accept_ride(self, ctx, driver): pass
    def start_ride(self, ctx): pass
    def complete_ride(self, ctx):
        ctx.ride.status = RideStatus.COMPLETED
        ctx.set_state(CompletedState())
    def cancel_ride(self, ctx): 
        raise ValueError("Cannot cancel active ride")

class CompletedState(RideState):
    def request_ride(self, ctx): pass
    def accept_ride(self, ctx, driver): pass
    def start_ride(self, ctx): pass
    def complete_ride(self, ctx): pass
    def cancel_ride(self, ctx): pass

class CancelledState(RideState):
    def request_ride(self, ctx): pass
    def accept_ride(self, ctx, driver): pass
    def start_ride(self, ctx): pass
    def complete_ride(self, ctx): pass
    def cancel_ride(self, ctx): pass

@dataclass
class RideContext:
    """Context for state management"""
    ride: Ride
    state: RideState = field(default_factory=RequestedState)

    def set_state(self, state: RideState):
        self.state = state

    def request_ride(self):
        self.state.request_ride(self)

    def accept_ride(self, driver: Driver):
        self.state.accept_ride(self, driver)

    def start_ride(self):
        self.state.start_ride(self)

    def complete_ride(self):
        self.state.complete_ride(self)

    def cancel_ride(self):
        self.state.cancel_ride(self)
```

## Ride Sharing Service (Main Orchestrator)

```python
@dataclass
class RideSharingService:
    """Main service orchestrating rides"""
    rides: dict[str, RideContext] = field(default_factory=dict)
    drivers: dict[str, Driver] = field(default_factory=dict)
    available_drivers: PriorityQueue = field(default_factory=PriorityQueue)
    pricing_strategy: PricingStrategy = field(
        default_factory=DistanceBasedPricing
    )
    matching_strategy: MatchingStrategy = field(
        default_factory=NearestDriverMatcher
    )
    lock: threading.Lock = field(default_factory=threading.Lock)

    def register_driver(self, driver: Driver) -> bool:
        """Register driver in system"""
        with self.lock:
            if driver.user_id not in self.drivers:
                self.drivers[driver.user_id] = driver
                return True
        return False

    def driver_online(self, driver_id: str) -> bool:
        """Mark driver as online"""
        with self.lock:
            driver = self.drivers.get(driver_id)
            if driver:
                driver.status = DriverStatus.ONLINE
                return True
        return False

    def driver_offline(self, driver_id: str) -> bool:
        """Mark driver as offline"""
        with self.lock:
            driver = self.drivers.get(driver_id)
            if driver:
                driver.status = DriverStatus.OFFLINE
        return True

    def request_ride(self, rider: Rider, dropoff: Location) -> Optional[str]:
        """Create ride request"""
        ride = Ride(
            ride_id=f"ride_{len(self.rides)}",
            rider=rider,
            pickup=rider.current_location,
            dropoff=dropoff,
        )
        
        context = RideContext(ride=ride)
        with self.lock:
            self.rides[ride.ride_id] = context

        self._match_ride(ride.ride_id)
        return ride.ride_id

    def _match_ride(self, ride_id: str):
        """Match rider with available driver"""
        with self.lock:
            ride_ctx = self.rides.get(ride_id)
            if not ride_ctx:
                return

            available = [
                d for d in self.drivers.values()
                if d.status == DriverStatus.ONLINE
            ]

            best_driver = self.matching_strategy.find_best_driver(
                ride_ctx.ride, available
            )

            if best_driver:
                ride_ctx.ride.fare = self.pricing_strategy.calculate_fare(
                    ride_ctx.ride
                )
                self._offer_ride_to_driver(ride_id, best_driver)

    def _offer_ride_to_driver(self, ride_id: str, driver: Driver) -> bool:
        """Send ride offer to driver (with timeout)"""
        # Simulates driver acceptance logic
        return True

    def accept_ride(self, ride_id: str, driver: Driver) -> bool:
        """Driver accepts ride"""
        with self.lock:
            ride_ctx = self.rides.get(ride_id)
            if ride_ctx:
                ride_ctx.accept_ride(driver)
                driver.status = DriverStatus.ON_RIDE
                driver.current_ride = ride_ctx.ride
                return True
        return False

    def start_ride(self, ride_id: str) -> bool:
        """Start active ride"""
        with self.lock:
            ride_ctx = self.rides.get(ride_id)
            if ride_ctx:
                ride_ctx.start_ride()
                return True
        return False

    def complete_ride(
        self, ride_id: str, driver_rating: float, rider_rating: float
    ) -> bool:
        """Complete ride with ratings"""
        with self.lock:
            ride_ctx = self.rides.get(ride_id)
            if ride_ctx and ride_ctx.ride.status == RideStatus.IN_PROGRESS:
                ride_ctx.ride.driver_rating = driver_rating
                ride_ctx.ride.rider_rating = rider_rating
                ride_ctx.complete_ride()

                driver = ride_ctx.ride.driver
                rider = ride_ctx.ride.rider

                # Update stats
                driver.completed_rides += 1
                driver.earnings += ride_ctx.ride.fare
                driver.status = DriverStatus.ONLINE
                driver.current_ride = None
                driver.rating = (driver.rating + driver_rating) / 2

                rider.total_rides += 1
                rider.rating = (rider.rating + rider_rating) / 2

                return True
        return False

    def cancel_ride(self, ride_id: str) -> bool:
        """Cancel pending ride"""
        with self.lock:
            ride_ctx = self.rides.get(ride_id)
            if ride_ctx and ride_ctx.ride.status in [
                RideStatus.REQUESTED, RideStatus.MATCHED
            ]:
                ride_ctx.cancel_ride()
                return True
        return False

    def update_demand_surge(self, pending_rides: int, online_drivers: int):
        """Update surge multiplier based on demand"""
        if isinstance(self.pricing_strategy, SurgeBasedPricing):
            ratio = pending_rides / max(online_drivers, 1)
            self.pricing_strategy.update_surge_multiplier(ratio)

    def get_ride_status(self, ride_id: str) -> Optional[RideStatus]:
        """Get current ride status"""
        with self.lock:
            ride_ctx = self.rides.get(ride_id)
            return ride_ctx.ride.status if ride_ctx else None

    def get_driver_stats(self, driver_id: str) -> Optional[dict]:
        """Get driver statistics"""
        with self.lock:
            driver = self.drivers.get(driver_id)
            if driver:
                return {
                    "completed_rides": driver.completed_rides,
                    "earnings": driver.earnings,
                    "rating": driver.rating,
                    "status": driver.status.value,
                }
        return None
```

## Usage Example

```python
def main():
    service = RideSharingService(
        pricing_strategy=DistanceBasedPricing(),
        matching_strategy=NearestDriverMatcher(),
    )

    # Register drivers
    driver1 = Driver(
        user_id="d1", name="John", phone="9876543210",
        email="john@uber.com",
        current_location=Location(28.6139, 77.2090, "Delhi"),
        vehicle_number="DL01AB1234", vehicle_model="Innova",
    )

    driver2 = Driver(
        user_id="d2", name="Mike", phone="9123456789",
        email="mike@uber.com",
        current_location=Location(28.5244, 77.1855, "Delhi"),
        vehicle_number="DL02XY5678", vehicle_model="Swift",
    )

    service.register_driver(driver1)
    service.register_driver(driver2)
    service.driver_online("d1")
    service.driver_online("d2")

    # Rider requests ride
    rider = Rider(
        user_id="r1", name="Alice", phone="9111111111",
        email="alice@gmail.com",
        current_location=Location(28.6100, 77.2100, "Delhi"),
    )

    dropoff = Location(28.5500, 77.1500, "Delhi")
    ride_id = service.request_ride(rider, dropoff)

    # Driver accepts
    ride_ctx = service.rides[ride_id]
    service.accept_ride(ride_id, driver1)
    print(f"Ride {ride_id} matched with {driver1.name}")

    # Start and complete
    service.start_ride(ride_id)
    service.complete_ride(ride_id, driver_rating=4.5, rider_rating=4.8)

    print(f"Driver stats: {service.get_driver_stats('d1')}")

if __name__ == "__main__":
    main()
```

---

## Concurrency Considerations

1. **Thread-Safety:** `threading.Lock` protects shared state (rides dict, drivers dict, status updates)
2. **Driver Availability:** Use priority queue for efficient nearest-driver lookup
3. **Concurrent Requests:** Multiple threads handle simultaneous ride requests without race conditions
4. **Atomic Operations:** Lock held during state transitions to prevent inconsistent states
5. **Rider Timeout:** Implement timeout mechanism if no driver accepts within N seconds

---

## Follow-Up Questions

1. **Caching & Geospatial Queries:** How would you optimize driver lookup using Redis geospatial indices instead of iterating all drivers?
2. **Payment Processing:** Design payment flow with multiple payment methods, refunds, and receipts.
3. **Analytics & Reporting:** Track metrics like ride duration, fare trends, driver efficiency. Which storage system?
4. **Scheduled Rides:** Extend system to support advance bookings and recurring rides.
5. **Cancellation Penalties:** Implement cancellation fee logic considering rider/driver cancellation patterns.

---

## ELI10 Explanation

Imagine you're outside needing a ride home. You raise your hand (request), and the nearest taxi driver sees you and comes over (matching). You agree on the price (pricing), get in, and the driver takes you to your destination (trip). When you arrive, you both rate each other (ratings). The system keeps track of all drivers' locations to find you the best one!

---

## Implementation Checklist

- [ ] Entity classes: User, Rider, Driver, Ride, Location
- [ ] Enums: RideStatus, DriverStatus, UserRole
- [ ] PricingStrategy protocol with DistanceBasedPricing and SurgeBasedPricing
- [ ] MatchingStrategy protocol with NearestDriverMatcher and PriceOptimizedMatcher
- [ ] RideState abstract class with all state implementations
- [ ] RideContext for state management
- [ ] RideSharingService with thread-safe operations
- [ ] Request ride flow with matching and pricing
- [ ] Accept ride with driver assignment
- [ ] Start and complete ride with ratings
- [ ] Cancel ride functionality
- [ ] Driver online/offline status management
- [ ] Concurrent request handling with locks
- [ ] Driver and ride statistics tracking
- [ ] Usage example demonstrating full flow

---

← [Food Delivery](08-food-delivery.md) | [Next: ATM →](10-atm.md)