← [Behavioral Patterns](03-behavioral.md) | [Next: Concurrency Deep Dive →](../05-concurrency.md)

# Section 4.4 — Concurrency Design Patterns

## Overview

Concurrency patterns solve the fundamental challenges of multi-threaded, async, and multi-process systems: **coordination, safety, ordering, and decoupling**. Unlike sequential patterns, concurrency patterns must reason about *time*, *ordering*, and *resource contention*. They form the backbone of production systems at scale.

**Core insight**: Pick the right concurrency pattern and your system is elegant and fast. Pick the wrong one and you're debugging race conditions at 3 AM.

---

## 1. Producer-Consumer Pattern

### The Concurrency Problem

Without this pattern, producers and consumers are tightly coupled. A producer generating data must wait for consumers to process it. If the producer is faster than the consumer (or vice versa), you either lose data or waste resources with busy-waiting.

**Symptoms**:
- Unbounded memory growth (producer writing faster than consumer consumes)
- CPU thrashing (consumer polling for work)
- Deadlocks (both waiting for each other)

### Real-World Analogy

A bakery (producer) makes bread and places it on a conveyor belt (queue). Customers (consumers) grab bread from the belt. The belt has limited space (bounded buffer). If the bakery works too fast, bread spoils (backpressure needed). If customers shop slower than bread is made, the belt fills up and the bakery must wait.

### Timeline Diagram

```
Thread 1 (Producer)          Queue              Thread 2 (Consumer)
|                            |                  |
+-- produce_item()           |                  |
|   [item=data_1]            |                  |
+-- queue.put(data_1) -----> |queue=[data_1]    |
|                            |                  +-- consume_item()
|                            | <----- queue.get() item=data_1
+-- produce_item()           |                  +-- process(data_1)
|   [item=data_2]            |                  |
+-- queue.put(data_2) -----> |queue=[data_2]    |
|   (blocks if full)         |                  |
    [waits: queue full]      |                  +-- consume_item()
                             | <----- queue.get()
+-- queue.put(data_2) -----> |queue=[data_2]    |
|   (unblocked)              |                  +-- process(data_2)
```

### Full Implementation: Threading + Queue

```python
from queue import Queue, Full, Empty
from typing import Any, Callable, TypeVar
import threading
import time

T = TypeVar('T')

class BoundedProducerConsumer:
    """Thread-safe producer-consumer with bounded buffer."""
    
    def __init__(self, max_size: int = 10):
        self.queue: Queue[Any] = Queue(maxsize=max_size)
        self.lock = threading.Lock()
        self._stats = {'produced': 0, 'consumed': 0}
    
    def producer(self, item_generator: Callable[[], T], count: int, 
                 block: bool = True, timeout: float | None = None) -> None:
        """Produce items with optional blocking/timeout."""
        for i in range(count):
            item = item_generator()
            try:
                self.queue.put(item, block=block, timeout=timeout)
                with self.lock:
                    self._stats['produced'] += 1
                print(f"[Producer] Put item {i}: {item}")
            except Full:
                print(f"[Producer] Queue full! Dropping item {i}.")
            time.sleep(0.1)  # Simulate work
    
    def consumer(self, processor: Callable[[T], None], 
                 count: int | None = None) -> None:
        """Consume items."""
        consumed_count = 0
        while count is None or consumed_count < count:
            try:
                item = self.queue.get(timeout=1.0)
                processor(item)
                with self.lock:
                    self._stats['consumed'] += 1
                consumed_count += 1
            except Empty:
                print("[Consumer] Queue empty, timeout.")
                break
            time.sleep(0.3)  # Simulate processing
    
    def get_stats(self) -> dict:
        with self.lock:
            return self._stats.copy()


# Usage
if __name__ == "__main__":
    pc = BoundedProducerConsumer(max_size=5)
    
    def make_item() -> dict:
        return {'data': 'important', 'ts': time.time()}
    
    def process_item(item: dict) -> None:
        print(f"[Processor] Processing: {item}")
    
    producer_thread = threading.Thread(
        target=pc.producer, 
        args=(make_item, 10)
    )
    consumer_thread = threading.Thread(
        target=pc.consumer, 
        args=(process_item, 10)
    )
    
    producer_thread.start()
    consumer_thread.start()
    
    producer_thread.join()
    consumer_thread.join()
    
    print(f"Stats: {pc.get_stats()}")
```

### Implementation: Asyncio Queue

```python
import asyncio
from typing import AsyncGenerator, Callable, Any

class AsyncProducerConsumer:
    """Async producer-consumer using asyncio.Queue."""
    
    def __init__(self, max_size: int = 10):
        self.queue: asyncio.Queue[Any] = asyncio.Queue(maxsize=max_size)
        self._stats = {'produced': 0, 'consumed': 0}
    
    async def producer(self, item_gen: AsyncGenerator, count: int) -> None:
        """Async producer."""
        async for i, item in async_enumerate(item_gen, count):
            await self.queue.put(item)
            self._stats['produced'] += 1
            print(f"[Async Producer] Put: {item}")
            await asyncio.sleep(0.1)
    
    async def consumer(self, processor: Callable, count: int) -> None:
        """Async consumer."""
        for _ in range(count):
            try:
                item = await asyncio.wait_for(self.queue.get(), timeout=2.0)
                await processor(item)
                self._stats['consumed'] += 1
            except asyncio.TimeoutError:
                print("[Async Consumer] Timeout waiting for item.")
                break
            await asyncio.sleep(0.2)


async def async_enumerate(gen: AsyncGenerator, max_count: int):
    """Helper to limit async generator."""
    i = 0
    async for item in gen:
        if i >= max_count:
            break
        yield i, item
        i += 1


async def item_generator_async() -> AsyncGenerator:
    """Async generator of items."""
    for i in range(20):
        yield {'id': i, 'data': f'item_{i}'}
        await asyncio.sleep(0.05)


async def process_item_async(item: dict) -> None:
    """Async processor."""
    print(f"[Async Processor] Processing: {item}")
    await asyncio.sleep(0.1)


# Usage
async def main():
    pc = AsyncProducerConsumer(max_size=5)
    
    await asyncio.gather(
        pc.producer(item_generator_async(), 10),
        pc.consumer(process_item_async, 10)
    )
    
    print(f"Async Stats: {pc._stats}")


# asyncio.run(main())
```

### Thread-Safety Analysis

**Thread-safe by design**: `queue.Queue` uses internal locks (RLock for bounded, Lock for unbounded). All operations (`put`, `get`, `qsize`) are atomic.

```python
# Safe: internal queue lock protects against concurrent access
queue = Queue()
queue.put(item)  # Thread-safe
item = queue.get()  # Thread-safe
size = queue.qsize()  # Safe but may change immediately after
```

**Gotcha**: `qsize()` is *not* reliable as a guard condition:
```python
# WRONG - race condition!
if queue.qsize() < 5:
    queue.put(item)  # Another thread might have filled it
```

### When to Use, When NOT to Use

**Use when**:
- Decoupling producers from consumers (different rates)
- Bounded memory is critical (limited queue size)
- Pipeline stages (serial pipeline of producers/consumers)
- Rate limiting or backpressure is needed

**Don't use when**:
- You need request-response semantics (use futures/promises instead)
- One-shot data transfer (use blocking with timeout instead)
- Complex branching logic (use actor model)

### Performance Implications

**Throughput**: Limited by the slowest stage and serialization overhead. With threading, GIL contention reduces throughput.

**Latency**: Each item experiences queue enqueue + dequeue overhead (~1-10 µs with threading).

**Memory**: Bounded queue prevents runaway memory growth; unbounded queues can exhaust RAM.

**Scalability**: Thread pool + queue is *limited* by thread count. For 1000+ producers, multiprocessing or async is better.

### GIL Implications

**Threading**: GIL prevents true parallelism on CPU-bound work. Queue overhead is minimal (~1-5% CPU). Good for I/O-bound producers/consumers.

**Multiprocessing**: No GIL. Use `multiprocessing.Queue` for CPU-bound work, but IPC overhead is high (~100x slower than threading).

```python
# CPU-bound: use multiprocessing
from multiprocessing import Queue, Process

# I/O-bound: use threading
from queue import Queue
import threading

# Async I/O: use asyncio.Queue (single-threaded, no GIL)
import asyncio
```

### Production Use Cases

- **Apache Kafka consumers**: Producer writes to topic, consumers read asynchronously.
- **Celery worker pools**: Task producers (web) send to queue, workers consume.
- **FastAPI background tasks**: Request queues task, worker processes asynchronously.
- **Data pipelines**: ETL with bounded buffers (prevent memory overflow).

### ELI10 / Interview Tips

**ELI10**: "Imagine an assembly line. Workers make parts (producers) and put them on a conveyor belt. Other workers take parts off the belt and assemble them (consumers). The belt has limited space so no one gets stuck waiting too long."

**Interview tip**: "Producer-Consumer solves the *rate decoupling* problem. Use it when one stage is faster than another. It's the foundation of pipelines, task queues, and streaming systems."

---

## 2. Thread Pool Pattern

### The Concurrency Problem

Spawning a new thread for each task is expensive (~1-10 MB memory per thread, ~100 µs creation time). Without a thread pool, you either:
- Create unbounded threads → memory explosion
- Serialize tasks → poor throughput
- Busy-wait for threads → CPU waste

### Real-World Analogy

A coffee shop has a fixed number of baristas (worker threads). Customers (tasks) arrive and queue up. The manager (thread pool) assigns tasks to available baristas. This prevents hiring a new barista for every customer (wasteful) or making customers wait for one barista (slow).

### Timeline Diagram

```
Main Thread              Thread Pool         Worker 1  Worker 2  Worker 3
|                        |                   |         |         |
+-- submit(task_1) ----> |[task_1]           |         |         |
|                        +-- assign -------> |task_1   |         |
+-- submit(task_2) ----> |[task_1, task_2]   |         +-------> |task_2
|                        +-- assign --------->         |         |
+-- submit(task_3) ----> |[task_1, task_2, task_3]    |         |
|                        |                   |         | (blocked |
+-- wait() --------> ?   | (waiting)         |         |  on I/O) |
                        |                   |         |         |
                        | <-- task_1 done    |         |         |
                        +-- assign --------> |task_3   |         |
                        |                   |         | <----    |
                        | <-- task_2 done    |         |         |
                        +-- wait_done ---+   |         |         |
                                       | <-- task_3 done
                      result = [r1, r2, r3]
```

### Implementation: ThreadPoolExecutor

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed, wait
from typing import Callable, Any, List, TypeVar
import threading
import time

T = TypeVar('T')
R = TypeVar('R')

class ThreadPoolDemo:
    """Demonstrates ThreadPoolExecutor patterns."""
    
    @staticmethod
    def cpu_bound_task(n: int) -> int:
        """Simulate CPU-bound work (iteration)."""
        result = 0
        for i in range(n * 1_000_000):
            result += i % 2
        return result
    
    @staticmethod
    def io_bound_task(task_id: int, delay: float) -> dict:
        """Simulate I/O-bound work (network, disk)."""
        print(f"[Task {task_id}] Starting (worker: {threading.current_thread().name})")
        time.sleep(delay)  # Simulate network call
        return {'task_id': task_id, 'result': f'data_{task_id}'}
    
    @staticmethod
    def demo_map() -> None:
        """Using map() for batch processing."""
        print("\n=== ThreadPoolExecutor.map() ===")
        with ThreadPoolExecutor(max_workers=3) as executor:
            tasks = [100, 150, 120]
            results = list(executor.map(ThreadPoolDemo.cpu_bound_task, tasks))
            print(f"Results: {results}")
    
    @staticmethod
    def demo_submit() -> None:
        """Using submit() for individual task handling."""
        print("\n=== ThreadPoolExecutor.submit() ===")
        with ThreadPoolExecutor(max_workers=3) as executor:
            futures = [
                executor.submit(ThreadPoolDemo.io_bound_task, i, 0.5)
                for i in range(5)
            ]
            
            # Option 1: as_completed() - get results as they finish
            for future in as_completed(futures):
                result = future.result()
                print(f"Result: {result}")
    
    @staticmethod
    def demo_wait() -> None:
        """Using wait() to wait for specific conditions."""
        print("\n=== wait(FIRST_COMPLETED) ===")
        with ThreadPoolExecutor(max_workers=3) as executor:
            futures = [
                executor.submit(ThreadPoolDemo.io_bound_task, i, 0.1 * (i + 1))
                for i in range(5)
            ]
            
            # Wait for first task to complete
            done, not_done = wait(futures, return_when='FIRST_COMPLETED')
            print(f"First completed: {[f.result() for f in done]}")
            print(f"Remaining: {len(not_done)} tasks")
    
    @staticmethod
    def demo_exception_handling() -> None:
        """Exception handling in thread pool."""
        print("\n=== Exception Handling ===")
        
        def failing_task(n: int) -> int:
            if n == 3:
                raise ValueError(f"Task {n} failed!")
            return n * 2
        
        with ThreadPoolExecutor(max_workers=2) as executor:
            futures = [executor.submit(failing_task, i) for i in range(5)]
            
            for i, future in enumerate(futures):
                try:
                    result = future.result(timeout=1.0)
                    print(f"Task {i}: {result}")
                except Exception as e:
                    print(f"Task {i}: ERROR - {e}")


