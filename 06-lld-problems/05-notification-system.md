← [Splitwise](04-splitwise.md) | [Next: Rate Limiter →](06-rate-limiter.md)

# Notification System

## Requirements

### Functional
- Send notifications across multiple channels (Email, SMS, Push)
- Support notification templates with variable substitution
- Respect user notification preferences (disable channels, quiet hours)
- Priority-based routing (Critical, High, Normal, Low)
- Retry mechanism with exponential backoff for failed deliveries
- Track notification status (Pending, Sent, Failed, Delivered)
- Rate limiting per user (prevent notification flooding)

### Non-Functional
- High throughput (10K+ notifications/second)
- Low latency (<100ms for in-memory operations)
- Extensible for new channels
- Async execution to avoid blocking
- Graceful degradation if one channel fails
- 99.9% delivery reliability with retry

---

## Domain Modeling

```
┌─────────────────┐
│  Notification   │
├─────────────────┤
│ id              │
│ recipient       │
│ template        │
│ priority        │
│ data            │
│ channels        │
│ created_at      │
│ status          │
└─────────────────┘

┌──────────────────────┐
│  UserPreference      │
├──────────────────────┤
│ user_id              │
│ enabled_channels     │
│ quiet_hours          │
│ max_per_day          │
│ blacklist_keywords   │
└──────────────────────┘

┌──────────────────────┐
│  NotificationChannel │ (Protocol)
├──────────────────────┤
│ send(notification)   │
│ validate()           │
└──────────────────────┘
       ▲
       │ implements
   ┌───┴────┬─────────┬──────────┐
   │        │         │          │
Email      SMS      Push    SlackChannel
```

---

## Architecture

### Design Patterns Used

1. **Strategy Pattern**: Different notification channels implement the same interface
2. **Chain of Responsibility**: Priority-based routing determines execution order
3. **Template Method**: Async notification pipeline with consistent flow
4. **Factory Pattern**: Channel creation based on configuration
5. **Decorator Pattern**: Retry wrapper around channels

---

## Python Implementation

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from datetime import datetime, timedelta
from enum import Enum
from typing import Protocol, Dict, List, Optional, Any, Set
from asyncio import gather, sleep
import asyncio
import logging
from collections import defaultdict
import re

logger = logging.getLogger(__name__)


# ============================================================================
# Domain Models
# ============================================================================

class NotificationPriority(Enum):
    """Priority levels for routing and retry logic."""
    CRITICAL = 4  # Instant delivery, max retries
    HIGH = 3      # High-priority queue
    NORMAL = 2    # Standard queue
    LOW = 1       # Batch delivery


class NotificationStatus(Enum):
    """Lifecycle status of a notification."""
    PENDING = "pending"
    QUEUED = "queued"
    SENT = "sent"
    DELIVERED = "delivered"
    FAILED = "failed"
    DISCARDED = "discarded"


@dataclass
class NotificationTemplate:
    """Template with variable substitution."""
    id: str
    name: str
    subject: str
    body: str
    
    def render(self, context: Dict[str, Any]) -> tuple[str, str]:
        """Render template with context variables."""
        subject = self._substitute_variables(self.subject, context)
        body = self._substitute_variables(self.body, context)
        return subject, body
    
    @staticmethod
    def _substitute_variables(text: str, context: Dict[str, Any]) -> str:
        """Replace {{variable}} with context values."""
        pattern = r'\{\{(\w+)\}\}'
        def replace(match):
            key = match.group(1)
            return str(context.get(key, ""))
        return re.sub(pattern, replace, text)


@dataclass
class QuietHours:
    """Time window when notifications should not be sent."""
    start_hour: int  # 0-23
    end_hour: int    # 0-23
    
    def is_quiet(self, dt: Optional[datetime] = None) -> bool:
        current = dt or datetime.now()
        current_hour = current.hour
        
        if self.start_hour <= self.end_hour:
            return self.start_hour <= current_hour < self.end_hour
        else:  # Spans midnight
            return current_hour >= self.start_hour or current_hour < self.end_hour
        return False


@dataclass
class UserPreference:
    """User's notification delivery preferences."""
    user_id: str
    enabled_channels: Set[str] = field(default_factory=lambda: {"email", "sms", "push"})
    quiet_hours: Optional[QuietHours] = None
    max_notifications_per_day: int = 100
    blacklist_keywords: Set[str] = field(default_factory=set)
    
    def is_channel_enabled(self, channel: str) -> bool:
        return channel in self.enabled_channels
    
    def is_quiet_period(self) -> bool:
        if not self.quiet_hours:
            return False
        return self.quiet_hours.is_quiet()
    
    def matches_blacklist(self, text: str) -> bool:
        """Check if notification contains blacklisted keywords."""
        for keyword in self.blacklist_keywords:
            if keyword.lower() in text.lower():
                return True
        return False


