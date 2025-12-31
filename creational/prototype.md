# Prototype

## Intent

Specify the kinds of objects to create using a prototypical instance, and create new objects by copying this prototype.

## Problem It Solves

When your system needs to:
- Create objects by cloning existing instances
- Avoid subclass explosion for object creation
- Create objects when class is determined at runtime
- Configure objects with complex state by copying rather than building

## Structure

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +clone() Prototype
    }

    class ConcretePrototype1 {
        -field1
        -field2
        +clone() Prototype
    }

    class ConcretePrototype2 {
        -fieldA
        -fieldB
        +clone() Prototype
    }

    class Client {
        -prototype: Prototype
        +operation()
    }

    Prototype <|.. ConcretePrototype1
    Prototype <|.. ConcretePrototype2
    Client --> Prototype
```

## Participants

| Participant | Role |
|-------------|------|
| **Prototype** | Declares interface for cloning itself |
| **ConcretePrototype** | Implements cloning operation |
| **Client** | Creates new objects by asking prototype to clone |

## When to Use

- System should be independent of how products are created
- Classes to instantiate are specified at runtime
- Avoid building parallel class hierarchy of factories
- Objects can have only a few state combinations (use prototypes)
- Creating new instance is expensive; cloning is cheaper

## Example: Shape Editor with Cloning

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +clone() Shape
        +draw()
    }

    class Circle {
        -x: int
        -y: int
        -radius: int
        -color: String
        +clone() Shape
        +draw()
    }

    class Rectangle {
        -x: int
        -y: int
        -width: int
        -height: int
        -color: String
        +clone() Shape
        +draw()
    }

    class ShapeRegistry {
        -shapes: Map~String, Shape~
        +register(id, shape)
        +get(id) Shape
    }

    Shape <|.. Circle
    Shape <|.. Rectangle
    ShapeRegistry o--> Shape
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from copy import deepcopy
from typing import Dict

class Shape(ABC):
    def __init__(self, x: int = 0, y: int = 0, color: str = "black"):
        self.x = x
        self.y = y
        self.color = color

    @abstractmethod
    def clone(self) -> 'Shape':
        pass

    @abstractmethod
    def draw(self) -> str:
        pass

class Circle(Shape):
    def __init__(self, x: int = 0, y: int = 0, radius: int = 10, color: str = "black"):
        super().__init__(x, y, color)
        self.radius = radius

    def clone(self) -> 'Circle':
        return deepcopy(self)

    def draw(self) -> str:
        return f"Circle at ({self.x}, {self.y}), r={self.radius}, color={self.color}"

class Rectangle(Shape):
    def __init__(self, x: int = 0, y: int = 0, width: int = 10, height: int = 10, color: str = "black"):
        super().__init__(x, y, color)
        self.width = width
        self.height = height

    def clone(self) -> 'Rectangle':
        return deepcopy(self)

    def draw(self) -> str:
        return f"Rectangle at ({self.x}, {self.y}), {self.width}x{self.height}, color={self.color}"

# Prototype Registry / Manager
class ShapeRegistry:
    def __init__(self):
        self._shapes: Dict[str, Shape] = {}

    def register(self, shape_id: str, shape: Shape) -> None:
        self._shapes[shape_id] = shape

    def get(self, shape_id: str) -> Shape:
        if shape_id not in self._shapes:
            raise KeyError(f"Shape '{shape_id}' not found")
        return self._shapes[shape_id].clone()

# Usage
registry = ShapeRegistry()

# Register prototypes
red_circle = Circle(0, 0, 50, "red")
blue_rectangle = Rectangle(0, 0, 100, 50, "blue")

registry.register("red-circle", red_circle)
registry.register("blue-rect", blue_rectangle)

# Create new shapes by cloning
circle1 = registry.get("red-circle")
circle1.x = 100
circle1.y = 200

circle2 = registry.get("red-circle")
circle2.x = 300
circle2.y = 400
circle2.radius = 75

print(circle1.draw())  # Circle at (100, 200), r=50, color=red
print(circle2.draw())  # Circle at (300, 400), r=75, color=red
print(red_circle.draw())  # Original unchanged: Circle at (0, 0), r=50, color=red
```

