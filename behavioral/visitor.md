# Visitor

## Intent

Represent an operation to be performed on the elements of an object structure. Visitor lets you define a new operation without changing the classes of the elements on which it operates.

## Problem It Solves

When your system needs to:
- Perform many distinct operations on an object structure
- Add new operations without modifying element classes
- Gather related operations in one class
- Work with a class hierarchy that rarely changes

## Structure

```mermaid
classDiagram
    class Visitor {
        <<interface>>
        +visitElementA(ElementA)
        +visitElementB(ElementB)
    }

    class ConcreteVisitor1 {
        +visitElementA(ElementA)
        +visitElementB(ElementB)
    }

    class ConcreteVisitor2 {
        +visitElementA(ElementA)
        +visitElementB(ElementB)
    }

    class Element {
        <<interface>>
        +accept(Visitor)
    }

    class ElementA {
        +accept(Visitor)
        +operationA()
    }

    class ElementB {
        +accept(Visitor)
        +operationB()
    }

    class ObjectStructure {
        -elements: List~Element~
    }

    Visitor <|.. ConcreteVisitor1
    Visitor <|.. ConcreteVisitor2
    Element <|.. ElementA
    Element <|.. ElementB
    ObjectStructure o--> Element
    Element --> Visitor : accept
```

## Participants

| Participant | Role |
|-------------|------|
| **Visitor** | Declares visit operation for each Element class |
| **ConcreteVisitor** | Implements each visit operation |
| **Element** | Defines accept operation taking a visitor |
| **ConcreteElement** | Implements accept to call visitor's method |
| **ObjectStructure** | Can enumerate elements; provides high-level interface |

## When to Use

- Object structure has many classes with differing interfaces
- Many distinct/unrelated operations needed
- Object structure rarely changes, but operations often do
- Operations depend on concrete element classes

## Example: Document Element Exporter

```mermaid
classDiagram
    class DocumentVisitor {
        <<interface>>
        +visitParagraph(Paragraph)
        +visitHeading(Heading)
        +visitImage(Image)
        +visitTable(Table)
    }

    class HTMLExporter {
        +visitParagraph(Paragraph)
        +visitHeading(Heading)
        +visitImage(Image)
        +visitTable(Table)
    }

    class MarkdownExporter {
        +visitParagraph(Paragraph)
        +visitHeading(Heading)
        +visitImage(Image)
        +visitTable(Table)
    }

    class DocumentElement {
        <<interface>>
        +accept(visitor)
    }

    class Paragraph {
        -text: String
        +accept(visitor)
    }

    class Heading {
        -text: String
        -level: int
        +accept(visitor)
    }

    class Image {
        -src: String
        -alt: String
        +accept(visitor)
    }

    DocumentVisitor <|.. HTMLExporter
    DocumentVisitor <|.. MarkdownExporter
    DocumentElement <|.. Paragraph
    DocumentElement <|.. Heading
    DocumentElement <|.. Image
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from typing import List

# Visitor interface
class DocumentVisitor(ABC):
    @abstractmethod
    def visit_paragraph(self, paragraph: 'Paragraph') -> str:
        pass

    @abstractmethod
    def visit_heading(self, heading: 'Heading') -> str:
        pass

    @abstractmethod
    def visit_image(self, image: 'Image') -> str:
        pass

    @abstractmethod
    def visit_table(self, table: 'Table') -> str:
        pass

# Element interface
class DocumentElement(ABC):
    @abstractmethod
    def accept(self, visitor: DocumentVisitor) -> str:
        pass

# Concrete Elements
class Paragraph(DocumentElement):
    def __init__(self, text: str):
        self.text = text

    def accept(self, visitor: DocumentVisitor) -> str:
        return visitor.visit_paragraph(self)

class Heading(DocumentElement):
    def __init__(self, text: str, level: int = 1):
        self.text = text
        self.level = level

    def accept(self, visitor: DocumentVisitor) -> str:
        return visitor.visit_heading(self)

class Image(DocumentElement):
    def __init__(self, src: str, alt: str = ""):
        self.src = src
        self.alt = alt

    def accept(self, visitor: DocumentVisitor) -> str:
        return visitor.visit_image(self)

class Table(DocumentElement):
    def __init__(self, headers: List[str], rows: List[List[str]]):
        self.headers = headers
        self.rows = rows

    def accept(self, visitor: DocumentVisitor) -> str:
        return visitor.visit_table(self)

# Concrete Visitors
class HTMLExporter(DocumentVisitor):
    def visit_paragraph(self, p: Paragraph) -> str:
        return f"<p>{p.text}</p>"

    def visit_heading(self, h: Heading) -> str:
        return f"<h{h.level}>{h.text}</h{h.level}>"

    def visit_image(self, img: Image) -> str:
        return f'<img src="{img.src}" alt="{img.alt}"/>'

    def visit_table(self, table: Table) -> str:
        header_row = "".join(f"<th>{h}</th>" for h in table.headers)
        body_rows = "".join(
            "<tr>" + "".join(f"<td>{cell}</td>" for cell in row) + "</tr>"
            for row in table.rows
        )
        return f"<table><thead><tr>{header_row}</tr></thead><tbody>{body_rows}</tbody></table>"

class MarkdownExporter(DocumentVisitor):
    def visit_paragraph(self, p: Paragraph) -> str:
        return f"{p.text}\n"

    def visit_heading(self, h: Heading) -> str:
        return f"{'#' * h.level} {h.text}\n"

    def visit_image(self, img: Image) -> str:
        return f"![{img.alt}]({img.src})"

    def visit_table(self, table: Table) -> str:
        header = "| " + " | ".join(table.headers) + " |"
        separator = "| " + " | ".join(["---"] * len(table.headers)) + " |"
        rows = "\n".join(
            "| " + " | ".join(row) + " |"
            for row in table.rows
        )
        return f"{header}\n{separator}\n{rows}"

class PlainTextExporter(DocumentVisitor):
    def visit_paragraph(self, p: Paragraph) -> str:
        return p.text + "\n"

    def visit_heading(self, h: Heading) -> str:
        return p.text.upper() + "\n" + "=" * len(h.text) + "\n"

    def visit_image(self, img: Image) -> str:
        return f"[Image: {img.alt}]"

    def visit_table(self, table: Table) -> str:
        return "\n".join(
            ", ".join(row) for row in [table.headers] + table.rows
        )

# Document (Object Structure)
class Document:
    def __init__(self):
        self._elements: List[DocumentElement] = []

    def add(self, element: DocumentElement) -> None:
        self._elements.append(element)

    def export(self, visitor: DocumentVisitor) -> str:
        return "\n".join(
            element.accept(visitor) for element in self._elements
        )

# Usage
doc = Document()
doc.add(Heading("Design Patterns", 1))
doc.add(Paragraph("Design patterns are reusable solutions."))
doc.add(Heading("Creational Patterns", 2))
doc.add(Table(
    ["Pattern", "Purpose"],
    [["Singleton", "One instance"], ["Factory", "Create objects"]]
))
doc.add(Image("diagram.png", "Class diagram"))

print("=== HTML Export ===")
print(doc.export(HTMLExporter()))

print("\n=== Markdown Export ===")
print(doc.export(MarkdownExporter()))
```

