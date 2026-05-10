← [Shopping Cart](12-shopping-cart.md) | [Next: Kafka Queue →](14-kafka-queue.md)

# Chess Game

> A classic OOD interview problem that tests your ability to model game rules, enforce invariants, and apply design patterns (Strategy, Command, Template Method) in a complex domain.

---

## Problem Statement

Design a chess game supporting two-player gameplay with full move validation, check/checkmate detection, special moves (castling, en passant, pawn promotion), and game state management with undo support.

**Core Constraints:**
- Standard 8×8 board with all standard pieces
- Enforce all legal move rules per piece type
- Detect check, checkmate, and stalemate
- Support castling, en passant, pawn promotion
- Move history with undo (Command pattern)
- Clean separation between game rules, board state, and game flow

---

## Requirements

### Functional Requirements
1. Two-player turn-based gameplay (White moves first)
2. Full move validation per piece type (King, Queen, Rook, Bishop, Knight, Pawn)
3. Path obstruction checking (pieces cannot jump over others, except Knight)
4. Capture logic — can capture opponent's pieces only
5. Check detection — warn when a king is under attack
6. Checkmate detection — game ends when king cannot escape check
7. Stalemate detection — draw when no legal moves available
8. Special moves: castling (king-side and queen-side), en passant, pawn promotion
9. Move history tracking with full undo support
10. Display current board state

### Non-Functional Requirements
- Extensible: easy to add new rules (e.g., draw by repetition, 50-move rule)
- Testable: pure game logic with no I/O coupling
- Correct: no illegal board state reachable through public API
- O(1) piece lookup by position; O(n) move generation per piece where n ≤ 27 (queen max)

---

## Key Domain Entities

| Entity | Description |
|--------|-------------|
| **Position** | (row, col) coordinate on the board — value object |
| **Piece** | Abstract base: color, type, position, movement rules |
| **King/Queen/Rook/Bishop/Knight/Pawn** | Concrete pieces with specific valid_moves logic |
| **Board** | 8×8 grid managing piece placement and queries |
| **Move / MoveRecord** | Encapsulates a move (from, to) and its recorded history |
| **GameRules** | Stateless rule engine: check, checkmate, stalemate validation |
| **ChessGame** | Main controller: orchestrates turns, delegates to rules, tracks history |

---

## Class Diagram

```mermaid
classDiagram
    class Color {
        <<enumeration>>
        WHITE
        BLACK
    }

    class PieceType {
        <<enumeration>>
        KING
        QUEEN
        ROOK
        BISHOP
        KNIGHT
        PAWN
    }

    class GameStatus {
        <<enumeration>>
        ACTIVE
        WHITE_WINS
        BLACK_WINS
        STALEMATE
        RESIGNED
    }

    class Position {
        +int row
        +int col
        +is_valid() bool
    }

    class Move {
        +Position from_pos
        +Position to_pos
        +PieceType? promotion_piece
    }

    class MoveRecord {
        +Move move
        +Piece moved_piece
        +Piece? captured_piece
        +bool was_first_move
        +str? special_move_type
    }

    class Piece {
        <<abstract>>
        +Color color
        +PieceType piece_type
        +bool has_moved
        +valid_moves(Board) list~Position~
        +symbol() str
    }

    Piece <|-- King
    Piece <|-- Queen
    Piece <|-- Rook
    Piece <|-- Bishop
    Piece <|-- Knight
    Piece <|-- Pawn

    class Board {
        -Piece?[][] grid
        +get_piece(Position) Piece?
        +set_piece(Position, Piece?)
        +move_piece(from, to) Piece?
        +find_king(Color) Position
        +get_all_pieces(Color) list
        +is_valid_position(Position) bool
        +clone() Board
    }

    class GameRules {
        +is_in_check(Board, Color) bool
        +is_checkmate(Board, Color) bool
        +is_stalemate(Board, Color) bool
        +is_valid_move(Board, Position, Position, Color) bool
        +get_valid_moves(Board, Position) list~Position~
    }

    class ChessGame {
        -Board board
        -GameRules rules
        -Color current_turn
        -GameStatus status
        -list~MoveRecord~ history
        +make_move(from, to, promotion?) bool
        +undo_move() bool
        +get_valid_moves(Position) list~Position~
        +get_status() GameStatus
    }

    ChessGame --> Board
    ChessGame --> GameRules
    ChessGame --> MoveRecord
    Board --> Piece
    MoveRecord --> Move
    MoveRecord --> Piece
```

