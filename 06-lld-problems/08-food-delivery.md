← [Cache System](07-cache-system.md) | [Next: Ride Sharing →](09-ride-sharing.md)

# Food Delivery App

## Requirements

1. **Restaurants**: Maintain menus and menu items with prices/availability
2. **Users**: Browse restaurants, search items, create orders, rate restaurants/deliveries
3. **Orders**: Full lifecycle tracking (PLACED → CONFIRMED → PREPARING → PICKED_UP → DELIVERED)
4. **Delivery Agents**: Accept orders, receive assignments, update status
5. **Real-time Updates**: Users and agents see live order status
6. **Ratings & Reviews**: Rate restaurants and delivery quality
7. **Delivery Assignment**: Match orders to agents using strategies (nearest, highest-rated, least-busy)

## Core Classes

```python
from enum import Enum
from dataclasses import dataclass, field
from typing import List, Dict, Optional, Callable
from datetime import datetime
from threading import Lock, Event
from queue import PriorityQueue
import heapq
from abc import ABC, abstractmethod

class OrderStatus(Enum):
    PLACED = 1
    CONFIRMED = 2
    PREPARING = 3
    PICKED_UP = 4
    DELIVERED = 5
    CANCELLED = 6

class UserRole(Enum):
    CUSTOMER = 1
    DELIVERY_AGENT = 2
    RESTAURANT = 3

@dataclass
class Location:
    latitude: float
    longitude: float
    
    def distance_to(self, other: "Location") -> float:
        # Simplified Euclidean distance
        return ((self.latitude - other.latitude) ** 2 + 
                (self.longitude - other.longitude) ** 2) ** 0.5

@dataclass
class MenuItem:
    id: str
    name: str
    description: str
    price: float
    is_available: bool = True
    preparation_time: int = 15  # minutes
    
    def __lt__(self, other):
        return self.id < other.id

@dataclass
class Menu:
    restaurant_id: str
    items: Dict[str, MenuItem] = field(default_factory=dict)
    
    def add_item(self, item: MenuItem):
        self.items[item.id] = item
    
    def update_availability(self, item_id: str, available: bool):
        if item_id in self.items:
            self.items[item_id].is_available = available

@dataclass
class OrderItem:
    menu_item: MenuItem
    quantity: int
    special_instructions: str = ""
    
    def get_price(self) -> float:
        return self.menu_item.price * self.quantity

@dataclass
class Order:
    id: str
    user_id: str
    restaurant_id: str
    items: List[OrderItem]
    delivery_location: Location
    created_at: datetime = field(default_factory=datetime.now)
    status: OrderStatus = OrderStatus.PLACED
    assigned_agent_id: Optional[str] = None
    estimated_delivery_time: Optional[datetime] = None
    status_lock: Lock = field(default_factory=Lock)
    observers: List[Callable] = field(default_factory=list)
    
    def get_total(self) -> float:
        return sum(item.get_price() for item in self.items)
    
    def update_status(self, new_status: OrderStatus):
        with self.status_lock:
            if self._can_transition(self.status, new_status):
                self.status = new_status
                self._notify_observers()
            else:
                raise ValueError(f"Invalid status transition: {self.status} -> {new_status}")
    
    def _can_transition(self, current: OrderStatus, next_status: OrderStatus) -> bool:
        valid_transitions = {
            OrderStatus.PLACED: [OrderStatus.CONFIRMED, OrderStatus.CANCELLED],
            OrderStatus.CONFIRMED: [OrderStatus.PREPARING, OrderStatus.CANCELLED],
            OrderStatus.PREPARING: [OrderStatus.PICKED_UP],
            OrderStatus.PICKED_UP: [OrderStatus.DELIVERED],
            OrderStatus.DELIVERED: [],
            OrderStatus.CANCELLED: [],
        }
        return next_status in valid_transitions.get(current, [])
    
    def add_observer(self, callback: Callable):
        self.observers.append(callback)
    
    def _notify_observers(self):
        for callback in self.observers:
            callback(self)

@dataclass
class User:
    id: str
    name: str
    email: str
    location: Location
    phone: str
    role: UserRole = UserRole.CUSTOMER
    ratings_given: List["Rating"] = field(default_factory=list)

@dataclass
class DeliveryAgent:
    id: str
    name: str
    location: Location
    is_available: bool = True
    current_order_id: Optional[str] = None
    completed_orders: int = 0
    avg_rating: float = 4.5
    pending_orders: List[str] = field(default_factory=list)
    location_lock: Lock = field(default_factory=Lock)
    
    def update_location(self, new_location: Location):
        with self.location_lock:
            self.location = new_location
    
    def accept_order(self, order_id: str):
        self.current_order_id = order_id
        self.is_available = False
        self.pending_orders.append(order_id)
    
    def complete_order(self):
        self.current_order_id = None
        self.is_available = True
        self.completed_orders += 1
        if self.pending_orders:
            self.pending_orders.pop(0)

@dataclass
class Restaurant:
    id: str
    name: str
    location: Location
    menu: Menu
    avg_rating: float = 4.5
    is_open: bool = True
    orders: Dict[str, Order] = field(default_factory=dict)
    
    def create_order(self, user_id: str, items: List[OrderItem], 
                    delivery_location: Location) -> Order:
        order = Order(
            id=f"order_{len(self.orders)}",
            user_id=user_id,
            restaurant_id=self.id,
            items=items,
            delivery_location=delivery_location
        )
        self.orders[order.id] = order
        return order

@dataclass
class Rating:
    id: str
    order_id: str
    rater_id: str
    target_id: str  # restaurant or agent
    score: int  # 1-5
    comment: str
    created_at: datetime = field(default_factory=datetime.now)
```

