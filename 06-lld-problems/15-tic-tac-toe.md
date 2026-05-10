← [Kafka Queue](14-kafka-queue.md) | [Next: Snake & Ladder →](16-snake-and-ladder.md)

# Tic Tac Toe

> A Tier 3 LLD problem testing board-game modeling, win-condition strategies, and clean turn management on an NxN grid.

---

## Problem Statement

Design a Tic Tac Toe game supporting 2 players on an NxN board with configurable win conditions (e.g., 3-in-a-row on a 5×5 board). Support move validation, automatic winner/draw detection, and game reset.

---

## Requirements

### Functional
- Two-player alternating turns (X always starts)
- NxN configurable board (default 3×3)
- Place mark at any empty cell; reject invalid/duplicate moves
- Detect winner (N-in-a-row across rows, columns, and both diagonals)
- Detect draw when board is full with no winner
- Reset game to initial state
- Track move history

### Non-Functional
- O(N) win check per move (scan row + col + up to 2 diagonals)
- Extensible win strategy (swap in custom rules without touching game logic)
- Immutable value objects for positions and moves
- No I/O coupling — pure game engine

---

## Class Diagram

```mermaid
classDiagram
    class PlayerMark {
        <<enumeration>>
        X
        O
    }

    class GameStatus {
        <<enumeration>>
        IN_PROGRESS
        X_WINS
        O_WINS
        DRAW
    }

    class Position {
        +int row
        +int col
    }

    class Move {
        +Position position
        +PlayerMark mark
    }

    class Board {
        -int size
        -PlayerMark?[][] grid
        +place_mark(Position, PlayerMark) bool
        +get_mark(Position) PlayerMark?
        +is_full() bool
        +is_valid(Position) bool
        +reset()
    }

    class WinStrategy {
        <<protocol>>
        +check_winner(Board, Move) PlayerMark?
    }

    class DefaultWinStrategy {
        -int win_length
        +check_winner(Board, Move) PlayerMark?
    }

    class TicTacToeGame {
        -Board board
        -WinStrategy strategy
        -PlayerMark current_player
        -GameStatus status
        -list~Move~ history
        +make_move(Position) bool
        +get_status() GameStatus
        +get_current_player() PlayerMark
        +reset()
    }

    WinStrategy <|.. DefaultWinStrategy
    TicTacToeGame --> Board
    TicTacToeGame --> WinStrategy
    TicTacToeGame --> Move
    Board --> PlayerMark
    Move --> Position
    Move --> PlayerMark
```

---

## Implementation

