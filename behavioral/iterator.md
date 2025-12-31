# Iterator

## Intent

Provide a way to access the elements of an aggregate object sequentially without exposing its underlying representation.

**Also Known As:** Cursor

## Problem It Solves

When your system needs to:
- Access elements of a collection without exposing its structure
- Support multiple traversals of objects
- Provide a uniform interface for traversing different collections
- Traverse complex structures (trees, graphs)

## Structure

```mermaid
classDiagram
    class Iterator {
        <<interface>>
        +hasNext() bool
        +next() Element
    }

    class ConcreteIterator {
        -collection: Collection
        -position: int
        +hasNext() bool
        +next() Element
    }

    class Aggregate {
        <<interface>>
        +createIterator() Iterator
    }

    class ConcreteAggregate {
        -items: List
        +createIterator() Iterator
    }

    Iterator <|.. ConcreteIterator
    Aggregate <|.. ConcreteAggregate
    ConcreteAggregate --> ConcreteIterator : creates
    ConcreteIterator --> ConcreteAggregate
```

## Participants

| Participant | Role |
|-------------|------|
| **Iterator** | Defines interface for accessing and traversing elements |
| **ConcreteIterator** | Implements Iterator; tracks current position |
| **Aggregate** | Defines interface for creating an Iterator |
| **ConcreteAggregate** | Implements Iterator creation |

## When to Use

- Access collection contents without exposing internal representation
- Support multiple traversals of collections
- Provide uniform interface for different collections

## Example: Collection Iterators

```mermaid
classDiagram
    class Iterator~T~ {
        <<interface>>
        +hasNext() bool
        +next() T
        +reset()
    }

    class ListIterator~T~ {
        -list: List~T~
        -position: int
        +hasNext() bool
        +next() T
        +reset()
    }

    class ReverseIterator~T~ {
        -list: List~T~
        -position: int
        +hasNext() bool
        +next() T
        +reset()
    }

    class Collection~T~ {
        <<interface>>
        +createIterator() Iterator~T~
    }

    class MyCollection~T~ {
        -items: List~T~
        +createIterator() Iterator~T~
        +createReverseIterator() Iterator~T~
    }

    Iterator <|.. ListIterator
    Iterator <|.. ReverseIterator
    Collection <|.. MyCollection
```

### Python Implementation

```python
from abc import ABC, abstractmethod
from typing import TypeVar, Generic, List, Iterator as TypingIterator

T = TypeVar('T')

# Iterator interface
class Iterator(ABC, Generic[T]):
    @abstractmethod
    def has_next(self) -> bool:
        pass

    @abstractmethod
    def next(self) -> T:
        pass

    @abstractmethod
    def reset(self) -> None:
        pass

# Concrete Iterators
class ListIterator(Iterator[T]):
    def __init__(self, collection: List[T]):
        self._collection = collection
        self._position = 0

    def has_next(self) -> bool:
        return self._position < len(self._collection)

    def next(self) -> T:
        if not self.has_next():
            raise StopIteration()
        item = self._collection[self._position]
        self._position += 1
        return item

    def reset(self) -> None:
        self._position = 0

class ReverseIterator(Iterator[T]):
    def __init__(self, collection: List[T]):
        self._collection = collection
        self._position = len(collection) - 1

    def has_next(self) -> bool:
        return self._position >= 0

    def next(self) -> T:
        if not self.has_next():
            raise StopIteration()
        item = self._collection[self._position]
        self._position -= 1
        return item

    def reset(self) -> None:
        self._position = len(self._collection) - 1

# Aggregate
class Collection(ABC, Generic[T]):
    @abstractmethod
    def create_iterator(self) -> Iterator[T]:
        pass

class MyCollection(Collection[T]):
    def __init__(self):
        self._items: List[T] = []

    def add(self, item: T) -> None:
        self._items.append(item)

    def create_iterator(self) -> Iterator[T]:
        return ListIterator(self._items)

    def create_reverse_iterator(self) -> Iterator[T]:
        return ReverseIterator(self._items)

# Usage
collection = MyCollection[str]()
collection.add("First")
collection.add("Second")
collection.add("Third")

print("Forward iteration:")
iterator = collection.create_iterator()
while iterator.has_next():
    print(f"  {iterator.next()}")

print("\nReverse iteration:")
reverse_iter = collection.create_reverse_iterator()
while reverse_iter.has_next():
    print(f"  {reverse_iter.next()}")
```

