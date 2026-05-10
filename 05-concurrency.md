← [Concurrency Patterns](04-design-patterns/04-concurrency.md) | [Next: LLD Problems →](06-lld-problems/00-overview.md)

# Section 5 — Concurrency, Async, Parallelism, and Python Runtime

---

## 5.1 Fundamentals

### Process vs Thread

**Process**: An isolated execution context with its own memory space, file handles, and OS resources.
- **Memory isolation**: Each process has separate heap
- **OS overhead**: Higher creation/switching cost
- **Crash isolation**: One process crashing doesn't affect others
- **True parallelism**: Can run simultaneously on multiple CPU cores

**Thread**: A lightweight execution unit sharing memory within a process.
- **Shared memory**: All threads in a process share heap
- **Lower overhead**: Faster creation/switching than processes
- **Crash coupling**: One thread crash can crash entire process
- **GIL-limited parallelism**: In CPython, only one thread executes Python bytecode at a time

```python
# Process Example
from multiprocessing import Process

def worker(name):
    print(f"Worker {name} in process {os.getpid()}")

if __name__ == '__main__':
    p = Process(target=worker, args=("A",))
    p.start()  # Spawns NEW OS process
    p.join()   # Waits for process to complete
    # Each process has own Python interpreter, own GIL
```

```python
# Thread Example
import threading

def worker(name):
    print(f"Worker {name} in thread {threading.current_thread().name}")

t = threading.Thread(target=worker, args=("A",))
t.start()  # Creates lightweight thread in SAME process
t.join()   # Waits for thread
# All threads share same Python interpreter, same GIL
```

**Why this matters for LLD**: Choose process for CPU-bound (numerical computation), thread/async for I/O-bound (network requests, database queries).

---

### Concurrency vs Parallelism

**Concurrency**: Multiple tasks making progress in overlapping time windows (may share single CPU).
**Parallelism**: Multiple tasks executing simultaneously on different CPUs.

Concurrency ≠ Parallelism. You can have concurrency without parallelism (single-core threading), and parallelism requires concurrency but not vice versa.

```
SINGLE CORE - THREADING (Concurrency, NO Parallelism):
Time:  0ms    10ms   20ms   30ms   40ms
T1:    [----]       [----]       [----]
T2:           [----]       [----]       [----]
       (Context switches, only one running at a time)

MULTI-CORE - MULTIPROCESSING (Concurrency AND Parallelism):
Time:  0ms    10ms   20ms   30ms   40ms
Core1: [T1----------]
Core2: [T2----------]
       (Both running simultaneously)

SINGLE CORE - ASYNCIO (Concurrency, NO Parallelism, Cooperative):
Time:  0ms    10ms   20ms   30ms   40ms
       [T1 IO]        [T1 continue]   [T1 wait]
       [T2 start][T2 wait]    [T2 continue]
       (No OS preemption, explicit yields at I/O)
```

**In interviews**: Concurrency is about structure (how many independent tasks), parallelism is about performance (simultaneous execution).

---

### Synchronous vs Asynchronous

**Synchronous**: Caller blocks until operation completes.

```python
# Synchronous I/O
response = requests.get("https://api.example.com/data")  # Blocks here
print(response.json())
```

**Asynchronous**: Caller initiates operation and gets callback/object to check later.

```python
# Asynchronous I/O (conceptual)
future = async_get("https://api.example.com/data")  # Returns immediately
# ... do other work ...
response = future.result()  # Wait for result or get exception
```

```python
# Asynchronous with async/await
async def fetch():
    response = await async_get("https://api.example.com/data")
    return response.json()

# Called: asyncio.run(fetch())
```

**Critical distinction**: Asynchronous ≠ Asynchronous I/O. Async is a programming model; I/O operations can be synchronous or asynchronous.

---

### Blocking vs Non-blocking

**Blocking call**: Thread/coroutine cannot proceed until operation completes.

```python
# Blocking
socket.recv(1024)  # Thread sleeps, cannot do anything else
```

**Non-blocking call**: Operation returns immediately with status, must poll or use callbacks.

```python
# Non-blocking
socket.setblocking(False)
try:
    data = socket.recv(1024)  # Returns immediately or raises BlockingIOError
except BlockingIOError:
    # Data not ready yet, try again later
    pass
```

**Asynchronous APIs hide non-blocking**: asyncio uses non-blocking sockets under the hood but exposes blocking-like syntax:

```python
# Looks blocking, actually uses non-blocking sockets
data = await asyncio.wait_for(sock.recv(1024), timeout=5)
```

---

### Cooperative vs Preemptive Multitasking

**Preemptive**: OS scheduler can forcibly stop a task to run another (threading).

```python
# Threading - Preemptive
# OS can interrupt this at ANY point:
def cpu_intensive():
    total = 0
    for i in range(1_000_000_000):
        total += i
    return total

# Thread1 might be stopped mid-loop by OS scheduler
t1 = threading.Thread(target=cpu_intensive)
t2 = threading.Thread(target=cpu_intensive)
```

**Cooperative**: Tasks voluntarily yield control (asyncio, generators).

```python
# asyncio - Cooperative
# Control only yields at 'await' points:
async def network_task():
    await asyncio.sleep(1)  # <-- Yields HERE
    response = await http_get()  # <-- Yields HERE
    return response

# Task1 can ONLY be interrupted at 'await' points
```

**Implication**: 
- Preemptive = more complex (race conditions), but can't starve other tasks
- Cooperative = simpler (single-threaded like), but a task that doesn't yield blocks everything

**Example of cooperative starvation**:

```python
async def bad_task():
    # This runs forever without yielding
    while True:
        pass  # Blocks entire event loop!

async def main():
    asyncio.create_task(bad_task())
    await asyncio.sleep(1)  # Never runs - bad_task never yields

asyncio.run(main())
```

---

### CPU-bound vs I/O-bound

**CPU-bound**: Task spends time in computation (arithmetic, processing).
- **GIL impact**: Severe in threading (only one thread executes bytecode)
- **Solution**: Multiprocessing or C extensions
- **Latency**: Limited by CPU frequency

```python
# CPU-bound example
def factorial(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

# Single-threaded: ~2.5 seconds for n=10M
# Multi-threaded: ~2.5 seconds (GIL serializes)
# Multi-process: ~1.2 seconds (true parallelism, 2 cores)
```

**I/O-bound**: Task waits for external resources (disk, network, database).
- **GIL impact**: None (GIL releases during I/O)
- **Solution**: Threading or asyncio
- **Latency**: Limited by I/O latency + network

```python
# I/O-bound example
def fetch_url(url):
    response = requests.get(url)  # Blocks on network I/O
    return response.text

# Single-threaded, 100 URLs × 100ms each: ~10 seconds
# Multi-threaded (10 threads), 100 URLs: ~1 second (requests in parallel)
# asyncio (1 thread), 100 URLs: ~1 second (requests concurrent)
```

**Benchmark Template**:

```python
import time
import threading
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def io_task():
    time.sleep(0.1)  # Simulate I/O
    return "done"

def cpu_task():
    count = 0
    for i in range(50_000_000):  # Simulate CPU work
        count += i
    return count

# Sequential
start = time.time()
for _ in range(10):
    io_task()
print(f"Sequential I/O: {time.time() - start:.2f}s")  # ~1.0s

# Threading (I/O)
start = time.time()
with ThreadPoolExecutor(max_workers=10) as ex:
    list(ex.map(io_task, range(10)))
print(f"Threaded I/O: {time.time() - start:.2f}s")  # ~0.1s

# Threading (CPU) - NO SPEEDUP
start = time.time()
with ThreadPoolExecutor(max_workers=4) as ex:
    list(ex.map(cpu_task, range(4)))
print(f"Threaded CPU: {time.time() - start:.2f}s")  # ~5s (no speedup)

# Multiprocessing (CPU)
start = time.time()
with ProcessPoolExecutor(max_workers=4) as ex:
    list(ex.map(cpu_task, range(4)))
print(f"Multiprocess CPU: {time.time() - start:.2f}s")  # ~1.5s (speedup)
```

---

### Event-driven Systems

Event-driven architecture: Instead of threads polling for work, tasks register callbacks and event loop invokes them.

```python
# Traditional polling (inefficient for many connections)
sockets = [server_socket, client1, client2, client3, ...]
while True:
    for sock in sockets:
        if sock.has_data():  # Busy poll
            handle(sock)

# Event-driven (efficient)
loop = asyncio.get_event_loop()
for sock in sockets:
    loop.add_reader(sock, handle, sock)  # Register callback
loop.run_forever()  # Wait for events
```

**Key advantage**: C10K problem solved. Single thread can handle 10,000+ concurrent connections.

```python
# Pseudocode: Event loop using select/epoll
def event_loop():
    while True:
        # Ask OS which FDs are ready
        ready_fds = epoll.poll(timeout=1)
        
        for fd in ready_fds:
            # Invoke callback for ready FD
            callback = callbacks[fd]
            callback(fd)
        
        # Run ready tasks from queue
        while task := ready_tasks.popleft():
            task.run_until_next_io()
```

---

## 5.2 Concurrency Hazards

### Race Conditions

**Race condition**: Outcome depends on relative timing of tasks (non-deterministic).