## Design Patterns

### 1. State Pattern: Order Lifecycle
Orders transition through defined states using the state machine implemented in `_can_transition()` and `update_status()`.

### 2. Observer Pattern: Real-time Status Updates
Users and agents subscribe to order changes via `add_observer()`. When order status changes, all observers get notified.

### 3. Strategy Pattern: Delivery Assignment
```python
class DeliveryAssignmentStrategy(ABC):
    @abstractmethod
    def select_agent(self, order: Order, 
                    available_agents: List[DeliveryAgent]) -> Optional[DeliveryAgent]:
        pass

class NearestAgentStrategy(DeliveryAssignmentStrategy):
    def select_agent(self, order: Order, available_agents: List[DeliveryAgent]) -> Optional[DeliveryAgent]:
        if not available_agents:
            return None
        return min(available_agents, 
                  key=lambda a: a.location.distance_to(order.delivery_location))

class HighestRatedStrategy(DeliveryAssignmentStrategy):
    def select_agent(self, order: Order, available_agents: List[DeliveryAgent]) -> Optional[DeliveryAgent]:
        if not available_agents:
            return None
        return max(available_agents, key=lambda a: a.avg_rating)

class LeastBusyStrategy(DeliveryAssignmentStrategy):
    def select_agent(self, order: Order, available_agents: List[DeliveryAgent]) -> Optional[DeliveryAgent]:
        if not available_agents:
            return None
        return min(available_agents, key=lambda a: len(a.pending_orders))
```

## Core Services

```python
from threading import Thread
import time

class OrderManagementService:
    def __init__(self, assignment_strategy: DeliveryAssignmentStrategy):
        self.orders: Dict[str, Order] = {}
        self.restaurants: Dict[str, Restaurant] = {}
        self.users: Dict[str, User] = {}
        self.agents: Dict[str, DeliveryAgent] = {}
        self.assignment_strategy = assignment_strategy
        self.orders_lock = Lock()
        self.agents_lock = Lock()
    
    def place_order(self, user_id: str, restaurant_id: str, 
                   item_ids: List[str], delivery_location: Location) -> Order:
        restaurant = self.restaurants[restaurant_id]
        items = [OrderItem(
            menu_item=restaurant.menu.items[item_id],
            quantity=1
        ) for item_id in item_ids]
        
        order = restaurant.create_order(user_id, items, delivery_location)
        with self.orders_lock:
            self.orders[order.id] = order
        
        # Subscribe user to order updates
        user = self.users[user_id]
        order.add_observer(lambda o: self._notify_user(user, o))
        
        return order
    
    def confirm_order(self, order_id: str):
        with self.orders_lock:
            order = self.orders[order_id]
            order.update_status(OrderStatus.CONFIRMED)
            self._assign_delivery_agent(order)
    
    def _assign_delivery_agent(self, order: Order):
        with self.agents_lock:
            available_agents = [a for a in self.agents.values() 
                              if a.is_available]
        
        agent = self.assignment_strategy.select_agent(order, available_agents)
        if agent:
            order.assigned_agent_id = agent.id
            agent.accept_order(order.id)
            order.estimated_delivery_time = datetime.now() + \
                self._estimate_delivery_time(order, agent)
            self._notify_agent(agent, order)
    
    def _estimate_delivery_time(self, order: Order, agent: DeliveryAgent) -> timedelta:
        from datetime import timedelta
        distance = agent.location.distance_to(order.delivery_location)
        # Assume 5 min travel per unit distance + prep time
        return timedelta(minutes=max(15, int(distance * 5) + 15))
    
    def _notify_user(self, user: User, order: Order):
        print(f"[USER {user.id}] Order {order.id} status: {order.status}")
    
    def _notify_agent(self, agent: DeliveryAgent, order: Order):
        print(f"[AGENT {agent.id}] New delivery: {order.id} to {order.delivery_location}")
    
    def update_order_status(self, order_id: str, status: OrderStatus):
        with self.orders_lock:
            order = self.orders[order_id]
            order.update_status(status)
    
    def rate_order(self, order_id: str, rater_id: str, target_id: str, 
                  score: int, comment: str) -> Rating:
        rating = Rating(
            id=f"rating_{order_id}_{rater_id}",
            order_id=order_id,
            rater_id=rater_id,
            target_id=target_id,
            score=score,
            comment=comment
        )
        # Update ratings for restaurant or agent
        if target_id in self.restaurants:
            self._update_restaurant_rating(target_id, score)
        elif target_id in self.agents:
            self._update_agent_rating(target_id, score)
        
        return rating
    
    def _update_restaurant_rating(self, restaurant_id: str, score: int):
        restaurant = self.restaurants[restaurant_id]
        restaurant.avg_rating = (restaurant.avg_rating + score) / 2
    
    def _update_agent_rating(self, agent_id: str, score: int):
        agent = self.agents[agent_id]
        agent.avg_rating = (agent.avg_rating + score) / 2
```

