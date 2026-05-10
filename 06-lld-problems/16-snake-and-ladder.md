← [Kafka Queue](14-kafka-queue.md)

# Snake and Ladder

> A classic OOD interview problem testing board game modeling, turn management, and configurable game rules with snakes/ladders.

---

## Problem Statement

Design a Snake and Ladder game supporting multiple players with a configurable board size, snakes, and ladders. Players take turns rolling dice and moving across the board; landing on a snake sends them down, landing on a ladder moves them up. First player to reach the final cell wins.

**Core Constraints:**
- Configurable board size (default 100)
- Multiple players with sequential turn order
- Configurable snakes (head → tail) and ladders (bottom → top)
- Single or multiple dice support
- A player must land exactly on the last cell to win
- No snake head or ladder bottom on the final cell

---

## Requirements

### Functional Requirements
1. Support 2–4 players with sequential turn order
2. Configurable board size, snakes, and ladders
3. Roll one or more dice (each 1–6), sum determines move distance
4. Apply snake (move down) or ladder (move up) after landing
5. Player must land **exactly** on the final cell to win; overshoot = stay
6. Detect winner and end the game

### Non-Functional Requirements
- Extensible: easy to add rules (e.g., extra turn on 6, multiple dice)
- Testable: deterministic mode via injectable dice
- O(1) snake/ladder lookup per move

---

## Class Diagram

```mermaid
classDiagram
    class GameStatus {
        <<enumeration>>
        NOT_STARTED
        IN_PROGRESS
        FINISHED
    }

    class Snake {
        <<dataclass>>
        +int head
        +int tail
    }

    class Ladder {
        <<dataclass>>
        +int bottom
        +int top
    }

    class Player {
        <<dataclass>>
        +str name
        +int position
    }

    class BoardConfig {
        <<dataclass>>
        +int size
        +list~Snake~ snakes
        +list~Ladder~ ladders
    }

    class Dice {
        +int num_dice
        +roll() int
    }

    class Board {
        +int size
        -dict~int,int~ _snakes
        -dict~int,int~ _ladders
        +get_final_position(int) int
    }

    class SnakeLadderGame {
        -Board board
        -Dice dice
        -list~Player~ players
        -int current_turn
        -GameStatus status
        -Player? winner
        +add_player(str) void
        +play_turn() str
        +get_winner() Player?
    }

    BoardConfig --> Snake
    BoardConfig --> Ladder
    SnakeLadderGame --> Board
    SnakeLadderGame --> Dice
    SnakeLadderGame --> Player
    SnakeLadderGame --> GameStatus
    Board --> Snake
    Board --> Ladder
```

---

## Implementation

