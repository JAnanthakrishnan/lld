# Multiplayer Game Lobby

## Problem Statement

Design a multiplayer game lobby system supporting room creation, matchmaking, player readiness, and game session launching.

## Requirements

- Players can create, join, and leave game rooms
- Room host controls room settings and can kick players
- All players must ready-up before a game can start
- Rating-based matchmaking for quick-match queuing
- Rooms have configurable min/max players and game type
- Private rooms require an invite/code to join
- Observers notified on room state changes (player join/leave/ready, game start)
- Thread-safe room operations for concurrent access

## Class Diagram

```mermaid
classDiagram
    class PlayerStatus {
        <<enumeration>>
        IDLE
        IN_LOBBY
        READY
        IN_GAME
    }
    class RoomStatus {
        <<enumeration>>
        WAITING
        READY
        IN_GAME
        CLOSED
    }
    class Player {
        +str id
        +str name
        +PlayerStatus status
        +int rating
    }
    class RoomConfig {
        +int max_players
        +int min_players
        +str game_type
        +bool is_private
    }
    class RoomObserver {
        <<protocol>>
        +on_player_joined(room_id, player)
        +on_player_left(room_id, player)
        +on_room_status_changed(room_id, status)
    }
    class Room {
        +str id
        +RoomConfig config
        +Player host
        +dict~str,Player~ players
        +RoomStatus status
        +list~RoomObserver~ observers
        +add_player(player) bool
        +remove_player(player_id) bool
        +set_ready(player_id) bool
        +can_start() bool
        +start_game() bool
    }
    class Matchmaker {
        <<protocol>>
        +find_match(player, rooms) Room?
    }
    class RatingBasedMatchmaker {
        +int rating_range
        +find_match(player, rooms) Room?
    }
    class LobbyService {
        -dict~str,Room~ rooms
        -Lock lock
        +create_room(host, config) Room
        +join_room(player, room_id) bool
        +leave_room(player_id, room_id) bool
        +quick_match(player) Room?
        +list_available_rooms() list~Room~
    }

    Room --> RoomConfig
    Room --> Player
    Room --> RoomObserver
    LobbyService --> Room
    LobbyService --> Matchmaker
    RatingBasedMatchmaker ..|> Matchmaker
    Player --> PlayerStatus
    Room --> RoomStatus
```

## Implementation

