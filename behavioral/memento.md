# Memento

## Intent

Without violating encapsulation, capture and externalize an object's internal state so that the object can be restored to this state later.

**Also Known As:** Token

## Problem It Solves

When your system needs to:
- Save and restore object state without violating encapsulation
- Implement undo/redo functionality
- Create snapshots of object state
- Implement checkpoint/rollback mechanisms

## Structure

```mermaid
classDiagram
    class Originator {
        -state
        +save() Memento
        +restore(memento)
    }

    class Memento {
        -state
        +getState()
    }

    class Caretaker {
        -mementos: List~Memento~
        +backup()
        +undo()
    }

    Originator --> Memento : creates
    Caretaker o--> Memento
    Caretaker --> Originator
```

## Participants

| Participant | Role |
|-------------|------|
| **Memento** | Stores internal state of Originator; protects against access |
| **Originator** | Creates memento with its state; restores from memento |
| **Caretaker** | Keeps mementos; never examines memento contents |

## When to Use

- Need to save/restore object state
- Direct access to state would violate encapsulation
- Implementing undo mechanisms
- Need checkpoints for rollback

## Example: Text Editor with Undo

```mermaid
classDiagram
    class Editor {
        -content: String
        -cursorPosition: int
        +type(text)
        +delete()
        +save() EditorMemento
        +restore(memento)
    }

    class EditorMemento {
        -content: String
        -cursorPosition: int
        +getContent()
        +getCursorPosition()
    }

    class History {
        -snapshots: List~EditorMemento~
        +push(memento)
        +pop() EditorMemento
    }

    Editor --> EditorMemento : creates
    History o--> EditorMemento
```

### Python Implementation

```python
from dataclasses import dataclass
from typing import List
from datetime import datetime

# Memento (immutable snapshot)
@dataclass(frozen=True)
class EditorMemento:
    _content: str
    _cursor_position: int
    _timestamp: str

    # Only Originator should access these
    def get_state(self) -> tuple:
        return (self._content, self._cursor_position)

    def get_timestamp(self) -> str:
        return self._timestamp

# Originator
class Editor:
    def __init__(self):
        self._content = ""
        self._cursor_position = 0

    @property
    def content(self) -> str:
        return self._content

    def type_text(self, text: str) -> None:
        before = self._content[:self._cursor_position]
        after = self._content[self._cursor_position:]
        self._content = before + text + after
        self._cursor_position += len(text)
        print(f"Content: '{self._content}' (cursor at {self._cursor_position})")

    def delete(self, length: int = 1) -> None:
        if self._cursor_position > 0:
            before = self._content[:max(0, self._cursor_position - length)]
            after = self._content[self._cursor_position:]
            self._content = before + after
            self._cursor_position = max(0, self._cursor_position - length)
            print(f"Content: '{self._content}' (cursor at {self._cursor_position})")

    def save(self) -> EditorMemento:
        timestamp = datetime.now().strftime("%H:%M:%S")
        return EditorMemento(self._content, self._cursor_position, timestamp)

    def restore(self, memento: EditorMemento) -> None:
        self._content, self._cursor_position = memento.get_state()
        print(f"Restored to: '{self._content}' (cursor at {self._cursor_position})")

# Caretaker
class History:
    def __init__(self, editor: Editor):
        self._editor = editor
        self._history: List[EditorMemento] = []

    def backup(self) -> None:
        memento = self._editor.save()
        self._history.append(memento)
        print(f"Saved snapshot at {memento.get_timestamp()}")

    def undo(self) -> None:
        if not self._history:
            print("Nothing to undo")
            return
        memento = self._history.pop()
        self._editor.restore(memento)

    def show_history(self) -> None:
        print(f"History: {len(self._history)} snapshots")
        for i, m in enumerate(self._history):
            print(f"  {i}: {m.get_timestamp()}")

# Usage
editor = Editor()
history = History(editor)

history.backup()  # Save empty state
editor.type_text("Hello")

history.backup()
editor.type_text(" World")

history.backup()
editor.type_text("!")

print(f"\nFinal content: '{editor.content}'")

print("\n--- Undoing ---")
history.undo()  # Back to "Hello World"
history.undo()  # Back to "Hello"
history.undo()  # Back to ""
```

