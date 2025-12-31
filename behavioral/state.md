# State

## Intent

Allow an object to alter its behavior when its internal state changes. The object will appear to change its class.

**Also Known As:** Objects for States

## Problem It Solves

When your system needs to:
- Change object behavior based on internal state
- Avoid massive conditional statements for state-dependent behavior
- Make state transitions explicit
- Implement finite state machines cleanly

## Structure

```mermaid
classDiagram
    class Context {
        -state: State
        +setState(state)
        +request()
    }

    class State {
        <<interface>>
        +handle(context)
    }

    class ConcreteStateA {
        +handle(context)
    }

    class ConcreteStateB {
        +handle(context)
    }

    Context o--> State
    State <|.. ConcreteStateA
    State <|.. ConcreteStateB
```

## Participants

| Participant | Role |
|-------------|------|
| **Context** | Maintains current state; delegates state-specific behavior |
| **State** | Defines interface for state-specific behavior |
| **ConcreteState** | Implements behavior for a state |

## When to Use

- Object behavior depends on state and changes at runtime
- Operations have large conditional statements based on state
- State transitions should be explicit

## Example: Document Workflow

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Moderation: submit()
    Moderation --> Draft: reject()
    Moderation --> Published: approve()
    Published --> [*]
```

```mermaid
classDiagram
    class Document {
        -state: State
        +submit()
        +approve()
        +reject()
    }

    class State {
        <<interface>>
        +submit(doc)
        +approve(doc)
        +reject(doc)
    }

    class DraftState {
        +submit(doc)
        +approve(doc)
        +reject(doc)
    }

    class ModerationState {
        +submit(doc)
        +approve(doc)
        +reject(doc)
    }

    class PublishedState {
        +submit(doc)
        +approve(doc)
        +reject(doc)
    }

    Document o--> State
    State <|.. DraftState
    State <|.. ModerationState
    State <|.. PublishedState
```

### Python Implementation

```python
from abc import ABC, abstractmethod

# State interface
class State(ABC):
    @abstractmethod
    def submit(self, document: 'Document') -> None:
        pass

    @abstractmethod
    def approve(self, document: 'Document') -> None:
        pass

    @abstractmethod
    def reject(self, document: 'Document') -> None:
        pass

    @abstractmethod
    def get_name(self) -> str:
        pass

# Concrete States
class DraftState(State):
    def submit(self, document: 'Document') -> None:
        print("Document submitted for review")
        document.state = ModerationState()

    def approve(self, document: 'Document') -> None:
        print("Cannot approve a draft. Submit first.")

    def reject(self, document: 'Document') -> None:
        print("Cannot reject a draft.")

    def get_name(self) -> str:
        return "Draft"

class ModerationState(State):
    def submit(self, document: 'Document') -> None:
        print("Already in moderation.")

    def approve(self, document: 'Document') -> None:
        print("Document approved and published!")
        document.state = PublishedState()

    def reject(self, document: 'Document') -> None:
        print("Document rejected. Back to draft.")
        document.state = DraftState()

    def get_name(self) -> str:
        return "Moderation"

class PublishedState(State):
    def submit(self, document: 'Document') -> None:
        print("Already published.")

    def approve(self, document: 'Document') -> None:
        print("Already published.")

    def reject(self, document: 'Document') -> None:
        print("Cannot reject a published document.")

    def get_name(self) -> str:
        return "Published"

# Context
class Document:
    def __init__(self, title: str):
        self.title = title
        self._state: State = DraftState()

    @property
    def state(self) -> State:
        return self._state

    @state.setter
    def state(self, state: State) -> None:
        self._state = state
        print(f"[{self.title}] State changed to: {state.get_name()}")

    def submit(self) -> None:
        self._state.submit(self)

    def approve(self) -> None:
        self._state.approve(self)

    def reject(self) -> None:
        self._state.reject(self)

# Usage
doc = Document("Design Patterns Article")

print(f"Current state: {doc.state.get_name()}")
doc.approve()  # Can't approve draft
doc.submit()   # Goes to moderation
doc.reject()   # Back to draft
doc.submit()   # Goes to moderation again
doc.approve()  # Published!
doc.reject()   # Can't reject published
```

## Example: Vending Machine

```python
from abc import ABC, abstractmethod