```python
# UNSAFE CODE - Race condition
counter = 0

def increment():
    global counter
    for _ in range(1_000_000):
        counter += 1  # NOT ATOMIC

def test_race():
    t1 = threading.Thread(target=increment)
    t2 = threading.Thread(target=increment)
    t1.start()
    t2.start()
    t1.join()
    t2.join()
    print(counter)  # Expected: 2,000,000  Actual: ~1,800,000 (varies!)

test_race()

# Why? counter += 1 is actually:
# 1. Load counter from memory into register
# 2. Increment register
# 3. Store register back to memory
# Thread interleaving causes lost updates
```

**Timeline of the bug**:
```
Time    Thread1                          Thread2
---     -------                          -------
0       Load counter (=0)
1                                        Load counter (=0)
2       Increment (=1)
3                                        Increment (=1)
4       Store counter (=1)
5                                        Store counter (=1)
Result: counter = 1 (should be 2!)
```

**FIX 1: Using Lock**

```python
# SAFE - Mutex protection
counter = 0
lock = threading.Lock()

def increment():
    global counter
    for _ in range(1_000_000):
        with lock:  # Only one thread at a time
            counter += 1

def test_safe():
    t1 = threading.Thread(target=increment)
    t2 = threading.Thread(target=increment)
    t1.start()
    t2.start()
    t1.join()
    t2.join()
    print(counter)  # Always: 2,000,000

test_safe()
```

**FIX 2: Using atomic operation**

```python
# Alternative: Use thread-safe data structure
from queue import Queue
from threading import Lock

# Better: thread-safe increment
counter = 0
lock = threading.Lock()

def safe_increment():
    global counter
    with lock:
        counter += 1

# Or use multiprocessing.Value with lock
from multiprocessing import Value

shared_counter = Value('i', 0)  # 'i' = integer
with shared_counter.get_lock():
    shared_counter.value += 1
```

**FIX 3: Avoid shared state**

```python
# Best: No shared mutable state
from concurrent.futures import ThreadPoolExecutor

def increment_local(start):
    total = 0
    for i in range(start, start + 1_000_000):
        total += 1
    return total

with ThreadPoolExecutor(max_workers=2) as ex:
    results = list(ex.map(increment_local, [0, 1_000_000]))
    total = sum(results)  # 2,000,000 (always correct)
```

**Interview answer**: Race conditions occur when multiple threads access shared mutable state without synchronization. Fix: locks, atomic operations, or eliminate sharing.

---

### Deadlocks

**Deadlock**: Two or more threads are stuck waiting for resources held by each other.

```python
# DEADLOCK EXAMPLE
lock1 = threading.Lock()
lock2 = threading.Lock()

def thread1_func():
    with lock1:
        print("Thread1 acquired lock1")
        time.sleep(0.1)  # Ensure thread2 gets lock2
        with lock2:  # BLOCKED - waits for lock2
            print("Thread1 acquired lock2")

def thread2_func():
    with lock2:
        print("Thread2 acquired lock2")
        time.sleep(0.1)  # Ensure thread1 gets lock1
        with lock1:  # BLOCKED - waits for lock1
            print("Thread2 acquired lock1")

t1 = threading.Thread(target=thread1_func)
t2 = threading.Thread(target=thread2_func)
t1.start()
t2.start()
# HANGS FOREVER - circular wait

# Output:
# Thread1 acquired lock1
# Thread2 acquired lock2
# (program hangs - both waiting for the other lock)
```

**Conditions for deadlock (all must be true)**:
1. **Mutual exclusion**: Resources cannot be shared
2. **Hold and wait**: Thread holds resource while waiting for another
3. **No preemption**: Cannot forcibly take resource from thread
4. **Circular wait**: Threads wait in a cycle

**FIX 1: Lock ordering**

```python
# SAFE - Always acquire locks in same order
def thread1_func():
    with lock1:  # Always lock1 first
        with lock2:
            print("Thread1")

def thread2_func():
    with lock1:  # Also lock1 first (same order)
        with lock2:
            print("Thread2")
```

**FIX 2: Timeout**

```python
# SAFE - Timeout prevents indefinite wait
def thread1_func():
    if lock1.acquire(timeout=1):
        try:
            if lock2.acquire(timeout=1):
                try:
                    print("Thread1")
                finally:
                    lock2.release()
            else:
                raise TimeoutError("Couldn't acquire lock2")
        finally:
            lock1.release()
    else:
        raise TimeoutError("Couldn't acquire lock1")
```

**FIX 3: RLock (for recursive locking)**

```python
# For same thread acquiring same lock multiple times
rlock = threading.RLock()

def recursive_func(n):
    with rlock:
        if n > 0:
            recursive_func(n - 1)  # Same lock acquired again - OK with RLock
            print(f"Level {n}")
```

**Detection (graph-based)**:
- Model as locked resources forming a graph
- Deadlock = cycle in graph
- Circular wait example: T1→L1→T2→L2→T1

**Interview answer**: Deadlocks require circular wait. Prevent by: lock ordering, timeouts, or avoiding nested locks.

---

### Starvation and Livelocks

**Starvation**: Thread ready to run but never gets scheduled.

```python
# STARVATION
high_priority_thread = threading.Thread(target=lambda: expensive_loop())
low_priority_thread = threading.Thread(target=lambda: quick_task())

# If high_priority keeps getting CPU, low_priority may never run
# (Python's GIL helps, but can happen with unfair scheduling)
```

**Livelock**: Threads are running but making no progress (spinning).

```python
# LIVELOCK - Thread keeps yielding without progress
lock1 = threading.Lock()
lock2 = threading.Lock()

def thread1_func():
    while True:
        acquired1 = lock1.acquire(timeout=0.001)
        acquired2 = lock2.acquire(timeout=0.001)
        
        if acquired1 and acquired2:
            # Critical section
            lock1.release()
            lock2.release()
            break
        else:
            # Release what we have and retry
            if acquired1: lock1.release()
            if acquired2: lock2.release()
            # Spin retry - busy waiting

# Both threads keep acquiring/releasing, but never both locks simultaneously
```

**Fix for livelock**: Exponential backoff

```python
import random

def thread1_func():
    backoff_ms = 1
    while True:
        acquired1 = lock1.acquire(timeout=0.001)
        acquired2 = lock2.acquire(timeout=0.001)
        
        if acquired1 and acquired2:
            lock1.release()
            lock2.release()
            break
        else:
            if acquired1: lock1.release()
            if acquired2: lock2.release()
            # Exponential backoff
            time.sleep(random.uniform(0, backoff_ms / 1000))
            backoff_ms = min(backoff_ms * 2, 1000)  # Cap at 1s
```

---

### Thread Safety

**Thread-safe**: Code produces correct results regardless of thread interleaving.

```python
# THREAD-UNSAFE
class UnsafeCounter:
    def __init__(self):
        self.value = 0
    
    def increment(self):
        self.value += 1  # Race condition

# THREAD-SAFE
class SafeCounter:
    def __init__(self):
        self.value = 0
        self.lock = threading.Lock()
    
    def increment(self):
        with self.lock:
            self.value += 1

# THREAD-SAFE (atomic)
class AtomicCounter:
    def __init__(self):
        self.value = 0  # In languages with atomics
    
    def increment(self):
        # Compiler ensures this is atomic (not in Python!)
        self.value += 1
```

**Common thread-unsafe patterns in Python**:

```python
# 1. List modifications (not atomic)
mylist = [1, 2, 3]
mylist.append(4)  # NOT atomic (can interleave with reads)

# 2. Dictionary updates (not atomic)
mydict = {}
mydict['key'] = value  # NOT atomic

# 3. Reference reassignment
obj = None
obj = MyClass()  # Might be atomic, but updates aren't

# Thread-safe alternative: Use queue.Queue
from queue import Queue
queue = Queue()
queue.put(item)  # Atomic operation
item = queue.get()  # Atomic operation
```

---

### Atomicity and Visibility

**Atomicity**: Operation completes without interruption (whole or nothing).

```python
# NOT atomic
counter += 1  # 3 CPU instructions, can be interrupted

# More atomic (still not guaranteed in Python)
with lock:
    counter += 1  # Lock ensures no interleaving

# Atomic operation (true atomicity in other languages)
counter.increment_atomic()  # Single CPU instruction for simple types
```

**Visibility**: Change in one thread is seen by other threads.

```python
# VISIBILITY PROBLEM
stop_flag = False  # Shared variable

def worker_thread():
    while not stop_flag:  # When does this see the flag change?
        do_work()

def main_thread():
    time.sleep(1)
    stop_flag = True  # Updated here

# Problem: worker_thread might not see the update
# (CPU cache coherence issue)

# FIX: Use volatile/lock
stop_flag = threading.Event()  # Thread-safe event

def worker_thread():
    while not stop_flag.is_set():
        do_work()

def main_thread():
    time.sleep(1)
    stop_flag.set()  # Guaranteed visibility
```

**Memory model**: Locks create "memory barriers" ensuring visibility.

```python
# Without lock - reordering possible
x = 0
done = False

# CPU might reorder:
done = True  # Stores first due to optimization
x = 100  # Stores second

# With lock - no reordering
lock = threading.Lock()
with lock:
    x = 0
    done = False
# Lock release ensures memory barrier
```

---

## 5.3 Synchronization Primitives (Python)

### Lock (Mutex)

**Lock**: Mutual exclusion - only one thread at a time can acquire.

```python
import threading

lock = threading.Lock()

# Acquire explicitly
lock.acquire()
try:
    # Critical section
    counter += 1
finally:
    lock.release()

# Or use context manager (preferred)
with lock:
    counter += 1  # Guaranteed to release even on exception
```

