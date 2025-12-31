# Abstract Factory

## Intent

Provide an interface for creating families of related or dependent objects without specifying their concrete classes.

**Also Known As:** Kit

## Problem It Solves

When your system needs to:
- Create families of related objects that must be used together
- Support multiple product variants (themes, platforms, configurations)
- Ensure consistency among products in a family
- Hide concrete implementations from client code

## Structure

```mermaid
classDiagram
    class AbstractFactory {
        <<interface>>
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }

    class ConcreteFactory1 {
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }

    class ConcreteFactory2 {
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }

    class AbstractProductA {
        <<interface>>
    }

    class AbstractProductB {
        <<interface>>
    }

    class ProductA1
    class ProductA2
    class ProductB1
    class ProductB2

    AbstractFactory <|.. ConcreteFactory1
    AbstractFactory <|.. ConcreteFactory2
    AbstractProductA <|.. ProductA1
    AbstractProductA <|.. ProductA2
    AbstractProductB <|.. ProductB1
    AbstractProductB <|.. ProductB2

    ConcreteFactory1 ..> ProductA1 : creates
    ConcreteFactory1 ..> ProductB1 : creates
    ConcreteFactory2 ..> ProductA2 : creates
    ConcreteFactory2 ..> ProductB2 : creates
```

## Participants

| Participant | Role |
|-------------|------|
| **AbstractFactory** | Declares interface for creating abstract products |
| **ConcreteFactory** | Implements operations to create concrete products |
| **AbstractProduct** | Declares interface for a product type |
| **ConcreteProduct** | Implements the product interface |
| **Client** | Uses only AbstractFactory and AbstractProduct interfaces |

## When to Use

- A system should be independent of how its products are created
- A system should be configured with one of multiple families of products
- A family of related products is designed to be used together
- You want to provide a class library revealing only interfaces, not implementations

## Example: Cross-Platform UI Components

```mermaid
classDiagram
    class GUIFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }

    class WindowsFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }

    class MacFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }

    class Button {
        <<interface>>
        +render()
        +onClick()
    }

    class Checkbox {
        <<interface>>
        +render()
        +toggle()
    }

    class WindowsButton {
        +render()
        +onClick()
    }

    class MacButton {
        +render()
        +onClick()
    }

    class WindowsCheckbox {
        +render()
        +toggle()
    }

    class MacCheckbox {
        +render()
        +toggle()
    }

    GUIFactory <|.. WindowsFactory
    GUIFactory <|.. MacFactory
    Button <|.. WindowsButton
    Button <|.. MacButton
    Checkbox <|.. WindowsCheckbox
    Checkbox <|.. MacCheckbox
```

### Python Implementation

```python
from abc import ABC, abstractmethod

# Abstract Products
class Button(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

class Checkbox(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

# Concrete Products - Windows
class WindowsButton(Button):
    def render(self) -> str:
        return "[Windows Button]"

class WindowsCheckbox(Checkbox):
    def render(self) -> str:
        return "[Windows Checkbox]"

# Concrete Products - Mac
class MacButton(Button):
    def render(self) -> str:
        return "(Mac Button)"

class MacCheckbox(Checkbox):
    def render(self) -> str:
        return "(Mac Checkbox)"

# Abstract Factory
class GUIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button:
        pass

    @abstractmethod
    def create_checkbox(self) -> Checkbox:
        pass

# Concrete Factories
class WindowsFactory(GUIFactory):
    def create_button(self) -> Button:
        return WindowsButton()

    def create_checkbox(self) -> Checkbox:
        return WindowsCheckbox()

class MacFactory(GUIFactory):
    def create_button(self) -> Button:
        return MacButton()

    def create_checkbox(self) -> Checkbox:
        return MacCheckbox()

# Client code
def create_ui(factory: GUIFactory):
    button = factory.create_button()
    checkbox = factory.create_checkbox()
    print(f"Button: {button.render()}")
    print(f"Checkbox: {checkbox.render()}")

# Usage
import platform
factory = WindowsFactory() if platform.system() == "Windows" else MacFactory()
create_ui(factory)
```

### Java Implementation

```java
// Abstract Products
interface Button {
    String render();
}

interface Checkbox {
    String render();
}

// Concrete Products - Windows
class WindowsButton implements Button {
    public String render() { return "[Windows Button]"; }
}

class WindowsCheckbox implements Checkbox {
    public String render() { return "[Windows Checkbox]"; }
}

// Concrete Products - Mac
class MacButton implements Button {
    public String render() { return "(Mac Button)"; }
}

class MacCheckbox implements Checkbox {
    public String render() { return "(Mac Checkbox)"; }
}

// Abstract Factory
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// Concrete Factories
class WindowsFactory implements GUIFactory {
    public Button createButton() { return new WindowsButton(); }
    public Checkbox createCheckbox() { return new WindowsCheckbox(); }
}

class MacFactory implements GUIFactory {
    public Button createButton() { return new MacButton(); }
    public Checkbox createCheckbox() { return new MacCheckbox(); }
}

// Client
class Application {
    private Button button;
    private Checkbox checkbox;

    public Application(GUIFactory factory) {
        button = factory.createButton();
        checkbox = factory.createCheckbox();
    }

    public void render() {
        System.out.println(button.render());
        System.out.println(checkbox.render());
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **UI Frameworks** | Cross-platform widgets (Qt, Swing) |
| **Database Access** | Connection factories for different databases |
| **Document Processing** | PDF/Word/HTML document generators |
| **Game Development** | Different game themes or difficulty levels |
| **Cloud Services** | AWS/Azure/GCP service client factories |

## Consequences

| Pros | Cons |
|------|------|
| Isolates concrete classes | Adding new products requires changing all factories |
| Easy to exchange product families | Can become complex with many product types |
| Promotes consistency among products | |
| Supports Open/Closed Principle | |

## Related Patterns

- **Factory Method**: Abstract Factory is often implemented with Factory Methods
- **Prototype**: Can use Prototype instead of Factory Methods
- **Singleton**: Concrete factories are often Singletons
