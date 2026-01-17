#Java #EffectiveJava #BestPractice #API_Design #Annotations #Reflection

Historically, it was common to use naming patterns to indicate that program elements required special treatment. For example, JUnit 3 required test methods to begin with the prefix `test`. This technique works but has several significant disadvantages.

---

## The Disadvantages of Naming Patterns

1.  **Typographical errors result in silent failures.** If a test method is accidentally named `tsetSafetyOverride` instead of `testSafetyOverride`, the framework will silently ignore it, leading to a false sense of security.
2.  **No way to ensure use on appropriate elements.** A programmer might name a class `TestSafetyMechanisms` hoping all its methods would be run as tests. The framework would ignore this, again silently.
3.  **No good way to associate parameter values.** If a test should only succeed if it throws a particular exception, the exception type is essentially a parameter. Encoding this into the method name is ugly, fragile, and not verifiable by the compiler.

**Annotations solve all of these problems nicely.**

---

## Marker Annotations

A marker annotation is an annotation with no parameters that simply "marks" a program element for some special treatment.

### 1. Defining a Marker Annotation
The declaration for an annotation type is itself annotated with **meta-annotations**.
```java
// Marker annotation type declaration
import java.lang.annotation.*;

/**
 * Indicates that the annotated method is a test method.
 * Use only on parameterless static methods.
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Test {
}
```
-   `@Retention(RetentionPolicy.RUNTIME)`: Indicates that this annotation should be retained at runtime, making it accessible via reflection.
-   `@Target(ElementType.METHOD)`: Indicates that this annotation is only legal on method declarations.

If a programmer misspells the annotation or applies it to an invalid element (like a class), the program will fail to compile.

### 2. Using a Marker Annotation
```java
public class Sample {
    @Test public static void m1() { } // Test should pass
    public static void m2() { }
    @Test public static void m3() { // Test should fail
        throw new RuntimeException("Boom");
    }
    @Test public void m5() { } // INVALID USE: nonstatic method
}
```

### 3. Processing a Marker Annotation
A tool can use reflection to find and process these annotations.
```java
// Program to process marker annotations
import java.lang.reflect.*;

public class RunTests {
    public static void main(String[] args) throws Exception {
        int tests = 0;
        int passed = 0;
        Class<?> testClass = Class.forName(args[0]);
        for (Method m : testClass.getDeclaredMethods()) {
            if (m.isAnnotationPresent(Test.class)) {
                tests++;
                try {
                    m.invoke(null);
                    passed++;
                } catch (InvocationTargetException wrappedExc) {
                    Throwable exc = wrappedExc.getCause();
                    System.out.println(m + " failed: " + exc);
                } catch (Exception exc) {
                    System.out.println("Invalid @Test: " + m);
                }
            }
        }
        System.out.printf("Passed: %d, Failed: %d%n", passed, tests - passed);
    }
}
```
The test runner iterates through the class's methods, checks for the `@Test` annotation with `isAnnotationPresent`, and invokes the annotated methods reflectively.

---

## Annotations with Parameters

Annotations can have parameters to associate values with the annotated element.

### 1. Defining an Annotation with a Parameter
Let's create an annotation for tests that must throw a specific exception.
```java
// Annotation type with a parameter
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Throwable> value();
}
```
The parameter type, `Class<? extends Throwable>`, is a bounded type token (Item 33) that allows the user to specify any exception type.

### 2. Using an Annotation with a Parameter
```java
public class Sample2 {
    @ExceptionTest(ArithmeticException.class)
    public static void m1() { // Test should pass
        int i = 0;
        i = i / i;
    }
    @ExceptionTest(ArithmeticException.class)
    public static void m2() { // Should fail (wrong exception)
        int[] a = new int[0];
        int i = a[1];
    }
    @ExceptionTest(ArithmeticException.class)
    public static void m3() { } // Should fail (no exception)
}
```

### 3. Processing an Annotation with a Parameter
The test runner can extract the parameter value to check for the correct exception type.
```java
if (m.isAnnotationPresent(ExceptionTest.class)) {
    tests++;
    try {
        m.invoke(null);
        System.out.printf("Test %s failed: no exception%n", m);
    } catch (InvocationTargetException wrappedEx) {
        Throwable exc = wrappedEx.getCause();
        Class<? extends Throwable> excType =
            m.getAnnotation(ExceptionTest.class).value();
        if (excType.isInstance(exc)) {
            passed++;
        } else {
            System.out.printf(
                "Test %s failed: expected %s, got %s%n",
                m, excType.getName(), exc);
        }
    } // ...
}
```

---

## Annotations with Array Parameters and Repeatable Annotations

### 1. Array Parameters
To support multiple values for a parameter, you can declare its type as an array.
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Exception>[] value();
}
```
The syntax for array parameters is flexible. For a single element, you can use the same syntax as a single-parameter annotation. For multiple elements, surround them with curly braces.
```java
// Code containing an annotation with an array parameter
@ExceptionTest({ IndexOutOfBoundsException.class,
                 NullPointerException.class })
public static void doublyBad() { /* ... */ }
```

### 2. Repeatable Annotations (Java 8+)
As of Java 8, an alternative to array parameters is the `@Repeatable` meta-annotation.
1.  Annotate your annotation type (e.g., `@ExceptionTest`) with `@Repeatable`, passing the class of a "containing annotation type."
2.  The containing annotation type (e.g., `@ExceptionTestContainer`) must have a single parameter that is an array of the original annotation type.

**Declaration:**
```java
// Repeatable annotation type
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@Repeatable(ExceptionTestContainer.class)
public @interface ExceptionTest {
    Class<? extends Exception> value();
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTestContainer {
    ExceptionTest[] value();
}
```
**Usage:**
```java
// Code containing a repeated annotation
@ExceptionTest(IndexOutOfBoundsException.class)
@ExceptionTest(NullPointerException.class)
public static void doublyBad() { /* ... */ }
```

**Processing Repeatable Annotations:**
Processing repeatable annotations is more error-prone.
-   The `isAnnotationPresent` method will not find repeated annotations directly. You must check for both the annotation type *and* its containing annotation type.
-   The `getAnnotationsByType` method is the preferred way to access both repeated and non-repeated annotations of a repeatable type.

```java
// Processing repeatable annotations
if (m.isAnnotationPresent(ExceptionTest.class)
        || m.isAnnotationPresent(ExceptionTestContainer.class)) {
    // ...
    ExceptionTest[] excTests =
        m.getAnnotationsByType(ExceptionTest.class);
    // ...
}
```
There is more boilerplate in declaring and processing repeatable annotations, so use them only if you feel they enhance the readability of your source code.

---

## Conclusion

If you write a tool that requires programmers to add information to source code, define appropriate **annotation types**. There is simply no reason to use naming patterns when you can use annotations instead.

Most programmers will not need to define annotation types, but all programmers should use the predefined ones provided by Java (e.g., `@Override`, `@SuppressWarnings`) and consider those provided by IDEs or static analysis tools.