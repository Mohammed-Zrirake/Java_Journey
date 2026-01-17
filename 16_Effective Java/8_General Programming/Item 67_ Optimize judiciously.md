#Java #EffectiveJava #BestPractice #Performance #Optimization #Profiling

There are three well-known aphorisms concerning optimization:
-   "More computing sins are committed in the name of efficiency (without necessarily achieving it) than for any other single reason—including blind stupidity." —William A. Wulf
-   "We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil." —Donald E. Knuth
-   "We follow two rules in the matter of optimization: Rule 1. Don’t do it. Rule 2 (for experts only). Don’t do it yet—that is, not until you have a perfectly clear and unoptimized solution." —M. A. Jackson

These aphorisms tell a deep truth about optimization: it is easy to do more harm than good, especially if you optimize prematurely. You may produce software that is neither fast nor correct and cannot easily be fixed.

---

## The Guiding Principle: Good Programs Before Fast Programs

Do not sacrifice sound architectural principles for performance. **Strive to write good programs rather than fast ones.** If a good program is not fast enough, its architecture will allow it to be optimized. Good programs embody the principle of information hiding (Item 15), localizing design decisions so they can be changed without affecting the rest of the system.

This does not mean you can ignore performance concerns until your program is complete. Pervasive architectural flaws that limit performance can be impossible to fix without a rewrite. Therefore, you must **think about performance during the design process.**

Strive to avoid design decisions that limit performance. The components of a design that are most difficult to change after the fact are those specifying interactions between components and with the outside world. Chief among these are:
-   APIs
-   Wire-level protocols
-   Persistent data formats

### Performance Consequences of API Design
The effects of API design on performance are very real.
-   Making a public type mutable may require a lot of needless defensive copying (Item 50).
-   Using inheritance where composition would be appropriate can tie a class to its superclass, limiting performance (Item 18).
-   Using an implementation type rather than an interface in an API ties you to a specific implementation, even if faster ones are written later (Item 64).

**Example:** The `getSize` method in `java.awt.Component` was designed to return a mutable `Dimension` instance. This forced every implementation to allocate a new `Dimension` on every invocation, causing significant performance harm. A better API design would have been to make `Dimension` immutable or to provide methods returning the primitive components.

It is a very bad idea to warp an API to achieve a specific performance goal. The underlying performance issue may be fixed in a future platform release, but the warped API and its support headaches will be with you forever. Luckily, good API design is generally consistent with good performance.

---

## The Optimization Process

Once you have a clear, concise, and well-structured implementation, and if you are not satisfied with its performance, then it may be time to consider optimization.

### Measure Before and After
**Measure performance before and after each attempted optimization.** Often, attempted optimizations have no measurable effect or can even make performance worse. It is difficult to guess where a program is spending its time. Common wisdom says that programs spend 90 percent of their time in 10 percent of their code.

### Use Profiling Tools
**Profiling tools** can help you decide where to focus your optimization efforts. They provide runtime information, such as how much time each method is consuming and how many times it is invoked.
-   A profiler can alert you to the need for algorithmic changes. If a quadratic (or worse) algorithm exists, no amount of low-level tuning will fix the problem. You must replace the algorithm with a more efficient one.
-   The Java Microbenchmark Harness (JMH) is a framework that provides unparalleled visibility into the detailed performance of Java code.

### The Unpredictability of Java's Performance Model
The need to measure is even greater in Java than in languages like C and C++.
-   Java has a weaker performance model; the relative cost of various primitive operations is less well-defined.
-   The "abstraction gap" between the written code and the executed CPU instructions is greater, making it difficult to reliably predict the performance consequences of optimizations.
-   The performance model varies from JVM implementation to implementation, from release to release, and from processor to processor. If your program will run on multiple platforms, you must measure its performance on each.

---

## Conclusion

-   Do not strive to write fast programs—strive to write good ones; speed will follow.
-   Think about performance during the design of systems, especially APIs, wire-level protocols, and persistent data formats.
-   When you have finished building the system, measure its performance.
-   If it’s fast enough, you’re done.
-   If not, locate the source of the problem with a profiler and optimize the relevant parts. The first step is to examine your choice of algorithms.
-   Repeat this process as necessary, measuring the performance after every change, until you are satisfied.