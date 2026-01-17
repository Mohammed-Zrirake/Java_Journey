#Java #EffectiveJava #BestPractice #Streams #Lambdas #FunctionalProgramming

The streams API, added in Java 8, eases the task of performing bulk operations, sequentially or in parallel.

---

## The Anatomy of a Stream Pipeline

The API provides two key abstractions:
-   **Stream:** Represents a finite or infinite sequence of data elements.
-   **Stream Pipeline:** Represents a multistage computation on these elements.

A stream pipeline consists of:
1.  A **source stream** (from a collection, array, file, etc.).
2.  Zero or more **intermediate operations** (e.g., `map`, `filter`). Each transforms the stream.
3.  One **terminal operation** (e.g., `collect`, `forEach`, `count`). This performs a final computation and initiates the pipeline's execution.

Stream pipelines are evaluated **lazily**; evaluation doesn't start until the terminal operation is invoked. A pipeline without a terminal operation is a silent no-op. The API is **fluent**, allowing calls to be chained together.

## The Danger of Overusing Streams

While practically any computation can be performed with streams, just because you *can* doesn't mean you *should*. When used appropriately, streams make programs shorter and clearer. When used inappropriately, they can make programs difficult to read and maintain.

**Example: Anagrams**
Consider a program to find anagram groups in a dictionary.

**Iterative Approach:** This version is clear and easy to follow.
```java
public class Anagrams {
    public static void main(String[] args) throws IOException {
        File dictionary = new File(args[0]);
        int minGroupSize = Integer.parseInt(args[1]);
        Map<String, Set<String>> groups = new HashMap<>();
        try (Scanner s = new Scanner(dictionary)) {
            while (s.hasNext()) {
                String word = s.next();
                groups.computeIfAbsent(alphabetize(word),
                    (unused) -> new TreeSet<>()).add(word);
            }
        }
        for (Set<String> group : groups.values())
            if (group.size() >= minGroupSize)
                System.out.println(group.size() + ": " + group);
    }
    private static String alphabetize(String s) { /* ... */ }
}
```

**Stream-heavy Approach (Overuse):** This version is shorter but significantly less readable.
```java
// Overuse of streams - don't do this!
public class Anagrams {
    public static void main(String[] args) throws IOException {
        Path dictionary = Paths.get(args[0]);
        int minGroupSize = Integer.parseInt(args[1]);
        try (Stream<String> words = Files.lines(dictionary)) {
            words.collect(
                groupingBy(word -> word.chars().sorted()
                    .collect(StringBuilder::new,
                        (sb, c) -> sb.append((char) c),
                        StringBuilder::append).toString()))
            .values().stream()
            .filter(group -> group.size() >= minGroupSize)
            .map(group -> group.size() + ": " + group)
            .forEach(System.out::println);
        }
    }
}
```

**A Tasteful, Hybrid Approach:** This version uses streams where they add clarity without sacrificing it.
```java
// Tasteful use of streams enhances clarity and conciseness
public class Anagrams {
    public static void main(String[] args) throws IOException {
        Path dictionary = Paths.get(args[0]);
        int minGroupSize = Integer.parseInt(args[1]);
        try (Stream<String> words = Files.lines(dictionary)) {
            words.collect(groupingBy(word -> alphabetize(word)))
                .values().stream()
                .filter(group -> group.size() >= minGroupSize)
                .forEach(g -> System.out.println(g.size() + ": " + g));
        }
    }
}
```
Using helper methods (like `alphabetize`) is even more important for readability in stream pipelines than in iterative code because pipelines lack explicit type information and named temporary variables.

> [!warning]
> Refrain from using streams to process `char` values. The `String.chars()` method returns an `IntStream`, not a `Stream<Character>`. This can lead to confusing behavior, such as printing the integer values of characters instead of the characters themselves.

---

## Heuristics for Choosing Streams vs. Iteration

### What You Can't Do from Function Objects
There are some things you can do from code blocks that you can't do from function objects (lambdas):
-   You cannot read or modify non-`final` or non-effectively-`final` local variables.
-   You cannot `return` from the enclosing method, `break` or `continue` an enclosing loop, or `throw` a checked exception that the method is not declared to throw.

If a computation is best expressed using these techniques, it's probably not a good match for streams.

### What Streams Do Well
Streams make it very easy to perform these tasks:
-   Uniformly transform sequences of elements (`map`).
-   Filter sequences of elements (`filter`).
-   Combine sequences of elements with a single operation (`reduce`, `min`, `max`).
-   Accumulate elements into a collection (`collect`).
-   Search for an element satisfying some criterion (`findFirst`, `anyMatch`).

If a computation is best expressed using these techniques, it is a good candidate for streams.

### Handling Multi-Stage Access
It is difficult to access corresponding elements from multiple stages of a pipeline simultaneously. Once you map a value, the original value is lost. Workarounds exist, such as mapping to a `Pair` object, but this can be messy. When applicable, a better workaround is to invert the mapping when you need access to the earlier-stage value.

**Example:** To print Mersenne primes and their exponents (`p`), we can calculate the exponent from the Mersenne number `mp` in the terminal operation using `mp.bitLength()`.
```java
primes().map(p -> TWO.pow(p.intValueExact()).subtract(ONE))
    .filter(mersenne -> mersenne.isProbablePrime(50))
    .limit(20)
    .forEach(mp -> System.out.println(mp.bitLength() + ": " + mp));
```

### When It's a Matter of Preference
Some tasks are not obviously better with either streams or iteration. For example, computing a Cartesian product.

**Iterative `newDeck()`:**
```java
private static List<Card> newDeck() {
    List<Card> result = new ArrayList<>();
    for (Suit suit : Suit.values())
        for (Rank rank : Rank.values())
            result.add(new Card(suit, rank));
    return result;
}
```

**Stream-based `newDeck()`:**
```java
private static List<Card> newDeck() {
    return Stream.of(Suit.values())
        .flatMap(suit ->
            Stream.of(Rank.values())
                .map(rank -> new Card(suit, rank)))
        .collect(toList());
}
```
In such cases, it boils down to personal preference and team conventions. The iterative version is simpler and more widely understood. If you're not sure which you prefer, the iterative version is probably the safer choice.

---

## Conclusion

Some tasks are best accomplished with streams, others with iteration, and many by combining the two. There are no hard and fast rules, but there are useful heuristics. In many cases, the choice will be clear. If you’re not sure, try both and see which one results in better, more readable code. Refactor existing code to use streams and use them in new code only where it makes sense to do so.