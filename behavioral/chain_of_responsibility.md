# Chain of Responsibility

## Intent

Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it.

## Problem It Solves

When your system needs to:
- Allow multiple objects to handle a request without coupling sender to receiver
- Issue a request to one of several objects without specifying the receiver explicitly
- Dynamically specify the set of objects that can handle a request

## Structure

```mermaid
classDiagram
    class Handler {
        <<abstract>>
        #successor: Handler
        +setNext(Handler) Handler
        +handle(request)
    }

    class ConcreteHandler1 {
        +handle(request)
    }

    class ConcreteHandler2 {
        +handle(request)
    }

    class Client

    Handler <|-- ConcreteHandler1
    Handler <|-- ConcreteHandler2
    Handler --> Handler : successor
    Client --> Handler
```

## Participants

| Participant | Role |
|-------------|------|
| **Handler** | Defines interface; optionally implements successor link |
| **ConcreteHandler** | Handles requests it's responsible for; can access successor |
| **Client** | Initiates request to a handler in the chain |

## When to Use

- More than one object may handle a request, and handler isn't known beforehand
- Want to issue request without specifying the receiver explicitly
- Set of handlers should be specified dynamically

## Example: Support Ticket System

```mermaid
classDiagram
    class SupportHandler {
        <<abstract>>
        #next: SupportHandler
        +setNext(handler) SupportHandler
        +handle(ticket) String
    }

    class Level1Support {
        +handle(ticket) String
    }

    class Level2Support {
        +handle(ticket) String
    }

    class Level3Support {
        +handle(ticket) String
    }

    class ManagerSupport {
        +handle(ticket) String
    }

    SupportHandler <|-- Level1Support
    SupportHandler <|-- Level2Support
    SupportHandler <|-- Level3Support
    SupportHandler <|-- ManagerSupport
    SupportHandler --> SupportHandler : next
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from enum import IntEnum

class Priority(IntEnum):
    LOW = 1
    MEDIUM = 2
    HIGH = 3
    CRITICAL = 4

@dataclass
class Ticket:
    id: str
    description: str
    priority: Priority

# Handler base class
class SupportHandler(ABC):
    def __init__(self):
        self._next: SupportHandler | None = None

    def set_next(self, handler: 'SupportHandler') -> 'SupportHandler':
        self._next = handler
        return handler

    @abstractmethod
    def handle(self, ticket: Ticket) -> str | None:
        pass

    def pass_to_next(self, ticket: Ticket) -> str | None:
        if self._next:
            return self._next.handle(ticket)
        return None

# Concrete Handlers
class Level1Support(SupportHandler):
    def handle(self, ticket: Ticket) -> str | None:
        if ticket.priority == Priority.LOW:
            return f"Level 1: Handled ticket {ticket.id} - {ticket.description}"
        print(f"Level 1: Escalating ticket {ticket.id}")
        return self.pass_to_next(ticket)

class Level2Support(SupportHandler):
    def handle(self, ticket: Ticket) -> str | None:
        if ticket.priority == Priority.MEDIUM:
            return f"Level 2: Handled ticket {ticket.id} - {ticket.description}"
        print(f"Level 2: Escalating ticket {ticket.id}")
        return self.pass_to_next(ticket)

class Level3Support(SupportHandler):
    def handle(self, ticket: Ticket) -> str | None:
        if ticket.priority == Priority.HIGH:
            return f"Level 3: Handled ticket {ticket.id} - {ticket.description}"
        print(f"Level 3: Escalating ticket {ticket.id}")
        return self.pass_to_next(ticket)

class ManagerSupport(SupportHandler):
    def handle(self, ticket: Ticket) -> str | None:
        return f"Manager: Handled CRITICAL ticket {ticket.id} - {ticket.description}"

# Build the chain
level1 = Level1Support()
level2 = Level2Support()
level3 = Level3Support()
manager = ManagerSupport()

level1.set_next(level2).set_next(level3).set_next(manager)

# Process tickets
tickets = [
    Ticket("T-001", "Password reset", Priority.LOW),
    Ticket("T-002", "Email not syncing", Priority.MEDIUM),
    Ticket("T-003", "Server down", Priority.HIGH),
    Ticket("T-004", "Data breach detected", Priority.CRITICAL),
]

for ticket in tickets:
    print(f"\nProcessing: {ticket}")
    result = level1.handle(ticket)
    print(f"Result: {result}")
```

