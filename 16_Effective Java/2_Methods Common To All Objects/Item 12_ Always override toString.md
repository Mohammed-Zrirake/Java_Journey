#Java #EffectiveJava #BestPractice #ObjectContract #toString

The default `toString` implementation provided by `Object` is generally not what the user of your class wants to see. It consists of the class name, an `@` sign, and the unsigned hexadecimal representation of the object's hash code (e.g., `PhoneNumber@163b91`). This is not very informative.

The general contract for `toString` states that the returned string should be "a concise but informative representation that is easy for a person to read." The contract also recommends that all subclasses override this method.

---

## The Importance of a Good `toString` Method

Providing a good `toString` implementation makes your class much more pleasant to use and makes systems that use the class easier to debug.

The `toString` method is automatically invoked when an object is:
-   Passed to `println`, `printf`, etc.
-   Used with the string concatenation operator (`+`).
-   Passed to an `assert` statement.
-   Printed by a debugger.

Even if you never call `toString` directly on an object, other components, especially collections, may. A useful diagnostic message can be generated easily if `toString` is overridden:
```java
System.out.println("Failed to connect to " + phoneNumber);
```
Without a proper `toString` method, this message would be all but useless. Consider the difference between printing a map and seeing `{Jenny=PhoneNumber@163b91}` versus `{Jenny=707-867-5309}`.

When practical, the `toString` method should return all of the interesting information contained in the object. If the object is too large or contains state not conducive to a string representation, it should return a summary, such as `Manhattan residential phone directory (1487536 listings)`.

---

## To Specify the Format or Not

When implementing a `toString` method, you must decide whether to specify the format of the return value in the documentation.

### Specifying the Format
It is recommended that you specify the format for **value classes** (e.g., `PhoneNumber`, `BigInteger`).

-   **Advantage:** It serves as a standard, unambiguous, human-readable representation. This can be used for input/output and in persistent data formats like CSV files. If you specify the format, you should also provide a matching static factory or constructor to allow for easy conversion between the object and its string representation.
-   **Disadvantage:** Once specified, you are stuck with it for life if the class is widely used. Changing the format in a future release will break client code and data.

If you specify the format, document it precisely.
**Example with a specified format:**
```java
/**
 * Returns the string representation of this phone number.
 * The string consists of twelve characters whose format is
 * "XXX-YYY-ZZZZ", where XXX is the area code, YYY is the
 * prefix, and ZZZZ is the line number. Each of the capital
 * letters represents a single decimal digit.
 *
 * If any of the three parts of this phone number is too small
 * to fill up its field, the field is padded with leading zeros.
 * For example, if the value of the line number is 123, the last
 * four characters of the string representation will be "0123".
 */
@Override public String toString() {
    return String.format("%03d-%03d-%04d",
        areaCode, prefix, lineNum);
}
```

### Not Specifying the Format
By choosing not to specify a format, you preserve the flexibility to add information or improve the format in a subsequent release.

If you decide not to specify the format, your documentation should clearly state this.
**Example without a specified format:**
```java
/**
 * Returns a brief description of this potion. The exact details
 * of the representation are unspecified and subject to change,
 * but the following may be regarded as typical:
 *
 * "[Potion #9: type=love, smell=turpentine, look=india ink]"
 */
@Override public String toString() { /* ... */ }
```
This ensures that programmers who depend on the format details have no one but themselves to blame if the format changes.

---

## Provide Programmatic Access to Information

Whether or not you specify the format, you should **provide programmatic access** (i.e., getter methods) to all the information contained in the value returned by `toString`. For example, `PhoneNumber` should have accessors for the area code, prefix, and line number.

Failing to do this forces programmers to parse the string, which is error-prone, reduces performance, and results in fragile systems that break if the format changes. By not providing accessors, you turn the string format into a de facto API, even if you've specified that it's subject to change.

---

## When Not to Override `toString`

-   It makes no sense to write a `toString` method in a **static utility class** (Item 4).
-   You should not write a `toString` method in most **`enum` types** (Item 34), as Java provides a perfectly good one.

You should, however, write a `toString` method in any `abstract` class whose subclasses share a common string representation. Most collection implementations inherit their `toString` methods from abstract collection classes.

### Code Generation
Tools like Google's AutoValue and most IDEs can generate `toString` methods. These are generally good for showing the contents of each field but may not be specialized to the meaning of the class. An automatically generated `toString` is far preferable to the one inherited from `Object`.

---

## Conclusion

Override `Object`'s `toString` implementation in every instantiable class you write, unless a superclass has already done so. It makes classes much more pleasant to use and greatly aids in debugging. The `toString` method should return a concise, useful, and aesthetically pleasing description of the object.