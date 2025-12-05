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

**Related Concepts: Aggregation, Composition**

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

**Related Concepts:**Composition and Association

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
**Achieved with private/protected members.**
**Protects object state from corruption.**
**Encapsulation enables information hiding, but they are not the same.**

**Example Code (Python):**
```
class BankAccount:
    def __init__(self):
        self.__balance = 0   # hidden

    def deposit(self, amount):
        self.__balance += amount
```

**Related Concepts:** Access Modifiers




