# Adapter

## Intent

Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces.

**Also Known As:** Wrapper

## Problem It Solves

When your system needs to:
- Use an existing class with an incompatible interface
- Create a reusable class that cooperates with unrelated classes
- Use several existing subclasses without adapting each one
- Integrate third-party or legacy code

## Structure

### Object Adapter (Composition)

```mermaid
classDiagram
    class Target {
        <<interface>>
        +request()
    }

    class Adapter {
        -adaptee: Adaptee
        +request()
    }

    class Adaptee {
        +specificRequest()
    }

    class Client

    Target <|.. Adapter
    Adapter o--> Adaptee
    Client --> Target
```

### Class Adapter (Multiple Inheritance)

```mermaid
classDiagram
    class Target {
        <<interface>>
        +request()
    }

    class Adapter {
        +request()
    }

    class Adaptee {
        +specificRequest()
    }

    Target <|.. Adapter
    Adaptee <|-- Adapter
```

## Participants

| Participant | Role |
|-------------|------|
| **Target** | Defines the interface that Client uses |
| **Client** | Collaborates with objects conforming to Target |
| **Adaptee** | Existing interface that needs adapting |
| **Adapter** | Adapts Adaptee interface to Target interface |

## When to Use

- You want to use an existing class with an incompatible interface
- You need to create reusable classes that work with unforeseen classes
- You need to use several existing subclasses but can't adapt each individually

## Example: Payment Gateway Integration

```mermaid
classDiagram
    class PaymentProcessor {
        <<interface>>
        +processPayment(amount, currency) bool
        +refund(transactionId) bool
    }

    class StripeAdapter {
        -stripeClient: StripeAPI
        +processPayment(amount, currency) bool
        +refund(transactionId) bool
    }

    class PayPalAdapter {
        -paypalClient: PayPalAPI
        +processPayment(amount, currency) bool
        +refund(transactionId) bool
    }

    class StripeAPI {
        +createCharge(cents, cur) StripeCharge
        +refundCharge(chargeId) StripeRefund
    }

    class PayPalAPI {
        +executePayment(dollars, currencyCode) PayPalResult
        +createRefund(paymentId) PayPalRefund
    }

    PaymentProcessor <|.. StripeAdapter
    PaymentProcessor <|.. PayPalAdapter
    StripeAdapter o--> StripeAPI
    PayPalAdapter o--> PayPalAPI
```

### Python Implementation

```python
from abc import ABC, abstractmethod

# Target interface (what our system expects)
class PaymentProcessor(ABC):
    @abstractmethod
    def process_payment(self, amount: float, currency: str) -> bool:
        pass

    @abstractmethod
    def refund(self, transaction_id: str) -> bool:
        pass

# Adaptee 1: Stripe's API (third-party, can't modify)
class StripeAPI:
    def create_charge(self, amount_cents: int, currency: str) -> dict:
        print(f"Stripe: Charging {amount_cents} cents in {currency}")
        return {"id": "ch_stripe_123", "status": "succeeded"}

    def refund_charge(self, charge_id: str) -> dict:
        print(f"Stripe: Refunding charge {charge_id}")
        return {"id": "re_stripe_456", "status": "succeeded"}

# Adaptee 2: PayPal's API (third-party, can't modify)
class PayPalAPI:
    def execute_payment(self, amount_dollars: float, currency_code: str) -> dict:
        print(f"PayPal: Executing ${amount_dollars} {currency_code} payment")
        return {"payment_id": "PAY-paypal-789", "state": "approved"}

    def create_refund(self, payment_id: str) -> dict:
        print(f"PayPal: Creating refund for {payment_id}")
        return {"refund_id": "REF-paypal-012", "state": "completed"}

# Adapter 1: Adapts Stripe to PaymentProcessor
class StripeAdapter(PaymentProcessor):
    def __init__(self):
        self._stripe = StripeAPI()
        self._transaction_map = {}

    def process_payment(self, amount: float, currency: str) -> bool:
        # Convert dollars to cents (Stripe uses cents)
        amount_cents = int(amount * 100)
        result = self._stripe.create_charge(amount_cents, currency)

        if result["status"] == "succeeded":
            self._transaction_map[result["id"]] = result["id"]
            return True
        return False

    def refund(self, transaction_id: str) -> bool:
        result = self._stripe.refund_charge(transaction_id)
        return result["status"] == "succeeded"

# Adapter 2: Adapts PayPal to PaymentProcessor
class PayPalAdapter(PaymentProcessor):
    def __init__(self):
        self._paypal = PayPalAPI()

    def process_payment(self, amount: float, currency: str) -> bool:
        result = self._paypal.execute_payment(amount, currency)
        return result["state"] == "approved"

    def refund(self, transaction_id: str) -> bool:
        result = self._paypal.create_refund(transaction_id)
        return result["state"] == "completed"

# Client code - works with any PaymentProcessor
class CheckoutService:
    def __init__(self, payment_processor: PaymentProcessor):
        self._processor = payment_processor

    def checkout(self, amount: float, currency: str = "USD") -> bool:
        print(f"Processing ${amount} {currency} payment...")
        return self._processor.process_payment(amount, currency)

# Usage
stripe_checkout = CheckoutService(StripeAdapter())
stripe_checkout.checkout(99.99)  # Stripe: Charging 9999 cents in USD

paypal_checkout = CheckoutService(PayPalAdapter())
paypal_checkout.checkout(99.99)  # PayPal: Executing $99.99 USD payment
```

