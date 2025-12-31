# Mediator

## Intent

Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently.

## Problem It Solves

When your system needs to:
- Reduce chaotic dependencies between objects
- Centralize complex communication logic
- Make objects reusable by decoupling them
- Coordinate behavior between many objects

## Structure

```mermaid
classDiagram
    class Mediator {
        <<interface>>
        +notify(sender, event)
    }

    class ConcreteMediator {
        -colleague1: Colleague1
        -colleague2: Colleague2
        +notify(sender, event)
    }

    class Colleague {
        <<abstract>>
        #mediator: Mediator
        +setMediator(mediator)
    }

    class Colleague1 {
        +doA()
    }

    class Colleague2 {
        +doB()
    }

    Mediator <|.. ConcreteMediator
    Colleague <|-- Colleague1
    Colleague <|-- Colleague2
    ConcreteMediator --> Colleague1
    ConcreteMediator --> Colleague2
    Colleague --> Mediator
```

## Participants

| Participant | Role |
|-------------|------|
| **Mediator** | Defines interface for communicating with Colleagues |
| **ConcreteMediator** | Implements coordination between Colleagues |
| **Colleague** | Knows its Mediator; communicates through it |

## When to Use

- Objects communicate in complex but well-defined ways
- Reusing an object is difficult because it refers to many others
- Behavior distributed between classes should be customizable

## Example: Chat Room

```mermaid
classDiagram
    class ChatMediator {
        <<interface>>
        +sendMessage(message, user)
        +addUser(user)
    }

    class ChatRoom {
        -users: List~User~
        +sendMessage(message, user)
        +addUser(user)
    }

    class User {
        <<abstract>>
        #mediator: ChatMediator
        #name: String
        +send(message)
        +receive(message)
    }

    class RegularUser {
        +send(message)
        +receive(message)
    }

    class AdminUser {
        +send(message)
        +receive(message)
        +kickUser(user)
    }

    ChatMediator <|.. ChatRoom
    User <|-- RegularUser
    User <|-- AdminUser
    ChatRoom o--> User
    User --> ChatMediator
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from typing import List

# Mediator interface
class ChatMediator(ABC):
    @abstractmethod
    def send_message(self, message: str, sender: 'User') -> None:
        pass

    @abstractmethod
    def add_user(self, user: 'User') -> None:
        pass

# Concrete Mediator
class ChatRoom(ChatMediator):
    def __init__(self):
        self._users: List['User'] = []

    def add_user(self, user: 'User') -> None:
        self._users.append(user)
        print(f"[{user.name}] joined the chat")

    def send_message(self, message: str, sender: 'User') -> None:
        for user in self._users:
            if user != sender:
                user.receive(message, sender.name)

# Colleague
class User(ABC):
    def __init__(self, name: str, mediator: ChatMediator):
        self._name = name
        self._mediator = mediator
        mediator.add_user(self)

    @property
    def name(self) -> str:
        return self._name

    def send(self, message: str) -> None:
        print(f"[{self._name}] sends: {message}")
        self._mediator.send_message(message, self)

    @abstractmethod
    def receive(self, message: str, sender: str) -> None:
        pass

class RegularUser(User):
    def receive(self, message: str, sender: str) -> None:
        print(f"[{self._name}] received from [{sender}]: {message}")

class AdminUser(User):
    def receive(self, message: str, sender: str) -> None:
        print(f"[ADMIN {self._name}] received from [{sender}]: {message}")

# Usage
chat_room = ChatRoom()

alice = RegularUser("Alice", chat_room)
bob = RegularUser("Bob", chat_room)
admin = AdminUser("Admin", chat_room)

alice.send("Hello everyone!")
bob.send("Hi Alice!")
admin.send("Welcome to the chat!")
```

## Example: UI Form Dialog

