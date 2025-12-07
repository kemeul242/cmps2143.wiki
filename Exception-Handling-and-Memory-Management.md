# Exception Handling
**Definition:**
A mechanism for detecting and responding to runtime errors in a controlled manner.

**Key Points / Features:**
* Uses try, except, finally.
* Supports custom exceptions.
* Prevents crashes and enables fallback behavior.

**Example Code:**
```
class CustomError(Exception):
    pass

try:
    raise CustomError("Something went wrong")
except CustomError as e:
    print(e)
```

**Related Concepts:**
* Error Propagation
* Logging
* Defensive Programming

[Exception Handling Info](https://www.geeksforgeeks.org/java/exceptions-in-java)

# Memory Management (Garbage Collection, Pointers)

**Definition:**
Memory management controls the allocation and deallocation of memory in programs.
Python uses automatic garbage collection; C/C++ use manual memory control through pointers.

**Key Points / Features:**
* Python uses reference counting + cyclic garbage collector.
* C/C++ programmers manually allocate/deallocate memory.
* Pointers hold memory addresses.
* Poor memory management leads to leaks or crashes.

**Example Code:**
```
Python (Garbage Collection)
import gc

print(gc.get_threshold())

C++ (Pointers)
int* p = new int(5);
delete p;
```

**Related Concepts:**
* Automatic Memory Management
* Reference Counting
* Heap vs Stack

[Memory Management Info](https://aerospike.com/blog/understanding-garbage-collection)

# Automatic and Manual Memory Allocation

**Definition:**
Automatic memory allocation occurs without explicit developer intervention, while manual allocation requires explicit commands to manage memory.

**Key Points / Features:**
* Automatic (Python, Java)
* Variables allocated on demand.
* Garbage collector frees unused memory.
* No explicit free() call.
* Manual (C, C++)
* Uses malloc, calloc, new.
* Developer must free memory manually.
* Risk of memory leaks and dangling pointers.

**Example Code:**
```
Manual (C Example)
int* a = malloc(sizeof(int));
*a = 10;
free(a);

Automatic (Python)
x = 42   # Automatically managed
```

**Related Concepts:**
* Garbage Collection
* Smart Pointers
* Heap and Stack Memory

[Automatic and Manual Memory Allocation Info](https://en.wikipedia.org/wiki/Manual_memory_management)

# Smart Pointers (C++ Specific)

**Definition:**
Smart pointers in C++ are class templates that manage dynamic memory by automatically freeing resources when no longer needed.

**Key Points / Features:**
* Part of C++11 and above.
* Prevent memory leaks.
* Automatically delete objects when they go out of scope.
* Types: unique_ptr, shared_ptr, weak_ptr.

**Example Code (C++):**
```
#include <memory>

std::unique_ptr<int> p = std::make_unique<int>(10);
```

**Related Concepts:**
* RAII (Resource Acquisition Is Initialization)
* Manual Memory Management
* Shared Ownership Models

[Smart Pointers Info](https://www.geeksforgeeks.org/cpp/smart-pointers-cpp)