```python
from __future__ import annotations

import uuid
import threading
from enum import Enum, auto
from dataclasses import dataclass, field
from typing import Protocol, runtime_checkable


# ── Enums ────────────────────────────────────────────────────────

class PlayerStatus(Enum):
    IDLE = auto()
    IN_LOBBY = auto()
    READY = auto()
    IN_GAME = auto()


class RoomStatus(Enum):
    WAITING = auto()
    READY = auto()
    IN_GAME = auto()
    CLOSED = auto()


# ── Data Models ──────────────────────────────────────────────────

@dataclass
class Player:
    id: str
    name: str
    status: PlayerStatus = PlayerStatus.IDLE
    rating: int = 1000


@dataclass
class RoomConfig:
    max_players: int = 4
    min_players: int = 2
    game_type: str = "default"
    is_private: bool = False


# ── Observer Protocol ────────────────────────────────────────────

@runtime_checkable
class RoomObserver(Protocol):
    def on_player_joined(self, room_id: str, player: Player) -> None: ...
    def on_player_left(self, room_id: str, player: Player) -> None: ...
    def on_room_status_changed(self, room_id: str, status: RoomStatus) -> None: ...


class LoggingObserver:
    def on_player_joined(self, room_id: str, player: Player) -> None:
        print(f"[Room {room_id}] {player.name} joined")

    def on_player_left(self, room_id: str, player: Player) -> None:
        print(f"[Room {room_id}] {player.name} left")

    def on_room_status_changed(self, room_id: str, status: RoomStatus) -> None:
        print(f"[Room {room_id}] status → {status.name}")


# ── Room ─────────────────────────────────────────────────────────

@dataclass
class Room:
    id: str
    config: RoomConfig
    host: Player
    players: dict[str, Player] = field(default_factory=dict)
    status: RoomStatus = RoomStatus.WAITING
    observers: list[RoomObserver] = field(default_factory=list)
    _lock: threading.Lock = field(default_factory=threading.Lock, repr=False)

    def __post_init__(self) -> None:
        self.players[self.host.id] = self.host
        self.host.status = PlayerStatus.IN_LOBBY

    def _notify_join(self, player: Player) -> None:
        for obs in self.observers:
            obs.on_player_joined(self.id, player)

    def _notify_leave(self, player: Player) -> None:
        for obs in self.observers:
            obs.on_player_left(self.id, player)

    def _notify_status(self) -> None:
        for obs in self.observers:
            obs.on_room_status_changed(self.id, self.status)

    def add_player(self, player: Player) -> bool:
        with self._lock:
            if self.status != RoomStatus.WAITING:
                return False
            if len(self.players) >= self.config.max_players:
                return False
            if player.id in self.players:
                return False
            player.status = PlayerStatus.IN_LOBBY
            self.players[player.id] = player
        self._notify_join(player)
        return True

    def remove_player(self, player_id: str) -> bool:
        with self._lock:
            player = self.players.pop(player_id, None)
            if player is None:
                return False
            player.status = PlayerStatus.IDLE
            if not self.players:
                self.status = RoomStatus.CLOSED
                self._notify_status()
                return True
            if player_id == self.host.id:
                self.host = next(iter(self.players.values()))
        self._notify_leave(player)
        return True

    def set_ready(self, player_id: str) -> bool:
        with self._lock:
            player = self.players.get(player_id)
            if player is None or self.status != RoomStatus.WAITING:
                return False
            player.status = PlayerStatus.READY
            if self.can_start():
                self.status = RoomStatus.READY
                self._notify_status()
            return True

    def can_start(self) -> bool:
        count = len(self.players)
        all_ready = all(p.status == PlayerStatus.READY for p in self.players.values())
        return all_ready and self.config.min_players <= count <= self.config.max_players

    def start_game(self) -> bool:
        with self._lock:
            if not self.can_start():
                return False
            self.status = RoomStatus.IN_GAME
            for p in self.players.values():
                p.status = PlayerStatus.IN_GAME
        self._notify_status()
        return True


# ── Matchmaker ───────────────────────────────────────────────────

@runtime_checkable
class Matchmaker(Protocol):
    def find_match(self, player: Player, rooms: list[Room]) -> Room | None: ...


class RatingBasedMatchmaker:
    def __init__(self, rating_range: int = 200) -> None:
        self.rating_range = rating_range

    def find_match(self, player: Player, rooms: list[Room]) -> Room | None:
        best: Room | None = None
        best_diff = float("inf")
        for room in rooms:
            if room.status != RoomStatus.WAITING or room.config.is_private:
                continue
            if len(room.players) >= room.config.max_players:
                continue
            avg = sum(p.rating for p in room.players.values()) / len(room.players)
            diff = abs(player.rating - avg)
            if diff <= self.rating_range and diff < best_diff:
                best, best_diff = room, diff
        return best


# ── Lobby Service ────────────────────────────────────────────────

class LobbyService:
    def __init__(self, matchmaker: Matchmaker | None = None) -> None:
        self._rooms: dict[str, Room] = {}
        self._lock = threading.Lock()
        self._matchmaker = matchmaker or RatingBasedMatchmaker()

    def create_room(self, host: Player, config: RoomConfig | None = None) -> Room:
        config = config or RoomConfig()
        room = Room(id=uuid.uuid4().hex[:8], config=config, host=host)
        with self._lock:
            self._rooms[room.id] = room
        return room

    def join_room(self, player: Player, room_id: str) -> bool:
        room = self._rooms.get(room_id)
        if room is None:
            return False
        return room.add_player(player)

    def leave_room(self, player_id: str, room_id: str) -> bool:
        room = self._rooms.get(room_id)
        if room is None:
            return False
        result = room.remove_player(player_id)
        if room.status == RoomStatus.CLOSED:
            with self._lock:
                self._rooms.pop(room_id, None)
        return result

    def quick_match(self, player: Player) -> Room | None:
        with self._lock:
            available = list(self._rooms.values())
        room = self._matchmaker.find_match(player, available)
        if room and room.add_player(player):
            return room
        # No match found — create a new public room
        new_room = self.create_room(player, RoomConfig(is_private=False))
        return new_room

    def list_available_rooms(self) -> list[Room]:
        with self._lock:
            return [
                r for r in self._rooms.values()
                if r.status == RoomStatus.WAITING
                and not r.config.is_private
                and len(r.players) < r.config.max_players
            ]


# ── Demo ─────────────────────────────────────────────────────────

if __name__ == "__main__":
    lobby = LobbyService()
    obs = LoggingObserver()

    alice = Player(id="p1", name="Alice", rating=1200)
    bob = Player(id="p2", name="Bob", rating=1250)

    room = lobby.create_room(alice, RoomConfig(min_players=2, max_players=4))
    room.observers.append(obs)

    lobby.join_room(bob, room.id)
    room.set_ready("p1")
    room.set_ready("p2")
    room.start_game()

    print(f"Room status: {room.status.name}")
    print(f"Alice: {alice.status.name}, Bob: {bob.status.name}")
```

## Design Patterns Used

| Pattern | Where | Why |
|---------|-------|-----|
| **Observer** | `RoomObserver` / `LoggingObserver` | Decouple room state notifications from consumers |
| **Strategy** | `Matchmaker` protocol / `RatingBasedMatchmaker` | Swap matchmaking algorithms without changing lobby code |
| **Facade** | `LobbyService` | Single entry point for all lobby operations |
| **Factory** | `LobbyService.create_room` | Encapsulate room creation and ID generation |

## Key Tradeoffs

- **In-process lock vs distributed lock** — `threading.Lock` is simple and correct for a single process; a real system would need Redis/ZooKeeper locks for multi-server deployments.
- **Eager room cleanup vs lazy GC** — rooms are removed immediately on last player leaving; an alternative is periodic sweeps, which reduces lock contention but leaks memory temporarily.
- **Rating-only matchmaking** — simple and fast, but ignores latency, wait time, and party size; production systems blend multiple signals with weighted scoring.

## Follow-ups

| Question | Short Answer |
|----------|-------------|
| How would you handle reconnections? | Store session tokens; allow rejoin within a grace period using a `DISCONNECTED` player state. |
| How to scale across multiple servers? | Use a shared store (Redis) for room state and pub/sub for cross-node notifications. |
| How to prevent room-hopping abuse? | Add a cooldown timer or penalty after leaving a ready room. |
| How to support team/party queuing? | Introduce a `Party` entity that joins matchmaking as a unit, constraining rating by the party's aggregate. |
| How to add spectator mode? | Add a `SPECTATOR` player status with read-only access to room events but no ready/start privileges. |
