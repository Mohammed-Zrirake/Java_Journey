#CoreConcept #Java #OOP #Object #VariableScope

>  This note covers the mechanics of object creation in Java, how reference variables work, the rules of variable scope and shadowing (introducing the `this` keyword), local variable type inference (`var`), and how to create constants with `final`.

---

## 1. 🐾 Object Instantiation and References

An **object** is a concrete instance of a class, created in memory using the `new` operator. A **reference variable** is like a remote control that points to the object's location in memory.

```java
// 1. `new Product()` allocates memory for a new Product object.
// 2. `p1` is the reference variable that "points" to this new object.
Product p1 = new Product();
```
-   An object with no reference variable pointing to it becomes inaccessible and is eventually garbage collected.

### 🔗 Multiple References to a Single Object

You can have multiple reference variables pointing to the exact same object in memory.

```java
Product p2 = new Product();
p2.setName("Coffee");

Product p3 = p2; // p3 now points to the SAME object as p2.

p3.setName("Tea"); // Modifying the object via p3...

System.out.println(p2.getName()); // Output: Tea ...also changes what p2 sees!
```

---

## 2. 🛡️ Encapsulation and Access

It is a core OOP principle to hide an object's internal state.

-   **Instance variables** are typically marked as `private` to prevent direct external access.
    -   `p1.name = "Tea";` // This would cause a **compile error** if `name` is private.
-   **Getter and Setter methods** (`getName()`, `setName()`) provide controlled, public access to these private fields. This allows you to add validation or other logic that is applied consistently whenever the data is accessed or modified.

---

## 3. 🗺️ Variable Scope and Shadowing (`this` keyword)

### Scope

-   **Instance Variables:** Belong to an object instance. They are declared directly inside a class and are visible throughout the entire class.
-   **Local Variables:** Exist only within a specific method or code block (`{}`). They must be initialized before use.
-   **Method Parameters:** Are effectively local variables to their method.

### Shadowing and the `this` keyword

> If a local variable or method parameter has the **same name** as an instance variable, it **"shadows"** the instance variable. Inside that method, the name will refer to the local variable by default.

To resolve this ambiguity, you use the **`this`** keyword. `this` is a reference to the **current object instance**.

**💡 Example:**
```java
public class Product {
    private String name; // Instance variable

    // The 'name' parameter shadows the 'name' instance variable.
    public void setName(String name) { 
        // this.name refers to the instance variable.
        // name refers to the method parameter.
        this.name = name; 
    }
}
```

---

## 4. `var`: Local Variable Type Inference

> Introduced in modern Java, `var` allows the compiler to **infer** the type of a local variable from its initializer.

```java
// Instead of this:
String message = "Hello, Java!";
// You can write this:
var message = "Hello, Java!"; // Compiler infers type as String
```
-   **Usage:** It can only be used for local variables inside methods, in `for` loops, etc. It cannot be used for instance variables or method parameters.
-   **Restrictions:**
    -   You **must** initialize a `var` variable on the same line it is declared.
    -   The variable's type is still static and **cannot change**.
-   **Readability:** Overuse of `var` can sometimes make code harder to read, as the type is not immediately obvious. It's best used when the type is clear from the context (e.g., `var product = new Product();`).

---

## 5. 🧊 Constants (`final` keyword)

> The `final` keyword declares a variable as a **constant**. Once it has been assigned a value, it **cannot be changed**.

### Local Constants
```java
final double PI = 3.14159;
// PI = 3.14; // This would cause a COMPILE ERROR.
```

### Instance Constants
An instance constant must be initialized exactly once. This can be done either:
1.  At the point of declaration.
2.  Within **every** constructor of the class.

```java
public class Circle {
    // An instance constant, must be initialized by the constructor.
    private final double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
}
```

### `final` Method Parameters

You can also declare a method parameter as `final` to prevent it from being accidentally reassigned inside the method.
```java
public void calculate(final int rate) {
    // rate = 5; // COMPILE ERROR: Cannot reassign a final parameter.
}
```