# Usage
if __name__ == "__main__":
    ThreadPoolDemo.demo_map()
    ThreadPoolDemo.demo_submit()
    ThreadPoolDemo.demo_wait()
    ThreadPoolDemo.demo_exception_handling()
```

### Implementation: ProcessPoolExecutor (for CPU-bound)

```python
from concurrent.futures import ProcessPoolExecutor
import time
from typing import List

class ProcessPoolDemo:
    """CPU-bound work needs ProcessPoolExecutor to bypass GIL."""
    
    @staticmethod
    def cpu_intensive(n: int) -> int:
        """True CPU-bound: compute primes up to n."""
        count = 0
        for i in range(2, n):
            is_prime = True
            for j in range(2, int(i ** 0.5) + 1):
                if i % j == 0:
                    is_prime = False
                    break
            if is_prime:
                count += 1
        return count
    
    @staticmethod
    def compare_threading_vs_processing():
        """Compare ThreadPoolExecutor vs ProcessPoolExecutor for CPU work."""
        tasks = [10_000, 10_000, 10_000, 10_000]
        
        print("=== ThreadPoolExecutor (I/O-bound OK, CPU-bound BAD) ===")
        start = time.time()
        with ThreadPoolExecutor(max_workers=4) as executor:
            results = list(executor.map(ProcessPoolDemo.cpu_intensive, tasks))
        print(f"Time: {time.time() - start:.2f}s | Results: {results}")
        
        print("\n=== ProcessPoolExecutor (CPU-bound GOOD) ===")
        start = time.time()
        with ProcessPoolExecutor(max_workers=4) as executor:
            results = list(executor.map(ProcessPoolDemo.cpu_intensive, tasks))
        print(f"Time: {time.time() - start:.2f}s | Results: {results}")


# ProcessPoolDemo.compare_threading_vs_processing()
```

### Thread-Safety Analysis

**ThreadPoolExecutor**: Thread-safe. Returns `Future` objects that are thread-safe (use internal locks).

```python
# Safe: Future.result() uses internal lock
future = executor.submit(task)
result = future.result()  # Thread-safe

# Safe: as_completed is thread-safe
for future in as_completed(futures):
    result = future.result()  # Thread-safe
```

**Gotcha**: Submission is ordered, but completion is not:
```python
# Futures complete in ANY order, not submission order
futures = [executor.submit(task, i) for i in range(5)]
# Future 3 may complete before Future 1
```

### When to Use, When NOT to Use

**ThreadPoolExecutor - I/O-bound**:
- Network requests (HTTP, database)
- File I/O
- Parallelizing blocking operations
- Bounded # of threads (prevent thread explosion)

**ProcessPoolExecutor - CPU-bound**:
- Compute-heavy tasks (no GIL contention)
- Data processing, ML batch inference
- Large # of CPU-intensive jobs

**Don't use thread/process pools when**:
- You need truly concurrent I/O (use asyncio instead)
- Task count >> CPU cores (too much overhead; use async)
- Tasks are CPU-bound and # of tasks >> cores

### Performance Implications

**Throughput (10 I/O-bound tasks, 0.1s each)**:
- Sequential: 1.0s
- ThreadPool(2): 0.5s
- ThreadPool(10): 0.1s

**Memory**: ThreadPool(N) uses ~1-10 MB per thread. ProcessPool(N) uses ~30-50 MB per process.

**Context switch overhead**: ThreadPool suffers from GIL + context switching. ProcessPool has IPC overhead.

### GIL Implications

**Threading (I/O-bound)**: GIL released during I/O (sleep, network, disk). True parallelism.

```python
# GIL RELEASED during I/O - ThreadPoolExecutor is great
def io_task():
    requests.get(url)  # GIL released here
```

**Threading (CPU-bound)**: GIL NOT released. No parallelism, just time-slicing overhead.

```python
# GIL NOT RELEASED - ThreadPoolExecutor is BAD
def cpu_task():
    sum(range(1_000_000))  # GIL held, threads fight for it
```

**Processing (any)**: No GIL (separate processes). True parallelism.

```python
# Always good (but slower IPC)
with ProcessPoolExecutor(max_workers=4) as executor:
    results = executor.map(cpu_task, tasks)
```

### Production Use Cases

- **Web server thread pool**: Nginx, Gunicorn (ThreadPool for request handling)
- **Database connection pools**: SQLAlchemy (reuse threads for DB connections)
- **Batch ETL**: DataFlow (ThreadPool + work stealing)
- **Map-Reduce**: Spark executors (ProcessPool)

### ELI10 / Interview Tips

**ELI10**: "Instead of hiring a new worker for each task, hire a fixed number of workers who reuse their time. This is cheaper than constantly hiring/firing and faster than one worker doing everything."

**Interview tip**: "ThreadPoolExecutor for I/O, ProcessPoolExecutor for CPU. If you use ThreadPool for CPU-bound work, you're fighting the GIL and making things slower. Always profile."

---

## 3. Read-Write Lock Pattern

### The Concurrency Problem

Naive lock: only one reader or writer at a time. But reads don't conflict with each other! Read-Write Lock allows concurrent reads but exclusive writes.

**Problem without it**:
- Cache with 99% reads, 1% writes: massive contention, readers block each other
- Database with read replicas: readers don't need to wait for each other
- Configuration objects: many readers, rare updates

### Real-World Analogy

A library reading room. Multiple people can read books simultaneously (readers). But only one librarian can shelve books (writer). When shelving, no one can read (exclusive access). When reading, the librarian must wait (readers have priority).

### Timeline Diagram

```
Reader 1       Reader 2       Writer 1       Read-Write Lock
|              |              |              |
+-- read() --->| acquire      |              | state: (readers=0, writers=0)
|              | read() ---->  |              |
|              |  read()       |              | state: (readers=2, writers=0)
|              |               +-- write() -> | BLOCKED (readers hold lock)
|              |               |              |
| <-- done     | <-- done      |              | state: (readers=0, writers=0)
|              |               +-- acquire!! | state: (readers=0, writers=1)
|              |               |              |
|              |               | write data   |
|              |               |              |
|              |               | <-- done     | state: (readers=0, writers=0)
+-- read() --->|               | acquire     | state: (readers=1, writers=0)
```

### Implementation: Custom Read-Write Lock (Threading)

```python
import threading
from typing import Callable, TypeVar, Generic, ContextManager
from contextlib import contextmanager

T = TypeVar('T')

class ReadWriteLock:
    """Fair read-write lock implementation using threading primitives."""
    
    def __init__(self, fair: bool = True):
        self.readers = 0
        self.writers = 0
        self.read_ready = threading.Condition(threading.RLock())
        self.fair = fair  # If True, writers have priority (reduce starvation)
        self.writer_waiting = False
    
    def acquire_read(self) -> None:
        """Acquire read lock (can block if writers waiting)."""
        self.read_ready.acquire()
        try:
            # If fair mode and writer waiting, release and wait
            while self.writers > 0 or (self.fair and self.writer_waiting):
                self.read_ready.wait()
            self.readers += 1
        finally:
            self.read_ready.release()
    
    def release_read(self) -> None:
        """Release read lock."""
        self.read_ready.acquire()
        try:
            self.readers -= 1
            if self.readers == 0:
                self.read_ready.notify_all()  # Wake up waiting writers
        finally:
            self.read_ready.release()
    
    def acquire_write(self) -> None:
        """Acquire write lock (exclusive)."""
        self.read_ready.acquire()
        try:
            self.writer_waiting = True
            while self.readers > 0 or self.writers > 0:
                self.read_ready.wait()
            self.writer_waiting = False
            self.writers += 1
        finally:
            self.read_ready.release()
    
    def release_write(self) -> None:
        """Release write lock."""
        self.read_ready.acquire()
        try:
            self.writers -= 1
            self.read_ready.notify_all()  # Wake up readers and other writers
        finally:
            self.read_ready.release()
    
    @contextmanager
    def read_lock(self) -> ContextManager:
        """Context manager for read lock."""
        self.acquire_read()
        try:
            yield
        finally:
            self.release_read()
    
    @contextmanager
    def write_lock(self) -> ContextManager:
        """Context manager for write lock."""
        self.acquire_write()
        try:
            yield
        finally:
            self.release_write()


class CacheWithReadWriteLock:
    """Thread-safe cache using read-write lock."""
    
    def __init__(self):
        self.lock = ReadWriteLock(fair=True)
        self._cache: dict = {}
    
    def get(self, key: str) -> T | None:
        """Read operation (non-blocking for other readers)."""
        with self.lock.read_lock():
            return self._cache.get(key)
    
    def set(self, key: str, value: T) -> None:
        """Write operation (exclusive access)."""
        with self.lock.write_lock():
            self._cache[key] = value
    
    def invalidate(self) -> None:
        """Invalidate entire cache."""
        with self.lock.write_lock():
            self._cache.clear()


# Usage and benchmark
if __name__ == "__main__":
    import time
    import random
    
    cache = CacheWithReadWriteLock()
    
    def reader_task(reader_id: int, iterations: int):
        """Many read operations."""
        for _ in range(iterations):
            cache.get(f"key_{random.randint(0, 10)}")
            time.sleep(0.001)  # Simulate work
    
    def writer_task(writer_id: int, iterations: int):
        """Few write operations."""
        for i in range(iterations):
            cache.set(f"key_{i % 10}", f"value_{writer_id}_{i}")
            time.sleep(0.01)  # Simulate work
    
    # Populate cache
    for i in range(10):
        cache.set(f"key_{i}", f"initial_{i}")
    
    # Spawn 10 readers, 2 writers
    threads = []
    start = time.time()
    
    for i in range(10):
        t = threading.Thread(target=reader_task, args=(i, 50))
        threads.append(t)
        t.start()
    
    for i in range(2):
        t = threading.Thread(target=writer_task, args=(i, 5))
        threads.append(t)
        t.start()
    
    for t in threads:
        t.join()
    
    elapsed = time.time() - start
    print(f"Completed with RWLock in {elapsed:.2f}s")
    print(f"Final cache: {len(cache._cache)} items")
```

### Implementation: Unfair vs Fair Read-Write Lock

```python
class UnfairReadWriteLock(ReadWriteLock):
    """Unfair lock: readers can starve writers."""
    
    def __init__(self):
        super().__init__(fair=False)


class FairReadWriteLock(ReadWriteLock):
    """Fair lock: writers have priority to prevent starvation."""
    
    def __init__(self):
        super().__init__(fair=True)


