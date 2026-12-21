---
title: "How to use APOC library functions with Neo4j"
date: 2026-01-14T21:12:52-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-APOC-library-functions-with-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-APOC-library-functions-with-Neo4j-1024x512.jpg"
slug: "how-to-use-apoc-library-functions-with-neo4j"
---
Neo4j’s inherent power is significantly augmented by the APOC (Awesome Procedures On Cypher) library, providing a vast collection of functionalities that extend its capabilities far beyond basic graph operations. APOC offers a suite of procedures for data import/export, graph algorithms, path finding, relationship manipulation, and much more, streamlining complex tasks and enhancing overall efficiency.

APOC is a community-maintained library of procedures for Neo4j that provides a wide range of functionalities not included in the core Neo4j distribution. These procedures are written in Java and exposed to Cypher, allowing users to perform advanced operations such as data import/export, graph analysis, and relationship manipulation with relative ease. Because APOC is not part of the core Neo4j distribution, it needs to be installed separately.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Usage Examples](#Usage_Examples)

### Installation

The installation process is straightforward. You can either download the APOC JAR file from the [APOC GitHub releases page](https://github.com/neo4j/apoc/releases) or use the Neo4j Desktop UI.

**Using Neo4j Desktop:**

1. Open Neo4j Desktop and select the project you want to add APOC to.
2. Click on the project settings icon (gear icon).
3. Navigate to the "Plugins" tab.
4. Click "Install Plugin" and select the APOC plugin. Neo4j Desktop will automatically handle downloading and installing the latest version.

**Manual Installation:**

1. Download the APOC JAR file (e.g., `apoc-4.5.0-all.jar`) from the GitHub releases page. Ensure you download a version compatible with your Neo4j version.
2. Place the JAR file into the `plugins` directory within your Neo4j installation directory. (e.g., `/var/lib/neo4j/plugins` on Linux, or `C:\ProgramData\Neo4j\plugins` on Windows).
3. Restart your Neo4j instance. Neo4j will automatically load the APOC plugin.

You can verify the installation by running the following Cypher query in the Neo4j browser:

```cypher
CALL apoc.version()
RETURN apoc.version()
```

This query should return the version number of the APOC library.

### Usage Examples

Here are several detailed examples demonstrating some of the most useful APOC functions.

**1. Importing Data from CSV:**

APOC provides a powerful way to import data from CSV files directly into your graph. This example imports a CSV file named `nodes.csv` which contains node properties into a label called `Movie`.

```cypher
CALL apoc.load.csv("file:///nodes.csv", {header: true, delimiter: ","})
YIELD row
MERGE (m:Movie {title: row.title})
ON CREATE SET m.released = toInteger(row.released)
RETURN m
```

* `CALL apoc.load.csv(...)`: This invokes the `apoc.load.csv` procedure.
* `"file:///nodes.csv"`: Specifies the path to the CSV file. The `file:///` prefix indicates that the file is located on the Neo4j server’s file system. Make sure the file is accessible by the Neo4j server process.
* `{header: true, delimiter: ","}`: This map provides configuration options. `header: true` tells APOC to use the first row as headers, and `delimiter: ","` specifies that commas separate the values.
* `YIELD row`: This retrieves each row from the CSV file as a map named `row`.
* `MERGE (m:Movie {title: row.title})`: This merges a node with the label `Movie` using the `title` from the CSV row. If a node with that title already exists, it is reused; otherwise, a new node is created.
* `ON CREATE SET m.released = toInteger(row.released)`: This sets the `released` property of the newly created or existing `Movie` node to the integer value from the CSV file’s `released` column.

**2. Finding Shortest Paths:**

The `apoc.path.sameHop` procedure can be used to traverse paths and find the shortest paths between nodes.

```cypher
MATCH (start:Person {name: "Alice"})
MATCH (end:Person {name: "Bob"})
CALL apoc.path.sameHop(start, end, {relType: "KNOWS", maxDepth: 3})
YIELD path
RETURN path
```

* `MATCH (start:Person {name: "Alice"})` and `MATCH (end:Person {name: "Bob"})`: These clauses identify the starting and ending nodes.
* `CALL apoc.path.sameHop(start, end, {relType: "KNOWS", maxDepth: 3})`: This calls the `apoc.path.sameHop` procedure, searching for paths between `start` and `end` where relationships are of type "KNOWS" and the maximum path depth is limited to 3.
* `YIELD path`: Retrieves the found path.
* `RETURN path`: Returns the result as a graph path.

**3. Aggregating Data:**

APOC provides functions to aggregate data in ways not readily available with core Cypher.

```cypher
MATCH (m:Movie)
CALL apoc.coll.sum.float(m.rating)
RETURN apoc.coll.sum.float(m.rating) AS totalRating
```

* `MATCH (m:Movie)`: Selects all `Movie` nodes.
* `CALL apoc.coll.sum.float(m.rating)`: Sums the floating-point values in the `rating` property of each movie node, using the `apoc.coll.sum.float` function.
* `RETURN apoc.coll.sum.float(m.rating) AS totalRating`: Returns the total rating as `totalRating`.

**4. Deleting Relationships by Type:**

This example demonstrates how to delete all relationships of a specific type within the graph.

```cypher
MATCH (n)-[r:LIKES]->(m)
DELETE r
```

* `MATCH (n)-[r:LIKES]->(m)`: Matches all relationships of type `LIKES` connecting nodes `n` and `m`.
* `DELETE r`: Deletes all matched relationships. *Use with caution as this permanently removes data.*

**5. Extracting Properties to a Map**

```cypher
MATCH (m:Movie)
CALL apoc.map.fromValues(m.title, m.released, m.rating)
RETURN apoc.map.fromValues(m.title, m.released, m.rating)
```

* `CALL apoc.map.fromValues(m.title, m.released, m.rating)`: Creates a map using the `apoc.map.fromValues` function. This function takes key-value pairs as arguments, creating a map where the first argument is the key, and the second argument is the value.
* `RETURN apoc.map.fromValues(m.title, m.released, m.rating)`: Returns the newly constructed map.

These examples illustrate a small subset of the many capabilities offered by the APOC library. Its vast range of procedures significantly enhances Neo4j’s functionality, enabling more complex and efficient graph processing.

Explore the full capabilities of APOC to further optimize your Neo4j workflows.