## Python's Built-in Iterator Protocol

```python
class MyRange:
    """Custom iterator following Python's protocol"""
    def __init__(self, start: int, end: int):
        self._start = start
        self._end = end
        self._current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self._current >= self._end:
            raise StopIteration()
        value = self._current
        self._current += 1
        return value

# Usage with for loop
for num in MyRange(1, 5):
    print(num)  # 1, 2, 3, 4

# Using generator (simpler)
def my_range(start: int, end: int):
    current = start
    while current < end:
        yield current
        current += 1
```

## Example: Tree Iterator

```python
from dataclasses import dataclass
from typing import Optional, Iterator
from collections import deque

@dataclass
class TreeNode:
    value: int
    left: Optional['TreeNode'] = None
    right: Optional['TreeNode'] = None

class Tree:
    def __init__(self, root: TreeNode):
        self.root = root

    def inorder_iterator(self) -> Iterator[int]:
        """Yields elements in-order (left, root, right)"""
        def inorder(node: Optional[TreeNode]):
            if node:
                yield from inorder(node.left)
                yield node.value
                yield from inorder(node.right)
        return inorder(self.root)

    def preorder_iterator(self) -> Iterator[int]:
        """Yields elements pre-order (root, left, right)"""
        def preorder(node: Optional[TreeNode]):
            if node:
                yield node.value
                yield from preorder(node.left)
                yield from preorder(node.right)
        return preorder(self.root)

    def bfs_iterator(self) -> Iterator[int]:
        """Yields elements breadth-first"""
        queue = deque([self.root])
        while queue:
            node = queue.popleft()
            if node:
                yield node.value
                queue.append(node.left)
                queue.append(node.right)

# Build tree:
#       1
#      / \
#     2   3
#    / \
#   4   5
tree = Tree(
    TreeNode(1,
        TreeNode(2, TreeNode(4), TreeNode(5)),
        TreeNode(3)
    )
)

print("Inorder:", list(tree.inorder_iterator()))    # [4, 2, 5, 1, 3]
print("Preorder:", list(tree.preorder_iterator()))  # [1, 2, 4, 5, 3]
print("BFS:", list(tree.bfs_iterator()))            # [1, 2, 3, 4, 5]
```

### Java Implementation

```java
interface Iterator<T> {
    boolean hasNext();
    T next();
}

class ListIterator<T> implements Iterator<T> {
    private List<T> collection;
    private int position = 0;

    public ListIterator(List<T> collection) {
        this.collection = collection;
    }

    public boolean hasNext() {
        return position < collection.size();
    }

    public T next() {
        return collection.get(position++);
    }
}

interface IterableCollection<T> {
    Iterator<T> createIterator();
}

class MyCollection<T> implements IterableCollection<T> {
    private List<T> items = new ArrayList<>();

    public void add(T item) { items.add(item); }

    public Iterator<T> createIterator() {
        return new ListIterator<>(items);
    }
}
```

## Real-World Use Cases

| Domain | Example |
|--------|---------|
| **Collections** | ArrayList, LinkedList traversal |
| **Database** | ResultSet cursors |
| **File Systems** | Directory traversal |
| **DOM** | NodeIterator, TreeWalker |
| **Streams** | Java Streams, Python generators |
| **Pagination** | API result pagination |

## Consequences

| Pros | Cons |
|------|------|
| Single Responsibility (iteration separate) | Overkill for simple collections |
| Open/Closed (new iterators without changing collection) | Less efficient than direct access |
| Parallel iteration on same collection | |
| Lazy iteration possible | |

## Related Patterns

- **Composite**: Iterators often used to traverse Composites
- **Factory Method**: Used to instantiate appropriate iterator
- **Memento**: Iterator can store memento of iteration state
- **Visitor**: Alternative for operations over object structure