# Starvation demo
def starvation_demo():
    """Demonstrate unfair lock behavior."""
    
    def reader_heavy(lock: ReadWriteLock, iterations: int):
        for _ in range(iterations):
            with lock.read_lock():
                time.sleep(0.1)  # Long read
    
    def writer_struggling(lock: ReadWriteLock):
        for i in range(5):
            start = time.time()
            with lock.write_lock():
                print(f"Writer acquired lock after {time.time() - start:.2f}s")
                time.sleep(0.01)
    
    # Test unfair lock
    unfair = UnfairReadWriteLock()
    print("=== Unfair Lock (readers starving writer) ===")
    t1 = threading.Thread(target=reader_heavy, args=(unfair, 3))
    t2 = threading.Thread(target=writer_struggling, args=(unfair,))
    t1.start()
    time.sleep(0.1)  # Let readers start first
    t2.start()
    t1.join()
    t2.join()
    
    # Test fair lock
    fair = FairReadWriteLock()
    print("\n=== Fair Lock (writer gets priority) ===")
    t1 = threading.Thread(target=reader_heavy, args=(fair, 3))
    t2 = threading.Thread(target=writer_struggling, args=(fair,))
    t1.start()
    time.sleep(0.1)
    t2.start()
    t1.join()
    t2.join()
```

### Thread-Safety Analysis

**Protected data**: `self.readers`, `self.writers`, `self._cache` all protected by lock.

**Atomic operations**: Lock acquisition/release prevents interleaving.

```python
# Thread-safe:
with lock.read_lock():
    value = self._cache.get(key)  # Readers don't conflict
    return value

# Thread-safe:
with lock.write_lock():
    self._cache[key] = value  # Exclusive write
```

**Gotcha**: Wrong lock scope:
```python
# WRONG - lock released before use!
with lock.read_lock():
    ref = self._cache.get(key)
# ref might become stale here
```

### When to Use, When NOT to Use

**Use when**:
- Reads >> writes (cache, config, inmemory DB)
- Read contention is a bottleneck
- Fair scheduling matters (prevent writer starvation)

**Don't use when**:
- Equal read/write ratio (normal lock is simpler)
- Few concurrent accessors (contention is minimal)
- Writes must be fast (RWLock add overhead)

### Performance Implications

**With 99% reads, 1% writes**:
- Regular Lock: readers block each other. ~90% time spent waiting.
- RWLock: readers run concurrently. ~2% time spent waiting.

**Cost**: RWLock acquisition ~1.5-2x slower than simple lock (more state to check).

### GIL Implications

**Threading**: All readers hold GIL during read. But if reads are I/O-bound (GIL released), true parallelism.

```python
# GIL released during I/O - good parallelism
with lock.read_lock():
    requests.get(url)  # GIL released, other readers proceed
```

**CPU-bound**: No benefit; readers still fight GIL.

```python
# GIL NOT released - RWLock doesn't help
with lock.read_lock():
    sum(range(1_000_000))  # GIL held
```

### Production Use Cases

- **Spring RwLock, Java ReadWriteLock**: Standard pattern in enterprise apps
- **PostgreSQL buffer pool**: Read-mostly workload
- **Redis MULTI commands**: Reads don't block each other
- **In-process metrics/config servers**: Rarely updated, frequently read

### ELI10 / Interview Tips

**ELI10**: "Multiple people can read a book at the same time, but only one person can write on it. When someone wants to write, readers must finish (or wait). This is the read-write lock."

**Interview tip**: "Use RWLock when reads vastly outnumber writes (>90%). If you have balanced read/write, a simple lock is clearer and not significantly slower."

---

## 4. Future/Promise Pattern

### The Concurrency Problem

When submitting async work, how do you handle the result? You need:
- **Placeholder for future result** (not ready yet)
- **Blocking until result is ready** (with timeout)
- **Chaining operations** (do something when result arrives)
- **Error handling** (what if task fails?)

Without this, you're polling, busy-waiting, or using callbacks that nest deeply (callback hell).

### Real-World Analogy

You order a pizza (submit task). You get a receipt (future object). You can:
- Ask "Is it ready?" repeatedly (polling)
- Go do something else and wait for a call (callback)
- Wait at the counter, but give up after 30 min (result with timeout)
- Ask for multiple items and combine them ("gather" in asyncio)

### Timeline Diagram

```
Main Thread         Executor         Future
|                   |                |
+-- submit(task) -> | task running   | state: PENDING
|                   |                |
+-- future.result() | (still running)| (blocks here)
|                   |                |
|                   | task done!     | state: DONE
| <-- return result |                | result = outcome
|                   |                |

With timeout:
+-- future.result(timeout=5) | task running for 6s | TIMEOUT EXCEPTION
|                            |
```

### Implementation: concurrent.futures.Future

```python
from concurrent.futures import Future, ThreadPoolExecutor, as_completed
from typing import Callable, TypeVar, List
import threading
import time

R = TypeVar('R')

class FutureDemo:
    """Demonstrates Future and Promise patterns."""
    
    @staticmethod
    def slow_task(task_id: int, delay: float) -> dict:
        """Simulate long-running task."""
        print(f"[Task {task_id}] Starting...")
        time.sleep(delay)
        if task_id == 5:  # Simulate failure
            raise ValueError(f"Task {task_id} intentionally failed!")
        result = {'task_id': task_id, 'data': f'result_{task_id}'}
        print(f"[Task {task_id}] Done: {result}")
        return result
    
    @staticmethod
    def demo_blocking_future() -> None:
        """Blocking wait for result."""
        print("\n=== Blocking Future.result() ===")
        with ThreadPoolExecutor(max_workers=2) as executor:
            future = executor.submit(FutureDemo.slow_task, 1, 0.5)
            
            # Block until result is ready
            result = future.result()  # Waits 0.5s
            print(f"Got result: {result}")
            
            # Check if done
            print(f"Future done: {future.done()}")
    
    @staticmethod
    def demo_future_with_timeout() -> None:
        """Future with timeout."""
        print("\n=== Future.result(timeout) ===")
        with ThreadPoolExecutor(max_workers=1) as executor:
            future = executor.submit(FutureDemo.slow_task, 2, 2.0)
            
            try:
                result = future.result(timeout=1.0)  # Wait max 1s
                print(f"Got result: {result}")
            except TimeoutError:
                print("Timeout! Task took too long.")
                future.cancel()  # Try to cancel
    
    @staticmethod
    def demo_exception_in_future() -> None:
        """Exception handling."""
        print("\n=== Exception Handling ===")
        with ThreadPoolExecutor(max_workers=2) as executor:
            future = executor.submit(FutureDemo.slow_task, 5, 0.1)
            
            try:
                result = future.result()
            except ValueError as e:
                print(f"Caught exception: {e}")
            except Exception as e:
                print(f"Unexpected error: {e}")
    
    @staticmethod
    def demo_future_chaining() -> None:
        """Chain operations with add_done_callback."""
        print("\n=== Future Callback Chaining ===")
        
        def on_complete(future: Future) -> None:
            """Callback when future completes."""
            try:
                result = future.result()
                print(f"Callback: Task completed with: {result}")
            except Exception as e:
                print(f"Callback: Task failed with: {e}")
        
        with ThreadPoolExecutor(max_workers=1) as executor:
            future = executor.submit(FutureDemo.slow_task, 3, 0.3)
            future.add_done_callback(on_complete)
            
            print("Main thread continues while task runs...")
            time.sleep(1.0)  # Let callback run
    
    @staticmethod
    def demo_multiple_futures() -> None:
        """Collect results from multiple futures."""
        print("\n=== Multiple Futures ===")
        with ThreadPoolExecutor(max_workers=3) as executor:
            # Submit multiple tasks
            futures = [
                executor.submit(FutureDemo.slow_task, i, 0.1 * (i + 1))
                for i in range(4)
            ]
            
            # Collect results as they complete
            results = []
            for future in as_completed(futures):
                try:
                    result = future.result()
                    results.append(result)
                except Exception as e:
                    results.append(f"Error: {e}")
            
            print(f"All results: {results}")
```

### Implementation: asyncio.Future and Coroutines

```python
import asyncio
from typing import Coroutine, Callable, Any

class AsyncFutureDemo:
    """Demonstrates asyncio.Future and async/await."""
    
    @staticmethod
    async def slow_async_task(task_id: int, delay: float) -> dict:
        """Async version of slow task."""
        print(f"[Async Task {task_id}] Starting...")
        await asyncio.sleep(delay)
        result = {'task_id': task_id, 'data': f'result_{task_id}'}
        print(f"[Async Task {task_id}] Done: {result}")
        return result
    
    @staticmethod
    async def demo_await() -> None:
        """Simple await (like blocking future.result())."""
        print("\n=== Await Coroutine ===")
        result = await AsyncFutureDemo.slow_async_task(1, 0.5)
        print(f"Got result: {result}")
    
    @staticmethod
    async def demo_gather() -> None:
        """Run multiple coroutines concurrently (futures gathered)."""
        print("\n=== asyncio.gather() ===")
        results = await asyncio.gather(
            AsyncFutureDemo.slow_async_task(1, 0.3),
            AsyncFutureDemo.slow_async_task(2, 0.2),
            AsyncFutureDemo.slow_async_task(3, 0.4),
        )
        print(f"All results: {results}")
        print("Total time: ~0.4s (concurrent), not 0.9s (sequential)")
    
    @staticmethod
    async def demo_gather_with_exception() -> None:
        """gather() with exception handling."""
        print("\n=== gather() with Exceptions ===")
        
        async def failing_task():
            await asyncio.sleep(0.1)
            raise ValueError("Task failed!")
        
        try:
            results = await asyncio.gather(
                AsyncFutureDemo.slow_async_task(1, 0.2),
                failing_task(),
                AsyncFutureDemo.slow_async_task(2, 0.2),
                return_exceptions=False  # Stop on first exception
            )
        except ValueError as e:
            print(f"Caught: {e}")
        
        # With return_exceptions=True, gather returns list with exceptions
        results = await asyncio.gather(
            AsyncFutureDemo.slow_async_task(1, 0.2),
            failing_task(),
            AsyncFutureDemo.slow_async_task(2, 0.2),
            return_exceptions=True
        )
        print(f"Results (with exceptions): {results}")
    
    @staticmethod
    async def demo_ensure_future() -> None:
        """Schedule coroutine to run (returns Future)."""
        print("\n=== asyncio.ensure_future() ===")
        
        # Schedule task to run, get future immediately
        task = asyncio.ensure_future(AsyncFutureDemo.slow_async_task(1, 0.3))
        print(f"Task created: {task}")
        
        # Do other work while task runs
        await asyncio.sleep(0.1)
        print("Main task doing other work...")
        
        # Wait for result
        result = await task
        print(f"Task result: {result}")
    
    @staticmethod
    async def demo_timeout() -> None:
        """Timeout with asyncio.wait_for."""
        print("\n=== asyncio.wait_for(timeout) ===")
        try:
            result = await asyncio.wait_for(
                AsyncFutureDemo.slow_async_task(1, 2.0),
                timeout=1.0
            )
        except asyncio.TimeoutError:
            print("Timeout! Task exceeded 1.0s")
    
    @staticmethod
    async def run_all_demos():
        """Run all async demos."""
        await AsyncFutureDemo.demo_await()
        await AsyncFutureDemo.demo_gather()
        await AsyncFutureDemo.demo_gather_with_exception()
        await AsyncFutureDemo.demo_ensure_future()
        await AsyncFutureDemo.demo_timeout()


# asyncio.run(AsyncFutureDemo.run_all_demos())
```

### Thread-Safety Analysis

**concurrent.futures.Future**: Thread-safe. Uses internal lock for state transitions.

```python
# Safe: internal lock
future = executor.submit(task)
result = future.result()  # Thread-safe
future.done()  # Thread-safe
```

**asyncio.Future**: Single-threaded (runs in event loop). No internal locks needed.

```python
# Single-threaded, no locks
future = asyncio.sleep(1)
result = await future  # Safe in event loop
```

**Gotcha**: Mixing threads and asyncio futures:
```python
# WRONG - asyncio future + threading = disaster
executor = ThreadPoolExecutor()
future = executor.submit(async_func)  # Can't do this!