```python
from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum, auto
from typing import Protocol


# ── Enums ──────────────────────────────────────────────

class PlayerMark(Enum):
    X = "X"
    O = "O"


class GameStatus(Enum):
    IN_PROGRESS = auto()
    X_WINS = auto()
    O_WINS = auto()
    DRAW = auto()


# ── Value Objects ──────────────────────────────────────

@dataclass(frozen=True, slots=True)
class Position:
    row: int
    col: int


@dataclass(frozen=True, slots=True)
class Move:
    position: Position
    mark: PlayerMark


# ── Board ──────────────────────────────────────────────

class Board:
    def __init__(self, size: int = 3) -> None:
        self._size = size
        self._grid: list[list[PlayerMark | None]] = [
            [None] * size for _ in range(size)
        ]
        self._move_count = 0

    @property
    def size(self) -> int:
        return self._size

    def is_valid(self, pos: Position) -> bool:
        return 0 <= pos.row < self._size and 0 <= pos.col < self._size

    def get_mark(self, pos: Position) -> PlayerMark | None:
        return self._grid[pos.row][pos.col]

    def place_mark(self, pos: Position, mark: PlayerMark) -> bool:
        if not self.is_valid(pos) or self._grid[pos.row][pos.col] is not None:
            return False
        self._grid[pos.row][pos.col] = mark
        self._move_count += 1
        return True

    def is_full(self) -> bool:
        return self._move_count >= self._size * self._size

    def reset(self) -> None:
        self._grid = [[None] * self._size for _ in range(self._size)]
        self._move_count = 0


# ── Win Strategy (Protocol + Default) ─────────────────

class WinStrategy(Protocol):
    def check_winner(self, board: Board, last_move: Move) -> PlayerMark | None: ...


class DefaultWinStrategy:
    """Check if the last move created win_length consecutive marks."""

    def __init__(self, win_length: int | None = None) -> None:
        self._win_length = win_length  # None → use board.size

    def check_winner(self, board: Board, last_move: Move) -> PlayerMark | None:
        target = self._win_length or board.size
        mark = last_move.mark
        r, c = last_move.position.row, last_move.position.col

        # directions: (dr, dc) pairs — row, col, main-diag, anti-diag
        directions = [(0, 1), (1, 0), (1, 1), (1, -1)]

        for dr, dc in directions:
            count = 1  # include the placed cell
            # count forward
            for sign in (1, -1):
                nr, nc = r + sign * dr, c + sign * dc
                while (
                    0 <= nr < board.size
                    and 0 <= nc < board.size
                    and board.get_mark(Position(nr, nc)) is mark
                ):
                    count += 1
                    nr += sign * dr
                    nc += sign * dc
            if count >= target:
                return mark
        return None


# ── Game Controller ────────────────────────────────────

class TicTacToeGame:
    def __init__(
        self,
        size: int = 3,
        win_strategy: WinStrategy | None = None,
    ) -> None:
        self._board = Board(size)
        self._strategy: WinStrategy = win_strategy or DefaultWinStrategy()
        self._current: PlayerMark = PlayerMark.X
        self._status: GameStatus = GameStatus.IN_PROGRESS
        self._history: list[Move] = []

    # ── Public API ──

    def make_move(self, pos: Position) -> bool:
        if self._status is not GameStatus.IN_PROGRESS:
            return False

        if not self._board.place_mark(pos, self._current):
            return False

        move = Move(pos, self._current)
        self._history.append(move)

        winner = self._strategy.check_winner(self._board, move)
        if winner is PlayerMark.X:
            self._status = GameStatus.X_WINS
        elif winner is PlayerMark.O:
            self._status = GameStatus.O_WINS
        elif self._board.is_full():
            self._status = GameStatus.DRAW
        else:
            self._toggle_player()

        return True

    def get_status(self) -> GameStatus:
        return self._status

    def get_current_player(self) -> PlayerMark:
        return self._current

    @property
    def history(self) -> list[Move]:
        return list(self._history)

    def reset(self) -> None:
        self._board.reset()
        self._current = PlayerMark.X
        self._status = GameStatus.IN_PROGRESS
        self._history.clear()

    # ── Internals ──

    def _toggle_player(self) -> None:
        self._current = (
            PlayerMark.O if self._current is PlayerMark.X else PlayerMark.X
        )
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---------|-------|-----|
| **Strategy** | `WinStrategy` / `DefaultWinStrategy` | Swap win-condition logic without touching game controller |
| **Value Object** | `Position`, `Move` (frozen dataclasses) | Immutable, hashable domain primitives |
| **Facade** | `TicTacToeGame` | Single entry point hiding board + strategy + state |

---

## Key Tradeoffs

- **O(N) per-move win check vs O(1) counter approach:** We scan from the last move outward — simple, correct, and fast enough for small boards. An O(1) approach with row/col/diag counters is faster but breaks down when `win_length ≠ board.size`.
- **Protocol vs ABC for WinStrategy:** Protocol gives structural subtyping (duck-typed), so third-party strategies need no inheritance — more Pythonic and decoupled.
- **No undo support:** Keeps Tier 3 scope minimal. Easily added via a Command pattern wrapping each `Move` with inverse operations.

---

## Follow-ups

| Question | One-line Answer |
|----------|-----------------|
| How would you add undo/redo? | Wrap moves in a `Command` with `execute`/`undo`; maintain redo stack on undo. |
| How to support > 2 players? | Replace `PlayerMark` enum with a dynamic player list; cycle `_current` through it. |
| How to add AI (minimax)? | Introduce a `Player` protocol with `HumanPlayer` and `AIPlayer(strategy=minimax)`. |
| How to handle a 100×100 board efficiently? | Use sparse `dict[Position, PlayerMark]` instead of 2D list; O(1) lookups still hold. |
| How to make it thread-safe for online play? | Guard `make_move` with a `threading.Lock`; or use an event-driven model with a single game-loop thread. |

---

← [Kafka Queue](14-kafka-queue.md) | [Next: Snake & Ladder →](16-snake-and-ladder.md)
