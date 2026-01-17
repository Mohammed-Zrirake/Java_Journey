#CoreConcept #Java #Syntax #BestPractice

>  Every statement ends with a semicolon `;`. Groups of code are defined by curly braces `{}`. Indentation is for humans, not the compiler, but is critical for readability.

---

## 🔚 Statement Termination (`;`)

Every complete Java statement must end with a semicolon (`;`). This character signals to the compiler that the end of a command has been reached.

**Example:**
```java
int x = 10;
String message = "Hello, World!";
System.out.println(message);
```

---

## 🧱 Code Blocks (`{ }`)

Groups of one or more statements are enclosed within curly braces `{ }` to form a code block. These braces are used to define the structure and scope of classes, methods, loops, and conditional statements.

**Example:**
```java
public class MyClass { // Start of class block

    public void myMethod(int value) { // Start of method block
    
        if (value > 5) { // Start of if block
            System.out.println("Value is greater than 5.");
        } // End of if block
        
    } // End of method block
    
} // End of class block
```

---

## 🎨 Formatting & Readability

While whitespace (spaces, tabs, new lines) and indentation do not affect the Java syntax, they are crucial for making code readable and maintainable. The Java compiler ignores extra whitespace.

A Java program can technically be written in a single line, but proper formatting is a non-negotiable professional standard.

**Example:**

> [!danger] Bad Formatting (Hard to read)
> ```java
> public class BadFormatting{public static void main(String[] args){int x=10;if(x>5){System.out.println("Greater");}else{System.out.println("Smaller");}}}
> ```

> [!success] Good Formatting (Easy to read)
> ```java
> public class GoodFormatting {
>     public static void main(String[] args) {
>         int x = 10;
>         
>         if (x > 5) {
>             System.out.println("Greater");
>         } else {
>             System.out.println("Smaller");
>         }
>     }
> }
> ```

---

## 💡 The Importance of Following Conventions

While not strictly enforced by the compiler, following established [[Java Reserved Keywords and Naming Conventions|naming and formatting conventions]] is strongly recommended.

-   ✔️ **Future-Proofing:** Helps you understand your own code when you come back to it months or years later.
-   ✔️ **Collaboration:** Makes it easier for multiple developers to work on the same project, as everyone is following the same style guide.
-   ✔️ **Maintainability:** Clean, well-formatted code is significantly easier to debug and modify, reducing long-term maintenance effort.