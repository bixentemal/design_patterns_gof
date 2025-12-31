# Proxy

## Intent

Provide a surrogate or placeholder for another object to control access to it.

**Also Known As:** Surrogate

## Problem It Solves

When your system needs to:
- Control access to an object
- Add functionality when accessing an object
- Delay expensive object creation until needed
- Control access to remote objects

## Types of Proxies

| Type | Purpose | Example |
|------|---------|---------|
| **Virtual Proxy** | Lazy loading of expensive objects | Image loading on demand |
| **Protection Proxy** | Access control | Permission checking |
| **Remote Proxy** | Local representative of remote object | RPC, REST client |
| **Caching Proxy** | Cache results | Database query cache |
| **Logging Proxy** | Add logging | Request/response logging |

## Structure

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +request()
    }

    class RealSubject {
        +request()
    }

    class Proxy {
        -realSubject: RealSubject
        +request()
    }

    class Client

    Subject <|.. RealSubject
    Subject <|.. Proxy
    Proxy --> RealSubject
    Client --> Subject
```

## Participants

| Participant | Role |
|-------------|------|
| **Subject** | Common interface for RealSubject and Proxy |
| **RealSubject** | The real object that the proxy represents |
| **Proxy** | Maintains reference to RealSubject; controls access |
| **Client** | Uses Subject interface, unaware of Proxy |

## When to Use

- Need a more versatile or sophisticated reference than a pointer
- Lazy initialization (Virtual Proxy)
- Access control (Protection Proxy)
- Local execution of remote service (Remote Proxy)
- Logging, caching, or other cross-cutting concerns

## Example: Image Loading (Virtual Proxy)

```mermaid
classDiagram
    class Image {
        <<interface>>
        +display()
        +getWidth() int
        +getHeight() int
    }

    class RealImage {
        -filename: String
        -width: int
        -height: int
        +display()
        +getWidth() int
        +getHeight() int
        -loadFromDisk()
    }

    class ImageProxy {
        -realImage: RealImage
        -filename: String
        +display()
        +getWidth() int
        +getHeight() int
    }

    Image <|.. RealImage
    Image <|.. ImageProxy
    ImageProxy --> RealImage
```

### Python Implementation

```python
from abc import ABC, abstractmethod
import time

# Subject interface
class Image(ABC):
    @abstractmethod
    def display(self) -> None:
        pass

    @abstractmethod
    def get_filename(self) -> str:
        pass

# Real Subject - expensive to create
class RealImage(Image):
    def __init__(self, filename: str):
        self._filename = filename
        self._load_from_disk()

    def _load_from_disk(self) -> None:
        print(f"Loading image: {self._filename}")
        time.sleep(2)  # Simulate slow loading
        print(f"Image loaded: {self._filename}")

    def display(self) -> None:
        print(f"Displaying: {self._filename}")

    def get_filename(self) -> str:
        return self._filename

# Virtual Proxy - lazy loading
class ImageProxy(Image):
    def __init__(self, filename: str):
        self._filename = filename
        self._real_image: RealImage | None = None

    def display(self) -> None:
        if self._real_image is None:
            self._real_image = RealImage(self._filename)
        self._real_image.display()

    def get_filename(self) -> str:
        return self._filename

# Usage
print("Creating image proxies (instant)...")
images = [
    ImageProxy("photo1.jpg"),
    ImageProxy("photo2.jpg"),
    ImageProxy("photo3.jpg"),
]

print("\nImages created but not loaded yet!")
print(f"Filenames: {[img.get_filename() for img in images]}")

print("\nNow displaying first image (loads on demand):")
images[0].display()

