# Flyweight

## Intent

Use sharing to support large numbers of fine-grained objects efficiently.

## Problem It Solves

When your system needs to:
- Support a large number of similar objects
- Reduce memory usage for many similar objects
- Share common state between objects
- Optimize performance when object creation is expensive

## Structure

```mermaid
classDiagram
    class FlyweightFactory {
        -flyweights: Map
        +getFlyweight(key) Flyweight
    }

    class Flyweight {
        <<interface>>
        +operation(extrinsicState)
    }

    class ConcreteFlyweight {
        -intrinsicState
        +operation(extrinsicState)
    }

    class UnsharedConcreteFlyweight {
        -allState
        +operation(extrinsicState)
    }

    class Client

    FlyweightFactory o--> Flyweight
    Flyweight <|.. ConcreteFlyweight
    Flyweight <|.. UnsharedConcreteFlyweight
    Client --> FlyweightFactory
    Client --> Flyweight
```

## Key Concepts

### Intrinsic vs Extrinsic State

| State Type | Description | Example |
|------------|-------------|---------|
| **Intrinsic** | Shared, stored in flyweight | Character glyph, tree type |
| **Extrinsic** | Context-specific, passed in | Position, size, color |

## Participants

| Participant | Role |
|-------------|------|
| **Flyweight** | Declares interface for receiving extrinsic state |
| **ConcreteFlyweight** | Stores intrinsic state; must be shareable |
| **UnsharedConcreteFlyweight** | Not all flyweights need to be shared |
| **FlyweightFactory** | Creates and manages flyweight objects |
| **Client** | Maintains extrinsic state; obtains flyweights from factory |

## When to Use

- Application uses a large number of objects
- Storage costs are high due to quantity
- Most object state can be made extrinsic
- Many groups of objects can be replaced by few shared objects
- Application doesn't depend on object identity

## Example: Text Editor Characters

```mermaid
classDiagram
    class CharacterFlyweight {
        -char: Character
        -font: String
        +display(row, col)
    }

    class CharacterFactory {
        -characters: Map
        +getCharacter(char, font) CharacterFlyweight
    }

    class Document {
        -chars: List~CharPosition~
        +addChar(char, font, row, col)
        +render()
    }

    class CharPosition {
        +flyweight: CharacterFlyweight
        +row: int
        +col: int
    }

    CharacterFactory --> CharacterFlyweight
    Document --> CharPosition
    CharPosition --> CharacterFlyweight
```

### Python Implementation

```python
from typing import Dict

# Flyweight - stores intrinsic state
class CharacterFlyweight:
    def __init__(self, char: str, font: str):
        self._char = char  # Intrinsic
        self._font = font  # Intrinsic

    def display(self, row: int, col: int) -> str:
        # row, col are extrinsic state
        return f"'{self._char}' ({self._font}) at ({row}, {col})"

# Flyweight Factory
class CharacterFactory:
    _characters: Dict[str, CharacterFlyweight] = {}

    @classmethod
    def get_character(cls, char: str, font: str) -> CharacterFlyweight:
        key = f"{char}_{font}"
        if key not in cls._characters:
            cls._characters[key] = CharacterFlyweight(char, font)
            print(f"Created new flyweight for '{char}' in {font}")
        return cls._characters[key]

    @classmethod
    def get_flyweight_count(cls) -> int:
        return len(cls._characters)

# Client stores extrinsic state
class CharacterPosition:
    def __init__(self, flyweight: CharacterFlyweight, row: int, col: int):
        self.flyweight = flyweight
        self.row = row  # Extrinsic
        self.col = col  # Extrinsic

# Document using flyweights
class Document:
    def __init__(self):
        self._chars: list[CharacterPosition] = []

    def add_char(self, char: str, font: str, row: int, col: int):
        flyweight = CharacterFactory.get_character(char, font)
        self._chars.append(CharacterPosition(flyweight, row, col))

    def render(self):
        for pos in self._chars:
            print(pos.flyweight.display(pos.row, pos.col))

# Usage
doc = Document()

# Add "HELLO" - reuses flyweight for 'L'
text = "HELLO"
for i, char in enumerate(text):
    doc.add_char(char, "Arial", 0, i)

# Add another "HELLO" - reuses all flyweights
for i, char in enumerate(text):
    doc.add_char(char, "Arial", 1, i)

print(f"\nTotal characters: 10")
print(f"Flyweights created: {CharacterFactory.get_flyweight_count()}")
# Only 4 flyweights for H, E, L, O (L is shared)

doc.render()
```

