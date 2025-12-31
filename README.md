# Design Patterns - Gang of Four

A comprehensive reference for the 23 classic design patterns from "Design Patterns: Elements of Reusable Object-Oriented Software" by Gamma, Helm, Johnson, and Vlissides.

## Quick Reference

| Category | Pattern | Intent |
|----------|---------|--------|
| **Creational** | [Abstract Factory](creational/abstract_factory.md) | Create families of related objects without specifying concrete classes |
| | [Builder](creational/builder.md) | Separate complex object construction from its representation |
| | [Factory Method](creational/factory_method.md) | Let subclasses decide which class to instantiate |
| | [Prototype](creational/prototype.md) | Create objects by cloning a prototypical instance |
| | [Singleton](creational/singleton.md) | Ensure a class has only one instance |
| **Structural** | [Adapter](structural/adapter.md) | Convert an interface into another interface clients expect |
| | [Bridge](structural/bridge.md) | Decouple abstraction from implementation |
| | [Composite](structural/composite.md) | Compose objects into tree structures for part-whole hierarchies |
| | [Decorator](structural/decorator.md) | Attach additional responsibilities dynamically |
| | [Facade](structural/facade.md) | Provide a unified interface to a subsystem |
| | [Flyweight](structural/flyweight.md) | Use sharing to support large numbers of fine-grained objects |
| | [Proxy](structural/proxy.md) | Provide a surrogate to control access to an object |
| **Behavioral** | [Chain of Responsibility](behavioral/chain_of_responsibility.md) | Pass request along a chain until an object handles it |
| | [Command](behavioral/command.md) | Encapsulate a request as an object |
| | [Interpreter](behavioral/interpreter.md) | Define a grammar representation and interpreter |
| | [Iterator](behavioral/iterator.md) | Access elements sequentially without exposing internals |
| | [Mediator](behavioral/mediator.md) | Encapsulate how objects interact |
| | [Memento](behavioral/memento.md) | Capture and restore object state |
| | [Observer](behavioral/observer.md) | Notify dependents when state changes |
| | [State](behavioral/state.md) | Alter behavior when internal state changes |
| | [Strategy](behavioral/strategy.md) | Encapsulate interchangeable algorithms |
| | [Template Method](behavioral/template_method.md) | Define algorithm skeleton, defer steps to subclasses |
| | [Visitor](behavioral/visitor.md) | Define operations without changing element classes |

---

## Pattern Categories

### Creational Patterns
*Deal with object creation mechanisms, trying to create objects in a manner suitable to the situation.*

| Pattern | When to Use | Key Benefit |
|---------|-------------|-------------|
| [Abstract Factory](creational/abstract_factory.md) | Need to create families of related products | Platform independence |
| [Builder](creational/builder.md) | Complex object with many optional parts | Step-by-step construction |
| [Factory Method](creational/factory_method.md) | Class can't anticipate object types to create | Defer to subclasses |
| [Prototype](creational/prototype.md) | Creating object is expensive; clone instead | Avoid subclass explosion |
| [Singleton](creational/singleton.md) | Exactly one instance needed globally | Controlled access |

### Structural Patterns
*Deal with object composition, creating relationships between objects to form larger structures.*

| Pattern | When to Use | Key Benefit |
|---------|-------------|-------------|
| [Adapter](structural/adapter.md) | Incompatible interfaces need to work together | Interface conversion |
| [Bridge](structural/bridge.md) | Abstraction and implementation vary independently | Decoupling |
| [Composite](structural/composite.md) | Tree structures with uniform treatment | Part-whole hierarchies |
| [Decorator](structural/decorator.md) | Add responsibilities without subclassing | Dynamic extension |
| [Facade](structural/facade.md) | Simplify complex subsystem access | Reduced complexity |
| [Flyweight](structural/flyweight.md) | Many similar objects consume too much memory | Memory optimization |
| [Proxy](structural/proxy.md) | Control access to an object | Lazy loading, security |

### Behavioral Patterns
*Deal with communication between objects, defining how objects interact and distribute responsibility.*

| Pattern | When to Use | Key Benefit |
|---------|-------------|-------------|
| [Chain of Responsibility](behavioral/chain_of_responsibility.md) | Multiple handlers for a request | Decoupled sender/receiver |
| [Command](behavioral/command.md) | Parameterize objects with operations | Undo/redo, queuing |
| [Interpreter](behavioral/interpreter.md) | Simple grammar to interpret | Language processing |
| [Iterator](behavioral/iterator.md) | Traverse collection without exposing structure | Uniform traversal |
| [Mediator](behavioral/mediator.md) | Many objects communicate in complex ways | Centralized control |
| [Memento](behavioral/memento.md) | Need to restore previous state | State snapshots |
| [Observer](behavioral/observer.md) | Object changes should notify others | Event handling |
| [State](behavioral/state.md) | Behavior depends on object state | State machines |
| [Strategy](behavioral/strategy.md) | Multiple algorithms for same task | Algorithm flexibility |
| [Template Method](behavioral/template_method.md) | Algorithm structure fixed, steps vary | Code reuse |
| [Visitor](behavioral/visitor.md) | Add operations to class hierarchy | Open/closed principle |

---

## Pattern Relationships

```
                        ┌─────────────┐
        ┌───────────────│  Abstract   │───────────────┐
        │               │  Factory    │               │
        │               └──────┬──────┘               │
        │                      │ creates              │
        ▼                      ▼                      ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│   Singleton   │      │   Prototype   │      │    Builder    │
└───────────────┘      └───────────────┘      └───────────────┘
        │                                             │
        │              ┌───────────────┐              │
        └──────────────│Factory Method │──────────────┘
                       └───────────────┘
```

### Common Pattern Combinations

- **Composite + Iterator**: Traverse tree structures
- **Composite + Visitor**: Operations on tree structures
- **Strategy + Factory Method**: Create strategies dynamically
- **Observer + Mediator**: Coordinated state changes
- **Command + Memento**: Undo/redo functionality
- **State + Singleton**: Shared state objects
- **Decorator + Composite**: Flexible object enhancement

---

## Choosing a Pattern

### By Problem Type

| Problem | Consider |
|---------|----------|
| Object creation is complex | Builder, Abstract Factory |
| Need only one instance | Singleton |
| Interface incompatibility | Adapter |
| Need to add features dynamically | Decorator |
| Complex subsystem | Facade |
| Handle requests flexibly | Chain of Responsibility, Command |
| Need undo functionality | Command + Memento |
| State-dependent behavior | State |
| Algorithm selection at runtime | Strategy |
| Traversing collections | Iterator |
| Event notification | Observer |

### Decision Tree

```
Need to create objects?
├── Yes: Is creation complex?
│   ├── Yes: Builder
│   └── No: Need families of objects?
│       ├── Yes: Abstract Factory
│       └── No: Defer to subclasses?
│           ├── Yes: Factory Method
│           └── No: Clone existing? → Prototype
│                   Only one instance? → Singleton
└── No: Need to structure objects?
    ├── Yes: Tree structure? → Composite
    │       Interface mismatch? → Adapter
    │       Add responsibilities? → Decorator
    │       Simplify interface? → Facade
    │       Control access? → Proxy
    └── No: Behavioral?
            Request handling? → Chain of Responsibility, Command
            State-dependent? → State
            Algorithm varies? → Strategy
            Notify changes? → Observer
```

---

## References

- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley.
