#Java #EffectiveJava #BestPractice #ExceptionHandling #ResourceManagement #TryWithResources

Java libraries include many resources that must be closed manually by invoking a `close` method, such as `InputStream`, `OutputStream`, and `java.sql.Connection`. Closing these resources is often overlooked, leading to performance consequences. While finalizers can act as a safety net, they are unreliable (Item 8).

---

## The Problem with `try-finally`

Historically, the `try-finally` statement was the best way to guarantee that a resource would be closed properly.

**Example with a single resource:**
```java
// try-finally - No longer the best way to close resources!
static String firstLineOfFile(String path) throws IOException {
    BufferedReader br = new BufferedReader(new FileReader(path));
    try {
        return br.readLine();
    } finally {
        br.close();
    }
}
```
While this may look acceptable, the code becomes significantly worse when managing multiple resources, requiring nested `try-finally` blocks.

**Example with multiple resources:**
```java
// try-finally is ugly when used with more than one resource!
static void copy(String src, String dst) throws IOException {
    InputStream in = new FileInputStream(src);
    try {
        OutputStream out = new FileOutputStream(dst);
        try {
            byte[] buf = new byte[BUFFER_SIZE];
            int n;
            while ((n = in.read(buf)) >= 0)
                out.write(buf, 0, n);
        } finally {
            out.close();
        }
    } finally {
        in.close();
    }
}
```
This pattern is verbose, hard to read, and historically has been difficult for even experienced programmers to get right.

### A Hidden Flaw: Suppressed Exceptions
Even the correct `try-finally` code has a subtle deficiency. Code in both the `try` block and the `finally` block is capable of throwing exceptions. If the `readLine()` call in the first example throws an exception, and the `close()` call in the `finally` block also throws an exception, the **second exception completely obliterates the first one**.

The original, root-cause exception is lost from the stack trace, which can greatly complicate debugging. While it is possible to write code to suppress the second exception, it is too verbose and was rarely done in practice.

---

## The Solution: `try-with-resources`

Java 7 introduced the `try-with-resources` statement, which solved all of these problems. To be usable with this construct, a resource must implement the `AutoCloseable` interface, which consists of a single `void`-returning `close` method.

If you write a class that represents a resource that must be closed, your class should also implement `AutoCloseable`.

**Example with a single resource:**
```java
// try-with-resources - the best way to close resources!
static String firstLineOfFile(String path) throws IOException {
    try (BufferedReader br = new BufferedReader(new FileReader(path))) {
        return br.readLine();
    }
}
```

**Example with multiple resources:**
```java
// try-with-resources on multiple resources - short and sweet
static void copy(String src, String dst) throws IOException {
    try (InputStream in = new FileInputStream(src);
         OutputStream out = new FileOutputStream(dst)) {
        byte[] buf = new byte[BUFFER_SIZE];
        int n;
        while ((n = in.read(buf)) >= 0)
            out.write(buf, 0, n);
    }
}
```

### Improved Exception Handling
The `try-with-resources` versions are not only shorter and more readable, but they also provide far better diagnostics.

If exceptions are thrown by both the operation within the `try` block and the (invisible) `close` call, the **latter exception is suppressed** in favor of the former. These suppressed exceptions are not discarded; they are printed in the stack trace with a notation that they were suppressed. They can also be accessed programmatically with the `getSuppressed` method, which was added to `Throwable` in Java 7.

### Usage with `catch` Clauses
You can use `catch` clauses with `try-with-resources` statements, just as with regular `try` blocks. This allows you to handle exceptions without adding another layer of nesting.

**Example with a `catch` clause:**
```java
// try-with-resources with a catch clause
static String firstLineOfFile(String path, String defaultVal) {
    try (BufferedReader br = new BufferedReader(new FileReader(path))) {
        return br.readLine();
    } catch (IOException e) {
        return defaultVal;
    }
}
```
---

## Conclusion

**Always use `try-with-resources` in preference to `try-finally`** when working with resources that must be closed. The resulting code is shorter, clearer, and the exceptions it generates are more useful. The `try-with-resources` statement makes it easy to write correct code using resources that must be closed, which was practically impossible using `try-finally`.