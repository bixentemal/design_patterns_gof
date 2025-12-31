# Decorator

## Intent

Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

**Also Known As:** Wrapper

## Problem It Solves

When your system needs to:
- Add responsibilities to objects dynamically and transparently
- Remove responsibilities at runtime
- Avoid subclass explosion from combining features
- Extend behavior without modifying existing classes

## Structure

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation()
    }

    class ConcreteComponent {
        +operation()
    }

    class Decorator {
        <<abstract>>
        -component: Component
        +operation()
    }

    class ConcreteDecoratorA {
        +operation()
        +addedBehavior()
    }

    class ConcreteDecoratorB {
        -addedState
        +operation()
    }

    Component <|.. ConcreteComponent
    Component <|.. Decorator
    Decorator <|-- ConcreteDecoratorA
    Decorator <|-- ConcreteDecoratorB
    Decorator o--> Component
```

## Participants

| Participant | Role |
|-------------|------|
| **Component** | Defines interface for objects that can have responsibilities added |
| **ConcreteComponent** | Defines an object to which responsibilities can be attached |
| **Decorator** | Maintains reference to Component and conforms to Component interface |
| **ConcreteDecorator** | Adds responsibilities to the component |

## When to Use

- Add responsibilities to objects dynamically and transparently
- For responsibilities that can be withdrawn
- When extension by subclassing is impractical
- When you need to combine features flexibly

## Example: Coffee Shop Ordering System

```mermaid
classDiagram
    class Beverage {
        <<interface>>
        +getDescription() String
        +getCost() float
    }

    class Espresso {
        +getDescription() String
        +getCost() float
    }

    class HouseBlend {
        +getDescription() String
        +getCost() float
    }

    class CondimentDecorator {
        <<abstract>>
        #beverage: Beverage
        +getDescription() String
    }

    class Milk {
        +getDescription() String
        +getCost() float
    }

    class Mocha {
        +getDescription() String
        +getCost() float
    }

    class Whip {
        +getDescription() String
        +getCost() float
    }

    Beverage <|.. Espresso
    Beverage <|.. HouseBlend
    Beverage <|.. CondimentDecorator
    CondimentDecorator <|-- Milk
    CondimentDecorator <|-- Mocha
    CondimentDecorator <|-- Whip
    CondimentDecorator o--> Beverage
```

### Python Implementation

```python
from abc import ABC, abstractmethod

# Component
class Beverage(ABC):
    @abstractmethod
    def get_description(self) -> str:
        pass

    @abstractmethod
    def get_cost(self) -> float:
        pass

# Concrete Components
class Espresso(Beverage):
    def get_description(self) -> str:
        return "Espresso"

    def get_cost(self) -> float:
        return 1.99

class HouseBlend(Beverage):
    def get_description(self) -> str:
        return "House Blend Coffee"

    def get_cost(self) -> float:
        return 0.89

# Decorator Base
class CondimentDecorator(Beverage):
    def __init__(self, beverage: Beverage):
        self._beverage = beverage

    @abstractmethod
    def get_description(self) -> str:
        pass

# Concrete Decorators
class Milk(CondimentDecorator):
    def get_description(self) -> str:
        return f"{self._beverage.get_description()}, Milk"

    def get_cost(self) -> float:
        return self._beverage.get_cost() + 0.30

class Mocha(CondimentDecorator):
    def get_description(self) -> str:
        return f"{self._beverage.get_description()}, Mocha"

    def get_cost(self) -> float:
        return self._beverage.get_cost() + 0.40

class Whip(CondimentDecorator):
    def get_description(self) -> str:
        return f"{self._beverage.get_description()}, Whip"

    def get_cost(self) -> float:
        return self._beverage.get_cost() + 0.25

class Vanilla(CondimentDecorator):
    def get_description(self) -> str:
        return f"{self._beverage.get_description()}, Vanilla"

    def get_cost(self) -> float:
        return self._beverage.get_cost() + 0.35

# Usage
beverage = Espresso()
print(f"{beverage.get_description()}: ${beverage.get_cost():.2f}")
# Espresso: $1.99

# Double mocha with whip
beverage2 = Espresso()
beverage2 = Mocha(beverage2)
beverage2 = Mocha(beverage2)
beverage2 = Whip(beverage2)
print(f"{beverage2.get_description()}: ${beverage2.get_cost():.2f}")
# Espresso, Mocha, Mocha, Whip: $3.04

