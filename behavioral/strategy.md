# Strategy

## Intent

Define a family of algorithms, encapsulate each one, and make them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

**Also Known As:** Policy

## Problem It Solves

When your system needs to:
- Use different variants of an algorithm
- Avoid conditional statements for selecting algorithm
- Configure classes with different behaviors
- Switch algorithms at runtime

## Structure

```mermaid
classDiagram
    class Context {
        -strategy: Strategy
        +setStrategy(strategy)
        +executeStrategy()
    }

    class Strategy {
        <<interface>>
        +execute(data)
    }

    class ConcreteStrategyA {
        +execute(data)
    }

    class ConcreteStrategyB {
        +execute(data)
    }

    class ConcreteStrategyC {
        +execute(data)
    }

    Context o--> Strategy
    Strategy <|.. ConcreteStrategyA
    Strategy <|.. ConcreteStrategyB
    Strategy <|.. ConcreteStrategyC
```

## Participants

| Participant | Role |
|-------------|------|
| **Strategy** | Declares interface common to all algorithms |
| **ConcreteStrategy** | Implements algorithm using Strategy interface |
| **Context** | Configured with Strategy; maintains reference to it |

## When to Use

- Many related classes differ only in behavior
- You need different variants of an algorithm
- Algorithm uses data clients shouldn't know about
- Class defines many behaviors via conditionals

## Example: Payment Processing

```mermaid
classDiagram
    class PaymentContext {
        -strategy: PaymentStrategy
        +setStrategy(strategy)
        +pay(amount)
    }

    class PaymentStrategy {
        <<interface>>
        +pay(amount) bool
    }

    class CreditCardPayment {
        -cardNumber: String
        +pay(amount) bool
    }

    class PayPalPayment {
        -email: String
        +pay(amount) bool
    }

    class CryptoPayment {
        -walletAddress: String
        +pay(amount) bool
    }

    PaymentContext o--> PaymentStrategy
    PaymentStrategy <|.. CreditCardPayment
    PaymentStrategy <|.. PayPalPayment
    PaymentStrategy <|.. CryptoPayment
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass

# Strategy interface
class PaymentStrategy(ABC):
    @abstractmethod
    def pay(self, amount: float) -> bool:
        pass

    @abstractmethod
    def get_name(self) -> str:
        pass

# Concrete Strategies
class CreditCardPayment(PaymentStrategy):
    def __init__(self, card_number: str, cvv: str):
        self._card_number = card_number
        self._cvv = cvv

    def pay(self, amount: float) -> bool:
        masked = f"****{self._card_number[-4:]}"
        print(f"Paying ${amount:.2f} with credit card {masked}")
        return True

    def get_name(self) -> str:
        return "Credit Card"

class PayPalPayment(PaymentStrategy):
    def __init__(self, email: str):
        self._email = email

    def pay(self, amount: float) -> bool:
        print(f"Paying ${amount:.2f} via PayPal ({self._email})")
        return True

    def get_name(self) -> str:
        return "PayPal"

class CryptoPayment(PaymentStrategy):
    def __init__(self, wallet_address: str, currency: str = "BTC"):
        self._wallet = wallet_address
        self._currency = currency

    def pay(self, amount: float) -> bool:
        print(f"Paying ${amount:.2f} in {self._currency} to {self._wallet[:8]}...")
        return True

    def get_name(self) -> str:
        return f"Crypto ({self._currency})"

# Context
class ShoppingCart:
    def __init__(self):
        self._items: list = []
        self._payment_strategy: PaymentStrategy | None = None

    def add_item(self, name: str, price: float) -> None:
        self._items.append({"name": name, "price": price})

    def get_total(self) -> float:
        return sum(item["price"] for item in self._items)

    def set_payment_strategy(self, strategy: PaymentStrategy) -> None:
        self._payment_strategy = strategy
        print(f"Payment method set to: {strategy.get_name()}")

    def checkout(self) -> bool:
        if not self._payment_strategy:
            print("Please select a payment method")
            return False

        total = self.get_total()
        print(f"\nTotal: ${total:.2f}")
        return self._payment_strategy.pay(total)

# Usage
cart = ShoppingCart()
cart.add_item("Laptop", 999.99)
cart.add_item("Mouse", 49.99)

# Pay with credit card
cart.set_payment_strategy(CreditCardPayment("1234567890123456", "123"))
cart.checkout()

# Change strategy to PayPal
cart.set_payment_strategy(PayPalPayment("user@example.com"))
cart.checkout()

# Change strategy to Crypto
cart.set_payment_strategy(CryptoPayment("0x742d35Cc6634C0532925a3b844Bc9e7595f"))
cart.checkout()
```

