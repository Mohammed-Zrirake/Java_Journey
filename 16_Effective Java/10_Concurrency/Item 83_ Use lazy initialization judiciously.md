#Java #EffectiveJava #BestPractice #Performance #Optimization #LazyInitialization #Concurrency

**Lazy initialization** is the act of delaying the initialization of a field until its value is first needed. If the value is never needed, the field is never initialized. This technique is applicable to both static and instance fields.

While lazy initialization is primarily an optimization, it can also be used to break harmful circularities in class and instance initialization.

---

## The Trade-Offs of Lazy Initialization

Lazy initialization is a double-edged sword.
-   It **decreases** the cost of initializing a class or creating an instance.
-   It **increases** the cost of accessing the lazily initialized field.

Depending on how many fields eventually require initialization, how expensive initialization is, and how often each field is accessed, lazy initialization can actually harm performance.

> [!tip]
> As with most optimizations, the best advice is "don't do it unless you need to" (Item 67). The only way to know for sure if it is worthwhile is to measure the performance of the class with and without it.

If a field is accessed only on a fraction of instances and is costly to initialize, lazy initialization may be beneficial.

> [!important]
> In the presence of multiple threads, lazy initialization is tricky. If two or more threads share a lazily initialized field, some form of synchronization is critical to prevent severe bugs (Item 78). All techniques discussed here are thread-safe.

---

## Initialization Techniques

### 1. Normal Initialization (Preferred)
Under most circumstances, normal (eager) initialization is preferable to lazy initialization.

**Normal initialization of an instance field:**
```java
private final FieldType field = computeFieldValue();
```
The `final` modifier is used to ensure immutability where possible. The same idiom applies to static fields, with the addition of the `static` modifier.

### 2. Lazy Initialization with a Synchronized Accessor
If you must use lazy initialization to break an initialization circularity, a synchronized accessor is the simplest and clearest alternative.

**Lazy initialization of an instance field:**
```java
private FieldType field;

private synchronized FieldType getField() {
    if (field == null)
        field = computeFieldValue();
    return field;
}
```
This idiom applies equally to static fields by adding the `static` modifier.

### 3. Lazy Initialization Holder Class Idiom (for Static Fields)
If you need to use lazy initialization for performance on a **static field**, use the **lazy initialization holder class idiom**. This idiom exploits the guarantee that a class will not be initialized until it is used.

```java
// Lazy initialization holder class idiom for static fields
private static class FieldHolder {
    static final FieldType field = computeFieldValue();
}

private static FieldType getField() {
    return FieldHolder.field;
}
```
-   When `getField()` is called for the first time, it reads `FieldHolder.field`, causing the `FieldHolder` class to be initialized.
-   The `getField()` method is not synchronized and performs only a field access.
-   A typical VM will synchronize only to initialize the class. Once initialized, the VM patches the code so subsequent access does not involve any testing or synchronization.

### 4. Double-Check Idiom (for Instance Fields)
If you need to use lazy initialization for performance on an **instance field**, use the **double-check idiom**. This idiom avoids the cost of locking when accessing the field after it has been initialized.

```java
// Double-check idiom for lazy initialization of instance fields
private volatile FieldType field;

private FieldType getField() {
    FieldType result = field;
    if (result == null) { // First check (no locking)
        synchronized(this) {
            result = field;
            if (result == null) // Second check (with locking)
                field = result = computeFieldValue();
        }
    }
    return result;
}
```
-   The field **must** be declared `volatile` (Item 78).
-   It checks the field's value twice: once without locking, and if it appears uninitialized, a second time with locking.
-   The use of the local variable `result` ensures the `volatile` field is read only once in the common case where it's already initialized, which may improve performance.

Do not use the double-check idiom for static fields; the lazy initialization holder class idiom is a better choice.

### Variants of the Double-Check Idiom

-   **Single-Check Idiom:** If an instance field can tolerate repeated initialization, you can use a variant that dispenses with the second check. The field must still be `volatile`.
    ```java
    // Single-check idiom - can cause repeated initialization!
    private volatile FieldType field;
    private FieldType getField() {
        FieldType result = field;
        if (result == null)
            field = result = computeFieldValue();
        return result;
    }
    ```
-   **Racy Single-Check Idiom:** If the type of the field is a primitive other than `long` or `double`, and you don't care if every thread recalculates the value, you can remove the `volatile` modifier. This is an exotic technique not for everyday use.

---

## Conclusion

-   Initialize most fields normally, not lazily.
-   If you must initialize a field lazily for performance or to break an initialization circularity, use the appropriate technique:
    -   For **instance fields**, use the **double-check idiom**.
    -   For **static fields**, use the **lazy initialization holder class idiom**.
    -   For instance fields that can tolerate repeated initialization, you may also consider the **single-check idiom**.