# RIGHT - use asyncio.to_thread in Python 3.9+
result = await asyncio.to_thread(blocking_func)
```

### When to Use, When NOT to Use

**Use Futures when**:
- Submitting one-off async tasks
- Need timeout support
- Want to chain operations with callbacks
- Using concurrent.futures.Executor

**Use async/await when**:
- Writing async-first code
- Many concurrent I/O operations (1000+)
- Cooperative multitasking is acceptable
- Using asyncio, trio, aiohttp

**Don't use callbacks when**:
- You have > 3 levels of nesting (use async/await)
- Error handling gets complex (use async/await with try-except)

### Performance Implications

**Throughput**: Futures + Executors can handle 100s of concurrent tasks. Asyncio can handle 10,000+.

**Latency**: Future creation ~1 µs. Callback overhead ~5-10 µs. Await is ~1 µs.

**Memory**: Each Future ~1-5 KB. Asyncio task ~5-10 KB. Threads ~1-10 MB.

### GIL Implications

**concurrent.futures.Future + ThreadPoolExecutor**: Subject to GIL. Good for I/O, bad for CPU.

**asyncio.Future + async/await**: Single-threaded, no GIL issues. Best for I/O.

```python
# I/O-bound - asyncio is fastest
async def fetch_data():
    result = await aiohttp.get(url)  # No GIL contention

# CPU-bound - ProcessPoolExecutor is best
with ProcessPoolExecutor() as executor:
    future = executor.submit(cpu_task)
    result = future.result()
```

### Production Use Cases

- **AWS Lambda**: async/await for concurrent HTTP requests
- **FastAPI**: asyncio.gather() for parallel database queries
- **Celery**: futures for task result tracking
- **Scrapy**: concurrent futures for web scraping
- **Kubernetes**: futures for health check aggregation

### ELI10 / Interview Tips

**ELI10**: "You order food and get a ticket (future). You can ask 'Is it ready?' whenever, or give up after 10 minutes (timeout). The ticket tells you when it's ready, or if something went wrong."

**Interview tip**: "Futures are for one-off async tasks; async/await is for designing systems with many concurrent operations. If you're using `.result()` in a loop, switch to async/await."

---

## 5. Reactor Pattern

### The Concurrency Problem

Multiplexed I/O: You want to handle 10,000 concurrent sockets with just 1-2 threads, not 10,000 threads. How?

Without reactor pattern: Thread per connection = massive memory + context switch overhead.

**Symptoms**:
- C10K problem: can't handle 10,000 concurrent connections
- Thread explosion: memory exhaustion
- Context switch thrashing: CPU busy doing nothing

### Real-World Analogy

A restaurant host with a clipboard instead of hiring one waiter per customer:
1. Host sits at entrance with list of all waiting customers
2. When a customer is ready (seated at table), host calls their name
3. No customer is waiting in line; all are seated (event-driven)
4. Host is never idle (multiplexed)

### Timeline Diagram

```
Reactor (Event Loop)           Registered I/O Events

|                              |
+-- select/epoll/kqueue        | [socket_1, socket_2, socket_3, ...]
|   (wait for events)          |
|                              |
| event: socket_1 readable     | <-- Data arrived on socket_1
+-- call handler_1()           |
|   (read & process)           |
|                              |
| event: socket_2 writable     | <-- Can write to socket_2
+-- call handler_2()           |
|   (write response)           |
|                              |
+-- select/epoll/kqueue        | (back to waiting)
|   (wait for events)          |
|                              |

Main thread: handles ALL I/O (no context switching between threads)
```

### Implementation: selectors Module (Low-Level Reactor)

```python
import selectors
import socket
from typing import Callable, Dict
import time

class SimpleReactor:
    """Bare-bones reactor using selectors (like epoll)."""
    
    def __init__(self):
        self.sel = selectors.DefaultSelector()  # epoll on Linux, kqueue on macOS
        self.handlers: Dict[int, Callable] = {}
    
    def register(self, sock: socket.socket, events: int, handler: Callable):
        """Register socket and its event handler."""
        key = self.sel.register(sock, events)
        self.handlers[key.fd] = handler
    
    def unregister(self, sock: socket.socket):
        """Unregister socket."""
        self.sel.unregister(sock)
    
    def run(self):
        """Main event loop."""
        print("[Reactor] Starting...")
        try:
            while True:
                # Wait for events (blocks until something is ready)
                events = self.sel.select(timeout=1.0)
                
                if not events:
                    print("[Reactor] Timeout, no events...")
                    continue
                
                # Process all ready events
                for key, mask in events:
                    handler = self.handlers.get(key.fd)
                    if handler:
                        handler(key.fileobj, mask)
        except KeyboardInterrupt:
            print("[Reactor] Stopping...")
        finally:
            self.sel.close()


class TCPReactorServer:
    """Concurrent TCP server using reactor pattern."""
    
    def __init__(self, host: str = 'localhost', port: int = 8888):
        self.host = host
        self.port = port
        self.reactor = SimpleReactor()
        self.clients: Dict[socket.socket, bytes] = {}
    
    def accept_client(self, sock: socket.socket, mask: int):
        """Accept new connection."""
        client_sock, (client_host, client_port) = sock.accept()
        client_sock.setblocking(False)
        self.clients[client_sock] = b''
        
        # Register for reading
        self.reactor.register(client_sock, selectors.EVENT_READ, self.read_request)
        print(f"[Server] New client: {client_host}:{client_port}")
    
    def read_request(self, client_sock: socket.socket, mask: int):
        """Read HTTP request."""
        try:
            data = client_sock.recv(1024)
            if data:
                self.clients[client_sock] += data
                
                # Check if we have complete request (ends with \r\n\r\n)
                if b'\r\n\r\n' in self.clients[client_sock]:
                    self.process_request(client_sock)
                    # Re-register for writing
                    self.reactor.register(client_sock, selectors.EVENT_WRITE, self.write_response)
            else:
                # Client closed connection
                self.close_client(client_sock)
        except Exception as e:
            print(f"[Server] Read error: {e}")
            self.close_client(client_sock)
    
    def process_request(self, client_sock: socket.socket):
        """Parse and store request."""
        request = self.clients[client_sock].decode()
        print(f"[Server] Request: {request.split(chr(10))[0]}")
    
    def write_response(self, client_sock: socket.socket, mask: int):
        """Send HTTP response."""
        try:
            response = (
                "HTTP/1.1 200 OK\r\n"
                "Content-Type: text/plain\r\n"
                "Content-Length: 5\r\n"
                "\r\n"
                "Hello"
            ).encode()
            client_sock.sendall(response)
            self.close_client(client_sock)
        except Exception as e:
            print(f"[Server] Write error: {e}")
            self.close_client(client_sock)
    
    def close_client(self, client_sock: socket.socket):
        """Close client connection."""
        self.reactor.unregister(client_sock)
        client_sock.close()
        del self.clients[client_sock]
        print("[Server] Client closed")
    
    def start(self):
        """Start reactor server."""
        server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        server_sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        server_sock.bind((self.host, self.port))
        server_sock.listen()
        server_sock.setblocking(False)
        
        print(f"[Server] Listening on {self.host}:{self.port}")
        
        # Register server socket for accepting connections
        self.reactor.register(
            server_sock,
            selectors.EVENT_READ,
            self.accept_client
        )
        
        # Run reactor
        self.reactor.run()


# Usage:
# server = TCPReactorServer()
# server.start()
#
# Client test: curl http://localhost:8888/
```

### Implementation: asyncio (High-Level Reactor)

```python
import asyncio
from typing import Callable, Coroutine, Any

class AsyncReactorServer:
    """Concurrent server using asyncio (reactor under the hood)."""
    
    def __init__(self, host: str = 'localhost', port: int = 8889):
        self.host = host
        self.port = port
        self.clients = []
    
    async def handle_client(self, reader: asyncio.StreamReader, 
                           writer: asyncio.StreamWriter):
        """Handle single client connection."""
        addr = writer.get_extra_info('peername')
        print(f"[AsyncServer] Client connected: {addr}")
        self.clients.append(writer)
        
        try:
            while True:
                # Read up to 1024 bytes (blocks until data ready)
                data = await reader.read(1024)
                if not data:
                    break
                
                # Echo server
                print(f"[AsyncServer] Received from {addr}: {data.decode()[:50]}")
                writer.write(b"HTTP/1.1 200 OK\r\nContent-Length: 5\r\n\r\nHello")
                await writer.drain()  # Wait until buffer flushed
        except Exception as e:
            print(f"[AsyncServer] Error: {e}")
        finally:
            self.clients.remove(writer)
            writer.close()
            await writer.wait_closed()
            print(f"[AsyncServer] Client disconnected: {addr}")
    
    async def start(self):
        """Start async server."""
        server = await asyncio.start_server(
            self.handle_client,
            self.host,
            self.port
        )
        
        print(f"[AsyncServer] Listening on {self.host}:{self.port}")
        
        async with server:
            await server.serve_forever()


# Usage:
# asyncio.run(AsyncReactorServer().start())
```

### Thread-Safety Analysis

**Single-threaded reactor**: No thread-safety needed. All I/O handled in event loop thread.

```python
# Safe: all operations in reactor thread
selector.select()  # Blocks until event
handler()  # Called in reactor thread
```

**Multi-threaded with reactor**: Must use thread-safe queue to send events to reactor.

```python
# Need queue to communicate with reactor
queue = queue.Queue()

def thread_worker():
    # Can't directly call reactor methods
    queue.put(('read', sock))  # Send event to reactor

# Reactor thread reads from queue
events = queue.get()
self.reactor.handle(events)
```

### When to Use, When NOT to Use

**Use reactor when**:
- 1000s of concurrent connections
- API servers (many clients, short requests)
- Real-time applications (gaming, chat)
- Low latency matters (single thread = no context switch)

**Don't use reactor when**:
- CPU-bound work (will block entire reactor)
- Blocking I/O calls in handlers (defeats purpose)
- Only 10-20 concurrent connections (overkill)

### Performance Implications

**Concurrency**: 1 thread can handle 10,000+ concurrent connections (with epoll).

**Throughput**: Limited by I/O bandwidth, not CPU context switches.

**Latency**: Single-threaded + event-driven = minimal scheduling latency (~1 µs).

**Memory**: ~1 KB per connection (vs ~1 MB per thread), 10,000x reduction!

### GIL Implications

**Reactor in single thread**: Python GIL not a bottleneck (only 1 thread).

**Multiple reactor threads**: Each reactor thread can run, but GIL limits true parallelism.

```python
# Single reactor thread - no GIL issues
asyncio.run(server())  # Fast, scales to 10,000s connections

# Multiple reactor threads - GIL contention
executors = [asyncio.new_event_loop() for _ in range(4)]
# Still subject to GIL when switching threads
```

### Production Use Cases

- **nginx, HAProxy**: Reactor handles 100,000+ concurrent connections
- **Twisted, Tornado**: Python async frameworks built on reactors
- **asyncio**: Python's built-in reactor pattern
- **Node.js, Go**: Single-threaded reactor is default
- **WebSocket servers**: Must handle 1000s of persistent connections

### ELI10 / Interview Tips

**ELI10**: "Instead of hiring a worker for each customer, one smart receptionist checks a clipboard every second. When a customer is ready, the receptionist handles them. No workers sitting around doing nothing."

**Interview tip**: "Reactor pattern is fundamental to high-concurrency servers. asyncio in Python implements it. Use when you need 1000+  concurrent connections; don't use for blocking I/O in handlers."

---

## 6. Actor Model Pattern

### The Concurrency Problem

Shared mutable state is dangerous: race conditions, deadlocks, data corruption. Can we avoid it entirely?

**The actor model solution**:
- No shared memory (isolation)
- Communicate via immutable messages
- Lightweight concurrent entities (actors)
- Automatic serialization prevents data race

### Real-World Analogy

A post office: Each person (actor) has their own mailbox (message queue). No one reads each other's mail (no shared state). To communicate, you mail a letter (immutable message). The person processes their own mail without interference.

### Timeline Diagram

```
Actor 1                Actor 2                Actor 3
|                      |                      |
| send msg to 2 -----> | receive & process    |
|                      | send msg to 3 -----> | receive & process
| send msg to 3 -----> |                      | (actor3 processes 2 msgs)
|                      |                      |
| process locally      |                      | send msg to 1 -----> (back to actor 1)
|                      | (Actors run in       |
|                      |  parallel threads    |
|                      |  or processes)       |

Key: No shared state, only message passing
```

### Implementation: multiprocessing + Queue (True Actor Model)

```python
from multiprocessing import Process, Queue
from typing import Any, Dict, Callable, Tuple
import time
from dataclasses import dataclass

