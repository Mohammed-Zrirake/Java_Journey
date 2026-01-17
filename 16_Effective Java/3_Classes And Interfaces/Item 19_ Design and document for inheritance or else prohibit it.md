#Java #EffectiveJava #BestPractice #API_Design #Inheritance #Encapsulation

This item explains what it means for a class to be "designed and documented for inheritance." Subclassing a "foreign" class not designed for this purpose is dangerous (Item 18).

---

## Designing and Documenting for Inheritance

### Document Self-Use of Overridable Methods
First, the class must document precisely the effects of overriding any method. This means the class must document its **self-use** of overridable methods.

For each `public` or `protected` method, the documentation must indicate:
-   Which overridable methods the method invokes.
-   In what sequence they are invoked.
-   How the results of each invocation affect subsequent processing.

(An overridable method is one that is non-`final` and either `public` or `protected`.)

More generally, a class must document any circumstances under which it might invoke an overridable method, such as from background threads or static initializers. This documentation describes implementation details that should otherwise be left unspecified, which is an unfortunate consequence of the fact that inheritance violates encapsulation.

The Javadoc tag **`@implSpec`** is used for this purpose. This section is labeled "Implementation Requirements" in the generated documentation.

**Example from `java.util.AbstractCollection`:**
```java
public boolean remove(Object o)
// ... (standard documentation)

Implementation Requirements: This implementation iterates over the collection
looking for the specified element. If it finds the element, it removes
the element from the collection using the iterator’s remove method...
```
This documentation makes it clear that overriding the `iterator` method will affect the behavior of the `remove` method.

### Provide `protected` Hooks
To allow programmers to write efficient subclasses, a class may need to provide "hooks" into its internal workings. These usually take the form of judiciously chosen `protected` methods or, in rare instances, `protected` fields.

**Example from `java.util.AbstractList`:**
```java
protected void removeRange(int fromIndex, int toIndex)
// ...
```
This method is not intended for end users. It is provided solely to make it easy for subclasses to provide a fast `clear` method on sublists. Without it, subclasses would have to implement a much slower version or rewrite complex mechanisms from scratch.

Deciding which `protected` members to expose is difficult. You should expose as few as possible, as each represents a commitment to an implementation detail.

### Test by Writing Subclasses
The only way to test a class designed for inheritance is to **write subclasses**.
-   Experience shows that writing **three subclasses** is usually sufficient.
-   At least one of these subclasses should be written by someone other than the superclass author.
-   If you omit a crucial `protected` member, the difficulty of writing a subclass will make the omission painfully obvious.
-   If several subclasses are written and none uses a `protected` member, you should probably make it `private`.

Realize that you are committing forever to the documented self-use patterns and implementation decisions implicit in your `protected` members.

---

## Further Restrictions on Classes Designed for Inheritance

### Constructors Must Not Invoke Overridable Methods
If a constructor invokes an overridable method, program failure will result. The superclass constructor runs before the subclass constructor. If the superclass constructor calls an overridable method, the overriding method in the subclass will be invoked *before* the subclass constructor has run. If the overriding method depends on any initialization performed by the subclass constructor, it will not behave as expected.

**Incorrect Example:**
```java
public class Super {
    // Broken - constructor invokes an overridable method
    public Super() {
        overrideMe();
    }
    public void overrideMe() { }
}

public final class Sub extends Super {
    private final Instant instant;
    Sub() { instant = Instant.now(); }

    @Override public void overrideMe() {
        System.out.println(instant);
    }

    public static void main(String[] args) {
        Sub sub = new Sub(); // Prints null
        sub.overrideMe();    // Prints the current time
    }
}
```
The first call to `overrideMe` prints `null` because it is invoked by `Super()` before the `instant` field in `Sub` is initialized.

It is safe for a constructor to invoke `private`, `final`, and `static` methods, as none of these are overridable.

### `Cloneable` and `Serializable`
It is generally not a good idea for a class designed for inheritance to implement `Cloneable` or `Serializable`, as they place a substantial burden on subclass authors.
-   The `clone` and `readObject` methods behave like constructors and are subject to the same restriction: they **must not invoke an overridable method**, directly or indirectly.
-   If you do implement `Serializable` in an extendable class that has a `readResolve` or `writeReplace` method, you must make those methods `protected`, not `private`, otherwise they will be silently ignored by subclasses.

---

## Prohibiting Inheritance

Designing a class for inheritance requires great effort and places substantial limitations on the class. For ordinary concrete classes that are not designed and documented for subclassing, any change to the class can break unknown subclasses.

**The best solution is to prohibit subclassing in classes that are not designed for it.** There are two ways to do this:
1.  **Declare the class `final`.** This is the easier approach.
2.  **Make all constructors `private` or `package-private`** and provide public static factories instead of public constructors. This alternative is discussed in Item 17.

This advice may be controversial, but if a class implements an interface that captures its essence (e.g., `Set`, `List`), you should feel no compunction about prohibiting inheritance. The wrapper class pattern (Item 18) provides a superior alternative for augmenting functionality.

If you must allow inheritance from a concrete class that does not implement a standard interface, a reasonable approach is to ensure the class **never invokes any of its overridable methods** and to document this fact. This eliminates the class's self-use of overridable methods, making it reasonably safe to subclass. This can be done mechanically:
1.  Move the body of each overridable method to a private "helper method."
2.  Have each overridable method invoke its private helper method.
3.  Replace each self-use of an overridable method with a direct invocation of that method's private helper.

---

## Conclusion

Designing a class for inheritance is hard work. You must document all self-use patterns and commit to them for the life of the class. Unless you know there is a real need for subclasses, you are probably better off **prohibiting inheritance** by declaring your class `final` or ensuring there are no accessible constructors.