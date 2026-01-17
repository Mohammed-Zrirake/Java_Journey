#Java #EffectiveJava #BestPractice #Enums

An enumerated type is a type whose legal values consist of a fixed set of constants. Before `enum` types were added, the common pattern was to use `int` constants.

---

## The Problem: The `int` Enum Pattern

This technique has many shortcomings.
```java
// The int enum pattern - severely deficient!
public static final int APPLE_FUJI = 0;
public static final int APPLE_PIPPIN = 1;
public static final int APPLE_GRANNY_SMITH = 2;

public static final int ORANGE_NAVEL = 0;
public static final int ORANGE_TEMPLE = 1;
public static final int ORANGE_BLOOD = 2;
```

-   **No Type Safety:** The compiler won't complain if you pass an apple to a method that expects an orange, or if you compare apples to oranges with `==`.
-   **No Namespace:** Prefixes (`APPLE_`, `ORANGE_`) are required to prevent name clashes.
-   **Brittleness:** The `int` values are compiled into clients. If a constant's value changes, clients must be recompiled, or their behavior will be incorrect.
-   **Poor Readability:** Printing a constant reveals only a number, which is not helpful for debugging.
-   **No Iteration:** There is no easy way to iterate over all constants in a group or to get the size of the group.

A variant using `String` constants is even less desirable, as it can lead to performance problems from string comparisons and runtime bugs from typographical errors in hard-coded strings.

---

## The Solution: The `enum` Type

Java provides the `enum` type, which avoids all the shortcomings of the `int` and `string` enum patterns.
```java
public enum Apple { FUJI, PIPPIN, GRANNY_SMITH }
public enum Orange { NAVEL, TEMPLE, BLOOD }
```

### The Power of Java `enum`s
Java's `enum` types are full-fledged classes. They are classes that export one instance for each enumeration constant via a `public static final` field.
-   They are effectively `final` as they have no accessible constructors.
-   They are **instance-controlled**; no instances can exist besides the declared constants. They are a generalization of singletons.
-   **Compile-Time Type Safety:** An `enum` type guarantees that any non-null object reference is one of the valid values. You cannot assign or compare enums of different types.
-   **Namespace:** Each enum type has its own namespace.
-   **Robustness:** Constant values are not compiled into clients. You can add or reorder constants without recompiling clients.
-   **Readability:** The `toString` method returns the declared name of each constant, enabling easy printing.
-   **Rich Feature Set:** `enum` types provide high-quality implementations of all `Object` methods, and they implement `Comparable` and `Serializable`.

### Associating Data and Behavior
You can add arbitrary methods and fields to an `enum` type. To associate data with constants, declare instance fields and a constructor. All fields should be `final`.
```java
// Enum type with data and behavior
public enum Planet {
    MERCURY(3.302e+23, 2.439e6),
    VENUS (4.869e+24, 6.052e6),
    // ... other planets
    NEPTUNE(1.024e+26, 2.477e7);

    private final double mass;           // In kilograms
    private final double radius;         // In meters
    private final double surfaceGravity; // In m / s^2

    // Universal gravitational constant in m^3 / kg s^2
    private static final double G = 6.67300E-11;

    // Constructor
    Planet(double mass, double radius) {
        this.mass = mass;
        this.radius = radius;
        surfaceGravity = G * mass / (radius * radius);
    }

    public double mass()           { return mass; }
    public double radius()         { return radius; }
    public double surfaceGravity() { return surfaceGravity; }

    public double surfaceWeight(double mass) {
        return mass * surfaceGravity; // F = ma
    }
}
```
All enums have a static `values()` method that returns an array of its constants in the order they were declared. This makes them easy to iterate over.

---

## Constant-Specific Method Implementations

Sometimes you need to associate fundamentally different behavior with each constant.

