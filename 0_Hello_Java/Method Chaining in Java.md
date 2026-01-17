#CoreConcept #Java #ProgrammingFundamentals #CodeStyle

> Method chaining is a stylistic technique where multiple methods are called sequentially on an object in a single statement. This is possible when each method in the chain returns an object, allowing the next method to be called on that result.

---

## ⚙️ The Core Concept

The fundamental rule of method chaining is simple:

> If a method returns an object, you can immediately call another method on that returned object.

This pattern is especially common with **immutable objects** (like `String` and `BigDecimal`) and with classes that implement the **Builder Pattern**.

---

### 💡 Example: `BigDecimal`

The `BigDecimal` class is a perfect example because its methods (`add`, `multiply`, `setScale`, etc.) are designed to return a *new* `BigDecimal` instance, making them ideal for chaining.

**❌ Without Method Chaining:**

This approach requires creating intermediate variables for each step, which can add unnecessary clutter to your code.
```java
BigDecimal price = new BigDecimal("19.99");
BigDecimal tax = new BigDecimal("1.05");

BigDecimal priceWithTax = price.multiply(tax); // Step 1, new variable
BigDecimal roundedPrice = priceWithTax.setScale(2, RoundingMode.HALF_UP); // Step 2, another new variable

System.out.println(roundedPrice); // Output: 21.00
```

**✅ With Method Chaining:**

This version is more concise, easier to read as a single flow of transformations, and avoids temporary variables.
```java
BigDecimal price = new BigDecimal("19.99");
BigDecimal tax = new BigDecimal("1.05");

BigDecimal finalPrice = price.multiply(tax)
                              .setScale(2, RoundingMode.HALF_UP); // Chained!

System.out.println(finalPrice); // Output: 21.00
```

---

### 💡 Example: `StringBuilder
`
`StringBuilder` is another classic example. Its `append`, `insert`, and `delete` methods are designed to return a reference to the `StringBuilder` instance itself (`return this;`), specifically to enable this fluent, chained style.

```java
StringBuilder sb = new StringBuilder();

// Chaining multiple append calls
sb.append("Hello")
  .append(", ")
  .append("World!")
  .append("\n");

System.out.print(sb.toString()); // Output: Hello, World!
```

---

> [!tip] Fluent APIs
> When an entire class is intentionally designed around method chaining, it's often called a **Fluent API**. The goal is to make the code read more like a natural language sentence. The Builder Pattern is a common example of a Fluent API.
>
> ```java
> // A Fluent API in action (Builder Pattern)
> Order order = new Order.Builder()
>       .withCustomer("Jane Doe")
>       .addItem("Laptop", 1, 1200.00)
>       .withShippingAddress("123 Main St")
>       .build();
> ```