@dataclass
class Message:
    """Immutable message between actors."""
    sender_id: str
    message_type: str
    payload: Any
    
    def __repr__(self) -> str:
        return f"Message({self.sender_id}->{self.message_type}: {self.payload})"


class Actor:
    """Base actor class."""
    
    def __init__(self, actor_id: str):
        self.actor_id = actor_id
        self.mailbox: Queue = Queue()
        self.actors: Dict[str, Queue] = {}
        self.running = True
    
    def register_other(self, actor_id: str, actor_queue: Queue):
        """Register another actor's mailbox."""
        self.actors[actor_id] = actor_queue
    
    def send(self, target_id: str, msg_type: str, payload: Any):
        """Send message to another actor."""
        if target_id in self.actors:
            msg = Message(self.actor_id, msg_type, payload)
            self.actors[target_id].put(msg)
    
    def receive(self, timeout: float = 1.0) -> Message | None:
        """Receive message from mailbox."""
        try:
            return self.mailbox.get(timeout=timeout)
        except:
            return None
    
    def handle_message(self, msg: Message):
        """Override to handle specific message types."""
        raise NotImplementedError


class WorkerActor(Actor):
    """Worker actor processes jobs."""
    
    def __init__(self, actor_id: str, max_jobs: int = 5):
        super().__init__(actor_id)
        self.max_jobs = max_jobs
        self.jobs_done = 0
    
    def handle_message(self, msg: Message):
        """Process message."""
        if msg.message_type == 'JOB':
            job_data = msg.payload
            print(f"[{self.actor_id}] Processing job: {job_data}")
            time.sleep(0.1)  # Simulate work
            self.jobs_done += 1
            
            # Send result back to supervisor
            self.send(msg.sender_id, 'JOB_DONE', {'job': job_data, 'result': 'OK'})
    
    def run(self):
        """Main actor loop."""
        print(f"[{self.actor_id}] Starting...")
        while self.running and self.jobs_done < self.max_jobs:
            msg = self.receive(timeout=1.0)
            if msg:
                self.handle_message(msg)
        print(f"[{self.actor_id}] Done ({self.jobs_done} jobs)")


class SupervisorActor(Actor):
    """Supervisor assigns jobs and collects results."""
    
    def __init__(self, actor_id: str, num_workers: int = 3):
        super().__init__(actor_id)
        self.num_workers = num_workers
        self.results_received = 0
        self.jobs_sent = 0
        self.jobs_to_send = 10
    
    def handle_message(self, msg: Message):
        """Process result from worker."""
        if msg.message_type == 'JOB_DONE':
            print(f"[{self.actor_id}] Result: {msg.payload}")
            self.results_received += 1
    
    def distribute_jobs(self):
        """Send jobs to workers."""
        for i in range(self.jobs_to_send):
            worker_id = f"worker_{i % self.num_workers}"
            self.send(worker_id, 'JOB', {'job_id': i, 'data': f'job_{i}'})
            self.jobs_sent += 1
            print(f"[{self.actor_id}] Sent job {i} to {worker_id}")
            time.sleep(0.05)
    
    def run(self):
        """Main supervisor loop."""
        print(f"[{self.actor_id}] Starting...")
        
        # Send initial batch of jobs
        self.distribute_jobs()
        
        # Collect results
        while self.results_received < self.jobs_sent:
            msg = self.receive(timeout=0.5)
            if msg:
                self.handle_message(msg)
        
        print(f"[{self.actor_id}] Done (sent {self.jobs_sent}, got {self.results_received})")
        self.running = False


def actor_system_demo():
    """Demo actor system with supervisor and workers."""
    
    # Create actors
    supervisor = SupervisorActor('supervisor', num_workers=3)
    workers = [WorkerActor(f'worker_{i}', max_jobs=5) for i in range(3)]
    
    # Connect mailboxes (every actor knows about others)
    supervisor.register_other('worker_0', workers[0].mailbox)
    supervisor.register_other('worker_1', workers[1].mailbox)
    supervisor.register_other('worker_2', workers[2].mailbox)
    
    for i, worker in enumerate(workers):
        worker.register_other('supervisor', supervisor.mailbox)
    
    # Run actors in separate processes
    processes = []
    
    for worker in workers:
        p = Process(target=worker.run)
        p.start()
        processes.append(p)
    
    # Run supervisor
    supervisor.run()
    
    # Wait for workers to finish
    for p in processes:
        p.join()
    
    print("=== Actor System Demo Complete ===")


# actor_system_demo()
```

### Implementation: Threading-Based Lightweight Actor (Akka-style)

```python
import threading
import queue
from typing import Callable, Dict, Any

class ThreadActor:
    """Lightweight actor using threading (like Akka lightweightactor)."""
    
    def __init__(self, actor_id: str):
        self.actor_id = actor_id
        self.mailbox = queue.Queue()
        self.handlers: Dict[str, Callable] = {}
        self._thread: threading.Thread | None = None
        self.running = False
    
    def on(self, msg_type: str, handler: Callable) -> 'ThreadActor':
        """Register message handler (fluent API)."""
        self.handlers[msg_type] = handler
        return self
    
    def send(self, target: 'ThreadActor', msg_type: str, payload: Any):
        """Send message to target actor."""
        msg = {'type': msg_type, 'from': self.actor_id, 'payload': payload}
        target.mailbox.put(msg)
    
    def start(self):
        """Start actor event loop in background thread."""
        self.running = True
        self._thread = threading.Thread(target=self._run, daemon=True)
        self._thread.start()
    
    def _run(self):
        """Main event loop."""
        print(f"[{self.actor_id}] Started")
        while self.running:
            try:
                msg = self.mailbox.get(timeout=0.5)
                handler = self.handlers.get(msg['type'])
                if handler:
                    handler(msg['payload'], msg['from'])
            except queue.Empty:
                continue
        print(f"[{self.actor_id}] Stopped")
    
    def stop(self):
        """Stop actor."""
        self.running = False
        if self._thread:
            self._thread.join(timeout=1.0)


class PingPongDemo:
    """Classic ping-pong actor example."""
    
    @staticmethod
    def demo():
        """Two actors sending messages back and forth."""
        
        # Messages sent counter
        sent = {'ping': 0, 'pong': 0}
        
        # Create actors
        alice = ThreadActor('alice')
        bob = ThreadActor('bob')
        
        # Alice handles 'pong' messages
        def alice_on_pong(payload, from_actor):
            print(f"[alice] Received pong from {from_actor}: {payload}")
            sent['ping'] += 1
            if sent['ping'] < 5:
                alice.send(bob, 'ping', {'count': sent['ping']})
        
        # Bob handles 'ping' messages
        def bob_on_ping(payload, from_actor):
            print(f"[bob] Received ping from {from_actor}: {payload}")
            sent['pong'] += 1
            bob.send(alice, 'pong', {'count': sent['pong']})
        
        alice.on('pong', alice_on_pong)
        bob.on('ping', bob_on_ping)
        
        # Start actors
        alice.start()
        bob.start()
        
        # Kick off with initial ping
        alice.send(bob, 'ping', {'count': 0})
        sent['ping'] = 1
        
        # Wait for exchange
        time.sleep(1.0)
        
        alice.stop()
        bob.stop()
        
        print(f"\nSent pings: {sent['ping']}, pongs: {sent['pong']}")


# PingPongDemo.demo()
```

### Thread-Safety Analysis

**Process-based actors**: Completely isolated (different process = different memory space). No data races possible.

```python
# Safe: each process has own memory
actor1.state['x'] = 1
actor2.state['x'] = 2  # Different memory, no conflict
```

**Thread-based actors**: Must use thread-safe queues (which they do). But actor internal state must be protected.

```python
# Safe: queue.Queue is thread-safe
actor.mailbox.put(msg)  # Safe

# NOT safe: actor state accessed from multiple threads
actor.counter += 1  # Must protect with lock!
```

### When to Use, When NOT to Use

**Use actor model when**:
- Distributed system (actors → distributed actors across machines)
- High concurrency + isolation crucial (chat servers, gaming)
- Complex state but clear message-driven logic
- You're using Akka (JVM), Erlang, AKKA.NET

**Don't use actor model when**:
- Few concurrent entities (overkill)
- Frequent fine-grained data sharing (better with shared memory + locks)
- You need request-response with return values (use futures instead)

### Performance Implications

**Throughput**: Depends on message passing overhead. Multiprocessing: ~100 µs/msg. Threading: ~1 µs/msg.

**Latency**: Low (~ms) due to isolated scheduling per actor.

**Memory**: Process-based: ~30-50 MB per actor. Thread-based: ~1-10 MB per actor.

**Scalability**: Scales to 1000s of actors; beyond that, distribution across machines needed.

### GIL Implications

**Process-based actors**: No GIL (separate processes). Best for CPU-bound + concurrency.

**Thread-based actors**: Subject to GIL. Good for I/O-bound, bad for CPU-bound.

```python
# CPU-bound - use process-based
actor_system = ProcessActorSystem()

# I/O-bound - thread-based is fine
actor_system = ThreadActorSystem()
```

### Production Use Cases

- **Akka (Twitter, LinkedIn)**: Distributed actor systems
- **Erlang (Whatsapp, Discord)**: Fault-tolerant actor model
- **Orleans (Microsoft)**: Virtual actors in cloud
- **Apache Kafka**: Stream processing with actors
- **Reactive Streams**: Async message-driven

### ELI10 / Interview Tips

**ELI10**: "Imagine countries with no shared border. They communicate by mail. Each country runs independently, no wars over shared resources. When a country needs something, it sends a letter."

**Interview tip**: "Actor model is extremely powerful for distributed systems, but overkill for single-machine concurrency. Use it when you need isolation + message-driven architecture. Otherwise, threads + locks are simpler."

---

## 7. Event Loop Pattern

### The Concurrency Problem

How do you run multiple async tasks on a single thread without blocking? Event loop: the heart of async programming.

**Challenges**:
- Switching between tasks without true parallelism (cooperative multitasking)
- Handling I/O without blocking the loop
- Priority management (which task runs first?)

### Real-World Analogy

A dance instructor teaching multiple students. Instead of teaching one student fully before moving to the next, the instructor: rotates between students, gives each a short lesson (cooperative time), waits for them to practice while teaching another student (I/O wait).

### Timeline Diagram

```
Event Loop              Task 1 (Coroutine)   Task 2 (Coroutine)  I/O Operation

|                       |                    |                    |
+-- start loop          |                    |                    |
|                       |                    |                    |
+-- invoke Task 1 ----> | execute until      |                    |
|                       | await I/O -------> |                    | [waiting]
|                       | (yield control)    |                    |
|                       |                    |                    |
+-- invoke Task 2 ----> |                    | execute until      |
|                       |                    | await I/O -------> | [waiting]
|                       |                    | (yield control)    |
|                       |                    |                    |
+-- [ I/O complete ]    |                    |                    | <-- ready!
|   check_ready() ----> |                    |                    |
|   (select/epoll)      |                    |                    |
|                       |                    |                    |
+-- resume Task 1 ----> | continue from      |                    |
|                       | await             |                    |
|                       |                    |                    |
+-- resume Task 2 ----> |                    | continue from      |
|                       |                    | await             |
```

### Implementation: Simple Event Loop from Scratch

```python
import heapq
import time
from typing import Callable, Coroutine, Any, Generator
from collections import deque
import selectors

