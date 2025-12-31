# Factory Method

## Intent

Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses.

**Also Known As:** Virtual Constructor

## Problem It Solves

When your system needs to:
- Create objects without specifying exact classes
- Let subclasses determine object types to create
- Delegate responsibility for object creation
- Provide hooks for subclasses to extend creation

## Structure

```mermaid
classDiagram
    class Creator {
        <<abstract>>
        +factoryMethod()* Product
        +operation()
    }

    class ConcreteCreatorA {
        +factoryMethod() Product
    }

    class ConcreteCreatorB {
        +factoryMethod() Product
    }

    class Product {
        <<interface>>
        +doStuff()
    }

    class ConcreteProductA {
        +doStuff()
    }

    class ConcreteProductB {
        +doStuff()
    }

    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB
    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB
    ConcreteCreatorA ..> ConcreteProductA : creates
    ConcreteCreatorB ..> ConcreteProductB : creates
```

## Participants

| Participant | Role |
|-------------|------|
| **Product** | Defines interface of objects the factory method creates |
| **ConcreteProduct** | Implements the Product interface |
| **Creator** | Declares factory method returning Product; may define default |
| **ConcreteCreator** | Overrides factory method to return ConcreteProduct |

## When to Use

- A class can't anticipate the class of objects it must create
- A class wants subclasses to specify the objects it creates
- You want to localize knowledge of which class gets created
- You need a hook for subclasses to provide extended versions

## Example: Document Application

```mermaid
classDiagram
    class Application {
        <<abstract>>
        +createDocument()* Document
        +newDocument()
        +openDocument()
    }

    class TextApplication {
        +createDocument() Document
    }

    class SpreadsheetApplication {
        +createDocument() Document
    }

    class Document {
        <<interface>>
        +open()
        +save()
        +close()
    }

    class TextDocument {
        +open()
        +save()
        +close()
    }

    class SpreadsheetDocument {
        +open()
        +save()
        +close()
    }

    Application <|-- TextApplication
    Application <|-- SpreadsheetApplication
    Document <|.. TextDocument
    Document <|.. SpreadsheetDocument
    TextApplication ..> TextDocument : creates
    SpreadsheetApplication ..> SpreadsheetDocument : creates
```

### Python Implementation

```python
from abc import ABC, abstractmethod

# Product interface
class Document(ABC):
    @abstractmethod
    def open(self) -> None:
        pass

    @abstractmethod
    def save(self) -> None:
        pass

# Concrete Products
class TextDocument(Document):
    def open(self) -> None:
        print("Opening text document")

    def save(self) -> None:
        print("Saving text document as .txt")

class SpreadsheetDocument(Document):
    def open(self) -> None:
        print("Opening spreadsheet")

    def save(self) -> None:
        print("Saving spreadsheet as .xlsx")

class PDFDocument(Document):
    def open(self) -> None:
        print("Opening PDF document")

    def save(self) -> None:
        print("Saving as .pdf")

# Creator (abstract)
class Application(ABC):
    @abstractmethod
    def create_document(self) -> Document:
        """Factory Method"""
        pass

    def new_document(self) -> Document:
        """Uses factory method - doesn't know concrete type"""
        doc = self.create_document()
        doc.open()
        return doc

    def save_document(self, doc: Document) -> None:
        doc.save()

# Concrete Creators
class TextEditor(Application):
    def create_document(self) -> Document:
        return TextDocument()

class SpreadsheetApp(Application):
    def create_document(self) -> Document:
        return SpreadsheetDocument()

class PDFViewer(Application):
    def create_document(self) -> Document:
        return PDFDocument()

# Usage
def client_code(app: Application):
    doc = app.new_document()
    app.save_document(doc)

# The client doesn't know which document type is created
client_code(TextEditor())
# Output: Opening text document
#         Saving text document as .txt

client_code(SpreadsheetApp())
# Output: Opening spreadsheet
#         Saving spreadsheet as .xlsx
```

### Java Implementation

```java
// Product interface
interface Document {
    void open();
    void save();
}

// Concrete Products
class TextDocument implements Document {
    public void open() { System.out.println("Opening text document"); }
    public void save() { System.out.println("Saving as .txt"); }
}

class SpreadsheetDocument implements Document {
    public void open() { System.out.println("Opening spreadsheet"); }
    public void save() { System.out.println("Saving as .xlsx"); }
}

// Creator
abstract class Application {
    // Factory Method
    protected abstract Document createDocument();

    public Document newDocument() {
        Document doc = createDocument();
        doc.open();
        return doc;
    }

    public void saveDocument(Document doc) {
        doc.save();
    }
}

// Concrete Creators
class TextEditor extends Application {
    @Override
    protected Document createDocument() {
        return new TextDocument();
    }
}

class SpreadsheetApp extends Application {
    @Override
    protected Document createDocument() {
        return new SpreadsheetDocument();
    }
}

// Parameterized Factory Method variant
class DocumentFactory {
    public Document createDocument(String type) {
        return switch (type) {
            case "text" -> new TextDocument();
            case "spreadsheet" -> new SpreadsheetDocument();
            default -> throw new IllegalArgumentException("Unknown type: " + type);
        };
    }
}
```

## Variations

### Parameterized Factory Method

```python
class DocumentFactory:
    def create_document(self, doc_type: str) -> Document:
        factories = {
            "text": TextDocument,
            "spreadsheet": SpreadsheetDocument,
            "pdf": PDFDocument,
        }
        if doc_type not in factories:
            raise ValueError(f"Unknown document type: {doc_type}")
        return factories[doc_type]()

# Usage
factory = DocumentFactory()
doc = factory.create_document("text")
```

### Registry-based Factory

```python
class DocumentRegistry:
    _creators: dict = {}

    @classmethod
    def register(cls, doc_type: str, creator):
        cls._creators[doc_type] = creator

    @classmethod
    def create(cls, doc_type: str) -> Document:
        if doc_type not in cls._creators:
            raise ValueError(f"Unknown type: {doc_type}")
        return cls._creators[doc_type]()

# Register at module load
DocumentRegistry.register("text", TextDocument)
DocumentRegistry.register("pdf", PDFDocument)

# Usage
doc = DocumentRegistry.create("text")
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Frameworks** | UI frameworks creating platform-specific widgets |
| **Logging** | Creating different logger types (file, console, remote) |
| **Database** | Creating connections for different databases |
| **Serialization** | Creating serializers for JSON, XML, YAML |
| **Testing** | Creating mock vs real implementations |
| **Plugins** | Loading and instantiating plugin classes |

## Consequences

| Pros | Cons |
|------|------|
| Avoids tight coupling to concrete classes | May require subclassing just to create a product |
| Single Responsibility: creation code in one place | Can complicate code with many subclasses |
| Open/Closed: add new products without breaking existing code | |
| Provides hook for subclasses | |

## Factory Method vs Abstract Factory

| Factory Method | Abstract Factory |
|----------------|------------------|
| Single product | Families of products |
| Uses inheritance | Uses composition |
| Subclass decides type | Factory object decides |
| One method | Multiple factory methods |

## Related Patterns

- **Abstract Factory**: Often implemented with Factory Methods
- **Template Method**: Factory Method is often called from Template Method
- **Prototype**: Alternative that doesn't require subclassing
