# Facade

## Intent

Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.

## Problem It Solves

When your system needs to:
- Simplify access to a complex subsystem
- Decouple clients from subsystem components
- Layer your subsystem with entry points
- Reduce dependencies on complex APIs

## Structure

```mermaid
classDiagram
    class Facade {
        +operationA()
        +operationB()
    }

    class SubsystemClass1 {
        +method1()
    }

    class SubsystemClass2 {
        +method2()
    }

    class SubsystemClass3 {
        +method3()
    }

    class Client

    Facade --> SubsystemClass1
    Facade --> SubsystemClass2
    Facade --> SubsystemClass3
    Client --> Facade
```

## Participants

| Participant | Role |
|-------------|------|
| **Facade** | Knows which subsystem classes handle requests; delegates to appropriate objects |
| **Subsystem Classes** | Implement subsystem functionality; handle work assigned by Facade |
| **Client** | Uses Facade instead of calling subsystem objects directly |

## When to Use

- Provide a simple interface to a complex subsystem
- Many dependencies exist between clients and implementation classes
- You want to layer your subsystems

## Example: Home Theater System

```mermaid
classDiagram
    class HomeTheaterFacade {
        -projector: Projector
        -screen: Screen
        -lights: Lights
        -amp: Amplifier
        -dvd: DVDPlayer
        +watchMovie(movie)
        +endMovie()
    }

    class Projector {
        +on()
        +off()
        +setInput(input)
    }

    class Screen {
        +down()
        +up()
    }

    class Lights {
        +dim(level)
        +on()
    }

    class Amplifier {
        +on()
        +off()
        +setVolume(level)
        +setInput(input)
    }

    class DVDPlayer {
        +on()
        +off()
        +play(movie)
        +stop()
    }

    HomeTheaterFacade --> Projector
    HomeTheaterFacade --> Screen
    HomeTheaterFacade --> Lights
    HomeTheaterFacade --> Amplifier
    HomeTheaterFacade --> DVDPlayer
```

### Python Implementation

```python
# Complex subsystem classes
class Projector:
    def on(self):
        print("Projector: Turning on")

    def off(self):
        print("Projector: Turning off")

    def set_input(self, input_source: str):
        print(f"Projector: Setting input to {input_source}")

class Screen:
    def down(self):
        print("Screen: Lowering")

    def up(self):
        print("Screen: Raising")

class Lights:
    def dim(self, level: int):
        print(f"Lights: Dimming to {level}%")

    def on(self):
        print("Lights: Turning on")

class Amplifier:
    def on(self):
        print("Amplifier: Turning on")

    def off(self):
        print("Amplifier: Turning off")

    def set_volume(self, level: int):
        print(f"Amplifier: Setting volume to {level}")

    def set_input(self, input_source: str):
        print(f"Amplifier: Setting input to {input_source}")

class DVDPlayer:
    def on(self):
        print("DVD Player: Turning on")

    def off(self):
        print("DVD Player: Turning off")

    def play(self, movie: str):
        print(f"DVD Player: Playing '{movie}'")

    def stop(self):
        print("DVD Player: Stopping")

# Facade
class HomeTheaterFacade:
    def __init__(self):
        self._projector = Projector()
        self._screen = Screen()
        self._lights = Lights()
        self._amp = Amplifier()
        self._dvd = DVDPlayer()

    def watch_movie(self, movie: str):
        print("\n🎬 Getting ready to watch a movie...\n")
        self._lights.dim(10)
        self._screen.down()
        self._projector.on()
        self._projector.set_input("DVD")
        self._amp.on()
        self._amp.set_input("DVD")
        self._amp.set_volume(25)
        self._dvd.on()
        self._dvd.play(movie)
        print(f"\n🍿 Enjoy '{movie}'!\n")

    def end_movie(self):
        print("\n🎬 Shutting down movie theater...\n")
        self._dvd.stop()
        self._dvd.off()
        self._amp.off()
        self._projector.off()
        self._screen.up()
        self._lights.on()
        print("\n✨ Good night!\n")

# Usage - Simple interface for complex operations
theater = HomeTheaterFacade()
theater.watch_movie("The Matrix")
theater.end_movie()
```