class SimpleEventLoop:
    """Bare-minimum event loop implementation."""
    
    def __init__(self):
        self.sel = selectors.DefaultSelector()
        self.ready_queue: deque[Callable] = deque()  # Ready callbacks
        self.schedule_queue: list[tuple[float, Callable]] = []  # Scheduled (heap)
        self.tasks: dict[Coroutine, Any] = {}  # Active coroutines
    
    def call_soon(self, callback: Callable, *args):
        """Schedule callback to run ASAP."""
        self.ready_queue.append((callback, args))
    
    def call_later(self, delay: float, callback: Callable, *args):
        """Schedule callback after delay seconds."""
        when = time.time() + delay
        heapq.heappush(self.schedule_queue, (when, callback, args))
    
    def register_read(self, sock, callback: Callable):
        """Register socket for read availability."""
        def wrapper():
            callback(sock)
        self.sel.register(sock, selectors.EVENT_READ, wrapper)
    
    def create_task(self, coro: Coroutine):
        """Create task from coroutine."""
        self.tasks[coro] = None
        self.call_soon(self._step, coro)
    
    def _step(self, coro: Coroutine):
        """Step a coroutine one iteration."""
        try:
            result = coro.send(None)
            
            if result is None:
                # Coroutine done
                if coro in self.tasks:
                    del self.tasks[coro]
            else:
                # Coroutine yielding (await something)
                # re-schedule when result is ready
                self.call_soon(self._step, coro)
        except StopIteration as e:
            if coro in self.tasks:
                self.tasks[coro] = e.value
                del self.tasks[coro]
    
    def run(self, coro: Coroutine):
        """Run coroutine until completion."""
        self.create_task(coro)
        self._run()
    
    def _run(self):
        """Main event loop."""
        print("[EventLoop] Starting...")
        while self.tasks:
            # Handle scheduled callbacks
            now = time.time()
            while self.schedule_queue and self.schedule_queue[0][0] <= now:
                when, callback, args = heapq.heappop(self.schedule_queue)
                callback(*args)
            
            # Handle ready callbacks
            while self.ready_queue:
                callback, args = self.ready_queue.popleft()
                callback(*args)
            
            # Wait for I/O (if any)
            timeout = 0.01
            if self.schedule_queue:
                timeout = max(0.001, self.schedule_queue[0][0] - time.time())
            
            events = self.sel.select(timeout=timeout)
            for key, mask in events:
                callback = key.data
                if callback:
                    callback()
        
        print("[EventLoop] Done")


class SimpleEventLoopDemo:
    """Demo simple event loop behavior."""
    
    @staticmethod
    async def async_task(name: str, delay: float):
        """Simulated async task."""
        print(f"[{name}] Starting")
        
        # Simulate I/O wait by yielding
        for i in range(3):
            print(f"[{name}] Working... {i}")
            # In real code, this would be: await asyncio.sleep(0.1)
            # Here we just yield to give other tasks a turn
            yield  # Simplified; real await does more
            time.sleep(0.1)
        
        print(f"[{name}] Done")
    
    @staticmethod
    def demo():
        """Run multiple tasks on simple event loop."""
        
        async def task1():
            for i in range(3):
                print(f"[Task1] Iteration {i}")
                await asyncio.sleep(0.1)
        
        async def task2():
            for i in range(3):
                print(f"[Task2] Iteration {i}")
                await asyncio.sleep(0.15)
        
        # Note: above uses real asyncio, not SimpleEventLoop
        # (SimpleEventLoop above is simplified for illustration)


# Use real asyncio instead:
# asyncio.run(SimpleEventLoopDemo().demo())
```

### Implementation: Real asyncio Event Loop Usage

```python
import asyncio
from typing import Coroutine, List

class AsyncEventLoopDemo:
    """Real asyncio event loop patterns."""
    
    @staticmethod
    async def simple_task(name: str, iterations: int):
        """Simple async task."""
        for i in range(iterations):
            print(f"[{name}] Iteration {i}")
            await asyncio.sleep(0.1)
        return f"{name} completed"
    
    @staticmethod
    async def concurrent_tasks():
        """Run multiple tasks concurrently."""
        print("\n=== Concurrent Tasks ===")
        results = await asyncio.gather(
            AsyncEventLoopDemo.simple_task("Task1", 3),
            AsyncEventLoopDemo.simple_task("Task2", 2),
            AsyncEventLoopDemo.simple_task("Task3", 4),
        )
        print(f"Results: {results}")
    
    @staticmethod
    async def custom_event_loop():
        """Access event loop directly."""
        print("\n=== Event Loop Direct Access ===")
        loop = asyncio.get_event_loop()
        
        # Schedule callbacks
        loop.call_soon(lambda: print("[loop.call_soon] Runs ASAP"))
        loop.call_later(0.5, lambda: print("[loop.call_later] Runs after 0.5s"))
        
        # Wait a bit for scheduled callbacks
        await asyncio.sleep(1.0)
    
    @staticmethod
    async def cancellation():
        """Cancel tasks."""
        print("\n=== Task Cancellation ===")
        
        async def long_task():
            try:
                for i in range(10):
                    print(f"[LongTask] Step {i}")
                    await asyncio.sleep(0.2)
            except asyncio.CancelledError:
                print("[LongTask] Cancelled!")
                raise
        
        task = asyncio.create_task(long_task())
        
        # Let it run for a bit
        await asyncio.sleep(0.7)
        
        # Cancel
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            print("[Main] Task was cancelled")
    
    @staticmethod
    async def timeout_example():
        """Timeout on tasks."""
        print("\n=== Timeouts ===")
        
        async def slow_task():
            try:
                await asyncio.sleep(10)
                print("Task completed (shouldn't reach here)")
            except asyncio.TimeoutError:
                print("[Task] Timed out!")
        
        try:
            await asyncio.wait_for(
                asyncio.sleep(5),
                timeout=1.0
            )
        except asyncio.TimeoutError:
            print("[Main] Operation timed out")
    
    @staticmethod
    async def run_all_demos():
        """Run all event loop demos."""
        await AsyncEventLoopDemo.concurrent_tasks()
        await AsyncEventLoopDemo.custom_event_loop()
        await AsyncEventLoopDemo.cancellation()
        await AsyncEventLoopDemo.timeout_example()


# asyncio.run(AsyncEventLoopDemo.run_all_demos())
```

### Thread-Safety Analysis

**Single-threaded event loop**: Thread-safe by design (only one thread accesses state).

```python
# Safe: event loop thread only
await asyncio.sleep(1)  # Safe in coroutine
```

**Calling event loop from other threads**: NOT safe! Must use `call_soon_threadsafe`:

```python
# WRONG - not thread-safe!
loop.call_soon(callback)  # From another thread!

# RIGHT - thread-safe
loop.call_soon_threadsafe(callback)  # Safe from another thread
```

### When to Use, When NOT to Use

**Use event loop when**:
- Hundreds to thousands of concurrent I/O operations
- Responsive user interfaces (never block)
- Real-time applications (games, chats)
- WebSocket servers

**Don't use when**:
- CPU-bound work (blocks entire loop)
- Blocking libraries only available (need ProcessPoolExecutor)
- Simple request-response (sync is clearer)

### Performance Implications

**Scalability**: 10,000+ concurrent tasks on single thread (vs 10,000 threads = massive overhead).

**Throughput**: Limited by I/O bandwidth, not scheduling overhead.

**Latency**: Minimal (~1 µs task switching, vs ~100 µs for thread context switch).

**Memory**: ~10 KB per task (vs ~1-10 MB per thread), 1000x reduction.

### GIL Implications

**asyncio**: Single-threaded, no GIL contention. Best for I/O.

**CPU-bound in event loop**: Blocks entire loop! Don't do it.

```python
# GOOD - I/O-bound, no GIL issue
await asyncio.sleep(0.1)  # GIL released during I/O

# TERRIBLE - CPU-bound, blocks entire loop
sum(range(10_000_000))  # GIL held, loop frozen for 1s!

# FIX - offload to thread pool
await loop.run_in_executor(None, cpu_task)
```

### Production Use Cases

- **FastAPI**: Uvicorn runs on asyncio event loop
- **Tornado web server**: Implements event loop
- **Discord.py (bot library)**: Async event-driven
- **Kubernetes kube-proxy**: Event loop for connection handling
- **aiohttp, httpx**: Async HTTP with event loop

### ELI10 / Interview Tips

**ELI10**: "Imagine a juggler. Instead of fully catching one ball before throwing another, they catch each ball briefly, throw it up, and catch the next one. The event loop does the same with tasks."

**Interview tip**: "Event loop is the foundation of async/await. Never block it with CPU work. Use asyncio for high-concurrency I/O; use threads for CPU or blocking calls."

---

## 8. CQRS — Command Query Responsibility Segregation

### The Concurrency Problem

Complex applications have conflicting read/write patterns:
- Reads need low latency (frequent, parallelizable)
- Writes need consistency (occasional, must be serialized)
- Reporting reads need different schema than operational writes

Without CQRS: Single model, single database, compromises on both read and write performance.

### Real-World Analogy

Supermarket with separate entrances:
- Fast-lane checkout (optimized for speed, reads only transactions → outputs)
- Warehouse operations (optimized for inventory updates, writes, → slow)
- Customer reports (read optimized database → aggregated data)

All reading from same stock, but different access patterns for different needs.

### Timeline Diagram

```
Write Side (Commands)       Event Log             Read Side (Queries)
|                           |                     |
+-- Execute Command         |                     |
|   (update inventory)       |                     |
+-- Generate Event ----> |event_written|     +-- consume event
|   (InventoryUpdated)       |                 build read model
|                           |                 (cache, denormalized)
|                           |                 |
+-- Confirm Success     |                     |
|                       |                     |
                        |                  +-- Query
                        |                  (fast, from cache)
                        |                  return result
```

### Implementation: CQRS with Event Sourcing

```python
from dataclasses import dataclass, field
from typing import Any, Dict, List, Callable
from abc import ABC, abstractmethod
from datetime import datetime
from enum import Enum
import json
import threading

# ============ Commands (Write Side) ============

@dataclass
class Command(ABC):
    """Base command for write operations."""
    aggregate_id: str
    timestamp: datetime = field(default_factory=datetime.now)

@dataclass
class CreateInventoryCommand(Command):
    """Create new inventory."""
    name: str
    quantity: int

@dataclass
class AddStockCommand(Command):
    """Add stock to inventory."""
    quantity: int

@dataclass
class RemoveStockCommand(Command):
    """Remove stock from inventory."""
    quantity: int

# ============ Events (Event Log) ============

@dataclass
class Event(ABC):
    """Base event (immutable fact)."""
    aggregate_id: str
    timestamp: datetime = field(default_factory=datetime.now)
    version: int = 1

@dataclass
class InventoryCreatedEvent(Event):
    """Event: Inventory was created."""
    name: str
    quantity: int

@dataclass
class StockAddedEvent(Event):
    """Event: Stock was added."""
    quantity: int

@dataclass
class StockRemovedEvent(Event):
    """Event: Stock was removed."""
    quantity: int

# ============ Write Side: Command Handler (Write Model) ============

class WriteModel:
    """Write-optimized model: processes commands, generates events."""
    
    def __init__(self, event_store: 'EventStore'):
        self.event_store = event_store
        self.inventories: Dict[str, Dict[str, Any]] = {}  # In-memory state
    
    def handle_create_inventory(self, cmd: CreateInventoryCommand) -> Event:
        """Handle create command."""
        if cmd.aggregate_id in self.inventories:
            raise ValueError(f"Inventory {cmd.aggregate_id} already exists")
        
        event = InventoryCreatedEvent(
            aggregate_id=cmd.aggregate_id,
            name=cmd.name,
            quantity=cmd.quantity
        )
        
        # Store event (immutable)
        self.event_store.append_event(event)
        
        # Update write-side state
        self.inventories[cmd.aggregate_id] = {
            'name': cmd.name,
            'quantity': cmd.quantity
        }
        
        return event
    
    def handle_add_stock(self, cmd: AddStockCommand) -> Event:
        """Handle add stock command."""
        inv = self.inventories.get(cmd.aggregate_id)
        if not inv:
            raise ValueError(f"Inventory {cmd.aggregate_id} not found")
        
        event = StockAddedEvent(
            aggregate_id=cmd.aggregate_id,
            quantity=cmd.quantity,
            version=inv.get('version', 0) + 1
        )
        
        self.event_store.append_event(event)
        inv['quantity'] += cmd.quantity
        inv['version'] = event.version
        
        return event
    
    def handle_remove_stock(self, cmd: RemoveStockCommand) -> Event:
        """Handle remove stock command."""
        inv = self.inventories.get(cmd.aggregate_id)
        if not inv:
            raise ValueError(f"Inventory {cmd.aggregate_id} not found")
        
        if inv['quantity'] < cmd.quantity:
            raise ValueError(f"Insufficient stock (have {inv['quantity']}, need {cmd.quantity})")
        
        event = StockRemovedEvent(
            aggregate_id=cmd.aggregate_id,
            quantity=cmd.quantity,
            version=inv.get('version', 0) + 1
        )
        
        self.event_store.append_event(event)
        inv['quantity'] -= cmd.quantity
        inv['version'] = event.version
        
        return event