@dataclass
class Notification:
    """Represents a notification to be sent."""
    id: str
    recipient_id: str
    template: NotificationTemplate
    context: Dict[str, Any]
    priority: NotificationPriority = NotificationPriority.NORMAL
    channels: List[str] = field(default_factory=lambda: ["email"])
    status: NotificationStatus = NotificationStatus.PENDING
    created_at: datetime = field(default_factory=datetime.now)
    attempts: int = 0
    max_attempts: int = 3
    metadata: Dict[str, Any] = field(default_factory=dict)
    
    def subject(self) -> str:
        subject, _ = self.template.render(self.context)
        return subject
    
    def body(self) -> str:
        _, body = self.template.render(self.context)
        return body


# ============================================================================
# Channel Protocol & Implementations
# ============================================================================

class NotificationChannelProtocol(Protocol):
    """Protocol defining the interface for notification channels."""
    
    async def send(self, notification: Notification) -> bool:
        """Send notification. Return True if successful."""
        ...
    
    def validate(self, notification: Notification) -> bool:
        """Validate that notification can be sent via this channel."""
        ...


class EmailChannel:
    """Email delivery channel."""
    
    def __init__(self, smtp_client: Optional[Any] = None):
        self.name = "email"
        self.smtp_client = smtp_client or MockSMTPClient()
    
    async def send(self, notification: Notification) -> bool:
        try:
            subject = notification.subject()
            body = notification.body()
            recipient = notification.recipient_id
            
            await sleep(0.01)  # Simulate I/O
            logger.info(f"Email sent to {recipient}: {subject}")
            return True
        except Exception as e:
            logger.error(f"Email send failed: {e}")
            return False
    
    def validate(self, notification: Notification) -> bool:
        # Validate email format - simplified
        return "@" in notification.recipient_id


class SMSChannel:
    """SMS delivery channel."""
    
    def __init__(self, sms_provider: Optional[Any] = None):
        self.name = "sms"
        self.sms_provider = sms_provider
        self.success_rate = 0.95
    
    async def send(self, notification: Notification) -> bool:
        try:
            body = notification.body()
            recipient = notification.recipient_id
            
            await sleep(0.02)  # Simulate network latency
            logger.info(f"SMS sent to {recipient}: {body[:50]}...")
            return True
        except Exception as e:
            logger.error(f"SMS send failed: {e}")
            return False
    
    def validate(self, notification: Notification) -> bool:
        # Validate phone number - simplified
        return recipient.isdigit() if (recipient := notification.recipient_id) else False


class PushChannel:
    """Push notification delivery channel."""
    
    def __init__(self):
        self.name = "push"
    
    async def send(self, notification: Notification) -> bool:
        try:
            subject = notification.subject()
            body = notification.body()
            priority = notification.priority.name
            
            await sleep(0.005)  # Fast channel
            logger.info(f"Push sent [{priority}]: {subject}")
            return True
        except Exception as e:
            logger.error(f"Push send failed: {e}")
            return False
    
    def validate(self, notification: Notification) -> bool:
        return True  # All users can receive push


class MockSMTPClient:
    """Mock SMTP client for testing."""
    pass


# ============================================================================
# Retry with Backoff
# ============================================================================

class RetryableChannel:
    """Decorator: wraps a channel with retry logic."""
    
    def __init__(
        self,
        channel: NotificationChannelProtocol,
        max_retries: int = 3,
        base_delay: float = 1.0
    ):
        self.channel = channel
        self.max_retries = max_retries
        self.base_delay = base_delay
    
    async def send(self, notification: Notification) -> bool:
        """Send with exponential backoff retry."""
        for attempt in range(self.max_retries):
            try:
                success = await self.channel.send(notification)
                if success:
                    return True
                
                if attempt < self.max_retries - 1:
                    delay = self.base_delay * (2 ** attempt)
                    logger.warning(f"Retry {attempt + 1} after {delay}s")
                    await sleep(delay)
            except Exception as e:
                logger.error(f"Attempt {attempt + 1} failed: {e}")
                if attempt < self.max_retries - 1:
                    await sleep(self.base_delay * (2 ** attempt))
        
        return False
    
    def validate(self, notification: Notification) -> bool:
        return self.channel.validate(notification)


# ============================================================================
# Chain of Responsibility: Priority Queue
# ============================================================================

