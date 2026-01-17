#CoreConcept #Java #API #Database #SQL #JDBC

>  **JDBC** is the standard, low-level Java API for interacting with relational databases. It provides a set of interfaces (in the `java.sql` package) that allow a Java application to connect to a database, execute SQL statements, process results, and manage transactions in a provider-neutral way.

---

## 1. 🏛️ The JDBC API Overview

The power of JDBC lies in its design. Your application code is written against the standard `java.sql` interfaces. The specific implementation of these interfaces is provided by a **JDBC driver** from a database vendor (e.g., MySQL, Oracle, PostgreSQL). This means your code is **database-agnostic**; you can switch the underlying database by simply changing the driver and connection URL, without changing your core application logic.

### Key JDBC Components
| Component | Purpose |
| :--- | :--- |
| **`DriverManager`**| Manages a list of available database drivers. |
| **`Connection`** | Represents a single, active connection to a specific database. |
| **`Statement`** | Used to execute a simple, static SQL query. |
| **`PreparedStatement`**| **(Recommended)** Used to execute a pre-compiled, parameterized SQL query. |
| **`CallableStatement`**| Used to execute stored procedures in the database. |
| **`ResultSet`** | Represents the tabular data returned from a `SELECT` query. |
| **`DatabaseMetaData`**| Provides information about the database itself (e.g., product name, version, supported features). |

---

## 2. 🚶‍♂️ The Six Steps of a JDBC Operation

1.  **Load the JDBC driver.** (Implicit in modern JDBC 4.0+).
2.  **Establish a `Connection`** to the database using a connection URL.
3.  **Create a `Statement`** or `PreparedStatement`.
4.  **Execute the SQL** statement.
5.  **Process the `ResultSet`** (if it's a query).
6.  **Close all resources** (`ResultSet`, `Statement`, `Connection`) in a `finally` block or use `try-with-resources`.

---

## 3. 🛠️ JDBC in Action: Code Examples

### Setting Up a Connection

A JDBC driver JAR must be on the classpath or module path. The `DriverManager` uses a specific URL format to connect.
-   **Oracle:** `jdbc:oracle:thin:@localhost:1521:orcl`
-   **MySQL:** `jdbc:mysql://localhost:3306/mydatabase`
-   **Derby (in-memory):** `jdbc:derby:memory:myDb;create=true`

```java
// Example Connection Setup
String url = "jdbc:mysql://localhost:3306/mydatabase";
String user = "root";
String password = "password";

// try-with-resources ensures the connection is automatically closed
try (Connection conn = DriverManager.getConnection(url, user, password)) {
    System.out.println("Connected to the database!");
    // ... perform database operations here ...
} catch (SQLException e) {
    e.printStackTrace();
}
```

### Executing SQL Statements

JDBC provides different methods for different types of SQL.
-   `executeQuery()`: For `SELECT` statements that return a `ResultSet`.
-   `executeUpdate()`: For `INSERT`, `UPDATE`, `DELETE`, or DDL statements. Returns an `int` representing the number of rows affected.
-   `execute()`: A general-purpose method used when the type of SQL is unknown.

#### `Statement` (for static SQL)

```java
try (Statement stmt = conn.createStatement()) {
    // DDL Example
    String createSql = "CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50))";
    stmt.executeUpdate(createSql);
    
    // Query Example
    String querySql = "SELECT id, name FROM users";
    try (ResultSet rs = stmt.executeQuery(querySql)) {
        while (rs.next()) {
            int id = rs.getInt("id");
            String name = rs.getString("name");
            System.out.println("ID: " + id + ", Name: " + name);
        }
    }
}
```

#### `PreparedStatement` (for parameterized SQL - ⭐ Recommended)

Using a `PreparedStatement` is a best practice for both **security (prevents [[Common Vulnerability Prevention|SQL Injection]])** and **performance** (the database can pre-compile and cache the query plan).

```java
String insertSql = "INSERT INTO users (id, name) VALUES (?, ?)";

try (PreparedStatement pstmt = conn.prepareStatement(insertSql)) {
    // Set the parameters for the placeholders (?)
    pstmt.setInt(1, 101);
    pstmt.setString(2, "Jane Doe");
    
    int rowsAffected = pstmt.executeUpdate();
    System.out.println(rowsAffected + " row(s) inserted.");
}
```

---

## 4. 🔄 Transaction Management

By default, a JDBC `Connection` is in **auto-commit mode**, meaning every single SQL statement is its own transaction. To perform a multi-statement transaction, you must disable this.

```java
conn.setAutoCommit(false); // 1. Start transaction mode
try (Statement stmt = conn.createStatement()) {
    stmt.executeUpdate("UPDATE accounts SET balance = balance - 100 WHERE id = 1");
    stmt.executeUpdate("UPDATE accounts SET balance = balance + 100 WHERE id = 2");
    
    conn.commit(); // 2. If both succeed, commit the transaction
    System.out.println("Transaction successful!");
    
} catch (SQLException e) {
    conn.rollback(); // 3. If anything fails, roll back all changes
    System.err.println("Transaction failed, rolling back.");
    e.printStackTrace();
} finally {
    conn.setAutoCommit(true); // Always reset auto-commit in a finally block
}
```

---

## 5. 🔍 Using Metadata

You can inspect the database's structure and capabilities using `DatabaseMetaData`.

```java
DatabaseMetaData metaData = conn.getMetaData();
System.out.println("Database Name: " + metaData.getDatabaseProductName());
System.out.println("Database Version: " + metaData.getDatabaseProductVersion());
```

---

> [!tip] 💡 JDBC vs. JPA
> **JDBC** is a low-level API that requires you to write raw SQL. It gives you maximum control. **JPA** (`[[ORM & JPA|Java Persistence API]]`) is a high-level abstraction that maps database tables to Java objects, often eliminating the need to write SQL at all. JPA uses JDBC under the hood.