# ============ Event Store (Immutable Event Log) ============

class EventStore:
    """Append-only event log."""
    
    def __init__(self):
        self.events: List[Event] = []
        self.lock = threading.Lock()
    
    def append_event(self, event: Event):
        """Write-only: append event."""
        with self.lock:
            self.events.append(event)
    
    def get_events(self, aggregate_id: str) -> List[Event]:
        """Get all events for aggregate."""
        with self.lock:
            return [e for e in self.events if e.aggregate_id == aggregate_id]
    
    def get_all_events(self) -> List[Event]:
        """Get all events."""
        with self.lock:
            return self.events.copy()

# ============ Read Side: Query Model (Read Model) ============

class ReadModel:
    """Read-optimized model: denormalized for queries."""
    
    def __init__(self):
        self.inventory_cache: Dict[str, Dict[str, Any]] = {}
        self.total_stock: int = 0
        self.stock_history: Dict[str, List[int]] = {}  # Track history
        self.lock = threading.Lock()
    
    def on_inventory_created(self, event: InventoryCreatedEvent):
        """React to creation event."""
        with self.lock:
            self.inventory_cache[event.aggregate_id] = {
                'name': event.name,
                'quantity': event.quantity,
                'created': event.timestamp
            }
            self.total_stock += event.quantity
            self.stock_history[event.aggregate_id] = [event.quantity]
    
    def on_stock_added(self, event: StockAddedEvent):
        """React to add stock event."""
        with self.lock:
            inv = self.inventory_cache.get(event.aggregate_id)
            if inv:
                inv['quantity'] += event.quantity
                self.total_stock += event.quantity
                self.stock_history[event.aggregate_id].append(inv['quantity'])
    
    def on_stock_removed(self, event: StockRemovedEvent):
        """React to remove stock event."""
        with self.lock:
            inv = self.inventory_cache.get(event.aggregate_id)
            if inv:
                inv['quantity'] -= event.quantity
                self.total_stock -= event.quantity
                self.stock_history[event.aggregate_id].append(inv['quantity'])
    
    def project_events(self, events: List[Event]):
        """Project events into read model."""
        for event in events:
            if isinstance(event, InventoryCreatedEvent):
                self.on_inventory_created(event)
            elif isinstance(event, StockAddedEvent):
                self.on_stock_added(event)
            elif isinstance(event, StockRemovedEvent):
                self.on_stock_removed(event)
    
    def get_inventory(self, inventory_id: str) -> Dict:
        """Query: get single inventory (fast)."""
        with self.lock:
            return self.inventory_cache.get(inventory_id, {})
    
    def get_all_inventories(self) -> List[Dict]:
        """Query: get all (fast)."""
        with self.lock:
            return list(self.inventory_cache.values())
    
    def get_total_stock(self) -> int:
        """Query: aggregated stat (very fast)."""
        with self.lock:
            return self.total_stock
    
    def get_stock_history(self, inventory_id: str) -> List[int]:
        """Query: historical data (fast)."""
        with self.lock:
            return self.stock_history.get(inventory_id, [])

# ============ Main CQRSService ============

class CQRSService:
    """Main service coordinating write and read models."""
    
    def __init__(self):
        self.event_store = EventStore()
        self.write_model = WriteModel(self.event_store)
        self.read_model = ReadModel()
    
    def execute_command(self, cmd: Command) -> Event:
        """Execute command (write)."""
        if isinstance(cmd, CreateInventoryCommand):
            event = self.write_model.handle_create_inventory(cmd)
        elif isinstance(cmd, AddStockCommand):
            event = self.write_model.handle_add_stock(cmd)
        elif isinstance(cmd, RemoveStockCommand):
            event = self.write_model.handle_remove_stock(cmd)
        else:
            raise ValueError(f"Unknown command: {type(cmd)}")
        
        # Update read model with new event
        self.read_model.project_events([event])
        return event
    
    # Query interface (read)
    def query_inventory(self, inventory_id: str) -> Dict:
        """Query: get inventory by ID."""
        return self.read_model.get_inventory(inventory_id)
    
    def query_all_inventories(self) -> List[Dict]:
        """Query: get all inventories."""
        return self.read_model.get_all_inventories()
    
    def query_total_stock(self) -> int:
        """Query: get total stock."""
        return self.read_model.get_total_stock()
    
    def query_stock_history(self, inventory_id: str) -> List[int]:
        """Query: get historical stock levels."""
        return self.read_model.get_stock_history(inventory_id)


# ============ Usage Demo ============

def cqrs_demo():
    """Demonstrate CQRS pattern."""
    print("=== CQRS Demo ===\n")
    
    service = CQRSService()
    
    # Commands (write side)
    print("--- Commands (Write Side) ---")
    
    # Create inventory
    event = service.execute_command(CreateInventoryCommand(
        aggregate_id="inv_1",
        name="Widget A",
        quantity=100
    ))
    print(f"1. Created: {event}")
    
    # Add stock
    event = service.execute_command(AddStockCommand(
        aggregate_id="inv_1",
        quantity=50
    ))
    print(f"2. Added stock: {event}")
    
    # Remove stock
    event = service.execute_command(RemoveStockCommand(
        aggregate_id="inv_1",
        quantity=30
    ))
    print(f"3. Removed stock: {event}")
    
    # Create another inventory
    event = service.execute_command(CreateInventoryCommand(
        aggregate_id="inv_2",
        name="Widget B",
        quantity=200
    ))
    print(f"4. Created: {event}")
    
    # Queries (read side - very fast, from cache)
    print("\n--- Queries (Read Side - Fast) ---")
    
    inv1 = service.query_inventory("inv_1")
    print(f"Inventory 1: {inv1}")
    print(f"Inventory 1 history: {service.query_stock_history('inv_1')}")
    
    all_inv = service.query_all_inventories()
    print(f"All inventories: {all_inv}")
    
    total = service.query_total_stock()
    print(f"Total stock across all: {total}")
    
    # Event log (audit trail)
    print("\n--- Event Log (Immutable Audit Trail) ---")
    for event in service.event_store.get_all_events():
        print(f"  {event}")


# cqrs_demo()
```

### Thread-Safety Analysis

**Write side**: Command handler is single-threaded (or uses locks). Events immutable.

**Read side**: Cache updated from events. Queries use locks for thread-safety.

```python
# Thread-safe: event log append is locked
event_store.append_event(event)  # Lock-protected

# Thread-safe: queries protected by lock
read_model.get_total_stock()  # Returns copy with lock
```

**Eventual consistency**: Read model may lag behind write model (asynchronous update).

### When to Use, When NOT to Use

**Use CQRS when**:
- Read/write patterns differ significantly
- Reporting/analytics are separate concerns
- Event sourcing is beneficial (audit trail)
- Scaling reads and writes independently

**Don't use when**:
- Simple CRUD with balanced read/write
- Strong consistency required immediately
- Adding complexity outweighs benefits
- Team not familiar with event-driven architecture

### Performance Implications

**Reads**: Extremely fast (denormalized, cached, no joins).

**Writes**: Same or slower (must generate events, update both models).

**Scalability**: Read and write models scale independently.

### GIL Implications

**Threading CQRS**: Write thread and read threads contend for GIL. Cache updates compete.

**Async CQRS**: Single-threaded, no GIL issues. Use asyncio with read side updates.

### Production Use Cases

- **E-commerce**: Separate read models for shopping, analytics, admin
- **Banking**: Event log for audit, denormalized cache for queries
- **Microservices**: Service-specific read/write models
- **Event Sourcing frameworks**: Axon (JVM), Eventstore, Tridatum

### ELI10 / Interview Tips

**ELI10**: "Take notes while teaching (write model), then look them up for reference (read model). You have two separate views optimized for different purposes."

**Interview tip**: "CQRS is powerful but adds complexity. Use when read and write needs diverge significantly. Pair with event sourcing for audit trail."

---

## 9. Pub/Sub — Publish-Subscribe Pattern

### The Concurrency Problem

Decoupling producers from consumers: Many publishers, many subscribers. When data arrives, all interested parties should be notified.

**Problems without pub/sub**:
- Publishers must know all subscribers (tight coupling)
- Adding new subscribers breaks publishers
- Subscribers may miss events if not actively listening
- No topic-based filtering

### Real-World Analogy

Newsletter system:
- Publishers (writers) create articles
- Subscribers choose topics (Sports, Tech, Politics)
- Pub/Sub system handles delivery
- Subscribers get only what they subscribed to

### Timeline Diagram

```
Publisher 1    Pub/Sub Broker           Topic/Channel     Subscriber 1
 |             |                        |                 |
 +-- publish --→ [article_A, sports] --> |topics={sports}| <-- receive
 |             |                        |                 +-- process
 |             |                        |                 |
Publisher 2    |                        |                 Subscriber 2
 |             |                        |                 |
 +-- publish --→ [article_B, tech] ----> |topics={tech}  | <-- receive
 |             |                        |                 +-- process
 |             |                        |                 |
              | Topic: "sports"        |
              | Topic: "tech"           |
              |                        Topics filtered
              |                        by subscription
```

### Implementation: In-Process Pub/Sub with asyncio

```python
import asyncio
from typing import Callable, Dict, Set, Any, List
from dataclasses import dataclass, field
from abc import ABC, abstractmethod

# ============ Events ============

@dataclass
class PubSubEvent:
    """Base pub/sub event."""
    topic: str
    data: Any
    publisher_id: str = "unknown"

# ============ Pub/Sub Broker ============

class Topic:
    """A topic (channel) for publishing/subscribing."""
    
    def __init__(self, name: str):
        self.name = name
        self.subscribers: Set[asyncio.Queue] = set()
        self.lock = asyncio.Lock()
    
    async def subscribe(self) -> asyncio.Queue:
        """Subscribe to topic, return queue for events."""
        queue = asyncio.Queue()
        async with self.lock:
            self.subscribers.add(queue)
        return queue
    
    async def unsubscribe(self, queue: asyncio.Queue):
        """Unsubscribe from topic."""
        async with self.lock:
            self.subscribers.discard(queue)
    
    async def publish(self, event: PubSubEvent):
        """Publish event to all subscribers."""
        async with self.lock:
            # Fanout: send to all subscribers
            tasks = [queue.put(event) for queue in self.subscribers]
        
        if tasks:
            await asyncio.gather(*tasks)


class PubSubBroker:
    """Central pub/sub broker."""
    
    def __init__(self):
        self.topics: Dict[str, Topic] = {}
        self.lock = asyncio.Lock()
    
    async def get_or_create_topic(self, topic_name: str) -> Topic:
        """Get or create topic."""
        async with self.lock:
            if topic_name not in self.topics:
                self.topics[topic_name] = Topic(topic_name)
            return self.topics[topic_name]
    
    async def publish(self, topic_name: str, data: Any, publisher_id: str = ""):
        """Publish event to topic."""
        topic = await self.get_or_create_topic(topic_name)
        event = PubSubEvent(topic=topic_name, data=data, publisher_id=publisher_id)
        await topic.publish(event)
    
    async def subscribe(self, topic_name: str) -> asyncio.Queue:
        """Subscribe to topic."""
        topic = await self.get_or_create_topic(topic_name)
        return await topic.subscribe()
    
    async def unsubscribe(self, topic_name: str, queue: asyncio.Queue):
        """Unsubscribe from topic."""
        topic = await self.get_or_create_topic(topic_name)
        await topic.unsubscribe(queue)


# ============ Publisher ============

class Publisher(ABC):
    """Base publisher."""
    
    def __init__(self, publisher_id: str, broker: PubSubBroker):
        self.publisher_id = publisher_id
        self.broker = broker
    
    async def publish(self, topic: str, data: Any):
        """Publish to topic."""
        await self.broker.publish(topic, data, self.publisher_id)


