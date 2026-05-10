← [Rate Limiter](06-rate-limiter.md) | [Next: Food Delivery →](08-food-delivery.md)

# Cache System

**Difficulty:** Medium-Hard | **Time:** 90 mins | **Patterns:** Strategy, Decorator, Proxy

## Problem Statement

Design a high-performance cache system supporting multiple eviction policies (LRU, LFU, FIFO), TTL expiration, thread safety, and O(1) operations for both `get()` and `put()`.

**Core Requirements:**
- Get/Put operations in O(1) time
- Configurable max capacity with automatic eviction
- Eviction policies: LRU (Least Recently Used), LFU (Least Frequently Used), FIFO
- TTL (Time-To-Live) support with automatic expiration
- Thread-safe concurrent access
- Extensible design for custom policies

---

## Data Structures & O(1) Explanation

### LRU Cache: OrderedDict + HashMap
```
┌─────────────────────────────────────────┐
│ HashMap: {key → value}                  │
│ Fast O(1) lookup and update             │
└─────────────────────────────────────────┘
         ↓ linked to ↓
┌─────────────────────────────────────────┐
│ OrderedDict: [oldest ← → newest]        │
│ Tracks access order, O(1) move-to-end   │
└─────────────────────────────────────────┘
```

**Operations:**
- `get(key)`: O(1) dict lookup + O(1) move-to-end
- `put(key, val)`: O(1) insert/update
- Evict: O(1) popitem(last=False)

### LRU Cache: Custom Doubly-Linked List (Interview Favorite)
```
┌─────────────────────────────────────┐
│ HashMap: {key → DLLNode}            │
│ Node contains: key, value, prev, next
└─────────────────────────────────────┘
         ↓ links to ↓
┌──────────────────────────────────────────────┐
│ Doubly-Linked List:                          │
│ [Sentinel] ← N1 ←→ N2 ←→ N3 → [Sentinel]    │
│ (Most Recent)                (Least Recent)  │
└──────────────────────────────────────────────┘
```

**Steps:** `get()` moves node to head. `put()` inserts at head. Evict tail's prev. All O(1).

### LFU Cache: Frequency Buckets
```
┌────────────────────────────────────┐
│ HashMap: {key → (value, freq)}     │
└────────────────────────────────────┘
         ↓ links to ↓
┌────────────────────────────────────────────┐
│ Freq Map: {freq → [key1, key2, ...]}       │
│ freq=1 → [k1, k5, k3]                      │
│ freq=2 → [k2]                              │
│ freq=3 → [k4]                              │
└────────────────────────────────────────────┘
```

**Evict:** When full, evict ANY key with min_freq (oldest insertion). All O(1).

---

## Complete Implementation

