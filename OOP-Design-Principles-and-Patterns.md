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

[Open-Closed Principle Info](https://stackify.com/solid-design-open-closed-principle)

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

[Liskov Substitution Principle Info](https://en.wikipedia.org/wiki/Liskov_substitution_principle)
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

[Interface Segregation Principle Info](https://stackify.com/interface-segregation-principle)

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

[Dependency Inversion Principle](https://en.wikipedia.org/wiki/Dependency_inversion_principle)

# Design Patterns (Creational, Structural, Behavioral)

**Definition:**
Reusable templates solving common software design problems.

**Key Points / Features:**
* Encapsulate best practices.
* Improve system structure and scalability.
* Divided into 3 major categories.

[Intro to Pattern Design](https://www.geeksforgeeks.org/system-design/introduction-to-pattern-designing)

# Creational Patterns

**Definition:**
Patterns dealing with object creation mechanisms.

**Key Examples:**
* Singleton
* Factory Method
* Abstract Factory
* Builder
* Prototype

**Example Code (Factory Method):**
```
class Animal:
    def speak(self):...

class Dog(Animal):
    def speak(self):
        return "Woof!"

class AnimalFactory:
    @staticmethod
    def create(name):
        if name == "dog":
            return Dog()
```

[Creational Design Patterns Info](https://www.geeksforgeeks.org/system-design/creational-design-pattern)

# Structural Patterns

**Definition:**
Patterns focused on object composition and organization.

**Key Examples:**
* Adapter
* Composite
* Decorator
* Facade
* Proxy

**Example Code (Adapter):**
```
class EuropeanOutlet:
    def voltage(self):
        return 230

class USAdapter:
    def __init__(self, outlet):
        self.outlet = outlet
    def voltage(self):
        return 120
```

[Struct Patterns Info](https://www.geeksforgeeks.org/system-design/structural-design-patterns)

# Behavioral Patterns

**Definition:**
Patterns that manage communication between objects.

**Key Examples:**
* Strategy
* State
* Observer
* Command
* Chain of Responsibility

**Example Code (Strategy): **
```
class Strategy:
    def execute(self): ...

class Add(Strategy):
    def execute(self, a, b):
        return a + b
```

[Behavioral Patterns Info](https://www.geeksforgeeks.org/system-design/behavioral-design-patterns)

# Service-Oriented Architecture (SOA)

**Definition:**
A software architecture style where services communicate over a network to perform tasks.

**Key Points / Feature:**
* Loose coupling between services.
* Language-agnostic communication.
* Precursor to microservices.

**Example:**
* Web services (REST, SOAP).

**Related Concepts:**
* API Design
* Microservices

[SO Architecture Info](https://aws.amazon.com/what-is/service-oriented-architecture)

# Metaprogramming and Reflection

**Definition:**
A technique where code can modify, inspect, or generate other code at runtime.

**Key Points / Features:**
* Essential for ORMs and frameworks.
* Python enables this through introspection.
* Uses functions like getattr(), dir().

**Example Code:**
```
class A:
    def hello(self):
        print("Hello")

obj = A()
method = getattr(obj, "hello")
method()
```

[MetaProg & Reflect Info](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3435r0.html)

# Aspect-Oriented Programming (AOP)

**Definition:**
A programming paradigm that separates cross-cutting concerns from business logic.

**Key Points / Features:**
* Used to implement logging, security, caching.
* Python achieves AOP through decorators.

**Example Code:**
```
def log(func):
    def wrapper(*args, **kwargs):
        print("Calling:", func.__name__)
        return func(*args, **kwargs)
    return wrapper

@log
def greet():
    print("Hello!")
```

**Related Concepts:**
* Separation of Concerns
* Decorators

[AOP Info](https://docs.spring.io/spring-framework/reference/core/aop.html)