class NewsPublisher(Publisher):
    """News publisher."""
    
    async def publish_article(self, category: str, title: str, content: str):
        """Publish article to category."""
        article = {'title': title, 'content': content, 'category': category}
        await self.publish(f"news:{category}", article)
        print(f"[{self.publisher_id}] Published to news:{category} - {title}")


# ============ Subscriber ============

class Subscriber(ABC):
    """Base subscriber."""
    
    def __init__(self, subscriber_id: str, broker: PubSubBroker):
        self.subscriber_id = subscriber_id
        self.broker = broker
        self.subscriptions: Dict[str, asyncio.Queue] = {}
        self.running = False
    
    async def subscribe_to_topic(self, topic: str):
        """Subscribe to topic."""
        queue = await self.broker.subscribe(topic)
        self.subscriptions[topic] = queue
        print(f"[{self.subscriber_id}] Subscribed to {topic}")
    
    async def unsubscribe_from_topic(self, topic: str):
        """Unsubscribe from topic."""
        if topic in self.subscriptions:
            queue = self.subscriptions[topic]
            await self.broker.unsubscribe(topic, queue)
            del self.subscriptions[topic]
            print(f"[{self.subscriber_id}] Unsubscribed from {topic}")
    
    async def run(self):
        """Main subscriber loop."""
        self.running = True
        tasks = [self._listen_to_topic(topic) for topic in self.subscriptions]
        await asyncio.gather(*tasks)
    
    async def _listen_to_topic(self, topic: str):
        """Listen to one topic."""
        queue = self.subscriptions[topic]
        while self.running:
            try:
                event = await asyncio.wait_for(queue.get(), timeout=0.5)
                await self.on_event(topic, event)
            except asyncio.TimeoutError:
                pass
            except asyncio.CancelledError:
                break
    
    @abstractmethod
    async def on_event(self, topic: str, event: PubSubEvent):
        """Handle event."""
        pass


class NewsSubscriber(Subscriber):
    """News subscriber."""
    
    async def on_event(self, topic: str, event: PubSubEvent):
        """Handle news event."""
        print(f"[{self.subscriber_id}] Received: {event.data['title']}")


# ============ Usage Demo ============

async def pub_sub_demo():
    """Demonstrate pub/sub pattern."""
    print("=== Pub/Sub Demo ===\n")
    
    broker = PubSubBroker()
    
    # Publishers
    sports_pub = NewsPublisher("SportsNews", broker)
    tech_pub = NewsPublisher("TechNews", broker)
    
    # Subscribers
    user1 = NewsSubscriber("User1 (loves sports)", broker)
    user2 = NewsSubscriber("User2 (loves tech)", broker)
    user3 = NewsSubscriber("User3 (sports+tech)", broker)
    
    # Subscribe to topics
    await user1.subscribe_to_topic("news:sports")
    await user2.subscribe_to_topic("news:tech")
    await user3.subscribe_to_topic("news:sports")
    await user3.subscribe_to_topic("news:tech")
    
    # Run subscribers
    tasks = [
        user1.run(),
        user2.run(),
        user3.run(),
    ]
    
    # Give subscribers time to start
    await asyncio.sleep(0.1)
    
    # Publish events
    await sports_pub.publish_article("sports", "Olympics Results", "Team A won!")
    await tech_pub.publish_article("tech", "New CPU Released", "Faster than ever")
    await sports_pub.publish_article("sports", "Football Game", "Score 3-2")
    await tech_pub.publish_article("tech", "AI Breakthrough", "New model shipped")
    
    # Wait for events to propagate
    await asyncio.sleep(1.0)
    
    # Stop subscribers
    user1.running = False
    user2.running = False
    user3.running = False
    
    # Cancel tasks
    for task in tasks:
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            pass
    
    print("\n=== Demo Complete ===")


# asyncio.run(pub_sub_demo())
```

### Implementation: Topic-Based Routing with Patterns

```python
import asyncio
import re
from typing import Pattern

class PatternTopic(Topic):
    """Topic with pattern-based wildcard subscriptions."""
    
    def __init__(self, name: str):
        super().__init__(name)
        self.pattern_subscribers: Dict[asyncio.Queue, Pattern] = {}
    
    async def subscribe_with_pattern(self, pattern: str) -> asyncio.Queue:
        """Subscribe with topic pattern (e.g., 'news:*', 'news:sports:*')."""
        queue = asyncio.Queue()
        regex = re.compile(pattern.replace('*', '.*'))
        self.pattern_subscribers[queue] = regex
        async with self.lock:
            self.subscribers.add(queue)
        return queue
    
    async def publish(self, event: PubSubEvent):
        """Publish with pattern matching."""
        async with self.lock:
            # Direct subscribers
            direct_tasks = [queue.put(event) for queue in self.subscribers 
                          if queue not in self.pattern_subscribers]
            
            # Pattern subscribers
            pattern_tasks = [
                queue.put(event) 
                for queue, pattern in self.pattern_subscribers.items()
                if pattern.match(event.topic)
            ]
            
            all_tasks = direct_tasks + pattern_tasks
        
        if all_tasks:
            await asyncio.gather(*all_tasks)
```

### Thread-Safety Analysis

**asyncio.Queue**: Thread-safe in asyncio context. Lock per topic prevents race conditions.

```python
# Thread-safe: asyncio.Queue internal lock
async with lock:
    subscribers.add(queue)  # Protected
```

**Multiple publishers**: Concurrent publishes are sequenced by broker.

### When to Use, When NOT to Use

**Use pub/sub when**:
- Many to many decoupled communication
- Topic-based filtering is needed
- Asynchronous events (fire-and-forget)
- Event-driven architecture
- WebSocket servers with multiple topics

**Don't use when**:
- Request-response pattern (use request/response instead)
- Guaranteed delivery required (use message queues: RabbitMQ, Kafka)
- Low latency <1ms required (synchronous is faster)
- Few subscribers (Observer pattern simpler)

### Performance Implications

**Throughput**: Fan-out to all subscribers may be slow if many subscribers.

**Latency**: Event delivery ~1-10 µs per subscriber.

**Memory**: Queue per subscriber ~1 KB each.

### GIL Implications

**asyncio pub/sub**: Single-threaded, no GIL issues.

**Thread-based pub/sub**: GIL contention if many publishers.

### Production Use Cases

- **Apache Kafka**: Distributed pub/sub with persistence
- **RabbitMQ**: Message broker with pub/sub
- **Redis Pub/Sub**: In-memory pub/sub
- **WebSocket servers**: Broadcasting to multiple clients
- **Event streaming**: Real-time data pipelines

### ELI10 / Interview Tips

**ELI10**: "Radio broadcast: Station publishes to frequency, listeners tune in to frequency they want. Station doesn't know who's listening (decoupled)."

**Interview tip**: "Pub/Sub is great for decoupled event handling. For reliable message delivery, use a broker (Kafka, RabbitMQ). For simple in-process events, Observer pattern is simpler."

---

## Section 4.4 Summary

### Pattern Comparison Table

| Pattern | Problem Solved | Concurrent Units | Scalability | GIL Impact | Use When |
|---------|---|---|---|---|---|
| **Producer-Consumer** | Rate decoupling, backpressure | 2+ threads/coroutines | 100s | Good (GIL released on I/O) | Pipeline stages, bounded work |
| **Thread Pool** | Thread creation overhead | N threads | 100s concurrent tasks | Bad for CPU-bound, good for I/O | Batch processing, request handling |
| **Read-Write Lock** | Read contention in caches | N readers, 1 writer | 1000s readers | Fair scheduling | Cache/config with 99% reads |
| **Future/Promise** | Async result handling | Async tasks | 100s | Good (I/O-bound) | One-off async work |
| **Reactor** | C10K problem (1000s connections) | 1-2 threads, 1000s I/O events | 10,000+ connections | Minimal (single-threaded loop) | API servers, WebSocket, chat |
| **Actor Model** | Shared-state safety | 100s-1000s actors | Scales to millions (distributed) | Depends (process-based best) | Distributed systems, isolation |
| **Event Loop** | Async I/O multiplexing | 1000s tasks/single thread | 10,000+ tasks | Single-threaded, no GIL | Async-first design, I/O servers |
| **CQRS** | Read/write optimization | Independent scales | Both → infinity | Per implementation | Complex read/write patterns |
| **Pub/Sub** | Decoupled messaging | N publishers/subscribers | Depends on broker | Depends on implementation | Event-driven, topic routing |

### Decision Matrix: Which Pattern for Which Scenario?

```
Scenario                                   → Pattern(s)
──────────────────────────────────────────────────────────────
"I have 5 tasks, different rates"          → Producer-Consumer
"I have 100 HTTP requests"                 → Reactor + Event Loop
"Cache with rare updates"                  → Read-Write Lock
"One-off async operation"                  → Future/Promise
"10,000 WebSocket connections"             → Reactor (single-threaded)
"Microservices, isolated state"            → Actor Model
"Async Python with I/O"                    → Event Loop
"Different read/write schemas"             → CQRS
"Many publishers, notification-driven"     → Pub/Sub
"CPU-intensive parallelism"                → ProcessPoolExecutor
"Both GIL-free concurrency + scaling"      → Actor Model (multiprocess)
```

### Performance Quick Reference

```
Throughput:
  Thread Pool (I/O)       : 1000s req/s
  Reactor                 : 10,000+ req/s
  CQRS (read)             : 100,000+ queries/s (cache)
  
Latency:
  Future.result()         : ~1 µs
  Event loop task switch  : ~1 µs
  Thread context switch   : ~100 µs
  
Scalability (concurrent):
  Threads                 : 100s (memory)
  Events/coroutines       : 10,000s
  Actors                  : 1000s (single machine), millions (distributed)
  
Memory per:
  Thread                  : ~1-10 MB
  Coroutine               : ~10 KB
  Actor                   : ~10-50 KB (lightweight)
```

### ELI10 Recap

- **Producer-Consumer**: Factory assembly line with conveyor belt
- **Thread Pool**: Barista team in coffee shop
- **Read-Write Lock**: Library (readers + exclusive writer)
- **Future/Promise**: Pizza order receipt and callback
- **Reactor**: Restaurant host with clipboard
- **Actor Model**: Post office with mailboxes
- **Event Loop**: Dance instructor rotating between students
- **CQRS**: Separate read and write desks
- **Pub/Sub**: Radio station with frequency tuning

### Interview Perspective

**"How to choose a concurrency pattern?"**

1. **Identify the bottleneck**: Is it throughput, latency, memory, or scalability?
2. **Count concurrent units**: 10s → threads OK, 100s → pool, 1000s → async/actors
3. **Identify GIL sensitivity**: CPU-bound → processes, I/O-bound → threads/async
4. **Check existing infrastructure**: Use what your framework provides (FastAPI → asyncio, Spring → threads)
5. **Prototype & profile**: Measure, don't guess

**Common Mistakes**:
- Using ThreadPool for CPU-bound work (fighting GIL, lose performance)
- Blocking the event loop (kills entire server)
- Ignoring thread-safety (data corruption, crashes)
- Over-engineering simple problems (CQRS for CRUD is overkill)
- Not measuring (premature optimization)

### Mental Model: The Concurrency Spectrum

```
Single-Threaded (Easy, Fast)
    ↓
Threading (Familiar, but hard to reason)
    ↓
Async/Await (Explicit, scalable)
    ↓
Multiprocessing (Slow IPC, but GIL-free)
    ↓
Distributed (Complex, but unlimited scale)

Choose based on: Need, complexity tolerance, team experience
```

### Revision Checklist

- [ ] Can I explain each pattern as an ELI10?
- [ ] Do I know when to use each pattern (not all)?
- [ ] Can I code Producer-Consumer, Thread Pool, Async Task, Reactor?
- [ ] Do I understand GIL and when it matters?
- [ ] Can I identify which pattern fits a given problem?
- [ ] Do I know asyncio basics (async/await, gather, create_task)?
- [ ] Can I implement thread-safe operations (locks, queues)?
- [ ] Do I know the trade-offs of each pattern?

---

← [Behavioral Patterns](03-behavioral.md) | [Next: Concurrency Deep Dive →](../05-concurrency.md)