```python
from collections import OrderedDict, defaultdict
from threading import RLock
from time import time
from typing import Protocol, Any, Optional, Callable
from dataclasses import dataclass
from functools import wraps
from abc import ABC, abstractmethod


# ============================================================================
# 1. PROTOCOL: Cache Interface
# ============================================================================

class CacheProtocol(Protocol):
    """Protocol defining cache interface."""
    def get(self, key: str) -> Any:
        ...
    
    def put(self, key: str, value: Any) -> None:
        ...


# ============================================================================
# 2. LRU CACHE: Simple OrderedDict Version
# ============================================================================

class LRUCacheSimple:
    """LRU using OrderedDict. O(1) get/put/evict."""
    
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()
    
    def get(self, key: str) -> Any:
        if key not in self.cache:
            return None
        self.cache.move_to_end(key)  # Mark as recently used
        return self.cache[key]
    
    def put(self, key: str, value: Any) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
            self.cache[key] = value
        else:
            if len(self.cache) >= self.capacity:
                self.cache.popitem(last=False)  # Remove least recent
            self.cache[key] = value


# ============================================================================
# 3. LRU CACHE: Custom Doubly-Linked List (Interview Favorite)
# ============================================================================

@dataclass
class DLLNode:
    """Doubly-linked list node."""
    key: str
    value: Any
    prev: Optional['DLLNode'] = None
    next: Optional['DLLNode'] = None


class LRUCache:
    """LRU using custom DLL + HashMap. Demonstrates interview-level thinking."""
    
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.map = {}  # {key → DLLNode}
        self.head = DLLNode("HEAD", None)
        self.tail = DLLNode("TAIL", None)
        self.head.next = self.tail
        self.tail.prev = self.head
    
    def _remove_node(self, node: DLLNode) -> None:
        """Remove node from list. O(1)."""
        node.prev.next = node.next
        node.next.prev = node.prev
    
    def _add_to_head(self, node: DLLNode) -> None:
        """Add node right after head. O(1)."""
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node
    
    def get(self, key: str) -> Any:
        if key not in self.map:
            return None
        node = self.map[key]
        self._remove_node(node)
        self._add_to_head(node)  # Mark as recently used
        return node.value
    
    def put(self, key: str, value: Any) -> None:
        if key in self.map:
            node = self.map[key]
            node.value = value
            self._remove_node(node)
            self._add_to_head(node)
        else:
            if len(self.map) >= self.capacity:
                lru_node = self.tail.prev
                self._remove_node(lru_node)
                del self.map[lru_node.key]
            
            new_node = DLLNode(key, value)
            self.map[key] = new_node
            self._add_to_head(new_node)


# ============================================================================
# 4. LFU CACHE: Frequency-based eviction
# ============================================================================

class LFUCache:
    """LFU using frequency buckets. Evict least frequently used."""
    
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # {key → value}
        self.freq = {}  # {key → frequency}
        self.freq_list = defaultdict(list)  # {freq → [keys]}
        self.min_freq = 0
    
    def get(self, key: str) -> Any:
        if key not in self.cache:
            return None
        self._update_freq(key)
        return self.cache[key]
    
    def put(self, key: str, value: Any) -> None:
        if self.capacity <= 0:
            return
        
        if key in self.cache:
            self.cache[key] = value
            self._update_freq(key)
        else:
            if len(self.cache) >= self.capacity:
                # Evict: remove ANY key with min_freq (FIFO within freq)
                evict_key = self.freq_list[self.min_freq].pop(0)
                del self.cache[evict_key]
                del self.freq[evict_key]
            
            self.cache[key] = value
            self.freq[key] = 1
            self.freq_list[1].append(key)
            self.min_freq = 1
    
    def _update_freq(self, key: str) -> None:
        """Increment frequency and reorganize buckets. O(1)."""
        f = self.freq[key]
        self.freq_list[f].remove(key)
        
        if not self.freq_list[f] and f == self.min_freq:
            self.min_freq += 1
        
        self.freq[key] = f + 1
        self.freq_list[f + 1].append(key)


# ============================================================================
# 5. TTL DECORATOR: Add expiration to any cache
# ============================================================================

class TTLCacheDecorator:
    """Decorator adding TTL (Time-To-Live) to any cache."""
    
    def __init__(self, cache: CacheProtocol, ttl_seconds: int = 300):
        self.cache = cache
        self.ttl = ttl_seconds
        self.expiry = {}  # {key → expiry_timestamp}
    
    def get(self, key: str) -> Any:
        if key in self.expiry and time() > self.expiry[key]:
            del self.expiry[key]
            return None
        return self.cache.get(key)
    
    def put(self, key: str, value: Any) -> None:
        self.cache.put(key, value)
        self.expiry[key] = time() + self.ttl


# ============================================================================
# 6. THREAD-SAFE WRAPPER: Proxy pattern for concurrency
# ============================================================================

class ThreadSafeCache:
    """Thread-safe proxy wrapping any cache implementation."""
    
    def __init__(self, cache: CacheProtocol):
        self.cache = cache
        self.lock = RLock()
    
    def get(self, key: str) -> Any:
        with self.lock:
            return self.cache.get(key)
    
    def put(self, key: str, value: Any) -> None:
        with self.lock:
            self.cache.put(key, value)


# ============================================================================
# 7. FACTORY: Create configured caches
# ============================================================================

def create_cache(policy: str, capacity: int, ttl: int = None, 
                 thread_safe: bool = False) -> CacheProtocol:
    """Factory function for cache instances."""
    if policy == "lru":
        cache = LRUCache(capacity)
    elif policy == "lfu":
        cache = LFUCache(capacity)
    else:
        raise ValueError(f"Unknown policy: {policy}")
    
    if ttl:
        cache = TTLCacheDecorator(cache, ttl)
    
    if thread_safe:
        cache = ThreadSafeCache(cache)
    
    return cache


# ============================================================================
# USAGE EXAMPLES
# ============================================================================

if __name__ == "__main__":
    # Example 1: LRU Cache
    lru = LRUCache(2)
    lru.put("a", 1)
    lru.put("b", 2)
    assert lru.get("a") == 1
    lru.put("c", 3)  # Evicts "b"
    assert lru.get("b") is None
    
    # Example 2: LFU Cache
    lfu = LFUCache(2)
    lfu.put("a", 1)
    lfu.put("b", 2)
    lfu.get("a")  # freq[a] = 2
    lfu.put("c", 3)  # Evicts "b" (freq=1)
    assert lfu.get("b") is None
    
    # Example 3: TTL + Thread-Safe
    cache = create_cache("lru", 100, ttl=60, thread_safe=True)
    cache.put("key", "value")
    assert cache.get("key") == "value"
    
    print("✓ All tests passed!")
```

