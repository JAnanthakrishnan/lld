← [Parking Lot](01-parking-lot.md) | [Next: BookMyShow →](03-bookmyshow.md)

# Elevator System

> Tests state machines, scheduling algorithms, and concurrency. The depth comes from multiple elevators competing for requests.

---

## Requirements

### Functional
1. Building with N floors and M elevators
2. External requests (floor button: UP/DOWN) and internal requests (floor button inside elevator)
3. Elevators move between floors, open/close doors
4. Scheduling algorithm assigns requests to optimal elevator
5. Weight limit enforcement
6. Emergency stop / maintenance mode
7. Display showing elevator position and direction per floor

### Non-Functional
- Thread-safe: multiple simultaneous requests
- Efficient scheduling (minimize wait time)
- Extensible: easy to swap scheduling algorithms

---

## Implementation

```python
from dataclasses import dataclass, field
from enum import Enum, auto
from typing import Protocol
import threading
import heapq
from collections import deque


class Direction(Enum):
    UP = auto()
    DOWN = auto()
    IDLE = auto()


class ElevatorState(Enum):
    IDLE = auto()
    MOVING_UP = auto()
    MOVING_DOWN = auto()
    DOOR_OPEN = auto()
    MAINTENANCE = auto()


@dataclass(frozen=True)
class Request:
    """A request to go to a specific floor."""
    floor: int
    direction: Direction | None = None  # None for internal requests
    timestamp: float = 0.0


class Elevator:
    """Single elevator with state machine and request queue."""

    def __init__(self, elevator_id: int, min_floor: int, max_floor: int,
                 capacity: int = 10) -> None:
        self.id = elevator_id
        self.min_floor = min_floor
        self.max_floor = max_floor
        self.capacity = capacity
        self.current_floor: int = 0
        self.state: ElevatorState = ElevatorState.IDLE
        self.direction: Direction = Direction.IDLE
        self.current_load: int = 0
        self._stops: set[int] = set()  # Floors to stop at
        self._lock = threading.Lock()

    def add_stop(self, floor: int) -> bool:
        """Add a floor stop. Returns False if elevator is in maintenance."""
        with self._lock:
            if self.state == ElevatorState.MAINTENANCE:
                return False
            if floor < self.min_floor or floor > self.max_floor:
                return False
            self._stops.add(floor)
            if self.state == ElevatorState.IDLE:
                self._update_direction(floor)
            return True

    def _update_direction(self, target: int) -> None:
        if target > self.current_floor:
            self.direction = Direction.UP
            self.state = ElevatorState.MOVING_UP
        elif target < self.current_floor:
            self.direction = Direction.DOWN
            self.state = ElevatorState.MOVING_DOWN
        else:
            self.direction = Direction.IDLE

    def move_one_floor(self) -> None:
        """Move one floor in current direction. Call repeatedly to simulate."""
        with self._lock:
            if self.state == ElevatorState.MAINTENANCE:
                return
            if not self._stops:
                self.state = ElevatorState.IDLE
                self.direction = Direction.IDLE
                return

            if self.direction == Direction.UP:
                self.current_floor += 1
            elif self.direction == Direction.DOWN:
                self.current_floor -= 1

            if self.current_floor in self._stops:
                self._stops.discard(self.current_floor)
                self.state = ElevatorState.DOOR_OPEN
                # After door closes, decide next direction
                self._decide_next_direction()

    def _decide_next_direction(self) -> None:
        """SCAN algorithm: continue in current direction if stops remain."""
        if not self._stops:
            self.state = ElevatorState.IDLE
            self.direction = Direction.IDLE
            return

        has_above = any(f > self.current_floor for f in self._stops)
        has_below = any(f < self.current_floor for f in self._stops)

        if self.direction == Direction.UP and has_above:
            self.state = ElevatorState.MOVING_UP
        elif self.direction == Direction.DOWN and has_below:
            self.state = ElevatorState.MOVING_DOWN
        elif has_above:
            self.direction = Direction.UP
            self.state = ElevatorState.MOVING_UP
        elif has_below:
            self.direction = Direction.DOWN
            self.state = ElevatorState.MOVING_DOWN
        else:
            self.state = ElevatorState.IDLE
            self.direction = Direction.IDLE

    @property
    def is_idle(self) -> bool:
        return self.state == ElevatorState.IDLE

    @property
    def stop_count(self) -> int:
        return len(self._stops)

    def set_maintenance(self) -> None:
        with self._lock:
            self.state = ElevatorState.MAINTENANCE
            self._stops.clear()


# ─── Scheduling Strategy ────────────────────────────────

class SchedulingStrategy(Protocol):
    def select_elevator(
        self, request: Request, elevators: list[Elevator]
    ) -> Elevator | None: ...


class NearestElevatorStrategy:
    """Assign to the nearest idle or same-direction elevator."""

    def select_elevator(
        self, request: Request, elevators: list[Elevator]
    ) -> Elevator | None:
        best: Elevator | None = None
        best_distance = float("inf")

        for elevator in elevators:
            if elevator.state == ElevatorState.MAINTENANCE:
                continue

            distance = abs(elevator.current_floor - request.floor)

            # Prefer idle elevators
            if elevator.is_idle and distance < best_distance:
                best = elevator
                best_distance = distance
                continue

            # Prefer same-direction elevators that haven't passed the floor
            if (request.direction == Direction.UP
                    and elevator.direction == Direction.UP
                    and elevator.current_floor <= request.floor
                    and distance < best_distance):
                best = elevator
                best_distance = distance
            elif (request.direction == Direction.DOWN
                  and elevator.direction == Direction.DOWN
                  and elevator.current_floor >= request.floor
                  and distance < best_distance):
                best = elevator
                best_distance = distance

        # Fallback: any non-maintenance elevator
        if best is None:
            for elevator in elevators:
                if elevator.state != ElevatorState.MAINTENANCE:
                    best = elevator
                    break

        return best


class LeastLoadStrategy:
    """Assign to elevator with fewest pending stops."""

    def select_elevator(
        self, request: Request, elevators: list[Elevator]
    ) -> Elevator | None:
        available = [
            e for e in elevators
            if e.state != ElevatorState.MAINTENANCE
        ]
        if not available:
            return None
        return min(available, key=lambda e: e.stop_count)


# ─── Elevator Controller (Mediator) ─────────────────────

class ElevatorController:
    """Central controller that dispatches requests to elevators."""

    def __init__(
        self,
        elevators: list[Elevator],
        strategy: SchedulingStrategy,
    ) -> None:
        self._elevators = elevators
        self._strategy = strategy
        self._lock = threading.Lock()

    def request_elevator(self, floor: int, direction: Direction) -> bool:
        """External request: someone on a floor presses UP or DOWN."""
        request = Request(floor=floor, direction=direction)
        with self._lock:
            elevator = self._strategy.select_elevator(request, self._elevators)
        if elevator is None:
            return False
        return elevator.add_stop(floor)

    def request_floor(self, elevator_id: int, floor: int) -> bool:
        """Internal request: someone inside elevator presses a floor button."""
        for elevator in self._elevators:
            if elevator.id == elevator_id:
                return elevator.add_stop(floor)
        return False

    def get_status(self) -> list[dict]:
        return [
            {
                "id": e.id,
                "floor": e.current_floor,
                "state": e.state.name,
                "direction": e.direction.name,
                "stops": sorted(e._stops),
            }
            for e in self._elevators
        ]


# ─── Usage ───────────────────────────────────────────────

def main() -> None:
    elevators = [
        Elevator(elevator_id=i, min_floor=0, max_floor=20)
        for i in range(3)
    ]
    controller = ElevatorController(elevators, NearestElevatorStrategy())

    # Person on floor 5 wants to go UP
    controller.request_elevator(floor=5, direction=Direction.UP)
    # Person inside elevator 0 presses floor 10
    controller.request_floor(elevator_id=0, floor=10)

    print(controller.get_status())
```

