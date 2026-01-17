#CoreConcept #Java #ProgrammingFundamentals #DataStructures #Array

>  An **array** is a fixed-size, ordered collection of elements that are all of the **same type**. They are the most basic and memory-efficient way to store a group of items in Java.

---

## 1. 📜 Declaration and Creation

### Declaring an Array

An array is declared by specifying the element type followed by square brackets `[]`.

```java
// Preferred syntax: brackets after the type
int[] primes;
Product[] products;

// Also valid, but less common: brackets after the variable name
int primes_alt[]; 
```

### Creating an Array (Instantiation)

Arrays are objects, so they must be created with the `new` keyword. At creation, you **must** specify the size of the array.

```java
// Creates an int array with a fixed size of 4
primes = new int[4]; 

// Creates a Product array that can hold 3 object references
products = new Product[3];
```


> [!warning] 🧊 Fixed Size
> Once an array object is created, its **length is fixed and cannot be changed**.

---

## 2. 🎯 Indexing and Access

-   Array indexing is **zero-based**. The first element is at index `0`.
-   The last valid index is always `length - 1`.
    -   An array of size 4 has valid indices: `0`, `1`, `2`, `3`.

### Default Values
When an array is created with `new`, its elements are automatically initialized to their default values:
-   **Primitive numeric types (`int`, `double`, etc.):** `0` or `0.0`
-   **`boolean`:** `false`
-   **`char`:** `'\u0000'` (the null character)
-   **Object types (`String`, `Product`, etc.):** `null`

### Accessing and Modifying Elements
You use square brackets `[]` to access or modify the element at a specific index.

```java
int[] primes = new int[4]; // All elements are initially 0

// Modifying elements
primes[0] = 2;
primes[1] = 3;
// primes[2] is still 0
primes[3] = 7;

// Performing operations on elements
primes[2] = primes[1] + 2; // primes[2] is now 5
```

For object arrays, you assign object references to the slots.
```java
Product[] products = new Product[3]; // All elements are initially null
products[0] = new Product("Tea");
products[2] = new Product("Coffee");

// Accessing an object's method via the array
products[0].setPrice(new BigDecimal("1.99"));
```

---

## 3. 🚨 Common Mistakes

1.  **`ArrayIndexOutOfBoundsException`:** This runtime error occurs if you try to access an index that is less than `0` or greater than or equal to `array.length`.

    ```java
    int[] primes = new int[4];
    primes[4] = 11; // THROWS Exception, as the last valid index is 3.
    ```

2.  **`NullPointerException`:** This runtime error occurs if you try to call a method on an array element that is `null`.

    ```java
    Product[] products = new Product[3];
    // products[1] is currently null.
    products[1].setPrice(new BigDecimal("2.50")); // THROWS Exception
    ```

---

## 4. 💡 Combined Declaration and Initialization

You can combine the declaration, creation, and population of an array into a single, concise line.

-   **Declare and initialize separately:**

    ```java
    int[] primes;
    primes = new int[3];
    ```
-   **Declare and initialize in one step:**

    ```java
    int[] primes = new int[3];
    ```
-   **Declare, initialize, and populate at once (Array Initializer):**

    > This special syntax infers the size of the array from the number of elements you provide. The `new int[]` part is not needed.

    ```java
    int[] primes = {2, 3, 5, 7, 11}; // Creates an array of size 5

    Product[] products = {
        new Product("Tea"), 
        new Food("Cake"), 
        new Drink("Juice")
    };
    ```