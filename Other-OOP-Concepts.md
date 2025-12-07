#Duck Typing

**Definition:**
A type system where an object's suitability is determined by the presence of methods rather than its class.

**Key Points:**
* "If it walks like a duck..."
* Common in Python.
* Enables flexible polymorphism.

**Example Code:**
```
class Dog:
    def speak(self): print("Woof")

class Robot:
    def speak(self): print("Beep")

def make_speak(obj):
    obj.speak()

make_speak(Dog())
make_speak(Robot())
```

[Duck Typing Info](https://www.geeksforgeeks.org/python/duck-typing-in-python)

# Prototype Pattern

**Definition:**
Creates new objects by cloning existing ones (prototypes).

**Key Points:**
* Useful for expensive object initialization.
* Avoids subclassing explosion.

Example (Python)
```
import copy
p2 = copy.deepcopy(p1)
```

[Prototype Pattern](https://www.geeksforgeeks.org/system-design/prototype-design-pattern)

# Singleton vs Static Class

**Definition:**
Singleton: only one instance allowed.
Static Class: only static methods/variables, no instance.

**Key Points:**
* Singleton allows controlled access to a single object
* Static classes cannot be instantiated.

Example (Python):
```
class Singleton:
    _instance = None
    def __new__(cls):
        if not cls._instance:
            cls._instance = super().__new__(cls)
        return cls._instance
```

[Singleton vs Static Class Info](https://henriquesd.medium.com/singleton-vs-static-class-e6b2b32ec331)\

# Factory Method Pattern

**Definition:**
A creational pattern allowing subclasses to decide which object to create.

**Key Points:**
* Delegates object creation to subclasses.
* Encapsulates instantiation logic.

Example Code:
```
class AnimalFactory:
    def create_animal(self, type):
        if type == "dog": return Dog()
        if type == "cat": return Cat()
```

[Factory Method Pattern](https://www.geeksforgeeks.org/system-design/factory-method-for-designing-pattern)
