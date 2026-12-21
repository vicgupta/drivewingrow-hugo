---
title: "How to connect to Neo4j using a Java driver"
date: 2026-01-14T21:12:48-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-connect-to-Neo4j-using-a-Java-driver-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-connect-to-Neo4j-using-a-Java-driver-1024x512.jpg"
slug: "how-to-connect-to-neo4j-using-a-java-driver"
---
Neo4j, the leading graph database, offers a powerful Java driver to seamlessly integrate with Java applications.

The Java driver provides a robust and efficient way to interact with a Neo4j database, enabling developers to leverage graph data models for complex data relationships and analysis. It allows you to execute queries, manage transactions, and handle connections programmatically, abstracting away the underlying network communication and protocol details.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Connecting to Neo4j](#Connecting_to_Neo4j)
* [Advanced Considerations](#Advanced_Considerations)

### Installation

To begin, you need to incorporate the Neo4j Java driver into your project. If you are using Maven, add the following dependency to your `pom.xml` file:

```xml
<dependency>
    <groupId>org.neo4j</groupId>
    <artifactId>neo4j-java-driver</artifactId>
    <version>5.14.0</version> <!-- Check for the latest version -->
</dependency>
```

For Gradle, include the following in your `build.gradle` file:

```gradle
implementation 'org.neo4j:neo4j-java-driver:5.14.0' // Check for the latest version
```

### Connecting to Neo4j

Here’s a detailed breakdown of how to connect to a Neo4j database using the Java driver, including best practices and error handling:

```java
import org.neo4j.driver.*;
import java.util.Map;

public class Neo4jConnection {

    private static final String URI = "bolt://localhost:7687"; // Replace with your Neo4j URI
    private static final String USERNAME = "neo4j";         // Replace with your username
    private static final String PASSWORD = "password";       // Replace with your password

    public static void main(String[] args) {

        try (GraphDatabaseService db = DriverUtils.newGraphDatabase(URI, USERNAME, PASSWORD)) {

            // Create a driver
            Driver driver = GraphDatabase.driver(URI, AuthToken.password(USERNAME, PASSWORD));

            // Perform operations using the driver
            try (Session session = driver.session()) {
                // Example: Execute a Cypher query
                Result result = session.run("MATCH (n:Person) RETURN n.name AS name LIMIT 10");

                // Process the result
                while (result.hasNext()) {
                    Map<String, Object> record = result.next().asMap();
                    String name = (String) record.get("name");
                    System.out.println("Person Name: " + name);
                }
            } catch (ServiceUnavailableException e) {
                System.err.println("Could not connect to Neo4j: " + e.getMessage());
            } finally {
                driver.close();
            }

        } catch (Exception e) {
            System.err.println("An error occurred: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

**Explanation:**

1. **Import Statements:** We import necessary classes from the `org.neo4j.driver` package. `GraphDatabaseService` is the older interface, but `Driver` and `Session` are the preferred methods.
2. **Connection Details:** `URI`, `USERNAME`, and `PASSWORD` are constants defining the connection parameters. *Crucially*, replace these with your Neo4j database’s actual URI, username, and password.
3. **Driver Creation:** `GraphDatabase.driver(URI, AuthToken.password(USERNAME, PASSWORD))` creates a `Driver` instance. The `AuthToken.password()` method provides authentication credentials.
4. **Session Creation:** `driver.session()` creates a `Session` object. A session represents a logical connection to the Neo4j database and is used to execute transactions. It’s important to use try-with-resources (`try (Session session = ...)`), this ensures proper closing of the session.
5. **Query Execution:** `session.run("MATCH (n:Person) RETURN n.name AS name LIMIT 10")` executes a Cypher query. This example retrieves the names of the first 10 nodes labeled "Person."
6. **Result Processing:** `result.hasNext()` iterates over the results. `result.next().asMap()` retrieves each record as a `Map<String, Object>`. Then, we extract the value associated with the "name" key and print it.
7. **Error Handling:** The `try-catch` block handles potential `ServiceUnavailableException` if the Neo4j server is not reachable. The `finally` block ensures that the `Driver` is closed, releasing resources, even if errors occur.
8. **Resource Management:** The `try-with-resources` statement automatically closes the `Driver` and `Session` objects, preventing resource leaks. `DriverUtils.newGraphDatabase` is an older method for creating a `GraphDatabaseService`, and is not preferred.
9. **Authentication:** This example uses password authentication. Other authentication methods (e.g., token-based authentication) are supported by the driver.
10. **Bolt Protocol:** The URI uses `bolt://`, indicating the Bolt protocol, which is the recommended protocol for connecting to Neo4j.

### Advanced Considerations

* **Transactions:** For complex operations, wrap multiple Cypher queries within a transaction using `session.readTransaction()` or `session.writeTransaction()`.
* **Connection Pooling:** For high-throughput applications, consider configuring connection pooling to optimize connection management.
* **Asynchronous Operations:** The driver supports asynchronous operations for non-blocking I/O.
* **Configuration:** The Neo4j Java driver allows extensive configuration of connection parameters, timeouts, and retry policies. Refer to the official documentation for details.
* **Security:** Always store credentials securely and avoid hardcoding them directly in your application. Consider using environment variables or configuration files.
* **Bolt version**: Ensure compatibility between the Neo4j server’s Bolt protocol version and the Java driver version.

To explore the full capabilities of Neo4j and the Java driver, delve deeper into the official documentation.