**Key methods**:
- `acquire(blocking=True, timeout=-1)`: Acquire lock, optionally with timeout
- `release()`: Release lock
- `locked()`: Check if currently locked

```python
# With timeout
if lock.acquire(timeout=1):
    try:
        print("Critical section")
    finally:
        lock.release()
else:
    print("Timeout - couldn't acquire lock")
```

**Use case**: Protecting shared mutable state

```python
class BankAccount:
    def __init__(self, balance):
        self.balance = balance
        self.lock = threading.Lock()
    
    def withdraw(self, amount):
        with self.lock:
            if self.balance >= amount:
                temp = self.balance
                temp -= amount
                # Simulate processing time (interleaving point)
                time.sleep(0.001)
                self.balance = temp
                return True
            return False
    
    def deposit(self, amount):
        with self.lock:
            self.balance += amount
            return True

# Without lock, concurrent withdraw/withdraw or deposit/withdraw
# could overdraw the account (race condition)
```

---

### RLock (Reentrant Lock)

**RLock**: Same thread can acquire multiple times.

```python
rlock = threading.RLock()

# Thread can acquire same lock multiple times
rlock.acquire()
rlock.acquire()  # OK - same thread
rlock.release()
rlock.release()  # Must release same number of times

# With context manager (tracks depth internally)
with rlock:
    with rlock:  # Same thread, OK
        print("Critical section")
```

**Use case**: Recursive functions on shared data

```python
class TreeNode:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None
        self.lock = threading.RLock()
    
    def sum_tree(self):
        with self.lock:
            total = self.value
            if self.left:
                # Recursive call - acquires same lock again
                total += self.left.sum_tree()
            if self.right:
                total += self.right.sum_tree()
            return total
        # Lock released here (after all nested releases)
```

**Why separate RLock?** Prevents deadlock when thread needs same lock recursively. Regular `Lock` would deadlock:

```python
lock = threading.Lock()

def recursive(n):
    with lock:
        if n > 0:
            recursive(n - 1)  # DEADLOCK - thread waits for same lock!
```

---

### Semaphore

**Semaphore**: Counter tracking available resources.

```python
semaphore = threading.Semaphore(3)  # 3 resources

# Acquire decrements counter
semaphore.acquire()  # count: 2
semaphore.acquire()  # count: 1
semaphore.acquire()  # count: 0
semaphore.acquire()  # BLOCKS - count is 0

# Release increments counter
semaphore.release()  # count: 1 - one waiting thread unblocks
```

**Use case**: Limiting concurrent access

```python
# Limit 5 concurrent database connections
db_semaphore = threading.Semaphore(5)

def query_database(sql):
    with db_semaphore:  # acquire()
        execute_query(sql)
        # release() automatic
    # If 5 threads already querying, 6th thread waits here

# Run many threads - at most 5 query simultaneously
for _ in range(20):
    threading.Thread(target=query_database, args=(query,)).start()
```

**BoundedSemaphore**: Prevents release from exceeding initial count

```python
# Regular semaphore - can release more than acquired (bug)
sem = threading.Semaphore(1)
sem.release()  # count: 2
sem.release()  # count: 3 - dangerous!

# BoundedSemaphore - prevents this
bsem = threading.BoundedSemaphore(1)
bsem.release()  # count: 2
bsem.release()  # ValueError - can't exceed initial count
```

---

### Condition Variable

**Condition Variable**: Signal-based synchronization (wait for condition).

```python
condition = threading.Condition(threading.Lock())

# Worker waits for condition
def worker():
    with condition:
        while not ready:  # Predicate
            condition.wait()  # Release lock and wait for signal
        # Lock re-acquired here
        do_work()

# Main thread signals when ready
def main():
    with condition:
        ready = True
        condition.notify_all()  # Wake up all waiting threads
```

**Key difference from simple lock**: Allows threads to sleep while waiting.

```python
# Without condition variable - BAD (busy polling)
def consumer():
    while True:
        with lock:
            if has_data():
                process_data()
                break
        # Without condition, must either spinlock or manually sleep
        time.sleep(0.01)

# With condition variable - GOOD (efficient)
def consumer():
    with condition:
        while not has_data():
            condition.wait()  # Sleeps until notified
        process_data()

def producer():
    with condition:
        add_data()
        condition.notify()  # Wake waiting consumer
```

**Use case: Producer-Consumer Queue**

```python
class BoundedQueue:
    def __init__(self, max_size):
        self.items = []
        self.max_size = max_size
        self.lock = threading.Lock()
        self.not_empty = threading.Condition(self.lock)
        self.not_full = threading.Condition(self.lock)
    
    def put(self, item):
        """Producer: add item, wait if full"""
        with self.not_full:
            while len(self.items) >= self.max_size:
                self.not_full.wait()  # Wait for space
            
            self.items.append(item)
            self.not_empty.notify()  # Signal waiting consumer
    
    def get(self):
        """Consumer: remove item, wait if empty"""
        with self.not_empty:
            while not self.items:
                self.not_empty.wait()  # Wait for data
            
            item = self.items.pop(0)
            self.not_full.notify()  # Signal waiting producer
            return item

# Usage
queue = BoundedQueue(max_size=5)

def producer():
    for i in range(100):
        queue.put(f"item-{i}")

def consumer():
    for _ in range(100):
        item = queue.get()
        print(f"Consumed {item}")

# Start threads
p = threading.Thread(target=producer)
c = threading.Thread(target=consumer)
p.start()
c.start()
p.join()
c.join()
```

---

### Event

**Event**: Simple flag-based synchronization.

```python
event = threading.Event()

# Thread waits until event is set
def worker():
    print("Waiting for event...")
    event.wait()  # Blocks here
    print("Event signaled!")

# Main thread signals
def main():
    time.sleep(1)
    event.set()  # Wake all waiting threads

# Usage
t = threading.Thread(target=worker)
t.start()
main()
t.join()
```

**Key methods**:
- `wait(timeout=None)`: Block until set or timeout
- `set()`: Set flag and wake all waiting threads
- `clear()`: Clear flag
- `is_set()`: Check if set

**Use case: Simple shutdown signal**

```python
class Worker:
    def __init__(self):
        self.shutdown_event = threading.Event()
    
    def run(self):
        while not self.shutdown_event.is_set():
            do_work()
            process_events()
    
    def stop(self):
        self.shutdown_event.set()

# Usage
worker = Worker()
thread = threading.Thread(target=worker.run)
thread.start()

time.sleep(10)
worker.stop()  # Signal shutdown
thread.join()
```

---

### Barrier

**Barrier**: Synchronization point where N threads must wait.

```python
barrier = threading.Barrier(3)  # Sync point for 3 threads

def worker(id):
    print(f"Worker {id} starting work")
    time.sleep(random.uniform(0.1, 1))  # Varying work duration
    
    print(f"Worker {id} reaching barrier")
    barrier.wait()  # All 3 threads must reach here
    
    print(f"Worker {id} past barrier")  # All threads proceed together

for i in range(3):
    threading.Thread(target=worker, args=(i,)).start()

# Output:
# Worker 0 starting work
# Worker 1 starting work
# Worker 2 starting work
# (different times due to sleep)
# Worker 2 reaching barrier
# Worker 0 reaching barrier
# Worker 1 reaching barrier
# Worker 0 past barrier
# Worker 1 past barrier
# Worker 2 past barrier
# (all proceed together)
```

**Use case: Synchronized wave execution**

```python
class ParallelComputation:
    def __init__(self, num_workers, num_phases):
        self.num_workers = num_workers
        self.num_phases = num_phases
        self.barriers = [threading.Barrier(num_workers) 
                         for _ in range(num_phases)]
    
    def run_phase(self, worker_id, phase):
        do_computation(worker_id, phase)
        self.barriers[phase].wait()  # Sync before next phase
    
    def run_worker(self, worker_id):
        for phase in range(self.num_phases):
            self.run_phase(worker_id, phase)
```

---

## 5.4 The GIL — Deep Dive

### What is the GIL?

**GIL (Global Interpreter Lock)**: Mutex protecting CPython's object reference counts.

CPython uses reference counting for garbage collection:

```python
import sys

obj = []
print(sys.getrefcount(obj))  # How many references exist?

obj2 = obj
print(sys.getrefcount(obj))  # Incremented

del obj2
print(sys.getrefcount(obj))  # Decremented
```

**Problem**: Reference count is not thread-safe. Without GIL:

```python
# Two threads modifying refcount simultaneously
# T1 reads refcount (=2), increments to 3
# T2 reads refcount (=2), increments to 3 (should be 4!)
# Lost update - memory leak or premature deallocation

obj = []
# T1: obj2 = obj
# T2: obj3 = obj
# Both threads read refcount=1, write refcount=2
# Should be 3!
```

**Solution**: Single lock protecting all object mutations at interpreter level = GIL.

```python
# Conceptual CPython threading model
class Interpreter:
    def __init__(self):
        self.gil = Lock()  # Global Interpreter Lock
        self.objects = {}  # All Python objects
    
    def execute_bytecode(self, thread):
        with self.gil:  # Only one thread at a time
            # Execute Python bytecode
            # Modify objects (safe - no other thread)
            opcode()
            opcode()
            opcode()
            # Release Gil periodically (every ~5ms)
```

### Why GIL Exists (CPython Architecture)

**Reference counting**: Every object tracks `refcount`.

