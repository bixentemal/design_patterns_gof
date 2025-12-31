# Template Method

## Intent

Define the skeleton of an algorithm in an operation, deferring some steps to subclasses. Template Method lets subclasses redefine certain steps of an algorithm without changing the algorithm's structure.

## Problem It Solves

When your system needs to:
- Define algorithm structure but let subclasses customize steps
- Avoid code duplication in related classes
- Control extension points for subclasses
- Ensure algorithm invariants are maintained

## Structure

```mermaid
classDiagram
    class AbstractClass {
        +templateMethod()
        #primitiveOperation1()*
        #primitiveOperation2()*
        #hook()
    }

    class ConcreteClassA {
        #primitiveOperation1()
        #primitiveOperation2()
    }

    class ConcreteClassB {
        #primitiveOperation1()
        #primitiveOperation2()
        #hook()
    }

    AbstractClass <|-- ConcreteClassA
    AbstractClass <|-- ConcreteClassB
```

## Participants

| Participant | Role |
|-------------|------|
| **AbstractClass** | Defines template method skeleton; defines abstract primitive operations |
| **ConcreteClass** | Implements primitive operations to carry out subclass-specific steps |

## Types of Operations

| Type | Description |
|------|-------------|
| **Primitive** | Abstract operations subclasses MUST override |
| **Hook** | Operations with default behavior subclasses MAY override |
| **Concrete** | Fixed operations that CANNOT be overridden |

## When to Use

- Implement invariant parts of algorithm once
- Common behavior should be in one class
- Control subclass extensions
- "Don't call us, we'll call you" (Hollywood Principle)

## Example: Data Mining Pipeline

```mermaid
classDiagram
    class DataMiner {
        +mine(path)
        #openFile(path)*
        #extractData()*
        #parseData()*
        #analyzeData()
        #sendReport()
        #closeFile()
    }

    class PDFDataMiner {
        #openFile(path)
        #extractData()
        #parseData()
    }

    class CSVDataMiner {
        #openFile(path)
        #extractData()
        #parseData()
    }

    class JSONDataMiner {
        #openFile(path)
        #extractData()
        #parseData()
    }

    DataMiner <|-- PDFDataMiner
    DataMiner <|-- CSVDataMiner
    DataMiner <|-- JSONDataMiner
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Any

class DataMiner(ABC):
    """Template Method pattern: defines algorithm skeleton"""

    def mine(self, path: str) -> Dict[str, Any]:
        """Template method - defines the algorithm structure"""
        file = self.open_file(path)
        raw_data = self.extract_data(file)
        parsed_data = self.parse_data(raw_data)

        # Hook - subclasses can override
        if self.should_analyze():
            analysis = self.analyze_data(parsed_data)
        else:
            analysis = {}

        self.send_report(parsed_data, analysis)
        self.close_file(file)

        return {"data": parsed_data, "analysis": analysis}

    @abstractmethod
    def open_file(self, path: str) -> Any:
        """Primitive operation - MUST be implemented"""
        pass

    @abstractmethod
    def extract_data(self, file: Any) -> str:
        """Primitive operation - MUST be implemented"""
        pass

    @abstractmethod
    def parse_data(self, raw_data: str) -> List[Dict]:
        """Primitive operation - MUST be implemented"""
        pass

    def should_analyze(self) -> bool:
        """Hook - CAN be overridden"""
        return True

    def analyze_data(self, data: List[Dict]) -> Dict:
        """Concrete operation with default implementation"""
        return {
            "count": len(data),
            "fields": list(data[0].keys()) if data else []
        }

    def send_report(self, data: List[Dict], analysis: Dict) -> None:
        """Concrete operation"""
        print(f"Report: {len(data)} records processed")
        print(f"Analysis: {analysis}")

    def close_file(self, file: Any) -> None:
        """Concrete operation"""
        print("File closed")

# Concrete implementations
class CSVDataMiner(DataMiner):
    def open_file(self, path: str) -> Any:
        print(f"Opening CSV file: {path}")
        return {"path": path, "type": "csv"}

    def extract_data(self, file: Any) -> str:
        print("Extracting data from CSV")
        return "name,age,city\nAlice,30,NYC\nBob,25,LA"

    def parse_data(self, raw_data: str) -> List[Dict]:
        print("Parsing CSV data")
        lines = raw_data.strip().split('\n')
        headers = lines[0].split(',')
        return [
            dict(zip(headers, line.split(',')))
            for line in lines[1:]
        ]

class JSONDataMiner(DataMiner):
    def open_file(self, path: str) -> Any:
        print(f"Opening JSON file: {path}")
        return {"path": path, "type": "json"}

    def extract_data(self, file: Any) -> str:
        print("Extracting data from JSON")
        return '[{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}]'

    def parse_data(self, raw_data: str) -> List[Dict]:
        import json
        print("Parsing JSON data")
        return json.loads(raw_data)

    def should_analyze(self) -> bool:
        # Override hook - skip analysis for JSON
        return False

# Usage
print("=== Mining CSV ===")
csv_miner = CSVDataMiner()
csv_miner.mine("data.csv")

print("\n=== Mining JSON ===")
json_miner = JSONDataMiner()
json_miner.mine("data.json")
```