---

## Design Patterns Applied

| Pattern | Usage | Benefit |
|---------|-------|---------|
| **Strategy** | Eviction policies (LRU, LFU, FIFO) | Swap algorithms without code changes |
| **Decorator** | `TTLCacheDecorator` | Add TTL to ANY cache implementation |
| **Proxy** | `ThreadSafeCache` | Transparent thread-safety wrapper |
| **Factory** | `create_cache()` | Simplified instantiation & configuration |
| **Protocol** | `CacheProtocol` | Duck typing for interface contracts |

---

## Key Tradeoffs

| Aspect | LRU | LFU |
|--------|-----|-----|
| **Time** | O(1) all ops | O(1) all ops |
| **Space** | O(capacity) | O(capacity) |
| **Logic** | Simpler | Frequency tracking = more complex |
| **Hit Rate** | Recency-biased | Popularity-biased |
| **Best For** | Temporal locality | Temporal + frequency patterns |

---

## Performance Analysis

```
Get:     O(1)  [map lookup]
Put:     O(1)  [insert/link ops both O(1)]
Evict:   O(1)  [remove node or pop bucket]
Space:   O(n)  [n = capacity]

Thread-Safe: Adds O(1) lock, no complexity growth.
TTL:         Adds O(1) timestamp store, lazy cleanup.
```

---

## Interview Considerations

✓ Explain doubly-linked list: "Enables O(1) node removal via pointers"  
✓ Why HashMap? "O(1) key lookup without array resizing"  
✓ LFU min_freq optimization: "Avoids scanning all frequencies"  
✓ Lazy TTL expiry: "Eager cleanup too expensive; check on access"  
✓ RLock vs Lock? "Reentrant for potential decorator chains"

---

## ELI10

**Cache** = Super-fast notebook. When you ask for info, check notebook first (fast!). If not there, fetch from library (slow), write it down. Notebook fills up → erase least-useful page.

**LRU** = Erase the page you used longest ago.  
**LFU** = Erase the page you use the least often.  
**TTL** = Pages auto-erase after time runs out.  
**Thread-Safe** = Let multiple kids use notebook without messing it up.

---

## Follow-Up Questions

1. **Distributed cache:** How to shard across multiple machines? (Consistent hashing)
2. **Write-through vs Write-back:** Trade durability for latency?
3. **Metrics:** Add hit/miss counters, eviction tracking?
4. **Warmup:** Pre-load cache on startup?
5. **Adaptive policies:** Switch policies based on hit rate?
6. **Bloom filters:** Pre-check for non-existent keys?

---

## Implementation Checklist

- [ ] Implement `get()` and `put()` for target policy
- [ ] Verify O(1) time complexity
- [ ] Handle capacity overflow & eviction
- [ ] Add TTL support via decorator
- [ ] Wrap with thread-safety proxy
- [ ] Test concurrent access
- [ ] Benchmark against built-ins (functools.lru_cache)
- [ ] Handle edge cases (capacity=0, key=None, etc.)
- [ ] Document internal state invariants
- [ ] Profile memory usage

---

← [Rate Limiter](06-rate-limiter.md) | [Next: Food Delivery →](08-food-delivery.md)