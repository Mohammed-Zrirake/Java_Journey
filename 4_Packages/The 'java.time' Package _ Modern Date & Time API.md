#CoreConcept #Java #JDK #API #DateTime

> Introduced in Java 8, the `java.time` package is the modern, immutable, and far superior replacement for the old `java.util.Date`. It provides a rich set of classes for handling dates, times, and date-time combinations with precision and clarity.

---

## ⚙️ The Core Classes

The `java.time` API separates the concepts of date, time, and date-time into distinct, immutable classes.

| Class | Represents | Example Value |
| :--- | :--- | :--- |
| `LocalDate` | A date without time or timezone. | `2024-02-11` |
| `LocalTime` | A time without a date or timezone. | `14:30:15.123` |
| `LocalDateTime`| A date and time combined, without a timezone. | `2024-02-11T14:30:15.123` |

> [!tip] 💡 `java.util.Date` vs. `java.time`
> The older `java.util.Date` class was problematic because it confusingly represented a specific instant in time (date *and* time) and was mutable, leading to bugs. The new API is a huge improvement.

---

## 🏗️ Creating Instances

### `now()` Method: The Current Moment

The simplest way to get the current date and/or time.

```java
LocalDate today = LocalDate.now(); // Gets the current date from the system clock
LocalTime now = LocalTime.now();     // Gets the current time
LocalDateTime currentDateTime = LocalDateTime.now(); // Gets both
```

### `of()` Method: A Specific Moment

Used to construct a date or time with precise values.

```java
LocalDate electionDay = LocalDate.of(2024, 11, 5); // Year, Month, Day
LocalTime meetingTime = LocalTime.of(14, 30);      // Hour, Minute
```

### Combining Date and Time

You can easily combine or extract date and time components.

```java
LocalDate date = LocalDate.of(2024, 12, 25);
LocalTime time = LocalTime.of(8, 0);

// Combine a date and time to create a LocalDateTime
LocalDateTime christmasMorning = date.atTime(time);
// Or: LocalDateTime christmasMorning = LocalDateTime.of(date, time);

// Extract parts from a LocalDateTime
LocalDate extractedDate = christmasMorning.toLocalDate(); // returns the date part
LocalTime extractedTime = christmasMorning.toLocalTime(); // returns the time part
```

---

## 🧊 Immutability and Modification

All `java.time` objects are **immutable**. Any modification method does not change the original object; it returns a **new** object with the modified value.

### Modification Methods

-   **`plus...()`:** Adds a duration. `plusDays(3)`, `plusHours(2)`
-   **`minus...()`:** Subtracts a duration. `minusWeeks(1)`, `minusSeconds(30)`
-   **`with...()`:** Replaces a specific component of the date/time. `withYear(2025)`, `withMinute(0)`

### 🔗 Method Chaining

Because these methods return new objects, they are perfect for **[[Method Chaining in Java|method chaining]]**.

```java
LocalDateTime now = LocalDateTime.now(); // e.g., 2024-10-26T15:45:00

// Create a new object representing a deadline
LocalDateTime deadline = now.plusDays(2)     // Add 2 days
                            .withHour(10)     // Set the hour to 10
                            .withMinute(0)    // Set the minute to 0
                            .minusSeconds(1); // Subtract one second

// deadline is now e.g., 2024-10-28T09:59:59
// The original 'now' object is completely unchanged.
```

---

## 🔍 Extracting and Comparing

### Extracting Components

You can easily get individual parts of a date-time object.

```java
LocalDateTime dt = LocalDateTime.now();
int year = dt.getYear();
Month month = dt.getMonth(); // Returns the Month enum (e.g., OCTOBER)
int day = dt.getDayOfMonth();
int hour = dt.getHour();
```

### Comparison

Simple, readable methods for comparing two date-time objects.

```java
LocalDate date1 = LocalDate.of(2024, 1, 1);
LocalDate date2 = LocalDate.of(2024, 1, 31);

boolean isBefore = date1.isBefore(date2); // true
boolean isAfter = date1.isAfter(date2);   // false
```