← [BookMyShow](03-bookmyshow.md) | [Next: Notification System →](05-notification-system.md)

# Splitwise — Expense Sharing System

## Problem Statement
Design a system that tracks expenses shared among groups of users, calculates balances, and simplifies debt settlements. Users create groups, add expenses with different splitting strategies, and view who owes whom.

## Requirements

### Functional
- Users can create/manage groups and invite members
- Add expenses with different split types: equal, exact amount, percentage-based
- Track balances: who owes whom and how much
- Simplify debt graph (minimize number of transactions)
- Retrieve settlement transactions
- History of all expenses

### Non-Functional
- Handle concurrent expense additions
- Extensible split strategies
- Fast balance queries O(1) or O(log n)
- Support groups with 1000+ members

## Domain Modeling

**Core Entities:**
- **User**: ID, name, email, list of groups
- **Group**: ID, members, expenses, balances
- **Expense**: ID, payer, amount, splits, date, description
- **Split**: Abstract - equal/exact/percentage implementations
- **Balance**: User A owes User B amount X
- **Transaction**: Settlement record

**Key Operations:**
1. `addExpense(expense)` → updates balances
2. `settleExpense(from_user, to_user, amount)`
3. `getBalances(user_id)` → dict of debts
4. `simplifyDebts()` → reduce settlement transactions
5. `getTransactionHistory(group_id)`

## ASCII Class Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         User                                 │
├─────────────────────────────────────────────────────────────┤
│ - id: str                                                   │
│ - name: str                                                 │
│ - email: str                                                │
├─────────────────────────────────────────────────────────────┤
│ + getBalances(): dict                                       │
│ + getTotalOwed(): float                                     │
└────────┬────────────────────────────────────────────────────┘
         │ member_of
         │ (1..*)
         │
┌────────▼────────────────────────────────────────────────────┐
│                         Group                                │
├─────────────────────────────────────────────────────────────┤
│ - id: str                                                   │
│ - name: str                                                 │
│ - members: List[User]                                       │
│ - expenses: List[Expense]                                  │
│ - balances: Dict[Tuple[User,User], float]                 │
├─────────────────────────────────────────────────────────────┤
│ + addExpense(expense)                                       │
│ + getBalances(user): dict                                   │
│ + simplifyDebts(): List[Transaction]                       │
│ + notifyObservers()                                         │
└────────┬──────────────────────────────────────────────────┘
         │ contains
         │ (1..*)
         │
    ┌────▼──────────────────┐
    │      Expense           │
    ├───────────────────────┤
    │ - id: str            │
    │ - payer: User        │
    │ - amount: float      │
    │ - date: datetime     │
    │ - splits: List[Split]│
    └───────────────────────┘

┌──────────────────────┬────────────────────┬─────────────────────┐
│  Split (Protocol)    │  EqualSplit        │  ExactSplit         │
├──────────────────────┼────────────────────┼─────────────────────┤
│ + calculate()        │ amount / n_users   │ amounts dict given  │
│                      │                    │                     │
│                      │ PercentageSplit    │                     │
│                      │ (%) → amount * pct │                     │
└──────────────────────┴────────────────────┴─────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│                    BalanceObserver (Observer)                │
├──────────────────────────────────────────────────────────────┤
│ + update(group: Group, balance_change)                       │
│   (Notified when balances change)                            │
└──────────────────────────────────────────────────────────────┘
```

## Full Python Implementation

```python
from typing import Protocol, List, Dict, Tuple
from dataclasses import dataclass, field
from datetime import datetime
from collections import defaultdict
from abc import ABC, abstractmethod
from enum import Enum
import uuid

# ============ Protocol for Split Strategies ============
class Split(Protocol):
    """Strategy pattern for different split types"""
    def calculate(self, amount: float, participants: List['User']) -> Dict['User', float]:
        """Return dict mapping user to their share"""
        ...

class EqualSplit:
    """Split equally among all participants"""
    def calculate(self, amount: float, participants: List['User']) -> Dict['User', float]:
        share = amount / len(participants)
        return {user: share for user in participants}

class ExactSplit:
    """Each participant gets exact amount specified"""
    def __init__(self, amounts: Dict['User', float]):
        self.amounts = amounts
    
    def calculate(self, amount: float, participants: List['User']) -> Dict['User', float]:
        return self.amounts.copy()

class PercentageSplit:
    """Split by percentage for each participant"""
    def __init__(self, percentages: Dict['User', float]):
        self.percentages = percentages
    
    def calculate(self, amount: float, participants: List['User']) -> Dict['User', float]:
        return {user: amount * (pct / 100.0) 
                for user, pct in self.percentages.items()}

# ============ Observer Pattern ============
class BalanceObserver(ABC):
    @abstractmethod
    def update(self, group: 'Group', user: 'User') -> None:
        pass

class BalanceNotifier(BalanceObserver):
    def update(self, group: 'Group', user: 'User') -> None:
        print(f"[NOTIFY] Balance updated for {user.name} in {group.name}")

