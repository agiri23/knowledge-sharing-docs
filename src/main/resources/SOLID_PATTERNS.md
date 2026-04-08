# SOLID Principles

SOLID is an acronym for five object-oriented design principles introduced by Robert C. Martin (Uncle Bob). Together, they guide developers toward writing code that is easier to maintain, extend, and understand.

---

## S — Single Responsibility Principle (SRP)

### What
A class (or module, function) should have **one, and only one, reason to change**. In other words, it should be responsible for a single piece of functionality.

### Why
When a class handles multiple concerns, a change in one concern can break unrelated functionality. This makes code harder to test, debug, and maintain. Keeping responsibilities focused reduces coupling and makes units smaller and more understandable.

### How

❌ **Violation** — one class doing too much:
```python
class UserService:
    def get_user(self, user_id): ...
    def save_to_database(self, user): ...   # DB concern
    def send_welcome_email(self, user): ...  # Email concern
    def format_as_json(self, user): ...      # Serialization concern
```

✅ **Correct** — each class owns one concern:
```python
class UserRepository:
    def get_user(self, user_id): ...
    def save(self, user): ...

class EmailService:
    def send_welcome_email(self, user): ...

class UserSerializer:
    def to_json(self, user): ...
```

---

## O — Open/Closed Principle (OCP)

### What
Software entities should be **open for extension, but closed for modification**. You should be able to add new behavior without changing existing, tested code.

### Why
Modifying existing code risks introducing regressions. By designing around abstractions (interfaces, base classes), new functionality can be added by writing new code rather than editing old code.

### How

❌ **Violation** — adding a shape requires modifying the existing class:
```python
class AreaCalculator:
    def calculate(self, shape):
        if shape.type == "circle":
            return 3.14 * shape.radius ** 2
        elif shape.type == "rectangle":
            return shape.width * shape.height
        # Every new shape requires editing this method
```

✅ **Correct** — new shapes extend behavior without touching existing code:
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...

class Circle(Shape):
    def area(self): return 3.14 * self.radius ** 2

class Rectangle(Shape):
    def area(self): return self.width * self.height

class Triangle(Shape):          # New shape — no existing code changed
    def area(self): return 0.5 * self.base * self.height

class AreaCalculator:
    def calculate(self, shape: Shape):
        return shape.area()
```

---

## L — Liskov Substitution Principle (LSP)

### What
Objects of a subclass should be **substitutable for objects of their superclass** without altering the correctness of the program. A subclass must honor the contract defined by its parent.

### Why
Violating LSP breaks polymorphism — the very feature that makes OCP work. If you can't trust that a subclass behaves like its parent, you end up with `isinstance` checks and fragile code.

### How

❌ **Violation** — subclass breaks the parent's contract:
```python
class Bird:
    def fly(self): ...

class Penguin(Bird):
    def fly(self):
        raise NotImplementedError("Penguins can't fly!")
        # Code using Bird.fly() will now break unexpectedly
```

✅ **Correct** — model the hierarchy around actual shared behavior:
```python
class Bird:
    def move(self): ...

class FlyingBird(Bird):
    def fly(self): ...

class Eagle(FlyingBird):
    def fly(self): print("Soaring high")

class Penguin(Bird):
    def move(self): print("Waddling and swimming")
```

---

## I — Interface Segregation Principle (ISP)

### What
No client should be forced to depend on methods it does not use. Prefer **many small, specific interfaces** over one large, general-purpose one.

### Why
Fat interfaces create unnecessary coupling. A class implementing an interface it only partially uses must either provide no-op stubs or raise exceptions for unused methods — both are code smells that obscure intent and cause maintenance headaches.

### How

❌ **Violation** — one bloated interface forces irrelevant implementations:
```python
class Worker:
    def work(self): ...
    def eat(self): ...
    def sleep(self): ...

class Robot(Worker):
    def work(self): print("Working")
    def eat(self): raise NotImplementedError   # Robots don't eat
    def sleep(self): raise NotImplementedError  # Robots don't sleep
```

✅ **Correct** — segregated interfaces, each client uses only what it needs:
```python
class Workable:
    def work(self): ...

class Eatable:
    def eat(self): ...

class Sleepable:
    def sleep(self): ...

class Human(Workable, Eatable, Sleepable):
    def work(self): ...
    def eat(self): ...
    def sleep(self): ...

class Robot(Workable):
    def work(self): ...   # Only implements what it actually does
```

---

## D — Dependency Inversion Principle (DIP)

### What
High-level modules should not depend on low-level modules. **Both should depend on abstractions.** Abstractions should not depend on details; details should depend on abstractions.

### Why
When high-level business logic directly instantiates low-level infrastructure (databases, HTTP clients, loggers), it becomes tightly coupled to implementation details. Swapping implementations (e.g., switching databases or using a mock in tests) requires changing business logic — the exact opposite of what you want.

### How

❌ **Violation** — business logic depends directly on a concrete implementation:
```python
class MySQLDatabase:
    def save(self, data): ...

class OrderService:
    def __init__(self):
        self.db = MySQLDatabase()   # Hardcoded dependency

    def place_order(self, order):
        self.db.save(order)
```

✅ **Correct** — depend on an abstraction; inject the concrete implementation:
```python
from abc import ABC, abstractmethod

class Database(ABC):
    @abstractmethod
    def save(self, data): ...

class MySQLDatabase(Database):
    def save(self, data): ...

class InMemoryDatabase(Database):   # Useful for testing
    def save(self, data): ...

class OrderService:
    def __init__(self, db: Database):   # Depends on abstraction
        self.db = db

    def place_order(self, order):
        self.db.save(order)

# Compose at the application boundary
service = OrderService(db=MySQLDatabase())
```

---

## Quick Reference

| Letter | Principle | One-liner |
|--------|-----------|-----------|
| **S** | Single Responsibility | One class, one reason to change |
| **O** | Open/Closed | Extend via new code, not by editing old code |
| **L** | Liskov Substitution | Subclasses must be drop-in replacements |
| **I** | Interface Segregation | Many focused interfaces beat one fat one |
| **D** | Dependency Inversion | Depend on abstractions, not concretions |

---

## Key Takeaway

The SOLID principles are not rigid rules but **guidelines for managing change**. Applied together, they produce systems where:

- New features are added without breaking existing code (OCP)
- Components can be tested in isolation by injecting fakes (DIP + ISP)
- Inheritance hierarchies remain predictable (LSP)
- Classes stay focused and easy to reason about (SRP)

> *"The goal of software architecture is to minimize the human resources required to build and maintain the required system."* — Robert C. Martin