```python
from __future__ import annotations

import random
from dataclasses import dataclass, field
from enum import Enum, auto


# ─── Enums ────────────────────────────────────────────────────────

class GameStatus(Enum):
    NOT_STARTED = auto()
    IN_PROGRESS = auto()
    FINISHED = auto()


# ─── Data Classes ─────────────────────────────────────────────────

@dataclass
class Snake:
    head: int   # higher cell
    tail: int   # lower cell

    def __post_init__(self) -> None:
        if self.head <= self.tail:
            raise ValueError(f"Snake head ({self.head}) must be > tail ({self.tail})")


@dataclass
class Ladder:
    bottom: int  # lower cell
    top: int     # higher cell

    def __post_init__(self) -> None:
        if self.bottom >= self.top:
            raise ValueError(f"Ladder bottom ({self.bottom}) must be < top ({self.top})")


@dataclass
class Player:
    name: str
    position: int = 0  # 0 = not yet on the board


@dataclass
class BoardConfig:
    size: int = 100
    snakes: list[Snake] = field(default_factory=list)
    ladders: list[Ladder] = field(default_factory=list)


# ─── Dice ─────────────────────────────────────────────────────────

class Dice:
    def __init__(self, num_dice: int = 1, faces: int = 6) -> None:
        if num_dice < 1 or faces < 1:
            raise ValueError("num_dice and faces must be >= 1")
        self._num_dice = num_dice
        self._faces = faces

    def roll(self) -> int:
        return sum(random.randint(1, self._faces) for _ in range(self._num_dice))


# ─── Board ────────────────────────────────────────────────────────

class Board:
    def __init__(self, config: BoardConfig) -> None:
        self.size = config.size
        self._snakes: dict[int, int] = {}
        self._ladders: dict[int, int] = {}

        for s in config.snakes:
            if s.head >= self.size:
                raise ValueError(f"Snake head {s.head} out of board")
            self._snakes[s.head] = s.tail

        for l in config.ladders:
            if l.top > self.size or l.bottom >= self.size:
                raise ValueError(f"Ladder {l} out of board")
            self._ladders[l.bottom] = l.top

        overlap = set(self._snakes) & set(self._ladders)
        if overlap:
            raise ValueError(f"Cell(s) {overlap} have both snake and ladder")

    def get_final_position(self, position: int) -> int:
        """Apply snake or ladder at the position (at most one hop)."""
        if position in self._snakes:
            return self._snakes[position]
        if position in self._ladders:
            return self._ladders[position]
        return position


# ─── Game ─────────────────────────────────────────────────────────

class SnakeLadderGame:
    MAX_PLAYERS = 4

    def __init__(self, config: BoardConfig, num_dice: int = 1) -> None:
        self._board = Board(config)
        self._dice = Dice(num_dice)
        self._players: list[Player] = []
        self._current_turn: int = 0
        self._status: GameStatus = GameStatus.NOT_STARTED
        self._winner: Player | None = None

    # ── Player management ──

    def add_player(self, name: str) -> Player:
        if self._status != GameStatus.NOT_STARTED:
            raise RuntimeError("Cannot add players after game has started")
        if len(self._players) >= self.MAX_PLAYERS:
            raise RuntimeError(f"Max {self.MAX_PLAYERS} players allowed")
        player = Player(name=name)
        self._players.append(player)
        return player

    # ── Game flow ──

    def play_turn(self) -> str:
        if self._status == GameStatus.FINISHED:
            raise RuntimeError("Game is already finished")
        if len(self._players) < 2:
            raise RuntimeError("Need at least 2 players to start")
        self._status = GameStatus.IN_PROGRESS

        player = self._players[self._current_turn]
        roll = self._dice.roll()
        old_pos = player.position
        new_pos = old_pos + roll

        if new_pos > self._board.size:
            # Overshoot — stay in place
            self._advance_turn()
            return (f"{player.name} rolled {roll} at position {old_pos} "
                    f"— overshoot, stays at {old_pos}")

        new_pos = self._board.get_final_position(new_pos)
        player.position = new_pos

        result = (f"{player.name} rolled {roll}: {old_pos} → {new_pos}")

        if new_pos == self._board.size:
            self._status = GameStatus.FINISHED
            self._winner = player
            result += " 🏆 WINS!"
        else:
            self._advance_turn()

        return result

    def _advance_turn(self) -> None:
        self._current_turn = (self._current_turn + 1) % len(self._players)

    # ── Queries ──

    def get_winner(self) -> Player | None:
        return self._winner

    @property
    def status(self) -> GameStatus:
        return self._status

    @property
    def current_player(self) -> Player:
        return self._players[self._current_turn]


# ─── Demo ─────────────────────────────────────────────────────────

if __name__ == "__main__":
    config = BoardConfig(
        size=100,
        snakes=[Snake(16, 6), Snake(47, 26), Snake(49, 11),
                Snake(56, 53), Snake(62, 19), Snake(87, 24),
                Snake(93, 73), Snake(95, 75), Snake(98, 78)],
        ladders=[Ladder(1, 38), Ladder(4, 14), Ladder(9, 31),
                 Ladder(21, 42), Ladder(28, 84), Ladder(36, 44),
                 Ladder(51, 67), Ladder(71, 91), Ladder(80, 100)],
    )
    game = SnakeLadderGame(config)
    game.add_player("Alice")
    game.add_player("Bob")

    while game.status != GameStatus.FINISHED:
        print(game.play_turn())

    print(f"\nWinner: {game.get_winner()}")
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---------|-------|-----|
| **Strategy** | `Dice` (injectable) | Swap single/multi dice or deterministic test dice |
| **Factory** | `Board.__init__` from `BoardConfig` | Build internal lookup dicts from config objects |
| **Data Transfer Object** | `BoardConfig`, `Snake`, `Ladder` | Decouple configuration from game logic |

---

## Key Tradeoffs

- **Single-hop vs. chained snakes/ladders:** We apply at most one snake/ladder per landing. Chaining (snake lands on another snake) adds complexity and can create infinite loops — avoided for simplicity.
- **Exact landing to win:** Player must roll exactly the remaining distance. Alternative (auto-win on reaching/exceeding) is simpler but less strategic and not the traditional rule.
- **Mutable `Player.position`:** Simpler than immutable snapshots; acceptable for a single-threaded turn-based game.

---

## Follow-ups

| Question | Short Answer |
|----------|--------------|
| How would you support an "extra turn on rolling 6" rule? | Check roll result in `play_turn`; skip `_advance_turn()` if roll equals max die value. |
| How would you make the game thread-safe for an online version? | Wrap `play_turn` in a lock or switch to an event-sourced command queue processed serially. |
| How would you add undo/replay? | Store a move log `list[Move]` with pre/post positions; replay by re-applying or undo by restoring previous position. |
| How would you handle chained snakes/ladders? | Loop `get_final_position` until position stops changing, with a visited set to detect cycles. |
| How would you persist and resume a game? | Serialize `players`, `current_turn`, and `BoardConfig` to JSON; reconstruct `Board` + game state on load. |
