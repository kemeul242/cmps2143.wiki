# Access Modifiers (Public, Private, Protected)

**Definition:**
Access modifiers define the visibility and accessibility of class attributes and methods, controlling how data and functions can be accessed from outside the class.

**Key Points / Features:**
* Enforces encapsulation.
* Controls access levels for safety and proper abstraction.
* Python uses naming conventions instead of strict access control.

**Example Code (Python):**
```
class Example:
    public_var = "I am public"
    _protected_var = "I am protected"
    __private_var = "I am private"

    def get_private(self):
        return self.__private_var
```

**Related Concepts:**
* Encapsulation
* Information Hiding
* Class Design

[AceModifers Info](https://www.geeksforgeeks.org/java/access-modifiers-java)

# Public / Private / Protected

**Definition:**
These terms describe three common access levels used in OOP to restrict how class members can be accessed.

**Key Points / Features:**
* Public: Accessible from anywhere.
* Protected: Accessible within the class and subclasses (convention in Python).
* Private: Accessible only within the class (name-mangled in Python).

**Example Code:**
```
class Car:
    def __init__(self):
        self.speed = 100            # Public
        self._engine_temp = 90      # Protected
        self.__vin = "123ABC"       # Private
```
**Related Concepts:**
* Access Modifiers
* Encapsulation

[Access Specifiers Info](https://www.w3schools.com/cpp/cpp_access_specifiers.asp)

# Final Classes and Methods

**Definition:**
Final classes/methods cannot be overridden or inherited from. Used to prevent modification of critical behavior.

You can declare some or all of a class's methods final. You use the final keyword in a method declaration to indicate that the method cannot be overridden by subclasses. The Object class does this—a number of its methods are final.

**Key Points / Features:**
**Ensures stable, unchangeable functionality.**
**Python supports finals using typing.final.**

**Example Code:**
```
from typing import final

@final
class Configuration:
    pass

class Base:
    @final
    def run(self):
        print("Running...")
```
**Related Concepts:**
* Inheritance
* OOP Design Stability

[Final Classes and Methods Info](https://docs.oracle.com/javase/tutorial/java/IandI/final.html)

# Friends (C++ Specific)

**Definition:**
A friend function/class in C++ has access to the private and protected members of another class.

**Key Points / Features:**
* Breaks encapsulation deliberately for efficiency.
* Often used for operator overloading or helper classes.

**Example Code (C++):**
```
class Box {
private:
    int width;
public:
    friend void printWidth(Box b);
};
```
**Related Concepts:**
* Access Modifiers
* Operator Overloading

[Friend Class and Function in C++](https://www.geeksforgeeks.org/cpp/friend-class-function-cpp)

# Namespace and Scope in OOP

**Definition:**
Namespaces group related identifiers to avoid naming conflicts. Scope defines where variables can be accessed.

**Key Points / Features:**
* Python uses modules, packages as namespaces.
* Scope levels: Local → Enclosing → Global → Built-in (LEGB).
* Prevents collisions in large software systems.

**Example Code:**
```
x = "global"

def func():
    x = "local"
    print(x)
```
**Related Concepts:**
* Modular Programming
* Scoping Rules

[Namespaces and Scope in Python](https://www.geeksforgeeks.org/python/namespaces-and-scope-in-python)