# House blend with milk and vanilla
beverage3 = HouseBlend()
beverage3 = Milk(beverage3)
beverage3 = Vanilla(beverage3)
print(f"{beverage3.get_description()}: ${beverage3.get_cost():.2f}")
# House Blend Coffee, Milk, Vanilla: $1.54
```

### Java Implementation

```java
// Component
interface Beverage {
    String getDescription();
    double getCost();
}

// Concrete Components
class Espresso implements Beverage {
    public String getDescription() { return "Espresso"; }
    public double getCost() { return 1.99; }
}

class HouseBlend implements Beverage {
    public String getDescription() { return "House Blend Coffee"; }
    public double getCost() { return 0.89; }
}

// Decorator Base
abstract class CondimentDecorator implements Beverage {
    protected Beverage beverage;

    public CondimentDecorator(Beverage beverage) {
        this.beverage = beverage;
    }
}

// Concrete Decorators
class Milk extends CondimentDecorator {
    public Milk(Beverage beverage) { super(beverage); }
    public String getDescription() { return beverage.getDescription() + ", Milk"; }
    public double getCost() { return beverage.getCost() + 0.30; }
}

class Mocha extends CondimentDecorator {
    public Mocha(Beverage beverage) { super(beverage); }
    public String getDescription() { return beverage.getDescription() + ", Mocha"; }
    public double getCost() { return beverage.getCost() + 0.40; }
}

// Usage
class CoffeeShop {
    public static void main(String[] args) {
        Beverage drink = new Espresso();
        drink = new Mocha(drink);
        drink = new Mocha(drink);
        System.out.println(drink.getDescription() + ": $" + drink.getCost());
    }
}
```

## Example: Python I/O Decorators

```python
# Python's I/O system is a real-world decorator example
from io import BufferedReader, FileIO, TextIOWrapper

# FileIO -> BufferedReader -> TextIOWrapper
# Each layer adds functionality

# Conceptual example
class DataSource:
    def write(self, data: str) -> None:
        pass

    def read(self) -> str:
        pass

class FileDataSource(DataSource):
    def __init__(self, filename: str):
        self.filename = filename

    def write(self, data: str) -> None:
        with open(self.filename, 'w') as f:
            f.write(data)

    def read(self) -> str:
        with open(self.filename, 'r') as f:
            return f.read()

class DataSourceDecorator(DataSource):
    def __init__(self, source: DataSource):
        self._source = source

    def write(self, data: str) -> None:
        self._source.write(data)

    def read(self) -> str:
        return self._source.read()

class EncryptionDecorator(DataSourceDecorator):
    def write(self, data: str) -> None:
        encrypted = self._encrypt(data)
        super().write(encrypted)

    def read(self) -> str:
        return self._decrypt(super().read())

    def _encrypt(self, data: str) -> str:
        return ''.join(chr(ord(c) + 1) for c in data)

    def _decrypt(self, data: str) -> str:
        return ''.join(chr(ord(c) - 1) for c in data)

class CompressionDecorator(DataSourceDecorator):
    def write(self, data: str) -> None:
        compressed = self._compress(data)
        super().write(compressed)

    def read(self) -> str:
        return self._decompress(super().read())

    def _compress(self, data: str) -> str:
        return f"[compressed]{data}"

    def _decompress(self, data: str) -> str:
        return data.replace("[compressed]", "")

# Stack decorators
source = FileDataSource("data.txt")
source = CompressionDecorator(source)
source = EncryptionDecorator(source)
source.write("Hello World")
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **I/O Streams** | BufferedInputStream, GZIPOutputStream |
| **Web Frameworks** | Middleware (logging, auth, caching) |
| **GUI** | Scroll bars, borders on components |
| **Text Processing** | Formatting, encryption, compression |
| **Logging** | Adding timestamps, formatting, filtering |

## Decorator vs Inheritance

| Decorator | Inheritance |
|-----------|-------------|
| Runtime flexibility | Compile-time fixed |
| Combine multiple features | Single inheritance chain |
| Can remove features | Features are permanent |
| Many small classes | Fewer, larger classes |
| Open/Closed compliant | Requires modification |

## Consequences

| Pros | Cons |
|------|------|
| More flexible than inheritance | Many small objects |
| Avoids feature-laden classes | Decorator != component identity |
| Add/remove responsibilities at runtime | Lots of little objects can be confusing |
| Open/Closed Principle | |

## Related Patterns

- **Adapter**: Changes interface; Decorator enhances without changing
- **Composite**: Decorator is a degenerate Composite with one component
- **Strategy**: Decorator changes skin; Strategy changes guts
- **Proxy**: Same structure but different purpose
