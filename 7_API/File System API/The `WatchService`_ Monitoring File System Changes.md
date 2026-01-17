#CoreConcept #Java #API #IO #NIO #Filesystem

>  The `WatchService` API, part of `java.nio.file`, provides a mechanism to monitor a directory for changes. It allows your application to receive notifications when files or subdirectories are **created**, **modified**, or **deleted**.

---

> [!note] 📖 The Core Analogy: The Security Guard and the Motion Detector
> Think of the `WatchService` as a sophisticated motion detector system you install in a library's archive room.
> -   **Installation (`newWatchService`, `register`):** You hire a security guard (`WatchService`) and tell them which room (`Path`) to monitor and what events to watch for (creation, modification, deletion).
> -   **Waiting for Events (`take`, `poll`):** The guard can either a) sit and wait patiently, doing nothing else until a motion detector goes off (`take()` - blocking), or b) quickly peek into the room, see if anything has happened, and immediately report back (`poll()` - non-blocking).
> -   **Reporting Events (`pollEvents`):** When an event occurs, the guard gives you a report (`WatchKey`) detailing exactly what happened (`WatchEvent`).
> -   **Resetting the Alarm (`reset`):** After you've reviewed the report, you **must** tell the guard to reset the alarm system. If you don't, they won't report any future events for that room.

---

## 1. ⚙️ How It Works: The Core Loop

The process of using a `WatchService` involves three main steps inside a loop.

### Step 1: Initialization and Registration

First, you obtain a `WatchService` from the default file system and register a `Path` (a directory) with it, specifying which events you're interested in.

```java
import java.nio.file.*;
import static java.nio.file.StandardWatchEventKinds.*;

// 1. Get a new watch service from the file system
WatchService watchService = FileSystems.getDefault().newWatchService();

// 2. Define the directory path to monitor
Path path = Paths.get("/path/to/directory/to/watch");

// 3. Register the path with the service for specific events
path.register(watchService,
    ENTRY_CREATE, // A new file or directory is created
    ENTRY_MODIFY, // An existing file is modified
    ENTRY_DELETE  // A file or directory is deleted
);
```

### Step 2: Waiting for Events

You wait for events to occur inside an infinite `while` loop. You have two options for this:

-   **`watchService.take()` (Blocking):** This method **blocks** and waits indefinitely until one or more events occur. It's the most common approach for a dedicated monitoring thread.
-   **`watchService.poll()` (Non-Blocking):** This method checks for events and returns immediately. It will return a `WatchKey` if events are pending, or `null` if there are none.

### Step 3: Processing and Resetting

Once you receive a `WatchKey`, you process the events and **must reset the key** to continue receiving notifications.

```java
while (true) {
    // This will block until an event occurs
    WatchKey key = watchService.take();

    // A key can contain multiple events that occurred simultaneously
    for (WatchEvent<?> event : key.pollEvents()) {
        WatchEvent.Kind<?> kind = event.kind();
        
        // The context is the file/directory name relative to the watched path
        Path context = (Path) event.context();
        
        System.out.println("Event kind: " + kind + ". File affected: " + context);
        
        // Here you would add your logic to handle the specific event...
        if (kind == ENTRY_CREATE) {
            // A new file was created, process it.
        }
    }
    
    // CRITICAL: Reset the key to re-arm it for future events.
    boolean valid = key.reset();
    if (!valid) {
        // The key is no longer valid (e.g., the directory was deleted)
        break;
    }
}
```

---

## 2. 💡 Full Example Code

```java
import java.nio.file.*;
import static java.nio.file.StandardWatchEventKinds.*;
import java.io.IOException;

public class FileWatchExample {
    public static void main(String[] args) {
        try {
            WatchService watchService = FileSystems.getDefault().newWatchService();
            Path path = Paths.get("directory/to/watch");

            path.register(watchService, ENTRY_CREATE, ENTRY_MODIFY, ENTRY_DELETE);
            System.out.println("Watching directory: " + path);

            while (true) {
                WatchKey key = watchService.take(); // Blocks until events occur
                
                for (WatchEvent<?> event : key.pollEvents()) {
                    System.out.println(
                        "Event kind: " + event.kind() 
                        + ". File affected: " + event.context() + "."
                    );
                }
                
                boolean valid = key.reset();
                if (!valid) {
                    break;
                }
            }
        } catch (IOException | InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```