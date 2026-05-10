← [Ride Sharing](09-ride-sharing.md) | [Next: Logging Framework →](11-logging-framework.md)

# ATM Machine

## Problem Statement

Design an **ATM (Automated Teller Machine)** system that allows users to perform banking operations securely. The system must handle card authentication, account operations (withdraw, deposit, transfer), transaction history, and concurrent requests.

**Core Constraints:**
- Card-based authentication required
- Denomination selection for withdrawals (only permitted denominations available)
- Thread-safe concurrent transactions
- Transaction history tracking per account
- State machine enforcement (no invalid transitions)
- Proper validation chain before executing transactions

## Requirements

1. **Card Authentication**: Verify PIN and card validity
2. **Balance Check**: View current account balance
3. **Withdraw**: Select denominations, verify sufficient balance
4. **Deposit**: Add funds to account
5. **Transfer**: Send funds between accounts
6. **Transaction History**: Track all operations
7. **State Management**: IDLE → CARD_INSERTED → AUTHENTICATED → TRANSACTION

## System Design

### State Machine
```
┌──────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────────┐
│ IDLE │────▶│ CARD_INSERTED│────▶│AUTHENTICATED│────▶│ TRANSACTION  │
└──────┘     └──────────────┘     └─────────────┘     └──────────────┘
   ▲                                                           │
   └───────────────────────────────────────────────────────────┘
```

### Design Patterns

**1. State Pattern** - Manage ATM states and valid transitions
**2. Chain of Responsibility** - Validation pipeline (card → PIN → balance → session)
**3. Command Pattern** - Transaction encapsulation (withdraw, deposit, transfer)
**4. Singleton Pattern** - Central ATM manager

## Python Implementation

