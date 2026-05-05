# OBJECT-ORIENTED PROGRAMMING IN PYTHON

### A Python OOP Conceptual & Implementation Guide

--- 

## 1. Abstract

Object-Oriented Programming (OOP) is a programming paradigm that structures software around objects, which combine data and behavior. Python provides strong support for OOP, enabling developers to build scalable, modular, and reusable systems. This document explains OOP concepts with structured theory and practical Python implementations.

---

## 2. Introduction

Software systems today are complex and require maintainable architecture. OOP solves this problem by organizing code into:

* Classes (blueprints)
* Objects (instances)

It is based on four pillars:

* Encapsulation
* Abstraction
* Inheritance
* Polymorphism

---

## 3. Classes and Objects

* A class is a blueprint or template used to create objects. It defines the properties and behavior of objects.
* An object is an instance of a class. It represents a real entity created using the class.

### Example

```python
class Car:
    def __init__(self, brand: str, speed: int):
        self.brand = brand
        self.speed = speed

    def display(self):
        print(f"{self.brand} runs at {self.speed} km/h")
```

### Object Creation

```python
car1 = Car("Toyota", 120)
car2 = Car("BMW", 180)

car1.display()
car2.display()
```

---

## 4. Encapsulation

Encapsulation is the process of wrapping data (variables) and methods (functions) together into a single unit (class) and restricting direct access to some of the data.

It helps protect data from outside interference and misuse.

### Example

```python
class BankAccount:
    def __init__(self, balance: float):
        self.__balance = balance  # private variable

    def deposit(self, amount: float):
        self.__balance += amount

    def withdraw(self, amount: float):
        if amount <= self.__balance:
            self.__balance -= amount

    def get_balance(self):
        return self.__balance
```

### Object Creation

```python
account = BankAccount(1000)
account.deposit(500)
account.withdraw(200)

print("Balance:", account.get_balance())
```

---

## 5. Inheritance

Inheritance is an Object-Oriented Programming concept where a new class (child class) acquires the properties and methods of an existing class (parent class).

It helps in reusing code and extending functionality without rewriting existing code.

### Types of Inheritance in Python

#### 1. Single Inheritance

One child class inherits from one parent class.

```python
class Animal:
    def speak(self):
        print("Animal speaks")

class Dog(Animal):
    pass

d = Dog()
d.speak()
```

#### 2. Multiple Inheritance

One child class inherits from more than one parent class.

```python
class Father:
    def skills(self):
        print("Father: Driving")

class Mother:
    def skills(self):
        print("Mother: Cooking")

class Child(Father, Mother):
    pass

c = Child()
c.skills()
```

#### 3. Multilevel Inheritance

A child class inherits from another child class (chain structure).

```python
class Grandparent:
    def land(self):
        print("Grandparent property")

class Parent(Grandparent):
    def house(self):
        print("Parent house")

class Child(Parent):
    pass

c = Child()
c.land()
c.house()
```

#### 4. Hierarchical Inheritance

Multiple child classes inherit from the same parent class.

```python
class Animal:
    def eat(self):
        print("Eating...")

class Dog(Animal):
    pass

class Cat(Animal):
    pass

d = Dog()
c = Cat()

d.eat()
c.eat()
```

#### 5. Hybrid Inheritance

Combination of two or more types of inheritance.

```python
class A:
    def showA(self):
        print("Class A")

class B(A):
    def showB(self):
        print("Class B")

class C(A):
    def showC(self):
        print("Class C")

class D(B, C):
    pass

d = D()
d.showA()
d.showB()
d.showC()
```

---

## 6. Polymorphism

Polymorphism is an Object-Oriented Programming (OOP) concept in which a single method, function, or operator can behave differently.

### Example

```python
class Bird:
    def sound(self):
        print("Bird chirps")

class Cat:
    def sound(self):
        print("Cat meows")
```

### Object Creation

```python
bird = Bird()
cat = Cat()

def make_sound(animal):
    animal.sound()

make_sound(bird)
make_sound(cat)
```

---

## 7. Abstraction

Abstraction is an Object-Oriented Programming (OOP) concept that hides the internal implementation details of a system and shows only the essential features to the user.

### Example

```python
from abc import ABC, abstractmethod

class Shape(ABC):

    @abstractmethod
    def area(self):
        pass
```

### Implementation

```python
class Rectangle(Shape):
    def __init__(self, w: float, h: float):
        self.w = w
        self.h = h

    def area(self):
        return self.w * self.h
```

### Object Creation

```python
rect = Rectangle(10, 5)
print("Area:", rect.area())
```

---

## 8. Advantages of OOP

* Code reusability
* Easy maintenance
* Better modularity
* Real-world modeling
* Scalable architecture

---

## 9. Conclusion

Object-Oriented Programming in Python provides a structured way to design software using real-world modeling. By applying encapsulation, inheritance, polymorphism, and abstraction, developers can build maintainable and scalable systems. Python’s simplicity makes it one of the best languages for implementing OOP concepts effectively.

---

## 10. References

### 1. Python Documentation

- Python Classes Tutorial  
  https://docs.python.org/3/tutorial/classes.html  

### 2. W3Schools

- Python Classes and Objects  
  https://www.w3schools.com/python/python_classes.asp  

### 3. GeeksforGeeks

- Python OOP Concepts  
  https://www.geeksforgeeks.org/python/python-oops-concepts/  

- Python Classes and Objects  
  https://www.geeksforgeeks.org/python/python-classes-and-objects/  


