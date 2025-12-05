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

https://www.geeksforgeeks.org/python/python-oops-concepts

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
https://www.geeksforgeeks.org/python/python-oops-concepts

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

https://www.geeksforgeeks.org/cpp/difference-between-constructor-and-destructor-in-c

# Concept: Encapsulation

**Definition:**\
The bundling of data (attributes) and the methods that operate on that data into a single unit (class), and restricting access to some of the object’s components. Often realized via access modifiers (like public, private, protected) or conventions. 

**Key Points / Features:**\
Encapsulation helps hide internal state and implementation details from outside code — external code interacts with objects only through a defined public interface (methods). 

Promotes data integrity and reduces unintended interference — internal representation can change without breaking external code as long as interface stays same. 

Enables modular design — each class is a self‑contained unit with well‑defined responsibilities. 