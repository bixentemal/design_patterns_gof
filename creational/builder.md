# Builder

## Intent

Separate the construction of a complex object from its representation so that the same construction process can create different representations.

## Problem It Solves

When your system needs to:
- Create complex objects with many optional components
- Construct objects step by step
- Create different representations using the same construction process
- Isolate construction logic from the object's representation

## Structure

```mermaid
classDiagram
    class Director {
        -builder: Builder
        +construct()
    }

    class Builder {
        <<interface>>
        +buildPartA()
        +buildPartB()
        +buildPartC()
        +getResult() Product
    }

    class ConcreteBuilder1 {
        -product: Product1
        +buildPartA()
        +buildPartB()
        +buildPartC()
        +getResult() Product1
    }

    class ConcreteBuilder2 {
        -product: Product2
        +buildPartA()
        +buildPartB()
        +buildPartC()
        +getResult() Product2
    }

    class Product1
    class Product2

    Director o--> Builder
    Builder <|.. ConcreteBuilder1
    Builder <|.. ConcreteBuilder2
    ConcreteBuilder1 ..> Product1 : creates
    ConcreteBuilder2 ..> Product2 : creates
```

## Participants

| Participant | Role |
|-------------|------|
| **Builder** | Specifies abstract interface for creating product parts |
| **ConcreteBuilder** | Constructs and assembles product parts; defines and tracks the representation |
| **Director** | Constructs object using Builder interface |
| **Product** | The complex object being constructed |

## When to Use

- The algorithm for creating a complex object should be independent of its parts
- The construction process must allow different representations
- You need fine control over the construction process
- Object has many optional parameters (avoids "telescoping constructor")

## Example: Building HTTP Requests

```mermaid
classDiagram
    class HttpRequestBuilder {
        <<interface>>
        +setMethod(method)
        +setUrl(url)
        +addHeader(key, value)
        +setBody(body)
        +setTimeout(ms)
        +build() HttpRequest
    }

    class SimpleRequestBuilder {
        -request: HttpRequest
        +setMethod(method)
        +setUrl(url)
        +addHeader(key, value)
        +setBody(body)
        +setTimeout(ms)
        +build() HttpRequest
    }

    class HttpRequest {
        -method: String
        -url: String
        -headers: Map
        -body: String
        -timeout: int
    }

    class RequestDirector {
        +buildGetRequest(url) HttpRequest
        +buildPostRequest(url, body) HttpRequest
        +buildAuthenticatedRequest(url, token) HttpRequest
    }

    HttpRequestBuilder <|.. SimpleRequestBuilder
    SimpleRequestBuilder ..> HttpRequest : creates
    RequestDirector --> HttpRequestBuilder
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from typing import Dict, Optional

@dataclass
class HttpRequest:
    method: str = "GET"
    url: str = ""
    headers: Dict[str, str] = field(default_factory=dict)
    body: Optional[str] = None
    timeout: int = 30000

class HttpRequestBuilder(ABC):
    @abstractmethod
    def set_method(self, method: str) -> 'HttpRequestBuilder':
        pass

    @abstractmethod
    def set_url(self, url: str) -> 'HttpRequestBuilder':
        pass

    @abstractmethod
    def add_header(self, key: str, value: str) -> 'HttpRequestBuilder':
        pass

    @abstractmethod
    def set_body(self, body: str) -> 'HttpRequestBuilder':
        pass

    @abstractmethod
    def set_timeout(self, ms: int) -> 'HttpRequestBuilder':
        pass

    @abstractmethod
    def build(self) -> HttpRequest:
        pass

class SimpleRequestBuilder(HttpRequestBuilder):
    def __init__(self):
        self._request = HttpRequest()

    def set_method(self, method: str) -> 'SimpleRequestBuilder':
        self._request.method = method
        return self

    def set_url(self, url: str) -> 'SimpleRequestBuilder':
        self._request.url = url
        return self

    def add_header(self, key: str, value: str) -> 'SimpleRequestBuilder':
        self._request.headers[key] = value
        return self

    def set_body(self, body: str) -> 'SimpleRequestBuilder':
        self._request.body = body
        return self

    def set_timeout(self, ms: int) -> 'SimpleRequestBuilder':
        self._request.timeout = ms
        return self

    def build(self) -> HttpRequest:
        return self._request

# Director
class RequestDirector:
    def __init__(self, builder: HttpRequestBuilder):
        self._builder = builder

    def build_get_request(self, url: str) -> HttpRequest:
        return (self._builder
                .set_method("GET")
                .set_url(url)
                .add_header("Accept", "application/json")
                .build())

    def build_post_request(self, url: str, body: str) -> HttpRequest:
        return (self._builder
                .set_method("POST")
                .set_url(url)
                .add_header("Content-Type", "application/json")
                .set_body(body)
                .build())

# Usage
builder = SimpleRequestBuilder()
director = RequestDirector(builder)

get_request = director.build_get_request("https://api.example.com/users")
print(f"GET {get_request.url}")

# Fluent API without director
request = (SimpleRequestBuilder()
           .set_method("PUT")
           .set_url("https://api.example.com/users/1")
           .add_header("Authorization", "Bearer token123")
           .set_body('{"name": "John"}')
           .set_timeout(5000)
           .build())
```

