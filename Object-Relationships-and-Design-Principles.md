# Object Relationships (Association, Aggregation, Composition)

## Concept Name: Association

**Definition:**
Association is a general relationship between two objects where one knows or interacts with another, but neither owns the other.

**Key Points / Features:**
* Represents a “knows-a” or “uses-a” relationship.
* Objects have independent lifecycles.
* Can be one-to-one, one-to-many, or many-to-many relationships.

**Example Code (Python):**
```
class Teacher:
    def __init__(self, name):
        self.name = name

class Student:
    def __init__(self, name, teacher):
        self.name = name
        self.teacher = teacher

t = Teacher("Mr. Smith")
s = Student("Alice", t)
```

**Related Concepts:** Aggregation, Composition

## Concept Name: Aggregation

**Definition:**
A specialized form of association where one object contains another, but the contained object can outlive the container.

**Key Points / Features:**
* “Has-a” relationship.
* Whole and parts have independent lifecycles.
* Object existence does not depend on the container.

**Example Code (Python):**
```
class Book:
    def __init__(self, title):
        self.title = title

class Library:
    def __init__(self, books):
        self.books = books

books = [Book("1984"), Book("Dune")]
lib = Library(books)
```

**Related Concepts:** Composition and Association

## Concept Name: Composition

**Definition:**
A strong form of aggregation where the container owns its parts completely. When the container is destroyed, the parts are destroyed too.

**Key Points / Features:**
* Strong “part-of” relationship.
* Objects share dependent lifecycles.
* Container controls creation of its components.

**Example Code (Python):**
```
class Engine:
    def __init__(self):
        self.power = 200

class Car:
    def __init__(self):
        self.engine = Engine()  # created internally

c = Car()   # engine belongs only to this car
```

**Related Concepts:** Aggregation

[Object Relation](https://www.geeksforgeeks.org/java/association-composition-aggregation-java)

# Composition vs Aggregation

**Definition:**
A comparison between two similar relationships:
Aggregation: weak ownership
Composition: strong ownership

**Key Points / Features:**
* Aggregation allows external reuse; composition does not.
* Composition ties lifecycles together.
* Aggregation is optional; composition is required.

**Related Concepts:** Association

[CompvsAggre](https://www.tutorialspoint.com/difference-between-composition-and-aggregation)

# Delegation

**Definition:**
Delegation is when an object hands off (delegates) a task to another object to perform.

**Key Points / Features:**
* Promotes code reuse without inheritance.
* Supports “has-a-can-do” relationships.
* Reduces tight coupling by offloading responsibilities.

**Example Code (Python):**
```
class Printer:
    def print_text(self, text):
        print(text)

class Document:
    def __init__(self):
        self.printer = Printer()

    def print(self, text):
        self.printer.print_text(text)  # delegation
```
**Related Concepts:** Composition, Mixins

[Delegation Info](https://en.wikipedia.org/wiki/Delegation_(object-oriented_programming)

# Cohesion and Coupling

## Concept Name: Cohesion

**Definition:**
Cohesion measures how strongly the responsibilities of a class or module relate to each other.

**Key Points / Features:**
* High cohesion = good design.
* Low cohesion = class doing too many unrelated things.
* High cohesion improves maintainability and clarity.

## Concept Name: Coupling

**Definition:**
Coupling refers to how dependent one module/class is on another.

**Key Points / Features:**
* Low coupling is desired.
* High coupling reduces flexibility and increases fragility.
* Achieved using interfaces, dependency injection, delegation, etc.

**Example Visual:**
High Cohesion + Low Coupling = Good OOP Design

**Related Concepts:** SOLID Principles

[Coupling&Cohesion](https://www.geeksforgeeks.org/software-engineering/software-engineering-differences-between-coupling-and-cohesion)

# Encapsulation vs Information Hiding

## Concept Name: Encapsulation

**Definition:**
Bundling data and methods inside a class.

**Key Points / Features:**
* Combines state and behavior.
* Organizes code into logical units.

## Concept Name: Information Hiding

**Definition:**
Restricting direct access to internal object details.

**Key Points / Features:**
* Achieved with private/protected members.
* Protects object state from corruption.
* Encapsulation enables information hiding, but they are not the same.

**Example Code (Python):**
```
class BankAccount:
    def __init__(self):
        self.__balance = 0   # hidden

    def deposit(self, amount):
        self.__balance += amount
```

**Related Concepts:** Access Modifiers

[Encapsulation vs Information Hiding](https://www.baeldung.com/java-information-hiding-vs-encapsulation)

# Separation of Concerns (SoC)

**Definition:**
Each part of a system should handle only one separate concern or responsibility.

**Key Points / Features:**
* Reduces complexity.
* Enhances modularity.
* Fundamentally related to SRP from SOLID.

**Example Code:**
* UI handles display
* Logic handles behavior
* Database layer handles storage

**Related Concepts: **SOLID, Layered Architecture

[SoC Info](https://www.geeksforgeeks.org/software-engineering/separation-of-concerns-soc)

# Dependency Injection

**Definition:**
A design technique where dependencies are passed into a class rather than created inside it.

**Key Points / Features:**
* Reduces coupling.
* Increases testability (mocks can be injected).
* Makes components more reusable.

**Example Code (Python):**
```
class EmailService:
    def send(self, msg): print("Sending:", msg)

class UserController:
    def __init__(self, email_service):
        self.email_service = email_service

    def notify(self):
        self.email_service.send("Welcome!")

service = EmailService()
u = UserController(service)
u.notify()
```

**Related Concepts:** Inversion of Control, Interfaces

[Dependency Injection Info](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)

# Message Passing

**Definition:**
Interaction between objects through method calls — objects send messages (“requests”) to one another.

**Key Points / Features:**
* Core mechanism behind OOP behavior.
* Improves decoupling — object only needs to know the interface.
* Also used in distributed systems and concurrency.

**Example Code:**
```
dog.speak()  # sending message "speak" to dog
```

**Related Concepts:** Polymorphism, Delegation

[Message Passing in Distributed System](https://www.geeksforgeeks.org/distributed-systems/message-passing-in-distributed-system)

# Mixin Classes

**Definition:**
A mixin is a class meant to provide reusable behavior to other classes through inheritance, without being a standalone class itself.

**Key Points / Features:**
* Supports horizontal code reuse.
* Often used with multiple inheritance.
* Should not represent an “is-a” relationship; instead, “adds behavior.”

**Example Code (Python):**
```
class LoggerMixin:
    def log(self, msg):
        print(f"[LOG] {msg}")

class Worker(LoggerMixin):
    def work(self):
        self.log("Working...")
```

**Related Concepts:** Multiple Inheritance, Composition

[Mixing Classes in Python](https://realpython.com/python-mixin)

# Type Hinting and Type Safety in OOP

**Definition:**
Type hinting provides optional static typing information in dynamic languages like Python, improving readability and catching errors early.

**Key Points / Features:**
* Introduced in Python 3.5+ (typing module).
* Helps IDEs and linters detect type issues.
* Improves documentation and clarity.
* Supports generics, protocols, unions, etc.

Example Code (Python):
```
from typing import List

def total(nums: List[int]) -> int:
    return sum(nums)
```
**Related Concepts:**
* Static Typing
* Duck Typing
* MyPy, Pyright

[Type Hinting](https://dagster.io/blog/python-type-hinting)
[Type Safety in Programming](https://www.baeldung.com/cs/type-safety-programming)