**Questionable Approach: `switch` statement**
```java
public enum Operation {
    PLUS, MINUS, TIMES, DIVIDE;
    public double apply(double x, double y) {
        switch(this) {
            case PLUS: return x + y;
            // ... other cases
        }
        throw new AssertionError("Unknown op: " + this);
    }
}
```
This code is fragile. If you add a new enum constant but forget to add a corresponding `case` to the `switch`, it will compile but fail at runtime.

**Preferred Approach: Constant-Specific Method Implementations**
Declare an `abstract` method in the `enum` type and override it with a concrete method for each constant in a constant-specific class body.
```java
// Enum type with constant-specific method implementations
public enum Operation {
    PLUS("+") {
        public double apply(double x, double y) { return x + y; }
    },
    MINUS("-") {
        public double apply(double x, double y) { return x - y; }
    },
    TIMES("*") {
        public double apply(double x, double y) { return x * y; }
    },
    DIVIDE("/") {
        public double apply(double x, double y) { return x / y; }
    };

    private final String symbol;
    Operation(String symbol) { this.symbol = symbol; }

    @Override public String toString() { return symbol; }

    public abstract double apply(double x, double y);
}
```
If you add a new constant, the compiler will force you to provide an `apply` method, preventing runtime errors.

If you override `toString`, consider writing a `fromString` method to translate the custom string representation back to the corresponding enum.
```java
// Implementing a fromString method on an enum type
private static final Map<String, Operation> stringToEnum =
    Stream.of(values()).collect(toMap(Object::toString, e -> e));

public static Optional<Operation> fromString(String symbol) {
    return Optional.ofNullable(stringToEnum.get(symbol));
}
```
> [!note]
> Enum constructors are not permitted to access the enum's static fields (except constant variables) because they have not yet been initialized when the constructor runs.

### Sharing Code with the Strategy Enum Pattern
A disadvantage of constant-specific methods is that they make it harder to share code among constants. A `switch` statement can be concise but is dangerous from a maintenance perspective. A better way to share code for some, but not all, constants is the **strategy enum pattern**.

The idea is to move the varying behavior into a private nested `enum` (the strategy) and pass an instance of this strategy enum to the constructor of the main `enum`. The main `enum` then delegates the behavior calculation to the strategy enum.
```java
// The strategy enum pattern
enum PayrollDay {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY,
    SATURDAY(PayType.WEEKEND), SUNDAY(PayType.WEEKEND);

    private final PayType payType;
    PayrollDay(PayType payType) { this.payType = payType; }
    PayrollDay() { this(PayType.WEEKDAY); } // Default

    int pay(int minutesWorked, int payRate) {
        return payType.pay(minutesWorked, payRate);
    }

    // The strategy enum type
    private enum PayType {
        WEEKDAY {
            int overtimePay(int mins, int payRate) { /* ... */ }
        },
        WEEKEND {
            int overtimePay(int mins, int payRate) { /* ... */ }
        };

        abstract int overtimePay(int mins, int payRate);
        // ... common pay calculation logic
    }
}
```
This pattern is safer and more flexible than a `switch` statement.

---

## When to Use `switch` on Enums

`switch` statements on enums are good for **augmenting** an enum type with constant-specific behavior, especially when the enum is not under your control or the method doesn't belong in the enum type itself.
```java
// Switch on an enum to simulate a missing method
public static Operation inverse(Operation op) {
    switch(op) {
        case PLUS: return Operation.MINUS;
        // ...
        default: throw new AssertionError("Unknown op: " + op);
    }
}
```

---

## Conclusion

Use `enum`s any time you need a set of constants whose members are known at compile time. This includes natural enumerated types (days of the week, planets) and any other fixed set (menu choices, operation codes).

The advantages of `enum` types over `int` constants are compelling: they are more readable, safer, and more powerful. Many enums are simple collections of constants, but others benefit from associated data and methods. For associating multiple behaviors, prefer constant-specific methods or the strategy enum pattern to `switch` statements.