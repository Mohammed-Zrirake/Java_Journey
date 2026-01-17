#Java #EffectiveJava #BestPractice #FloatingPoint #BigDecimal

The `float` and `double` types are designed primarily for scientific and engineering calculations. They perform binary floating-point arithmetic, which furnishes accurate approximations quickly over a broad range of magnitudes. They do not, however, provide exact results and should not be used where exact results are required.

The `float` and `double` types are particularly ill-suited for monetary calculations because it is impossible to represent 0.1 (or any other negative power of ten) as a `float` or `double` exactly.

---

## The Problem with Floating-Point for Exact Calculations

Using `float` or `double` for calculations that require precision, such as monetary calculations, will lead to incorrect results due to representation errors.

**Example 1: Simple Subtraction**
```java
System.out.println(1.03 - 0.42);
```
**Output:** `0.6100000000000001`

**Example 2: Repeated Subtraction**
```java
System.out.println(1.00 - 9 * 0.10);
```
**Output:** `0.09999999999999998`

Rounding the final result does not always work, as inaccuracies can accumulate during intermediate calculations.

**Example 3: A Loop with Monetary Calculation**
```java
// Broken - uses floating point for monetary calculation!
public static void main(String[] args) {
    double funds = 1.00;
    int itemsBought = 0;
    for (double price = 0.10; funds >= price; price += 0.10) {
        funds -= price;
        itemsBought++;
    }
    System.out.println(itemsBought + " items bought.");
    System.out.println("Change: $" + funds);
}
```
**Incorrect Output:**
```
3 items bought.
Change: $0.3999999999999999
```
The correct answer is 4 items bought with $0.00 change.

---

## Solutions for Exact Calculations

The right way to solve this problem is to use `BigDecimal`, `int`, or `long`.

### 1. Using `BigDecimal`
`BigDecimal` provides exact results for arithmetic operations.

**Corrected Candy-Buying Program with `BigDecimal`:**
```java
public static void main(String[] args) {
    final BigDecimal TEN_CENTS = new BigDecimal(".10");

    int itemsBought = 0;
    BigDecimal funds = new BigDecimal("1.00");
    for (BigDecimal price = TEN_CENTS;
         funds.compareTo(price) >= 0;
         price = price.add(TEN_CENTS)) {
        funds = funds.subtract(price);
        itemsBought++;
    }
    System.out.println(itemsBought + " items bought.");
    System.out.println("Money left over: $" + funds);
}
```
**Correct Output:**
```
4 items bought.
Money left over: $0.00
```
> [!important]
> Note that `BigDecimal`'s `String` constructor (`new BigDecimal("1.00")`) is used rather than its `double` constructor. This is required to avoid introducing inaccurate values into the computation from the start.

**Disadvantages of `BigDecimal`:**
-   It is less convenient to use than primitive arithmetic types.
-   It is significantly slower.

### 2. Using `int` or `long`
An alternative is to use `int` or `long` and keep track of the decimal point yourself. For monetary calculations, the obvious approach is to perform all computations in cents instead of dollars.

**Corrected Candy-Buying Program with `int`:**
```java
public static void main(String[] args) {
    int itemsBought = 0;
    int funds = 100; // in cents
    for (int price = 10; funds >= price; price += 10) {
        funds -= price;
        itemsBought++;
    }
    System.out.println(itemsBought + " items bought.");
    System.out.println("Cash left over: " + funds + " cents");
}
```
This approach is much faster than using `BigDecimal` but requires the programmer to manage the scale of the numbers manually.

---

## Conclusion

-   **Do not use `float` or `double` for any calculations that require an exact answer.**
-   **Use `BigDecimal`** if you want the system to keep track of the decimal point and you don't mind the inconvenience and performance cost. `BigDecimal` also gives you full control over rounding, with eight rounding modes, which is useful for business calculations with legally mandated rounding behavior.
-   **Use `int` or `long`** if performance is of the essence, you don't mind keeping track of the decimal point yourself, and the quantities aren't too large.
    -   Use `int` if the quantities do not exceed nine decimal digits.
    -   Use `long` if the quantities do not exceed eighteen decimal digits.
    -   Use `BigDecimal` if the quantities might exceed eighteen digits.