#CoreConcept #OOP #Java #Encapsulation #Security

> Access modifiers (`public`, `protected`, `default`, `private`) are Java's keywords for enforcing **Encapsulation**. They act as visibility rules that hide implementation details and control which parts of your code can be accessed from where.

---

> [!note] 📖 The Core Analogy: The Rooms of a House
> Think of a class as a house, and its members (fields and methods) as the rooms and items inside. Access modifiers are the different types of doors and locks.
>
> -   🚪 **`public`:** The front door and living room. Open to everyone.
> -   👨‍👩‍👧 **`protected`:** The family room. Only family members (`subclasses`) and neighbors on the same street (`same package`) can enter.
> -   🏘️ **`default` (no keyword):** The kitchen. Only your immediate neighbors (`same package`) can come in.
> -   🔒 **`private`:** Your personal diary in your bedroom. **Only you** (`the class itself`) can access it.

---

## 📋 The Four Access Levels in Java

| Modifier | Visibility Scope | Description |
| :--- | :--- | :--- |
| **`public`** | Everywhere | The member is accessible from any other class in any package. |
| **`protected`**| Same Package & Subclasses | The member is accessible within its own package and by subclasses, even if they are in different packages. |
| **(default)** | Same Package Only | If you use no modifier, the member is only accessible within its own package. This is also known as "package-private." |
| **`private`** | Same Class Only | The member is only accessible from within the defining class itself. This is the most restrictive level. |

---

### 💡 A Simple Java Example

This example demonstrates how each modifier restricts access from different places.

```java
// Located in: com.example.packageA
public class Parent {
    public String publicMessage = "This is public.";
    protected String protectedMessage = "This is protected.";
    String defaultMessage = "This is default (package-private).";
    private String privateMessage = "This is private.";

    public void showMessages() {
        // The Parent class can access all of its own members.
        System.out.println(publicMessage);
        System.out.println(protectedMessage);
        System.out.println(defaultMessage);
        System.out.println(privateMessage);
    }
}

// Also in: com.example.packageA
public class SamePackageClass {
    public void testAccess() {
        Parent p = new Parent();
        System.out.println(p.publicMessage);    // OK
        System.out.println(p.protectedMessage); // OK (same package)
        System.out.println(p.defaultMessage);   // OK (same package)
        // System.out.println(p.privateMessage); // COMPILE ERROR: Not visible
    }
}

// Located in: com.example.packageB
import com.example.packageA.Parent;

public class SubclassInDifferentPackage extends Parent {
    public void testAccess() {
        System.out.println(publicMessage);    // OK (inherited)
        System.out.println(protectedMessage); // OK (inherited by subclass)
        // System.out.println(defaultMessage);   // COMPILE ERROR: Not visible outside package
        // System.out.println(privateMessage); // COMPILE ERROR: Not visible
    }
}
```

---

## ⚙️ The Goal of Encapsulation

By carefully choosing access modifiers, you enforce a clean separation between a class's public contract and its private implementation.

-   **Public parts remain stable.** This is the "API" of your class that other classes rely on. You should change it carefully.
-   **Private parts can change freely.** You can refactor, optimize, or completely change the internal implementation details without breaking any other part of the application, as long as the public parts remain the same.