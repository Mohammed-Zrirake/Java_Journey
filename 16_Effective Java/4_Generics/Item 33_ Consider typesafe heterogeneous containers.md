#Java #EffectiveJava #BestPractice #Generics #TypeSafety #TypeTokens

Common uses of generics, like `Set<E>` or `Map<K, V>`, restrict you to a fixed number of type parameters per container. Sometimes, however, you need more flexibility. The **typesafe heterogeneous container pattern** is a way to achieve this.

The idea is to **parameterize the key instead of the container**. The client then presents a parameterized key to the container to insert or retrieve a value. The generic type system is used to guarantee that the type of the value agrees with its key.

A simple way to implement this is to use a `Class` object as the parameterized key. `Class<T>` is a generic type, so `String.class` is of type `Class<String>`, and `Integer.class` is of type `Class<Integer>`. When a class literal is used to communicate both compile-time and runtime type information, it is called a **type token**.

---

## The `Favorites` Class: An Example

Consider a `Favorites` class that allows clients to store and retrieve a favorite instance of arbitrarily many types.

**API:**
```java
// Typesafe heterogeneous container pattern - API
public class Favorites {
    public <T> void putFavorite(Class<T> type, T instance);
    public <T> T getFavorite(Class<T> type);
}
```

**Client Usage:**
```java
// Typesafe heterogeneous container pattern - client
public static void main(String[] args) {
    Favorites f = new Favorites();
    f.putFavorite(String.class, "Java");
    f.putFavorite(Integer.class, 0xcafebabe);
    f.putFavorite(Class.class, Favorites.class);

    String favoriteString = f.getFavorite(String.class);
    int favoriteInteger = f.getFavorite(Integer.class);
    Class<?> favoriteClass = f.getFavorite(Class.class);

    System.out.printf("%s %x %s%n", favoriteString,
        favoriteInteger, favoriteClass.getName());
}
```
A `Favorites` instance is **typesafe**: it will never return an `Integer` when you ask for a `String`. It is also **heterogeneous**: unlike an ordinary map, all the keys are of different types.

### Implementation
The implementation is surprisingly tiny.
```java
// Typesafe heterogeneous container pattern - implementation
public class Favorites {
    private Map<Class<?>, Object> favorites = new HashMap<>();

    public <T> void putFavorite(Class<T> type, T instance) {
        favorites.put(Objects.requireNonNull(type), instance);
    }

    public <T> T getFavorite(Class<T> type) {
        return type.cast(favorites.get(type));
    }
}
```
-   The backing `Map` is `Map<Class<?>, Object>`. The wildcard on the key's type parameter (`Class<?>`) is what allows for heterogeneity.
-   The value type is `Object`. The map itself does not guarantee the type relationship between keys and values.
-   The `putFavorite` method loses the "type linkage" between the key and the value when it stores them in the map.
-   The `getFavorite` method re-establishes this linkage. It retrieves the `Object` value and then uses `Class`'s `cast` method to dynamically cast the object reference to the type `T`.

The `cast` method is the dynamic analogue of Java's cast operator. Its signature is `T cast(Object obj)`. This is what allows `Favorites` to be typesafe without resorting to an unchecked cast to `T`.

---

## Limitations and Considerations

### 1. Type Safety with Raw Types
A malicious client could corrupt the type safety by using a raw `Class` object. However, the resulting client code would generate an unchecked warning at compile time.

To achieve runtime type safety, the `putFavorite` method can use a dynamic cast to check that the instance is actually an instance of the type represented by the `Class` key. This is the same technique used by the `java.util.Collections.checked` collection wrappers.
```java
// Achieving runtime type safety with a dynamic cast
public <T> void putFavorite(Class<T> type, T instance) {
    favorites.put(type, type.cast(instance));
}
```

### 2. Non-Reifiable Types
The `Favorites` class cannot be used on non-reifiable types (Item 28). You can store a `String` or `String[]`, but you cannot store a `List<String>`.
-   The reason is that you can't get a `Class` object for `List<String>`. `List<String>.class` is a syntax error.
-   `List<String>` and `List<Integer>` share a single `Class` object: `List.class`. Allowing type literals like `List<String>.class` would wreak havoc.
-   There is no entirely satisfactory workaround for this limitation.

### 3. Bounded Type Tokens
The `Favorites` class uses unbounded type tokens. Sometimes, you may need to limit the types that can be passed to a method. This can be achieved with a **bounded type token**, which uses a bounded type parameter or a bounded wildcard.

The annotations API makes extensive use of bounded type tokens. For example, `AnnotatedElement.getAnnotation` has this signature:
```java
public <T extends Annotation> T getAnnotation(Class<T> annotationType);
```
Here, `annotationType` is a bounded type token representing an annotation type.

To safely cast an unbounded type token (`Class<?>`) to a bounded one, you can use the `Class.asSubclass` method. It casts the `Class` object to represent a subclass of the class represented by its argument, throwing a `ClassCastException` if the cast fails.

**Example of using `asSubclass`:**
```java
// Use of asSubclass to safely cast to a bounded type token
static Annotation getAnnotation(AnnotatedElement element,
                                String annotationTypeName) {
    Class<?> annotationType = null; // Unbounded type token
    try {
        annotationType = Class.forName(annotationTypeName);
    } catch (Exception ex) {
        throw new IllegalArgumentException(ex);
    }
    return element.getAnnotation(
        annotationType.asSubclass(Annotation.class));
}
```

---

## Conclusion

The normal use of generics restricts you to a fixed number of type parameters per container. You can get around this restriction by placing the type parameter on the **key** rather than the container.

You can use `Class` objects as keys for such typesafe heterogeneous containers. A `Class` object used in this fashion is called a **type token**. You can also use a custom key type, for example, a generic `Column<T>` type for a `DatabaseRow` container.