### Java Implementation

```java
import java.util.HashMap;
import java.util.Map;

class HttpRequest {
    private final String method;
    private final String url;
    private final Map<String, String> headers;
    private final String body;
    private final int timeout;

    private HttpRequest(Builder builder) {
        this.method = builder.method;
        this.url = builder.url;
        this.headers = builder.headers;
        this.body = builder.body;
        this.timeout = builder.timeout;
    }

    // Inner Builder class (common Java pattern)
    public static class Builder {
        private String method = "GET";
        private String url = "";
        private Map<String, String> headers = new HashMap<>();
        private String body = null;
        private int timeout = 30000;

        public Builder method(String method) {
            this.method = method;
            return this;
        }

        public Builder url(String url) {
            this.url = url;
            return this;
        }

        public Builder header(String key, String value) {
            this.headers.put(key, value);
            return this;
        }

        public Builder body(String body) {
            this.body = body;
            return this;
        }

        public Builder timeout(int ms) {
            this.timeout = ms;
            return this;
        }

        public HttpRequest build() {
            return new HttpRequest(this);
        }
    }

    // Getters
    public String getMethod() { return method; }
    public String getUrl() { return url; }
}

// Usage
class Example {
    public static void main(String[] args) {
        HttpRequest request = new HttpRequest.Builder()
            .method("POST")
            .url("https://api.example.com/users")
            .header("Content-Type", "application/json")
            .header("Authorization", "Bearer token123")
            .body("{\"name\": \"John\"}")
            .timeout(5000)
            .build();
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **HTTP Clients** | Building requests with headers, body, auth |
| **SQL Queries** | Query builders (e.g., SQLAlchemy, JOOQ) |
| **Document Generation** | Building PDF, HTML, or Word documents |
| **Test Data** | Creating complex test fixtures |
| **Configuration** | Building configuration objects |
| **UI Components** | Dialog/Form builders |

## Consequences

| Pros | Cons |
|------|------|
| Step-by-step construction | More code than simple constructors |
| Same process, different representations | Requires mutable builder state |
| Isolates construction code | |
| Finer control over construction | |
| Immutable products possible | |

## Builder vs Factory

| Builder | Factory |
|---------|---------|
| Constructs step by step | Creates in one step |
| Complex objects with many parts | Objects from a family |
| Same process, different results | Different types from interface |
| Returns product at end | Returns product immediately |

## Related Patterns

- **Abstract Factory**: Can use Builder to construct products
- **Composite**: Often built by Builder
- **Singleton**: Builder can be a Singleton