### Java Implementation

```java
import java.util.HashMap;
import java.util.Map;

// Flyweight
class CharacterFlyweight {
    private final char character;  // Intrinsic
    private final String font;     // Intrinsic

    public CharacterFlyweight(char character, String font) {
        this.character = character;
        this.font = font;
    }

    public void display(int row, int col) {
        System.out.printf("'%c' (%s) at (%d, %d)%n", character, font, row, col);
    }
}

// Flyweight Factory
class CharacterFactory {
    private static Map<String, CharacterFlyweight> flyweights = new HashMap<>();

    public static CharacterFlyweight getCharacter(char c, String font) {
        String key = c + "_" + font;
        if (!flyweights.containsKey(key)) {
            flyweights.put(key, new CharacterFlyweight(c, font));
            System.out.println("Created flyweight for '" + c + "'");
        }
        return flyweights.get(key);
    }

    public static int getCount() {
        return flyweights.size();
    }
}

// Context stores extrinsic state
class CharacterContext {
    private CharacterFlyweight flyweight;
    private int row, col;  // Extrinsic state

    public CharacterContext(CharacterFlyweight fw, int row, int col) {
        this.flyweight = fw;
        this.row = row;
        this.col = col;
    }

    public void display() {
        flyweight.display(row, col);
    }
}
```

## Example: Game Trees/Particles

```python
from dataclasses import dataclass
from typing import Dict, List

# Flyweight - shared tree type data
@dataclass(frozen=True)
class TreeType:
    name: str
    color: str
    texture: str  # In reality, would be large image data

    def draw(self, x: int, y: int) -> None:
        print(f"Drawing {self.name} tree at ({x}, {y})")

# Flyweight Factory
class TreeFactory:
    _tree_types: Dict[str, TreeType] = {}

    @classmethod
    def get_tree_type(cls, name: str, color: str, texture: str) -> TreeType:
        key = f"{name}_{color}_{texture}"
        if key not in cls._tree_types:
            cls._tree_types[key] = TreeType(name, color, texture)
            print(f"Created new tree type: {name}")
        return cls._tree_types[key]

# Context - stores extrinsic state
class Tree:
    def __init__(self, x: int, y: int, tree_type: TreeType):
        self.x = x  # Extrinsic
        self.y = y  # Extrinsic
        self.tree_type = tree_type  # Flyweight reference

    def draw(self):
        self.tree_type.draw(self.x, self.y)

# Forest using flyweights
class Forest:
    def __init__(self):
        self.trees: List[Tree] = []

    def plant_tree(self, x: int, y: int, name: str, color: str, texture: str):
        tree_type = TreeFactory.get_tree_type(name, color, texture)
        self.trees.append(Tree(x, y, tree_type))

    def draw(self):
        for tree in self.trees:
            tree.draw()

# Usage
forest = Forest()

# Plant 1000 trees of just 3 types
import random
for _ in range(1000):
    x, y = random.randint(0, 100), random.randint(0, 100)
    tree_type = random.choice([
        ("Oak", "green", "oak.png"),
        ("Pine", "dark_green", "pine.png"),
        ("Birch", "light_green", "birch.png")
    ])
    forest.plant_tree(x, y, *tree_type)

print(f"\nPlanted 1000 trees using only 3 flyweight objects")
```

## Memory Savings

| Without Flyweight | With Flyweight |
|-------------------|----------------|
| 1000 trees × full data each | 1000 refs + 3 flyweights |
| 1000 × 1MB = 1GB | 1000 × 8B + 3MB ≈ 3MB |

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Text Editors** | Character rendering |
| **Games** | Trees, particles, bullets |
| **Graphics** | Fonts, icons, sprites |
| **Web Browsers** | DOM element styles |
| **String Interning** | Java String pool, Python interned strings |

## Consequences

| Pros | Cons |
|------|------|
| Reduces memory usage dramatically | Added complexity |
| Reduces total number of objects | Runtime cost for computing extrinsic state |
| Centralized state management | Flyweights are immutable |

## Related Patterns

- **Composite**: Often combined with Flyweight for leaf nodes
- **State/Strategy**: Can be implemented as flyweights
- **Factory Method**: Used to create flyweights
