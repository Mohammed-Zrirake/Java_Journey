#Java #EffectiveJava #BestPractice #API_Design #Interfaces

When a class implements an interface, the interface serves as a **type** that can be used to refer to instances of the class. This should say something about what a client can do with instances of that class. It is inappropriate to define an interface for any other purpose.

---

## The Constant Interface Antipattern

One kind of interface that fails this test is the so-called **constant interface**. Such an interface contains no methods and consists solely of `static final` fields, each exporting a constant.

**Incorrect Example - Do not use!**
```java
// Constant interface antipattern - do not use!
public interface PhysicalConstants {
    // Avogadro's number (1/mol)
    static final double AVOGADROS_NUMBER = 6.022_140_857e23;
    // Boltzmann constant (J/K)
    static final double BOLTZMANN_CONSTANT = 1.380_648_52e-23;
    // Mass of the electron (kg)
    static final double ELECTRON_MASS = 9.109_383_56e-31;
}
```
Classes might implement this interface to avoid the need to qualify constant names with a class name.

### Why It's a Poor Use of Interfaces
-   **It is an implementation detail.** The fact that a class uses some constants internally is an implementation detail. Implementing a constant interface causes this detail to leak into the class's exported API.
-   **It is confusing to users.** It is of no consequence to the users of a class that the class implements a constant interface.
-   **It represents a commitment.** If a class is modified in a future release to no longer need the constants, it must still implement the interface to ensure binary compatibility.
-   **It pollutes namespaces.** If a non-`final` class implements a constant interface, the namespaces of all its subclasses will be polluted by the constants.

> [!warning]
> There are several constant interfaces in the Java platform libraries, such as `java.io.ObjectStreamConstants`. These should be regarded as anomalies and should not be emulated.

---

## Better Alternatives for Exporting Constants

If you want to export constants, there are several reasonable choices.

### 1. Add to an Existing Class or Interface
If the constants are strongly tied to an existing class or interface, you should add them to that class or interface.
-   **Example:** The boxed numerical primitive classes like `Integer` and `Double` export `MIN_VALUE` and `MAX_VALUE` constants.

### 2. Use an `enum` Type
If the constants are best viewed as members of an enumerated type, you should export them with an `enum` type (Item 34).

### 3. Use a Noninstantiable Utility Class
Otherwise, you should export the constants with a noninstantiable utility class (Item 4).

**Correct Example - Constant Utility Class:**
```java
// Constant utility class
package com.effectivejava.science;

public class PhysicalConstants {
    private PhysicalConstants() { } // Prevents instantiation

    public static final double AVOGADROS_NUMBER = 6.022_140_857e23;
    public static final double BOLTZMANN_CONST  = 1.380_648_52e-23;
    public static final double ELECTRON_MASS    = 9.109_383_56e-31;
}
```

Normally, a client would access these constants by qualifying them with the class name (e.g., `PhysicalConstants.AVOGADROS_NUMBER`).

### Using Static Imports
If you make heavy use of the constants exported by a utility class, you can avoid the need for qualification by using the `static import` facility.
```java
// Use of static import to avoid qualifying constants
import static com.effectivejava.science.PhysicalConstants.*;

public class Test {
    double atoms(double mols) {
        return AVOGADROS_NUMBER * mols;
    }
    // ...
}
```

---

## Conclusion

Interfaces should be used only to define types. They should not be used merely to export constants.