#Java #EffectiveJava #BestPractice #DesignPattern #DependencyInjection

Many classes depend on one or more underlying resources to function correctly. A common mistake is to "hardwire" these resources directly into the class.

---

## The Problem: Hardwired Resources

It is not uncommon to see classes that depend on a resource implemented as static utility classes or singletons. For example, a `SpellChecker` class depends on a `dictionary`.

**Inappropriate use of a static utility:**
```java
// Inappropriate use of static utility - inflexible & untestable!
public class SpellChecker {
    private static final Lexicon dictionary = /* ... */;
    private SpellChecker() {} // Noninstantiable
    
    public static boolean isValid(String word) { /* ... */ }
    public static List<String> suggestions(String typo) { /* ... */ }
}
```

**Inappropriate use of a singleton:**
```java
// Inappropriate use of singleton - inflexible & untestable!
public class SpellChecker {
    private final Lexicon dictionary = /* ... */;
    private SpellChecker(...) {}
    public static final SpellChecker INSTANCE = new SpellChecker(...);

    public boolean isValid(String word) { /* ... */ }
    public List<String> suggestions(String typo) { /* ... */ }
}
```
Neither of these approaches is satisfactory. They assume that there is only one dictionary worth using, which is an inflexible assumption. In practice, different dictionaries are needed for different languages, specialized vocabularies, or for testing purposes.

Making the `dictionary` field non-final to allow it to be changed is awkward, error-prone, and unworkable in a concurrent setting.

> [!danger] Anti-Pattern
> Static utility classes and singletons are inappropriate for classes whose behavior is parameterized by an underlying resource.

---

## The Solution: Dependency Injection

What is required is the ability to support multiple instances of the class, each configured with the resource desired by the client. A simple pattern that satisfies this requirement is to pass the resource into the constructor when creating a new instance. This practice is known as **dependency injection**. The resource is a *dependency*, and it is *injected* into the object upon creation.

**Example:**
```java
// Dependency injection provides flexibility and testability
public class SpellChecker {
    private final Lexicon dictionary;

    public SpellChecker(Lexicon dictionary) {
        this.dictionary = Objects.requireNonNull(dictionary);
    }

    public boolean isValid(String word) { /* ... */ }
    public List<String> suggestions(String typo) { /* ... */ }
}
```
This pattern is simple, effective, and works with an arbitrary number of resources and dependency graphs. It preserves immutability, allowing multiple clients to share dependent objects. Dependency injection is equally applicable to constructors, static factories (Item 1), and builders (Item 2).

### A Useful Variant: Injecting a Resource Factory
A useful variant of the pattern is to pass a **resource factory** to the constructor. A factory is an object that can be called repeatedly to create instances of a type. The `Supplier<T>` interface, introduced in Java 8, is perfect for representing factories.

Methods that accept a `Supplier<T>` should typically constrain the factory’s type parameter using a bounded wildcard type (Item 31) to allow the client to pass in a factory that creates any subtype of a specified type.

**Example:**
```java
Mosaic create(Supplier<? extends Tile> tileFactory) { /* ... */ }
```

### Dependency Injection Frameworks
While dependency injection greatly improves flexibility and testability, it can lead to verbose setup code in large projects with thousands of dependencies. This can be managed by using a dependency injection framework, such as Dagger, Guice, or Spring. APIs designed for manual dependency injection are trivially adapted for use by these frameworks.

---

## Conclusion

Do not use a singleton or static utility class to implement a class that depends on one or more underlying resources whose behavior affects that of the class. Do not have the class create these resources directly.

Instead, pass the resources, or factories to create them, into the constructor (or static factory or builder). This practice, known as **dependency injection**, will greatly enhance the flexibility, reusability, and testability of a class.