# ============ Domain Models ============
@dataclass
class User:
    id: str
    name: str
    email: str
    
    def __hash__(self):
        return hash(self.id)
    
    def __eq__(self, other):
        return self.id == other.id

@dataclass
class Transaction:
    """Represents a settlement"""
    from_user: User
    to_user: User
    amount: float
    date: datetime = field(default_factory=datetime.now)
    
    def __repr__(self):
        return f"{self.from_user.name} → {self.to_user.name}: ${self.amount:.2f}"

@dataclass
class Expense:
    id: str
    payer: User
    amount: float
    description: str
    split_strategy: Split
    participants: List[User]
    date: datetime = field(default_factory=datetime.now)
    
    def calculate_splits(self) -> Dict[User, float]:
        """Apply strategy to calculate each user's share"""
        return self.split_strategy.calculate(self.amount, self.participants)

class Group:
    def __init__(self, id: str, name: str, members: List[User]):
        self.id = id
        self.name = name
        self.members = members
        self.expenses: List[Expense] = []
        self.balances: Dict[Tuple[User, User], float] = defaultdict(float)
        self.observers: List[BalanceObserver] = []
    
    def add_observer(self, observer: BalanceObserver) -> None:
        self.observers.append(observer)
    
    def notify_observers(self, user: User) -> None:
        for observer in self.observers:
            observer.update(self, user)
    
    def add_expense(self, expense: Expense) -> None:
        """Add expense and adjust balances"""
        self.expenses.append(expense)
        splits = expense.calculate_splits()
        
        # Update balances: each user owes payer their share
        for user, share in splits.items():
            if user != expense.payer:
                key = (user, expense.payer)
                self.balances[key] += share
                self.notify_observers(user)
    
    def get_balance(self, user1: User, user2: User) -> float:
        """Get amount user1 owes user2"""
        return self.balances.get((user1, user2), 0.0)
    
    def get_balances_for_user(self, user: User) -> Dict[str, float]:
        """Get all balances involving this user"""
        result = {}
        for (u1, u2), amount in self.balances.items():
            if u1 == user:
                result[f"owes_{u2.id}"] = amount
            elif u2 == user:
                result[f"owed_by_{u1.id}"] = -amount
        return result
    
    def simplify_debts(self) -> List[Transaction]:
        """Simplify debt graph using greedy algorithm"""
        settlements = []
        balances_copy = dict(self.balances)
        
        # Build net balance for each user
        net = defaultdict(float)
        for (u1, u2), amount in balances_copy.items():
            net[u1] += amount
            net[u2] -= amount
        
        # Greedy settlement: match creditors with debtors
        while net:
            # Remove users with zero balance
            net = {u: b for u, b in net.items() if abs(b) > 0.01}
            if not net:
                break
            
            debtor = min(net, key=net.get)
            creditor = max(net, key=net.get)
            
            amount = min(abs(net[debtor]), abs(net[creditor]))
            settlements.append(Transaction(debtor, creditor, amount))
            
            net[debtor] += amount
            net[creditor] -= amount
        
        return settlements
    
    def settle_expense(self, from_user: User, to_user: User, amount: float) -> None:
        """Mark a settlement transaction"""
        key = (from_user, to_user)
        self.balances[key] = max(0, self.balances[key] - amount)
        
        if abs(self.balances[key]) < 0.01:
            del self.balances[key]

class Splitwise:
    def __init__(self):
        self.users: Dict[str, User] = {}
        self.groups: Dict[str, Group] = {}
    
    def create_user(self, name: str, email: str) -> User:
        user = User(id=str(uuid.uuid4()), name=name, email=email)
        self.users[user.id] = user
        return user
    
    def create_group(self, name: str, members: List[User]) -> Group:
        group = Group(id=str(uuid.uuid4()), name=name, members=members)
        group.add_observer(BalanceNotifier())
        self.groups[group.id] = group
        return group
    
    def add_expense(self, group_id: str, payer: User, amount: float, 
                   description: str, split: Split, participants: List[User]) -> None:
        group = self.groups[group_id]
        expense = Expense(
            id=str(uuid.uuid4()),
            payer=payer,
            amount=amount,
            description=description,
            split_strategy=split,
            participants=participants
        )
        group.add_expense(expense)
    
    def get_settlements(self, group_id: str) -> List[Transaction]:
        return self.groups[group_id].simplify_debts()

# ============ Usage Example ============
if __name__ == "__main__":
    app = Splitwise()
    
    # Create users
    alice = app.create_user("Alice", "alice@mail.com")
    bob = app.create_user("Bob", "bob@mail.com")
    charlie = app.create_user("Charlie", "charlie@mail.com")
    
    # Create group
    trip = app.create_group("Vegas Trip", [alice, bob, charlie])
    
    # Add expenses with different split types
    app.add_expense(
        trip.id, alice, 300, "Hotel",
        EqualSplit(), [alice, bob, charlie]
    )
    
    app.add_expense(
        trip.id, bob, 150, "Dinner",
        ExactSplit({alice: 60, bob: 30, charlie: 60}),
        [alice, bob, charlie]
    )
    
    app.add_expense(
        trip.id, charlie, 100, "Gas",
        PercentageSplit({alice: 50, bob: 50, charlie: 0}),
        [alice, bob, charlie]
    )
    
    # Get settlements
    print("\n=== Simplified Settlements ===")
    for txn in app.get_settlements(trip.id):
        print(txn)
