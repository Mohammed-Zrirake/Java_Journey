#CoreConcept #Java #JDK #Deployment #JPMS #Module #jlink #jdeps

>  The Java Module System enables two powerful tools for advanced deployment: **`jlink`** lets you create a minimal, self-contained Java runtime bundled with your application, and **`jdeps`** is a command-line tool for analyzing module dependencies.

---

## 1. 🛠️ `jdeps`: The Dependency Analyzer

> `jdeps` is a static analysis tool included in the JDK that can parse your `.class` files or `.jar` files to show you the dependencies between modules and packages.

### Use Cases

-   **Preparing for Modularization:** Before creating a `module-info.java` file for a legacy project, you can run `jdeps` to see exactly which JDK modules your code depends on.
-   **Analyzing Transitive Dependencies:** It helps you visualize the complete dependency graph of your application.

### Common `jdeps` Commands

-   **Show Module Dependencies Summary:**
    The `-s` or `--summary` flag provides a concise list of module dependencies.
    ```bash
    jdeps -s my-module.jar
    ```
-   **Show Package-Level Dependencies (Verbose):**
    The `-v` or `--verbose` flag shows which specific packages are being used from each module.
    ```bash
    jdeps -v my-module.jar
    ```

---

## 2. ⚡ `jlink`: The Custom Runtime Image Builder

> `jlink` is a command-line tool that assembles a specified set of modules and their dependencies into a custom, minimal **runtime image**. This image contains the JVM and only the necessary platform modules to run your specific application, not the entire JDK.

### 🏗️ Creating a Runtime Image

The basic command requires you to specify the module path and the root modules to include.

-   **`--module-path`:** Must include the path to the JDK's built-in modules (`$JAVA_HOME/jmods`) as well as the path to your application's modules.
-   **`--add-modules`:** The name of your application's root module. `jlink` will automatically include all of its transitive dependencies.
-   **`--output`:** The directory where the custom runtime will be created.

**💡 Example:**

```bash
jlink --module-path $JAVA_HOME/jmods:mods --add-modules my.app.module --output my-runtime
```
This creates a `my-runtime` directory with a `bin`, `lib`, and `conf` structure, containing a `java` executable.

### 🏃 Executing the Application

You can now run your application using the Java executable inside your custom runtime.
```bash
# Note: You no longer need to specify a module-path, as all modules are bundled.
my-runtime/bin/java -m my.app.module/com.example.Main
```

### Cross-Platform Runtime Images

You can even create a runtime image for a different operating system, provided you have the JDK for that target platform.

```bash
# Create a Windows runtime image while on a Linux machine
jlink --module-path /path/to/windows_jdk/jmods:mods --add-modules my.app.module --output my-runtime-windows
```

---

## 3. 🎯 Optimizing Runtime Images

`jlink` provides several options to drastically reduce the size of the final runtime image.

| Option | Purpose |
| :--- | :--- |
| **`--strip-debug`** | Removes all debugging information (like line numbers) from the modules. |
| **`--compress=2`** | Compresses the module resources using ZIP. (Level 2 is `zip`, Level 1 is `string-sharing`). |
| **`--no-header-files`**| Excludes C header files. |
| **`--no-man-pages`** | Excludes manual pages. |
| **`--include-locales=en,fr`**| Includes only the specified locale data instead of all of them. |

**💡 Example: Creating an Optimized Image**
```bash
jlink --module-path $JAVA_HOME/jmods:mods \
      --add-modules my.app.module \
      --strip-debug \
      --compress=2 \
      --no-header-files \
      --no-man-pages \
      --output optimized-runtime
```
Using these options can reduce a runtime image from hundreds of megabytes to a few dozen, making it ideal for containerized deployments.