```python
from abc import ABC, abstractmethod

# Mediator
class DialogMediator(ABC):
    @abstractmethod
    def notify(self, sender: 'Component', event: str) -> None:
        pass

# Colleague base
class Component:
    def __init__(self, mediator: DialogMediator = None):
        self._mediator = mediator

    def set_mediator(self, mediator: DialogMediator) -> None:
        self._mediator = mediator

# Concrete Components
class Checkbox(Component):
    def __init__(self, checked: bool = False):
        super().__init__()
        self._checked = checked

    @property
    def checked(self) -> bool:
        return self._checked

    def toggle(self) -> None:
        self._checked = not self._checked
        if self._mediator:
            self._mediator.notify(self, "toggle")

class TextInput(Component):
    def __init__(self, enabled: bool = True):
        super().__init__()
        self._enabled = enabled
        self._text = ""

    @property
    def enabled(self) -> bool:
        return self._enabled

    @enabled.setter
    def enabled(self, value: bool) -> None:
        self._enabled = value
        print(f"TextInput {'enabled' if value else 'disabled'}")

    def set_text(self, text: str) -> None:
        if self._enabled:
            self._text = text
            if self._mediator:
                self._mediator.notify(self, "text_changed")

class Button(Component):
    def __init__(self, enabled: bool = True):
        super().__init__()
        self._enabled = enabled

    @property
    def enabled(self) -> bool:
        return self._enabled

    @enabled.setter
    def enabled(self, value: bool) -> None:
        self._enabled = value
        print(f"Button {'enabled' if value else 'disabled'}")

    def click(self) -> None:
        if self._enabled and self._mediator:
            self._mediator.notify(self, "click")

# Concrete Mediator
class AuthDialog(DialogMediator):
    def __init__(self):
        self.guest_checkbox = Checkbox()
        self.username_input = TextInput()
        self.password_input = TextInput()
        self.submit_button = Button()

        for component in [self.guest_checkbox, self.username_input,
                          self.password_input, self.submit_button]:
            component.set_mediator(self)

    def notify(self, sender: Component, event: str) -> None:
        if sender == self.guest_checkbox and event == "toggle":
            # When guest mode toggled, disable/enable form fields
            is_guest = self.guest_checkbox.checked
            self.username_input.enabled = not is_guest
            self.password_input.enabled = not is_guest
            print(f"Guest mode: {is_guest}")

        elif sender == self.submit_button and event == "click":
            if self.guest_checkbox.checked:
                print("Logging in as guest...")
            else:
                print("Logging in with credentials...")

# Usage
dialog = AuthDialog()
dialog.guest_checkbox.toggle()  # Disables inputs
dialog.submit_button.click()    # Logs in as guest
dialog.guest_checkbox.toggle()  # Re-enables inputs
```

### Java Implementation

```java
interface ChatMediator {
    void sendMessage(String message, User sender);
    void addUser(User user);
}

class ChatRoom implements ChatMediator {
    private List<User> users = new ArrayList<>();

    public void addUser(User user) {
        users.add(user);
    }

    public void sendMessage(String message, User sender) {
        for (User user : users) {
            if (user != sender) {
                user.receive(message, sender.getName());
            }
        }
    }
}

abstract class User {
    protected ChatMediator mediator;
    protected String name;

    public User(String name, ChatMediator mediator) {
        this.name = name;
        this.mediator = mediator;
        mediator.addUser(this);
    }

    public void send(String message) {
        mediator.sendMessage(message, this);
    }

    public abstract void receive(String message, String sender);
    public String getName() { return name; }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **GUI Frameworks** | Dialog coordinators |
| **Chat Systems** | Chat room servers |
| **Air Traffic** | Control tower coordination |
| **Event Systems** | Event dispatchers |
| **MVC** | Controller as mediator |
| **Microservices** | Message brokers |

## Consequences

| Pros | Cons |
|------|------|
| Reduces coupling between components | Mediator can become a god object |
| Easier to reuse components | Centralized control point |
| Simplifies object protocols | |
| Centralizes control | |

## Mediator vs Observer

| Mediator | Observer |
|----------|----------|
| Bidirectional communication | One-directional (subject to observers) |
| Components know mediator | Observers may not know each other |
| Mediator orchestrates | Subject just notifies |

## Related Patterns

- **Facade**: Simplifies interface; Mediator coordinates behavior
- **Observer**: Can implement Mediator using Observer
- **Command**: Can use to parameterize mediator with requests
