← [ATM](10-atm.md) | [Next: Shopping Cart →](12-shopping-cart.md)

# Logging Framework

## Problem Statement

Design a thread-safe logging framework that supports multiple log levels, handlers, and formatters. The system should allow applications to log messages at different severity levels and route them to multiple destinations (console, file) with customizable formatting.

## Requirements

### Functional Requirements
1. **Log Levels**: Support DEBUG, INFO, WARNING, ERROR, CRITICAL with hierarchical filtering
2. **Multiple Handlers**: Route logs to console and file simultaneously
3. **Formatters**: Customize log message format (timestamp, level, message)
4. **Logger Factory**: Single global logger instance (Singleton pattern)
5. **LogRecord**: Encapsulate log message metadata (timestamp, level, message, thread info)
6. **Thread Safety**: Multiple threads can log concurrently without race conditions

### Non-Functional Requirements
- Minimal performance overhead for disabled log levels
- Thread-safe without deadlocks
- Extensible for custom handlers and formatters
- Clean separation of concerns

## Design Patterns & Concepts

- **Chain of Responsibility**: Level filtering (each handler checks if level is enabled)
- **Strategy**: Different formatting strategies
- **Singleton**: Global logger factory
- **Protocol**: Handler and Formatter abstractions
- **Threading**: Lock-based synchronization

## Python Implementation

```python
from dataclasses import dataclass, field
from datetime import datetime
from enum import IntEnum
from pathlib import Path
from threading import Lock
from typing import Protocol, List
from abc import ABC, abstractmethod
import threading
import sys

class LogLevel(IntEnum):
    """Log level hierarchy"""
    DEBUG = 10
    INFO = 20
    WARNING = 30
    ERROR = 40
    CRITICAL = 50

@dataclass
class LogRecord:
    """Encapsulates a log message with metadata"""
    timestamp: datetime
    level: LogLevel
    message: str
    thread_name: str = field(default_factory=threading.current_thread().name)
    thread_id: int = field(default_factory=threading.get_ident)

class Formatter(Protocol):
    """Formatter strategy protocol"""
    def format(self, record: LogRecord) -> str:
        """Format a LogRecord into a string"""
        ...

class SimpleFormatter:
    """Basic formatter: timestamp - LEVEL - message"""
    def format(self, record: LogRecord) -> str:
        time_str = record.timestamp.strftime("%Y-%m-%d %H:%M:%S")
        return f"[{time_str}] {record.level.name:8} - {record.message}"

class DetailedFormatter:
    """Detailed formatter: includes thread info"""
    def format(self, record: LogRecord) -> str:
        time_str = record.timestamp.strftime("%Y-%m-%d %H:%M:%S.%f")[:-3]
        return (
            f"[{time_str}] {record.level.name:8} "
            f"[Thread-{record.thread_id}:{record.thread_name}] "
            f"{record.message}"
        )

class JSONFormatter:
    """JSON-style formatter"""
    def format(self, record: LogRecord) -> str:
        return (
            f'{{"timestamp": "{record.timestamp.isoformat()}", '
            f'"level": "{record.level.name}", '
            f'"message": "{record.message}"}}'
        )

class Handler(ABC):
    """Base handler with Chain of Responsibility"""
    def __init__(self, level: LogLevel = LogLevel.DEBUG):
        self.level = level
        self.formatter: Formatter = SimpleFormatter()

    def set_formatter(self, formatter: Formatter) -> None:
        """Set the formatter strategy"""
        self.formatter = formatter

    def handle(self, record: LogRecord) -> bool:
        """Chain of Responsibility: check level, emit if enabled"""
        if record.level >= self.level:
            self.emit(record)
            return True
        return False

    @abstractmethod
    def emit(self, record: LogRecord) -> None:
        """Emit the log record (implemented by subclasses)"""
        pass

class ConsoleHandler(Handler):
    """Output logs to stdout/stderr"""
    def emit(self, record: LogRecord) -> None:
        output = sys.stderr if record.level >= LogLevel.WARNING else sys.stdout
        print(self.formatter.format(record), file=output)

class FileHandler(Handler):
    """Output logs to a file"""
    def __init__(self, filename: str, level: LogLevel = LogLevel.DEBUG):
        super().__init__(level)
        self.filename = Path(filename)
        self.filename.parent.mkdir(parents=True, exist_ok=True)

    def emit(self, record: LogRecord) -> None:
        with open(self.filename, 'a', encoding='utf-8') as f:
            f.write(self.formatter.format(record) + '\n')

class Logger:
    """Thread-safe logger instance"""
    def __init__(self):
        self._handlers: List[Handler] = []
        self._lock = Lock()
        self._level = LogLevel.DEBUG

    def add_handler(self, handler: Handler) -> None:
        """Add a handler"""
        with self._lock:
            self._handlers.append(handler)

    def set_level(self, level: LogLevel) -> None:
        """Set minimum log level"""
        with self._lock:
            self._level = level

    def _log(self, level: LogLevel, message: str) -> None:
        """Internal logging method"""
        if level < self._level:
            return

        record = LogRecord(
            timestamp=datetime.now(),
            level=level,
            message=message
        )

        with self._lock:
            for handler in self._handlers:
                handler.handle(record)

    def debug(self, message: str) -> None:
        self._log(LogLevel.DEBUG, message)

    def info(self, message: str) -> None:
        self._log(LogLevel.INFO, message)

    def warning(self, message: str) -> None:
        self._log(LogLevel.WARNING, message)

    def error(self, message: str) -> None:
        self._log(LogLevel.ERROR, message)

    def critical(self, message: str) -> None:
        self._log(LogLevel.CRITICAL, message)

class LoggerFactory:
    """Singleton logger factory"""
    _instance: Logger | None = None
    _lock = Lock()

    @classmethod
    def get_logger(cls) -> Logger:
        """Get or create the singleton logger instance"""
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = Logger()
        return cls._instance

# Usage Example
def main():
    logger = LoggerFactory.get_logger()
    
    # Add console handler with simple formatter
    console = ConsoleHandler(LogLevel.INFO)
    console.set_formatter(DetailedFormatter())
    logger.add_handler(console)
    
    # Add file handler with JSON formatter
    file_handler = FileHandler("app.log", LogLevel.DEBUG)
    file_handler.set_formatter(JSONFormatter())
    logger.add_handler(file_handler)
    
    logger.debug("Debug message")
    logger.info("Application started")
    logger.warning("Low memory")
    logger.error("Failed to connect")
    logger.critical("System failure")

if __name__ == "__main__":
    main()
```