---

## Implementation

```python
from __future__ import annotations

from abc import ABC, abstractmethod
from copy import deepcopy
from dataclasses import dataclass, field
from enum import Enum, auto
from typing import Optional


# ==================== ENUMS ====================

class Color(Enum):
    WHITE = auto()
    BLACK = auto()

    @property
    def opposite(self) -> Color:
        return Color.BLACK if self == Color.WHITE else Color.WHITE


class PieceType(Enum):
    KING = auto()
    QUEEN = auto()
    ROOK = auto()
    BISHOP = auto()
    KNIGHT = auto()
    PAWN = auto()


class GameStatus(Enum):
    ACTIVE = auto()
    WHITE_WINS = auto()
    BLACK_WINS = auto()
    STALEMATE = auto()
    RESIGNED = auto()


# ==================== VALUE OBJECTS ====================

@dataclass(frozen=True)
class Position:
    row: int
    col: int

    def is_valid(self) -> bool:
        return 0 <= self.row < 8 and 0 <= self.col < 8

    def __add__(self, other: tuple[int, int]) -> Position:
        return Position(self.row + other[0], self.col + other[1])


@dataclass(frozen=True)
class Move:
    from_pos: Position
    to_pos: Position
    promotion_piece: PieceType | None = None


@dataclass
class MoveRecord:
    """Command pattern — stores everything needed to undo a move."""
    move: Move
    moved_piece: Piece
    captured_piece: Piece | None
    was_first_move: bool          # was it the moved piece's first move?
    special_move_type: str | None = None  # "castling", "en_passant", "promotion"
    # Extra state for complex undos
    rook_from: Position | None = None     # for castling undo
    rook_to: Position | None = None       # for castling undo
    promoted_from: PieceType | None = None  # original type before promotion


# ==================== ABSTRACT PIECE ====================

class Piece(ABC):
    """Abstract base class for all chess pieces."""

    def __init__(self, color: Color, piece_type: PieceType) -> None:
        self.color = color
        self.piece_type = piece_type
        self.has_moved: bool = False

    @abstractmethod
    def valid_moves(self, position: Position, board: Board) -> list[Position]:
        """Return all positions this piece can move to, ignoring check constraints."""
        ...

    @abstractmethod
    def symbol(self) -> str:
        """Unicode symbol for display."""
        ...

    def _slide_moves(
        self, position: Position, board: Board, directions: list[tuple[int, int]]
    ) -> list[Position]:
        """Generate moves along sliding directions (for Queen, Rook, Bishop)."""
        moves: list[Position] = []
        for dr, dc in directions:
            current = position
            while True:
                current = current + (dr, dc)
                if not current.is_valid():
                    break
                target = board.get_piece(current)
                if target is None:
                    moves.append(current)
                elif target.color != self.color:
                    moves.append(current)  # capture
                    break
                else:
                    break  # blocked by own piece
        return moves

    def __repr__(self) -> str:
        return f"{self.color.name}_{self.piece_type.name}"


# ==================== CONCRETE PIECES ====================

class King(Piece):
    def __init__(self, color: Color) -> None:
        super().__init__(color, PieceType.KING)

    def valid_moves(self, position: Position, board: Board) -> list[Position]:
        moves: list[Position] = []
        for dr in (-1, 0, 1):
            for dc in (-1, 0, 1):
                if dr == 0 and dc == 0:
                    continue
                target = position + (dr, dc)
                if not target.is_valid():
                    continue
                piece = board.get_piece(target)
                if piece is None or piece.color != self.color:
                    moves.append(target)
        return moves

    def symbol(self) -> str:
        return "♔" if self.color == Color.WHITE else "♚"


class Queen(Piece):
    def __init__(self, color: Color) -> None:
        super().__init__(color, PieceType.QUEEN)

    def valid_moves(self, position: Position, board: Board) -> list[Position]:
        directions = [
            (-1, 0), (1, 0), (0, -1), (0, 1),   # rook-like
            (-1, -1), (-1, 1), (1, -1), (1, 1),  # bishop-like
        ]
        return self._slide_moves(position, board, directions)

    def symbol(self) -> str:
        return "♕" if self.color == Color.WHITE else "♛"


class Rook(Piece):
    def __init__(self, color: Color) -> None:
        super().__init__(color, PieceType.ROOK)

    def valid_moves(self, position: Position, board: Board) -> list[Position]:
        directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]
        return self._slide_moves(position, board, directions)

    def symbol(self) -> str:
        return "♖" if self.color == Color.WHITE else "♜"


class Bishop(Piece):
    def __init__(self, color: Color) -> None:
        super().__init__(color, PieceType.BISHOP)

    def valid_moves(self, position: Position, board: Board) -> list[Position]:
        directions = [(-1, -1), (-1, 1), (1, -1), (1, 1)]
        return self._slide_moves(position, board, directions)

    def symbol(self) -> str:
        return "♗" if self.color == Color.WHITE else "♝"


class Knight(Piece):
    JUMPS = [
        (-2, -1), (-2, 1), (-1, -2), (-1, 2),
        (1, -2), (1, 2), (2, -1), (2, 1),
    ]

    def __init__(self, color: Color) -> None:
        super().__init__(color, PieceType.KNIGHT)

    def valid_moves(self, position: Position, board: Board) -> list[Position]:
        moves: list[Position] = []
        for dr, dc in self.JUMPS:
            target = position + (dr, dc)
            if not target.is_valid():
                continue
            piece = board.get_piece(target)
            if piece is None or piece.color != self.color:
                moves.append(target)
        return moves

    def symbol(self) -> str:
        return "♘" if self.color == Color.WHITE else "♞"


class Pawn(Piece):
    def __init__(self, color: Color) -> None:
        super().__init__(color, PieceType.PAWN)

    def valid_moves(self, position: Position, board: Board) -> list[Position]:
        moves: list[Position] = []
        direction = -1 if self.color == Color.WHITE else 1  # white moves up (row--)

        # One step forward
        one_step = position + (direction, 0)
        if one_step.is_valid() and board.get_piece(one_step) is None:
            moves.append(one_step)
            # Two steps from starting row
            start_row = 6 if self.color == Color.WHITE else 1
            if position.row == start_row:
                two_step = position + (2 * direction, 0)
                if board.get_piece(two_step) is None:
                    moves.append(two_step)

        # Diagonal captures
        for dc in (-1, 1):
            diag = position + (direction, dc)
            if not diag.is_valid():
                continue
            target = board.get_piece(diag)
            if target is not None and target.color != self.color:
                moves.append(diag)

        # En passant
        ep_target = board.en_passant_target
        if ep_target is not None:
            for dc in (-1, 1):
                diag = position + (direction, dc)
                if diag == ep_target:
                    moves.append(diag)

        return moves

    def symbol(self) -> str:
        return "♙" if self.color == Color.WHITE else "♟"


# ==================== BOARD ====================

PIECE_CLASSES: dict[PieceType, type[Piece]] = {
    PieceType.KING: King,
    PieceType.QUEEN: Queen,
    PieceType.ROOK: Rook,
    PieceType.BISHOP: Bishop,
    PieceType.KNIGHT: Knight,
    PieceType.PAWN: Pawn,
}


class Board:
    """8×8 chess board. Row 0 = rank 8 (black back rank), Row 7 = rank 1 (white back rank)."""

    def __init__(self) -> None:
        self._grid: list[list[Piece | None]] = [[None] * 8 for _ in range(8)]
        self.en_passant_target: Position | None = None  # square that can be captured en passant

    # ─── Accessors ───

    def get_piece(self, pos: Position) -> Piece | None:
        if not pos.is_valid():
            return None
        return self._grid[pos.row][pos.col]

    def set_piece(self, pos: Position, piece: Piece | None) -> None:
        self._grid[pos.row][pos.col] = piece

    @staticmethod
    def is_valid_position(pos: Position) -> bool:
        return pos.is_valid()

    # ─── Mutations ───

    def move_piece(self, from_pos: Position, to_pos: Position) -> Piece | None:
        """Move piece from -> to. Returns captured piece (if any)."""
        piece = self.get_piece(from_pos)
        captured = self.get_piece(to_pos)
        self.set_piece(to_pos, piece)
        self.set_piece(from_pos, None)
        return captured

    # ─── Queries ───

    def find_king(self, color: Color) -> Position:
        for r in range(8):
            for c in range(8):
                p = self._grid[r][c]
                if p and p.piece_type == PieceType.KING and p.color == color:
                    return Position(r, c)
        raise ValueError(f"No {color.name} king on the board")

    def get_all_pieces(self, color: Color) -> list[tuple[Position, Piece]]:
        result: list[tuple[Position, Piece]] = []
        for r in range(8):
            for c in range(8):
                p = self._grid[r][c]
                if p and p.color == color:
                    result.append((Position(r, c), p))
        return result

    def clone(self) -> Board:
        """Deep copy — used for move simulation (check validation)."""
        return deepcopy(self)

    # ─── Setup ───

    def setup_standard(self) -> None:
        """Place all 32 pieces in their starting positions."""
        back_rank = [
            PieceType.ROOK, PieceType.KNIGHT, PieceType.BISHOP, PieceType.QUEEN,
            PieceType.KING, PieceType.BISHOP, PieceType.KNIGHT, PieceType.ROOK,
        ]
        for col, pt in enumerate(back_rank):
            self.set_piece(Position(0, col), PIECE_CLASSES[pt](Color.BLACK))
            self.set_piece(Position(7, col), PIECE_CLASSES[pt](Color.WHITE))
        for col in range(8):
            self.set_piece(Position(1, col), Pawn(Color.BLACK))
            self.set_piece(Position(6, col), Pawn(Color.WHITE))

    # ─── Display ───

    def __str__(self) -> str:
        lines: list[str] = []
        lines.append("  a b c d e f g h")
        for r in range(8):
            rank = str(8 - r)
            row_str = rank + " "
            for c in range(8):
                p = self._grid[r][c]
                row_str += (p.symbol() if p else "·") + " "
            lines.append(row_str + rank)
        lines.append("  a b c d e f g h")
        return "\n".join(lines)


# ==================== GAME RULES (Stateless) ====================

class GameRules:
    """Pure rule engine — no mutable state. All methods take a Board as input."""

    def is_in_check(self, board: Board, color: Color) -> bool:
        """Is the given color's king under attack?"""
        king_pos = board.find_king(color)
        opponent = color.opposite
        for pos, piece in board.get_all_pieces(opponent):
            if king_pos in piece.valid_moves(pos, board):
                return True
        return False

    def is_valid_move(
        self, board: Board, from_pos: Position, to_pos: Position, color: Color
    ) -> bool:
        """Check if moving from -> to leaves own king safe."""
        sim = board.clone()
        piece = sim.get_piece(from_pos)
        if piece is None or piece.color != color:
            return False
        sim.move_piece(from_pos, to_pos)
        return not self.is_in_check(sim, color)

    def get_valid_moves(self, board: Board, position: Position) -> list[Position]:
        """All legal moves for the piece at position (filtering out moves that leave king in check)."""
        piece = board.get_piece(position)
        if piece is None:
            return []
        raw = piece.valid_moves(position, board)
        return [to for to in raw if self.is_valid_move(board, position, to, piece.color)]

    def has_any_legal_move(self, board: Board, color: Color) -> bool:
        """Does the given color have at least one legal move?"""
        for pos, piece in board.get_all_pieces(color):
            if self.get_valid_moves(board, pos):
                return True
        return False

    def is_checkmate(self, board: Board, color: Color) -> bool:
        return self.is_in_check(board, color) and not self.has_any_legal_move(board, color)

    def is_stalemate(self, board: Board, color: Color) -> bool:
        return not self.is_in_check(board, color) and not self.has_any_legal_move(board, color)


# ==================== CHESS GAME (Controller) ====================

class ChessGame:
    """Main game controller. Coordinates board, rules, history, and special moves."""

    def __init__(self) -> None:
        self._board = Board()
        self._board.setup_standard()
        self._rules = GameRules()
        self._current_turn: Color = Color.WHITE
        self._status: GameStatus = GameStatus.ACTIVE
        self._history: list[MoveRecord] = []

    # ─── Properties ───

    @property
    def board(self) -> Board:
        return self._board

    @property
    def current_turn(self) -> Color:
        return self._current_turn

    @property
    def status(self) -> GameStatus:
        return self._status

    @property
    def history(self) -> list[MoveRecord]:
        return list(self._history)

    # ─── Core: Make Move ───

    def make_move(
        self, from_pos: Position, to_pos: Position, promotion: PieceType | None = None
    ) -> bool:
        """Attempt a move. Returns True if legal and executed, False otherwise."""
        if self._status != GameStatus.ACTIVE:
            return False

        piece = self._board.get_piece(from_pos)
        if piece is None or piece.color != self._current_turn:
            return False

        # ─── Check for castling ───
        if piece.piece_type == PieceType.KING and abs(to_pos.col - from_pos.col) == 2:
            return self._try_castling(from_pos, to_pos, piece)

        # ─── Check raw move validity ───
        raw_moves = piece.valid_moves(from_pos, self._board)
        if to_pos not in raw_moves:
            return False

        # ─── Ensure move doesn't leave own king in check ───
        if not self._rules.is_valid_move(self._board, from_pos, to_pos, self._current_turn):
            return False

        was_first_move = not piece.has_moved
        special: str | None = None

        # ─── En passant capture ───
        captured: Piece | None
        if (
            piece.piece_type == PieceType.PAWN
            and to_pos == self._board.en_passant_target
        ):
            captured_pawn_pos = Position(from_pos.row, to_pos.col)
            captured = self._board.get_piece(captured_pawn_pos)
            self._board.set_piece(captured_pawn_pos, None)
            self._board.move_piece(from_pos, to_pos)
            special = "en_passant"
        else:
            captured = self._board.move_piece(from_pos, to_pos)

        piece.has_moved = True

        # ─── Update en passant target ───
        if piece.piece_type == PieceType.PAWN and abs(to_pos.row - from_pos.row) == 2:
            ep_row = (from_pos.row + to_pos.row) // 2
            self._board.en_passant_target = Position(ep_row, from_pos.col)
        else:
            self._board.en_passant_target = None

        # ─── Pawn promotion ───
        promoted_from: PieceType | None = None
        if piece.piece_type == PieceType.PAWN:
            promo_row = 0 if piece.color == Color.WHITE else 7
            if to_pos.row == promo_row:
                promo_type = promotion if promotion else PieceType.QUEEN
                new_piece = PIECE_CLASSES[promo_type](piece.color)
                new_piece.has_moved = True
                self._board.set_piece(to_pos, new_piece)
                promoted_from = PieceType.PAWN
                special = "promotion"

        # ─── Record history (Command pattern) ───
        record = MoveRecord(
            move=Move(from_pos, to_pos, promotion),
            moved_piece=piece,
            captured_piece=captured,
            was_first_move=was_first_move,
            special_move_type=special,
            promoted_from=promoted_from,
        )
        self._history.append(record)

        # ─── Post-move: check game outcome ───
        self._switch_turn()
        self._update_status()
        return True

    # ─── Castling ───

    def _try_castling(self, from_pos: Position, to_pos: Position, king: Piece) -> bool:
        """Handle king-side (col+2) or queen-side (col-2) castling."""
        if king.has_moved:
            return False
        if self._rules.is_in_check(self._board, king.color):
            return False

        king_side = to_pos.col > from_pos.col
        rook_col = 7 if king_side else 0
        rook_pos = Position(from_pos.row, rook_col)
        rook = self._board.get_piece(rook_pos)

        if rook is None or rook.piece_type != PieceType.ROOK or rook.has_moved:
            return False

        # Check path is clear
        step = 1 if king_side else -1
        col = from_pos.col + step
        end_col = rook_col
        while col != end_col:
            if self._board.get_piece(Position(from_pos.row, col)) is not None:
                return False
            col += step

        # King cannot pass through or land on attacked square
        for c_offset in (step, 2 * step):
            transit = Position(from_pos.row, from_pos.col + c_offset)
            sim = self._board.clone()
            sim.move_piece(from_pos, transit)
            if self._rules.is_in_check(sim, king.color):
                return False

        # Execute castling
        new_rook_col = from_pos.col + step  # rook goes next to king
        rook_to = Position(from_pos.row, new_rook_col)

        self._board.move_piece(from_pos, to_pos)
        self._board.move_piece(rook_pos, rook_to)
        king.has_moved = True
        rook.has_moved = True
        self._board.en_passant_target = None

        record = MoveRecord(
            move=Move(from_pos, to_pos),
            moved_piece=king,
            captured_piece=None,
            was_first_move=True,
            special_move_type="castling",
            rook_from=rook_pos,
            rook_to=rook_to,
        )
        self._history.append(record)

        self._switch_turn()
        self._update_status()
        return True

    # ─── Undo ───

    def undo_move(self) -> bool:
        """Undo the last move. Returns True if successful."""
        if not self._history:
            return False

        record = self._history.pop()
        m = record.move

        if record.special_move_type == "castling":
            # Undo king move
            self._board.move_piece(m.to_pos, m.from_pos)
            record.moved_piece.has_moved = False
            # Undo rook move
            assert record.rook_from and record.rook_to
            rook = self._board.get_piece(record.rook_to)
            self._board.move_piece(record.rook_to, record.rook_from)
            if rook:
                rook.has_moved = False

        elif record.special_move_type == "en_passant":
            self._board.move_piece(m.to_pos, m.from_pos)
            # Restore captured pawn to its original square (same row as moving pawn's origin)
            captured_pos = Position(m.from_pos.row, m.to_pos.col)
            self._board.set_piece(captured_pos, record.captured_piece)

        elif record.special_move_type == "promotion":
            # Replace promoted piece with original pawn
            self._board.set_piece(m.to_pos, record.captured_piece)  # restore captured (or None)
            self._board.set_piece(m.from_pos, record.moved_piece)

        else:
            # Normal move — reverse it
            self._board.move_piece(m.to_pos, m.from_pos)
            if record.captured_piece:
                self._board.set_piece(m.to_pos, record.captured_piece)

        # Restore first-move flag
        if record.was_first_move:
            record.moved_piece.has_moved = False

        # Restore en passant target from the move before this one
        self._board.en_passant_target = self._reconstruct_en_passant()

        self._switch_turn()
        self._status = GameStatus.ACTIVE
        return True

    # ─── Queries ───

    def get_valid_moves(self, position: Position) -> list[Position]:
        """All legal moves for the piece at position, including castling."""
        piece = self._board.get_piece(position)
        if piece is None or piece.color != self._current_turn:
            return []

        moves = self._rules.get_valid_moves(self._board, position)

        # Add castling moves for king
        if piece.piece_type == PieceType.KING and not piece.has_moved:
            for dc in (2, -2):
                target = Position(position.row, position.col + dc)
                if self._can_castle(position, target, piece):
                    moves.append(target)
        return moves

    def _can_castle(self, from_pos: Position, to_pos: Position, king: Piece) -> bool:
        """Quick check if castling is possible (without executing)."""
        if king.has_moved or self._rules.is_in_check(self._board, king.color):
            return False
        king_side = to_pos.col > from_pos.col
        rook_col = 7 if king_side else 0
        rook = self._board.get_piece(Position(from_pos.row, rook_col))
        if rook is None or rook.piece_type != PieceType.ROOK or rook.has_moved:
            return False
        step = 1 if king_side else -1
        col = from_pos.col + step
        while col != rook_col:
            if self._board.get_piece(Position(from_pos.row, col)) is not None:
                return False
            col += step
        for c_offset in (step, 2 * step):
            transit = Position(from_pos.row, from_pos.col + c_offset)
            sim = self._board.clone()
            sim.move_piece(from_pos, transit)
            if self._rules.is_in_check(sim, king.color):
                return False
        return True

    # ─── Internals ───

    def _switch_turn(self) -> None:
        self._current_turn = self._current_turn.opposite

    def _update_status(self) -> None:
        if self._rules.is_checkmate(self._board, self._current_turn):
            self._status = (
                GameStatus.WHITE_WINS
                if self._current_turn == Color.BLACK
                else GameStatus.BLACK_WINS
            )
        elif self._rules.is_stalemate(self._board, self._current_turn):
            self._status = GameStatus.STALEMATE

    def _reconstruct_en_passant(self) -> Position | None:
        """Rebuild EP target from the last move in history (if it was a 2-square pawn push)."""
        if not self._history:
            return None
        last = self._history[-1]
        piece = last.moved_piece
        m = last.move
        if piece.piece_type == PieceType.PAWN and abs(m.to_pos.row - m.from_pos.row) == 2:
            ep_row = (m.from_pos.row + m.to_pos.row) // 2
            return Position(ep_row, m.from_pos.col)
        return None

    def resign(self, color: Color) -> None:
        self._status = (
            GameStatus.BLACK_WINS if color == Color.WHITE else GameStatus.WHITE_WINS
        )


# ==================== DEMO ====================

if __name__ == "__main__":
    game = ChessGame()
    print(game.board)
    print()

    # Scholar's Mate: 1. e4 e5 2. Bc4 Nc6 3. Qh5 Nf6?? 4. Qxf7#
    moves_seq = [
        (Position(6, 4), Position(4, 4)),  # e2-e4
        (Position(1, 4), Position(3, 4)),  # e7-e5
        (Position(7, 5), Position(4, 2)),  # Bc4
        (Position(0, 1), Position(2, 2)),  # Nc6
        (Position(7, 3), Position(3, 7)),  # Qh5
        (Position(0, 6), Position(2, 5)),  # Nf6??
        (Position(3, 7), Position(1, 5)),  # Qxf7#
    ]
    for frm, to in moves_seq:
        result = game.make_move(frm, to)
        print(f"Move {frm} -> {to}: {'OK' if result else 'ILLEGAL'}")

    print()
    print(game.board)
    print(f"Status: {game.status.name}")
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---------|-------|-----|
| **Command** | `MoveRecord` stores full move info for undo/redo | Enables move history traversal and undo without corrupting state |
| **Strategy** | Each `Piece` subclass implements `valid_moves` differently | Encapsulates movement rules per piece type; new piece types (fairy chess) are trivial to add |
| **Template Method** | `Piece._slide_moves()` provides sliding logic reused by Queen, Rook, Bishop | Avoids duplicating ray-casting code across three sliding pieces |
| **Factory (implicit)** | `PIECE_CLASSES` dictionary maps `PieceType` → concrete class | Used during pawn promotion to create the correct piece without switch/case |
| **Memento (lightweight)** | `MoveRecord` captures pre-move state (`was_first_move`, `captured_piece`, en passant) | Undo restores the board to a prior valid state without keeping full board snapshots |
| **Null Object** | `None` in `Board._grid` cells represents empty squares | Avoids special "empty" piece class; `get_piece` returns `None` cleanly |

---

## Concurrency Considerations

Chess is inherently single-threaded (strict alternating turns), but concurrency appears in production settings:

1. **Chess clocks / timers** — Each player's countdown runs on a separate timer thread or async task. Use `threading.Timer` or `asyncio` to track time per player. The game controller should check `time_remaining` before accepting a move.

2. **Online multiplayer** — Moves arrive over a network. The game engine should be behind a message queue or event loop. All board mutations go through `ChessGame.make_move()` which is single-entry-point — easy to wrap with a lock if needed.

3. **AI opponent** — Search (minimax / alpha-beta) runs on a background thread. It reads a `board.clone()` snapshot and returns a `Move`. The main thread applies it — no shared mutable state.

4. **Spectator broadcast** — Observer pattern: spectators subscribe to move events. Broadcast can happen asynchronously without blocking the game loop.

> **Key insight:** Keep the core `ChessGame` single-threaded. Push concurrency to the edges (I/O, timers, AI). This avoids complex locking inside game logic.

---

## Key Design Decisions & Tradeoffs

### 1. Board Cloning for Check Validation vs. Make/Unmake
- **Chosen:** `board.clone()` + simulate move + check king safety
- **Alternative:** Make the move, check, then unmake (faster, no allocation)
- **Tradeoff:** Clone is simpler and safer (no risk of partial undo corruption). Make/unmake is faster (important for AI search trees) but error-prone. For an interview, correctness > performance.

### 2. Piece Doesn't Know Its Position vs. Piece Stores Position
- **Chosen:** Piece does NOT store its own position — `Board` tracks where pieces are. `valid_moves` takes `position` as a parameter.
- **Alternative:** Each `Piece` has a `self.position` field updated on every move.
- **Tradeoff:** Storing position in Piece creates two sources of truth (Piece and Board). Passing position as a parameter to `valid_moves` keeps the Piece stateless (except `has_moved` flag), making cloning and testing simpler.

### 3. Stateless GameRules vs. Rules Inside Board/Piece
- **Chosen:** Separate `GameRules` class with pure functions operating on a `Board`.
- **Alternative:** Put `is_in_check()` inside `Board` or `King`.
- **Tradeoff:** Separation keeps `Board` focused on storage/queries and makes rules independently testable. Follows SRP.

### 4. MoveRecord Captures Everything vs. Full Board Snapshots
- **Chosen:** `MoveRecord` stores the delta (moved piece, captured piece, flags).
- **Alternative:** Store a full `Board` snapshot before each move (Memento pattern).
- **Tradeoff:** Delta is O(1) space per move vs O(64) for full snapshot. More complex undo logic, but dramatically lower memory for long games and AI search.

---

## Common Interview Follow-ups

### Q1: How would you add draw by threefold repetition?
Hash the board state (piece positions + turn + castling rights + EP target) into a canonical string or Zobrist hash. Maintain a `Counter[hash]` — if any hash reaches 3, offer/enforce draw. Zobrist hashing gives O(1) incremental updates.

### Q2: How would you support online multiplayer?
Wrap `ChessGame` in a `GameSession` that maps two player IDs to colors. Moves arrive as serialized `Move` objects over WebSocket. The server validates via `make_move()` and broadcasts the result. Add a `Clock` per player for time control.

### Q3: How would you add an AI opponent?
Create an `AIPlayer` with a `find_best_move(board: Board, color: Color) -> Move` method. Internally uses minimax/alpha-beta on `board.clone()`. For this, switching from clone-based to make/unmake validation becomes worthwhile (performance-critical path).

### Q4: How would you implement draw offers and resignation?
Add `propose_draw(color)` and `accept_draw(color)` methods to `ChessGame`. Resignation is already there (`resign(color)`). These are state transitions: `ACTIVE → DRAW_OFFERED → DRAWN` or `ACTIVE → RESIGNED`.

### Q5: How would you handle Fischer Random (Chess960)?
The starting position differs but all rules are the same — only `Board.setup_standard()` changes. Extract it into a `BoardSetup` strategy: `StandardSetup`, `FischerRandomSetup`. Castling logic needs minor adjustments (rook starting column is variable), tracked via `Board.initial_rook_positions`.

### Q6: How would you persist game state?
Serialize `MoveRecord` history to PGN (Portable Game Notation) or a simple JSON list of moves. To restore, replay moves on a fresh `ChessGame`. This is more compact and portable than serializing the full board.

### Q7: How would you support tournaments?
Create a `Tournament` class managing a list of `GameSession` objects with bracket/round-robin pairing. Each session wraps a `ChessGame`. ELO rating updates happen post-game via a `RatingService`.

---

## Quick Complexity Reference

| Operation | Time | Space |
|-----------|------|-------|
| `get_piece(pos)` | O(1) | — |
| `valid_moves` (per piece) | O(n), n ≤ 27 | O(n) |
| `is_in_check` | O(16 × 27) worst case | O(1) |
| `is_checkmate` / `is_stalemate` | O(16 × 27 × clone) | O(64) per clone |
| `make_move` | O(check validation) | O(1) history record |
| `undo_move` | O(1) | O(1) |
| Board clone (deepcopy) | O(64) | O(64) |