```c
// CPython internals (simplified)
typedef struct {
    int refcount;      // Number of references
    PyTypeObject *ob_type;
    // ... object data
} PyObject;

// When accessing object:
#define Py_INCREF(op) ((op)->ob_refcount++)  // NOT thread-safe!
#define Py_DECREF(op) {
    --(op)->ob_refcount;
    if ((op)->ob_refcount == 0)
        dealloc(op);  // Deallocate when refcount reaches 0
}
```

**Why not just put a lock on each object?**

1. Massive overhead (lock per object)
2. Deadlock risk (locking order)
3. Fine-grained locking doesn't help CPU-bound (locks contend)

**So**: Single GIL is simpler, worse for parallelism but better for single-threaded performance.

### What the GIL Blocks (CPU-bound)

**GIL blocks**: Python bytecode execution.

```python
# This holds GIL entire time - blocks other threads
def cpu_intensive():
    total = 0
    for i in range(1_000_000_000):
        total += i
    return total

# Timeline with 2 threads
Time:  0ms   100ms   200ms   300ms   400ms
T1:    [========CPU========]
T2:    (waiting)               [========CPU========]
       (GIL held by T1)
```

**GIL releases** during I/O operations.

```python
# This releases GIL during network wait
def network_task():
    response = requests.get("https://api.example.com")
    return response.json()

# Timeline with 2 threads
Time:  0ms   100ms   200ms   300ms   400ms
T1:    [NET   ]------(waiting for response, GIL released)-----[]
T2:    (waiting)[NET   ]------(waiting for response, GIL released)-----[]
                (can run while T1 waits)
```

**Why?** I/O is done by OS, doesn't need GIL. Python releases GIL:

```c
// In C code for network read
Py_BEGIN_ALLOW_THREADS  // Release GIL
result = read(socket_fd, buffer, buffer_len);  // Blocked on OS
Py_END_ALLOW_THREADS  // Re-acquire GIL

// While GIL released, other threads can run!
```

### GIL Timeline Diagram

```
CPU-BOUND (Threading - NO speedup):
Time:  0ms   10ms  20ms  30ms  40ms  50ms
T1:    [===CPU===]           [===CPU===]
T2:              [===CPU===]             [===CPU===]
Queue: T1(GIL)T2(blocked)T1(wait)T2(GIL)T1(blocked)T2(wait)
Result: Serial execution, actual CPU usage ~50%

IO-BOUND (Threading - SPEEDUP):
Time:  0ms   10ms  20ms  30ms  40ms  50ms
T1:    [IO]             (waiting, GIL released)
T2:      [IO]           (waiting, GIL released)
      T1 handles IO, releases GIL so T2 can handle IO concurrently
Result: Parallel I/O, actual throughput much higher

CPU-BOUND (Multiprocessing - SPEEDUP):
Time:  0ms   10ms  20ms  30ms  40ms  50ms
P1:    [===CPU=========]
P2:    [===CPU=========]
     Both processes have own interpreter, own GIL
Result: True parallelism, 2x speedup on dual-core
```

### Workings Around the GIL

**Option 1: Multiprocessing** (separate interpreter per process)

```python
from multiprocessing import Pool

def cpu_task(n):
    total = 0
    for i in range(n):
        total += i
    return total

# Each process has own GIL - true parallelism
with Pool(processes=4) as pool:
    results = pool.map(cpu_task, [100000000] * 4)
```

**Option 2: C extensions** (release GIL in C code)

```python
# Example: NumPy (C-implemented)
import numpy as np

a = np.random.random(1_000_000)
b = np.random.random(1_000_000)

# This releases GIL during computation
c = np.dot(a, b)  # Matrix multiplication in C, GIL released

# Can run alongside other threads!
```

**Option 3: Subinterpreters** (Python 3.10+, experimental)

```python
# Multiple interpreters can run in parallel (if no shared objects)
# Experimental in Python 3.11
# See PEP 554, PEP 666
```

**Option 4: Alternative Python implementations**

- **Jython**: Runs on JVM (uses Java threads, no GIL)
- **IronPython**: Runs on .NET
- **PyPy**: JIT compiler, still has GIL but can be removed

### Common GIL Misconceptions

1. **"Threading is useless in Python"** — NO. Threading helps I/O-bound tasks.
2. **"GIL means no parallelism"** — Misleading. No CPU parallelism, but I/O parallelism works.
3. **"asyncio is better than threading"** — Context-dependent. asyncio better for many concurrent connections, threading simpler for moderate scenarios.
4. **"Removing GIL would make threading always better"** — NO. Single-threaded still faster (no context switch overhead).
5. **"GIL is a CPython bug"** — NO. It's a reasonable design choice for a garbage-collected dynamic language.

---

## 5.5 Python Threading

### threading Module Basics

```python
import threading
import time

def worker(name, duration):
    print(f"{name} started")
    time.sleep(duration)
    print(f"{name} finished")

# Create thread
t = threading.Thread(target=worker, args=("Worker-1", 2))

# Start thread (non-blocking)
t.start()

# Wait for thread to complete
t.join()

print("Main thread finished")
```

**Thread states**:
- Not started: `Thread` object created, not invoked
- Running: `start()` called, executing
- Finished: Function returns or exception raised
- Daemon: Runs in background, doesn't block program exit

```python
# Daemon thread - exits when main thread exits
t = threading.Thread(target=worker)
t.daemon = True  # Or: threads.daemon = True after creation
t.start()

# Timeout on join
t.join(timeout=5)  # Wait max 5 seconds, then return
if t.is_alive():
    print("Thread still running")
```

### Thread-Safe Data Structures

**Problem**: Most Python data structures are not thread-safe.

```python
# UNSAFE
shared_list = [1, 2, 3]

def append_thread():
    for i in range(1000):
        shared_list.append(i)  # Race condition

def pop_thread():
    for i in range(1000):
        try:
            shared_list.pop(0)  # Can race
        except IndexError:
            pass  # List might be empty
```

**Solution: queue.Queue** (thread-safe FIFO queue)

```python
from queue import Queue
import threading

queue = Queue(maxsize=10)  # Bounded queue

def producer():
    for i in range(100):
        queue.put(f"item-{i}")  # Atomic, thread-safe

def consumer():
    while True:
        item = queue.get()  # Atomic, blocks if empty
        print(f"Consumed {item}")
        queue.task_done()  # Mark item processed

# Run producer and consumer in separate threads
p = threading.Thread(target=producer)
c = threading.Thread(target=consumer)
p.start()
c.start()
p.join()
queue.join()  # Wait for all items processed
c.join()
```

**Other thread-safe structures**:

```python
from queue import Queue, LifoQueue, PriorityQueue
from collections import deque
import threading

# Queue.Queue - thread-safe FIFO
fifo = Queue()

# LifoQueue - thread-safe LIFO (stack)
lifo = LifoQueue()

# PriorityQueue - ordered by priority
pq = PriorityQueue()
pq.put((1, "low priority"))
pq.put((0, "high priority"))
priority, item = pq.get()  # Gets (0, "high priority")

# deque - NOT thread-safe
dq = deque()
# Manual locking needed
```

### ThreadPoolExecutor

**ThreadPoolExecutor**: Manages pool of worker threads.

```python
from concurrent.futures import ThreadPoolExecutor
import time

def task(n):
    print(f"Task {n} starting")
    time.sleep(2)
    print(f"Task {n} finished")
    return n * 2

# Create pool with 4 worker threads
with ThreadPoolExecutor(max_workers=4) as executor:
    # Submit tasks
    future1 = executor.submit(task, 1)
    future2 = executor.submit(task, 2)
    
    # Get result (blocks until ready)
    print(f"Result 1: {future1.result()}")  # Waits for task to complete
    print(f"Result 2: {future2.result()}")

# Pool automatically shuts down (all threads joined)
```

**Map interface** (more convenient):

```python
with ThreadPoolExecutor(max_workers=4) as executor:
    # Apply function to each item using thread pool
    results = executor.map(task, [1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
    
    # Results iterator maintains order
    for result in results:
        print(f"Got: {result}")
```

**Error handling**:

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def task(n):
    if n < 0:
        raise ValueError(f"Negative: {n}")
    return n * 2

with ThreadPoolExecutor(max_workers=4) as executor:
    futures = [executor.submit(task, x) for x in [-1, 2, 3, 4]]
    
    # Option 1: as_completed (returns futures as they finish)
    for future in as_completed(futures):
        try:
            result = future.result()
            print(f"Result: {result}")
        except ValueError as e:
            print(f"Error: {e}")
    
    # Option 2: map (propagates exceptions)
    try:
        for result in executor.map(task, [-1, 2, 3]):
            print(result)
    except ValueError as e:
        print(f"Caught: {e}")
```

### Full Example: Concurrent HTTP Requests

```python
import threading
import time
from concurrent.futures import ThreadPoolExecutor
import requests
from typing import List, Dict
import statistics

URLs = [
    "https://httpbin.org/delay/1",
    "https://httpbin.org/delay/2",
    "https://httpbin.org/delay/1",
    "https://httpbin.org/delay/1",
    "https://httpbin.org/delay/1",
]

def fetch_url(url: str) -> Dict:
    """Fetch URL and return result with timing."""
    start = time.time()
    try:
        response = requests.get(url, timeout=5)
        elapsed = time.time() - start
        return {
            "url": url,
            "status": response.status_code,
            "size": len(response.content),
            "time": elapsed,
            "error": None
        }
    except Exception as e:
        elapsed = time.time() - start
        return {
            "url": url,
            "status": None,
            "size": None,
            "time": elapsed,
            "error": str(e)
        }

