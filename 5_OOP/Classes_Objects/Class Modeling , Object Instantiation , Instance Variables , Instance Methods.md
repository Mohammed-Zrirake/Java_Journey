#CoreConcept #Java #OOP #ClassDesign #UML

> This note covers the fundamentals of designing and implementing classes in Java. We'll explore how to model business problems, the structure of a class, how to create objects (instances), and the difference between instance variables and methods.

---

## 1. 🗺️ From Business Problem to Software Design

Before writing code, we need a plan. The goal is to model a real-world or business problem using classes, which define the variables (data) and methods (behavior) of the objects in our system.

### Unified Modeling Language (UML)

> UML is a standardized graphical language used to create visual representations of software design. It helps bridge the gap between business requirements and the final code.

-   **Purpose:** To facilitate clear communication between analysts, designers, developers, and stakeholders by visualizing the system's structure and behavior.
-   **Common UML Diagrams:**
    -   **Use Case Diagrams:** Show interactions between users (actors) and the system.
    -   **Class Diagrams:** Represent classes, their attributes, methods, and relationships.
    -   **Activity Diagrams:** Illustrate the flow of operations and decisions.
    -   **Sequence Diagrams:** Show the order of method calls and interactions between objects over time.

---

## 2. 📝 The Structure of a Java Class

A class definition in a `.java` file has a standard structure.

```java
// 1. Package Declaration: Helps organize classes into namespaces.
package demo.shop;

// 2. Imports: Bring external classes (like BigDecimal) into scope.
import java.math.BigDecimal;

// 3. Class Declaration: Defines the class with an access modifier.
public class Product {
    
    // 4. Class Body: Contains variables (fields) and methods.
    
    // Instance Variable
    private BigDecimal price;

    // Instance Method (Getter)
    public BigDecimal getPrice() {
        return price;
    }

    // Instance Method (Setter)
    public void setPrice(BigDecimal price) {
        this.price = price;
    }
}
```

---

## 3. 🐾 Creating and Using Objects (Instantiation)

> An **object** is a concrete instance of a class, created in memory using the `new` keyword. A variable doesn't hold the object itself, but a **reference** (or pointer) to the object's location in memory.

```java
// 'p1' is a variable that holds a reference to a new Product object in memory.
Product p1 = new Product();
```

### Accessing Members

The **dot (`.`) operator** is used to access the methods and public properties of an object.

```java
// Use the setter method to change the object's internal state.
p1.setPrice(new BigDecimal("10.99"));

// Use the getter method to retrieve the object's state.
BigDecimal price = p1.getPrice();
```

---

## 4. 📋 Instance Variables (State)

> Instance variables store the unique state or information for each individual object. They "belong" to the instance.

-   They can be primitive types (`int`, `boolean`) or object references (`String`, `BigDecimal`).
-   They are declared with an access modifier, a type, and a name.
-   Using the `private` access modifier is a core part of [[🛡️ Access Modifiers and Encapsulation|Encapsulation]].

### Default Initialization Values

If you don't explicitly initialize an instance variable, Java gives it a default value:
-   `byte`, `short`, `int`, `long` → `0`
-   `float`, `double` → `0.0`
-   `boolean` → `false`
-   `char` → `'\u0000'`
-   All object references (`String`, `BigDecimal`, etc.) → `null`

---

## 5. 🏃 Instance Methods (Behavior)

> Instance methods define the actions or behaviors that an object can perform. They operate on the instance variables of the object.

### Anatomy of a Method

```java
public BigDecimal getPrice() {
    return price;
}
```
1.  **Access Modifier:** `public`, `private`, etc.
2.  **Return Type:** The type of data the method will return (or `void` if it returns nothing).
3.  **Method Name:** A descriptive name, typically a verb (e.g., `calculateTax`, `printReport`).
4.  **Parameters:** A comma-separated list of inputs the method requires (or `()` if none).
5.  **Method Body:** The code to be executed, enclosed in curly braces `{}`.

### Returning Values

-   A method with a non-`void` return type **must** end with a `return` statement that provides a value of the specified type.
-   A `void` method can use `return;` to exit early.