class VendingState(ABC):
    @abstractmethod
    def insert_coin(self, machine: 'VendingMachine') -> None:
        pass

    @abstractmethod
    def select_product(self, machine: 'VendingMachine') -> None:
        pass

    @abstractmethod
    def dispense(self, machine: 'VendingMachine') -> None:
        pass

class IdleState(VendingState):
    def insert_coin(self, machine: 'VendingMachine') -> None:
        print("Coin inserted")
        machine.state = HasCoinState()

    def select_product(self, machine: 'VendingMachine') -> None:
        print("Insert coin first")

    def dispense(self, machine: 'VendingMachine') -> None:
        print("Insert coin and select product first")

class HasCoinState(VendingState):
    def insert_coin(self, machine: 'VendingMachine') -> None:
        print("Coin already inserted")

    def select_product(self, machine: 'VendingMachine') -> None:
        if machine.inventory > 0:
            print("Product selected")
            machine.state = DispensingState()
        else:
            print("Out of stock! Returning coin")
            machine.state = IdleState()

    def dispense(self, machine: 'VendingMachine') -> None:
        print("Select a product first")

class DispensingState(VendingState):
    def insert_coin(self, machine: 'VendingMachine') -> None:
        print("Please wait, dispensing...")

    def select_product(self, machine: 'VendingMachine') -> None:
        print("Please wait, dispensing...")

    def dispense(self, machine: 'VendingMachine') -> None:
        print("Dispensing product...")
        machine.inventory -= 1
        print(f"Enjoy! ({machine.inventory} left)")
        machine.state = IdleState()

class VendingMachine:
    def __init__(self, inventory: int):
        self.inventory = inventory
        self._state: VendingState = IdleState()

    @property
    def state(self) -> VendingState:
        return self._state

    @state.setter
    def state(self, state: VendingState) -> None:
        self._state = state

    def insert_coin(self) -> None:
        self._state.insert_coin(self)

    def select_product(self) -> None:
        self._state.select_product(self)

    def dispense(self) -> None:
        self._state.dispense(self)

# Usage
machine = VendingMachine(2)

machine.select_product()  # Insert coin first
machine.insert_coin()     # Coin inserted
machine.select_product()  # Product selected
machine.dispense()        # Dispensing...
```

### Java Implementation

```java
interface State {
    void submit(Document doc);
    void approve(Document doc);
    void reject(Document doc);
}

class DraftState implements State {
    public void submit(Document doc) {
        System.out.println("Submitted for review");
        doc.setState(new ModerationState());
    }
    public void approve(Document doc) {
        System.out.println("Cannot approve draft");
    }
    public void reject(Document doc) {
        System.out.println("Cannot reject draft");
    }
}

class Document {
    private State state = new DraftState();

    public void setState(State state) {
        this.state = state;
    }

    public void submit() { state.submit(this); }
    public void approve() { state.approve(this); }
    public void reject() { state.reject(this); }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Document Workflow** | Draft → Review → Published |
| **Order Processing** | Pending → Paid → Shipped → Delivered |
| **Game Characters** | Idle → Walking → Jumping → Attacking |
| **Network Connections** | Connecting → Connected → Disconnected |
| **Media Players** | Playing → Paused → Stopped |
| **Traffic Lights** | Red → Green → Yellow |

## State vs Strategy

| State | Strategy |
|-------|----------|
| State changes behavior over time | Client chooses strategy |
| States know about each other (transitions) | Strategies are independent |
| Replaces conditionals on state | Replaces conditionals on algorithm |
| Object appears to change class | Object uses different algorithm |

## Consequences

| Pros | Cons |
|------|------|
| Organizes state-specific code | Many state classes |
| Makes transitions explicit | Overkill for few states |
| State objects can be shared | |

## Related Patterns

- **Flyweight**: State objects often Flyweights
- **Singleton**: State objects are often Singletons
- **Strategy**: Similar structure, different intent
