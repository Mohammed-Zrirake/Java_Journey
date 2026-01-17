#Java #EffectiveJava #BestPractice #Libraries #CodeReuse

Do not reinvent the wheel. Before writing your own implementation for a common task, check if a facility already exists in the standard libraries.

---

## The Danger of Ad Hoc Implementations

Many programmers, when faced with a common task, will write their own implementation. Consider a method to generate a random integer between zero and some upper bound.

**A Common but Deeply Flawed Implementation:**
```java
// Common but deeply flawed!
static Random rnd = new Random();

static int random(int n) {
    return Math.abs(rnd.nextInt()) % n;
}
```
This method has three serious flaws:
1.  If `n` is a small power of two, the sequence of random numbers will repeat after a short period.
2.  If `n` is not a power of two, some numbers will be returned more frequently than others. In a test generating one million random numbers where `n = 2 * (Integer.MAX_VALUE / 3)`, about two-thirds of the numbers will fall in the lower half of the range.
3.  On rare occasions, it can fail catastrophically. If `rnd.nextInt()` returns `Integer.MIN_VALUE`, `Math.abs` will also return `Integer.MIN_VALUE` (a negative number). The remainder operator (`%`) will then return a negative number (assuming `n` is not a power of two), which is outside the specified range.

The library provides a solution that has been designed, implemented, and tested by experts: `Random.nextInt(int)`. This method does not have these flaws.

> [!tip]
> As of Java 7, you should no longer use `Random`. For most uses, the random number generator of choice is `ThreadLocalRandom`. For fork-join pools and parallel streams, use `SplittableRandom`.

---

## Advantages of Using Standard Libraries

1.  **You take advantage of the knowledge of experts** and the experience of those who used the library before you. Library code is vetted, tested, and will be fixed in future releases if flaws are found.
2.  **You don’t have to waste time** writing ad hoc solutions to problems that are only marginally related to your work. This lets you focus on your application's unique logic.
3.  **Performance tends to improve over time** with no effort on your part. Libraries have a strong incentive to improve performance and are often rewritten and optimized over a series of releases.
4.  **They tend to gain functionality over time.** The developer community will make it known if a library is missing a feature, and it may get added in a subsequent release. For example, `InputStream.transferTo`, added in Java 9, greatly simplifies reading the contents of a URL.
5.  **You place your code in the mainstream.** Such code is more easily readable, maintainable, and reusable by other developers.

## Staying Abreast of the Libraries

Numerous features are added to the libraries in every major release. It pays to keep abreast of these additions. Each time there is a major release of the Java platform, a web page is published describing its new features, and these pages are well worth reading.

While the libraries are too big to study all the documentation, every programmer should be familiar with the basics of:
-   `java.lang`
-   `java.util` (including the Collections Framework and `java.util.concurrent`)
-   `java.io`

The streams library (Items 45–48) should also be part of every programmer's basic toolkit.

---

## When to Implement Your Own Solution

Occasionally, a library facility can fail to meet your needs, especially if your needs are highly specialized.
1.  Your first impulse should be to use the libraries.
2.  If you've looked and a standard library doesn't meet your needs, your next choice should be to look in high-quality third-party libraries, such as Google's Guava.
3.  If you cannot find the functionality you need in any appropriate library, you may have no choice but to implement it yourself.

---

## Conclusion

Don't reinvent the wheel. If you need to do something that seems reasonably common, there may already be a facility in the libraries that does what you want. If there is, use it; if you don't know, check. Generally speaking, library code is likely to be better than code you'd write yourself and is likely to improve over time.