### Java Implementation

```java
import java.util.HashMap;
import java.util.Map;

// Prototype interface
interface Shape extends Cloneable {
    Shape clone();
    void draw();
}

// Concrete Prototypes
class Circle implements Shape {
    private int x, y, radius;
    private String color;

    public Circle(int x, int y, int radius, String color) {
        this.x = x;
        this.y = y;
        this.radius = radius;
        this.color = color;
    }

    // Copy constructor
    private Circle(Circle source) {
        this.x = source.x;
        this.y = source.y;
        this.radius = source.radius;
        this.color = source.color;
    }

    @Override
    public Shape clone() {
        return new Circle(this);
    }

    @Override
    public void draw() {
        System.out.printf("Circle at (%d, %d), r=%d, color=%s%n", x, y, radius, color);
    }

    // Setters for modification after cloning
    public void setPosition(int x, int y) { this.x = x; this.y = y; }
    public void setRadius(int radius) { this.radius = radius; }
}

class Rectangle implements Shape {
    private int x, y, width, height;
    private String color;

    public Rectangle(int x, int y, int width, int height, String color) {
        this.x = x;
        this.y = y;
        this.width = width;
        this.height = height;
        this.color = color;
    }

    private Rectangle(Rectangle source) {
        this.x = source.x;
        this.y = source.y;
        this.width = source.width;
        this.height = source.height;
        this.color = source.color;
    }

    @Override
    public Shape clone() {
        return new Rectangle(this);
    }

    @Override
    public void draw() {
        System.out.printf("Rectangle at (%d, %d), %dx%d, color=%s%n",
            x, y, width, height, color);
    }
}

// Prototype Registry
class ShapeRegistry {
    private Map<String, Shape> shapes = new HashMap<>();

    public void register(String id, Shape shape) {
        shapes.put(id, shape);
    }

    public Shape get(String id) {
        Shape shape = shapes.get(id);
        if (shape == null) {
            throw new IllegalArgumentException("Shape not found: " + id);
        }
        return shape.clone();
    }
}
```

## Shallow vs Deep Copy

```python
from copy import copy, deepcopy

class Document:
    def __init__(self, title: str, sections: list):
        self.title = title
        self.sections = sections  # Mutable nested object

    def shallow_clone(self):
        """Copies object but shares nested references"""
        return copy(self)

    def deep_clone(self):
        """Copies object and all nested objects"""
        return deepcopy(self)

# Demonstration
original = Document("Report", ["Intro", "Body"])

shallow = original.shallow_clone()
shallow.sections.append("Conclusion")  # Modifies original too!
print(original.sections)  # ['Intro', 'Body', 'Conclusion']

original2 = Document("Report", ["Intro", "Body"])
deep = original2.deep_clone()
deep.sections.append("Conclusion")  # Does NOT modify original
print(original2.sections)  # ['Intro', 'Body']
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Graphics Editors** | Cloning shapes, layers, effects |
| **Game Development** | Cloning game objects, enemies, items |
| **Document Processing** | Template documents, styles |
| **Database Records** | Copying record templates |
| **Configuration** | Cloning default configurations |
| **Testing** | Creating test fixtures from prototypes |

## Consequences

| Pros | Cons |
|------|------|
| Add/remove products at runtime | Cloning complex objects with circular refs is hard |
| Specify new objects by varying values | Each subclass must implement clone |
| Reduced subclassing | Deep copy vs shallow copy complexity |
| Configure with classes dynamically | |

## Prototype vs Other Creational Patterns

| Pattern | When to Use |
|---------|-------------|
| **Prototype** | Clone existing configured objects |
| **Factory Method** | Subclass decides what to create |
| **Abstract Factory** | Create families of related objects |
| **Builder** | Complex step-by-step construction |

## Related Patterns

- **Abstract Factory**: Can be implemented using Prototype to clone products
- **Composite & Decorator**: Often benefit from Prototype for cloning structures
- **Memento**: Can use Prototype to store state snapshots