## Concurrency Considerations

1. **Order Status Updates**: Use `order.status_lock` to prevent race conditions during state transitions
2. **Agent Location Updates**: Use `agent.location_lock` for concurrent location service updates
3. **Assignment Conflicts**: Use `agents_lock` when assigning orders to prevent double-booking
4. **Real-time Notifications**: Use thread pools or event-driven architecture (pub/sub) for scalability

## Extensibility

1. **Payment Processing**: Add `PaymentService` with Strategy pattern for different methods
2. **Promotions/Discounts**: Implement `PromoCode` and `Discount` strategies
3. **Surge Pricing**: Add demand-based multiplier to delivery fees
4. **Multiple Assignments**: Support batch order assignments using load balancing
5. **Cancellation Policy**: Implement refund logic based on order stage
6. **Scheduled Orders**: Add timezone and future-date support

## Tradeoffs

| Aspect | Choice | Reasoning |
|--------|--------|-----------|
| **Assignment Strategy** | Pluggable via Strategy | Allows switching without code changes; can A/B test |
| **Status Updates** | Synchronous Observer | Simple, immediate; could use async/queue for scale |
| **Delivery Time Estimation** | Simplified distance calc | Production: use real routing API (Google Maps) |
| **Agent Availability** | In-memory boolean | Real system: use Redis for distributed tracking |
| **Ratings Storage** | Dataclass list | Production: database; need indexing by target_id |

## Follow-ups & Variations

1. **Batch Orders**: Restaurant prepares multiple orders together for efficiency
2. **Order Pooling**: Combine nearby deliveries into single trip (traveling salesman)
3. **Dynamic Pricing**: Adjust prices based on demand and supply
4. **Estimated Wait Times**: Machine learning model trained on historical data
5. **Agent Behavior**: Simulate traffic, accidents, and customer delays
6. **Subscription Models**: Premium delivery membership for faster/cheaper deliveries
7. **Advanced Matching**: Use ML to predict agent performance by location/time

## ELI10: Explain Like I'm 10

Imagine you own a restaurant and people want food delivered. You need to:
1. **Take the order**: Write down what food someone wants
2. **Make it**: Your kitchen prepares the food
3. **Send it out**: Pick someone (delivery person) to take it to the customer
4. **Track it**: You want to know where it is on the way
5. **Rate it**: After delivery, did it arrive hot? Was the person nice?

Our system does exactly this with code! Orders change status (PLACED → DELIVERED), different people (agents) get picked based on who's closest, and we tell everyone what's happening in real-time.

## Implementation Checklist

- [ ] Define `OrderStatus` enum with valid transitions
- [ ] Implement `Order` state machine with transition validation
- [ ] Create thread-safe `DeliveryAgent` with location tracking
- [ ] Implement three assignment strategies (Nearest, Rated, Busy)
- [ ] Build `OrderManagementService` with assignment logic
- [ ] Add observer pattern for real-time status notifications
- [ ] Implement rating system with average score calculations
- [ ] Test concurrent order placements (race conditions)
- [ ] Test invalid state transitions (error handling)
- [ ] Benchmark assignment strategies with 1000+ agents
- [ ] Design distributed state management for horizontal scaling
- [ ] Add logging/telemetry for delivery metrics

← [Cache System](07-cache-system.md) | [Next: Ride Sharing →](09-ride-sharing.md)