def fetch_sequential():
    """Naive sequential approach."""
    start = time.time()
    results = [fetch_url(url) for url in URLs]
    total_time = time.time() - start
    
    return results, total_time

def fetch_threaded(max_workers=4):
    """Concurrent with ThreadPoolExecutor."""
    start = time.time()
    
    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        results = list(executor.map(fetch_url, URLs))
    
    total_time = time.time() - start
    return results, total_time

if __name__ == "__main__":
    print("Sequential fetching:")
    results_seq, time_seq = fetch_sequential()
    print(f"Total time: {time_seq:.2f}s")
    for r in results_seq:
        print(f"  {r['url']}: {r['time']:.2f}s")
    
    print("\nThreaded fetching (4 workers):")
    results_thread, time_thread = fetch_threaded(max_workers=4)
    print(f"Total time: {time_thread:.2f}s")
    for r in results_thread:
        print(f"  {r['url']}: {r['time']:.2f}s")
    
    print(f"\nSpeedup: {time_seq / time_thread:.1f}x")
    # Sequential: ~5 seconds (1+2+1+1+1)
    # Threaded: ~2 seconds (max concurrent time, GIL released for I/O)
    # Speedup: ~2.5x
```

### When Threading Helps vs Hurts

**Helps**:
- I/O-bound with multiple concurrent operations
- Network requests (GIL released during socket wait)
- File I/O (GIL released during disk wait)
- Database queries

**Hurts**:
- CPU-bound tasks (GIL serializes)
- Context switch overhead dominates for simple ops
- Synchronization complexity

---

## 5.6 Python Multiprocessing

### multiprocessing Module

**Motivation**: Spawn separate Python interpreters (each with own GIL).

```python
from multiprocessing import Process
import os

def worker(name):
    print(f"Worker {name} running in PID {os.getpid()}")
    time.sleep(2)
    print(f"Worker {name} done")

if __name__ == '__main__':  # Required on Windows
    # Spawn separate process
    p = Process(target=worker, args=("A",))
    p.start()
    
    print(f"Main process PID: {os.getpid()}")
    
    p.join()  # Wait for process
```

**Why `if __name__ == '__main__'`?** On Windows and macOS, multiprocessing spawns by importing module, which would recursively spawn processes.

### IPC (Inter-Process Communication)

**Queue** (FIFO):

```python
from multiprocessing import Process, Queue

def producer(q):
    for i in range(10):
        q.put(f"item-{i}")

def consumer(q):
    while True:
        item = q.get()
        if item is None:  # Sentinel
            break
        print(f"Consumed {item}")

if __name__ == '__main__':
    q = Queue()
    
    p = Process(target=producer, args=(q,))
    c = Process(target=consumer, args=(q,))
    
    p.start()
    c.start()
    
    p.join()
    q.put(None)  # Signal consumer to stop
    c.join()
```

**Pipe** (bidirectional):

```python
from multiprocessing import Process, Pipe

def receiver(conn):
    while True:
        msg = conn.recv()
        print(f"Received: {msg}")
        if msg == "stop":
            break

if __name__ == '__main__':
    parent_conn, child_conn = Pipe()
    
    p = Process(target=receiver, args=(child_conn,))
    p.start()
    
    parent_conn.send("hello")
    parent_conn.send("world")
    parent_conn.send("stop")
    
    p.join()
```

**Shared Memory**:

```python
from multiprocessing import Process, Value, Array
import time

def increment(counter):
    # counter is Value('i', 0) - shared integer
    with counter.get_lock():
        for _ in range(1_000_000):
            counter.value += 1

if __name__ == '__main__':
    counter = Value('i', 0)  # 'i' = integer
    
    p1 = Process(target=increment, args=(counter,))
    p2 = Process(target=increment, args=(counter,))
    
    p1.start()
    p2.start()
    p1.join()
    p2.join()
    
    print(f"Counter: {counter.value}")  # 2,000,000
```

### ProcessPoolExecutor

```python
from concurrent.futures import ProcessPoolExecutor
import time

def cpu_task(n):
    """CPU-intensive task."""
    total = 0
    for i in range(n):
        total += i
    return total

if __name__ == '__main__':
    start = time.time()
    
    # Process pool for CPU-bound work
    with ProcessPoolExecutor(max_workers=4) as executor:
        # Each process runs on separate core
        results = list(executor.map(cpu_task, 
                                   [50_000_000] * 4))
    
    elapsed = time.time() - start
    print(f"Time: {elapsed:.2f}s")  # ~2s on 4-core (not ~8s)
```

**Serialization overhead**:

```python
# When passing objects to process, they're pickled
from multiprocessing import Process
import pickle

class MyClass:
    def __init__(self, data):
        self.data = data

def process_obj(obj):
    return obj.data * 2

if __name__ == '__main__':
    obj = MyClass([1, 2, 3, 4, 5])
    
    # Object pickled -> sent to child -> unpickled
    # This overhead can dominate for small objects!
    
    p = Process(target=process_obj, args=(obj,))
    p.start()
    p.join()
    
    # Better: pass primitive data
    p = Process(target=lambda x: x * 2, args=([1,2,3],))
```

### Full Example: Parallel Data Processing

```python
from multiprocessing import Pool
import time
from typing import List

def is_prime(n: int) -> int:
    """Check if n is prime. CPU-bound operation."""
    if n < 2:
        return 0
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return 0
    return 1

def process_batch(batch: List[int]) -> int:
    """Count primes in batch."""
    return sum(is_prime(n) for n in batch)

if __name__ == '__main__':
    # Generate large dataset
    numbers = list(range(100_000, 200_000))
    chunk_size = len(numbers) // 4
    batches = [numbers[i:i+chunk_size] 
               for i in range(0, len(numbers), chunk_size)]
    
    # Sequential
    start = time.time()
    total_seq = sum(process_batch(batch) for batch in batches)
    time_seq = time.time() - start
    
    # Parallel (4 processes)
    start = time.time()
    with Pool(processes=4) as pool:
        results = pool.map(process_batch, batches)
    total_par = sum(results)
    time_par = time.time() - start
    
    print(f"Sequential: {time_seq:.2f}s, found {total_seq} primes")
    print(f"Parallel:   {time_par:.2f}s, found {total_par} primes")
    print(f"Speedup:    {time_seq / time_par:.2f}x")
    # Speedup should be ~3-3.5x on 4 cores (some overhead)
```

---

## 5.7 Python asyncio — Internals

### Coroutines and async/await

**Coroutine**: Function that can suspend and resume.

```python
# Generator-based coroutine (old style, still works)
def generator_coroutine():
    result = yield from some_async_op()  # Suspend here
    return result

# async/await coroutine (modern, preferred)
async def async_coroutine():
    result = await some_async_op()  # Suspend here
    return result

# Can't call async function directly - must use event loop
coro = async_coroutine()  # Returns coroutine object, doesn't execute
# Must run: asyncio.run(coro)
```

**await**: Yields control back to event loop.

```python
async def main():
    print("start")
    await asyncio.sleep(1)  # Yield control for 1 second
    print("end")  # Resumes after await completes

# Without await, function doesn't actually wait
async def bad():
    asyncio.sleep(1)  # This returns immediately, no yield!
    return "bad"  # Might print before sleep finishes
```

### Event Loop Internals

Event loop = single-threaded executor with selector-based I/O.

```python
# Pseudocode: Event loop internals
class EventLoop:
    def __init__(self):
        self.tasks = deque()  # Queue of ready tasks
        self.selector = select.epoll()  # OS I/O multiplexer
        self.fd_to_task = {}  # Map FD to task waiting on it
    
    def run_until_complete(self, main_task):
        """Run until main task completes."""
        self.tasks.append(main_task)
        
        while self.tasks or self.fd_to_task:
            # Step 1: Run all ready tasks until they await
            while self.tasks:
                task = self.tasks.popleft()
                try:
                    task.run()  # Run until it yields at await
                except StopIteration:
                    pass  # Task done
            
            # Step 2: Wait for I/O (blocks briefly)
            if self.fd_to_task:
                ready = self.selector.poll(timeout=0.1)
                for fd, event in ready:
                    task = self.fd_to_task.pop(fd)
                    self.tasks.append(task)  # Make ready again
    
    def register_io(self, fd, task):
        """Task wants to wait on I/O."""
        self.fd_to_task[fd] = task

# Real asyncio is more complex (handles priorities, exceptions, etc.)
# but conceptually this is how it works
```

### Task Scheduling

```python
import asyncio

async def task_a():
    print("A: start")
    await asyncio.sleep(1)  # Yields
    print("A: end")

async def task_b():
    print("B: start")
    await asyncio.sleep(0.5)  # Yields
    print("B: end")

async def main():
    # Sequential execution
    await task_a()  # Run A, wait for it
    await task_b()  # Then run B
    # Total: 1.5 seconds

asyncio.run(main())

# Better: concurrent execution
async def main_concurrent():
    # Create tasks (start them)
    t1 = asyncio.create_task(task_a())
    t2 = asyncio.create_task(task_b())
    
    # Wait for both
    await asyncio.gather(t1, t2)
    # Total: 1 second (both run concurrently)

asyncio.run(main_concurrent())
```

**Timeline**:
```
Sequential (await):
T=0.0s: A starts
T=1.0s: A yields -----| (sleeps)
        B starts
T=1.5s: B yields --| (sleeps)
T=1.5s: Both done