## Comparison with Python's `logging` Module

| Feature | Custom Framework | Python `logging` |
|---------|-----------------|-----------------|
| Simplicity | ✓ Minimal | ✗ Complex API |
| Thread Safety | ✓ Explicit Lock | ✓ Built-in RLock |
| Handlers | ✓ Core feature | ✓ Rich ecosystem |
| Formatters | ✓ Strategy pattern | ✓ %-style formatting |
| Extensibility | ✗ Limited | ✓ Highly extensible |
| Performance | ✓ Lightweight | ✗ Overhead |
| Production-Ready | ✗ Educational | ✓ Battle-tested |

## Key Design Insights

1. **Chain of Responsibility**: Each handler independently checks log level, allowing flexible filtering
2. **Thread Safety**: Lock protects handler list and prevents concurrent writes
3. **Strategy Pattern**: Formatters are pluggable, enabling any output format
4. **Singleton Pattern**: Factory ensures single logger instance across application
5. **Protocol-Based Design**: Handlers and formatters follow structural typing (duck typing with hints)

## ELI10

Imagine a mailbox system:
- **Log Levels**: Different colored envelopes (DEBUG=white, INFO=blue, WARNING=yellow, ERROR=red, CRITICAL=black)
- **Handlers**: Two mail carriers—one prints messages to a screen, one delivers to a mailbox file
- **Formatters**: Different ways to write addresses on envelopes
- **Logger Factory**: One global mailbox everyone uses
- **Thread-Safe**: A lock ensures mail carriers don't bump into each other

## Follow-ups

1. Add rotation support to FileHandler (daily, by size)
2. Implement a BufferingHandler for batched writes
3. Add custom filters based on message content
4. Support structured logging (key-value pairs)
5. Implement async handler for non-blocking I/O
6. Add context variables (request IDs, user info)

## Implementation Checklist

- [ ] LogRecord dataclass with metadata
- [ ] LogLevel enum with hierarchy
- [ ] Formatter protocol and implementations (Simple, Detailed, JSON)
- [ ] Handler base class with Chain of Responsibility
- [ ] ConsoleHandler implementation
- [ ] FileHandler implementation with directory creation
- [ ] Logger with thread-safe _log method
- [ ] LoggerFactory Singleton implementation
- [ ] Test concurrent logging from multiple threads
- [ ] Test level filtering (log levels respected)
- [ ] Test multiple handlers receive same record
- [ ] Test custom formatters work correctly
- [ ] Compare output with Python's logging module

← [ATM](10-atm.md) | [Next: Shopping Cart →](12-shopping-cart.md)