---

## Design Patterns Applied

| Pattern | Where | Why |
|---------|-------|-----|
| **State** | `ElevatorState` enum + behavior | Elevator behavior depends on state (IDLE→MOVING→DOOR_OPEN) |
| **Strategy** | `SchedulingStrategy` | Swap scheduling algorithms (Nearest, LeastLoad, SCAN) |
| **Mediator** | `ElevatorController` | Reduces N-to-N (floors↔elevators) to N-to-1 |
| **Command** | `Request` dataclass | Encapsulates floor request as an object for queuing |

## Concurrency Concerns
- Per-elevator locks for stop management
- Controller lock for strategy selection
- State transitions are atomic within lock scope

## Common Follow-up Questions
1. **"How to handle VIP/priority floors?"** — Priority queue for stops, VIP requests preempt regular
2. **"What if an elevator breaks down?"** — Set to MAINTENANCE, redistribute its stops
3. **"How to optimize for rush hour?"** — Zone-based: elevators 1-2 serve floors 1-10, elevator 3 serves 11-20
4. **"How to add a display per floor?"** — Observer: elevators notify floor displays on position change

---

### ELI10
Elevators are like taxis in a building. When you call one, a dispatcher (controller) picks the best one based on who's closest and least busy. Each elevator follows a set of stops in order, like a bus route.

### Revision Checklist
- [ ] Can I implement an elevator state machine?
- [ ] Can I implement at least 2 scheduling strategies?
- [ ] Can I explain SCAN vs LOOK vs Nearest?
- [ ] Can I handle concurrent requests safely?
- [ ] Can I handle elevator maintenance mode?

---

← [Parking Lot](01-parking-lot.md) | [Next: BookMyShow →](03-bookmyshow.md)
