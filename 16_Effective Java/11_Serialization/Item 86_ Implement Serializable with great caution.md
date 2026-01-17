
 Implement Serializable with great caution

Allowing a class’s instances to be serialized can be as simple as adding `implements Serializable` to its declaration. While the immediate cost can be negligible, the long-term costs are often substantial.

---

## The Costs of Implementing `Serializable`

### 1. Decreased Flexibility to Change
A major cost of implementing `Serializable` is that it decreases the flexibility to change a class’s implementation once it has been released.
-   When a class implements `Serializable`, its byte-stream encoding (or **serialized form**) becomes part of its **exported API**. You are generally required to support this form forever.
-   If you accept the **default serialized form**, it will forever be tied to the class’s original internal representation. The class’s `private` and `package-private` instance fields become part of its exported API, and information hiding (Item 15) loses its effectiveness.
-   If you change the class's internal representation, an incompatible change in the serialized form will result. Clients attempting to deserialize an old version with a new class (or vice versa) will experience program failures.
-   It is possible to change the internal representation while maintaining the original serialized form (using `ObjectOutputStream.putFields` and `ObjectInputStream.readFields`), but this is difficult.

You should carefully design a high-quality serialized form that you are willing to live with for the long haul (Items 87, 90).

#### Serial Version UIDs
Every serializable class has a unique identification number, the `serialVersionUID`.
-   If you do not explicitly declare a `static final long` field named `serialVersionUID`, the system generates one at runtime by hashing the structure of the class (class name, interfaces, members).
-   If you change the class structure (e.g., by adding a convenience method), the generated `serialVersionUID` changes.
-   If a class is deserialized with a `serialVersionUID` that does not match the original, an `InvalidClassException` is thrown at runtime.
-   **You must declare an explicit `serialVersionUID`** in every serializable class to prevent this incompatibility.

### 2. Increased Likelihood of Bugs and Security Holes
Serialization is an extralinguistic mechanism for creating objects, separate from constructors. Deserialization is a "hidden constructor" with all the same issues.
-   It is easy to forget that you must ensure deserialization guarantees all of the invariants established by the constructors.
-   Relying on the default deserialization mechanism can easily leave objects open to invariant corruption and illegal access (Item 88).

### 3. Increased Testing Burden
When a serializable class is revised, it is important to check for serialization compatibility between new and old versions.
-   You must test that an instance serialized in a new release can be deserialized in old releases, and vice versa.
-   The amount of testing required is proportional to the product of the number of serializable classes and the number of releases.
-   The need for testing is reduced if a custom serialized form is carefully designed when the class is first written.

---

## When to Implement `Serializable`

Implementing `Serializable` is not a decision to be undertaken lightly. Weigh the costs against the benefits.

**It is essential if a class is to:**
-   Participate in a framework that relies on Java serialization for object transmission or persistence.
-   Be used as a component in another class that must implement `Serializable`.

Historically, value classes (like `BigInteger`) and collection classes implemented `Serializable`. Classes representing active entities, such as thread pools, should rarely implement it.

### `Serializable` and Inheritance
-   **Classes designed for inheritance (Item 19) should rarely implement `Serializable`**, and interfaces should rarely extend it.
-   Violating this rule places a substantial burden on anyone who extends the class or implements the interface.
-   An exception is when a class or interface exists primarily to participate in a framework that requires all participants to be `Serializable`.