```

## Patterns Used

| Pattern | Application |
|---------|------------|
| **Strategy** | `Split` protocol with `EqualSplit`, `ExactSplit`, `PercentageSplit` |
| **Observer** | `BalanceObserver` notifies when balances update |
| **Factory** | `Splitwise.create_user()`, `Splitwise.create_group()` |
| **Data Class** | Python `@dataclass` for immutability |

## Bad vs. Good Design

### ❌ Bad
```python
# Hard-coded split logic in Group
def add_expense_bad(self, payer, amounts_dict):
    for user, amount in amounts_dict.items():
        if split_type == "equal":
            # ... calculations
        elif split_type == "exact":
            # ... more calculations
        # Adding new types = modify this function
```

### ✅ Good
```python
# Strategy pattern: plug in any Split implementation
def add_expense(self, expense: Expense):
    splits = expense.split_strategy.calculate(amount, participants)
    # No conditional logic, new splits don't require changes
```

## Concurrency Considerations

1. **Race Condition**: Multiple threads adding expenses simultaneously
   - **Solution**: Use `threading.Lock` on `Group.balances` dict
2. **Observer Notifications**: Async updates to prevent blocking
   - **Solution**: Thread pool executor for observer callbacks
3. **Debt Simplification**: Compute on background thread
   - **Solution**: Cache results, invalidate on expense add

```python
import threading
class Group:
    def __init__(self, ...):
        self.lock = threading.Lock()
    
    def add_expense(self, expense):
        with self.lock:
            # Thread-safe balance updates
            splits = expense.calculate_splits()
            for user, share in splits.items():
                self.balances[(user, expense.payer)] += share
```

## Extensibility

**Future Features:**
1. **New Split Type**: Implement `Split` protocol
2. **Custom Observers**: Extend `BalanceObserver` (email, SMS, webhook)
3. **Analytics**: Track spending patterns, member contributions
4. **Multi-currency**: Add exchange rate service
5. **Mobile Sync**: REST API over websockets

## Tradeoffs

| Aspect | Choice | Why |
|--------|--------|-----|
| **Debt Simplification** | Greedy algorithm | O(n log n), not optimal but fast |
| **Observer Notifications** | Synchronous | Simpler, but may block on slow observers |
| **Balance Storage** | Dict vs. Matrix | Dict saves space for sparse graphs |
| **Split Flexibility** | Protocol | Extensible, but validation is caller's responsibility |

## Follow-up Questions

1. **How would you handle currency conversion for international groups?** Consider exchange rate service, store original currency per expense, convert on settlement.

2. **What if users want to "undo" an expense after settlement?** Add `reverse_transaction()` that decrements balances, audit log to track reversals.

3. **How do you prevent someone from creating duplicate expenses?** Implement idempotent API with unique transaction IDs, check before insertion.

4. **Can expenses be edited after creation?** Rebuild balances from all expenses (immutable pattern) or track deltas (mutable pattern). Trade memory for simplicity.

5. **How would you scale this to 1M groups and 10M users?** Partition by group_id, use database instead of in-memory dicts, shard balance calculations.

6. **What if a user wants to split rent monthly but expenses vary?** Add recurring expense feature with `frequency` enum, recalculate monthly.

7. **How do you handle "partial settlements"?** Allow partial `settle_expense()` calls, remaining balance persists until fully settled.

## ELI10

Imagine you and your friends go to lunch. Friend A pays $30 for all three of you. Friend B paid for gas ($20) for only you and Friend A. Now:
- You owe A $10
- You owe B $10
- A owes B $10

Instead of 3 payments, we can simplify: You pay A $20, and A pays B $10. That's the "debt simplification."

**Splitwise does this automatically**, even with many people and complex percentages!

## Implementation Checklist

- [ ] User and Group creation
- [ ] Expense model with splits
- [ ] Balance tracking (DefaultDict for sparse data)
- [ ] `EqualSplit`, `ExactSplit`, `PercentageSplit` classes
- [ ] `simplify_debts()` algorithm (greedy approach)
- [ ] Observer pattern for notifications
- [ ] Thread-safety with locks
- [ ] Calculate net balance per user
- [ ] Validate split amounts sum to expense amount
- [ ] Unit tests for each split type
- [ ] Integration test: multi-user, multi-expense scenario
- [ ] Handle floating-point precision (round to cents)

---

← [BookMyShow](03-bookmyshow.md) | [Next: Notification System →](05-notification-system.md)