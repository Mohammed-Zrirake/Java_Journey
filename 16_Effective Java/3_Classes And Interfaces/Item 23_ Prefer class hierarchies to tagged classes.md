#Java #EffectiveJava #BestPractice #API_Design #ClassHierarchies #TaggedClasses

A **tagged class** is a class whose instances can come in two or more "flavors," with a tag field indicating which flavor an instance represents. This pattern is vastly inferior to a class hierarchy.

---

## The Problem: Tagged Classes

Consider a class capable of representing either a circle or a rectangle.

**Incorrect Example - Tagged Class:**
```java
// Tagged class - vastly inferior to a class hierarchy!
class Figure {
    enum Shape { RECTANGLE, CIRCLE };

    // Tag field - the shape of this figure
    final Shape shape;

    // These fields are used only if shape is RECTANGLE
    double length;
    double width;

    // This field is used only if shape is CIRCLE
    double radius;

    // Constructor for circle
    Figure(double radius) {
        shape = Shape.CIRCLE;
        this.radius = radius;
    }

    // Constructor for rectangle
    Figure(double length, double width) {
        shape = Shape.RECTANGLE;
        this.length = length;
        this.width = width;
    }

    double area() {
        switch(shape) {
            case RECTANGLE:
                return length * width;
            case CIRCLE:
                return Math.PI * (radius * radius);
            default:
                throw new AssertionError(shape);
        }
    }
}
```

### Shortcomings of Tagged Classes
-   **Boilerplate:** They are cluttered with `enum` declarations, tag fields, and `switch` statements.
-   **Poor Readability:** Multiple implementations are jumbled together in a single class.
-   **Increased Memory Footprint:** Instances are burdened with irrelevant fields belonging to other flavors.
-   **Fragile Construction:** Constructors must manually set the tag field and initialize the correct data fields with no help from the compiler. Initializing the wrong fields leads to runtime failures.
-   **Inextensible:** You cannot add a new flavor to a tagged class unless you can modify its source file.
-   **Error-Prone Maintenance:** If you add a flavor, you must remember to add a `case` to every `switch` statement, or the program will fail at runtime.
-   **Weak Typing:** The data type of an instance gives no clue as to its flavor.

In short, tagged classes are verbose, error-prone, and inefficient. They are a pallid imitation of a class hierarchy.

---

## The Solution: Class Hierarchies

Object-oriented languages like Java offer a far better alternative: **subtyping**.

### How to Transform a Tagged Class into a Hierarchy
1.  Define an `abstract` class that is the root of the hierarchy. It should contain an `abstract` method for each method in the tagged class whose behavior depends on the tag value. Any flavor-independent methods or fields should also be placed in this root class.
2.  Define a concrete `subclass` of the root for each flavor of the original tagged class.
3.  Include in each subclass the data fields particular to its flavor.
4.  Include in each subclass the appropriate implementation for each `abstract` method in the root class.

**Correct Example - Class Hierarchy:**
```java
// Class hierarchy replacement for a tagged class
abstract class Figure {
    abstract double area();
}

class Circle extends Figure {
    final double radius;

    Circle(double radius) { this.radius = radius; }

    @Override double area() { return Math.PI * (radius * radius); }
}

class Rectangle extends Figure {
    final double length;
    final double width;

    Rectangle(double length, double width) {
        this.length = length;
        this.width = width;
    }

    @Override double area() { return length * width; }
}
```

### Advantages of Class Hierarchies
-   **Simplicity and Clarity:** The code is simple and clear, with none of the boilerplate of the tagged class.
-   **Separation of Implementations:** The implementation for each flavor is in its own class, unencumbered by irrelevant data fields.
-   **Compile-Time Safety:** The compiler ensures that each subclass's constructor initializes its data fields and that each class implements all abstract methods, eliminating the possibility of runtime failures from missing `switch` cases.
-   **Extensibility:** The hierarchy can be extended independently by multiple programmers without access to the root class's source code.
-   **Strong Typing:** There is a separate data type associated with each flavor, allowing programmers to indicate and restrict variables to a particular flavor.
-   **Reflects Natural Relationships:** Class hierarchies can reflect natural hierarchical relationships among types. For example, a `Square` class can naturally extend `Rectangle`.
    ```java
    class Square extends Rectangle {
        Square(double side) {
            super(side, side);
        }
    }
    ```

---

## Conclusion

Tagged classes are seldom appropriate. If you are tempted to write a class with an explicit tag field, consider if the tag could be eliminated and the class replaced by a hierarchy. When you encounter an existing tagged class, consider refactoring it into a class hierarchy.