class PriorityQueue:
    """Route notifications based on priority."""
    
    def __init__(self):
        self.queues: Dict[NotificationPriority, List[Notification]] = {
            priority: [] for priority in NotificationPriority
        }
    
    def enqueue(self, notification: Notification):
        self.queues[notification.priority].append(notification)
    
    def dequeue_all(self) -> List[Notification]:
        """Dequeue in priority order (highest first)."""
        result = []
        for priority in sorted(NotificationPriority, key=lambda p: p.value, reverse=True):
            result.extend(self.queues[priority])
            self.queues[priority].clear()
        return result


# ============================================================================
# Template Method: Notification Pipeline
# ============================================================================

class NotificationPipeline:
    """Template method for notification delivery pipeline."""
    
    def __init__(self):
        self.channels: Dict[str, RetryableChannel] = {}
    
    def register_channel(self, name: str, channel: NotificationChannelProtocol):
        """Register a new delivery channel."""
        self.channels[name] = RetryableChannel(channel)
    
    async def execute(
        self,
        notification: Notification,
        user_pref: UserPreference
    ) -> Dict[str, bool]:
        """Execute delivery pipeline for single notification."""
        # Step 1: Validate
        if not self._validate(notification, user_pref):
            notification.status = NotificationStatus.DISCARDED
            return {}
        
        # Step 2: Filter channels based on user preference
        active_channels = self._filter_channels(notification, user_pref)
        
        # Step 3: Parallel send to all channels
        results = await self._send_to_channels(notification, active_channels)
        
        # Step 4: Update status
        self._update_status(notification, results)
        
        return results
    
    def _validate(self, notification: Notification, user_pref: UserPreference) -> bool:
        """Validate notification and preferences."""
        if user_pref.is_quiet_period():
            logger.info(f"Skipped due to quiet hours")
            return False
        
        if user_pref.matches_blacklist(notification.body()):
            logger.info(f"Skipped due to blacklist")
            return False
        
        return True
    
    def _filter_channels(
        self,
        notification: Notification,
        user_pref: UserPreference
    ) -> List[str]:
        """Filter channels based on user preference and channel validation."""
        active = []
        for channel_name in notification.channels:
            if channel_name not in self.channels:
                continue
            
            if not user_pref.is_channel_enabled(channel_name):
                logger.debug(f"Channel {channel_name} disabled for user")
                continue
            
            channel = self.channels[channel_name]
            if not channel.validate(notification):
                logger.debug(f"Channel {channel_name} validation failed")
                continue
            
            active.append(channel_name)
        
        return active
    
    async def _send_to_channels(
        self,
        notification: Notification,
        channels: List[str]
    ) -> Dict[str, bool]:
        """Send to multiple channels in parallel."""
        tasks = [
            self.channels[ch].send(notification)
            for ch in channels
        ]
        results_list = await gather(*tasks, return_exceptions=True)
        
        return {
            channels[i]: result if isinstance(result, bool) else False
            for i, result in enumerate(results_list)
        }
    
    def _update_status(
        self,
        notification: Notification,
        results: Dict[str, bool]
    ):
        """Update notification status based on send results."""
        if not results:
            notification.status = NotificationStatus.DISCARDED
        elif all(results.values()):
            notification.status = NotificationStatus.DELIVERED
        elif any(results.values()):
            notification.status = NotificationStatus.SENT
        else:
            notification.status = NotificationStatus.FAILED


# ============================================================================
# Rate Limiter per User
# ============================================================================

class RateLimiter:
    """Rate limit notifications per user."""
    
    def __init__(self):
        self.user_counts: Dict[str, List[datetime]] = defaultdict(list)
    
    def allow(self, user_id: str, max_per_minute: int = 10) -> bool:
        """Check if notification is allowed for user."""
        now = datetime.now()
        minute_ago = now - timedelta(minutes=1)
        
        # Clean old timestamps
        self.user_counts[user_id] = [
            ts for ts in self.user_counts[user_id]
            if ts > minute_ago
        ]
        
        if len(self.user_counts[user_id]) >= max_per_minute:
            return False
        
        self.user_counts[user_id].append(now)
        return True


# ============================================================================
# Main Service
# ============================================================================

