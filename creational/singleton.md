# Singleton

## Intent

Ensure a class only has one instance, and provide a global point of access to it.

## Problem It Solves

When your system needs to:
- Exactly one instance of a class, accessible globally
- Controlled access to a sole instance
- Lazy initialization of the instance
- A single point of coordination (logging, config, connection pools)

## Structure

```mermaid
classDiagram
    class Singleton {
        -instance: Singleton$
        -Singleton()
        +getInstance()$ Singleton
        +operation()
    }

    note for Singleton "- Private constructor\n- Static instance variable\n- Static accessor method"
```

## Participants

| Participant | Role |
|-------------|------|
| **Singleton** | Defines Instance() operation for accessing unique instance; may create its own unique instance |

## When to Use

- There must be exactly one instance of a class
- The instance must be accessible from a well-known access point
- The sole instance should be extensible by subclassing
- You need stricter control than global variables provide

## Example: Application Logger

```mermaid
classDiagram
    class Logger {
        -instance: Logger$
        -logFile: File
        -Logger()
        +getInstance()$ Logger
        +log(message)
        +error(message)
        +warning(message)
    }

    class Application {
        +run()
    }

    class Service {
        +process()
    }

    Application ..> Logger : uses
    Service ..> Logger : uses
```

### Python Implementation

```python
import threading
from typing import Optional

class Logger:
    _instance: Optional['Logger'] = None
    _lock: threading.Lock = threading.Lock()

    def __new__(cls) -> 'Logger':
        if cls._instance is None:
            with cls._lock:
                # Double-check locking
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
                    cls._instance._initialized = False
        return cls._instance

    def __init__(self):
        if self._initialized:
            return
        self._initialized = True
        self._log_file = "app.log"
        print(f"Logger initialized with file: {self._log_file}")

    def log(self, message: str) -> None:
        print(f"[LOG] {message}")

    def error(self, message: str) -> None:
        print(f"[ERROR] {message}")

    def warning(self, message: str) -> None:
        print(f"[WARNING] {message}")

# Usage
logger1 = Logger()
logger2 = Logger()

print(logger1 is logger2)  # True - same instance

logger1.log("Application started")
logger2.error("Something went wrong")
```

### Python - Metaclass Approach (Recommended)

```python
class SingletonMeta(type):
    """Thread-safe Singleton metaclass"""
    _instances = {}
    _lock = threading.Lock()

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            with cls._lock:
                if cls not in cls._instances:
                    instance = super().__call__(*args, **kwargs)
                    cls._instances[cls] = instance
        return cls._instances[cls]

class Logger(metaclass=SingletonMeta):
    def __init__(self):
        self.log_file = "app.log"

    def log(self, message: str):
        print(f"[LOG] {message}")

# Usage
logger1 = Logger()
logger2 = Logger()
assert logger1 is logger2
```

### Python - Module-Level Singleton (Simplest)

```python
# logger.py
class _Logger:
    def __init__(self):
        self.log_file = "app.log"

    def log(self, message: str):
        print(f"[LOG] {message}")

# Module-level singleton instance
logger = _Logger()

# Usage in other files:
# from logger import logger
# logger.log("Hello")
```

### Java Implementation

```java
// Thread-safe Singleton with double-checked locking
public class Logger {
    private static volatile Logger instance;
    private String logFile;

    private Logger() {
        this.logFile = "app.log";
        System.out.println("Logger initialized");
    }

    public static Logger getInstance() {
        if (instance == null) {
            synchronized (Logger.class) {
                if (instance == null) {
                    instance = new Logger();
                }
            }
        }
        return instance;
    }

    public void log(String message) {
        System.out.println("[LOG] " + message);
    }

    public void error(String message) {
        System.out.println("[ERROR] " + message);
    }
}

// Usage
class Application {
    public static void main(String[] args) {
        Logger logger = Logger.getInstance();
        logger.log("Application started");

        Logger anotherRef = Logger.getInstance();
        System.out.println(logger == anotherRef);  // true
    }
}
```

### Java - Enum Singleton (Recommended)

```java
// Enum-based singleton (simplest and safest in Java)
public enum Logger {
    INSTANCE;

    private String logFile = "app.log";

    public void log(String message) {
        System.out.println("[LOG] " + message);
    }

    public void error(String message) {
        System.out.println("[ERROR] " + message);
    }
}

// Usage
class Application {
    public static void main(String[] args) {
        Logger.INSTANCE.log("Application started");
    }
}
```

### Java - Initialization-on-demand Holder

```java
public class Logger {
    private Logger() {}

    // Holder class loaded only when getInstance() is called
    private static class Holder {
        private static final Logger INSTANCE = new Logger();
    }

    public static Logger getInstance() {
        return Holder.INSTANCE;
    }

    public void log(String message) {
        System.out.println("[LOG] " + message);
    }
}
```

## Thread Safety Considerations

| Approach | Thread-Safe | Lazy | Notes |
|----------|-------------|------|-------|
| Eager initialization | Yes | No | Simple but wastes resources if unused |
| Synchronized method | Yes | Yes | Performance overhead on every call |
| Double-checked locking | Yes | Yes | Requires volatile in Java |
| Holder idiom (Java) | Yes | Yes | Recommended for Java |
| Enum (Java) | Yes | No | Simplest and safest for Java |
| Module singleton (Python) | Yes* | No | *Thread-safe for import |
| Metaclass (Python) | Yes | Yes | Most Pythonic approach |

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Logging** | Application-wide logger |
| **Configuration** | App config/settings manager |
| **Connection Pools** | Database connection pool |
| **Caches** | Application cache |
| **Hardware Access** | Printer spooler, device drivers |
| **Service Locators** | Dependency injection containers |

## Consequences

| Pros | Cons |
|------|------|
| Controlled access to sole instance | Global state (hidden dependencies) |
| Reduced namespace pollution | Hard to unit test |
| Permits subclassing | Violates Single Responsibility Principle |
| Can control number of instances | Can mask poor design |
| Lazy initialization possible | Thread-safety complexity |

## Anti-Pattern Concerns

Singleton is often considered an anti-pattern because:

1. **Hidden dependencies**: Classes using singletons have hidden dependencies
2. **Global state**: Makes reasoning about code harder
3. **Testing difficulty**: Hard to mock or substitute
4. **Tight coupling**: Classes become coupled to the singleton

### Better Alternatives

```python
# Instead of Singleton, use Dependency Injection
class Service:
    def __init__(self, logger):  # Inject dependency
        self.logger = logger

    def process(self):
        self.logger.log("Processing...")

# In production
logger = Logger()
service = Service(logger)

# In tests
mock_logger = MockLogger()
service = Service(mock_logger)
```

## Related Patterns

- **Abstract Factory, Builder, Prototype**: Can be implemented as Singletons
- **Facade**: Often a Singleton when one facade is sufficient
- **State**: State objects are often Singletons
