#CoreConcept #Java #Tool #Debugging #IDE

>  A **debugger** is a powerful tool that allows you to pause the execution of your program at specific points, inspect its internal state (like variable values), and step through the code line by line. It is the most effective way to find and fix bugs.

---

## 1. ⚙️ Debugger Implementations

-   **`jdb` (Java Debugger):** The official command-line debugger included with the JDK. It is powerful but can be complex to use.
-   **Visual Debuggers (in IDEs):** Modern IDEs like **IntelliJ IDEA**, Eclipse, and VS Code provide a user-friendly, graphical interface for debugging. These visual tools use `jdb` under the hood but make the process much more intuitive.

---

## 2. 🛑 Breakpoints: Setting the Traps

> A **breakpoint** is a signal that tells the debugger to pause program execution at a specific line of code.

-   **Setting a Breakpoint:** In an IDE, you typically click in the gutter next to the line number. A red dot will appear.
-   **Running in Debug Mode:** You must launch your application in **"Debug Mode,"** not the normal "Run Mode," for breakpoints to be active.

When execution reaches a breakpoint, the program freezes, and the IDE's debugger panel activates, allowing you to investigate the program's state at that exact moment.

---

## 3. ⏯️ Controlling Program Flow: The Debugger Actions

Once paused at a breakpoint, you have several options to control the flow of execution.

| Icon | Action | Description |
| :--- | :--- | :--- |
| **▶️** | **Resume Program** | Continues execution normally until the next breakpoint is hit or the program ends. |
| **⏸️** | **Pause Program** | Manually pauses a running debug session. |
| **⏹️** | **Stop Debugger** | Terminates the debugging session and the program completely. |
| **➡** | **Step Over** | Executes the current line of code and moves to the **next line in the same method**. If the current line contains a method call, it executes that entire method without going inside it. |
| **⬇️** | **Step Into** | If the current line contains a method call, this action moves the debugger **inside the body of that method**, allowing you to debug it line by line. |
| **⬆️** | **Step Out** | If you are currently inside a method, this action completes the execution of the current method and returns to the line where it was called. |
| **🖱️** | **Run to Cursor** | Resumes execution and pauses at the line where your text cursor is currently placed, without needing a permanent breakpoint. |

---

## 4. 🔍 Investigating Program State

The primary purpose of pausing is to inspect what's happening "under the hood."

-   **Variable Inspection:** The debugger panel displays a tree of all variables currently in scope (local variables, instance variables via `this`, static variables) and their current values.
-   **Watch Variables:** You can "watch" specific, important variables by adding them to a separate watch list. This keeps them visible even as you step through different methods and scopes.
-   **Expression Evaluation:** A powerful feature that allows you to type and evaluate any Java expression in the context of the current program state. You can call methods, perform calculations, and test conditions on the fly.
-   **Variable Modification:** Most debuggers allow you to **change the value of a variable** during a paused session. This is incredibly useful for testing different scenarios or correcting a variable's state to see if the program can recover, all without having to restart the application.