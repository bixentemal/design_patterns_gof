# Observer

## Intent

Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

**Also Known As:** Publish-Subscribe, Dependents

## Problem It Solves

When your system needs to:
- Notify multiple objects about state changes
- Maintain consistency between related objects
- Decouple object that changes from objects that react
- Dynamic subscription to events

## Structure

```mermaid
classDiagram
    class Subject {
        -observers: List~Observer~
        +attach(observer)
        +detach(observer)
        +notify()
    }

    class ConcreteSubject {
        -state
        +getState()
        +setState(state)
    }

    class Observer {
        <<interface>>
        +update(subject)
    }

    class ConcreteObserver {
        -subject: Subject
        +update(subject)
    }

    Subject <|-- ConcreteSubject
    Observer <|.. ConcreteObserver
    Subject o--> Observer
    ConcreteObserver --> ConcreteSubject
```

## Participants

| Participant | Role |
|-------------|------|
| **Subject** | Knows observers; provides attach/detach interface |
| **Observer** | Defines update interface for objects to be notified |
| **ConcreteSubject** | Stores state; sends notification on change |
| **ConcreteObserver** | Maintains reference to subject; keeps state consistent |

## When to Use

- Change to one object requires changing others (unknown how many)
- Object should notify others without knowing who they are
- Abstraction has two aspects, one dependent on the other

## Example: Stock Price Tracker

```mermaid
classDiagram
    class Stock {
        -symbol: String
        -price: float
        -observers: List~StockObserver~
        +attach(observer)
        +detach(observer)
        +setPrice(price)
    }

    class StockObserver {
        <<interface>>
        +update(stock)
    }

    class PriceDisplay {
        +update(stock)
    }

    class PriceAlert {
        -threshold: float
        +update(stock)
    }

    class TradingBot {
        +update(stock)
    }

    Stock o--> StockObserver
    StockObserver <|.. PriceDisplay
    StockObserver <|.. PriceAlert
    StockObserver <|.. TradingBot
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from typing import List
from dataclasses import dataclass

# Observer interface
class StockObserver(ABC):
    @abstractmethod
    def update(self, stock: 'Stock') -> None:
        pass

# Subject
class Stock:
    def __init__(self, symbol: str, price: float):
        self._symbol = symbol
        self._price = price
        self._observers: List[StockObserver] = []

    @property
    def symbol(self) -> str:
        return self._symbol

    @property
    def price(self) -> float:
        return self._price

    @price.setter
    def price(self, value: float) -> None:
        self._price = value
        self._notify()

    def attach(self, observer: StockObserver) -> None:
        self._observers.append(observer)

    def detach(self, observer: StockObserver) -> None:
        self._observers.remove(observer)

    def _notify(self) -> None:
        for observer in self._observers:
            observer.update(self)

# Concrete Observers
class PriceDisplay(StockObserver):
    def __init__(self, name: str):
        self._name = name

    def update(self, stock: Stock) -> None:
        print(f"[{self._name}] {stock.symbol}: ${stock.price:.2f}")

class PriceAlert(StockObserver):
    def __init__(self, threshold: float, direction: str = "above"):
        self._threshold = threshold
        self._direction = direction

    def update(self, stock: Stock) -> None:
        if self._direction == "above" and stock.price > self._threshold:
            print(f"⚠️ ALERT: {stock.symbol} above ${self._threshold}! (${stock.price:.2f})")
        elif self._direction == "below" and stock.price < self._threshold:
            print(f"⚠️ ALERT: {stock.symbol} below ${self._threshold}! (${stock.price:.2f})")

class TradingBot(StockObserver):
    def __init__(self, buy_threshold: float, sell_threshold: float):
        self._buy_threshold = buy_threshold
        self._sell_threshold = sell_threshold

    def update(self, stock: Stock) -> None:
        if stock.price < self._buy_threshold:
            print(f"🤖 BOT: Buying {stock.symbol} at ${stock.price:.2f}")
        elif stock.price > self._sell_threshold:
            print(f"🤖 BOT: Selling {stock.symbol} at ${stock.price:.2f}")

# Usage
apple = Stock("AAPL", 150.00)

display = PriceDisplay("Terminal")
alert = PriceAlert(160.00, "above")
bot = TradingBot(buy_threshold=145.00, sell_threshold=165.00)

apple.attach(display)
apple.attach(alert)
apple.attach(bot)

print("--- Price Updates ---")
apple.price = 155.00
apple.price = 162.00
apple.price = 143.00
apple.price = 170.00
```

