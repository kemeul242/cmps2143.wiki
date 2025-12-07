# Testing in OOP (Unit Testing, TDD)

**Definition:**
Testing verifies correctness; Unit Testing tests individual units; TDD builds software by writing tests first.

**Key Points:**
* Each class/method has isolated tests.
* TDD cycle: Red → Green → Refactor.
* Frameworks: unittest, pytest (Python).

**Example Code:**
```
import unittest

class Calculator:
    def add(self, a, b): return a + b

class TestCalculator(unittest.TestCase):
    def test_add(self):
        calc = Calculator()
        self.assertEqual(calc.add(2, 3), 5)

unittest.main()
```

**Related Concepts:**
* Regression testing
* Mocking

[Testing in OOP Info](https://www.geeksforgeeks.org/software-testing/unit-testing-software-testing)

# Multithreading (Concurrency, Parallelism, Thread Safety)

**Definition:**
Multithreading allows concurrent execution of tasks within a program.

**Key Points:**
* Concurrency = managing multiple tasks.
* Parallelism = executing tasks simultaneously.
* Shared resources require locks for thread safety.
* Python uses GIL but enables I/O concurrency.

Example Code:
```
import threading

class Worker(threading.Thread):
    def run(self):
        print("Running in thread")

t = Worker()
t.start()
t.join()
```
**Related Concepts:**
* Race conditions
* Deadlocks
* Mutex/Locks

[Multithreading Info](https://jenkov.com/tutorials/java-concurrency/index.html)