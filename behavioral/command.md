# Command

## Intent

Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.

**Also Known As:** Action, Transaction

## Problem It Solves

When your system needs to:
- Parameterize objects with actions
- Specify, queue, and execute requests at different times
- Support undo/redo functionality
- Support logging changes for recovery
- Structure system around high-level operations built on primitives

## Structure

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute()
        +undo()
    }

    class ConcreteCommand {
        -receiver: Receiver
        -state
        +execute()
        +undo()
    }

    class Invoker {
        -command: Command
        +setCommand(Command)
        +executeCommand()
    }

    class Receiver {
        +action()
    }

    class Client

    Command <|.. ConcreteCommand
    ConcreteCommand --> Receiver
    Invoker --> Command
    Client --> ConcreteCommand
    Client --> Receiver
```

## Participants

| Participant | Role |
|-------------|------|
| **Command** | Declares interface for executing an operation |
| **ConcreteCommand** | Binds Receiver to action; implements Execute |
| **Client** | Creates ConcreteCommand and sets its Receiver |
| **Invoker** | Asks command to carry out the request |
| **Receiver** | Knows how to perform the operations |

## When to Use

- Parameterize objects with an action to perform
- Specify, queue, and execute requests at different times
- Support undo
- Support logging/recovery
- Structure system around high-level operations

## Example: Text Editor with Undo

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute()
        +undo()
    }

    class InsertTextCommand {
        -document: Document
        -text: String
        -position: int
        +execute()
        +undo()
    }

    class DeleteTextCommand {
        -document: Document
        -deletedText: String
        -position: int
        +execute()
        +undo()
    }

    class Editor {
        -history: List~Command~
        +executeCommand(cmd)
        +undo()
        +redo()
    }

    class Document {
        -content: String
        +insertAt(pos, text)
        +deleteAt(pos, length)
        +getText()
    }

    Command <|.. InsertTextCommand
    Command <|.. DeleteTextCommand
    InsertTextCommand --> Document
    DeleteTextCommand --> Document
    Editor --> Command
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from typing import List

# Receiver
class Document:
    def __init__(self):
        self._content = ""

    def insert_at(self, position: int, text: str) -> None:
        self._content = self._content[:position] + text + self._content[position:]

    def delete_at(self, position: int, length: int) -> str:
        deleted = self._content[position:position + length]
        self._content = self._content[:position] + self._content[position + length:]
        return deleted

    def get_content(self) -> str:
        return self._content

# Command interface
class Command(ABC):
    @abstractmethod
    def execute(self) -> None:
        pass

    @abstractmethod
    def undo(self) -> None:
        pass

# Concrete Commands
class InsertTextCommand(Command):
    def __init__(self, document: Document, position: int, text: str):
        self._document = document
        self._position = position
        self._text = text

    def execute(self) -> None:
        self._document.insert_at(self._position, self._text)

    def undo(self) -> None:
        self._document.delete_at(self._position, len(self._text))

class DeleteTextCommand(Command):
    def __init__(self, document: Document, position: int, length: int):
        self._document = document
        self._position = position
        self._length = length
        self._deleted_text = ""

    def execute(self) -> None:
        self._deleted_text = self._document.delete_at(self._position, self._length)

    def undo(self) -> None:
        self._document.insert_at(self._position, self._deleted_text)

# Invoker with undo/redo support
class Editor:
    def __init__(self, document: Document):
        self._document = document
        self._history: List[Command] = []
        self._redo_stack: List[Command] = []

    def execute(self, command: Command) -> None:
        command.execute()
        self._history.append(command)
        self._redo_stack.clear()  # Clear redo after new command

    def undo(self) -> None:
        if self._history:
            command = self._history.pop()
            command.undo()
            self._redo_stack.append(command)
            print("Undo performed")

    def redo(self) -> None:
        if self._redo_stack:
            command = self._redo_stack.pop()
            command.execute()
            self._history.append(command)
            print("Redo performed")

    def insert(self, position: int, text: str) -> None:
        self.execute(InsertTextCommand(self._document, position, text))

    def delete(self, position: int, length: int) -> None:
        self.execute(DeleteTextCommand(self._document, position, length))

    def show(self) -> None:
        print(f"Content: '{self._document.get_content()}'")

# Usage
doc = Document()
editor = Editor(doc)

editor.insert(0, "Hello")
editor.show()  # Content: 'Hello'

editor.insert(5, " World")
editor.show()  # Content: 'Hello World'

editor.delete(5, 6)
editor.show()  # Content: 'Hello'

editor.undo()
editor.show()  # Content: 'Hello World'

editor.undo()
editor.show()  # Content: 'Hello'

editor.redo()
editor.show()  # Content: 'Hello World'
```