## Example: AST Visitor

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass

# AST Nodes
class ASTNode(ABC):
    @abstractmethod
    def accept(self, visitor: 'ASTVisitor'):
        pass

@dataclass
class NumberNode(ASTNode):
    value: float

    def accept(self, visitor: 'ASTVisitor'):
        return visitor.visit_number(self)

@dataclass
class BinaryOpNode(ASTNode):
    left: ASTNode
    op: str
    right: ASTNode

    def accept(self, visitor: 'ASTVisitor'):
        return visitor.visit_binary_op(self)

@dataclass
class UnaryOpNode(ASTNode):
    op: str
    operand: ASTNode

    def accept(self, visitor: 'ASTVisitor'):
        return visitor.visit_unary_op(self)

# Visitor interface
class ASTVisitor(ABC):
    @abstractmethod
    def visit_number(self, node: NumberNode):
        pass

    @abstractmethod
    def visit_binary_op(self, node: BinaryOpNode):
        pass

    @abstractmethod
    def visit_unary_op(self, node: UnaryOpNode):
        pass

# Evaluator Visitor
class Evaluator(ASTVisitor):
    def visit_number(self, node: NumberNode) -> float:
        return node.value

    def visit_binary_op(self, node: BinaryOpNode) -> float:
        left = node.left.accept(self)
        right = node.right.accept(self)
        ops = {'+': lambda a, b: a + b,
               '-': lambda a, b: a - b,
               '*': lambda a, b: a * b,
               '/': lambda a, b: a / b}
        return ops[node.op](left, right)

    def visit_unary_op(self, node: UnaryOpNode) -> float:
        operand = node.operand.accept(self)
        if node.op == '-':
            return -operand
        return operand

# Printer Visitor
class ASTPrinter(ASTVisitor):
    def visit_number(self, node: NumberNode) -> str:
        return str(node.value)

    def visit_binary_op(self, node: BinaryOpNode) -> str:
        left = node.left.accept(self)
        right = node.right.accept(self)
        return f"({left} {node.op} {right})"

    def visit_unary_op(self, node: UnaryOpNode) -> str:
        operand = node.operand.accept(self)
        return f"({node.op}{operand})"

# Usage: (3 + 4) * -2
ast = BinaryOpNode(
    left=BinaryOpNode(NumberNode(3), '+', NumberNode(4)),
    op='*',
    right=UnaryOpNode('-', NumberNode(2))
)

print(f"Expression: {ast.accept(ASTPrinter())}")
print(f"Result: {ast.accept(Evaluator())}")
```

### Java Implementation

```java
interface Visitor {
    void visit(Paragraph p);
    void visit(Heading h);
    void visit(Image img);
}

interface Element {
    void accept(Visitor visitor);
}

class Paragraph implements Element {
    String text;
    public void accept(Visitor v) { v.visit(this); }
}

class Heading implements Element {
    String text;
    int level;
    public void accept(Visitor v) { v.visit(this); }
}

class HTMLExporter implements Visitor {
    StringBuilder output = new StringBuilder();

    public void visit(Paragraph p) {
        output.append("<p>").append(p.text).append("</p>");
    }
    public void visit(Heading h) {
        output.append("<h").append(h.level).append(">")
              .append(h.text)
              .append("</h").append(h.level).append(">");
    }
    // ...
}
```

## Double Dispatch

Visitor uses "double dispatch" - the operation depends on both:
1. The type of Visitor (which operation)
2. The type of Element (which element)

```
element.accept(visitor)  →  visitor.visitX(this)
   ↓                            ↓
Element type              Visitor type
determines               determines
which accept()           which visitX()
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Compilers** | AST analysis, code generation |
| **Document Processing** | Export to different formats |
| **File Systems** | File operations (size, search) |
| **UI Frameworks** | Rendering, event handling |
| **Testing** | Test result reporters |
| **Static Analysis** | Linters, type checkers |

## Consequences

| Pros | Cons |
|------|------|
| Easy to add new operations | Hard to add new element types |
| Groups related operations | May break encapsulation |
| Accumulates state during traversal | Circular dependency risk |

## Related Patterns

- **Composite**: Visitor often traverses Composites
- **Iterator**: Can be used to traverse structure
- **Interpreter**: Often uses Visitor for evaluation
