# Interpreter

## Intent

Given a language, define a representation for its grammar along with an interpreter that uses the representation to interpret sentences in the language.

## Problem It Solves

When your system needs to:
- Interpret expressions in a simple language
- Represent grammar rules as classes
- Evaluate domain-specific languages (DSLs)
- Parse and execute structured data formats

## Structure

```mermaid
classDiagram
    class AbstractExpression {
        <<interface>>
        +interpret(context) result
    }

    class TerminalExpression {
        +interpret(context) result
    }

    class NonterminalExpression {
        -expressions: List~AbstractExpression~
        +interpret(context) result
    }

    class Context {
        +input
        +output
    }

    class Client

    AbstractExpression <|.. TerminalExpression
    AbstractExpression <|.. NonterminalExpression
    NonterminalExpression o--> AbstractExpression
    Client --> AbstractExpression
    Client --> Context
```

## Participants

| Participant | Role |
|-------------|------|
| **AbstractExpression** | Declares interpret operation |
| **TerminalExpression** | Implements interpret for terminal symbols |
| **NonterminalExpression** | Represents grammar rules; contains other expressions |
| **Context** | Contains information global to the interpreter |
| **Client** | Builds/receives abstract syntax tree; invokes interpret |

## When to Use

- Grammar is simple
- Efficiency is not a critical concern
- You want to easily change/extend the grammar

## Example: Boolean Expression Evaluator

```mermaid
classDiagram
    class Expression {
        <<interface>>
        +interpret(context) bool
    }

    class Variable {
        -name: String
        +interpret(context) bool
    }

    class Constant {
        -value: bool
        +interpret(context) bool
    }

    class And {
        -left: Expression
        -right: Expression
        +interpret(context) bool
    }

    class Or {
        -left: Expression
        -right: Expression
        +interpret(context) bool
    }

    class Not {
        -expression: Expression
        +interpret(context) bool
    }

    Expression <|.. Variable
    Expression <|.. Constant
    Expression <|.. And
    Expression <|.. Or
    Expression <|.. Not
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from typing import Dict

# Context
class Context:
    def __init__(self):
        self._variables: Dict[str, bool] = {}

    def set_variable(self, name: str, value: bool) -> None:
        self._variables[name] = value

    def get_variable(self, name: str) -> bool:
        return self._variables.get(name, False)

# Abstract Expression
class Expression(ABC):
    @abstractmethod
    def interpret(self, context: Context) -> bool:
        pass

# Terminal Expressions
class Variable(Expression):
    def __init__(self, name: str):
        self._name = name

    def interpret(self, context: Context) -> bool:
        return context.get_variable(self._name)

    def __repr__(self):
        return self._name

class Constant(Expression):
    def __init__(self, value: bool):
        self._value = value

    def interpret(self, context: Context) -> bool:
        return self._value

    def __repr__(self):
        return str(self._value)

# Nonterminal Expressions
class And(Expression):
    def __init__(self, left: Expression, right: Expression):
        self._left = left
        self._right = right

    def interpret(self, context: Context) -> bool:
        return self._left.interpret(context) and self._right.interpret(context)

    def __repr__(self):
        return f"({self._left} AND {self._right})"

class Or(Expression):
    def __init__(self, left: Expression, right: Expression):
        self._left = left
        self._right = right

    def interpret(self, context: Context) -> bool:
        return self._left.interpret(context) or self._right.interpret(context)

    def __repr__(self):
        return f"({self._left} OR {self._right})"

class Not(Expression):
    def __init__(self, expression: Expression):
        self._expression = expression

    def interpret(self, context: Context) -> bool:
        return not self._expression.interpret(context)

    def __repr__(self):
        return f"(NOT {self._expression})"

# Usage
# Expression: (x AND y) OR (NOT z)
x = Variable("x")
y = Variable("y")
z = Variable("z")

expression = Or(And(x, y), Not(z))
print(f"Expression: {expression}")

# Evaluate with different contexts
context = Context()
context.set_variable("x", True)
context.set_variable("y", False)
context.set_variable("z", True)

print(f"x=True, y=False, z=True => {expression.interpret(context)}")

context.set_variable("z", False)
print(f"x=True, y=False, z=False => {expression.interpret(context)}")
```

## Example: Simple Math Expression

