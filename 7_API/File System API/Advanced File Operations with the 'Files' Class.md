#CoreConcept #Java #API #IO #NIO #Filesystem

>  The `java.nio.file.Files` class is the workhorse of the modern Java I/O API. It provides a rich set of `static` methods for analyzing, creating, reading, writing, copying, moving, and deleting files and directories represented by `[[📂 The Java File System API (java.nio.file)|Path]]` objects.

---

## 1. 🔍 Analyzing Paths and Attributes

The `Files` class provides boolean methods to inspect the properties of a `Path`.

-   `isDirectory(Path p)`, `isRegularFile(Path p)`
-   `isReadable(Path p)`, `isWritable(Path p)`, `isExecutable(Path p)`
-   `isHidden(Path p)`
-   `isSymbolicLink(Path p)`

### `isSameFile(Path p1, Path p2)`

> This crucial method checks if two different `Path` objects point to the exact same file on the disk. This is important because a single file can be referenced by an absolute path, a relative path, and multiple symbolic links.

### Detecting File Type

-   `probeContentType(Path p)`: Makes a best-effort attempt to determine the MIME type of a file (e.g., `"text/plain"`, `"image/jpeg"`).

### Reading File Attributes

You can read a rich set of metadata about a file, though the specific attributes available depend on the operating system's file system.

-   **POSIX (Linux/macOS):** `Files.readAttributes(path, PosixFileAttributes.class)`
    -   Provides: file size, creation/modified/access times, owner, group, and permissions (e.g., `rwxr-xr--`).
-   **DOS (Windows):** `Files.readAttributes(path, DosFileAttributes.class)`

### Modifying File Properties

The `Files` class also allows you to set attributes.
-   `setLastModifiedTime(Path p, FileTime time)`
-   `setOwner(Path p, UserPrincipal owner)`
-   `setAttribute(Path p, String attribute, Object value)`: A generic way to set attributes, often with a POSIX-specific name.
    -   `Files.setAttribute(path, "posix:permissions", PosixFilePermissions.fromString("rw-r--r--"));`

---

## 2. 🏗️ Creating Files and Directories

### Existence Checks

-   `exists(Path p)` / `notExists(Path p)`

### Creating Directories

-   `createDirectory(Path dir)`: Creates a single directory. **Throws an exception** if the parent directory does not exist.
-   `createDirectories(Path dir)`: Creates a directory, including any necessary but non-existent parent directories. **This is usually safer and more convenient.**

### Creating Files

-   `createFile(Path p)`: Creates a new, empty file. Throws an exception if the file already exists or the parent directory is missing.

---

## 3. ✍️ Reading and Writing File Content

The `Files` class provides simple, convenient methods for basic read/write operations.

-   **Writing:** `Files.writeString(path, "My content", StandardCharsets.UTF_8)`
    -   This is a shortcut that handles opening, writing to, and closing the file for you.
-   **Reading:**
    -   `Files.readString(path)`: Reads the entire file content into a single `String`.
    -   `Files.lines(path)`: (More memory-efficient) Reads the file into a `Stream<String>`, where each element is a line. This is perfect for processing large files.

---

## 4. 🗑️ Temporary Files and Directories

-   `createTempFile(String prefix, String suffix)`
-   `createTempDirectory(String prefix)`

> [!warning] 🚨 Cleanup is Not Guaranteed
> While the JVM *attempts* to delete temporary files on exit, they may be left behind if the program crashes. It's a best practice to explicitly delete them in a `finally` block or by using `deleteIfExists()` when you are done.

---

## 5. 🚚 Copying, Moving, and Deleting

### Copying Files

-   **Syntax:** `Files.copy(sourcePath, destPath, StandardCopyOption... options)`
-   **Key Options:**
    -   `StandardCopyOption.REPLACE_EXISTING`: Overwrites the destination file if it exists.
    -   `StandardCopyOption.COPY_ATTRIBUTES`: Copies file metadata (like permissions and timestamps) along with the content.


> [!info] Copying a directory does **not** copy its contents. You must walk the directory tree and copy each file individually.

### Moving Files

-   **Syntax:** `Files.move(sourcePath, destPath, StandardCopyOption... options)`
-   **Key Option:**
    -   `StandardCopyOption.ATOMIC_MOVE`: Guarantees that the move operation is performed as a single, indivisible (atomic) operation. This prevents partial moves where some files are moved but others are left behind due to an interruption.

### Deleting Files and Directories

-   `delete(Path p)`: Deletes a file or an **empty** directory. Throws an exception if the directory is not empty.
-   `deleteIfExists(Path p)`: Same as `delete`, but does not throw an exception if the path doesn't exist.

> [!tip] 💡 How to Delete a Non-Empty Directory
> You must delete all of a directory's contents before you can delete the directory itself. The safest way to do this is with a reverse-ordered stream from `Files.walk()`.
> ```java
> Path dirToDelete = Path.of("./temp-dir");
> try (Stream<Path> walk = Files.walk(dirToDelete)) {
>     walk.sorted(Comparator.reverseOrder()) // Process children before parents
>         .forEach(path -> {
>             try {
>                 Files.delete(path);
>             } catch (IOException e) {
>                 // Handle exceptions
>             }
>         });
> }
> ```