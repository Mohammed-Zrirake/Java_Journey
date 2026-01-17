#Java #EffectiveJava #BestPractice #API_Design #Encapsulation #Accessors

Occasionally, you may be tempted to write degenerate classes that serve only to group instance fields, exposing them publicly.

**Incorrect Example - Degenerate Public Class:**
```java
// Degenerate classes like this should not be public!
class Point {
    public double x;
    public double y;
}
```
Because the data fields of such classes are accessed directly, these classes do not offer the benefits of encapsulation (Item 15).
-   You can't change the internal representation without changing the API.
-   You can't enforce invariants.
-   You can't take auxiliary action when a field is accessed.

The correct approach for public classes is to use private fields with public accessor methods (getters) and, for mutable classes, mutators (setters).

**Correct Example - Encapsulated Class:**
```java
// Encapsulation of data by accessor methods and mutators
class Point {
    private double x;
    private double y;

    public Point(double x, double y) {
        this.x = x;
        this.y = y;
    }

    public double getX() { return x; }
    public double getY() { return y; }

    public void setX(double x) { this.x = x; }
    public void setY(double y) { this.y = y; }
}
```

---

## Public Classes vs. Package-Private Classes

The advice to use accessor methods applies strictly to **`public`** classes. If a class is accessible outside its package, you must provide accessor methods to preserve the flexibility to change the class’s internal representation. If a `public` class exposes its data fields, all hope of changing its representation is lost because client code can be distributed far and wide.

However, if a class is **`package-private`** or is a **`private` nested class**, there is nothing inherently wrong with exposing its data fields, assuming they adequately describe the abstraction.
-   This approach generates less visual clutter than using accessors.
-   While the client code is tied to the internal representation, that code is confined to the package (or enclosing class) where the change can be managed.

> [!warning] Cautionary Tales
> Several classes in the Java platform libraries, such as `java.awt.Point` and `java.awt.Dimension`, violate this advice by exposing fields directly. These should be regarded as cautionary tales, not examples to be emulated. The decision to expose the internals of `Dimension` resulted in a serious performance problem that persists today.

---

## Public `final` Fields

While it's never a good idea for a public class to expose mutable fields, it is less harmful if the fields are immutable (declared `final`).
-   You still can't change the representation or take action on access.
-   You **can** enforce invariants.

**Example with Exposed Immutable Fields:**
```java
// Public class with exposed immutable fields - questionable
public final class Time {
    private static final int HOURS_PER_DAY    = 24;
    private static final int MINUTES_PER_HOUR = 60;

    public final int hour;
    public final int minute;

    public Time(int hour, int minute) {
        if (hour < 0 || hour >= HOURS_PER_DAY)
            throw new IllegalArgumentException("Hour: " + hour);
        if (minute < 0 || minute >= MINUTES_PER_HOUR)
            throw new IllegalArgumentException("Min: " + minute);
        this.hour = hour;
        this.minute = minute;
    }
    // ... Remainder omitted
}
```
This class can guarantee that each instance represents a valid time by checking the invariants in its constructor. However, it is still questionable because it locks the class into a specific internal representation.

---

## Conclusion

-   **Public classes should never expose mutable fields.**
-   It is less harmful, though still questionable, for public classes to expose immutable (`final`) fields.
-   It is sometimes desirable for `package-private` or `private` nested classes to expose fields, whether mutable or immutable.