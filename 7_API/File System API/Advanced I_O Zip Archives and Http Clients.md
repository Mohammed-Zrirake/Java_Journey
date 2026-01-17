#CoreConcept #Java #API #IO #NIO #Zip #HTTP

>  This note covers two advanced I/O topics in Java: working with Zip archives using both the classic stream-based API and the modern Zip File System, and making HTTP requests with the modern `java.net.http` client.

---

## 1. 🗜️ Working with Zip Archives

Java provides two primary ways to create and manipulate Zip files.

### 📜 The Classic Stream-Based Approach (`ZipOutputStream`)
This approach gives you low-level control by treating the Zip archive as an output stream. You manually create entries and write byte data for each file.

**💡 Example: Writing to a Zip File**

```java
import java.io.*;
import java.util.zip.*;

public class ZipStreamExample {
    public static void main(String[] args) throws IOException {
        // 1. Create the output streams for the zip file
        try (FileOutputStream fos = new FileOutputStream("archive.zip");
             ZipOutputStream zos = new ZipOutputStream(fos)) {

            // 2. (Optional) Set the compression level
            zos.setLevel(ZipOutputStream.DEFLATED);

            // 3. Walk through the source files
            File sourceDir = new File("path/to/your/folder");
            for (File file : sourceDir.listFiles()) {
                if (!file.isDirectory()) {
                    // 4. Create a new entry in the zip for each file
                    ZipEntry entry = new ZipEntry(file.getName());
                    zos.putNextEntry(entry);

                    // 5. Read the source file and write its bytes to the zip stream
                    try (FileInputStream fis = new FileInputStream(file)) {
                        byte[] buffer = new byte[1024];
                        int length;
                        while ((length = fis.read(buffer)) >= 0) {
                            zos.write(buffer, 0, length);
                        }
                    }
                    
                    // 6. Close the current entry
                    zos.closeEntry();
                }
            }
        } // 7. try-with-resources automatically closes zos and fos
    }
}
```

### 🚀 The Modern Zip File System Approach (Recommended)

(Requires the `jdk.zipfs` module)
This powerful approach allows you to treat a Zip archive as a virtual file system. You can then use the standard, convenient `java.nio.file.Files` API to copy, move, and write files as if it were a regular directory.

**💡 Example: Using the Zip File System**
```java
import java.nio.file.*;
import java.net.URI;
import java.util.*;

public class ZipFileSystemExample {
    public static void main(String[] args) throws IOException {
        // 1. Define the URI for the zip file using the "jar:" scheme
        URI zipUri = URI.create("jar:file:/path/to/your/archive.zip");

        // 2. Set up environment properties. "create":"true" allows a new zip to be created.
        Map<String, String> env = new HashMap<>();
        env.put("create", "true");

        // 3. Create a virtual FileSystem that represents the zip file
        try (FileSystem zipfs = FileSystems.newFileSystem(zipUri, env)) {
            
            // 4. Define source and destination paths
            Path sourceFile = Paths.get("/path/to/your/source/file.txt");
            Path pathInZip = zipfs.getPath("/file_in_zip.txt"); // The path inside the zip

            // 5. Use the standard Files.copy method - it just works!
            Files.copy(sourceFile, pathInZip, StandardCopyOption.REPLACE_EXISTING);
        } // 6. try-with-resources automatically closes the file system
    }
}
```

---

## 2. 🌐 HTTP Interaction with `java.net.http` (Java 11+)

Java's modern HTTP Client API provides a clean, fluent, and powerful way to send HTTP requests and handle their responses, supporting both synchronous and asynchronous operations.

### Key Classes
-   `HttpClient`: The object that sends requests and receives responses.
-   `HttpRequest`: Represents the request to be sent (URI, method, headers, body).
-   `HttpResponse`: Represents the response received from the server (status code, headers, body).

**💡 Example: Sending a GET Request and Saving the Response to a File**

```java
import java.net.URI;
import java.net.http.*;
import java.nio.file.*;

public class HttpClientExample {
    public static void main(String[] args) throws Exception {
        // 1. Create the HttpClient. It's efficient to reuse one client.
        HttpClient client = HttpClient.newHttpClient();

        // 2. Build the HttpRequest using a fluent builder pattern.
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://openjdk.java.net"))
                .GET() // Specify the HTTP method
                .build();

        // 3. Send the request and define how to handle the response body.
        //    BodyHandlers.ofFile() streams the response directly to a file.
        HttpResponse<Path> response = client.send(request, 
                                        HttpResponse.BodyHandlers.ofFile(Paths.get("index.html")));

        // 4. Process the response
        System.out.println("Response status code: " + response.statusCode());
        System.out.println("Response body saved to: " + response.body());
    }
}
```