## Example: HTTP Middleware

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Callable

@dataclass
class Request:
    path: str
    method: str
    headers: dict
    user: str | None = None

@dataclass
class Response:
    status: int
    body: str

class Middleware(ABC):
    def __init__(self):
        self._next: Middleware | None = None

    def set_next(self, middleware: 'Middleware') -> 'Middleware':
        self._next = middleware
        return middleware

    @abstractmethod
    def handle(self, request: Request) -> Response:
        pass

    def next(self, request: Request) -> Response:
        if self._next:
            return self._next.handle(request)
        return Response(404, "Not Found")

class AuthMiddleware(Middleware):
    def handle(self, request: Request) -> Response:
        auth_header = request.headers.get("Authorization")
        if not auth_header:
            return Response(401, "Unauthorized")
        request.user = auth_header.split()[-1]  # Simplified
        print(f"Auth: User authenticated as {request.user}")
        return self.next(request)

class LoggingMiddleware(Middleware):
    def handle(self, request: Request) -> Response:
        print(f"Log: {request.method} {request.path}")
        response = self.next(request)
        print(f"Log: Response {response.status}")
        return response

class RateLimitMiddleware(Middleware):
    def __init__(self, max_requests: int = 100):
        super().__init__()
        self._count = 0
        self._max = max_requests

    def handle(self, request: Request) -> Response:
        self._count += 1
        if self._count > self._max:
            return Response(429, "Too Many Requests")
        return self.next(request)

class RouterMiddleware(Middleware):
    def __init__(self):
        super().__init__()
        self._routes: dict = {}

    def add_route(self, path: str, handler: Callable):
        self._routes[path] = handler

    def handle(self, request: Request) -> Response:
        handler = self._routes.get(request.path)
        if handler:
            return handler(request)
        return Response(404, "Not Found")

# Build middleware chain
logging = LoggingMiddleware()
auth = AuthMiddleware()
rate_limit = RateLimitMiddleware()
router = RouterMiddleware()

router.add_route("/api/users", lambda r: Response(200, "Users list"))

logging.set_next(rate_limit).set_next(auth).set_next(router)

# Process request
request = Request(
    path="/api/users",
    method="GET",
    headers={"Authorization": "Bearer user123"}
)
response = logging.handle(request)
print(f"Final: {response}")
```

### Java Implementation

```java
abstract class SupportHandler {
    protected SupportHandler next;

    public SupportHandler setNext(SupportHandler handler) {
        this.next = handler;
        return handler;
    }

    public abstract String handle(Ticket ticket);

    protected String passToNext(Ticket ticket) {
        if (next != null) {
            return next.handle(ticket);
        }
        return null;
    }
}

class Level1Support extends SupportHandler {
    public String handle(Ticket ticket) {
        if (ticket.getPriority() == Priority.LOW) {
            return "Level 1: Handled " + ticket.getId();
        }
        return passToNext(ticket);
    }
}

class Level2Support extends SupportHandler {
    public String handle(Ticket ticket) {
        if (ticket.getPriority() == Priority.MEDIUM) {
            return "Level 2: Handled " + ticket.getId();
        }
        return passToNext(ticket);
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Web Frameworks** | Middleware chains (Express, Django) |
| **GUI Events** | Event bubbling in DOM |
| **Logging** | Log level handlers |
| **Approval Systems** | Expense approval workflows |
| **Exception Handling** | Try-catch chains |
| **Filters** | Servlet filters |

## Consequences

| Pros | Cons |
|------|------|
| Reduced coupling | Request might go unhandled |
| Flexibility in assigning responsibilities | No guarantee of being handled |
| Dynamic chain configuration | Can be hard to debug |

## Related Patterns

- **Composite**: Parent can act as successor
- **Command**: Can be used with Chain to queue commands
