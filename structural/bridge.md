# Bridge

## Intent

Decouple an abstraction from its implementation so that the two can vary independently.

**Also Known As:** Handle/Body

## Problem It Solves

When your system needs to:
- Avoid permanent binding between abstraction and implementation
- Have both abstraction and implementation extensible via subclassing
- Prevent class explosion from combining multiple dimensions
- Change implementations at runtime
- Hide implementation details from clients

## Structure

```mermaid
classDiagram
    class Abstraction {
        -implementor: Implementor
        +operation()
    }

    class RefinedAbstraction {
        +operation()
        +refinedOperation()
    }

    class Implementor {
        <<interface>>
        +operationImpl()
    }

    class ConcreteImplementorA {
        +operationImpl()
    }

    class ConcreteImplementorB {
        +operationImpl()
    }

    Abstraction <|-- RefinedAbstraction
    Abstraction o--> Implementor
    Implementor <|.. ConcreteImplementorA
    Implementor <|.. ConcreteImplementorB
```

## Participants

| Participant | Role |
|-------------|------|
| **Abstraction** | Defines abstraction interface; maintains reference to Implementor |
| **RefinedAbstraction** | Extends interface defined by Abstraction |
| **Implementor** | Defines interface for implementation classes |
| **ConcreteImplementor** | Implements Implementor interface |

## When to Use

- You want to avoid permanent binding between abstraction and implementation
- Both abstraction and implementation should be extensible
- Implementation changes should not impact clients
- You have a "nested generalization" (multiple dimensions of variation)

## The Class Explosion Problem

Without Bridge, combining N abstractions with M implementations requires N×M classes:

```
Window Types × Platforms = Classes
─────────────────────────────────
  3 types    ×  3 platforms = 9 classes!

IconWindow     → XIconWindow, WinIconWindow, MacIconWindow
DialogWindow   → XDialogWindow, WinDialogWindow, MacDialogWindow
ToolWindow     → XToolWindow, WinToolWindow, MacToolWindow
```

With Bridge: 3 + 3 = 6 classes (grows linearly, not multiplicatively)

## Example: Remote Control & Devices

```mermaid
classDiagram
    class RemoteControl {
        #device: Device
        +togglePower()
        +volumeUp()
        +volumeDown()
    }

    class AdvancedRemote {
        +mute()
    }

    class Device {
        <<interface>>
        +isEnabled() bool
        +enable()
        +disable()
        +getVolume() int
        +setVolume(volume)
    }

    class TV {
        -on: bool
        -volume: int
        +isEnabled() bool
        +enable()
        +disable()
        +getVolume() int
        +setVolume(volume)
    }

    class Radio {
        -on: bool
        -volume: int
        +isEnabled() bool
        +enable()
        +disable()
        +getVolume() int
        +setVolume(volume)
    }

    RemoteControl <|-- AdvancedRemote
    RemoteControl o--> Device
    Device <|.. TV
    Device <|.. Radio
```

### Python Implementation

