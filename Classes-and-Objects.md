Definition: A Class is a blueprint or template that defines a set of attributes (data) and methods (behavior) for objects.  

Object (Instance): A concrete instantiation of a class; it has its own identity, its own “state” (attribute values), and the behaviors defined by its class. 

Key Points / Features:
Classes define structure (what data) and behavior (what operations). 

Each object has its own copy of instance attributes, so different objects can have different states. 

Objects can interact by calling methods on each other (message passing or method invocation). 

Example Code in Python:
```
class Dog:
    species = "Canine"   # class attribute (shared by all instances)

    def __init__(self, name, age):
        self.name = name       # instance attribute
        self.age = age         # instance attribute

    def speak(self):
        print(f"{self.name} says Woof!")

# Creating objects (instances)
dog1 = Dog("Buddy", 3)
dog2 = Dog("Charlie", 5)

print(dog1.name, dog1.age, dog1.species)  # Buddy 3 Canine
print(dog2.name, dog2.age, dog2.species)  # Charlie 5 Canine
```

https://www.geeksforgeeks.org/python/python-oops-concepts