```python
from abc import ABC, abstractmethod
from enum import Enum
from dataclasses import dataclass, field
from typing import Dict, List, Optional
from datetime import datetime
from threading import Lock, RLock
import hashlib

# ==================== ENUMS ====================
class ATMState(Enum):
    IDLE = "IDLE"
    CARD_INSERTED = "CARD_INSERTED"
    AUTHENTICATED = "AUTHENTICATED"
    TRANSACTION = "TRANSACTION"

class TransactionType(Enum):
    WITHDRAW = "WITHDRAW"
    DEPOSIT = "DEPOSIT"
    TRANSFER = "TRANSFER"

# ==================== DATA MODELS ====================
@dataclass
class Transaction:
    timestamp: datetime
    type: TransactionType
    amount: float
    status: str  # SUCCESS, FAILED
    denomination_breakdown: Optional[Dict[int, int]] = None

@dataclass
class Account:
    account_id: str
    balance: float = 0.0
    pin_hash: str = ""
    transactions: List[Transaction] = field(default_factory=list)
    lock: RLock = field(default_factory=RLock)

@dataclass
class Card:
    card_number: str
    account_id: str
    is_valid: bool = True
    is_blocked: bool = False

# ==================== VALIDATORS (CHAIN OF RESPONSIBILITY) ====================
class Validator(ABC):
    def __init__(self, next_validator: Optional['Validator'] = None):
        self.next = next_validator

    @abstractmethod
    def validate(self, context: 'TransactionContext') -> tuple[bool, str]:
        pass

    def handle(self, context: 'TransactionContext') -> tuple[bool, str]:
        is_valid, message = self.validate(context)
        if not is_valid:
            return is_valid, message
        if self.next:
            return self.next.handle(context)
        return True, "Validation passed"

@dataclass
class TransactionContext:
    amount: float
    atm: 'ATM'
    card: Optional[Card] = None
    account: Optional[Account] = None

class CardValidator(Validator):
    def validate(self, context: TransactionContext) -> tuple[bool, str]:
        if not context.card or not context.card.is_valid:
            return False, "Card is invalid"
        if context.card.is_blocked:
            return False, "Card is blocked"
        return True, "Card valid"

class BalanceValidator(Validator):
    def validate(self, context: TransactionContext) -> tuple[bool, str]:
        if not context.account or context.amount > context.account.balance:
            return False, "Insufficient balance"
        return True, "Sufficient balance"

class DailyLimitValidator(Validator):
    DAILY_LIMIT = 10000
    
    def validate(self, context: TransactionContext) -> tuple[bool, str]:
        today = datetime.now().date()
        daily_total = sum(
            t.amount for t in context.account.transactions
            if t.timestamp.date() == today and t.status == "SUCCESS"
        )
        if daily_total + context.amount > self.DAILY_LIMIT:
            return False, f"Exceeds daily limit of {self.DAILY_LIMIT}"
        return True, "Within daily limit"

# ==================== COMMANDS (COMMAND PATTERN) ====================
class TransactionCommand(ABC):
    @abstractmethod
    def execute(self, atm: 'ATM', account: Account, amount: float) -> tuple[bool, str, Transaction]:
        pass

class WithdrawCommand(TransactionCommand):
    DENOMINATIONS = [100, 50, 20, 10, 5, 1]
    AVAILABLE_CASH = {100: 100, 50: 200, 20: 500, 10: 1000, 5: 2000, 1: 5000}
    
    def get_denominations(self, amount: int) -> Optional[Dict[int, int]]:
        """Greedy algorithm to break amount into denominations"""
        result = {}
        for denom in self.DENOMINATIONS:
            if amount == 0:
                break
            count = min(amount // denom, self.AVAILABLE_CASH[denom])
            if count > 0:
                result[denom] = count
                amount -= count * denom
        return result if amount == 0 else None

    def execute(self, atm: 'ATM', account: Account, amount: float) -> tuple[bool, str, Transaction]:
        with account.lock:
            denominations = self.get_denominations(int(amount))
            if not denominations:
                return False, "Cannot dispense requested amount", Transaction(
                    timestamp=datetime.now(),
                    type=TransactionType.WITHDRAW,
                    amount=amount,
                    status="FAILED"
                )
            
            account.balance -= amount
            txn = Transaction(
                timestamp=datetime.now(),
                type=TransactionType.WITHDRAW,
                amount=amount,
                status="SUCCESS",
                denomination_breakdown=denominations
            )
            account.transactions.append(txn)
            return True, f"Withdrawal successful: {denominations}", txn

class DepositCommand(TransactionCommand):
    def execute(self, atm: 'ATM', account: Account, amount: float) -> tuple[bool, str, Transaction]:
        with account.lock:
            account.balance += amount
            txn = Transaction(
                timestamp=datetime.now(),
                type=TransactionType.DEPOSIT,
                amount=amount,
                status="SUCCESS"
            )
            account.transactions.append(txn)
            return True, f"Deposit of {amount} successful", txn

class TransferCommand(TransactionCommand):
    def execute(self, atm: 'ATM', account: Account, amount: float, 
                target_account_id: str) -> tuple[bool, str, Transaction]:
        target = atm.get_account(target_account_id)
        if not target:
            return False, "Target account not found", Transaction(
                timestamp=datetime.now(),
                type=TransactionType.TRANSFER,
                amount=amount,
                status="FAILED"
            )
        
        with account.lock, target.lock:
            account.balance -= amount
            target.balance += amount
            txn = Transaction(
                timestamp=datetime.now(),
                type=TransactionType.TRANSFER,
                amount=amount,
                status="SUCCESS"
            )
            account.transactions.append(txn)
            return True, f"Transfer of {amount} to {target_account_id} successful", txn

# ==================== ATM STATE MANAGEMENT ====================
class ATMState:
    def __init__(self, atm: 'ATM'):
        self.atm = atm

    def insert_card(self, card: Card): raise NotImplementedError
    def enter_pin(self, pin: str): raise NotImplementedError
    def perform_transaction(self, command: TransactionCommand, amount: float): raise NotImplementedError
    def eject_card(self): raise NotImplementedError

class IdleState(ATMState):
    def insert_card(self, card: Card):
        self.atm.current_card = card
        self.atm.state = self.atm.card_inserted_state
        print("Card inserted")

class CardInsertedState(ATMState):
    def enter_pin(self, pin: str):
        card = self.atm.current_card
        account = self.atm.get_account(card.account_id)
        
        pin_hash = hashlib.sha256(pin.encode()).hexdigest()
        if pin_hash == account.pin_hash:
            self.atm.current_account = account
            self.atm.state = self.atm.authenticated_state
            print("Authentication successful")
        else:
            print("Invalid PIN")

class AuthenticatedState(ATMState):
    def perform_transaction(self, command: TransactionCommand, amount: float):
        context = TransactionContext(amount, self.atm, self.atm.current_card, self.atm.current_account)
        
        validator_chain = CardValidator(
            BalanceValidator(DailyLimitValidator())
        )
        
        is_valid, message = validator_chain.handle(context)
        if not is_valid:
            print(f"Validation failed: {message}")
            return
        
        success, msg, txn = command.execute(self.atm, self.atm.current_account, amount)
        print(msg)
        return txn

    def eject_card(self):
        self.atm.state = self.atm.idle_state
        self.atm.current_card = None
        self.atm.current_account = None
        print("Card ejected")

# ==================== ATM MACHINE ====================
class ATM:
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
    
    def __init__(self):
        if not hasattr(self, 'initialized'):
            self.accounts: Dict[str, Account] = {}
            self.cards: Dict[str, Card] = {}
            self.global_lock = Lock()
            
            # State objects
            self.idle_state = IdleState(self)
            self.card_inserted_state = CardInsertedState(self)
            self.authenticated_state = AuthenticatedState(self)
            
            self.state = self.idle_state
            self.current_card: Optional[Card] = None
            self.current_account: Optional[Account] = None
            self.initialized = True
    
    def add_account(self, account_id: str, balance: float, pin: str):
        pin_hash = hashlib.sha256(pin.encode()).hexdigest()
        self.accounts[account_id] = Account(account_id, balance, pin_hash)
        self.cards[account_id] = Card(f"CARD_{account_id}", account_id)
    
    def get_account(self, account_id: str) -> Optional[Account]:
        return self.accounts.get(account_id)
    
    def insert_card(self, card: Card):
        self.state.insert_card(card)
    
    def enter_pin(self, pin: str):
        self.state.enter_pin(pin)
    
    def withdraw(self, amount: float):
        self.state.perform_transaction(WithdrawCommand(), amount)
    
    def deposit(self, amount: float):
        self.state.perform_transaction(DepositCommand(), amount)
    
    def transfer(self, target_account_id: str, amount: float):
        self.state.perform_transaction(
            TransferCommand(), amount
        )  # Simplified transfer
    
    def check_balance(self) -> Optional[float]:
        if self.current_account:
            return self.current_account.balance
        return None
    
    def print_statement(self) -> List[Transaction]:
        if self.current_account:
            return self.current_account.transactions
        return []
    
    def eject_card(self):
        self.state.eject_card()

# ==================== EXAMPLE USAGE ====================
if __name__ == "__main__":
    atm = ATM()
    atm.add_account("ACC001", 5000, "1234")
    
    print("=== ATM Session ===")
    card = atm.cards["ACC001"]
    
    atm.insert_card(card)
    atm.enter_pin("1234")
    
    print(f"Balance: {atm.check_balance()}")
    atm.withdraw(250)
    print(f"Balance: {atm.check_balance()}")
    
    atm.deposit(500)
    print(f"Balance: {atm.check_balance()}")
    
    print("\n=== Transaction History ===")
    for txn in atm.print_statement():
        print(f"{txn.timestamp} - {txn.type.value}: {txn.amount} ({txn.status})")
    
    atm.eject_card()
```

