#CoreConcept #Java #OOP #Inheritance #Polymorphism #Casting

>  When you create an object of a subclass (e.g., `new Food()`), memory is allocated for the entire inheritance chain (`Object` + `Product` + `Food`). The **type of the reference variable** you use to point to that object determines **what parts of the object are visible and accessible**.

---

## 1. 🏗️ Object Instantiation and Memory Allocation

When you use the `new` operator, the JVM allocates a chunk of memory on the [[🧠 Java Memory Allocation|Heap]] for the new object. This memory block contains everything needed for the object to function, including all the parts it inherited.

-   `new Product()` creates an object with a `Product` part and an `Object` part.
-   `new Food()` creates an object with a `Food` part, a `Product` part, and an `Object` part.

The object in memory is a complete, multi-layered entity.

---

## 2. 🖼️ Reference Types and Visibility

An object in memory can be accessed via a reference variable. A child class object can be pointed to by a reference variable of its own type or any of its parent types. The type of this reference variable dictates what you are allowed to see and do with the object.

> [!note] 📖 The Analogy: The Window Metaphor
> Think of the object on the Heap as a multi-story building. The reference variable is the **window** you are looking through to see that building. The size of the window determines how much of the building you can see.
>
> -   **`Food x1 = new Food();`**: This is a **large window**. You can see the `Food` floor, the `Product` floor, and the `Object` foundation.
> -   **`Product x2 = new Food();`**: This is a **medium window**. You can only see the `Product` floor and the `Object` foundation. The `Food` floor is there, but it's above your window's view.
> -   **`Object x3 = new Food();`**: This is a **small window**. You can only see the `Object` foundation. The `Product` and `Food` floors are hidden from view.

---

## 3. ⚙️ Method Accessibility Based on Reference Type

The reference type, not the actual object type, determines which methods you can call at compile time.

> [!tip] 💡 The Key Rule
> You can only call methods that are defined at or above the level of your "window" (the reference type).

**Given this setup:**
```java
Food x1 = new Food();
Product x2 = new Food(); // x2 points to a Food object, but the reference is Product
Object x3 = new Food();   // x3 points to a Food object, but the reference is Object
```

| Method Call | `x1` (Food ref) | `x2` (Product ref) | `x3` (Object ref) |
| :--- | :---: | :---: | :---: |
| `x.toString()` (from `Object`) | ✅ OK | ✅ OK | ✅ OK |
| `x.getName()` (from `Product`) | ✅ OK | ✅ OK | ❌ **Error** |
| `x.getBestBefore()` (from `Food`) | ✅ OK | ❌ **Error**| ❌ **Error**|

Even though `x2` and `x3` *actually* point to a `Food` object that *has* a `getBestBefore()` method, the compiler only sees the `Product` or `Object` reference type, which doesn't have that method.

---

## 4. 🔄 Assigning and Casting References

### Upcasting (Implicit & Always Safe)

Assigning a reference to a variable of a **superclass type** is called upcasting. It's like moving to a smaller window—you see less, but what you see is guaranteed to be there. This is done implicitly and is always safe.

```java
Food x1 = new Food();
Product x2 = x1; // Implicit upcast from Food to Product. Safe.
Object x3 = x2;  // Implicit upcast from Product to Object. Safe.
```

### Downcasting (Explicit & Potentially Unsafe)

Assigning a reference to a variable of a **subclass type** is called downcasting. It's like trying to move to a bigger window. You must do this **explicitly** with a cast `(NewType)`.

> [!danger] 🚨 The Risk of Downcasting
> Downcasting can fail at runtime if the object being pointed to is not *actually* an instance of the target type (or one of its subclasses). This will throw a `ClassCastException`.

**💡 Example:**
```java
Object obj = new Food(); // obj points to a Food object.

// We need to explicitly cast to get back to a more specific type.
Product p = (Product) obj; // OK, because a Food IS-A Product.
Food f = (Food) p;       // OK, because the original object IS-A Food.

// This will compile, but will FAIL at runtime with a ClassCastException.
// The object is a Food, and a Food IS-NOT-A Drink.
Drink d = (Drink) obj; 
```

The compiler warns you about downcasting because it cannot always guarantee it will succeed. It trusts you, the developer, to know what the actual object type is.

> [!summary] The Golden Rule of Casting
> -   You can always cast **up** the inheritance hierarchy (`Food` → `Product`).
> -   You can only cast **down** the hierarchy if the object is *truly* an instance of that target type.
> -   You can **never** cast across sibling branches (`Food` → `Drink`).