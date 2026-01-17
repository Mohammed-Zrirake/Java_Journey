#Java #EffectiveJava #BestPractice #DesignPattern #BuilderPattern #API_Design

Static factories and constructors share a limitation: they do not scale well to a large number of optional parameters. When a class requires many parameters, especially if a high percentage of them are optional, alternative patterns for object creation must be considered.

---

## The Problem: Too Many Parameters

Consider a class representing a nutrition facts label. Such a class might have a few required fields (serving size, servings per container) and more than twenty optional fields (calories, fat, sodium, etc.).

### 1. The Telescoping Constructor Pattern
This is a traditional approach where a constructor is provided with only the required parameters, then another with one optional parameter, and so on, culminating in a constructor with all parameters.

**Example:**
```java
// Telescoping constructor pattern - does not scale well!
public class NutritionFacts {
    private final int servingSize;      // required
    private final int servings;         // required
    private final int calories;         // optional
    private final int fat;              // optional
    private final int sodium;           // optional
    private final int carbohydrate;     // optional

    public NutritionFacts(int servingSize, int servings) {
        this(servingSize, servings, 0);
    }
    public NutritionFacts(int servingSize, int servings, int calories) {
        this(servingSize, servings, calories, 0);
    }
    // ... constructors for fat, sodium ...
    public NutritionFacts(int servingSize, int servings, int calories, int fat, int sodium, int carbohydrate) {
        this.servingSize    = servingSize;
        this.servings       = servings;
        this.calories       = calories;
        this.fat            = fat;
        this.sodium         = sodium;
        this.carbohydrate   = carbohydrate;
    }
}
```
Client code for this pattern is difficult to write and even harder to read. The developer must remember the order and meaning of all parameters, and is often forced to pass default values for parameters they don't care about.
```java
NutritionFacts cocaCola = new NutritionFacts(240, 8, 100, 0, 35, 27);
```
This is particularly error-prone when multiple parameters have the same type, as accidentally reversing two of them will not cause a compile-time error but will lead to runtime bugs.

### 2. The JavaBeans Pattern
This alternative involves a parameterless constructor and a series of setter methods to configure the object after creation.

**Example:**
```java
// JavaBeans Pattern - allows inconsistency, mandates mutability
public class NutritionFacts {
    private int servingSize = -1; // Required
    private int servings = -1;    // Required
    private int calories = 0;
    private int fat = 0;
    private int sodium = 0;
    private int carbohydrate = 0;

    public NutritionFacts() { }
    // Setters
    public void setServingSize(int val) { servingSize = val; }
    public void setServings(int val)    { servings = val; }
    // ... other setters ...
}
```
While this is easier to write and read, it has serious disadvantages:
-   **Inconsistency:** The object's construction is split across multiple calls, meaning the object may be in an inconsistent state partway through its construction.
-   **Mutability:** This pattern precludes the possibility of making the class immutable, which requires extra effort to ensure thread safety.
A variant involving a `freeze()` method to enforce consistency is unwieldy and rarely used.

---

## The Solution: The Builder Pattern

The Builder pattern combines the safety of the telescoping constructor with the readability of the JavaBeans pattern. Instead of creating the object directly, the client uses a `Builder` object to construct it.

1.  The client calls a constructor (or static factory) with all required parameters to get a `Builder` object.
2.  The client calls setter-like methods on the builder to set each optional parameter. These methods typically return the builder itself to allow for method chaining (a fluent API).
3.  The client calls a final `build()` method to generate the immutable object.

The builder is typically a `static` member class of the class it builds.

