#Java #EffectiveJava #BestPractice #Enums #EnumMap

It is a bad practice to use the `ordinal()` method of an enum to index into an array or list.

---

## The Problem: Ordinal Indexing

Consider a `Plant` class and an array of plants representing a garden. If you want to organize these plants by life cycle, you might be tempted to use an array of `Set`s, indexed by the `ordinal()` of the `LifeCycle` enum.

**Incorrect Example - Do NOT use `ordinal()` for indexing:**
```java
// Using ordinal() to index into an array - DON'T DO THIS!
Set<Plant>[] plantsByLifeCycle =
    (Set<Plant>[]) new Set[Plant.LifeCycle.values().length];

for (int i = 0; i < plantsByLifeCycle.length; i++)
    plantsByLifeCycle[i] = new HashSet<>();

for (Plant p : garden)
    plantsByLifeCycle[p.lifeCycle.ordinal()].add(p);

// Manually label the output
for (int i = 0; i < plantsByLifeCycle.length; i++) {
    System.out.printf("%s: %s%n",
        Plant.LifeCycle.values()[i], plantsByLifeCycle[i]);
}
```
This technique is fraught with problems:
-   **Unsafe Cast:** Arrays are not compatible with generics, requiring an unchecked cast.
-   **Manual Labeling:** The array does not know what its index represents, so you must label the output manually.
-   **Lack of Type Safety:** It is your responsibility to use the correct `int` value for the index. If you use the wrong value, the program will silently do the wrong thing or throw an `ArrayIndexOutOfBoundsException`.

---

## The Solution: `EnumMap`

A much better way to achieve the same effect is to use a `Map`. Specifically, Java provides a very fast `Map` implementation designed for use with enum keys: `java.util.EnumMap`.

**Correct Example - Using an `EnumMap`:**
```java
// Using an EnumMap to associate data with an enum
Map<Plant.LifeCycle, Set<Plant>> plantsByLife-Cycle =
    new EnumMap<>(Plant.Life-Cycle.class);

for (Plant.LifeCycle lc : Plant.Life-Cycle.values())
    plantsByLifeCycle.put(lc, new HashSet<>());

for (Plant p : garden)
    plantsByLifeCycle.get(p.lifeCycle).add(p);

System.out.println(plantsByLifeCycle);
```
This program is shorter, clearer, safer, and comparable in speed to the ordinal-indexed array.
-   There is no unsafe cast.
-   There is no need to label the output manually, as map keys are enums that know how to print themselves.
-   There is no possibility of error in computing array indices.
The `EnumMap` is fast because it uses an ordinal-indexed array internally, but it hides this implementation detail, combining the richness and type safety of a `Map` with the speed of an array.

### `EnumMap` with Streams
The program can be further shortened by using a stream with `Collectors.groupingBy`. A naive approach is unlikely to produce an `EnumMap`.
```java
// Naive stream-based approach - unlikely to produce an EnumMap!
System.out.println(Arrays.stream(garden)
    .collect(groupingBy(p -> p.lifeCycle)));
```
To ensure an `EnumMap` is used for performance, you must use the three-parameter form of `groupingBy`, which allows you to specify the map implementation via a `mapFactory`.
```java
// Using a stream and an EnumMap to associate data with an enum
System.out.println(Arrays.stream(garden)
    .collect(groupingBy(p -> p.lifeCycle,
             () -> new EnumMap<>(LifeCycle.class), toSet())));
```
This optimization can be critical in programs that make heavy use of the map.

---

## Multidimensional Relationships

You may see an array of arrays indexed twice by ordinals to represent a mapping from two enum values, such as a phase transition table.

**Incorrect - Do NOT use an array of arrays:**
```java
public enum Phase {
    SOLID, LIQUID, GAS;
    public enum Transition {
        // ...
        private static final Transition[][] TRANSITIONS = { /* ... */ };

        public static Transition from(Phase from, Phase to) {
            return TRANSITIONS[from.ordinal()][to.ordinal()];
        }
    }
}
```
This has the same problems as the single-dimension example: the compiler has no knowledge of the relationship between ordinals and indices, and it is fragile to changes in the `enum` types.

**Correct - Use a nested `EnumMap`:**
Represent the relationship as a map from one enum to a map from the second enum to the result: `Map<Phase, Map<Phase, Transition>>`.
```java
// Using a nested EnumMap to associate data with enum pairs
public enum Phase {
    SOLID, LIQUID, GAS, PLASMA;
    public enum Transition {
        MELT(SOLID, LIQUID), FREEZE(LIQUID, SOLID),
        // ...
        IONIZE(GAS, PLASMA), DEIONIZE(PLASMA, GAS);
        
        private final Phase from;
        private final Phase to;
        Transition(Phase from, Phase to) { /* ... */ }

        // Initialize the phase transition map
        private static final Map<Phase, Map<Phase, Transition>> m =
            Stream.of(values()).collect(groupingBy(t -> t.from,
                () -> new EnumMap<>(Phase.class),
                toMap(t -> t.to, t -> t,
                    (x, y) -> y, () -> new EnumMap<>(Phase.class))));

        public static Transition from(Phase from, Phase to) {
            return m.get(from).get(to);
        }
    }
}
```
The code to initialize the map is more complex, but the result is much safer and easier to maintain. When a new `Phase` is added (e.g., `PLASMA`), you only need to add the corresponding `Transition` constants. The map initialization logic automatically handles the rest, leaving virtually no opportunity for error. Internally, the map of maps is implemented with an array of arrays, so you pay little in space or time cost for the added clarity and safety.

---

## Conclusion

It is rarely appropriate to use ordinals to index into arrays. **Use `EnumMap` instead.** If the relationship you are representing is multidimensional, use a nested `EnumMap`, such as `EnumMap<..., EnumMap<...>>`. This is a special case of the general principle that application programmers should rarely, if ever, use `Enum.ordinal()` (Item 35).