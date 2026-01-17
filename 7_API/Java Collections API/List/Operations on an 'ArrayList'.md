#CoreConcept #Java #DataStructures #Collections #List #ArrayList

>  The `ArrayList` class provides a rich set of methods for adding, modifying, removing, and searching for elements within an ordered, index-based collection.

---

### 💡 The Setup

All examples will use the following `ArrayList` as a starting point:
```java
List<String> planets = new ArrayList<>();
planets.add("Mercury");
planets.add("Venus");
planets.add("Earth");
// Current state: ["Mercury", "Venus", "Earth"]
```

---

## 1. ➕ Adding Elements

### `add(element)`

> Appends the specified element to the **end** of the list.

```java
planets.add("Mars");
// planets is now: ["Mercury", "Venus", "Earth", "Mars"]
```

### `add(index, element)`

> Inserts the specified element at the given `index`, shifting the element currently at that position (and any subsequent elements) to the right.

```java
planets.add(1, "New Planet");
// planets is now: ["Mercury", "New Planet", "Venus", "Earth"]
```

> [!tip] 💡 Adding `null`
> `ArrayList` allows you to add `null` values. This can be used if you need a placeholder or a "gap" in your list.
> ```java
> planets.add(null);
> // planets is now: ["Mercury", "Venus", "Earth", null]
> ```

---

## 2. ✍️ Modifying Elements (`set`)

> The `set(index, element)` method **replaces** the element at the specified position with the new element.

```java
planets.set(2, "Red Planet");
// planets is now: ["Mercury", "Venus", "Red Planet"]
// "Earth" has been replaced.
```

---

## 3. ➖ Removing Elements

### `remove(index)`

> Removes the element at the specified index. Subsequent elements are shifted to the left.

```java
planets.remove(1); // Removes "Venus"
// planets is now: ["Mercury", "Earth"]
```

### `remove(Object)`

> Removes the **first occurrence** of the specified object from the list, if it is present. It uses the `.equals()` method to find the object.

```java
planets.add("Venus"); // Add it back for the example
// planets is now: ["Mercury", "Venus", "Earth", "Venus"]
planets.remove("Venus"); // Removes the FIRST "Venus" at index 1
// planets is now: ["Mercury", "Earth", "Venus"]
```

---

## 4. 🔍 Searching for Elements

### `contains(element)`
> Returns `true` if the list contains the specified element, `false` otherwise.

```java
boolean hasEarth = planets.contains("Earth"); // true
boolean hasPluto = planets.contains("Pluto"); // false
```

### `indexOf(element)`

> Returns the index of the **first occurrence** of the specified element, or `-1` if the list does not contain the element.

```java
int earthIndex = planets.indexOf("Earth"); // 2
int plutoIndex = planets.indexOf("Pluto"); // -1
```

---

## 5. 📥 Retrieving Elements (`get`)

> The `get(index)` method returns the element at the specified position in the list.

```java
String firstPlanet = planets.get(0); // "Mercury"
```

---

## 6. ⚖️ The Index Rules

> `ArrayList` requires its indices to be **continuous**. You cannot create gaps when adding new elements.

-   The highest index you can `add` to is `list.size()`. This effectively appends the element to the end.

> [!danger] 🚨 `IndexOutOfBoundsException`
> Attempting to `add`, `set`, `get`, or `remove` using an index that is out of the valid range will throw an `IndexOutOfBoundsException`.

**💡 Example:**

```java
List<String> list = new ArrayList<>();
list.add("A"); // size is 1, valid indices are {0}
list.add("B"); // size is 2, valid indices are {0, 1}

list.add(2, "C"); // OK: Adds at the end, new size is 3.

list.add(4, "D"); // THROWS IndexOutOfBoundsException!
                  // You cannot add at index 4 because index 3 doesn't exist yet.
```