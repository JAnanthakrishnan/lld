# In-Memory Message Queue (Kafka-like)

## Problem Statement

Design an in-memory message queue system supporting topics, partitions, consumer groups, and message ordering guarantees — similar to Apache Kafka but entirely in-memory. The system should allow producers to publish messages to topics, route messages to partitions (by key or round-robin), and enable consumer groups to consume messages with offset tracking and partition rebalancing.

---

## Requirements

### Functional

- Create and delete topics with a configurable number of partitions
- Producers publish messages to a topic with an optional partition key
- Messages with the same key always route to the same partition (key-based routing)
- Messages without a key are distributed via round-robin across partitions
- Consumers subscribe to topics and poll messages from assigned partitions
- Consumer groups enable parallel consumption — each partition is assigned to exactly one consumer within a group
- Automatic rebalancing when consumers join or leave a group
- Offset management — consumers commit offsets and can resume from last committed position
- Message ordering is guaranteed within a partition
- Support message headers for metadata propagation

### Non-Functional

- Thread-safe concurrent reads and writes
- O(1) message append, O(1) read by offset
- Partition-level locking to maximise write throughput
- Minimal lock contention during consumer group rebalancing
- Extensible for delivery semantics (at-least-once, at-most-once, exactly-once)

---

## Key Domain Entities

| Entity | Description |
|---|---|
| **Message** | Immutable record with id, key, value, timestamp, and headers |
| **Topic** | Named channel that holds an ordered list of partitions |
| **Partition** | Append-only log within a topic; unit of parallelism and ordering |
| **Producer** | Client that publishes messages to topics |
| **Consumer** | Client that reads messages from assigned partitions and commits offsets |
| **ConsumerGroup** | Logical grouping of consumers; coordinates partition assignment |
| **ConsumerOffset** | Tracks the last committed read position per consumer per partition |
| **MessageBroker** | Central coordinator managing topics, producers, consumers, and groups |

---

## Class Diagram (Mermaid)

```mermaid
classDiagram
    class DeliverySemantics {
        <<enumeration>>
        AT_LEAST_ONCE
        AT_MOST_ONCE
        EXACTLY_ONCE
    }

    class Message {
        +str id
        +str | None key
        +Any value
        +float timestamp
        +dict headers
        +int offset
    }

    class Partition {
        +int id
        +list~Message~ log
        -Lock _lock
        +append(message) int
        +read(offset, max_records) list~Message~
        +latest_offset() int
    }

    class Topic {
        +str name
        +list~Partition~ partitions
        +int partition_count
        -int _rr_counter
        +publish(message) int
        -_select_partition(key) int
    }

    class ConsumerOffset {
        +str group_id
        +str topic
        +int partition_id
        +int offset
    }

    class Producer {
        +str id
        -MessageBroker _broker
        +send(topic, value, key, headers) None
    }

    class Consumer {
        +str id
        +str group_id
        -MessageBroker _broker
        -dict _assigned_partitions
        +subscribe(topics) None
        +poll(max_records) list~Message~
        +commit() None
    }

    class ConsumerGroup {
        +str id
        -dict~str, Consumer~ _consumers
        -dict~str, list~int~~ _assignments
        -Lock _lock
        +add_consumer(consumer) None
        +remove_consumer(consumer_id) None
        +rebalance(topics) None
        +get_assignment(consumer_id) dict
    }

    class MessageBroker {
        -dict~str, Topic~ _topics
        -dict~str, Producer~ _producers
        -dict~str, ConsumerGroup~ _groups
        -dict _offsets
        -Lock _lock
        +create_topic(name, num_partitions) Topic
        +delete_topic(name) None
        +register_producer(producer) None
        +register_consumer(consumer, group_id) None
        +unregister_consumer(consumer_id, group_id) None
        +publish(topic, message) None
        +poll(consumer) list~Message~
        +commit_offset(group, topic, partition, offset) None
        +get_committed_offset(group, topic, partition) int
    }

    MessageBroker "1" --> "*" Topic : manages
    MessageBroker "1" --> "*" ConsumerGroup : manages
    MessageBroker "1" --> "*" Producer : registers
    Topic "1" --> "1..*" Partition : contains
    ConsumerGroup "1" --> "*" Consumer : coordinates
    Consumer ..> MessageBroker : uses
    Producer ..> MessageBroker : uses
    Partition "1" --> "*" Message : stores
    MessageBroker --> "*" ConsumerOffset : tracks
```

