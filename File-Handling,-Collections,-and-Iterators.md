# File I/O in OOP

**Definition:**
File I/O refers to reading from and writing to files, encapsulated within classes/methods to maintain abstraction and modular design.

**Key Points / Features:**
* Encapsulates file operations in methods (e.g., read(), write()).
* Promotes resource safety using context managers.
* Supports different file modes (read, write, append, binary).
* Helps maintain separation of concerns.

**Example Code (Python):**
```
class FileHandler:
    def __init__(self, filename):
        self.filename = filename
    
    def write(self, text):
        with open(self.filename, 'w') as f:
            f.write(text)

    def read(self):
        with open(self.filename, 'r') as f:
            return f.read()

handler = FileHandler("example.txt")
handler.write("Hello World")
print(handler.read())
```
**Related Concepts / Links:**
* Encapsulation
* Resource Management

**Optional Diagram:**
UML: Class FileHandler with methods write(), read().

[File I/O in OOP Info](https://www.tutorialspoint.com/functional_programming/functional_programming_file_io_operations.htm)

# Collections and Iterators

**Definition:**
Collections store groups of objects; iterators allow sequential access to elements.

**Key Points / Features:**
* Lists, sets, maps, queues, stacks.
* Iterators abstract traversal logic.
* Iterable classes must define __iter__() and iterator’s __next__() in Python.
* Supports custom iterators.

**Example Code:**
```
class Countdown:
    def __init__(self, start):
        self.start = start
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.start <= 0:
            raise StopIteration
        self.start -= 1
        return self.start + 1

for num in Countdown(5):
    print(num)
```
**Related Concepts:**
* Generator functions
* Data Structures

**Optional Diagram:**
Iterator UML with Iterable → Iterator.

[IteratorVSCollection Info](https://www.geeksforgeeks.org/java/iterator-vs-collection-in-java)

# Generics and Templates

**Definition:**
Generics (Java/C#) and Templates (C++) allow functions and classes to operate on multiple data types without rewriting code.

**Key Points / Features:**
* Type-safe collections (Java List<T>).
* Code reuse across multiple types.
* Reduces casting errors.
* Templates are compile-time constructs (C++).

**Example Code (C++):**
```
template <typename T>
class Box {
public:
    T value;
    Box(T v) : value(v) {}
};

Box<int> b(10);
```
**Related Concepts:**
* Polymorphism
* Static typing

**Optional Diagram:**
Generic class diagram with type parameter T.

[Templates in C++ vs Generics in Java](https://www.geeksforgeeks.org/java/templates-in-cpp-vs-generics-in-java)