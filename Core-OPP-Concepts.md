# Classes and Objects

**Definition:**\
A Class is a blueprint or template that defines a set of attributes (data) and methods (behavior) for objects.  

**Object (Instance):**\
A concrete instantiation of a class; it has its own identity, its own “state” (attribute values), and the behaviors defined by its class. 

**Key Points / Features:**\
Classes define structure (what data) and behavior (what operations). 

Each object has its own copy of instance attributes, so different objects can have different states. 

Objects can interact by calling methods on each other (message passing or method invocation). 

**Example Code in Python:**
```
class Dog:
    species = "Canine"   # class attribute (shared by all instances)

    def __init__(self, name, age):
        self.name = name       # instance attribute
        self.age = age         # instance attribute

    def speak(self):
        print(f"{self.name} says Woof!")

dog1 = Dog("Buddy", 3)
dog2 = Dog("Charlie", 5)

print(dog1.name, dog1.age, dog1.species)  # Buddy 3 Canine
print(dog2.name, dog2.age, dog2.species)  # Charlie 5 Canine
```

[Classes&Objects](https://www.w3schools.com/java/java_classes.asp)

# Concept: Instance Variables, Class Variables (Member Variables)

**Definition:**\
Instance Variables: Attributes belonging to a specific object instance. Each object has its own copy. 

Class Variables: Attributes defined at the class level, shared across all instances of the class. 

**Key Points / Features:**\
Instance variables let each object maintain its own state independently of others. 

Class variables allow shared data or settings among all instances (e.g. a counter of total instances, or a shared constant). 

Accessing: Instance variables are accessed via object (e.g. dog1.name), class variables via class name or object (e.g. Dog.species or dog1.species). 

Changing class variable affects all instances (unless overridden).
 
[GeeksforGeeks](https://www.geeksforgeeks.org/python-oops-concepts/?utm_source=chatgpt.com)

# Concept: Methods, Static Methods and Variables

**Definition:**\
Instance Methods: Functions defined in a class that operate on a particular instance (typically use self to access instance data).

**Class Methods / Static Methods:**\ 
Methods that operate at class level (class methods) or independent of any particular instance (static methods), often used for utilities or functionality related to the class but not to any one object. 

**Key Points / Features:**\ 
Instance methods can access both instance and class variables (via self and class name). 

Static methods don’t take self or class as first argument; they cannot directly access instance or class data — useful for helper functions or utilities logically tied to the class. 

Class methods (in languages that support them) receive the class as first argument (often named cls), so they can modify class-level state or provide alternative constructors. 

**Example Code (Python):**
```
    class MathUtils:
    @staticmethod

    def add(a, b):

        return a + b

    @classmethod
    def description(cls):
        return f"This is {cls.__name__}, provides math utilities."

    print(MathUtils.add(5, 7))               # 12
    print(MathUtils.description())           # This is MathUtils, provides math utilities.
```
[Evision Technoserve](https://www.evisiontechnoserve.com/tutorials/python/oop-fundamentals?utm_source=chatgpt.com)

# Concept: Constructors and Destructors

**Definition:**\
Constructor: A special method invoked when a new object is created; responsible for initializing instance variables (setting initial state).

Destructor: A method (in languages that support it) invoked when an object is destroyed or goes out of scope — used to clean up resources, if necessary.

**Key Points / Features:**\ 
In many languages (e.g. Python, Java, C++), the constructor lets you set up the initial state for new objects. 

Not all languages manage destruction the same — some rely on garbage collection; others (e.g. C++) provide destructors or require manual resource management. 

Proper use of constructors ensures objects are always initialized in a valid state.

**Example (Python):**
```
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

p = Person("Alice", 30)
```
[Constructors and Destructors Information](https://www.geeksforgeeks.org/cpp/difference-between-constructor-and-destructor-in-c)

# Concept: Encapsulation

**Definition:**\
The bundling of data (attributes) and the methods that operate on that data into a single unit (class), and restricting access to some of the object’s components. Often realized via access modifiers (like public, private, protected) or conventions. 

**Key Points / Features:**\
Encapsulation helps hide internal state and implementation details from outside code — external code interacts with objects only through a defined public interface (methods). 

Promotes data integrity and reduces unintended interference — internal representation can change without breaking external code as long as interface stays same. 

Enables modular design — each class is a self‑contained unit with well‑defined responsibilities. 

# Concept: Inheritance

**Definition:**\
A mechanism by which a class (subclass/derived class) can inherit properties (attributes and methods) from another class (superclass / base class), forming a class hierarchy. 

**Key Points / Features:**\
Subclasses automatically gain access to attributes and methods of their superclass (unless restricted by language access rules). 

Supports code reuse — common functionality can be defined once in a base class, and specialized in subclasses. 

Enables “is-a” relationships — e.g. a Dog is an Animal, so a Dog class can inherit from Animal class. 

Subclass can override or extend behavior inherited from superclass (method overriding). 

[Inheritance Information](https://stackify.com/oop-concept-inheritance)

# Concept: Polymorphism

**Definition:**\
The ability for different classes to be treated through a common interface (e.g. a base class or interface), such that the same function or method call can behave differently depending on the actual type of object. 

**Key Points / Features:**\
Subtype (or interface‑based) polymorphism: a base class reference can refer to an object of any subclass; method calls on the base reference will dynamically dispatch to the correct subclass implementation at runtime. 

Simplifies code — writing general code that works with the base type, but can operate on any subtype. 

Enables flexible and extensible code: new subclasses can be added without changing code that works against base class/interface. 

[Polymorphism INFO](https://www.cincom.com/blog/smalltalk/polymorphism-in-object-oriented-programming)

# Method Overloading

**Definition:**\
Method overloading is the ability to define multiple methods with the same name but different parameter lists (different number or type of arguments). Most statically typed languages (Java, C++, C#) support it. Python simulates it differently.

**Key Points / Features:**\
Same method name, different signatures.
Determined at compile time (in languages that support it).
Python does not support true overloading but can emulate it using:
* Default parameters
* *args / **kwargs
* functools.singledispatch

**Example Code (Python):**
```
class Math:
    def add(self, a, b=0, c=0):
        return a + b + c

m = Math()
print(m.add(2, 3))      # 5
print(m.add(1, 2, 3))   # 6
```

**Related Concepts / Links:**\
* Polymorphism
* Operator Overloading
* Static Polymorphism

**References / Resources:**\
* Python Official Docs (functions, default args)
* OOP Overloading Tutorials

# Operator Overloading

**Definition:**\
Operator overloading allows objects to define how built-in operators (+, -, ==, <, etc.) behave when applied to user-defined classes.

**Key Points / Features:**\
* Implemented via magic methods in Python (__add__, __sub__, …).
* Enables intuitive object manipulation (e.g., Vector1 + Vector2).
* Supports polymorphism by defining custom behavior for operators.

**Example Code (Python):**
```
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

v1 = Vector(1, 2)
v2 = Vector(3, 4)
v3 = v1 + v2
print(v3.x, v3.y)   # 4 6
```

**Related Concepts / Links:**\
Magic Methods
Polymorphism
Method Overloading

**References / Resources:**\
[Operator Overloading Info](https://www.geeksforgeeks.org/cpp/operator-overloading-cpp)

# Overloading (General)

**Definition:**\
A broad term describing defining the same name for different operations based on context. Includes both method overloading and operator overloading.

**Key Points / Features:**\
* Same name, multiple meanings depending on input.
* Compile-time polymorphism (static polymorphism).
* Increases readability and flexibility.

**Example Code:**\
(Combines method & operator overloading principles)

**Related Concepts:**\
* Method Overloading
* Operator Overloading

[Overloading Info](https://en.cppreference.com/w/cpp/language/operators.html)

# Multiple Inheritance

**Definition:**\
Multiple inheritance allows a class to inherit from more than one parent class.

**Key Points / Features:**\
* Python supports it fully.
* Can lead to the diamond problem.
* Python resolves conflicts using MRO (Method Resolution Order).

**Example Code (Python):**
```
class A:
    def greet(self): print("Hello from A")

class B:
    def greet(self): print("Hello from B")

class C(A, B):
    pass

c = C()
c.greet()      # Hello from A (MRO chooses A first)
```

**Related Concepts:**\
* Mixins
* MRO
* Interfaces

[Multiple Inheritance in C++](https://www.geeksforgeeks.org/cpp/multiple-inheritance-in-c)

# Abstract Classes and Methods

**Definition:**\
Abstract classes are classes that cannot be instantiated and may contain abstract methods — methods that have declarations but no implementation.

**Key Points / Features:**\
* Enforced through abc.ABC in Python.
* Provides a template for subclasses.
* Forces subclasses to implement required behaviors.

**Example Code (Python):**
```
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def speak(self):
        pass

class Dog(Animal):
    def speak(self):
        print("Woof!")

Dog().speak()
```
**Related Concepts:**\
* Interfaces
* Polymorphism
* Inheritance

[Abstract Class Info](https://www.geeksforgeeks.org/java/abstract-classes-in-java)

# Interfaces
**Definition:**\
An interface defines a contract — a collection of method signatures that a class must implement. It contains no implementation (in classic OOP languages).

**Key Points / Features:**\
* Python uses abstract base classes to emulate interfaces.
* Promotes decoupling and interchangeable components.
* Supports “programming to an interface, not an implementation.”

Example Code (Python):
```
from abc import ABC, abstractmethod

class Speaker(ABC):
    @abstractmethod
    def speak(self):
        pass
```

**Related Concepts:**\
* Abstract Classes
* Dependency Inversion
* Polymorphism

**References:**\
Python abc Module Docs

# Virtual Functions (V-Table and Dynamic Dispatch)

**Definition:**\
Virtual functions are methods meant to be overridden in subclasses. They enable dynamic dispatch — choosing the method implementation at runtime based on the object’s real type.

**Key Points / Features:**\
* Under the hood, many languages use a V-Table (Virtual Method Table).
* Python uses a dynamic lookup system similar to V-Tables (but not identical).
* Enables runtime polymorphism.
* Overrides parent behavior safely and predictably.

**Example Code (Python):**\
```
class Animal:
    def speak(self):     # virtual method
        print("Some sound")

class Dog(Animal):
    def speak(self):
        print("Woof!")

def make_sound(animal):
    animal.speak()

make_sound(Dog())   # Woof!
```

**Related Concepts:**\
* Polymorphism
* Inheritance
* Dynamic Dispatch
 
**References:**\
[A Deep Dive into Virtual Functions](https://medium.com/@satyadirisala/demystifying-dynamic-dispatch-a-deep-dive-into-virtual-functions-vptr-and-vtable-9574c1ad9bed)