**Example:**
```java
// Builder Pattern
public class NutritionFacts {
    private final int servingSize;
    private final int servings;
    private final int calories;
    private final int fat;
    private final int sodium;
    private final int carbohydrate;

    public static class Builder {
        // Required parameters
        private final int servingSize;
        private final int servings;

        // Optional parameters - initialized to default values
        private int calories      = 0;
        private int fat           = 0;
        private int sodium        = 0;
        private int carbohydrate  = 0;

        public Builder(int servingSize, int servings) {
            this.servingSize = servingSize;
            this.servings = servings;
        }

        public Builder calories(int val)     { calories = val; return this; }
        public Builder fat(int val)          { fat = val; return this; }
        public Builder sodium(int val)       { sodium = val; return this; }
        public Builder carbohydrate(int val) { carbohydrate = val; return this; }

        public NutritionFacts build() {
            return new NutritionFacts(this);
        }
    }

    private NutritionFacts(Builder builder) {
        servingSize   = builder.servingSize;
        servings      = builder.servings;
        calories      = builder.calories;
        fat           = builder.fat;
        sodium        = builder.sodium;
        carbohydrate  = builder.carbohydrate;
    }
}
```
The `NutritionFacts` class is immutable, with all parameter defaults in one place. The client code is easy to write and, more importantly, easy to read, simulating named optional parameters.
```java
NutritionFacts cocaCola = new NutritionFacts.Builder(240, 8)
    .calories(100).sodium(35).carbohydrate(27).build();
```
For robustness, validity checks should be performed in the builder's constructor and methods for individual parameters, and in the main class's private constructor for invariants involving multiple parameters.

### Builder Pattern for Class Hierarchies
The Builder pattern is well-suited to class hierarchies. Use a parallel hierarchy of builders, with abstract classes having abstract builders and concrete classes having concrete builders.

This is achieved using a recursive type parameter and an abstract `self()` method, known as the **simulated self-type idiom**, to allow for method chaining in subclasses without casting.

**Abstract Pizza and Builder:**
```java
public abstract class Pizza {
    public enum Topping { HAM, MUSHROOM, ONION, PEPPER, SAUSAGE }
    final Set<Topping> toppings;

    abstract static class Builder<T extends Builder<T>> {
        EnumSet<Topping> toppings = EnumSet.noneOf(Topping.class);
        public T addTopping(Topping topping) {
            toppings.add(Objects.requireNonNull(topping));
            return self();
        }
        abstract Pizza build();
        protected abstract T self();
    }
    Pizza(Builder<?> builder) {
        toppings = builder.toppings.clone();
    }
}
```

**Concrete Subclasses and Builders:**
```java
public class NyPizza extends Pizza {
    public enum Size { SMALL, MEDIUM, LARGE }
    private final Size size;

    public static class Builder extends Pizza.Builder<Builder> {
        private final Size size;
        public Builder(Size size) { this.size = Objects.requireNonNull(size); }
        @Override public NyPizza build() { return new NyPizza(this); }
        @Override protected Builder self() { return this; }
    }
    private NyPizza(Builder builder) { super(builder); size = builder.size; }
}

public class Calzone extends Pizza {
    private final boolean sauceInside;

    public static class Builder extends Pizza.Builder<Builder> {
        private boolean sauceInside = false; // Default
        public Builder sauceInside() { sauceInside = true; return this; }
        @Override public Calzone build() { return new Calzone(this); }
        @Override protected Builder self() { return this; }
    }
    private Calzone(Builder builder) { super(builder); sauceInside = builder.sauceInside; }
}
```
The `build` method in each subclass's builder uses **covariant return typing**, where it is declared to return the specific subclass (`NyPizza`, `Calzone`), allowing clients to use these builders without casting.
```java
NyPizza pizza = new NyPizza.Builder(Size.SMALL).addTopping(Topping.SAUSAGE).build();
Calzone calzone = new Calzone.Builder().addTopping(Topping.HAM).sauceInside().build();
```

---

## Advantages and Disadvantages of the Builder Pattern

### ✔️ Advantages
-   **Flexibility:** A single builder can be used repeatedly to build multiple objects, and its parameters can be tweaked between `build()` calls.
-   **Automatic Fields:** A builder can fill in some fields automatically, like a serial number.
-   **Multiple Varargs:** A builder can have multiple varargs parameters, as each is specified in its own method.

### ❌ Disadvantages
-   **Creation Cost:** You must create the builder before creating the object, which could be a problem in highly performance-critical situations, though this is unlikely to be noticeable in practice.
-   **Verbosity:** The Builder pattern is more verbose than the telescoping constructor pattern. It should be used only when there are enough parameters to make it worthwhile (e.g., four or more).

---

## Conclusion

The Builder pattern is a good choice when designing classes whose constructors or static factories would have more than a handful of parameters, especially if many are optional or of identical type. Client code is much easier to read and write with builders than with telescoping constructors, and builders are much safer than JavaBeans.

Because it can be disruptive to switch from constructors to a builder later in a class's lifecycle, it is often better to **start with a builder in the first place** if you anticipate the class may require more parameters in the future.