class NotificationService:
    """Orchestrates notification delivery."""
    
    def __init__(self):
        self.pipeline = NotificationPipeline()
        self.priority_queue = PriorityQueue()
        self.user_preferences: Dict[str, UserPreference] = {}
        self.rate_limiter = RateLimiter()
        self.notification_log: List[Notification] = []
    
    def register_channel(self, name: str, channel: NotificationChannelProtocol):
        """Register delivery channel."""
        self.pipeline.register_channel(name, channel)
    
    def set_user_preference(self, pref: UserPreference):
        """Store user preferences."""
        self.user_preferences[pref.user_id] = pref
    
    def get_user_preference(self, user_id: str) -> UserPreference:
        """Get or create default preferences."""
        if user_id not in self.user_preferences:
            self.user_preferences[user_id] = UserPreference(user_id=user_id)
        return self.user_preferences[user_id]
    
    async def send_notification(
        self,
        notification: Notification,
        immediate: bool = True
    ) -> Dict[str, Any]:
        """Send a single notification."""
        user_pref = self.get_user_preference(notification.recipient_id)
        
        # Rate limiting
        if not self.rate_limiter.allow(notification.recipient_id):
            notification.status = NotificationStatus.DISCARDED
            logger.warning(f"Rate limited: {notification.recipient_id}")
            return {"status": "rate_limited"}
        
        # Queue or immediate send
        if immediate:
            results = await self.pipeline.execute(notification, user_pref)
        else:
            self.priority_queue.enqueue(notification)
            results = {}
        
        # Log
        self.notification_log.append(notification)
        
        return {
            "notification_id": notification.id,
            "status": notification.status.value,
            "results": results
        }
    
    async def send_batch(
        self,
        notifications: List[Notification]
    ) -> List[Dict[str, Any]]:
        """Send multiple notifications with priority ordering."""
        # Queue all
        for notif in notifications:
            self.priority_queue.enqueue(notif)
        
        # Process by priority
        queued = self.priority_queue.dequeue_all()
        
        # Parallel send
        tasks = [
            self.send_notification(n, immediate=True)
            for n in queued
        ]
        return await gather(*tasks)
    
    def get_statistics(self) -> Dict[str, Any]:
        """Notification delivery statistics."""
        total = len(self.notification_log)
        if total == 0:
            return {"total": 0}
        
        by_status = defaultdict(int)
        for notif in self.notification_log:
            by_status[notif.status.value] += 1
        
        return {
            "total": total,
            "by_status": dict(by_status),
            "success_rate": (
                by_status[NotificationStatus.DELIVERED.value] / total
                if total > 0 else 0
            )
        }


# ============================================================================
# Usage Example
# ============================================================================

async def main():
    # Setup
    service = NotificationService()
    service.register_channel("email", EmailChannel())
    service.register_channel("sms", SMSChannel())
    service.register_channel("push", PushChannel())
    
    # User preferences
    user_pref = UserPreference(
        user_id="user@example.com",
        enabled_channels={"email", "push"},
        quiet_hours=QuietHours(start_hour=22, end_hour=8),
        blacklist_keywords={"unsubscribe"}
    )
    service.set_user_preference(user_pref)
    
    # Templates
    welcome_template = NotificationTemplate(
        id="welcome",
        name="Welcome",
        subject="Welcome {{name}}!",
        body="Hello {{name}}, welcome to our service!"
    )
    
    # Send notifications
    for i in range(3):
        notif = Notification(
            id=f"notif_00{i}",
            recipient_id="user@example.com",
            template=welcome_template,
            context={"name": "Alice"},
            priority=NotificationPriority.HIGH,
            channels=["email", "push"]
        )
        await service.send_notification(notif)
    
    print(service.get_statistics())


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Key Features Explained

### 1. Multi-Channel Delivery
Channels implement a common protocol. New channels can be added without modifying existing code (Open/Closed Principle).

### 2. User Preferences
Control which channels to use, quiet hours, rate limits, and keyword blacklists.

### 3. Template Rendering
`{{variable}}` substitution prevents injection and supports reusable templates.

### 4. Retry with Exponential Backoff
Failed sends retry with delays: 1s, 2s, 4s, etc. Prevents thundering herd.

### 5. Priority-Based Routing
CRITICAL notifications are processed before LOW. Queue structure enables fair scheduling.

### 6. Async Concurrency
`asyncio.gather()` sends to multiple channels in parallel. Non-blocking I/O.

### 7. Rate Limiting
Per-user throttle prevents notification explosion. Cleaned up in O(1) amortized time.

---

## Design Patterns Breakdown

| Pattern | Usage | Benefit |
|---------|-------|---------|
| **Strategy** | Different channels (Email, SMS, Push) implement same interface | Easy to add new channels, testable |
| **Chain of Responsibility** | Priority queue orders notification processing | Urgent items get priority |
| **Template Method** | `NotificationPipeline` validates→filters→sends→updates | Consistent pipeline, extensible hooks |
| **Decorator** | `RetryableChannel` wraps base channels | Retry logic isolated, reusable |
| **Factory** | Channel registry and instantiation | Centralized creation |