## Example: Beverage Preparation

```python
from abc import ABC, abstractmethod

class Beverage(ABC):
    """Template for preparing beverages"""

    def prepare(self) -> None:
        """Template method"""
        self.boil_water()
        self.brew()
        self.pour_in_cup()
        if self.customer_wants_condiments():
            self.add_condiments()

    def boil_water(self) -> None:
        print("Boiling water")

    def pour_in_cup(self) -> None:
        print("Pouring into cup")

    @abstractmethod
    def brew(self) -> None:
        """Primitive - must override"""
        pass

    @abstractmethod
    def add_condiments(self) -> None:
        """Primitive - must override"""
        pass

    def customer_wants_condiments(self) -> bool:
        """Hook - can override"""
        return True

class Tea(Beverage):
    def brew(self) -> None:
        print("Steeping the tea")

    def add_condiments(self) -> None:
        print("Adding lemon")

class Coffee(Beverage):
    def brew(self) -> None:
        print("Dripping coffee through filter")

    def add_condiments(self) -> None:
        print("Adding sugar and milk")

class BlackCoffee(Coffee):
    def customer_wants_condiments(self) -> bool:
        return False  # No condiments

# Usage
print("Making Tea:")
Tea().prepare()

print("\nMaking Coffee:")
Coffee().prepare()

print("\nMaking Black Coffee:")
BlackCoffee().prepare()
```

### Java Implementation

```java
abstract class DataMiner {
    // Template method
    public final void mine(String path) {
        openFile(path);
        extractData();
        parseData();
        if (shouldAnalyze()) {
            analyzeData();
        }
        sendReport();
        closeFile();
    }

    abstract void openFile(String path);
    abstract void extractData();
    abstract void parseData();

    // Hook
    boolean shouldAnalyze() { return true; }

    void analyzeData() {
        System.out.println("Analyzing data...");
    }

    void sendReport() {
        System.out.println("Sending report...");
    }

    void closeFile() {
        System.out.println("Closing file...");
    }
}

class CSVDataMiner extends DataMiner {
    void openFile(String path) {
        System.out.println("Opening CSV: " + path);
    }
    void extractData() {
        System.out.println("Extracting CSV data");
    }
    void parseData() {
        System.out.println("Parsing CSV");
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Frameworks** | Test frameworks (setUp, runTest, tearDown) |
| **Data Processing** | ETL pipelines |
| **Web Frameworks** | Request handling lifecycle |
| **Build Systems** | Build process (compile, test, package) |
| **Games** | Game loop (update, render) |
| **Document Processing** | Parse, process, output |

## Template Method vs Strategy

| Template Method | Strategy |
|-----------------|----------|
| Uses inheritance | Uses composition |
| Algorithm structure fixed | Entire algorithm varies |
| Compile-time binding | Runtime binding |
| Inverts control (Hollywood) | Direct delegation |

## Consequences

| Pros | Cons |
|------|------|
| Code reuse | Inheritance limitations |
| Controlled extension points | Can be inflexible |
| Inverts control cleanly | Subclasses tightly coupled |
| Easy to understand | |

## Related Patterns

- **Factory Method**: Often called by Template Methods
- **Strategy**: Alternative using composition instead of inheritance
