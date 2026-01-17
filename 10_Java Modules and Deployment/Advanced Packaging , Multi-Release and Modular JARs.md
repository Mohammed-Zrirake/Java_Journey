#CoreConcept #Java #JDK #Deployment #JPMS #Module #JAR

>  This note covers advanced Java packaging techniques. **Multi-Release JARs (MRJARs)** allow you to ship a single JAR that works on multiple Java versions. **Modular JARs** are the standard packaging format for the [[🧱 The Java Platform Module System (JPMS)|Java Module System]]. We also cover strategies for migrating legacy applications to the modular world.

---

## 1. 🚀 Multi-Release JARs (MRJAR)

> A Multi-Release JAR is a single JAR file that can contain different versions of class files, each compiled for a specific Java release. The JVM will automatically load the most appropriate class version for the environment it is running on.

### 🏗️ Structure of a Multi-Release JAR

```
/myapp.jar
├── com/example/Main.class  (Default, e.g., Java 8 version)
└── META-INF/
    └── versions/
        ├── 9/
        │   └── com/example/Util.class (Java 9 specific version)
        ├── 11/
        │   └── com/example/Util.class (Java 11 specific version)
        └── 17/
            └── com/example/NewFeature.class (Only available on Java 17+)
```
-   The root of the JAR contains the classes for the base Java version.
-   The `META-INF/versions/{N}` directories contain alternative implementations for newer Java versions.

### 🛠️ Creating an MRJAR

1.  **Compile for Each Version:**
    You must compile the code separately for each target Java release.
    ```bash
    # Compile the base version for Java 8
    javac --release 8 -d classes src/com/example/*.java

    # Compile the Java 11-specific version of Util.java
    javac --release 11 -d classes/META-INF/versions/11 src-java11/com/example/Util.java
    ```
2.  **Package the JAR:**
    The `jar` tool will automatically recognize the `versions` directory and create the MRJAR. You must also add `Multi-Release: true` to your `MANIFEST.MF`.
    ```bash
    jar --create --file myapp.jar --main-class com.example.Main -C classes .
    ```

---

## 2. 📦 Compiling and Packaging a Modular Application

The workflow for a fully modular application uses the `--module-path` instead of the `-classpath`.

1.  **Compile the Module:**
    ```bash
    # -d: output directory
    # --module-path: location of dependency modules
    # --module-source-path: root of the module source code
    # -m: which modules to compile
    javac -d out --module-path mods --module-source-path src -m my.module
    ```
2.  **Package the Modular JAR:**
    ```bash
    jar --create --file mods/my.module.jar --module-version 1.0 -C out/my.module .
    ```
3.  **Run the Modular Application:**
    ```bash
    # --module-path (or -p): where to find the modules
    # -m: the module and main class to run
    java --module-path mods -m my.module/com.example.Main
    ```

---

## 3. 🗺️ Migration Strategies: From Classpath to Modules

If you have a legacy, non-modular JAR, you don't have to convert it all at once. The module system provides a bridge.

### Strategy 1: The Classpath (Unnamed Module)

> Place the legacy JAR on the **classpath**. All classes from the classpath are bundled together into a special **"unnamed module"**. The unnamed module can read every other module, but other modules cannot reliably read from it. This is a quick way to get an old app running on a modern JDK.

### Strategy 2: The Module Path (Automatic Module)

> Place the legacy JAR on the **module path**. The JVM will treat it as an **"automatic module."**

-   **Module Name:** The name of the module is automatically inferred from the JAR filename (e.g., `commons-lang3-3.12.0.jar` becomes module `commons.lang3`).
-   **Characteristics:** An automatic module `exports` all of its packages and can read every other module on the module path.

### Strategy 3: Defining an Automatic Module Name

> The filename-inferred name can be unstable. A library author can provide a stable, official module name by adding an entry to their JAR's `META-INF/MANIFEST.MF` file.

**`MANIFEST.MF` inside `my-legacy-library.jar`:**

```
Automatic-Module-Name: com.example.library
```

Now, other modular code can reliably depend on it.

```java
// in module-info.java
module com.my.app {
    // This now works reliably
    requires com.example.library; 
}
```

### Strategy 4: Full Migration

> The final step is to make the legacy JAR a true, explicit module.
>
> 1.  Add a carefully crafted `module-info.java` file to the library's source code.
> 2.  Define all necessary `requires` and `exports` directives.
> 3.  Repackage the JAR as a proper, explicit modular JAR.