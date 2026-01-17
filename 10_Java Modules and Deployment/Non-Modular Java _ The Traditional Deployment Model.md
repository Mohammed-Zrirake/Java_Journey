#CoreConcept #Java #JDK #Deployment #JAR #Classpath

>  Before the introduction of the Java Platform Module System (JPMS) in Java 9, all Java applications were "non-modular." This note covers the traditional, classpath-based workflow for compiling (`javac`), packaging (`jar`), and running (`java`) these applications.

---

## 1. ⚙️ The Three-Step Process

### Step 1: Compilation (`javac`)
The first step is to compile your human-readable `.java` source files into machine-readable `.class` bytecode files.

-   **Command:** `javac [options] <source-files>`
-   **Key Options:**
    -   `-d <directory>`: Specifies the **d**estination directory for the compiled `.class` files. The compiler will create a package folder structure inside this directory.
    -   `-cp <path>` or `-classpath <path>`: The **c**lass**p**ath. This tells the compiler where to find any dependent classes or third-party `.jar` libraries that your code imports.
    -   `-sourcepath <path>`: Specifies the root directory of your source files.

**💡 Example Compilation Command:**
Imagine your project has this structure:

```
my-project/
├── src/
│   └── com/example/MyApplication.java
└── lib/
    └── someLibrary.jar
```

To compile, you would run this command from the `my-project/` directory:
```bash
# Compile MyApplication.java, using someLibrary.jar as a dependency,
# and place the output in a new 'out' directory.
javac -cp "lib/someLibrary.jar" -d out -sourcepath src src/com/example/MyApplication.java
```

### Step 2: Packaging (`jar`)

The next step is to package your compiled `.class` files and other resources into a single, portable **JAR (Java Archive)** file. A JAR file is essentially a ZIP file with a `.jar` extension and an optional `META-INF` directory.

-   **Command:** `jar [options] <jar-file-name> <files-to-include>`
-   **Key Options:**
    -   `c`: **c**reate a new archive.
    -   `f`: specifies the archive **f**ile name.
    -   `-C <directory>`: Temporarily **C**hange to the specified directory before processing the files. This is crucial for creating a clean JAR without including the parent directories (like `out/`).

**💡 Example JAR Creation Command:**
Continuing from the previous example, we now have an `out/` directory. To package its contents:

```bash
# Create a new JAR file named myapp.jar.
# -C out: Change into the 'out' directory first.
# .: Add all files and directories from the current location (which is now 'out').
jar cf myapp.jar -C out .
```

### Step 3: Running (`java`)

The final step is to execute the application using the Java Virtual Machine (JVM).

#### The `MANIFEST.MF` File
For a JAR file to be "executable," it needs a `META-INF/MANIFEST.MF` file inside it. This manifest is a metadata file that can contain important instructions for the JVM.
-   **`Main-Class`:** Specifies the fully qualified name of the class that contains the `main` method to be executed.
-   **`Class-Path`:** A space-separated list of dependent JAR files relative to the main JAR's location.

**Example `MANIFEST.MF`:**

```
Manifest-Version: 1.0
Main-Class: com.example.MyApplication
Class-Path: lib/someLibrary.jar
```

The `jar` tool can be instructed to create or update this manifest file during packaging.

#### Running the Executable JAR

If the manifest is set up correctly, you can run the application with a simple command:

```bash
java -jar myapp.jar
```

The `-jar` flag tells the JVM to look inside the specified JAR for the `MANIFEST.MF` file and use its `Main-Class` and `Class-Path` entries to run the application.

#### Running without `-jar` (Manual Classpath)

If the JAR is not executable or if you need to override the manifest, you must provide the classpath and the main class manually.

```bash
# The classpath includes both our app's JAR and the library JAR, separated by ':' (Linux/macOS) or ';' (Windows).
java -cp "myapp.jar:lib/someLibrary.jar" com.example.MyApplication
```