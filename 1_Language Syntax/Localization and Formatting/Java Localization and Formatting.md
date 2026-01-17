#CoreConcept #Java #JDK #API #Localization #i18n

>  Java provides a powerful set of APIs to format numbers, currencies, dates, and times according to the specific conventions of a given language, country, or region. The `Locale` class is the key to defining these regions, while `NumberFormat` and `DateTimeFormatter` do the actual formatting work.

---

## 1. 📍 The `Locale` Class: Defining a Region

> The `java.util.Locale` class is an object that represents a specific geographical, political, or cultural region. It is the foundation for all localization in Java.

### Creating `Locale` Instances

-   **Modern Method (Recommended):** `Locale.of(language, country)`
-   **From Tag:** `Locale.forLanguageTag(tag)` allows for more complex definitions.
-   **System Default:** `Locale.getDefault()` returns the locale of the machine the code is running on.

### 💡 Examples of Locales
| Code | Represents |
| :--- | :--- |
| `"en-US"` | English, United States |
| `"en-GB"` | English, Great Britain |
| `"fr-FR"` | French, France |
| `"fr-CA"` | French, Canada |
| `"de-DE"` | German, Germany |
| `"th-TH-u-nu-thai"`| Thai language and country, using Thai numerals instead of Arabic. |

---

## 2. 💰 Number Formatting and Parsing (`NumberFormat`)

> The `java.text.NumberFormat` class is used to format and parse numbers, currencies, and percentages in a locale-specific way.

### Formatting Numbers

You get an instance of the formatter for a specific locale and purpose.

```java
import java.math.BigDecimal;
import java.text.NumberFormat;
import java.util.Locale;

// Define locales for different regions
Locale usLocale = Locale.of("en", "US"); // American English
Locale deLocale = Locale.of("de", "DE"); // German (Germany)

// Get formatters for each locale
NumberFormat usCurrency = NumberFormat.getCurrencyInstance(usLocale);
NumberFormat deCurrency = NumberFormat.getCurrencyInstance(deLocale);
NumberFormat usNumber = NumberFormat.getNumberInstance(usLocale);
NumberFormat deNumber = NumberFormat.getNumberInstance(deLocale);

BigDecimal price = new BigDecimal("1234.56");
int quantity = 12345;

// Format the same number for different locales
System.out.println("US Currency: " + usCurrency.format(price)); // $1,234.56
System.out.println("DE Currency: " + deCurrency.format(price)); // 1.234,56 €

System.out.println("US Number: " + usNumber.format(quantity)); // 12,345
System.out.println("DE Number: " + deNumber.format(quantity)); // 12.345
```

### Parsing Localized Strings

The `parse()` method can convert a localized string back into a `Number` object.

```java
try {
    NumberFormat deCurrency = NumberFormat.getCurrencyInstance(Locale.of("de", "DE"));
    Number parsedNumber = deCurrency.parse("1.234,56 €");
    double value = parsedNumber.doubleValue(); // value is 1234.56
} catch (ParseException e) {
    e.printStackTrace();
}
```

---

## 3. 🗓️ Date and Time Formatting (`DateTimeFormatter`)

> The modern `java.time.format.DateTimeFormatter` class is used to format and parse `java.time` objects in a locale-specific way.

### Using Custom Patterns

You can define a custom format pattern and apply a locale to it.

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.Locale;

LocalDate date = LocalDate.of(2024, 2, 12);

// Define locales
Locale usLocale = Locale.of("en", "US");
Locale frLocale = Locale.of("fr", "FR");

// Create a formatter with a specific pattern
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("EEEE, dd MMMM yyyy", usLocale);
DateTimeFormatter frFormatter = formatter.withLocale(frLocale);

System.out.println("US Format: " + date.format(formatter));   // Monday, 12 February 2024
System.out.println("FR Format: " + date.format(frFormatter)); // lundi, 12 février 2024
```

### Parsing Localized Date Strings

The same formatter can be used to parse a string back into a `LocalDate`.

```java
LocalDate parsedDate = LocalDate.parse("Monday, 12 February 2024", formatter);
```

### Using Predefined Format Styles

For common formats, you can use the `FormatStyle` enum (`FULL`, `LONG`, `MEDIUM`, `SHORT`).

```java
import java.time.format.FormatStyle;

LocalDate date = LocalDate.now();
Locale ruLocale = Locale.of("ru"); // Russian

DateTimeFormatter mediumFormatter = DateTimeFormatter
    .ofLocalizedDate(FormatStyle.MEDIUM)
    .withLocale(ruLocale);

System.out.println(date.format(mediumFormatter)); // e.g., "13 февр. 2024 г."
```