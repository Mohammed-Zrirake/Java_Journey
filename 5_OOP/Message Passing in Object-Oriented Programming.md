#CoreConcept #OOP #SoftwareEngineering #Java

> In OOP theory, objects don't directly "do things" to each other. Instead, they interact by sending **messages**. In practice, "sending a message" is what we call **invoking a method** on an object.

---

## ⚙️ The Core Concept: A Conversation Between Objects

"Message Passing" is the formal term for how objects communicate. Instead of thinking of one object manipulating another's internal data, we think of one object requesting a service from another.

This conversation has three parts:
1.  **The Sender:** The object initiating the communication.
2.  **The Receiver:** The object that receives the message and is expected to act on it.
3.  **The Message:** The specific action or behavior being requested (including any necessary data/parameters).

In everyday programming, we use different terminology for the same idea: "invoking a function," "calling a procedure," or "triggering a behavior."

> [!note] 📖 The Analogy: Requesting a Report
> Imagine an `Employee` object needs a sales report from a `Manager` object.
> -   **Sender:** The `Employee` object.
> -   **Receiver:** The `Manager` object.
> -   **Message:** "Please generate the quarterly sales report for me." (`generateQuarterlyReport()`).
>
> The `Employee` doesn't know *how* the `Manager` creates the report—that's the manager's private business (**Encapsulation**). The employee only knows what message to send to get the result they need.

---

## From Theory to Practice: A Java Example

Here is how this theoretical concept translates directly into Java code.

```java
// The Receiver: It knows how to perform an action.
class Manager {
    public Report generateReport() {
        // Complex internal logic to create the report...
        System.out.println("Manager is generating the report.");
        return new Report();
    }
}

// The Sender: It needs a service performed.
class Employee {
    public void doWork() {
        Manager myManager = new Manager();
        
        // This is "sending a message" to the Manager object.
        // The message is "generateReport".
        Report salesReport = myManager.generateReport(); // <-- Message Pass
        
        // Now the employee can use the report.
        System.out.println("Employee has received the report.");
    }
}
```

---

## How Message Passing Relates to Other OOP Pillars

Message passing is the *mechanism* that makes other core OOP principles work.

-   **[[Object-Oriented Principles in Java|Encapsulation]]:** Because objects communicate via messages (public methods), their internal state (`private` fields) remains protected and hidden.
-   **[[Object-Oriented Principles in Java|Abstraction]]:** The sender only needs to know *what* message to send, not the complex implementation details of *how* the receiver will handle it.