## Example: Remote Control

```python
from abc import ABC, abstractmethod

# Receiver classes
class Light:
    def __init__(self, location: str):
        self.location = location

    def on(self):
        print(f"{self.location} light is ON")

    def off(self):
        print(f"{self.location} light is OFF")

class Stereo:
    def __init__(self, location: str):
        self.location = location

    def on(self):
        print(f"{self.location} stereo is ON")

    def off(self):
        print(f"{self.location} stereo is OFF")

    def set_cd(self):
        print(f"{self.location} stereo set to CD")

    def set_volume(self, volume: int):
        print(f"{self.location} stereo volume set to {volume}")

# Command interface
class Command(ABC):
    @abstractmethod
    def execute(self):
        pass

    @abstractmethod
    def undo(self):
        pass

# Concrete Commands
class LightOnCommand(Command):
    def __init__(self, light: Light):
        self._light = light

    def execute(self):
        self._light.on()

    def undo(self):
        self._light.off()

class LightOffCommand(Command):
    def __init__(self, light: Light):
        self._light = light

    def execute(self):
        self._light.off()

    def undo(self):
        self._light.on()

class StereoOnWithCDCommand(Command):
    def __init__(self, stereo: Stereo):
        self._stereo = stereo

    def execute(self):
        self._stereo.on()
        self._stereo.set_cd()
        self._stereo.set_volume(11)

    def undo(self):
        self._stereo.off()

# Macro Command (composite)
class MacroCommand(Command):
    def __init__(self, commands: list):
        self._commands = commands

    def execute(self):
        for cmd in self._commands:
            cmd.execute()

    def undo(self):
        for cmd in reversed(self._commands):
            cmd.undo()

# Invoker
class RemoteControl:
    def __init__(self, slots: int = 7):
        self._on_commands = [NoCommand()] * slots
        self._off_commands = [NoCommand()] * slots
        self._last_command: Command = NoCommand()

    def set_command(self, slot: int, on_cmd: Command, off_cmd: Command):
        self._on_commands[slot] = on_cmd
        self._off_commands[slot] = off_cmd

    def on_button_pressed(self, slot: int):
        self._on_commands[slot].execute()
        self._last_command = self._on_commands[slot]

    def off_button_pressed(self, slot: int):
        self._off_commands[slot].execute()
        self._last_command = self._off_commands[slot]

    def undo_button_pressed(self):
        self._last_command.undo()

class NoCommand(Command):
    def execute(self): pass
    def undo(self): pass

# Usage
remote = RemoteControl()

living_room_light = Light("Living Room")
stereo = Stereo("Living Room")

remote.set_command(0, LightOnCommand(living_room_light), LightOffCommand(living_room_light))
remote.set_command(1, StereoOnWithCDCommand(stereo), NoCommand())

remote.on_button_pressed(0)   # Living Room light is ON
remote.off_button_pressed(0)  # Living Room light is OFF
remote.undo_button_pressed()  # Living Room light is ON

remote.on_button_pressed(1)   # Stereo on with CD at volume 11
```

### Java Implementation

```java
interface Command {
    void execute();
    void undo();
}

class LightOnCommand implements Command {
    private Light light;

    public LightOnCommand(Light light) {
        this.light = light;
    }

    public void execute() { light.on(); }
    public void undo() { light.off(); }
}

class RemoteControl {
    private Command[] onCommands;
    private Command lastCommand;

    public void setCommand(int slot, Command onCmd) {
        onCommands[slot] = onCmd;
    }

    public void pressButton(int slot) {
        onCommands[slot].execute();
        lastCommand = onCommands[slot];
    }

    public void pressUndo() {
        lastCommand.undo();
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **GUI** | Menu items, buttons, keyboard shortcuts |
| **Text Editors** | Undo/redo functionality |
| **Transactions** | Database transactions, two-phase commit |
| **Task Queues** | Job queues, scheduled tasks |
| **Gaming** | Player actions, replay systems |
| **Macros** | Recording and replaying sequences |

## Consequences

| Pros | Cons |
|------|------|
| Decouples invoker from receiver | Can result in many command classes |
| Easy to add new commands | Increased complexity |
| Supports undo/redo | |
| Supports logging and queuing | |
| Supports composite commands | |

## Related Patterns

- **Composite**: Macro commands
- **Memento**: Keep state for undo
- **Prototype**: Clone commands