## Example: Event System (Modern Approach)

```python
from typing import Callable, Dict, List, Any
from dataclasses import dataclass
from enum import Enum, auto

class EventType(Enum):
    USER_LOGIN = auto()
    USER_LOGOUT = auto()
    ORDER_PLACED = auto()
    PAYMENT_RECEIVED = auto()

@dataclass
class Event:
    type: EventType
    data: Dict[str, Any]

class EventEmitter:
    def __init__(self):
        self._listeners: Dict[EventType, List[Callable[[Event], None]]] = {}

    def on(self, event_type: EventType, callback: Callable[[Event], None]) -> None:
        """Subscribe to an event type"""
        if event_type not in self._listeners:
            self._listeners[event_type] = []
        self._listeners[event_type].append(callback)

    def off(self, event_type: EventType, callback: Callable[[Event], None]) -> None:
        """Unsubscribe from an event type"""
        if event_type in self._listeners:
            self._listeners[event_type].remove(callback)

    def emit(self, event: Event) -> None:
        """Emit an event to all listeners"""
        if event.type in self._listeners:
            for callback in self._listeners[event.type]:
                callback(event)

# Services that react to events
class EmailService:
    def send_welcome(self, event: Event):
        print(f"📧 Sending welcome email to {event.data['email']}")

    def send_order_confirmation(self, event: Event):
        print(f"📧 Sending order confirmation #{event.data['order_id']}")

class AnalyticsService:
    def track_login(self, event: Event):
        print(f"📊 Tracking login for user {event.data['user_id']}")

    def track_order(self, event: Event):
        print(f"📊 Tracking order ${event.data['amount']}")

class LogService:
    def log(self, event: Event):
        print(f"📝 Log: {event.type.name} - {event.data}")

# Usage
emitter = EventEmitter()
email = EmailService()
analytics = AnalyticsService()
log = LogService()

# Subscribe
emitter.on(EventType.USER_LOGIN, email.send_welcome)
emitter.on(EventType.USER_LOGIN, analytics.track_login)
emitter.on(EventType.USER_LOGIN, log.log)
emitter.on(EventType.ORDER_PLACED, email.send_order_confirmation)
emitter.on(EventType.ORDER_PLACED, analytics.track_order)

# Emit events
print("--- User logs in ---")
emitter.emit(Event(EventType.USER_LOGIN, {
    "user_id": 123,
    "email": "user@example.com"
}))

print("\n--- Order placed ---")
emitter.emit(Event(EventType.ORDER_PLACED, {
    "order_id": "ORD-456",
    "user_id": 123,
    "amount": 99.99
}))
```

### Java Implementation

```java
interface Observer {
    void update(Stock stock);
}

class Stock {
    private String symbol;
    private double price;
    private List<Observer> observers = new ArrayList<>();

    public void attach(Observer observer) {
        observers.add(observer);
    }

    public void detach(Observer observer) {
        observers.remove(observer);
    }

    public void setPrice(double price) {
        this.price = price;
        notifyObservers();
    }

    private void notifyObservers() {
        for (Observer observer : observers) {
            observer.update(this);
        }
    }

    // Getters
    public String getSymbol() { return symbol; }
    public double getPrice() { return price; }
}

class PriceDisplay implements Observer {
    public void update(Stock stock) {
        System.out.println(stock.getSymbol() + ": $" + stock.getPrice());
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **GUI Frameworks** | Event listeners (click, change) |
| **Data Binding** | Model-View updates |
| **Message Queues** | Pub/sub systems |
| **Reactive Programming** | RxJS, RxJava, ReactiveX |
| **Social Media** | Follower notifications |
| **Stock Markets** | Price feeds |

## Push vs Pull

| Push Model | Pull Model |
|------------|------------|
| Subject sends data in update | Subject sends only notification |
| Observer receives all data | Observer queries what it needs |
| May send unnecessary data | More efficient but more coupling |

## Consequences

| Pros | Cons |
|------|------|
| Loose coupling | Observers notified in random order |
| Dynamic relationships | Unexpected updates if not careful |
| Broadcast communication | Memory leaks if not unsubscribed |

## Related Patterns

- **Mediator**: Can be used to encapsulate Observer
- **Singleton**: Subject is often a Singleton
- **Command**: Can encapsulate the notification