## Concurrency Considerations

```python
# Use RLock for reentrant locking on accounts
# Global lock for ATM state transitions
# Transaction atomicity via context managers
```

## Follow-Up Questions

1. How would you handle network failures during fund transfers?
2. What security measures prevent brute-force PIN attacks?
3. How to implement transaction rollback on partial failures?
4. Design load balancing across multiple ATM machines nationwide?
5. How to audit and prevent double-spending attacks?
6. What happens if cash dispenser runs out of denominations?

## ELI10: Explain Like I'm 10

An ATM is like a vending machine for money! You insert your special card (like a key), punch in your secret number (PIN), then you can ask it to give you money, add money, or move money to a friend's account. The machine checks: "Do you have enough money?" "Is your PIN correct?" "Are you allowed to take this much today?" Only if all checks pass does it give you cash in specific bills!

## Implementation Checklist

- [ ] Card validation and blocking mechanism
- [ ] PIN hashing with salting (enhance with bcrypt)
- [ ] State machine enforcement (no invalid transitions)
- [ ] Validation chain (Card → PIN → Balance → Daily Limit)
- [ ] Transaction commands (Withdraw, Deposit, Transfer)
- [ ] Denomination breakdown algorithm
- [ ] Thread-safe account operations (RLock)
- [ ] Transaction history persistence
- [ ] Daily withdrawal limits
- [ ] Concurrency testing with multiple threads
- [ ] Error handling and recovery
- [ ] Cash inventory management

← [Ride Sharing](09-ride-sharing.md) | [Next: Logging Framework →](11-logging-framework.md)