print("\nDisplaying first image again (already loaded):")
images[0].display()
```

## Example: Access Control (Protection Proxy)

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from enum import Enum

class Role(Enum):
    GUEST = 1
    USER = 2
    ADMIN = 3

@dataclass
class User:
    name: str
    role: Role

# Subject
class Document(ABC):
    @abstractmethod
    def read(self) -> str:
        pass

    @abstractmethod
    def write(self, content: str) -> None:
        pass

    @abstractmethod
    def delete(self) -> None:
        pass

# Real Subject
class RealDocument(Document):
    def __init__(self, name: str, content: str = ""):
        self.name = name
        self.content = content

    def read(self) -> str:
        return self.content

    def write(self, content: str) -> None:
        self.content = content
        print(f"Document '{self.name}' updated")

    def delete(self) -> None:
        print(f"Document '{self.name}' deleted")

# Protection Proxy
class SecureDocumentProxy(Document):
    def __init__(self, document: RealDocument, user: User):
        self._document = document
        self._user = user

    def read(self) -> str:
        # Anyone can read
        return self._document.read()

    def write(self, content: str) -> None:
        if self._user.role.value >= Role.USER.value:
            self._document.write(content)
        else:
            raise PermissionError(f"User '{self._user.name}' cannot write")

    def delete(self) -> None:
        if self._user.role == Role.ADMIN:
            self._document.delete()
        else:
            raise PermissionError(f"User '{self._user.name}' cannot delete")

# Usage
doc = RealDocument("secret.txt", "Confidential data")

guest = User("visitor", Role.GUEST)
admin = User("admin", Role.ADMIN)

guest_doc = SecureDocumentProxy(doc, guest)
admin_doc = SecureDocumentProxy(doc, admin)

# Guest can read
print(guest_doc.read())  # Works

# Guest cannot write
try:
    guest_doc.write("hacked!")
except PermissionError as e:
    print(f"Error: {e}")

# Admin can do everything
admin_doc.write("Updated content")
admin_doc.delete()
```

## Example: Caching Proxy

```python
from functools import lru_cache
import time

class DatabaseQuery(ABC):
    @abstractmethod
    def execute(self, query: str) -> list:
        pass

class RealDatabase(DatabaseQuery):
    def execute(self, query: str) -> list:
        print(f"Executing query: {query}")
        time.sleep(1)  # Simulate slow query
        return [{"id": 1, "name": "Result"}]

class CachingProxy(DatabaseQuery):
    def __init__(self, db: RealDatabase):
        self._db = db
        self._cache: dict = {}

    def execute(self, query: str) -> list:
        if query in self._cache:
            print(f"Cache hit for: {query}")
            return self._cache[query]

        print(f"Cache miss for: {query}")
        result = self._db.execute(query)
        self._cache[query] = result
        return result

    def clear_cache(self):
        self._cache.clear()

# Usage
db = CachingProxy(RealDatabase())

db.execute("SELECT * FROM users")  # Cache miss, slow
db.execute("SELECT * FROM users")  # Cache hit, fast!
db.execute("SELECT * FROM products")  # Cache miss, slow
```

### Java Implementation

```java
// Subject
interface Image {
    void display();
}

// Real Subject
class RealImage implements Image {
    private String filename;

    public RealImage(String filename) {
        this.filename = filename;
        loadFromDisk();
    }

    private void loadFromDisk() {
        System.out.println("Loading " + filename);
    }

    public void display() {
        System.out.println("Displaying " + filename);
    }
}

// Proxy
class ImageProxy implements Image {
    private String filename;
    private RealImage realImage;

    public ImageProxy(String filename) {
        this.filename = filename;
    }

    public void display() {
        if (realImage == null) {
            realImage = new RealImage(filename);
        }
        realImage.display();
    }
}

// Usage
class Gallery {
    public static void main(String[] args) {
        Image image = new ImageProxy("large_photo.jpg");
        // Image not loaded yet

        System.out.println("Gallery ready");

        // Now it loads
        image.display();
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **ORM** | Lazy loading of related entities |
| **Web Services** | REST/SOAP client proxies |
| **Security** | Authentication/authorization |
| **Caching** | CDN, database query cache |
| **Logging** | Request/response logging |
| **Java RMI** | Remote object access |
| **Aspect-Oriented** | Cross-cutting concerns |

## Consequences

| Pros | Cons |
|------|------|
| Control access without changing RealSubject | Adds indirection |
| Open/Closed Principle | Response delay possible |
| Manages lifecycle of service object | Code complexity |
| Works even when service unavailable | |

## Proxy vs Other Patterns

| Pattern | Difference |
|---------|------------|
| **Adapter** | Changes interface; Proxy keeps same interface |
| **Decorator** | Adds behavior; Proxy controls access |
| **Facade** | Simplifies interface; Proxy same interface |

## Related Patterns

- **Adapter**: Different interface; Proxy same interface
- **Decorator**: Similar structure but different intent
- **Facade**: Simplifies interface; Proxy controls access