### Java Implementation

```java
// Subsystem classes
class Projector {
    public void on() { System.out.println("Projector: On"); }
    public void off() { System.out.println("Projector: Off"); }
    public void setInput(String input) {
        System.out.println("Projector: Input set to " + input);
    }
}

class Screen {
    public void down() { System.out.println("Screen: Lowering"); }
    public void up() { System.out.println("Screen: Raising"); }
}

class Lights {
    public void dim(int level) { System.out.println("Lights: Dim to " + level + "%"); }
    public void on() { System.out.println("Lights: On"); }
}

class Amplifier {
    public void on() { System.out.println("Amplifier: On"); }
    public void off() { System.out.println("Amplifier: Off"); }
    public void setVolume(int level) { System.out.println("Amplifier: Volume " + level); }
}

class DVDPlayer {
    public void on() { System.out.println("DVD: On"); }
    public void off() { System.out.println("DVD: Off"); }
    public void play(String movie) { System.out.println("DVD: Playing " + movie); }
}

// Facade
class HomeTheaterFacade {
    private Projector projector;
    private Screen screen;
    private Lights lights;
    private Amplifier amp;
    private DVDPlayer dvd;

    public HomeTheaterFacade() {
        this.projector = new Projector();
        this.screen = new Screen();
        this.lights = new Lights();
        this.amp = new Amplifier();
        this.dvd = new DVDPlayer();
    }

    public void watchMovie(String movie) {
        System.out.println("Getting ready to watch " + movie);
        lights.dim(10);
        screen.down();
        projector.on();
        projector.setInput("DVD");
        amp.on();
        amp.setVolume(25);
        dvd.on();
        dvd.play(movie);
    }

    public void endMovie() {
        System.out.println("Shutting down...");
        dvd.off();
        amp.off();
        projector.off();
        screen.up();
        lights.on();
    }
}
```

## Example: Computer Startup

```python
class CPU:
    def freeze(self): print("CPU: Freezing")
    def jump(self, addr): print(f"CPU: Jumping to {addr}")
    def execute(self): print("CPU: Executing")

class Memory:
    def load(self, addr, data): print(f"Memory: Loading {data} at {addr}")

class HardDrive:
    def read(self, sector, size):
        print(f"HardDrive: Reading {size} bytes from sector {sector}")
        return "boot_data"

class ComputerFacade:
    def __init__(self):
        self._cpu = CPU()
        self._memory = Memory()
        self._hd = HardDrive()

    def start(self):
        print("Starting computer...")
        self._cpu.freeze()
        boot_data = self._hd.read(0, 1024)
        self._memory.load(0, boot_data)
        self._cpu.jump(0)
        self._cpu.execute()
        print("Computer started!")

# One simple call instead of managing all subsystems
computer = ComputerFacade()
computer.start()
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Libraries** | jQuery simplifying DOM manipulation |
| **Frameworks** | ORM hiding SQL complexity |
| **APIs** | REST API wrapping internal services |
| **SDKs** | AWS SDK abstracting API calls |
| **Compilers** | Single compile() method hiding phases |
| **Build Systems** | Make/Gradle hiding build steps |

## Consequences

| Pros | Cons |
|------|------|
| Simplifies interface for clients | Can become a "god object" |
| Decouples clients from subsystem | Adds another layer |
| Doesn't prevent direct access when needed | May hide needed functionality |
| Entry point for subsystem layering | |

## Facade vs Other Patterns

| Pattern | Purpose |
|---------|---------|
| **Facade** | Simplifies interface to subsystem |
| **Adapter** | Converts interface to another |
| **Decorator** | Adds responsibilities |
| **Proxy** | Controls access |
| **Mediator** | Coordinates object interactions |

## Related Patterns

- **Abstract Factory**: Can be used with Facade to provide interface for creating subsystem objects
- **Mediator**: Similar to Facade but mediates between peers, not simplifying to clients
- **Singleton**: Facade is often a Singleton
