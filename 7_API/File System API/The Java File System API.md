#CoreConcept #Java #API #IO #NIO #Filesystem

>  The modern way to interact with the file system in Java is through the **`java.nio.file`** package. It provides a clean separation of concerns with the **`Path`** class representing a location, the **`Files`** class for performing operations, and the **`FileSystem`** class for querying the underlying system.

---

## 1. 🏛️ The Key Classes

### 📍 `Path`: The Location

> A `Path` object is an **immutable representation** of a file or directory path. It is just a pointer or a name; it does not open the file or guarantee that the file or directory actually exists.

-   **Construction:** Use the static factory method `Path.of("some/path/file.txt")`.
-   **Navigation:**
    -   `getFileName()`: Returns the last element of the path.
    -   `getParent()`: Returns the parent directory.
    -   `getName(index)`, `getNameCount()`: Access individual path components.
-   **Path Manipulation:**
    -   `resolve(String other)`: Joins another path to the current one (e.g., `path.resolve("child")`).
    -   `resolveSibling(String other)`: Resolves a path at the same level.
    -   `normalize()`: Removes redundant elements like `.` and `..`.
    -   `relativize(Path other)`: Computes the relative path between two paths.
-   **Validation:**
    -   `toRealPath()`: Verifies that the path actually exists on the file system and returns its canonical path. Throws an exception if it doesn't exist.

### 🛠️ `Files`: The Operations

> The `Files` class is a utility class filled with `static` methods that **perform actions** on `Path` objects.

-   **Creation:** `createFile()`, `createDirectory()`, `createDirectories()`, `createSymbolicLink()`.
-   **Reading/Writing:** `readString()`, `writeString()`, `readAllBytes()`, `newInputStream()`, `newBufferedReader()`.
-   **Deletion:** `delete()`, `deleteIfExists()`.
-   **Copying/Moving:** `copy()`, `move()`.
-   **Inspection:** `exists()`, `isDirectory()`, `isRegularFile()`, `size()`, `getLastModifiedTime()`.

### 💽 `FileSystem` and `FileStore`: The System Info

-   **`FileSystem`:** Represents the file system itself. Used to get information like:
    -   Root directories (`/` on Unix, `C:\` on Windows).
    -   The path separator (`/` vs. `\`).
-   **`FileStore`:** Represents a physical storage volume (a disk drive, a network share). Used to get information about storage space, type, etc.

---

## 2. 📜 The Legacy `java.io.File` API

-   The older `java.io.File` class combines the responsibilities that are now cleanly separated in `Path`, `Files`, and `FileSystem`.
-   It is not recommended for new code as it lacks modern features like `Stream` support, better exception handling, and improved performance.
-   **Conversion:** You can easily convert between the old and new APIs for compatibility.
    -   `Path.toFile()`: Converts a `Path` to a `File`.
    -   `File.toPath()`: Converts a `File` to a `Path`.

---

## 3. 🚶‍♂️ File System Navigation and Traversal

### `Path` Navigation Examples

```java
Path p1 = Path.of("/home/user/./documents/../data/report.txt");
System.out.println(p1.normalize()); // Output: /home/user/data/report.txt

Path p2 = Path.of("/home/user");
System.out.println(p2.resolve("files/image.jpg")); // Output: /home/user/files/image.jpg
```

### `Files` Class Traversal

The `Files` class provides powerful, `Stream`-based methods for traversing directory structures efficiently.

-   **`list(Path dir)`:** Returns a `Stream<Path>` of the **immediate** contents (files and directories) of a given directory. It is **not** recursive.
-   **`walk(Path start)`:** Returns a `Stream<Path>` that **recursively** traverses a directory tree, starting from the given path.

**💡 Example: Finding all `.java` files in a project**
```java
Path projectDir = Path.of("./my-project");

try (Stream<Path> paths = Files.walk(projectDir)) {
    paths
        .filter(p -> !Files.isDirectory(p)) // Filter out directories
        .filter(p -> p.toString().endsWith(".java")) // Keep only .java files
        .forEach(System.out::println); // Print each one
} catch (IOException e) {
    e.printStackTrace();
}
```


> [!tip] 💡 Streams for Efficiency
> Using streams is far more efficient than the older `File.listFiles()` method, which would load the entire directory structure into memory as a large array. Streams process paths lazily, which is much better for memory usage when dealing with large directories.