---

## Bad vs Good Design

### ❌ Bad Design
```python
# Tightly coupled, monolithic
if channel_type == "email":
    send_email(...)
elif channel_type == "sms":
    send_sms(...)
# Adding new channel requires modifying send function

# Synchronous blocking
send_email(...)  # Blocks main thread
send_sms(...)    # Waits for email to complete

# No retry, no preferences, fragile
for user in users:
    send_email(user)  # Fails silently
```

### ✅ Good Design
```python
# Extensible, Protocol-based
channel = self.channels[channel_name]
await channel.send(notification)  # Works for any registered channel

# Concurrent sending
results = await gather(
    channels["email"].send(notif),
    channels["sms"].send(notif),
    channels["push"].send(notif)
)  # All channels send in parallel

# Robust with preferences and retry
user_pref = self.get_user_preference(user_id)
if user_pref.is_channel_enabled(channel_name):
    await RetryableChannel(channel, max_retries=3).send(notif)
```

---

## ELI5: Notification System

Imagine you want to send messages to friends through different methods:
- **Email** (slow but reliable)
- **Text** (fast but limited length)  
- **Facebook message** (instant)

**Your preferences**: "Don't text me after 10 PM, but email anytime."

The system:
1. **Checks your preferences** (Is it quiet hours? Is SMS on your no-text list?)
2. **Picks available methods** (If you disabled SMS, skip it)
3. **Sends to all at once** (Doesn't wait for email to finish before texting)
4. **If it fails, tries again** (But waits longer each time to avoid spam)
5. **Keeps a receipt** (Knows which messages worked, which didn't)

---

## Extensibility Examples

### Add Slack Channel
```python
class SlackChannel:
    async def send(self, notification: Notification) -> bool:
        msg = f"{notification.subject()}\n{notification.body()}"
        # Call Slack API
        return True
    
    def validate(self, notification: Notification) -> bool:
        return hasattr(notification, 'slack_channel_id')

service.register_channel("slack", SlackChannel())
```

### Custom Retry Strategy
```python
class AdaptiveRetryChannel(RetryableChannel):
    async def send(self, notification: Notification) -> bool:
        if notification.priority == NotificationPriority.CRITICAL:
            self.max_retries = 5  # More retries for critical
        return await super().send(notification)
```

---

## Tradeoffs

| Decision | Pro | Con |
|----------|-----|-----|
| **Async/Await** | Non-blocking, high throughput | Complexity, debugging harder |
| **Decorator Pattern** | Retry logic decoupled | Extra objects, slight overhead |
| **Priority Queue** | Urgent notifications first | Complex scheduling |
| **Template Rendering** | Reusable, safe | Extra parsing step |
| **Per-User Rate Limit** | Prevents spam per user | Memory per user, cleanup needed |

---

## Follow-up Questions

1. **Delivery Confirmation**: How do we know if email was actually opened?
2. **Scheduling**: Send at 9 AM instead of now?
3. **A/B Testing**: Test template variations?
4. **Unsubscribe**: Legal compliance (CAN-SPAM), self-service opt-out?
5. **Analytics**: Track open rates, click rates, conversion?
6. **Dead Letter Queue**: Where do permanently failed notifications go?
7. **Batching**: Send digest emails instead of individual notifications?
8. **Internationalization**: Different templates per locale?
9. **Webhook Retries**: Combine with external systems?

---

## Testing Checklist

- [ ] Single notification to single channel succeeds
- [ ] Channel validation prevents invalid recipients
- [ ] Quiet hours prevent delivery during restricted times
- [ ] User preferences filter channels correctly
- [ ] Rate limiter blocks after N notifications
- [ ] Async concurrency: all channels execute in parallel  
- [ ] Retry backoff increases exponentially
- [ ] Failed delivery updates status to FAILED
- [ ] Template rendering substitutes all variables
- [ ] New channel registration works
- [ ] Batch send respects priority order
- [ ] Statistics aggregation is accurate

---

## Summary

The Notification System demonstrates:
- **Strategy Pattern** for pluggable channels
- **Chain of Responsibility** for priority routing
- **Template Method** for consistent pipelines
- **Async/await** for concurrency
- **Retry logic** for reliability
- **User preferences** for personalization

This scales to millions of notifications while maintaining flexibility and testability.

← [Splitwise](04-splitwise.md) | [Next: Rate Limiter →](06-rate-limiter.md)