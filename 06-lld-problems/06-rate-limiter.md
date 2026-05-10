← [Notification](05-notification-system.md) | [Next: Cache System →](07-cache-system.md)

# Rate Limiter

## Problem Statement

Design a rate limiter that prevents API abuse by limiting the number of requests a user or IP address can make within a given time window. The system must support multiple rate-limiting algorithms, be thread-safe, and handle concurrent requests efficiently.

**Core Requirements:**
- Limit requests per user/IP address
- Support multiple limiting algorithms
- Thread-safe for concurrent access
- Constant-time lookup and updates
- Extensible for new algorithms

---

## Design Approach

We'll implement a **Strategy Pattern** where each algorithm is a separate rate limiter class. Clients can choose which algorithm fits their needs.

```python
from typing import Protocol
from threading import Lock
from collections import deque
from time import time
from abc import ABC, abstractmethod


class RateLimiter(Protocol):
    """Protocol for rate limiter implementations."""
    
    def allow_request(self, identifier: str) -> bool:
        """
        Check if a request from the given identifier is allowed.
        
        Args:
            identifier: User ID or IP address
            
        Returns:
            True if request is allowed, False otherwise
        """
        ...
```

---

## Algorithm 1: Token Bucket

**Concept:** Tokens refill at a fixed rate. Each request consumes one token. If no tokens available, request is rejected.

```python
class TokenBucketLimiter:
    """Token Bucket algorithm for rate limiting."""
    
    def __init__(self, capacity: int, refill_rate: float):
        """
        Args:
            capacity: Maximum tokens in bucket
            refill_rate: Tokens added per second
        """
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.buckets: dict[str, tuple[float, float]] = {}  # {id: (tokens, last_refill_time)}
        self.lock = Lock()
    
    def allow_request(self, identifier: str) -> bool:
        with self.lock:
            now = time()
            
            if identifier not in self.buckets:
                self.buckets[identifier] = (self.capacity, now)
                return True
            
            tokens, last_refill = self.buckets[identifier]
            elapsed = now - last_refill
            
            # Refill tokens based on elapsed time
            tokens = min(self.capacity, tokens + elapsed * self.refill_rate)
            
            if tokens >= 1:
                tokens -= 1
                self.buckets[identifier] = (tokens, now)
                return True
            
            self.buckets[identifier] = (tokens, now)
            return False
```

**Pros:** Handles burst traffic, smooth request distribution  
**Cons:** Requires precise timing, memory per user

---

## Algorithm 2: Sliding Window Log

**Concept:** Track exact timestamps of requests within a time window. New request allowed if count < limit.

```python
class SlidingWindowLimiter:
    """Sliding Window Log algorithm for rate limiting."""
    
    def __init__(self, limit: int, window_size: int):
        """
        Args:
            limit: Maximum requests allowed per window
            window_size: Time window in seconds
        """
        self.limit = limit
        self.window_size = window_size
        self.requests: dict[str, deque[float]] = {}  # {id: deque of timestamps}
        self.lock = Lock()
    
    def allow_request(self, identifier: str) -> bool:
        with self.lock:
            now = time()
            
            if identifier not in self.requests:
                self.requests[identifier] = deque([now])
                return True
            
            request_log = self.requests[identifier]
            window_start = now - self.window_size
            
            # Remove old requests outside the window
            while request_log and request_log[0] < window_start:
                request_log.popleft()
            
            if len(request_log) < self.limit:
                request_log.append(now)
                return True
            
            return False
```

**Pros:** Most accurate, no burst allowance  
**Cons:** High memory usage, O(n) cleanup per request

---

## Algorithm 3: Fixed Window Counter

**Concept:** Divide time into fixed windows. Count requests in current window. Reset each window.

```python
class FixedWindowLimiter:
    """Fixed Window Counter algorithm for rate limiting."""
    
    def __init__(self, limit: int, window_size: int):
        """
        Args:
            limit: Maximum requests per window
            window_size: Time window in seconds
        """
        self.limit = limit
        self.window_size = window_size
        self.windows: dict[str, tuple[int, int]] = {}  # {id: (count, window_start)}
        self.lock = Lock()
    
    def allow_request(self, identifier: str) -> bool:
        with self.lock:
            now = time()
            current_window = int(now // self.window_size)
            
            if identifier not in self.windows:
                self.windows[identifier] = (1, current_window)
                return True
            
            count, window_start = self.windows[identifier]
            
            # New window started
            if current_window > window_start:
                self.windows[identifier] = (1, current_window)
                return True
            
            # Same window
            if count < self.limit:
                self.windows[identifier] = (count + 1, window_start)
                return True
            
            return False
```

**Pros:** Simple, low memory  
**Cons:** Boundary burst issue (requests pile up between windows)

---

## Algorithm 4: Leaky Bucket

**Concept:** Requests queued, processed at constant rate. Overflow rejected.

