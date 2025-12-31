# Composite

## Intent

Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.

## Problem It Solves

When your system needs to:
- Represent part-whole hierarchies
- Allow clients to treat individual objects and compositions uniformly
- Build recursive tree structures
- Apply operations recursively over a structure

## Structure

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation()
        +add(Component)
        +remove(Component)
        +getChild(int)
    }

    class Leaf {
        +operation()
    }

    class Composite {
        -children: List~Component~
        +operation()
        +add(Component)
        +remove(Component)
        +getChild(int)
    }

    class Client

    Component <|.. Leaf
    Component <|.. Composite
    Composite o--> Component : children
    Client --> Component
```

## Participants

| Participant | Role |
|-------------|------|
| **Component** | Declares interface for objects in composition; default behavior for child access |
| **Leaf** | Represents leaf objects (no children); defines behavior for primitives |
| **Composite** | Stores child components; implements child-related operations |
| **Client** | Manipulates objects through Component interface |

## When to Use

- You want to represent part-whole hierarchies
- Clients should ignore differences between compositions and individuals
- You need recursive structures where containers and contents share interface

## Example: File System

```mermaid
classDiagram
    class FileSystemComponent {
        <<interface>>
        +getName() String
        +getSize() int
        +display(indent)
    }

    class File {
        -name: String
        -size: int
        +getName() String
        +getSize() int
        +display(indent)
    }

    class Directory {
        -name: String
        -children: List
        +getName() String
        +getSize() int
        +display(indent)
        +add(component)
        +remove(component)
    }

    FileSystemComponent <|.. File
    FileSystemComponent <|.. Directory
    Directory o--> FileSystemComponent
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from typing import List

class FileSystemComponent(ABC):
    @abstractmethod
    def get_name(self) -> str:
        pass

    @abstractmethod
    def get_size(self) -> int:
        pass

    @abstractmethod
    def display(self, indent: int = 0) -> None:
        pass

    # Default implementations for leaf nodes
    def add(self, component: 'FileSystemComponent') -> None:
        raise NotImplementedError("Cannot add to a leaf")

    def remove(self, component: 'FileSystemComponent') -> None:
        raise NotImplementedError("Cannot remove from a leaf")

class File(FileSystemComponent):
    def __init__(self, name: str, size: int):
        self._name = name
        self._size = size

    def get_name(self) -> str:
        return self._name

    def get_size(self) -> int:
        return self._size

    def display(self, indent: int = 0) -> None:
        print(" " * indent + f"📄 {self._name} ({self._size} bytes)")

class Directory(FileSystemComponent):
    def __init__(self, name: str):
        self._name = name
        self._children: List[FileSystemComponent] = []

    def get_name(self) -> str:
        return self._name

    def get_size(self) -> int:
        # Recursively calculate total size
        return sum(child.get_size() for child in self._children)

    def display(self, indent: int = 0) -> None:
        print(" " * indent + f"📁 {self._name}/ ({self.get_size()} bytes)")
        for child in self._children:
            child.display(indent + 2)

    def add(self, component: FileSystemComponent) -> None:
        self._children.append(component)

    def remove(self, component: FileSystemComponent) -> None:
        self._children.remove(component)

# Usage
root = Directory("project")

src = Directory("src")
src.add(File("main.py", 1500))
src.add(File("utils.py", 800))

tests = Directory("tests")
tests.add(File("test_main.py", 600))

root.add(src)
root.add(tests)
root.add(File("README.md", 200))
root.add(File("setup.py", 150))

root.display()
# Output:
# 📁 project/ (3250 bytes)
#   📁 src/ (2300 bytes)
#     📄 main.py (1500 bytes)
#     📄 utils.py (800 bytes)
#   📁 tests/ (600 bytes)
#     📄 test_main.py (600 bytes)
#   📄 README.md (200 bytes)
#   📄 setup.py (150 bytes

print(f"\nTotal size: {root.get_size()} bytes")
```

### Java Implementation

```java
import java.util.ArrayList;
import java.util.List;

// Component
interface FileSystemComponent {
    String getName();
    int getSize();
    void display(int indent);
}

// Leaf
class File implements FileSystemComponent {
    private String name;
    private int size;

    public File(String name, int size) {
        this.name = name;
        this.size = size;
    }

    public String getName() { return name; }
    public int getSize() { return size; }

    public void display(int indent) {
        System.out.println(" ".repeat(indent) + "📄 " + name + " (" + size + " bytes)");
    }
}

// Composite
class Directory implements FileSystemComponent {
    private String name;
    private List<FileSystemComponent> children = new ArrayList<>();

    public Directory(String name) {
        this.name = name;
    }

    public String getName() { return name; }

    public int getSize() {
        return children.stream()
            .mapToInt(FileSystemComponent::getSize)
            .sum();
    }

    public void display(int indent) {
        System.out.println(" ".repeat(indent) + "📁 " + name + "/ (" + getSize() + " bytes)");
        for (FileSystemComponent child : children) {
            child.display(indent + 2);
        }
    }

    public void add(FileSystemComponent component) {
        children.add(component);
    }

    public void remove(FileSystemComponent component) {
        children.remove(component);
    }
}
```

## Example: UI Component Tree

```python
class UIComponent(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

class Button(UIComponent):
    def __init__(self, label: str):
        self.label = label

    def render(self) -> str:
        return f"<button>{self.label}</button>"

class TextInput(UIComponent):
    def __init__(self, placeholder: str):
        self.placeholder = placeholder

    def render(self) -> str:
        return f'<input placeholder="{self.placeholder}"/>'

class Panel(UIComponent):
    def __init__(self, children: List[UIComponent] = None):
        self.children = children or []

    def add(self, component: UIComponent):
        self.children.append(component)

    def render(self) -> str:
        content = "\n".join(child.render() for child in self.children)
        return f"<div>\n{content}\n</div>"

# Usage
form = Panel()
form.add(TextInput("Username"))
form.add(TextInput("Password"))
form.add(Button("Submit"))

page = Panel()
page.add(Button("Home"))
page.add(form)

print(page.render())
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **File Systems** | Files and directories |
| **UI Frameworks** | Component trees (React, Swing, DOM) |
| **Graphics** | Shapes and groups of shapes |
| **Organization Charts** | Employees and departments |
| **Menu Systems** | Menu items and submenus |
| **AST** | Expression trees in compilers |

## Consequences

| Pros | Cons |
|------|------|
| Uniform treatment of objects and composites | Hard to restrict component types |
| Easy to add new component types | Can make design overly general |
| Simplifies client code | Type safety can be tricky |
| Natural recursive structures | |

## Design Decisions

### Child Management in Component vs Composite

| Approach | Transparency | Safety |
|----------|--------------|--------|
| In Component | High (uniform interface) | Low (meaningless ops on Leaf) |
| In Composite only | Low (must know type) | High (compile-time safety) |

## Related Patterns

- **Iterator**: Often used to traverse Composite
- **Visitor**: Apply operations across Composite
- **Decorator**: Often used with Composite
- **Chain of Responsibility**: Can use parent links
- **Flyweight**: Can share Leaf nodes