Concurrent (gather):
T=0.0s: A starts, B starts
T=0.5s: B yields -----| (sleeps)
T=1.0s: A yields ---------| (sleeps), both done
```

### Core asyncio Patterns

**asyncio.gather** — Run multiple tasks concurrently:

```python
import asyncio

async def fetch(url, delay):
    await asyncio.sleep(delay)
    return f"Result from {url}"

async def main():
    # Start all tasks, wait for all
    results = await asyncio.gather(
        fetch("url1", 1),
        fetch("url2", 2),
        fetch("url3", 1),
    )
    print(results)  # Takes ~2 seconds (max of delays)

asyncio.run(main())
```

**asyncio.wait** — Wait for first N tasks:

```python
async def main():
    tasks = {
        asyncio.create_task(fetch("url1", 1)),
        asyncio.create_task(fetch("url2", 2)),
        asyncio.create_task(fetch("url3", 1)),
    }
    
    # Wait for first to complete
    done, pending = await asyncio.wait(tasks, 
                                      return_when=asyncio.FIRST_COMPLETED)
    print(f"Done: {done}")
    print(f"Pending: {pending}")  # Still running
    
    # Wait for all to complete
    done, pending = await asyncio.wait(tasks,
                                      return_when=asyncio.ALL_COMPLETED)

asyncio.run(main())
```

**asyncio.create_task** — Schedule coroutine:

```python
async def background_task():
    while True:
        await asyncio.sleep(1)
        print("Background work")

async def main():
    # Start task (doesn't wait)
    task = asyncio.create_task(background_task())
    
    # Do other work
    for i in range(5):
        print(f"Main work {i}")
        await asyncio.sleep(0.5)
    
    # Cancel background task
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("Background task cancelled")

asyncio.run(main())
```

### Full Example: Concurrent API Calls

```python
import asyncio
import aiohttp
import time
from typing import List

async def fetch_url(session: aiohttp.ClientSession, 
                   url: str) -> tuple:
    """Fetch URL using async HTTP client."""
    try:
        start = time.time()
        async with session.get(url, timeout=aiohttp.ClientTimeout(total=5)) as resp:
            elapsed = time.time() - start
            content = await resp.text()
            return (url, resp.status, len(content), elapsed, None)
    except Exception as e:
        elapsed = time.time() - start
        return (url, None, None, elapsed, str(e))