```python
class LeakyBucketLimiter:
    """Leaky Bucket algorithm for rate limiting."""
    
    def __init__(self, capacity: int, leak_rate: float):
        """
        Args:
            capacity: Maximum requests in bucket (queue size)
            leak_rate: Requests processed per second
        """
        self.capacity = capacity
        self.leak_rate = leak_rate
        self.buckets: dict[str, tuple[int, float]] = {}  # {id: (queue_size, last_leak_time)}
        self.lock = Lock()
    
    def allow_request(self, identifier: str) -> bool:
        with self.lock:
            now = time()
            
            if identifier not in self.buckets:
                self.buckets[identifier] = (1, now)
                return True
            
            queue_size, last_leak = self.buckets[identifier]
            elapsed = now - last_leak
            
            # Leak requests at constant rate
            leaked = int(elapsed * self.leak_rate)
            queue_size = max(0, queue_size - leaked)
            
            if queue_size < self.capacity:
                queue_size += 1
                self.buckets[identifier] = (queue_size, now)
                return True
            
            self.buckets[identifier] = (queue_size, now)
            return False
```

**Pros:** Smooth processing, prevents queue overflow  
**Cons:** Requests delayed in queue, requires tracking leak time

---

## Comparison Table

| Algorithm | Accuracy | Memory | Time Complexity | Burst Handling | Use Case |
|-----------|----------|--------|-----------------|----------------|----------|
| Token Bucket | Medium | Low | O(1) | Allows bursts | API with traffic spikes |
| Sliding Window Log | High | High | O(n) | No bursts | Strict compliance |
| Fixed Window | Low | Low | O(1) | Boundary spike | Simple, fast scenarios |
| Leaky Bucket | High | Medium | O(1) | Smooth flow | Fair processing |

---

## Middleware Integration Example

```python
import functools
from flask import request, jsonify


class RateLimiterMiddleware:
    def __init__(self, limiter: RateLimiter, get_identifier=None):
        self.limiter = limiter
        self.get_identifier = get_identifier or self._get_ip
    
    def _get_ip(self) -> str:
        return request.remote_addr
    
    def check_rate_limit(self, func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            identifier = self.get_identifier()
            
            if not self.limiter.allow_request(identifier):
                return jsonify({"error": "Rate limit exceeded"}), 429
            
            return func(*args, **kwargs)
        
        return wrapper


# Usage
limiter = TokenBucketLimiter(capacity=10, refill_rate=2.0)
middleware = RateLimiterMiddleware(limiter)

@app.route("/api/data")
@middleware.check_rate_limit
def get_data():
    return {"data": "example"}
```

---

## Design Patterns Applied

1. **Strategy Pattern:** Multiple algorithms interchangeable
2. **Protocol Pattern:** Type-safe abstractions
3. **Singleton Pattern:** One limiter instance per service
4. **Decorator Pattern:** Middleware wraps functions

---

## Extensibility

Add new algorithms by implementing the `RateLimiter` protocol:

```python
class AdaptiveRateLimiter:
    """Adjusts limits based on server load."""
    
    def __init__(self, base_limit: int):
        self.base_limit = base_limit
        self.current_limit = base_limit
        self.requests: dict[str, list] = {}
        self.lock = Lock()
    
    def set_current_limit(self, limit: int):
        with self.lock:
            self.current_limit = limit
    
    def allow_request(self, identifier: str) -> bool:
        with self.lock:
            if identifier not in self.requests:
                self.requests[identifier] = [time()]
                return True
            
            now = time()
            window_start = now - 60
            
            self.requests[identifier] = [
                t for t in self.requests[identifier] if t > window_start
            ]
            
            if len(self.requests[identifier]) < self.current_limit:
                self.requests[identifier].append(now)
                return True
            
            return False
```

---

## Tradeoffs

| Aspect | Tradeoff |
|--------|----------|
| **Accuracy vs Speed** | Token Bucket faster but less accurate; Sliding Window slower but precise |
| **Memory vs Complexity** | Fixed Window minimal memory, higher boundary issues |
| **Burst vs Fairness** | Token Bucket allows bursts; Leaky Bucket ensures fairness |
| **Distributed Systems** | Single-server solutions; Redis/distributed needed for clusters |

---

## Follow-up Questions

1. **How would you distribute rate limiting across multiple servers?**
   - Use Redis with Lua scripts for atomic operations
   - Implement centralized counter with eventual consistency

2. **How to handle users with different rate limits (premium vs free)?**
   - Add tier parameter: `allow_request(identifier, tier)`
   - Maintain separate buckets per tier

3. **How to track and alert on rate limit abuse?**
   - Log rejections, analyze patterns, trigger alerts

4. **What if a user legitimately needs burst traffic?**
   - Implement whitelist exceptions, priority queues

---

## ELI10 Explanation

**Rate Limiter = Bouncer at a Club**

- **Token Bucket:** Bouncer hands out tickets. You get tickets regularly. Need 1 ticket to enter.
- **Sliding Window:** Bouncer checks a log of last 60 minutes. Once 100 people entered, no more.
- **Fixed Window:** Every hour resets. Only 100 people per hour allowed.
- **Leaky Bucket:** Bouncer lets people in until room full. People exit at steady pace.

---

## Implementation Checklist

- [ ] Thread safety with locks confirmed
- [ ] Clock precision handled (system time changes)
- [ ] Memory cleanup for old entries
- [ ] Per-user/IP isolation verified
- [ ] Burst traffic scenarios tested
- [ ] Concurrent request handling tested
- [ ] Monitoring and metrics added
- [ ] Configuration dynamic update support
- [ ] Error handling for edge cases
- [ ] Integration with web framework

---

← [Notification](05-notification-system.md) | [Next: Cache System →](07-cache-system.md)