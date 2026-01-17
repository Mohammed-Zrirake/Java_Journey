#CoreConcept #Java #API #Regex #TextProcessing

>  **Regular Expressions** are a special language for defining **search patterns** in text. Instead of searching for a literal string, you create a pattern that can match a whole range of possibilities (e.g., "any 10-digit phone number" or "any valid email address").

---

> [!note] 📖 The Core Analogy: The Expert Librarian
> Imagine you need to find a specific type of book in a massive library.
> -   **Normal Search:** You ask the librarian, "Please find me the book titled 'Moby Dick'." This is a simple, literal search.
> -   **Regex Search:** You tell the expert librarian, "I need a book written between 1950 and 1960, whose title contains either the word 'sea' or 'ocean', but *not* the word 'biography'."
>
> The librarian's complex set of rules is your **regular expression**. It's a pattern, not a literal value.

---

## 1. ⚙️ The Core Classes in Java (`java.util.regex`)

Java's regex API is built around two main classes:

1.  **`Pattern`:**
    -   **Analogy:** The librarian's written set of instructions (the search pattern).
    -   This is a **compiled representation** of your regular expression. You create it once, and it can be reused many times for efficiency.
2.  **`Matcher`:**
    -   **Analogy:** The librarian actively searching through the library stacks using the instructions.
    -   This is the "engine" that takes a `Pattern` and matches it against a specific piece of text.

---

## 2. 🛠️ Basic Regex Operations in Java

```java
import java.util.regex.*;
import java.util.stream.Collectors;

public class RegexExample {
    public static void main(String[] args) {
        String text = "-tea- some text -coffee- more text -cookie-";
        
        // 1. Compile the Pattern: Find text between two dashes.
        //    - The () create a "capturing group" for the text inside.
        //    - [^-]+ means "one or more characters that are NOT a dash".
        Pattern pattern = Pattern.compile("-([^-]+)-");

        // 2. Create a Matcher for our specific text.
        Matcher matcher = pattern.matcher(text);

        // --- Common Operations ---

        // A. Find the FIRST match
        if (matcher.find()) {
            System.out.println("First match found: " + matcher.group(0)); // group(0) is the full match, e.g., "-tea-"
            System.out.println("Captured content: " + matcher.group(1));  // group(1) is the content of the first (), e.g., "tea"
        }
        
        // B. Find ALL matches using a stream (Java 9+)
        matcher.reset(); // Reset the matcher to search from the beginning
        matcher.results()
               .map(matchResult -> matchResult.group(1)) // Get only the captured content
               .forEach(System.out::println); // Prints: tea, coffee, cookie

        // C. Replace all matches
        //    $1 is a special backreference to the content of the first capturing group.
        String replaced = matcher.replaceAll("<$1>");
        System.out.println(replaced); // Output: "<tea> some text <coffee> more text <cookie>"
    }
}
```

---

## 3. 📜 The Regex Language: Building Blocks of a Pattern

### Character Classes (What characters to match)
| Syntax | Meaning (Analogy: The Rule) |
| :--- | :--- |
| `abc` | Match the exact sequence "abc". |
| `[abc]` | Match any **one** of these: 'a', 'b', or 'c'. ("Find a book with an 'a', 'b', or 'c' on the cover.") |
| `[^abc]`| Match any character **except** 'a', 'b', or 'c'. ("Find a book with any letter *except* these three.") |
| `[a-c]` | Match any character in the range 'a' through 'c'. |
| `.` | Match **any single character** (except newline). ("A book with a single letter, I don't care which one.") |
| `\d` | Match any **d**igit (`[0-9]`). |
| `\D` | Match any **non-d**igit. |
| `\w` | Match any **w**ord character (`[a-zA-Z0-9_]`). |
| `\W` | Match any **non-w**ord character. |
| `\s` | Match any white**s**pace character (space, tab, newline). |
| `\S` | Match any **non-s**pace character. |

### Quantifiers (How many times to match)
> These are placed *after* a character or group to specify repetition.

| Syntax | Meaning |
| :--- | :--- |
| `*` | Match **zero or more** times. |
| `+` | Match **one or more** times. |
| `?` | Match **zero or one** time (makes it optional). |
| `{n}` | Match **exactly n** times. |
| `{m,n}` | Match **between m and n** times. |
| `{m,}` | Match **at least m** times. |

### Boundaries (Where to match)
| Syntax | Meaning |
| :--- | :--- |
| `^` | Match only at the **start** of the line/string. |
| `$` | Match only at the **end** of the line/string. |
| `\b` | Match at a word **b**oundary (the space between a word and non-word character). |
| `\B` | Match when **not** at a word boundary. |

### Groups and Logic
-   **`( )` (Grouping):** `(no)*` matches the group "no" repeated zero or more times (e.g., "", "no", "nono").
-   **`|` (OR):** `th[ia]|t.` matches "thi" **OR** "tha" **OR** "t" followed by any character.

### Flags
-   You can modify a pattern's behavior with flags, like making it case-insensitive.
    ```java
    Pattern pattern = Pattern.compile("java", Pattern.CASE_INSENSITIVE);
    ```
    