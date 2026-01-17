#CoreConcept #Java #OOP #Generics #TypeErasure #Wildcard

>  This note covers the advanced mechanics of Java generics. **Type Erasure** is the "how" behind generics, enabling backward compatibility. **Variance** (`covariant` vs. `invariant`) describes how generics interact with inheritance. **Wildcards** (`?`, `? extends`, `? super`) are the tools used to safely manage variance in collections.

---

## 1. ⚙️ Type Erasure: The "How" of Generics

> **Type Erasure** is the mechanism by which the Java compiler implements generics. During compilation, all generic type information is **erased** and replaced with `Object` (or an upper bound). This was done to ensure backward compatibility with pre-Java 5 code.

-   **Generic Class:**

    ```java
    class Box<T> {
        T get() { /* ... */ }
    }
    ```
-   **After Erasure (in the bytecode):**

    ```java
    class Box {
        Object get() { /* ... */ }
    }
    ```

### Automatic Casting

The compiler then inserts **automatic casts** where needed to maintain type safety.
-   **Your Code:**

    ```java
    Box<String> box = new Box<>();
    String content = box.get();
    ```

-   **What the Compiler Generates:**
    ```java
    Box box = new Box(); // Raw type
    String content = (String) box.get(); // Automatic cast inserted
    ```

### Bridge Methods

When a class implements a generic interface, the compiler creates a synthetic **bridge method** to link the type-erased method with the type-specific one.

```java
class MyStringUnaryOperator implements UnaryOperator<String> {
    @Override
    public String apply(String s) { return s; }

    // SYNTHETIC BRIDGE METHOD ADDED BY COMPILER:
    // public Object apply(Object o) {
    //     return apply((String) o);
    // }
}
```

---

## 2. ⚖️ Variance: Arrays vs. Collections

### Arrays are Covariant (Risky)

> **Covariance** means you can assign a subtype array to a supertype array reference. This is allowed but can lead to runtime errors.

```java
// This is legal at compile time
Product[] products = new Food[10];

// This causes a runtime ArrayStoreException, because you can't put a Drink in a Food array.
products[0] = new Drink(); // 💥 RUNTIME ERROR
```

### Collections with Generics are Invariant (Safe)

> **Invariance** means a generic type `List<A>` is **not** a subtype or supertype of `List<B>`, even if `A` is a subtype of `B`.

```java
// This is a COMPILE ERROR, preventing the runtime error seen with arrays.
List<Product> products = new ArrayList<Food>(); // ❌ COMPILE ERROR
```
The compiler prevents this to guarantee type safety.

> [!danger] 🚨 Type Erasure Workaround (Raw Types)
> You can bypass this safety by using raw types, but this is a **very bad practice** and should only be done for legacy compatibility. It defeats the entire purpose of generics.
> ```java
> List<Food> foods = new ArrayList<>();
> List rawList = foods; // Unchecked assignment warning
> List<Product> products = rawList; // Another warning
>
> products.add(new Drink()); // This is now allowed...
>
> Food food = foods.get(0); // ...and causes a ClassCastException here.
> ```

---

## 3. 🃏 Wildcards in Generics: Managing Variance Safely

Wildcards are used to create flexible APIs that can accept generic collections of various (but related) types.

### 1. `?` (Unknown Type Wildcard)

> `List<?>` means "a list of some unknown type." It creates a collection that is effectively read-only.

-   **Can Read:** You can read elements, but you can only be sure they are of type `Object`.
-   **Cannot Write:** You cannot add any elements (except `null`) because the compiler doesn't know what type is safe to add.

```java
List<Product> products = new ArrayList<>();
List<?> unknownList = products; // OK

Product p = (Product) unknownList.get(0); // OK, but requires a cast
// unknownList.add(new Food()); // ❌ COMPILE ERROR
```

### 2. `? extends Type` (Upper Bounded Wildcard)

> `List<? extends Product>` means "a list of `Product` or any subtype of `Product` (like `Food` or `Drink`)." This creates a **covariant, read-only** collection. **PECS:** **P**roducer **E**xtends.

-   **Can Read (as the upper bound):** You can safely read elements as `Product`.
-   **Cannot Write:** You cannot add anything (except `null`) because the compiler doesn't know if the list is a `List<Product>`, `List<Food>`, or `List<Drink>`.

```java
public void processProducts(List<? extends Product> list) {
    for (Product p : list) { // Reading is safe
        System.out.println(p.getName());
    }
    // list.add(new Food()); // ❌ COMPILE ERROR
}
```

### 3. `? super Type` (Lower Bounded Wildcard)

> `List<? super Food>` means "a list of `Food` or any supertype of `Food` (like `Product` or `Object`)." This creates a **contravariant, write-only** collection. **PECS:** **C**onsumer **S**uper.

-   **Can Write:** You can safely add `Food` objects (and any subtype of `Food`) to this list.
-   **Cannot Read (safely):** You can only be sure that you're reading an `Object`, which is rarely useful.

```java
public void addFoodItems(List<? super Food> list) {
    list.add(new Food()); // Writing is safe
    list.add(new Cake()); // A subtype of Food is also safe
    
    // Object o = list.get(0); // This is the only safe read.
}
```

---

> [!summary] Summary of Generic Collection Types
>| Type Syntax | Variance | Readability | Writability | Use Case |
>| :--- | :--- | :--- | :--- | :--- |
>| **`List<Type>`** | Invariant | Can read `Type` | Can write `Type` | General-purpose read/write. |
>| **`List<? extends Type>`**| Covariant | Can read `Type` | ❌ Effectively read-only | For methods that only **read from** a collection. |
>| **`List<? super Type>`** | Contravariant | Reads as `Object`| Can write `Type` | For methods that only **write to** a collection. |
>| **`List` (Raw Type)** | Opt-out | Reads as `Object`| Unsafe writes | ❌ **Avoid.** Only for legacy code. |