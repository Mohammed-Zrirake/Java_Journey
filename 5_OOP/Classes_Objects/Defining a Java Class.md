#CoreConcept #OOP #Java #SoftwareEngineering

>  A Java class is a blueprint defined in a `.java` file where the filename must match the class name. It should live inside a folder structure that mirrors its `package` name, and its body is enclosed in curly braces `{}`.

---

### 1. 📜 Naming a Class

A class must be given a name, typically represented by one or more nouns.
-   **Convention:** Use **UpperCamelCase**, with the first letter of every word capitalized and no spaces.
-   **Examples:** `Dog`, `GreatCat`, `SecurityFilterChain`.

### 2. 📦 Placing a Class Inside a Package

A class should always be placed inside a package to group it with related classes and avoid naming conflicts. If a class is not explicitly assigned to a package, it belongs to the "default package," which is not recommended for real-world applications.

### 3. 💾 Physical Representation (The `.java` File)

A public class corresponds to a plain text file on your computer.
-   The file must have the **exact same name** as the class.
-   The file must have a `.java` extension.
-   **Example:** If the class is named `Dog`, the file must be named `Dog.java`.

### 4. 📂 Package and Folder Structure

The logical package structure directly mirrors the physical folder structure on the file system. Each dot (`.`) in the package name corresponds to a subfolder.

-   **Package:** `com.example.animals`
-   **Corresponds to Folder Structure:** `com/example/animals/`
-   The `Dog.java` file must be located inside the `animals` folder.

```plaintext
src/
└── main/
    └── java/
        └── com/
            └── example/
                └── animals/
                    └── Dog.java  <-- The physical file
```

### 5. 🌐 Ensuring Uniqueness in Naming

The combination of the package name and the class name must be unique within a project's scope. This is what allows two different `Dog` classes to exist without conflict. The reverse domain name convention (`com.companyname.project`) is used to help ensure this global uniqueness.

-   **Example:**
    -   `com.example.animals.Dog` is a completely different and unique class from...
    -   `org.someother.animals.Dog`

### 6. 🧱 Class Structure

A class body is always enclosed within curly brackets `{}`. Inside this body, developers define the [[Purpose of Classes and Objects|attributes (fields) and behaviors (methods)]] for the class.

**Complete Example:**
```java
// File Location: src/main/java/com/example/animals/Dog.java

// 1. Package declaration must be the first line
package com.example.animals;

// 2. Class definition with UpperCamelCase name
public class Dog { // <-- Start of class body with {

    // 3. Attributes and behaviors are defined inside the body
    String name;

    void bark() {
        System.out.println("Woof!");
    }

} // <-- End of class body with }
```