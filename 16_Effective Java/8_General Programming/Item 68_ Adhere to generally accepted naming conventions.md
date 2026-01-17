#Java #EffectiveJava #BestPractice #API_Design #NamingConventions

The Java platform has a well-established set of naming conventions that fall into two categories: typographical and grammatical. Violating these conventions can make an API difficult to use and an implementation difficult to maintain, leading to confusion and errors.

---

## Typographical Naming Conventions

There are only a handful of typographical conventions, and they should rarely be violated.

### Packages and Modules
-   Names should be hierarchical, with components separated by periods.
-   Components should consist of lowercase alphabetic characters and, rarely, digits.
-   Names for packages used outside your organization should begin with your organization’s reversed Internet domain name (e.g., `com.google`, `edu.cmu`).
-   The standard libraries (`java`, `javax`) are exceptions. Users must not create packages or modules starting with `java` or `javax`.
-   Components should be short (generally eight or fewer characters) and consist of a single word or meaningful abbreviation (e.g., `util`).

### Classes and Interfaces
-   Names should consist of one or more words, with the first letter of each word capitalized (**`CamelCase`**). This includes `enum` and `annotation` type names.
-   Examples: `List`, `FutureTask`.
-   Abbreviations are to be avoided, except for acronyms and common abbreviations like `max`.
-   For acronyms, capitalizing only the first letter is preferred as it improves readability when multiple acronyms are back-to-back (e.g., `HttpUrl` is preferable to `HTTPURL`).

### Methods and Fields
-   Names follow the same conventions as classes, except the first letter should be lowercase (**`camelCase`**).
-   Examples: `remove`, `ensureCapacity`.
-   If an acronym occurs as the first word, it should be lowercase.

### Constant Fields
-   The sole exception to the method/field rule concerns constant fields. Their names should consist of one or more uppercase words separated by the underscore character (**`SCREAMING_SNAKE_CASE`**).
-   Examples: `VALUES`, `NEGATIVE_INFINITY`.
-   A constant field is a `static final` field whose value is immutable (either a primitive or a reference to an immutable object). This is the only recommended use of underscores.

### Local Variables
-   Typographical conventions are similar to member names but more relaxed.
-   Abbreviations and single characters are permitted (e.g., `i`, `denom`, `houseNum`).
-   Input parameters are a special kind of local variable and should be named more carefully, as their names are an integral part of the method's documentation.

### Type Parameters
-   Names usually consist of a single capital letter.
-   Common conventions:
    -   `T` for an arbitrary type.
    -   `E` for the element type of a collection.
    -   `K` and `V` for the key and value types of a map.
    -   `X` for an exception.
    -   `R` for the return type of a function.
    -   A sequence of arbitrary types: `T`, `U`, `V` or `T1`, `T2`, `T3`.

### Typographical Conventions Summary

| Identifier Type | Examples |
| :--- | :--- |
| **Package or module**| `org.junit.jupiter.api`, `com.google.common.collect` |
| **Class or Interface**| `Stream`, `FutureTask`, `LinkedHashMap`, `HttpClient` |
| **Method or Field** | `remove`, `groupingBy`, `getCrc` |
| **Constant Field** | `MIN_VALUE`, `NEGATIVE_INFINITY` |
| **Local Variable** | `i`, `denom`, `houseNum` |
| **Type Parameter** | `T`, `E`, `K`, `V`, `X`, `R`, `U`, `V` |

---

## Grammatical Naming Conventions

Grammatical conventions are more flexible and more controversial.

-   **Instantiable Classes:** Generally named with a singular noun or noun phrase (e.g., `Thread`, `PriorityQueue`).
-   **Non-instantiable Utility Classes:** Often named with a plural noun (e.g., `Collectors`, `Collections`).
-   **Interfaces:** Named like classes (e.g., `Collection`, `Comparator`) or with an adjective ending in `-able` or `-ible` (e.g., `Runnable`, `Iterable`).
-   **Annotation Types:** No part of speech predominates; nouns, verbs, prepositions, and adjectives are all common.

### Method Grammatical Conventions
-   **Action Methods:** Generally named with a verb or verb phrase (e.g., `append`, `drawImage`).
-   **`boolean` Methods:** Usually have names that begin with `is` or, less commonly, `has` (e.g., `isDigit`, `isEmpty`, `hasSiblings`).
-   **Non-`boolean` Accessor Methods:** Usually named with a noun, a noun phrase, or a verb phrase beginning with `get` (e.g., `size`, `hashCode`, `getTime`). The form without `get` often leads to more readable code. The `getAttribute`/`setAttribute` pattern is strongly established when a class has both a getter and a setter for an attribute.
-   **Special Method Names:**
    -   `toType`: Methods that convert the object's type (e.g., `toString`, `toArray`).
    -   `asType`: Methods that return a view of a different type (e.g., `asList`).
    -   `typeValue`: Methods that return a primitive with the same value as the object (e.g., `intValue`).
    -   **Static Factories:** Common names include `from`, `of`, `valueOf`, `instance`, `getInstance`, `newInstance`, `getType`, and `newType`.

### Field Grammatical Conventions
-   Grammatical conventions for fields are less well established as well-designed APIs contain few exposed fields.
-   `boolean` fields are often named like `boolean` accessor methods but with the `is` omitted (e.g., `initialized`, `composite`).
-   Other fields are usually named with nouns or noun phrases (e.g., `height`, `bodyStyle`).

---

## Conclusion

Internalize the standard naming conventions and use them as second nature. The typographical conventions are straightforward, while the grammatical conventions are more complex and looser. Use common sense and do not follow them slavishly if long-held conventional usage dictates otherwise.