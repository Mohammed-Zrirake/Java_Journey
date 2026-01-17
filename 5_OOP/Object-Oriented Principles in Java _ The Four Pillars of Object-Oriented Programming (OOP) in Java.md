#CoreConcept #Java #OOP #SoftwareEngineering

> Object-Oriented Programming (OOP) is a paradigm for structuring software around objects rather than actions. Its four pillars are **Abstraction** (hiding complexity), **Encapsulation** (protecting data), **Inheritance** (reusing code), and **Polymorphism** (enabling multiple forms).

---

## 1. Abstraction

> Abstraction is the process of simplifying complex systems by breaking them down into essential characteristics while ignoring unnecessary details. In Java, this is achieved through **abstract classes** and **interfaces**.

This allows programmers to focus on what an object does instead of how it does it. The specific implementation details are left to the concrete subclasses.

**Example:**
The `Animal` class defines the concept that an animal can `makeSound()`, but doesn't specify *what* sound. The `Dog` class provides the concrete implementation.

```java
abstract class Animal {
    // An abstract method has no body; it must be implemented by subclasses.
    abstract void makeSound();
}

class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Bark");
    }
}
```

---

## 2. Encapsulation

> Encapsulation is the principle of restricting direct access to an object's internal data and allowing modifications only through controlled, public methods (getters and setters).

This is achieved using access modifiers (`private`, `protected`, `public`) to protect data from unintended outside interference, which enhances security and code maintainability.

**Example:**
The `model` field is `private`, so it can only be accessed or modified via the public `getModel()` and `setModel()` methods.

```java
class Car {
    private String model;

    // Getter method to read the private data
    public String getModel() {
        return model;
    }

    // Setter method to modify the private data
    public void setModel(String model) {
        this.model = model;
    }
}
```

---

## 3. Inheritance

> Inheritance is a mechanism that allows one class (a **subclass** or child) to acquire the properties and behaviors (fields and methods) of another class (a **superclass** or parent).

This promotes code reuse and creates a logical, hierarchical relationship between classes. It is implemented using the `extends` keyword.

**Example:**
The `Car` class inherits the `move()` method from the `Vehicle` class and adds its own specific `honk()` method.

```java
class Vehicle {
    void move() {
        System.out.println("Vehicle is moving");
    }
}

class Car extends Vehicle {
    void honk() {
        System.out.println("Car is honking");
    }
}
```

### Rules of Inheritance

-   A subclass inherits all non-private attributes and methods from its parent.
-   A subclass cannot inherit only a part of a parent class—it inherits everything it has access to.
-   A subclass can introduce additional, more specific methods and attributes.

---

## 4. Polymorphism

> Polymorphism, meaning "many forms," is the ability of an object to take on many forms. It allows a single interface (like a method name) to be used for different data types or classes.

This enhances flexibility and scalability. It is implemented in Java primarily through method overriding and method overloading.

### Method Overriding (Runtime Polymorphism)

A subclass provides a specific implementation for a method that is already defined in its superclass.

**Example:**
Both `Animal` and `Cat` have a `makeSound()` method. When called on a `Cat` object, the more specific version is executed.

```java
class Animal {
    void makeSound() {
        System.out.println("Some sound");
    }
}

class Cat extends Animal {
    @Override // Annotation indicates this method overrides a parent method
    void makeSound() {
        System.out.println("Meow");
    }
}
```

### Method Overloading (Compile-time Polymorphism)

Multiple methods in the same class have the same name but different parameters (different number of arguments, or different types of arguments).

**Example:**
The `add()` method is overloaded to work with both `int` and `double` types.

```java
class MathUtils {
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```