#Java #EffectiveJava #BestPractice #Readability #Scope #LocalVariables

By minimizing the scope of local variables, you increase the readability and maintainability of your code and reduce the likelihood of error. This item is similar in nature to Item 15 ("Minimize the accessibility of classes and members").

While older languages like C mandated that local variables be declared at the head of a block, Java lets you declare variables anywhere a statement is legal. The habit of declaring all variables at the top of a method should be broken.

---

## The Primary Technique: Declare Where First Used

**The most powerful technique for minimizing the scope of a local variable is to declare it where it is first used.**

-   If a variable is declared before it is used, it is clutter that distracts the reader.
-   Declaring a variable prematurely can cause its scope to begin too early and end too late. The scope of a local variable extends from its declaration to the end of the enclosing block.
-   If a variable is declared outside the block where it is used, it remains visible after the program exits that block. Accidental use of a variable before or after its intended region of use can have disastrous consequences.

## Initialize Variables at Declaration

**Nearly every local variable declaration should contain an initializer.** If you don't yet have enough information to initialize a variable sensibly, you should postpone the declaration until you do.

One exception to this rule concerns `try-catch` statements. If a variable is initialized by an expression that can throw a checked exception, it must be initialized inside a `try` block. If the value must be used outside of the `try` block, then it must be declared *before* the `try` block, where it cannot yet be sensibly initialized.

---

## Loops and Variable Scope

Loops present a special opportunity to minimize the scope of variables. **Prefer `for` loops to `while` loops**, assuming the loop variable isn't needed after the loop terminates. The `for` loop, in both its traditional and for-each forms, allows you to declare loop variables, limiting their scope to the exact region where they're needed.

**Preferred idiom for iterating over a collection:**
```java
// Preferred idiom for iterating over a collection or array
for (Element e : c) {
    // ... Do Something with e
}
```

If you need access to the iterator, use a traditional `for` loop.
```java
// Idiom for iterating when you need the iterator
for (Iterator<Element> i = c.iterator(); i.hasNext(); ) {
    Element e = i.next();
    // ... Do something with e and i
}
```

### Why `for` is Preferable to `while`

Consider the following code, which contains a copy-and-paste error.
```java
Iterator<Element> i = c.iterator();
while (i.hasNext()) {
    doSomething(i.next());
}
// ...
Iterator<Element> i2 = c2.iterator();
while (i.hasNext()) { // BUG! Uses the old iterator `i`
    doSomethingElse(i2.next());
}
```
The second loop uses the old iterator `i`, which is unfortunately still in scope. The code compiles and runs, but the second loop terminates immediately, giving the false impression that `c2` is empty. This silent error can remain undetected for a long time.

If a similar copy-and-paste error were made with a `for` loop, the resulting code would not compile because the iterator variable from the first loop would not be in scope.
```java
for (Iterator<Element> i = c.iterator(); i.hasNext(); ) {
    Element e = i.next();
    // ...
}
// ...
// Compile-time error - cannot find symbol i
for (Iterator<Element> i2 = c2.iterator(); i.hasNext(); ) {
    // ...
}
```

A `for` loop is also shorter than a `while` loop, which enhances readability.

Another useful `for` loop idiom minimizes scope and avoids redundant computations:
```java
// Loop with multiple variables to avoid redundant computation
for (int i = 0, n = expensiveComputation(); i < n; i++) {
    // ... Do something with i
}
```
Here, both `i` and `n` have exactly the right scope. The variable `n` stores the limit, avoiding the cost of a redundant method invocation in every iteration. Use this idiom if the loop test involves a method invocation that is guaranteed to return the same result on each iteration.

---

## Keep Methods Small and Focused

A final technique to minimize the scope of local variables is to **keep methods small and focused**. If you combine two activities in the same method, local variables relevant to one activity may be in the scope of the code performing the other. To prevent this, separate the method into two distinct methods, one for each activity.