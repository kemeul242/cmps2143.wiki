# Object-Oriented Design Principles

**Definition:**
General guidelines that help developers design software systems that are modular, maintainable, robust, and easy to extend.

**Key Points / Features:**
* Improve system flexibility.
* Encourage loose coupling and high cohesion.
* Reduce code duplication and complexity.

**Example Code (Python):**
```
# Demonstrating "design principles" through SRP example
class Logger:
    def log(self, message):
        print(f"[LOG]: {message}")
```

**Related Concepts / Links:**
* SOLID Principles
* Design Patterns
* Encapsulation, Coupling, Cohesion

[OOP Design Info](https://www.geeksforgeeks.org/system-design/oops-object-oriented-design)

# SOLID Principles

**Definition:**
A set of five foundational design principles that improve software maintainability and scalability.

**Key Points / Features:**
* SRP
* OCP
* LSP
* ISP
* DIP
* Encourage clean architecture and separation of concerns.

# Single Responsibility Principle (SRP)

**Definition:**
A class should have only one responsibility or reason to change.

**Key Points / Features:**
* Increases cohesion.
* Reduces interdependencies.
* Makes refactoring easier.

**Example Code:**
```
class InvoicePrinter:
    def print(self, invoice):
        print(f"Invoice: {invoice.total}")

class InvoiceSaver:
    def save(self, invoice):
        with open("invoice.txt", "w") as f:
            f.write(str(invoice.total))
```
**Related Concepts:**
* Cohesion
* Encapsulation

[SRPrinciple Info](https://www.geeksforgeeks.org/system-design/single-responsibility-in-solid-design-principle)

# Open-Closed Principle (OCP)

**Definition:**
Software entities should be open for extension but closed for modification.

**Key Points / Features:**
* Avoids risky modifications to existing code.
* Often implemented through inheritance or composition.

**Example Code:**
```
class Shape:
    def area(self):
        raise NotImplementedError

class Rectangle(Shape):
    def __init__(self, w, h):
        self.w = w
        self.h = h
    def area(self):
        return self.w * self.h
```
**Related Concepts:**
* Polymorphism
* Abstraction

# Liskov Substitution Principle (LSP)
 
**Definition:**
Subtypes must be substitutable for their base types without breaking functionality.

**Key Points / Features:**
* Ensures valid inheritance hierarchies.
* Prevents incorrect overriding.

Example Code:
```
class Bird:
    def fly(self):
        print("Flying")

class Sparrow(Bird):
    pass  # valid substitution
```
**Related Concepts:**
* Inheritance
* Polymorphism

# Interface Segregation Principle (ISP)

**Definition: **
Clients should not depend on methods they do not use.

**Key Points / Features:**
* Encourages smaller, focused interfaces.
* Reduces unnecessary method exposure.

**Example Code:**
```
class Printer:
    def print(self): ...

class Scanner:
    def scan(self): ...
```

**Related Concepts:**
* Encapsulation
* Responsibility Segregation

# Dependency Inversion Principle (DIP)

**Definition:**
High-level modules should depend on abstractions, not concrete implementations.

**Key Points / Features:**
* Promotes loose coupling.
* Reduces dependency problems.
* Achieved via interfaces or abstract classes.

**Example Code:**
```
class Notifier:
    def send(self, msg):
        raise NotImplementedError

class EmailNotifier(Notifier):
    def send(self, msg):
        print("Email:", msg)

class UserService:
    def __init__(self, notifier: Notifier):
        self.notifier = notifier
```

**Related Concepts:**
* Inversion of Control
* Dependency Injection

# Design Patterns (Creational, Structural, Behavioral)

**Definition:**
Reusable templates solving common software design problems.

**Key Points / Features:**
* Encapsulate best practices.
* Improve system structure and scalability.
* Divided into 3 major categories.
