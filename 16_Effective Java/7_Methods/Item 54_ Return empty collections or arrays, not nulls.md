#Java #EffectiveJava #BestPractice #API_Design #Collections #Arrays

It is a bad practice for a method that returns a collection or an array to return `null` when it has no results to return.

**Incorrect Example - Do not return `null` for an empty collection:**
```java
// Returns null to indicate an empty collection. Don’t do this!
private final List<Cheese> cheesesInStock = ...;

/**
 * @return a list containing all of the cheeses in the shop,
 * or null if no cheeses are available for purchase.
 */
public List<Cheese> getCheeses() {
    return cheesesInStock.isEmpty() ? null
        : new ArrayList<>(cheesesInStock);
}
```

---

## The Problem with Returning Null

There is no reason to special-case the situation where there are no results. Returning `null` in place of an empty collection or array has several disadvantages:

-   **It burdens the client.** The client code must contain extra logic to explicitly handle the `null` return value. This is error-prone, as the programmer writing the client might forget to write the special-case code.
    ```java
    List<Cheese> cheeses = shop.getCheses();
    if (cheeses != null && cheeses.contains(Cheese.STILTON))
        System.out.println("Jolly good, just the thing.");
    ```
-   **It complicates the method implementation.** The method returning the container also requires extra logic to handle the empty case.

### Refuting the Performance Argument
It is sometimes argued that a `null` return value is preferable because it avoids the expense of allocating an empty container. This argument fails on two counts:
1.  It is inadvisable to worry about performance at this level unless measurements have shown that the allocation is a real contributor to performance problems (Item 67).
2.  It is possible to return empty collections and arrays without allocating new ones each time.

---

## The Correct Approach for Collections

The correct approach is to simply return a new, empty collection. Usually, this is all you need.

**The Right Way:**
```java
// The right way to return a possibly empty collection
public List<Cheese> getCheeses() {
    return new ArrayList<>(cheesesInStock);
}
```

### Optimization: Reusing Immutable Empty Collections
In the unlikely event that you have evidence suggesting that allocating empty collections is harming performance, you can avoid allocations by returning the same immutable empty collection repeatedly.
```java
// Optimization - avoids allocating empty collections
public List<Cheese> getCheses() {
    return cheesesInStock.isEmpty() ? Collections.emptyList()
        : new ArrayList<>(cheesesInStock);
}
```
If you were returning a set, you would use `Collections.emptySet`; if a map, you'd use `Collections.emptyMap`. This is an optimization and is seldom necessary.

---

## The Correct Approach for Arrays

The situation for arrays is identical to that for collections. **Never return `null` instead of a zero-length array.**

**The Right Way:**
You should simply return an array of the correct length, which may be zero. The common idiom is to pass a zero-length array of the desired type to the `toArray` method.
```java
// The right way to return a possibly empty array
public Cheese[] getCheeses() {
    return cheesesInStock.toArray(new Cheese[0]);
}
```

### Optimization: Reusing a Zero-Length Array
If you believe that allocating zero-length arrays is harming performance, you can return the same zero-length array repeatedly, because all zero-length arrays are immutable.
```java
// Optimization - avoids allocating empty arrays
private static final Cheese[] EMPTY_CHEESE_ARRAY = new Cheese[0];

public Cheese[] getCheeses() {
    return cheesesInStock.toArray(EMPTY_CHEESE_ARRAY);
}
```

> [!danger] Do Not Preallocate the `toArray` Array
> Do not preallocate the array passed to `toArray` to the size of the collection in the hope of improving performance. Studies have shown that this is counterproductive.
> ```java
// Don’t do this - preallocating the array harms performance!
return cheesesInStock.toArray(new Cheese[cheesesInStock.size()]);
> ```

---

## Conclusion

Never return `null` in place of an empty array or collection. It makes your API more difficult to use and more prone to error, and it has no performance advantages.