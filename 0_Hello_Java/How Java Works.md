#Java #CoreConcept #JVM #Bytecode #Compilation

> Java achieves its famous "Write Once, Run Anywhere" (WORA) principle through a unique two-step process involving compilation and interpretation. This is fundamentally different from languages like [[C++]] that compile directly to machine-specific code.

Here's a breakdown of how your source code becomes a running application.

---

## ⚙️ The Compilation and Execution Process

### 1. Writing the Code (`.java` file)

Java [[Source Code]] is written by a developer in plain-text files that are saved with a **`.java`** extension. This is the human-readable version of the program.

---

### 2. Compiling to Bytecode (`.class` file)

> Instead of compiling directly into native [[Machine Code]], the Java compiler (`javac`) translates the `.java` file into a platform-independent intermediate representation called **[[Java Bytecode]]**.

This universal bytecode is then stored in a **`.class`** file. The same `.class` file can be moved to any operating system (Windows, macOS, Linux) without needing to be recompiled.

---

### 3. Executing on the JVM

> The `.class` file (containing bytecode) is executed by the **[[Java Virtual Machine (JVM)]]**, not by the operating system directly.

The JVM acts as an interpreter and just-in-time (JIT) compiler. It reads the [[Java Bytecode]] and translates it into native [[Machine Code]] that the specific computer's processor can understand and execute at runtime.

Because every platform has its own custom JVM implementation, the same Java application can run on any device without modification, fulfilling the promise of portability.

>[!summary] The JVM is the Magic
>The **[[Java Virtual Machine (JVM)]]** is the cornerstone of Java's portability. It serves as an abstraction layer between the compiled Java code ([[Java Bytecode]]) and the underlying operating system and hardware. This allows the *same* `.class` file to run seamlessly on any platform that has a JVM installed.