---

## Implementation (Python 3.11+)

```python
"""In-Memory Message Queue — Kafka-like broker with topics, partitions, and consumer groups."""

from __future__ import annotations

import hashlib
import threading
import time
import uuid
from dataclasses import dataclass, field
from enum import Enum, auto
from typing import Any, Protocol


# ── Enums ──────────────────────────────────────────────────────────────

class DeliverySemantics(Enum):
    AT_LEAST_ONCE = auto()
    AT_MOST_ONCE = auto()
    EXACTLY_ONCE = auto()


# ── Data Classes ───────────────────────────────────────────────────────

@dataclass(frozen=True, slots=True)
class Message:
    id: str = field(default_factory=lambda: uuid.uuid4().hex)
    key: str | None = None
    value: Any = None
    timestamp: float = field(default_factory=time.time)
    headers: dict[str, str] = field(default_factory=dict)
    offset: int = -1  # assigned by partition on append


@dataclass
class ConsumerOffset:
    group_id: str
    topic: str
    partition_id: int
    offset: int = 0


# ── Protocols ──────────────────────────────────────────────────────────

class PartitionAssignor(Protocol):
    """Strategy for assigning partitions to consumers."""

    def assign(
        self, consumers: list[str], partitions: list[int],
    ) -> dict[str, list[int]]: ...


# ── Partition ──────────────────────────────────────────────────────────

class Partition:
    """Append-only, thread-safe message log."""

    __slots__ = ("id", "topic_name", "_log", "_lock")

    def __init__(self, partition_id: int, topic_name: str) -> None:
        self.id = partition_id
        self.topic_name = topic_name
        self._log: list[Message] = []
        self._lock = threading.Lock()

    def append(self, message: Message) -> int:
        """Append a message and return its offset. Thread-safe."""
        with self._lock:
            offset = len(self._log)
            # Replace the offset field (frozen dataclass — create new instance)
            stamped = Message(
                id=message.id,
                key=message.key,
                value=message.value,
                timestamp=message.timestamp,
                headers=message.headers,
                offset=offset,
            )
            self._log.append(stamped)
            return offset

    def read(self, offset: int, max_records: int = 10) -> list[Message]:
        """Read up to *max_records* messages starting at *offset*. Lock-free read."""
        # Snapshot reference — list slice is atomic enough for CPython
        log = self._log
        end = min(offset + max_records, len(log))
        if offset < 0 or offset >= len(log):
            return []
        return log[offset:end]

    @property
    def latest_offset(self) -> int:
        return len(self._log)

    def __repr__(self) -> str:
        return f"Partition(id={self.id}, topic={self.topic_name!r}, size={len(self._log)})"


# ── Topic ──────────────────────────────────────────────────────────────

class Topic:
    """Named channel containing one or more partitions."""

    def __init__(self, name: str, num_partitions: int = 3) -> None:
        if num_partitions < 1:
            raise ValueError("A topic must have at least one partition")
        self.name = name
        self.partitions: list[Partition] = [
            Partition(i, name) for i in range(num_partitions)
        ]
        self._rr_counter = 0
        self._rr_lock = threading.Lock()

    @property
    def partition_count(self) -> int:
        return len(self.partitions)

    # ── Partition selection ────────────────────────────────────────────

    def _select_partition(self, key: str | None) -> int:
        if key is not None:
            digest = hashlib.md5(key.encode(), usedforsecurity=False).hexdigest()
            return int(digest, 16) % self.partition_count
        with self._rr_lock:
            idx = self._rr_counter % self.partition_count
            self._rr_counter += 1
        return idx

    # ── Publish ────────────────────────────────────────────────────────

    def publish(self, message: Message) -> int:
        """Route *message* to a partition and return the assigned offset."""
        p_idx = self._select_partition(message.key)
        return self.partitions[p_idx].append(message)

    def __repr__(self) -> str:
        return f"Topic(name={self.name!r}, partitions={self.partition_count})"


# ── Round-Robin Assignor ───────────────────────────────────────────────

class RoundRobinAssignor:
    """Distributes partitions across consumers in round-robin order."""

    def assign(
        self, consumers: list[str], partitions: list[int],
    ) -> dict[str, list[int]]:
        assignment: dict[str, list[int]] = {c: [] for c in consumers}
        if not consumers:
            return assignment
        for i, p in enumerate(sorted(partitions)):
            consumer = consumers[i % len(consumers)]
            assignment[consumer].append(p)
        return assignment


# ── Consumer Group ─────────────────────────────────────────────────────

class ConsumerGroup:
    """Manages partition assignment and rebalancing for a group of consumers."""

    def __init__(
        self,
        group_id: str,
        assignor: PartitionAssignor | None = None,
    ) -> None:
        self.id = group_id
        self._consumers: dict[str, Consumer] = {}
        # topic -> {consumer_id -> [partition ids]}
        self._assignments: dict[str, dict[str, list[int]]] = {}
        self._subscribed_topics: set[str] = set()
        self._lock = threading.Lock()
        self._assignor: PartitionAssignor = assignor or RoundRobinAssignor()

    # ── Membership ─────────────────────────────────────────────────────

    def add_consumer(self, consumer: Consumer) -> None:
        with self._lock:
            self._consumers[consumer.id] = consumer

    def remove_consumer(self, consumer_id: str) -> None:
        with self._lock:
            self._consumers.pop(consumer_id, None)

    # ── Rebalance ──────────────────────────────────────────────────────

    def rebalance(self, topics: dict[str, Topic]) -> None:
        """Reassign partitions across current consumers for all subscribed topics."""
        with self._lock:
            consumer_ids = list(self._consumers.keys())
            new_assignments: dict[str, dict[str, list[int]]] = {}
            for topic_name in self._subscribed_topics:
                topic = topics.get(topic_name)
                if topic is None:
                    continue
                partition_ids = list(range(topic.partition_count))
                mapping = self._assignor.assign(consumer_ids, partition_ids)
                new_assignments[topic_name] = mapping
            self._assignments = new_assignments

    def subscribe_topic(self, topic_name: str) -> None:
        with self._lock:
            self._subscribed_topics.add(topic_name)

    def get_assignment(self, consumer_id: str) -> dict[str, list[int]]:
        """Return {topic_name: [partition_ids]} assigned to this consumer."""
        with self._lock:
            result: dict[str, list[int]] = {}
            for topic_name, mapping in self._assignments.items():
                parts = mapping.get(consumer_id, [])
                if parts:
                    result[topic_name] = parts
            return result

    @property
    def member_count(self) -> int:
        return len(self._consumers)

    def __repr__(self) -> str:
        return f"ConsumerGroup(id={self.id!r}, members={self.member_count})"


# ── Producer ───────────────────────────────────────────────────────────

class Producer:
    """Publishes messages to topics via the broker."""

    def __init__(self, producer_id: str, broker: MessageBroker) -> None:
        self.id = producer_id
        self._broker = broker

    def send(
        self,
        topic: str,
        value: Any,
        key: str | None = None,
        headers: dict[str, str] | None = None,
    ) -> None:
        msg = Message(key=key, value=value, headers=headers or {})
        self._broker.publish(topic, msg)

    def __repr__(self) -> str:
        return f"Producer(id={self.id!r})"


# ── Consumer ───────────────────────────────────────────────────────────

class Consumer:
    """Reads messages from assigned partitions and commits offsets."""

    def __init__(self, consumer_id: str, group_id: str, broker: MessageBroker) -> None:
        self.id = consumer_id
        self.group_id = group_id
        self._broker = broker
        # topic -> partition -> next offset to read
        self._local_offsets: dict[str, dict[int, int]] = {}

    def subscribe(self, topics: list[str]) -> None:
        """Subscribe to topics — triggers group rebalance."""
        for t in topics:
            self._broker.subscribe_consumer(self, t)

    def poll(self, max_records: int = 10) -> list[Message]:
        """Fetch messages from all assigned partitions."""
        return self._broker.poll(self, max_records)

    def commit(self) -> None:
        """Commit current local offsets to the broker."""
        for topic, partitions in self._local_offsets.items():
            for p_id, offset in partitions.items():
                self._broker.commit_offset(self.group_id, topic, p_id, offset)

    def _advance_local_offset(self, topic: str, partition_id: int, new_offset: int) -> None:
        self._local_offsets.setdefault(topic, {})[partition_id] = new_offset

    def _get_local_offset(self, topic: str, partition_id: int) -> int | None:
        return self._local_offsets.get(topic, {}).get(partition_id)

    def __repr__(self) -> str:
        return f"Consumer(id={self.id!r}, group={self.group_id!r})"


# ── Message Broker ─────────────────────────────────────────────────────

class MessageBroker:
    """Central coordinator — manages topics, producers, consumers, and offsets."""

    def __init__(self, delivery: DeliverySemantics = DeliverySemantics.AT_LEAST_ONCE) -> None:
        self._topics: dict[str, Topic] = {}
        self._producers: dict[str, Producer] = {}
        self._groups: dict[str, ConsumerGroup] = {}
        # (group_id, topic, partition_id) -> committed offset
        self._committed_offsets: dict[tuple[str, str, int], int] = {}
        self._lock = threading.Lock()
        self.delivery = delivery

    # ── Topic management ───────────────────────────────────────────────

    def create_topic(self, name: str, num_partitions: int = 3) -> Topic:
        with self._lock:
            if name in self._topics:
                raise ValueError(f"Topic {name!r} already exists")
            topic = Topic(name, num_partitions)
            self._topics[name] = topic
            return topic

    def delete_topic(self, name: str) -> None:
        with self._lock:
            if name not in self._topics:
                raise KeyError(f"Topic {name!r} does not exist")
            del self._topics[name]

    def get_topic(self, name: str) -> Topic:
        topic = self._topics.get(name)
        if topic is None:
            raise KeyError(f"Topic {name!r} does not exist")
        return topic

    # ── Producer management ────────────────────────────────────────────

    def register_producer(self, producer_id: str) -> Producer:
        producer = Producer(producer_id, self)
        with self._lock:
            self._producers[producer.id] = producer
        return producer

    # ── Consumer management ────────────────────────────────────────────

    def register_consumer(self, consumer_id: str, group_id: str) -> Consumer:
        consumer = Consumer(consumer_id, group_id, self)
        with self._lock:
            if group_id not in self._groups:
                self._groups[group_id] = ConsumerGroup(group_id)
            self._groups[group_id].add_consumer(consumer)
        return consumer

    def unregister_consumer(self, consumer_id: str, group_id: str) -> None:
        with self._lock:
            group = self._groups.get(group_id)
            if group is None:
                return
            group.remove_consumer(consumer_id)
            group.rebalance(self._topics)

    def subscribe_consumer(self, consumer: Consumer, topic_name: str) -> None:
        with self._lock:
            group = self._groups.get(consumer.group_id)
            if group is None:
                raise ValueError(f"Consumer group {consumer.group_id!r} not found")
            group.subscribe_topic(topic_name)
            group.rebalance(self._topics)

    # ── Publish ────────────────────────────────────────────────────────

    def publish(self, topic_name: str, message: Message) -> None:
        topic = self.get_topic(topic_name)
        topic.publish(message)

    # ── Poll ───────────────────────────────────────────────────────────

    def poll(self, consumer: Consumer, max_records: int = 10) -> list[Message]:
        group = self._groups.get(consumer.group_id)
        if group is None:
            return []
        assignment = group.get_assignment(consumer.id)
        messages: list[Message] = []
        remaining = max_records

        for topic_name, partition_ids in assignment.items():
            topic = self._topics.get(topic_name)
            if topic is None:
                continue
            for p_id in partition_ids:
                if remaining <= 0:
                    break
                partition = topic.partitions[p_id]
                # Determine read offset: local > committed > 0
                offset = consumer._get_local_offset(topic_name, p_id)
                if offset is None:
                    offset = self.get_committed_offset(consumer.group_id, topic_name, p_id)
                batch = partition.read(offset, remaining)
                if batch:
                    messages.extend(batch)
                    remaining -= len(batch)
                    new_offset = batch[-1].offset + 1
                    consumer._advance_local_offset(topic_name, p_id, new_offset)

        return messages

    # ── Offset management ──────────────────────────────────────────────

    def commit_offset(self, group_id: str, topic: str, partition_id: int, offset: int) -> None:
        with self._lock:
            self._committed_offsets[(group_id, topic, partition_id)] = offset

    def get_committed_offset(self, group_id: str, topic: str, partition_id: int) -> int:
        return self._committed_offsets.get((group_id, topic, partition_id), 0)

    def __repr__(self) -> str:
        return (
            f"MessageBroker(topics={len(self._topics)}, "
            f"groups={len(self._groups)}, delivery={self.delivery.name})"
        )


# ── Demo ───────────────────────────────────────────────────────────────

def main() -> None:
    broker = MessageBroker()

    # Create topic with 3 partitions
    broker.create_topic("orders", num_partitions=3)

    # Register producer
    producer = broker.register_producer("producer-1")

    # Register two consumers in the same group
    c1 = broker.register_consumer("consumer-1", "order-processors")
    c2 = broker.register_consumer("consumer-2", "order-processors")
    c1.subscribe(["orders"])
    c2.subscribe(["orders"])

    # Produce messages — same key goes to same partition
    for i in range(9):
        key = f"user-{i % 3}"
        producer.send("orders", value={"order_id": i, "amount": (i + 1) * 10}, key=key)

    # Each consumer polls its assigned partitions
    batch_c1 = c1.poll(max_records=20)
    batch_c2 = c2.poll(max_records=20)

    print(f"Consumer-1 received {len(batch_c1)} messages")
    print(f"Consumer-2 received {len(batch_c2)} messages")
    print(f"Total: {len(batch_c1) + len(batch_c2)} messages")

    # Commit offsets
    c1.commit()
    c2.commit()

    # Second poll — no new messages
    assert c1.poll() == []
    assert c2.poll() == []

    print("All messages consumed and offsets committed successfully.")


if __name__ == "__main__":
    main()
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Mediator** | `MessageBroker` | Central coordinator decouples producers and consumers; neither knows about the other directly |
| **Observer / Pub-Sub** | Topic → Consumer via broker polling | Producers publish without knowing who consumes; consumers receive only from assigned partitions |
| **Strategy** | `PartitionAssignor` protocol + `RoundRobinAssignor` | Partition assignment algorithm is swappable (round-robin, range, sticky) without changing group logic |
| **Immutable Value Object** | `Message` (`frozen=True`) | Messages are never mutated after creation — safe for concurrent reads without locks |
| **Repository / Registry** | `MessageBroker._topics`, `_groups` | Centralized lookup dictionaries act as in-memory registries for topics and groups |
| **Iterator** | `Partition.read(offset, max)` | Offset-based sequential access over the append-only log without exposing internal list |

---

## Concurrency Considerations

### Partition-Level Locking

Each `Partition` holds its own `threading.Lock`, so writes to different partitions proceed in parallel. Reads are lock-free: Python list slicing on an append-only log is safe because we only ever append and read by index.

### Consumer Group Rebalancing

`ConsumerGroup` has a dedicated `_lock` that serialises `add_consumer`, `remove_consumer`, and `rebalance`. During rebalance:

1. The lock is acquired — no assignment queries are served until rebalance completes.
2. A new assignment map is computed in one pass (no incremental mutation).
3. The old map is atomically replaced by the new one.

This avoids partial assignment states where a partition is assigned to zero or two consumers simultaneously.

### Message Ordering Guarantees

- **Within a partition**: guaranteed by the append-only log and sequential offsets.
- **Across partitions**: no global ordering. Consumers must treat each partition independently.
- **Same key → same partition**: the deterministic hash ensures causal ordering for a given entity (e.g., all events for `user-42` land in the same partition).

### Broker-Level Lock

`MessageBroker._lock` guards metadata mutations (topic creation/deletion, consumer registration, offset commits). It is **not** held during message publish or poll, preventing it from becoming a bottleneck on the hot path.

---

## Key Design Decisions & Tradeoffs

### 1. Append-Only Log vs. Queue with Deletion

**Decision**: Partitions use an append-only list; messages are never deleted.

- *Pro*: Multiple consumer groups can independently read the same partition at different offsets. Replay is trivial.
- *Con*: Memory grows without bound. A production system would need log compaction or TTL-based retention.

### 2. Pull-Based (Poll) vs. Push-Based Consumption

**Decision**: Consumers explicitly `poll()` for messages rather than receiving push callbacks.

- *Pro*: Consumer controls backpressure — it decides when and how many messages to fetch. Simpler threading model.
- *Con*: Slight latency increase because consumers must poll periodically. Can be mitigated with a blocking-poll variant using `threading.Condition`.

### 3. Offset Commitment is Explicit

**Decision**: Consumers must call `commit()` to persist their offsets.

- *Pro*: Enables at-least-once semantics — if processing fails before commit, messages are re-read on the next poll.
- *Con*: Duplicate processing is possible. Exactly-once requires idempotent consumers or transactional offset commits.

### 4. Round-Robin Assignor as Default

**Decision**: Default partition assignment is round-robin with a `PartitionAssignor` protocol for extensibility.

- *Pro*: Even distribution; simple to reason about.
- *Con*: Consumer join/leave triggers a full rebalance, temporarily pausing consumption. A sticky assignor would minimise partition movement.

---

## Common Interview Follow-ups

### 1. How would you implement exactly-once delivery?

Introduce transactional writes: the producer wraps publish + offset commit in a transaction. Use idempotent producers (deduplicate by message ID) and transactional offset commits so that produce and consume are atomically linked. In-memory, this can be modelled with a two-phase commit on the broker.

### 2. How would you handle consumer lag monitoring?

Track `latest_offset` per partition and each consumer group's committed offset. The difference (`latest_offset - committed_offset`) is the lag. Expose this metric via a `get_lag(group_id, topic)` method on the broker, and optionally trigger alerts when lag exceeds a threshold.

### 3. How would you add message retention / TTL?

Add a background thread that periodically scans each partition and trims messages older than the configured TTL. Update a `base_offset` on the partition so offset calculations remain correct. Alternatively, implement log segments (chunks of messages) and delete entire segments when all messages exceed TTL.

### 4. How would you scale beyond a single broker?

Introduce a controller that manages topic-partition metadata across multiple broker instances. Each broker owns a subset of partitions. Producers and consumers discover partition leaders via the controller. This is the Kafka architecture — ZooKeeper/KRaft for metadata, leader election per partition.

### 5. What happens during a rebalance — can messages be lost or duplicated?

During rebalance, partitions are reassigned. If consumer A held partition 0 and hadn't committed its offset, the new consumer B starts from the last committed offset, causing **re-delivery** (at-least-once). To minimise this window, implement cooperative rebalancing where only affected partitions are revoked, and consumers commit offsets before yielding partitions.

### 6. How would you support message filtering / server-side subscriptions?

Add a `filter` predicate (on key, headers, or value) to the consumer subscription. On poll, the broker applies the filter before returning messages. This trades broker CPU for reduced network transfer. Alternatively, consumers filter client-side for simplicity.

### 7. How would you implement dead-letter queues (DLQ)?

If a consumer fails to process a message after N retries, the broker publishes the message to a designated DLQ topic. The consumer reports failure via an `nack(message_id)` API. A separate consumer group processes the DLQ for manual inspection or reprocessing.