## Example: Sorting Strategies

```python
from abc import ABC, abstractmethod
from typing import List, TypeVar, Callable

T = TypeVar('T')

class SortStrategy(ABC):
    @abstractmethod
    def sort(self, data: List[T]) -> List[T]:
        pass

class BubbleSort(SortStrategy):
    def sort(self, data: List[T]) -> List[T]:
        arr = data.copy()
        n = len(arr)
        for i in range(n):
            for j in range(0, n - i - 1):
                if arr[j] > arr[j + 1]:
                    arr[j], arr[j + 1] = arr[j + 1], arr[j]
        print("Used Bubble Sort")
        return arr

class QuickSort(SortStrategy):
    def sort(self, data: List[T]) -> List[T]:
        if len(data) <= 1:
            return data
        pivot = data[len(data) // 2]
        left = [x for x in data if x < pivot]
        middle = [x for x in data if x == pivot]
        right = [x for x in data if x > pivot]
        print("Used Quick Sort")
        return self.sort(left) + middle + self.sort(right)

class MergeSort(SortStrategy):
    def sort(self, data: List[T]) -> List[T]:
        if len(data) <= 1:
            return data
        mid = len(data) // 2
        left = self.sort(data[:mid])
        right = self.sort(data[mid:])
        print("Used Merge Sort")
        return self._merge(left, right)

    def _merge(self, left: List[T], right: List[T]) -> List[T]:
        result = []
        i = j = 0
        while i < len(left) and j < len(right):
            if left[i] < right[j]:
                result.append(left[i])
                i += 1
            else:
                result.append(right[j])
                j += 1
        result.extend(left[i:])
        result.extend(right[j:])
        return result

class Sorter:
    def __init__(self, strategy: SortStrategy = None):
        self._strategy = strategy or QuickSort()

    def set_strategy(self, strategy: SortStrategy) -> None:
        self._strategy = strategy

    def sort(self, data: List[T]) -> List[T]:
        return self._strategy.sort(data)

# Usage
data = [64, 34, 25, 12, 22, 11, 90]
sorter = Sorter()

sorter.set_strategy(BubbleSort())
print(sorter.sort(data))

sorter.set_strategy(QuickSort())
print(sorter.sort(data))
```

## Python Functional Approach

```python
from typing import Callable, List

# Strategies as functions
def credit_card_payment(amount: float) -> bool:
    print(f"Paying ${amount:.2f} with credit card")
    return True

def paypal_payment(amount: float) -> bool:
    print(f"Paying ${amount:.2f} with PayPal")
    return True

def crypto_payment(amount: float) -> bool:
    print(f"Paying ${amount:.2f} with crypto")
    return True

# Context
class ShoppingCart:
    def __init__(self):
        self._total = 0.0
        self._payment_fn: Callable[[float], bool] = None

    def set_payment(self, payment_fn: Callable[[float], bool]) -> None:
        self._payment_fn = payment_fn

    def checkout(self, amount: float) -> bool:
        return self._payment_fn(amount)

# Usage
cart = ShoppingCart()
cart.set_payment(credit_card_payment)
cart.checkout(99.99)

cart.set_payment(paypal_payment)
cart.checkout(49.99)
```

### Java Implementation

```java
interface PaymentStrategy {
    boolean pay(double amount);
}

class CreditCardPayment implements PaymentStrategy {
    private String cardNumber;

    public CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    public boolean pay(double amount) {
        System.out.printf("Paying $%.2f with card%n", amount);
        return true;
    }
}

class ShoppingCart {
    private PaymentStrategy strategy;

    public void setStrategy(PaymentStrategy strategy) {
        this.strategy = strategy;
    }

    public boolean checkout(double amount) {
        return strategy.pay(amount);
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Payments** | Different payment processors |
| **Compression** | ZIP, GZIP, RAR algorithms |
| **Routing** | Different pathfinding algorithms |
| **Validation** | Different validation rules |
| **Rendering** | Different output formats |
| **Pricing** | Different discount strategies |

## Consequences

| Pros | Cons |
|------|------|
| Algorithms can be swapped at runtime | Clients must know strategies |
| Open/Closed Principle | Overkill if few algorithms |
| Avoids conditional statements | |
| Isolates algorithm implementation | |

## Strategy vs State

| Strategy | State |
|----------|-------|
| Client chooses strategy | State changes automatically |
| Strategies are independent | States know about transitions |
| One strategy at a time | Object changes states over time |

## Related Patterns

- **Flyweight**: Strategy objects often Flyweights
- **State**: Similar structure, different purpose
- **Template Method**: Uses inheritance; Strategy uses composition
