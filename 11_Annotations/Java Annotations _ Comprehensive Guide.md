#CoreConcept #Java #OOP #Annotation #Reflection

>  **Annotations** are a form of **metadata** that you can add to your Java code. They provide supplementary information about the program but are not part of the application logic itself. They are heavily used by frameworks to enable features like dependency injection, testing, and serialization.

---

## 1. ⚙️ What are Annotations and Why Use Them?

Annotations are labels or tags that are applied to parts of your code. They don't affect the execution of the code directly, but they can be read by the compiler or at runtime by other tools and libraries to perform specific actions.

### Retention Levels
Annotations can be configured to exist at different stages of the software lifecycle.

1.  **`RetentionPolicy.SOURCE`:** Retained only in the source code; discarded by the compiler.
2.  **`RetentionPolicy.CLASS`:** Retained in the compiled `.class` file but ignored by the JVM at runtime. This is the default.
3.  **`RetentionPolicy.RUNTIME`:** Retained in the `.class` file and loaded into the JVM at runtime. This allows the annotation to be read dynamically using **Reflection**.

### Annotation Targets (`ElementType`)
Annotations can be applied to almost any program element.

-   `ANNOTATION_TYPE`
-   `CONSTRUCTOR`
-   `FIELD` (instance variables)
-   `LOCAL_VARIABLE`
-   `METHOD`
-   `MODULE`
-   `PACKAGE`
-   `PARAMETER`
-   `TYPE` (classes, interfaces, enums, records)
-   `TYPE_PARAMETER` (for generics)

---

## 2. 🏗️ Defining Custom Annotations

You create a custom annotation using the `@interface` keyword.

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

// 1. @Retention: Specifies that this annotation should be available at runtime.
@Retention(RetentionPolicy.RUNTIME) 
// 2. @Target: Specifies that this can only be applied to methods and fields.
@Target({ElementType.METHOD, ElementType.FIELD}) 
public @interface MyCustomAnnotation {
    // 3. Annotation elements are defined like methods in an interface.
    String value();
}
```

### Annotation Elements (Attributes)

Annotations can contain elements, but they are restricted to the following types:
-   Primitive types (`int`, `double`, etc.)
-   `String`
-   `Class` (e.g., `Class<?> myClass()`)
-   Enums
-   Other annotations (nested annotations)
-   Arrays of any of the above types

#### `value` Element
The element name `value` is special. If it is the *only* element you are providing when using the annotation, you can omit the key.
-   `@MyCustomAnnotation(value = "hello")` can be shortened to `@MyCustomAnnotation("hello")`.

#### `default` Values
You can provide a default value for an element, making it optional.

```java
public @interface MyCustomAnnotation {
    String name() default "Default Name";
    String value(); // 'value' is still required
}
```

---

## 3. 💡 Example: Creating a Nested Annotation

You can create a "container" annotation to allow another annotation to be repeatable.

```java
import java.lang.annotation.*;

// 1. This is the repeatable annotation.
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Repeatable(BusinessPolicies.class) // Link to the container annotation
public @interface BusinessPolicy {
    String name() default "Default Policy";
    String[] countries() default {};
    String value();
}

// 2. This is the container for @BusinessPolicy.
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface BusinessPolicies {
    BusinessPolicy[] value(); // Must have a 'value()' element returning an array of the repeatable type.
}
```

### Applying the Annotations

Java allows you to apply the repeatable annotation multiple times, and it will automatically wrap them in the container.

```java
@BusinessPolicy(name = "Returns Policy", countries = {"GB"}, value = "4 weeks")
@BusinessPolicy(countries = {"GB", "FR"}, value = "Ship via Dover-Calais")
public class Shop {
    // ...
}
```

---

## 4. 🔍 Discovering Annotations at Runtime (Reflection)
Annotations do nothing on their own. You need a processor—code that uses the Reflection API to find and act on them.

```java
import java.lang.annotation.Annotation;
import java.util.Arrays;

public class AnnotationProcessor {
    public static void main(String[] args) {
        Class<Shop> shopClass = Shop.class;

        // Retrieve a specific annotation type. getAnnotation() finds both direct and container annotations.
        BusinessPolicies policies = shopClass.getAnnotation(BusinessPolicies.class);

        if (policies != null) {
            // The 'value()' element holds the array of individual @BusinessPolicy annotations.
            for (BusinessPolicy policy : policies.value()) {
                System.out.println("--- Policy Found ---");
                System.out.println("Name: " + policy.name());
                System.out.println("Countries: " + Arrays.toString(policy.countries()));
                System.out.println("Value: " + policy.value());
            }
        }
    }
}
```