async def fetch_urls(urls: List[str]) -> None:
    """Fetch multiple URLs concurrently."""
    start = time.time()
    
    # Create single session for all requests
    async with aiohttp.ClientSession() as session:
        # Start all requests concurrently
        tasks = [fetch_url(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
    
    total_time = time.time() - start
    
    print(f"Fetched {len(urls)} URLs in {total_time:.2f}s")
    for url, status, size, elapsed, error in results:
        if error:
            print(f"  {url}: ERROR - {error}")
        else:
            print(f"  {url}: {status} ({size} bytes, {elapsed:.2f}s)")

if __name__ == "__main__":
    urls = [
        "https://httpbin.org/delay/1",
        "https://httpbin.org/delay/2",
        "https://httpbin.org/delay/1",
        "https://httpbin.org/uuid",
        "https://httpbin.org/user-agent",
    ]
    
    asyncio.run(fetch_urls(urls))
    # Runs in ~2 seconds (concurrent, not 1+2+1+... sequential)
```

---

## 5.8 Async vs Threading vs Multiprocessing Decision Matrix

| Workload | Best Choice | Why | Code Complexity |
|----------|-------------|-----|-----------------|
| **I/O-bound, many concurrent ops (100+)** | asyncio | Single thread, no context switching, efficient selector-based I/O | Medium (async/await syntax) |
| **I/O-bound, few concurrent ops (<20)** | threading | Simpler code, acceptable GIL for I/O | Low (straightforward) |
| **CPU-bound** | multiprocessing | Each process has own GIL, true parallelism | Medium (IPC complexity) |
| **Mixed I/O + CPU** | asyncio + ProcessPoolExecutor | Run I/O concurrently, CPU tasks in separate processes | High (both async + multiprocessing) |
| **Simple sequential script** | None (sync) | No concurrency needed | Low |

### Detailed Comparison

**asyncio**:
```python
# Pros:
# - Single thread, no context switching cost
# - Efficient for thousands of concurrent I/O
# - Low memory per task (~KB)

# Cons:
# - Blocking operation stalls all tasks
# - Requires async all the way (async libraries)
# - Complex mental model
# - Cannot use regular blocking libraries

async def benchmark():
    # 1000 concurrent requests in ~1 second
    tasks = [fetch_url(url) for url in urls]
    await asyncio.gather(*tasks)
```

**threading**:
```python
# Pros:
# - Simpler to understand
# - Can use blocking libraries (requests)
# - Good for moderate concurrency (10-100)

# Cons:
# - Context switching overhead
# - GIL contention increases with thread count
# - Synchronization complexity

def benchmark():
    # 100 concurrent requests in reasonable time
    with ThreadPoolExecutor(max_workers=10) as ex:
        ex.map(fetch_url, urls)
```

**multiprocessing**:
```python
# Pros:
# - True parallelism, no GIL
# - Can use all cores
# - Crash isolation

# Cons:
# - High memory per process (>10MB)
# - Startup overhead
# - IPC complexity
# - Only for CPU-bound

def benchmark():
    # 4 CPU-intensive tasks on 4 cores
    with ProcessPoolExecutor(max_workers=4) as ex:
        ex.map(cpu_task, [large_dataset] * 4)
```

### Decision Flowchart

```
Is task I/O-bound?
├─ YES
│  ├─ Many concurrent (100+)?
│  │  └─ YES → asyncio
│  └─ Few concurrent (<20)?
│     └─ YES → threading
└─ NO (CPU-bound)
   └─ multiprocessing

Special cases:
- Mixed: asyncio + ProcessPoolExecutor
- Unknown: Start with threading, scale to asyncio
```

---

## 5.9 FastAPI Concurrency Model

### Is FastAPI Concurrent?

**YES** — FastAPI handles requests concurrently.

**Is FastAPI parallel?**

**DEPENDS** — Depends on deployment:
- Single worker, async endpoints: Concurrent, not parallel
- Multiple workers (gunicorn): Both concurrent and parallel

### How FastAPI Handles Requests

**Async endpoint**:

```python
from fastapi import FastAPI
import asyncio

app = FastAPI()

@app.get("/fast")
async def fast_endpoint():
    await asyncio.sleep(1)  # I/O operation
    return {"status": "done"}

# Multiple requests handled concurrently
# uvicorn event loop schedules multiple requests
# Total time: max(request_durations), not sum
```

**Sync endpoint**:

```python
@app.get("/slow")
def slow_endpoint():
    time.sleep(1)  # Blocking operation
    return {"status": "done"}

# uvicorn runs sync endpoints in thread pool
# Multiple requests handled via threading
# Still concurrent but with thread overhead
```

**Key difference**:
- Async: Single thread, all requests share one event loop
- Sync: Thread pool, each request on separate thread

### uvicorn Event Loop

**Single-worker uvicorn** (default):

```
    Client requests
         │
         ↓
    ┌─────────────┐
    │ Async Event │  Single thread
    │    Loop     │  Handles multiple requests
    │             │
    └─────────────┘
    
Request 1: [GET /fast] → await I/O → other request runs
Request 2: [GET /api]  → await DB  → other request runs
```

**Multi-worker gunicorn + uvicorn**:

```
    Client requests
         │
    ┌────┴────┐
    ↓         ↓
┌─────────┐ ┌─────────┐
│Worker 1 │ │Worker 2 │  Multiple processes
│ Event   │ │ Event   │  True parallelism
│ Loop    │ │ Loop    │  on multi-core
└─────────┘ └─────────┘
```

### FastAPI Request Lifecycle

1. Request arrives at uvicorn
2. If endpoint is `async def`: Task created in event loop
3. If endpoint is `def`: Submitted to thread pool
4. Endpoint executes
5. Response sent back
6. Next request can start (concurrent)

```python
from fastapi import FastAPI
import asyncio
import time

app = FastAPI()

@app.get("/async")
async def async_endpoint():
    # Runs in event loop
    await asyncio.sleep(1)  # Yields control
    return {"type": "async"}

@app.get("/sync")
def sync_endpoint():
    # Runs in thread pool
    time.sleep(1)  # Blocks thread, but others can run
    return {"type": "sync"}

@app.get("/cpu")
def cpu_endpoint():
    # Blocking computation in thread
    total = sum(range(100_000_000))
    return {"total": total}

# Concurrent behavior
# Multiple /async requests: ~1s (all concurrent in event loop)
# Multiple /sync requests: ~1s (all concurrent via thread pool)
# /async + /sync mix: ~1s (both concurrent)
# /cpu in parallel instances: True parallelism with gunicorn
```

### When to Use async def vs def

```python
@app.get("/api/users")
async def get_users():
    """Use async def:
    - Database queries (async drivers)
    - HTTP calls (aiohttp)
    - Third-party async APIs
    - No CPU-intensive computation
    """
    users = await db.query("SELECT * FROM users")
    return users

@app.get("/compute")
def compute():
    """Use def:
    - CPU-intensive work (can't be interleaved)
    - Blocking libraries (requests, psycopg2)
    - Simple logic (no benefit to async)
    """
    result = expensive_computation()
    return result
```

**Anti-pattern**:

```python
# BAD - Blocking call in async context
@app.get("/bad")
async def bad_endpoint():
    response = requests.get("https://...")  # Blocks event loop!
    return response.json()

# GOOD - Use async HTTP client
@app.get("/good")
async def good_endpoint():
    async with aiohttp.ClientSession() as session:
        async with session.get("https://...") as resp:
            return await resp.json()

# OR use def and let uvicorn thread it
@app.get("/alternative")
def alternative_endpoint():
    response = requests.get("https://...")  # OK in thread
    return response.json()
```

### Common Mistakes

**Mistake 1: Mixing sync and async without understanding**

```python
# PERFORMANCE TRAP
@app.get("/slow")
async def slow_endpoint():
    # Awaiting fast operations wastes time
    await asyncio.sleep(0)  # Unnecessary yield
    # Just do sync work
    return result

# Better
@app.get("/fast")
def fast_endpoint():
    return result  # No overhead
```

**Mistake 2: Blocking in async**

```python
# BAD - Stalls entire event loop
@app.get("/block")
async def block_endpoint():
    time.sleep(1)  # While this sleeps, NO OTHER REQUESTS PROCESS
    return {"blocked": True}

# GOOD
@app.get("/nonblock")
async def nonblock_endpoint():
    await asyncio.sleep(1)  # Other requests can run
    return {"nonblocking": True}
```

**Mistake 3: CPU-bound in async**

```python
# BAD - CPU-bound doesn't yield
@app.get("/cpu")
async def cpu_endpoint():
    total = sum(range(1_000_000_000))  # No awaits, stalls loop
    return {"total": total}

# GOOD - Offload to executor
import asyncio
from concurrent.futures import ThreadPoolExecutor

@app.get("/cpu_good")
async def cpu_endpoint_good():
    loop = asyncio.get_event_loop()
    # Run CPU task in thread pool executor
    total = await loop.run_in_executor(None, 
                                      lambda: sum(range(1_000_000_000)))
    return {"total": total}
```

---

## 5.10 Async Database Drivers

### How Async Drivers Work

**Async driver** (e.g., asyncpg):

```python
import asyncpg

async def fetch_user(user_id):
    # 1. Connection uses non-blocking socket
    conn = await asyncpg.connect('postgresql://localhost/db')
    
    # 2. Query sent without blocking
    row = await conn.fetchrow('SELECT * FROM users WHERE id = $1', user_id)
    
    # 3. Event loop waits for response (no thread blocked)
    # Other requests can run while this awaits response
    
    await conn.close()
    return row

# Multiple concurrent queries in single thread
# asyncio.gather(fetch_user(1), fetch_user(2), ...)
```

**Timeline**:
```
asyncpg (async, non-blocking):
T=0ms:  Q1: send query ─┐
T=1ms:  Q2: send query  ├─ Event loop waits for both concurrently
T=50ms: Q1: response ◄──┘
T=60ms: Q2: response ◄──┘
Total: ~60ms

Sequential query (blocking):
T=0ms:   Q1: send & wait for response
T=50ms:  Q1: response
T=50ms:  Q2: send & wait for response
T=100ms: Q2: response
Total: ~100ms
```

### Why You Can't Use psycopg2 in async

**psycopg2**: Blocking driver (pure Python + C).

```python
import psycopg2
from fastapi import FastAPI

app = FastAPI()

# DO NOT DO THIS:
async def bad_query():
    conn = psycopg2.connect('dbname=test')  # BLOCKS
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM data")    # BLOCKS
    result = cursor.fetchall()              # BLOCKS
    # While this runs, entire FastAPI event loop stalls!
    # No other requests can execute
```

**Why?** psycopg2 uses blocking sockets, doesn't release GIL effectively for I/O.

**Workaround 1: Use sync endpoint**

```python
@app.get("/data")
def get_data():  # Use 'def', not 'async def'
    # uvicorn runs this in thread pool
    # Other requests can run in main event loop
    conn = psycopg2.connect('...')
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM data")
    return cursor.fetchall()
```

**Workaround 2: Run in executor**

```python
@app.get("/data")
async def get_data():
    loop = asyncio.get_event_loop()
    # Run blocking operation in thread pool
    result = await loop.run_in_executor(None, blocking_db_query)
    return result

def blocking_db_query():
    conn = psycopg2.connect('...')
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM data")
    return cursor.fetchall()
```

**Better: Use async driver**

```python
import asyncpg
from fastapi import FastAPI

app = FastAPI()

@app.get("/data")
async def get_data():
    # asyncpg doesn't block
    # Event loop efficiently multiplexes concurrent queries
    pool = await asyncpg.create_pool('postgresql://localhost/db')
    async with pool.acquire() as conn:
        rows = await conn.fetch("SELECT * FROM data")
    return rows
```

### Connection Pooling in Async

**Async connection pool**:

```python
import asyncpg
from fastapi import FastAPI

app = FastAPI()

class Database:
    def __init__(self):
        self.pool = None
    
    async def connect(self):
        # Create pool once at startup
        self.pool = await asyncpg.create_pool(
            'postgresql://localhost/db',
            min_size=10,      # Min connections in pool
            max_size=20,      # Max connections in pool
        )
    
    async def disconnect(self):
        await self.pool.close()
    
    async def query(self, sql, *args):
        async with self.pool.acquire() as conn:
            return await conn.fetch(sql, *args)

db = Database()

@app.on_event("startup")
async def startup():
    await db.connect()

@app.on_event("shutdown")
async def shutdown():
    await db.disconnect()

@app.get("/users")
async def get_users():
    return await db.query("SELECT * FROM users")

# Pool ensures:
# - Connections reused (not recreated per request)
# - Max 20 concurrent queries
# - Min 10 pre-allocated for fast response
```

---

## 5.11 Concurrency Design Patterns

### Producer-Consumer with asyncio.Queue

```python
import asyncio
import random
import time

async def producer(queue: asyncio.Queue, id: int):
    """Produce items and put in queue."""
    for i in range(5):
        await asyncio.sleep(random.uniform(0.1, 0.5))  # Simulate work
        item = f"Item-{id}-{i}"
        await queue.put(item)  # Add to queue
        print(f"[Producer {id}] Produced {item}")

async def consumer(queue: asyncio.Queue, id: int):
    """Consume items from queue."""
    while True:
        item = await queue.get()  # Get from queue (wait if empty)
        try:
            await asyncio.sleep(random.uniform(0.1, 1))  # Simulate processing
            print(f"[Consumer {id}] Consumed {item}")
        finally:
            queue.task_done()  # Mark as processed

async def main():
    queue = asyncio.Queue(maxsize=4)  # Bounded queue
    
    # Start producers
    producers = [asyncio.create_task(producer(queue, i)) 
                 for i in range(2)]
    
    # Start consumers
    consumers = [asyncio.create_task(consumer(queue, i)) 
                 for i in range(3)]
    
    # Wait for producers to finish
    await asyncio.gather(*producers)
    
    # Wait for queue to drain
    await queue.join()
    
    # Cancel consumers
    for c in consumers:
        c.cancel()

asyncio.run(main())

# Output shows coordinated production/consumption
```

### Worker Pool Pattern

```python
import asyncio
from typing import Callable, Any, List

class AsyncWorkerPool:
    def __init__(self, num_workers: int, worker_func: Callable):
        self.num_workers = num_workers
        self.worker_func = worker_func
        self.task_queue = asyncio.Queue()
        self.result_queue = asyncio.Queue()
    
    async def worker(self, worker_id: int):
        """Worker coroutine."""
        while True:
            try:
                # Get task from queue (blocks if empty)
                task_id, task_args = await asyncio.wait_for(
                    self.task_queue.get(),
                    timeout=0.5
                )
                
                # Execute task
                result = await self.worker_func(*task_args)
                
                # Put result in result queue
                await self.result_queue.put((task_id, result))
                self.task_queue.task_done()
            except asyncio.TimeoutError:
                return  # Timeout means no more tasks
    
    async def start(self):
        """Start worker pool."""
        self.workers = [
            asyncio.create_task(self.worker(i))
            for i in range(self.num_workers)
        ]
    
    async def submit(self, task_id: int, *args):
        """Submit task to pool."""
        await self.task_queue.put((task_id, args))
    
    async def get_result(self, task_id: int):
        """Get task result."""
        result_id, result = await self.result_queue.get()
        return result

# Usage
async def expensive_task(n: int) -> int:
    await asyncio.sleep(0.1)  # Simulate I/O
    return n * n

async def main():
    pool = AsyncWorkerPool(num_workers=4, worker_func=expensive_task)
    await pool.start()
    
    # Submit 10 tasks
    for i in range(10):
        await pool.submit(i, i)
    
    # Get results
    for i in range(10):
        result = await pool.get_result(i)
        print(f"Result {i}: {result}")

asyncio.run(main())
```

### Fan-Out/Fan-In Pattern

```python
import asyncio

async def fetch_data(source: str) -> dict:
    """Fetch from single source."""
    await asyncio.sleep(1)  # Simulate I/O
    return {"source": source, "data": f"data-from-{source}"}

async def aggregate_sources(sources: List[str]) -> dict:
    """Fetch from multiple sources in parallel, aggregate results."""
    # Fan-out: Start all fetches concurrently
    tasks = [fetch_data(source) for source in sources]
    
    # Fan-in: Wait for all results
    results = await asyncio.gather(*tasks)
    
    # Aggregate
    aggregated = {r["source"]: r["data"] for r in results}
    return aggregated

async def main():
    sources = ["API-A", "API-B", "API-C", "DB-1", "Cache"]
    result = await aggregate_sources(sources)
    print(result)
    # Takes ~1 second (parallel), not ~5 seconds (sequential)

asyncio.run(main())
```

### Backpressure Handling

**Problem**: Producer too fast, consumer too slow → queue explodes.

```python
import asyncio

class BoundedQueue:
    """Queue with backpressure."""
    def __init__(self, maxsize: int):
        self.queue = asyncio.Queue(maxsize=maxsize)
        self.dropped = 0
    
    async def put_with_backpressure(self, item: Any, timeout: float = None):
        """Put item, wait if queue is full (backpressure)."""
        try:
            await asyncio.wait_for(
                self.queue.put(item),
                timeout=timeout
            )
        except asyncio.TimeoutError:
            self.dropped += 1
            print(f"Dropped item (queue full). Total dropped: {self.dropped}")

async def producer(queue: BoundedQueue, rate: float):
    """Produce items at rate (items/second)."""
    for i in range(100):
        await queue.put_with_backpressure(f"item-{i}", timeout=1.0)
        await asyncio.sleep(1 / rate)  # Rate control

async def consumer(queue: BoundedQueue, rate: float):
    """Consume items at rate (items/second)."""
    while True:
        try:
            item = queue.queue.get_nowait()
            await asyncio.sleep(1 / rate)  # Consume rate
        except asyncio.QueueEmpty:
            await asyncio.sleep(0.01)

async def main():
    queue = BoundedQueue(maxsize=5)
    
    # Producer: 10 items/sec, Consumer: 2 items/sec
    # Consumer slower → backpressure → items dropped
    prod = asyncio.create_task(producer(queue, rate=10))
    cons = asyncio.create_task(consumer(queue, rate=2))
    
    await asyncio.sleep(5)
    prod.cancel()
    cons.cancel()
    
    print(f"Total dropped: {queue.dropped}")

asyncio.run(main())
```

---

## 5.12 Timeline Diagrams

### Threading with GIL

```
2 threads running CPU-bound task (no meaningful parallelism):

Time:     0ms    10ms   20ms   30ms   40ms   50ms   60ms
T1 CPU:   |===|          |===|          |===|
T1 GIL:   ████      2ms  ████      2ms  ████
T2 CPU:         |===|          |===|          |===|
T2 GIL:        ████      2ms  ████      2ms  ████  

Legend:
  ████ = holds GIL
  |===| = running Python bytecode
  
Effect: ~50% CPU utilization despite 2 threads
Both threads run, but not simultaneously (GIL prevents it)
Overhead from context switching actually worse than serial!
```

### Multiprocessing

```
2 processes running CPU-bound task (true parallelism):

P1 Core:  |========CPU========|
P2 Core:  |========CPU========|

Time:     0ms    10ms   20ms   30ms   40ms
P1:       |========CPU========|
P2:       |========CPU========|

Effect: True parallelism, 2x speedup on 2-core
Both processes run simultaneously on separate cores
Each has own GIL, doesn't block each other
```

### asyncio (Cooperative Scheduling)

```
3 coroutines handling I/O concurrently:

Time:     0ms    50ms   100ms  150ms  200ms
Task1 IO: [SEND]       (WAIT)        [RECV]
Task2 IO:      [SEND]  (WAIT)              [RECV]
Task3 IO:           [SEND](WAIT)               [RECV]

Event:    T1     T2    T3+T2  T1+T3   T2
Loop:     runs   waits wait   *all    *done
          T1     for I/O for I/O waiting
                       I/O I/O responses

Result: All 3 I/O operations concurrent in ~200ms
vs sequential: 3 × 100ms = 300ms
```

### FastAPI Request Handling

```
Single FastAPI instance with async endpoints:

Request 1 (GET /api): |PROCESS|     (await I/O)     |RESPOND|
Request 2 (GET /api):        |PROCESS|       (await I/O)    |RESPOND|
Request 3 (GET /api):               |PROCESS|  (await I/O)  |RESPOND|

Timeline:
T=0ms:   R1 arrives, starts processing
T=50ms:  R1 hits await (releases control)
         R2 arrives, starts processing
T=100ms: R1 I/O complete, continues
         R2 hits await (releases control)
         R3 arrives, starts processing
T=150ms: R1 responds
         R2 I/O complete, continues
T=200ms: R2 responds
T=250ms: R3 I/O complete, continues
T=300ms: R3 responds

All requests handled concurrently in ~300ms
Sequential would be 100ms × 3 = 300ms (same timing by chance)
But if I/O varies, async shines
```

---

## Section 5 Summary

### Decision Matrix (Quick Reference)

```
┌────────────────────────┬──────────────┬────────────────┐
│ Workload Type          │ Best Tool    │ Key Insight    │
├────────────────────────┼──────────────┼────────────────┤
│ I/O-bound, many (100+) │ asyncio      │ Single thread, │
│                        │              │ no switching   │
├────────────────────────┼──────────────┼────────────────┤
│ I/O-bound, few (<20)   │ threading    │ Simpler code   │
├────────────────────────┼──────────────┼────────────────┤
│ CPU-bound              │ multiproc    │ Bypass GIL     │
├────────────────────────┼──────────────┼────────────────┤
│ Mixed I/O + CPU        │ hybrid       │ Use both tools │
└────────────────────────┴──────────────┴────────────────┘
```

### ELI10 Summary

**Concurrency**: Like juggling. You're throwing multiple balls, but you only have 2 hands. You manage by tossing quickly.

**Parallelism**: You have a friend. You both juggle simultaneously. True multitasking.

**Python threading**: Juggling with one hand tied (GIL). Good if balls are light (I/O-bound).

**Python multiprocessing**: You and your friend each juggle independently. True parallelism, but need separate resources.

**asyncio**: Expert juggler. Throws one ball, it's in the air, throws another before first lands. No actual parallelism, but very efficient.

### How to Explain Concurrency Clearly in Interviews

1. **Start with fundamentals**: Define concurrency ≠ parallelism
2. **Explain in terms of the problem**: "This is I/O-bound, so threading releases the GIL during waits"
3. **Draw a timeline**: Show where concurrency helps
4. **Code example**: Show race condition → lock → fix
5. **Compare approaches**: What's the tradeoff for each choice?

**Example answer**:
> "For handling 10,000 concurrent WebSocket connections, I'd use asyncio. Here's why: It's I/O-bound (network waiting), and asyncio handles many concurrent connections with a single thread using an event loop with selector-based I/O. Threading would work but has context-switch overhead. Multiprocessing is unnecessary since we're not CPU-bound. With asyncio, during network I/O waits, the event loop can handle other connections — efficient multiplexing."

### Most Common Misconceptions

1. **"Threading gives parallelism"** — NO. Threading in CPython gives concurrency but not parallelism (GIL).
2. **"Multiprocessing is always faster"** — NO. Overhead dominates for small tasks or frequent IPC.
3. **"async/await makes code parallel"** — NO. It's cooperative concurrency on one thread.
4. **"You must remove the GIL for speed"** — FALSE. Single-threaded code wouldn't get faster.
5. **"GIL is a bug"** — NO. It's a design choice. Python 3.13+ has optional GIL removal for those who want it.
6. **"asyncio is the future of Python"** — PARTIAL. Good for web, but threading is simpler for many use cases.
7. **"Always use connection pooling"** — GOOD ADVICE, but pool size matters. Too large = resource waste.
8. **"`def` in FastAPI is slower than `async def`"** — FALSE if no awaits. Both have minimal overhead.
9. **"More threads = more parallelism"** — NO. More threads = more contention on GIL.
10. **"Lock every mutable object"** — WRONG. Lock only where races are possible. Over-locking = deadlocks.

### Mental Models That Work

**Model 1: GIL as "Python bytecode mutex"**
- Python code execution is serialized (one bytecode at a time)
- I/O releases it temporarily
- Multiple core exploit: use multiprocessing, not threading

**Model 2: asyncio as "traffic control"**
- Single-threaded traffic cop directing coroutines
- Cop waits at intersection (I/O) while others pass
- No context switch, very efficient for traffic jams (many connections)

**Model 3: Thread pool as "queue of workers"**
- Queue of tasks, fixed number of workers
- Workers take tasks, complete them, get more
- Good for moderate workloads, simpler than async

**Model 4: Multiprocessing as "independent processes"**
- Like running separate Python programs
- No shared memory (except explicitly passed)
- True parallelism if multiple cores

### Revision Checklist (20 Items)

- [ ] Can explain Process ≠ Thread
- [ ] Understand Concurrency ≠ Parallelism
- [ ] Know what Blocking vs Non-blocking means
- [ ] Can identify CPU-bound vs I/O-bound tasks
- [ ] Understand GIL and why it exists
- [ ] Know when GIL releases (I/O operations)
- [ ] Can write race condition + fix with lock
- [ ] Understand deadlock conditions (4 conditions)
- [ ] Can use threading.Lock correctly
- [ ] Know Semaphore use case
- [ ] Understand Condition variables (wait/notify pattern)
- [ ] Can write asyncio coroutine
- [ ] Understand async/await syntax vs promises
- [ ] Can use asyncio.gather and asyncio.wait
- [ ] Understand event loop internal (selector-based)
- [ ] Know ThreadPoolExecutor use case and API
- [ ] Know ProcessPoolExecutor use case and API
- [ ] Can explain when each tool is best
- [ ] Understand asyncio.Queue for producer-consumer
- [ ] Can spot common async antipatterns in code

---

← [Concurrency Patterns](04-design-patterns/04-concurrency.md) | [Next: LLD Problems →](06-lld-problems/00-overview.md)