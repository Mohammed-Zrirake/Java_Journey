#Java #EffectiveJava #BestPractice #Streams #Concurrency #Parallelism

Java has a long history of providing facilities to ease concurrent programming, culminating in Java 8 with streams, which can be parallelized with a single call to the `parallel()` method. However, writing concurrent programs that are correct and fast is as difficult as ever. Safety and liveness violations are a fact of life, and parallel stream pipelines are no exception.

**Do not parallelize stream pipelines indiscriminately. The performance consequences may be disastrous.**

---

## The Danger of Naive Parallelization

Consider this program to generate Mersenne primes from Item 45:
```java
primes().map(p -> TWO.pow(p.intValueExact()).subtract(ONE))
    .filter(mersenne -> mersenne.isProbablePrime(50))
    .limit(20)
    .forEach(System.out::println);

static Stream<BigInteger> primes() {
    return Stream.iterate(TWO, BigInteger::nextProbablePrime);
}
```
Naively adding a `.parallel()` call to this pipeline might seem like an easy way to speed it up. Instead, it can cause a **liveness failure**: the program prints nothing, but CPU usage spikes indefinitely.

The problem is that the streams library has no idea how to parallelize this pipeline, and its heuristics fail.
-   The source is `Stream.iterate`, which is inherently sequential.
-   The intermediate operation `limit` is used, which is difficult to parallelize effectively.

The default parallelization strategy deals with `limit` by processing extra elements and discarding unneeded results. In this specific case, the cost of computing each successive Mersenne prime is roughly double the previous one. The cost of computing a single extra element is roughly equal to the cost of all previous elements combined, bringing the automatic parallelization algorithm to its knees.

---

## When is Parallelism Effective?

### Favorable Data Sources
Performance gains from parallelism are best on streams over data sources that can be **accurately and cheaply split** into subranges. This task is performed by a **spliterator**.

Good data sources include:
-   `ArrayList`, `HashMap`, `HashSet`, `ConcurrentHashMap`
--   arrays
-   `int` ranges and `long` ranges

These data structures also provide good-to-excellent **locality of reference**, which is critically important for parallel performance. Without it, threads spend much of their time idle, waiting for data to be transferred from memory into the processor's cache. Primitive arrays have the best locality of reference.

### Favorable Terminal Operations
The nature of the terminal operation also affects the effectiveness of parallel execution.
-   **Good candidates for parallelism are reductions**, where elements are combined. This includes `Stream`'s `reduce` methods and prepackaged reductions like `min`, `max`, `count`, and `sum`.
-   **Short-circuiting operations** like `anyMatch`, `allMatch`, and `noneMatch` are also amenable to parallelism.
-   **Poor candidates for parallelism are mutable reductions**, such as those performed by `Stream.collect()`, because the overhead of combining the collections is costly.

### Sufficient Work
You won't get a good speedup from parallelization unless the pipeline is doing enough real work to offset the costs associated with parallelism (thread coordination, etc.). As a rough estimate, the number of elements in the stream times the number of lines of code executed per element should be at least **100,000**.

### An Example of Effective Parallelism
Consider a function for computing π(n), the number of primes less than or equal to n.
```java
// Prime-counting stream pipeline - benefits from parallelization
static long pi(long n) {
    return LongStream.rangeClosed(2, n)
        .parallel() // Adding this call can yield significant speedup
        .mapToObj(BigInteger::valueOf)
        .filter(i -> i.isProbablePrime(50))
        .count();
}
```
In this case, the source (`LongStream.rangeClosed`) is easily splittable, the terminal operation (`count`) is a simple reduction, and the work per element (`isProbablePrime`) is significant. This can lead to near-linear speedup with the number of processor cores.

---

## Dangers Beyond Performance

### Safety Failures (Incorrect Results)
Parallelizing a stream can lead to incorrect results and unpredictable behavior if the programmer-supplied function objects (mappers, filters, etc.) are not written correctly.
-   The `Stream` specification places stringent requirements on these functions. For example, functions passed to `reduce` must be **associative, non-interfering, and stateless**.
-   If you violate these requirements, a sequential pipeline may still produce the correct result, but a parallelized one will likely fail, perhaps catastrophically.
-   The `forEach` terminal operation does not guarantee order in a parallel stream. To preserve encounter order, you must use `forEachOrdered`.

### Parallelizing Random Number Streams
If you parallelize a stream of random numbers:
-   Use a `SplittableRandom` instance, which is designed for this use and can achieve linear speedup.
-   Do not use `ThreadLocalRandom`, which is designed for single-thread use.
-   Do not use `Random`, as it synchronizes on every operation, resulting in parallelism-killing contention.

---

## Conclusion

Parallelizing a stream is strictly a **performance optimization**.
-   Do not attempt to parallelize a stream pipeline unless you have good reason to believe it will preserve correctness and increase speed.
-   The cost of inappropriate parallelization can be a program failure or a performance disaster.
-   If you believe parallelism is justified:
    1.  Ensure your code remains correct when run in parallel.
    2.  Do careful performance measurements before and after the change, under realistic conditions.
    3.  If—and only if—your code remains correct and experiments confirm a performance benefit, then parallelize the stream in production code.