## Example: Game Save System

```python
from dataclasses import dataclass
from typing import Dict, List
import json

@dataclass(frozen=True)
class GameMemento:
    _state: str  # JSON serialized state

    def get_state(self) -> str:
        return self._state

class GameCharacter:
    def __init__(self, name: str):
        self.name = name
        self.level = 1
        self.health = 100
        self.position = (0, 0)
        self.inventory: List[str] = []

    def level_up(self) -> None:
        self.level += 1
        self.health = 100
        print(f"{self.name} leveled up to {self.level}!")

    def take_damage(self, amount: int) -> None:
        self.health = max(0, self.health - amount)
        print(f"{self.name} took {amount} damage. Health: {self.health}")

    def move(self, x: int, y: int) -> None:
        self.position = (self.position[0] + x, self.position[1] + y)
        print(f"{self.name} moved to {self.position}")

    def add_item(self, item: str) -> None:
        self.inventory.append(item)
        print(f"{self.name} got {item}")

    def save(self) -> GameMemento:
        state = {
            "name": self.name,
            "level": self.level,
            "health": self.health,
            "position": self.position,
            "inventory": self.inventory.copy()
        }
        return GameMemento(json.dumps(state))

    def load(self, memento: GameMemento) -> None:
        state = json.loads(memento.get_state())
        self.name = state["name"]
        self.level = state["level"]
        self.health = state["health"]
        self.position = tuple(state["position"])
        self.inventory = state["inventory"]
        print(f"Game loaded: {self.name} at level {self.level}")

    def __str__(self) -> str:
        return (f"{self.name}: Level {self.level}, HP {self.health}, "
                f"Pos {self.position}, Items: {self.inventory}")

class SaveManager:
    def __init__(self):
        self._saves: Dict[str, GameMemento] = {}

    def save_game(self, slot: str, character: GameCharacter) -> None:
        self._saves[slot] = character.save()
        print(f"Game saved to slot '{slot}'")

    def load_game(self, slot: str, character: GameCharacter) -> bool:
        if slot not in self._saves:
            print(f"No save in slot '{slot}'")
            return False
        character.load(self._saves[slot])
        return True

    def list_saves(self) -> None:
        print(f"Available saves: {list(self._saves.keys())}")

# Usage
hero = GameCharacter("Hero")
save_manager = SaveManager()

# Play game
hero.move(5, 3)
hero.add_item("Sword")
hero.level_up()

save_manager.save_game("slot1", hero)

# Continue playing
hero.take_damage(80)
hero.move(2, 1)
print(f"\nCurrent state: {hero}")

# Load saved game
print("\n--- Loading save ---")
save_manager.load_game("slot1", hero)
print(f"Restored state: {hero}")
```

### Java Implementation

```java
// Memento (inner class for encapsulation)
class Editor {
    private String content = "";

    public void type(String text) {
        content += text;
    }

    public Memento save() {
        return new Memento(content);
    }

    public void restore(Memento memento) {
        this.content = memento.getState();
    }

    // Nested Memento class
    public static class Memento {
        private final String state;

        private Memento(String state) {
            this.state = state;
        }

        private String getState() {
            return state;
        }
    }
}

class History {
    private Stack<Editor.Memento> history = new Stack<>();

    public void push(Editor.Memento memento) {
        history.push(memento);
    }

    public Editor.Memento pop() {
        return history.pop();
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Text Editors** | Undo/redo functionality |
| **Games** | Save/load game state |
| **Databases** | Transaction rollback |
| **Graphics** | Undo in drawing apps |
| **Version Control** | Snapshots/commits |
| **Wizards** | Multi-step form state |

## Consequences

| Pros | Cons |
|------|------|
| Preserves encapsulation | Memory cost of storing mementos |
| Simplifies originator | Caretaker must track memento lifecycle |
| Easy state snapshots | Some languages can't protect memento |

## Related Patterns

- **Command**: Commands can use Memento for undo state
- **Iterator**: Memento can store iteration state
- **Prototype**: Can be used instead if state is simple
