#CoreConcept #OOP #Java #SoftwareEngineering

>  [[Classes vs. Objects|Classes]] serve as blueprints to define the **properties** (what an object *is*) and **behaviors** (what an object *can do*). Objects are the instances that hold specific data in those properties and perform those behaviors.

---

## ⚙️ A Blueprint for Data and Actions

A class is a fundamental organizational unit in OOP. Its primary purpose is to bundle together data and the operations that can be performed on that data. This is achieved by defining two key elements:

### 1. 📋 Properties (Attributes / State)
Properties describe the information or data that an object of the class will hold. They represent the state or characteristics of an object.

-   **Analogy:** A blueprint for a dog would specify that every dog *has* a `name`, a `color`, and a `size`. A blueprint for a ball would specify it *has* a `material` and a `diameter`.

### 2. 🏃 Behaviors (Methods / Actions)
Behaviors define what an object of the class can do. They are the actions or operations that can be performed by or on the object, often manipulating its internal properties.

-   **Analogy:** The blueprint for a dog would specify that a dog *can* `fetch()`, `bark()`, and `eat()`. A person object *can* `play()` with a ball object.

---

### 💡 A Simple Java Example

This `Dog` class defines both properties (`name`, `age`) and behaviors (`bark()`, `haveBirthday()`).

```java
// The Dog class defines the blueprint
class Dog {
    // 1. Properties (State)
    String name;
    int age;

    // Constructor to initialize properties
    public Dog(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // 2. Behavior (Action)
    void bark() {
        System.out.println(this.name + " says: Woof!");
    }
    
    // Another behavior that modifies the object's state
    void haveBirthday() {
        this.age++; // Increment the age property
        System.out.println("Happy Birthday! " + this.name + " is now " + this.age + " years old.");
    }
}

public class Main {
    public static void main(String[] args) {
        // Create an object (instance) of the Dog class
        Dog myDog = new Dog("Fido", 3);
        
        // Call its behaviors
        myDog.bark(); // Output: Fido says: Woof!
        myDog.haveBirthday(); // Output: Happy Birthday! Fido is now 4 years old.
    }
}
```