### Java Implementation

```java
// Target interface
interface PaymentProcessor {
    boolean processPayment(double amount, String currency);
    boolean refund(String transactionId);
}

// Adaptee: Stripe API
class StripeAPI {
    public Map<String, Object> createCharge(int amountCents, String currency) {
        System.out.printf("Stripe: Charging %d cents in %s%n", amountCents, currency);
        return Map.of("id", "ch_stripe_123", "status", "succeeded");
    }

    public Map<String, Object> refundCharge(String chargeId) {
        System.out.printf("Stripe: Refunding charge %s%n", chargeId);
        return Map.of("status", "succeeded");
    }
}

// Adapter
class StripeAdapter implements PaymentProcessor {
    private final StripeAPI stripe = new StripeAPI();

    @Override
    public boolean processPayment(double amount, String currency) {
        int amountCents = (int) (amount * 100);
        var result = stripe.createCharge(amountCents, currency);
        return "succeeded".equals(result.get("status"));
    }

    @Override
    public boolean refund(String transactionId) {
        var result = stripe.refundCharge(transactionId);
        return "succeeded".equals(result.get("status"));
    }
}

// Client
class CheckoutService {
    private final PaymentProcessor processor;

    public CheckoutService(PaymentProcessor processor) {
        this.processor = processor;
    }

    public boolean checkout(double amount) {
        return processor.processPayment(amount, "USD");
    }
}
```

## Object vs Class Adapter

| Object Adapter | Class Adapter |
|----------------|---------------|
| Uses composition | Uses multiple inheritance |
| Can adapt subclasses | Adapts one specific class |
| Can add functionality | Can override Adaptee behavior |
| More flexible | Less indirection |
| Works in all languages | Requires multiple inheritance |

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Payment Systems** | Stripe, PayPal, Square adapters |
| **Logging** | Adapting different logging libraries |
| **Database** | ORM adapting different databases |
| **File Formats** | Converting between formats |
| **Legacy Systems** | Wrapping old APIs |
| **Testing** | Mocking/stubbing dependencies |

## Consequences

| Pros | Cons |
|------|------|
| Single Responsibility (separate interface conversion) | Additional classes add complexity |
| Open/Closed (new adapters without changing client) | Object adapter: can't override Adaptee |
| Reuse existing classes | Class adapter: tied to specific classes |

## Related Patterns

- **Bridge**: Similar structure but different intent (Bridge separates abstraction from implementation)
- **Decorator**: Adds functionality without changing interface
- **Proxy**: Same interface, controls access
- **Facade**: Simplifies a complex subsystem interface