```python
from abc import ABC, abstractmethod

# Implementor interface
class Device(ABC):
    @abstractmethod
    def is_enabled(self) -> bool:
        pass

    @abstractmethod
    def enable(self) -> None:
        pass

    @abstractmethod
    def disable(self) -> None:
        pass

    @abstractmethod
    def get_volume(self) -> int:
        pass

    @abstractmethod
    def set_volume(self, volume: int) -> None:
        pass

# Concrete Implementors
class TV(Device):
    def __init__(self):
        self._on = False
        self._volume = 30

    def is_enabled(self) -> bool:
        return self._on

    def enable(self) -> None:
        self._on = True
        print("TV: Turning on")

    def disable(self) -> None:
        self._on = False
        print("TV: Turning off")

    def get_volume(self) -> int:
        return self._volume

    def set_volume(self, volume: int) -> None:
        self._volume = max(0, min(100, volume))
        print(f"TV: Volume set to {self._volume}")

class Radio(Device):
    def __init__(self):
        self._on = False
        self._volume = 20

    def is_enabled(self) -> bool:
        return self._on

    def enable(self) -> None:
        self._on = True
        print("Radio: Turning on")

    def disable(self) -> None:
        self._on = False
        print("Radio: Turning off")

    def get_volume(self) -> int:
        return self._volume

    def set_volume(self, volume: int) -> None:
        self._volume = max(0, min(100, volume))
        print(f"Radio: Volume set to {self._volume}")

# Abstraction
class RemoteControl:
    def __init__(self, device: Device):
        self._device = device

    def toggle_power(self) -> None:
        if self._device.is_enabled():
            self._device.disable()
        else:
            self._device.enable()

    def volume_up(self) -> None:
        self._device.set_volume(self._device.get_volume() + 10)

    def volume_down(self) -> None:
        self._device.set_volume(self._device.get_volume() - 10)

# Refined Abstraction
class AdvancedRemote(RemoteControl):
    def mute(self) -> None:
        self._device.set_volume(0)
        print("Remote: Muted")

# Usage
tv = TV()
radio = Radio()

# Basic remote with TV
basic_remote = RemoteControl(tv)
basic_remote.toggle_power()  # TV: Turning on
basic_remote.volume_up()     # TV: Volume set to 40

# Advanced remote with Radio
advanced_remote = AdvancedRemote(radio)
advanced_remote.toggle_power()  # Radio: Turning on
advanced_remote.mute()          # Radio: Volume set to 0, Remote: Muted

# Switch devices at runtime
basic_remote._device = radio
basic_remote.toggle_power()  # Radio: Turning off
```

### Java Implementation

```java
// Implementor
interface Device {
    boolean isEnabled();
    void enable();
    void disable();
    int getVolume();
    void setVolume(int volume);
}

// Concrete Implementors
class TV implements Device {
    private boolean on = false;
    private int volume = 30;

    public boolean isEnabled() { return on; }
    public void enable() { on = true; System.out.println("TV: On"); }
    public void disable() { on = false; System.out.println("TV: Off"); }
    public int getVolume() { return volume; }
    public void setVolume(int v) {
        volume = Math.max(0, Math.min(100, v));
        System.out.println("TV: Volume " + volume);
    }
}

class Radio implements Device {
    private boolean on = false;
    private int volume = 20;

    public boolean isEnabled() { return on; }
    public void enable() { on = true; System.out.println("Radio: On"); }
    public void disable() { on = false; System.out.println("Radio: Off"); }
    public int getVolume() { return volume; }
    public void setVolume(int v) {
        volume = Math.max(0, Math.min(100, v));
        System.out.println("Radio: Volume " + volume);
    }
}

// Abstraction
class RemoteControl {
    protected Device device;

    public RemoteControl(Device device) {
        this.device = device;
    }

    public void togglePower() {
        if (device.isEnabled()) {
            device.disable();
        } else {
            device.enable();
        }
    }

    public void volumeUp() {
        device.setVolume(device.getVolume() + 10);
    }

    public void volumeDown() {
        device.setVolume(device.getVolume() - 10);
    }
}

// Refined Abstraction
class AdvancedRemote extends RemoteControl {
    public AdvancedRemote(Device device) {
        super(device);
    }

    public void mute() {
        device.setVolume(0);
        System.out.println("Remote: Muted");
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **GUI Frameworks** | Window abstraction + OS-specific rendering |
| **Database Drivers** | Query builder + database-specific SQL |
| **Graphics** | Shape abstraction + rendering engine (OpenGL, DirectX) |
| **Messaging** | Message abstraction + transport (HTTP, AMQP, WebSocket) |
| **Persistence** | Repository + storage (SQL, NoSQL, File) |

## Bridge vs Adapter

| Bridge | Adapter |
|--------|---------|
| Designed up-front | Applied to existing code |
| Prevents class explosion | Makes incompatible interfaces work together |
| Abstraction and implementation vary | Fixed interface conversion |
| Composition by design | Wrapper pattern |

## Consequences

| Pros | Cons |
|------|------|
| Decouples interface from implementation | Increased complexity |
| Improves extensibility | Additional indirection |
| Hides implementation from clients | |
| Implementation can be selected/switched at runtime | |

## Related Patterns

- **Abstract Factory**: Can create and configure Bridges
- **Adapter**: Works with existing incompatible classes; Bridge is designed up-front
- **Strategy**: Similar composition, but Strategy is about algorithms
