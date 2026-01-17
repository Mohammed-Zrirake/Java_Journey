#CoreConcept #Java #API #Database #SQL #JDBC

>  Beyond simple forward-only reading, JDBC allows you to create a `ResultSet` with custom behaviors, including the ability to **scroll** backwards and forwards, **update** rows directly, and control whether it stays open across transaction **commits**.

---

## 1. ↕️ ResultSet Type (Traversal Direction)

This setting determines how you can move the cursor through the `ResultSet`. You specify the type when you create the `Statement`.

-   **`ResultSet.TYPE_FORWARD_ONLY` (Default):**
    -   The cursor can only move forward, one row at a time, using `rs.next()`.
    -   This is the **most efficient** type as it allows the JDBC driver to stream data without caching a large number of rows.
-   **`ResultSet.TYPE_SCROLL_INSENSITIVE`:**
    -   The cursor can move freely (forward, backward, to a specific row).
    -   `rs.first()`, `rs.last()`, `rs.previous()`, `rs.absolute(rowNum)`.
    -   It is "insensitive" because it typically operates on a snapshot of the data taken when the query was executed. It **will not** reflect changes made to the database by other transactions after the `ResultSet` was created.
-   **`ResultSet.TYPE_SCROLL_SENSITIVE`:**
    -   Similar to scroll-insensitive, but it **will** reflect changes (updates, deletes) made to the underlying data by other transactions. This is the most resource-intensive type.

**💡 Example: A Scrollable `ResultSet`**

```java
// Create a statement that produces a scroll-insensitive result set
try (Statement stmt = conn.createStatement(
                         ResultSet.TYPE_SCROLL_INSENSITIVE, 
                         ResultSet.CONCUR_READ_ONLY)) {

    ResultSet rs = stmt.executeQuery("SELECT * FROM accounts");

    rs.last(); // Move cursor to the last row
    System.out.println("Last Record ID: " + rs.getInt("id"));

    rs.first(); // Move cursor back to the first row
    System.out.println("First Record ID: " + rs.getInt("id"));
}
```

---

## 2. ✍️ ResultSet Concurrency (Updatability)

This setting determines if you can modify the database *through* the `ResultSet` object itself.

-   **`ResultSet.CONCUR_READ_ONLY` (Default):**
    -   The `ResultSet` is read-only. You cannot use it to update, insert, or delete rows.
-   **`ResultSet.CONCUR_UPDATABLE`:**
    -   The `ResultSet` can be used to modify the rows in the database.

**💡 Example: An Updatable `ResultSet`**
```java
// Create a statement that is scrollable and updatable
try (Statement stmt = conn.createStatement(
                         ResultSet.TYPE_SCROLL_SENSITIVE, 
                         ResultSet.CONCUR_UPDATABLE)) {

    ResultSet rs = stmt.executeQuery("SELECT id, balance FROM accounts WHERE id = 101");
    
    // Move to the first (and only) row
    if (rs.next()) {
        int currentBalance = rs.getInt("balance");
        
        // Update the value in the result set's buffer
        rs.updateInt("balance", currentBalance + 500);
        
        // Push the changes from the buffer to the database
        rs.updateRow(); 
    }
}
```

---

## 3. 💾 ResultSet Holdability

This setting controls whether a `ResultSet` remains open after a `conn.commit()` is called. This is only relevant when autocommit is `false`.

-   **`ResultSet.CLOSE_CURSORS_AT_COMMIT` (Default in many drivers):**
    -   The `ResultSet` is automatically closed when the transaction is committed.
-   **`ResultSet.HOLD_CURSORS_OVER_COMMIT`:**
    -   The `ResultSet` remains open and usable after a `commit()`.

**💡 Example:**
```java
// Specify holdability when creating the statement
Statement stmt = conn.createStatement(
                    ResultSet.TYPE_FORWARD_ONLY,
                    ResultSet.CONCUR_READ_ONLY,
                    ResultSet.HOLD_CURSORS_OVER_COMMIT);
ResultSet rs = stmt.executeQuery("SELECT * FROM accounts");
conn.commit(); // With HOLD_CURSORS_OVER_COMMIT, 'rs' remains open after this line.
```

---

## 🚀 Performance Considerations
While these features are powerful, they come with a performance cost.

> [!tip] 💡 For optimal performance, always use the default `TYPE_FORWARD_ONLY` and `CONCUR_READ_ONLY` settings unless you have a specific need for scrolling or updating.

-   Scrollable and sensitive result sets often require the JDBC driver to load a significant portion (or all) of the data into your application's memory. This can lead to high memory consumption and `OutOfMemoryError`s with large query results.
-   Forward-only result sets allow the driver to stream data efficiently from the database, using very little memory.