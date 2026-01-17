#CoreConcept #Java #Security #BestPractice #ThreatModeling

>  Security is a critical **non-functional requirement** that dictates how an application protects itself and its data. This note covers the primary security threats, mitigation strategies, and how Java's built-in Security Manager and policy files can enforce access control.

---

## 1. 🏛️ Foundational Security Principles

### Security as a Non-Functional Requirement

-   **Functional Requirements:** Define *what* the system does (e.g., "users can submit an order").
-   **Non-Functional Requirements:** Define *how* the system operates. This includes security, performance, scalability, and reliability.

### The Weakest Link Principle

> The overall security of a system is only as strong as its **weakest link**.

-   It's more important to identify and fix the most vulnerable parts of your security architecture first, rather than over-securing one area while leaving another exposed.

---

## 2. 🚨 Common Types of Security Threats

### 💥 Denial of Service (DoS)
-   **The Threat:** An attacker attempts to make a system unavailable to legitimate users by overwhelming it with traffic or resource-consuming requests.
-   **Targets:** Threads, memory, CPU, network bandwidth.

### 💧 Sensitive Data Leaks
-   **The Threat:** Unauthorized disclosure of sensitive information (e.g., passwords, personal data, API keys).
-   **Cause:** Data is transmitted or stored without proper encryption or redaction.

###  corrupt-code-corruption

-   **The Threat:** An attacker alters the application's logic by exploiting vulnerabilities in mutable code.
-   **Cause:** Poor [[🛡️ Encapsulation, Immutability, and Initialization|encapsulation]] and lack of [[🛡️ Encapsulation, Immutability, and Initialization|immutability]].

### 💉 Code Injection

-   **The Threat:** An attacker injects malicious code (like [[Common Vulnerability Prevention|SQL]] or JavaScript) into the application by submitting specially crafted input.
-   **Cause:** Failure to validate and sanitize all user and external inputs.

---
## 3. 🛡️ Mitigation Strategies

### Mitigating Denial of Service (DoS)
-   **Common Attack Vector:** Spamming a web server with many slow requests to tie up all available threads and connection slots.
-   **Mitigation Steps:**
    1.  **Resource Limits:** Implement [[Rate Limiting & Throttling|rate limiting]] and limit the number of concurrent connections.
    2.  **Input Validation:** Reject files or request bodies that exceed a reasonable size limit.
    3.  **Monitoring:** Monitor network traffic for suspicious patterns (e.g., a huge number of requests from a single IP range).
    4.  **Resource Management:** Design your application to release resources (like database connections and file handles) as quickly as possible.

### Mitigating Data Leaks, Corruption, and Injection

-   **Encryption:** **Always** use encryption for sensitive data, both in transit (TLS/HTTPS) and at rest (hashed passwords, encrypted database fields).
-   **Encapsulation & Immutability:** Design your classes with `private final` fields and controlled public methods to prevent unintended state changes.
-   **Input Validation:** **Never trust user input.** Sanitize and validate all data from external sources to prevent injection attacks.

---

## 4. 📜 Java Security Policy Files

> The Java Security Manager, configured via policy files, provides a low-level mechanism for creating a "sandbox" for your code. It allows you to define granular permissions for what your code is allowed to do.

-   This is a more traditional, and less commonly used, security feature in modern application development (which tends to rely on framework-level security like [[🛡️ Spring Security: The Guardian of Your Application|Spring Security]]).

### Policy File Configuration

-   Policy files (`.policy`) define a set of permissions granted to code from a specific source (`codeBase`).
-   The location of these policy files is specified in the JDK's central `java.security` configuration file.

**💡 Example Policy File:**
This policy grants code loaded from `/trusted/code/` the permission to read/write in the `/data/` directory and to connect to a specific local server.
```policy
grant codeBase "file:/trusted/code/*" {
    // Grant permission to read and write files under the /data/ directory
    permission java.io.FilePermission "/data/*", "read,write";

    // Grant permission to connect to and accept connections from localhost:8080
    permission java.net.SocketPermission "localhost:8080", "connect,accept";
};
```
-   You can also grant permissions based on who **digitally signed** the JAR file, ensuring that only code from a trusted publisher can execute privileged operations.