```python
from abc import ABC, abstractmethod

class MathExpression(ABC):
    @abstractmethod
    def interpret(self) -> float:
        pass

class Number(MathExpression):
    def __init__(self, value: float):
        self._value = value

    def interpret(self) -> float:
        return self._value

class Add(MathExpression):
    def __init__(self, left: MathExpression, right: MathExpression):
        self._left = left
        self._right = right

    def interpret(self) -> float:
        return self._left.interpret() + self._right.interpret()

class Subtract(MathExpression):
    def __init__(self, left: MathExpression, right: MathExpression):
        self._left = left
        self._right = right

    def interpret(self) -> float:
        return self._left.interpret() - self._right.interpret()

class Multiply(MathExpression):
    def __init__(self, left: MathExpression, right: MathExpression):
        self._left = left
        self._right = right

    def interpret(self) -> float:
        return self._left.interpret() * self._right.interpret()

# Parser (simplified)
def parse(expression: str) -> MathExpression:
    """Simple parser for expressions like '5 + 3 * 2'"""
    tokens = expression.split()
    # This is a simplified parser - real one would handle precedence
    result = Number(float(tokens[0]))

    i = 1
    while i < len(tokens):
        op = tokens[i]
        num = Number(float(tokens[i + 1]))
        if op == '+':
            result = Add(result, num)
        elif op == '-':
            result = Subtract(result, num)
        elif op == '*':
            result = Multiply(result, num)
        i += 2

    return result

# Usage
expr = parse("5 + 3 * 2")
print(f"Result: {expr.interpret()}")  # Note: no precedence, left-to-right
```

## Example: SQL-like Query DSL

```python
from dataclasses import dataclass
from typing import List, Dict, Any, Callable

@dataclass
class Row:
    data: Dict[str, Any]

class QueryExpression(ABC):
    @abstractmethod
    def evaluate(self, rows: List[Row]) -> List[Row]:
        pass

class Select(QueryExpression):
    def __init__(self, columns: List[str], source: QueryExpression):
        self._columns = columns
        self._source = source

    def evaluate(self, rows: List[Row]) -> List[Row]:
        source_rows = self._source.evaluate(rows)
        return [Row({col: r.data[col] for col in self._columns}) for r in source_rows]

class Where(QueryExpression):
    def __init__(self, condition: Callable[[Row], bool], source: QueryExpression):
        self._condition = condition
        self._source = source

    def evaluate(self, rows: List[Row]) -> List[Row]:
        source_rows = self._source.evaluate(rows)
        return [r for r in source_rows if self._condition(r)]

class From(QueryExpression):
    def evaluate(self, rows: List[Row]) -> List[Row]:
        return rows

# Usage
data = [
    Row({"name": "Alice", "age": 30, "city": "NYC"}),
    Row({"name": "Bob", "age": 25, "city": "LA"}),
    Row({"name": "Carol", "age": 35, "city": "NYC"}),
]

# SELECT name, age FROM data WHERE city = 'NYC'
query = Select(
    ["name", "age"],
    Where(
        lambda r: r.data["city"] == "NYC",
        From()
    )
)

result = query.evaluate(data)
for row in result:
    print(row.data)
```

### Java Implementation

```java
interface Expression {
    boolean interpret(Context context);
}

class Variable implements Expression {
    private String name;

    public Variable(String name) { this.name = name; }

    public boolean interpret(Context context) {
        return context.getVariable(name);
    }
}

class And implements Expression {
    private Expression left, right;

    public And(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }

    public boolean interpret(Context context) {
        return left.interpret(context) && right.interpret(context);
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Regular Expressions** | Pattern matching |
| **SQL** | Query parsing and execution |
| **Configuration** | Config file parsing |
| **Compilers** | Expression evaluation |
| **Rule Engines** | Business rule evaluation |
| **Mathematical Notation** | Formula evaluation |

## Consequences

| Pros | Cons |
|------|------|
| Easy to change and extend grammar | Complex grammars are hard to maintain |
| Adding new expressions is easy | Inefficient for complex grammars |
| Grammar rules become explicit | |

## Related Patterns

- **Composite**: Abstract syntax tree is a Composite
- **Flyweight**: Share terminal symbols
- **Iterator**: Traverse the tree structure
- **Visitor**: Put interpret behavior in visitor
