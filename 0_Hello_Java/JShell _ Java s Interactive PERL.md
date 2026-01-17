tags: #CoreConcept #Java #JDK #Tool #REPL

>  JShell is a command-line tool (a REPL: Read-Eval-Print Loop) that lets you write and execute Java code snippet by snippet, providing instant feedback without needing to create a full class or `main` method.

---

> [!note] 📖 The Core Analogy: The Java Scratchpad
> Think of a full Java application as writing a formal, structured essay. You need a title, an introduction, paragraphs, and a conclusion (`public class...`, `public static void main...`).
>
> JShell is like a **whiteboard or a scratchpad**. You can scribble down ideas, test single calculations, and see the results instantly without any of the formal ceremony.

---

## ⚙️ How to Use JShell

### 1. Launching JShell
Open your terminal or command prompt and simply type:
```bash
jshell
```
You'll be greeted with a welcome message and a `jshell>` prompt.

### 2. Executing Expressions
Type any valid Java expression or statement and press `Enter`. JShell will immediately evaluate it and show you the result.

```jshell
jshell> int x = 10;
x ==> 10

jshell> int y = 25;
y ==> 25

jshell> x + y
$3 ==> 35

jshell> String message = "Hello, JShell!"
message ==> "Hello, JShell!"

jshell> System.out.println(message.toUpperCase());
HELLO, JSHELL!
```

### 3. Key JShell Commands
JShell has a set of built-in commands that all start with a forward slash (`/`).

| Command | Description |
| :--- | :--- |
| `/list` | Shows all the code snippets you have typed so far, each with an ID number. |
| `/vars` | Displays all the variables you have declared and their current values. |
| `/methods`| Displays all the methods you have defined. |
| `/help` | Provides a list of available commands and topics. |
| `/exit` | Exits the JShell session. |

---

## 💡 Key Benefits & Use Cases

-   **✔️ Quick Prototyping:** Instantly test a small piece of logic or an algorithm without the overhead of a full project setup.
-   **✔️ Learning Java:** A perfect environment for beginners to experiment with Java syntax, operators, and methods one line at a time.
-   **✔️ API Exploration:** Quickly explore a new library. You can create an object and use tab-completion to see its available methods or test how a specific method behaves.