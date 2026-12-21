---
title: "How to import JSON data into Neo4j"
date: 2026-01-14T21:13:02-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-import-JSON-data-into-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-import-JSON-data-into-Neo4j-1024x512.jpg"
slug: "how-to-import-json-data-into-neo4j"
---
Neo4j, a leading graph database, excels at representing and querying complex relationships, but often data originates in other formats like JSON. This post will explore several methods for importing JSON data into Neo4j, enabling you to leverage its powerful graph capabilities.

JSON (JavaScript Object Notation) is a lightweight data-interchange format that’s easy for humans to read and write, and easy for machines to parse and generate. Importing JSON data into Neo4j allows you to transform structured data from external sources into a connected graph representation, ready for analysis and exploration.

**Prerequisites:**

* **Neo4j Installation:** Ensure you have a Neo4j instance running. You can download and install it from the official Neo4j website (<https://neo4j.com/download/>). The Community Edition is sufficient for most learning and development purposes.
* **Neo4j Desktop (Optional but Recommended):** Neo4j Desktop provides a user-friendly environment for managing Neo4j instances.
* **APOC Plugin (Highly Recommended):** The APOC (Awesome Procedures On Cypher) plugin significantly enhances Neo4j’s capabilities, and is often very helpful for JSON imports. To install APOC:
  1. Download the latest APOC JAR file from the APOC GitHub releases page: <https://github.com/neo4j/apoc/releases>.
  2. Place the JAR file in the `plugins` directory of your Neo4j installation (e.g., `neo4j/plugins`).
  3. Configure Neo4j to load the APOC plugin by adding the following line to the `conf/neo4j.conf` file: `apoc.enabled=true`.
  4. Restart your Neo4j instance.

**Method 1: Using the APOC `apoc.load.json()` Procedure**

The APOC plugin provides a powerful `apoc.load.json()` procedure that directly imports JSON data. This is generally the preferred method due to its flexibility and error handling capabilities.

```cypher
// Sample JSON data (replace with your actual JSON file path or URL)
// This JSON represents a list of people and their relationships.
MATCH (p:Person {name: 'Alice'})
WITH p
CALL apoc.load.json('file:///path/to/your/data.json') YIELD value
UNWIND value AS record
WITH record
// Assuming the JSON structure contains 'name', 'age', and 'friends' properties
MERGE (p:Person {name: record.name})
ON MATCH SET p.age = record.age
CREATE (p)-[:FRIEND_OF]->(apoc.load.json('file:///path/to/your/data.json') {name: record.friends})
```

**Explanation:**

* `CALL apoc.load.json('file:///path/to/your/data.json') YIELD value`: This line loads the JSON file specified by the path into the variable `value`. The `file:///` prefix indicates that the file is located on the server’s file system. Ensure the Neo4j user has read permissions to the specified file.
* `UNWIND value AS record`: This unwinds the JSON array into individual records. The JSON data is assumed to be an array of objects. If your JSON is a single object instead of an array, remove this line.
* `MERGE (p:Person {name: record.name})`: This creates a node labeled `Person` if it doesn’t already exist, using the `name` property from the JSON record to identify it. `ON MATCH SET p.age = record.age` updates the existing node’s age.
* `CREATE (p)-[:FRIEND_OF]->(apoc.load.json('file:///path/to/your/data.json') {name: record.friends})`: This creates a relationship of type `FRIEND_OF` between the current `Person` node and another `Person` node, using the `friends` property from the JSON record. The `apoc.load.json` is required as the node can only be created from the `value` variable.

**Important Considerations for APOC Method:**

* **File Paths:** Use `file:///` for local files on the Neo4j server. For remote URLs, use `http://` or `https://`.
* **JSON Structure:** The code assumes a specific JSON structure. Adapt the `MERGE` and `CREATE` statements to match your actual JSON structure.
* **Error Handling:** APOC generally provides better error handling than other methods. However, inspect the Neo4j transaction log for any errors during the import process.

**Method 2: Using Cypher’s `LOAD CSV WITH HEADERS` (Limited JSON Support)**

While `LOAD CSV WITH HEADERS` is primarily designed for CSV files, you can combine it with JSON parsing functions to handle simple JSON structures. This method is less robust and has limitations compared to the APOC approach. It’s suitable for very simple JSON where the structure is mostly tabular.

```cypher
//Example JSON data which could be loaded as CSV
// [
//    {"name": "Alice", "age": 30, "city": "New York"},
//    {"name": "Bob", "age": 25, "city": "Los Angeles"}
// ]

LOAD CSV WITH HEADERS FROM 'file:///path/to/your/data.json' AS header
WITH header
UNWIND SPLIT(header._source, '{') AS row
WITH SPLIT(row, '\"') AS values
WITH values
WHERE size(values) > 1
WITH values[7] AS name, values[9] AS age, values[11] AS city
MERGE (p:Person {name: name})
SET p.age = toInteger(age), p.city = city
```

**Explanation:**

* `LOAD CSV WITH HEADERS FROM 'file:///path/to/your/data.json' AS header`: This attempts to load the JSON file as if it were a CSV. The `header` alias is used to represent the data loaded.
* The subsequent `WITH` and `UNWIND` clauses use string manipulation functions to parse the JSON, extracting values from different parts of the JSON string. This is highly dependent on the format of the JSON file. This is a fragile process and breaks easily.

**Limitations of `LOAD CSV` Method:**

* **Complexity:** The parsing logic is complex and error-prone.
* **Limited JSON Support:** It only handles simple JSON structures. Nested JSON objects or arrays are difficult to process.
* **Performance:** Parsing JSON strings within Cypher is generally slower than using APOC.
* **Fragility:** Changes to the JSON format can easily break the Cypher query.

**Method 3: Using a Programming Language (e.g., [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/))**

For more complex JSON structures or when you need more control over the import process, use a programming language like Python with a Neo4j driver.

```python
from neo4j import GraphDatabase
import json

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password" #replace with the password

driver = GraphDatabase.driver(uri, auth=(username, password))

def create_person_node(tx, record):
    tx.run("MERGE (p:Person {name: $name})", name=record['name'])

def create_friend_relationship(tx, person1_name, person2_name):
    tx.run("MATCH (p1:Person {name: $person1_name}), (p2:Person {name: $person2_name}) "
           "CREATE (p1)-[:FRIEND_OF]->(p2)", person1_name=person1_name, person2_name=person2_name)

with driver.session() as session:
    with open('path/to/your/data.json', 'r') as f:
        data = json.load(f)

    for record in data:
        session.execute_write(create_person_node, record)
        if 'friends' in record:
            for friend in record['friends']:
                session.execute_write(create_friend_relationship, record['name'], friend)
driver.close()
```

**Explanation:**

* The Python code connects to the Neo4j database using the Neo4j Python driver.
* It reads the JSON data from a file.
* For each record in the JSON data, it executes transactions to create `Person` nodes and `FRIEND_OF` relationships.

**Advantages of Programming Language Method:**

* **Flexibility:** You have full control over the import process and can handle complex JSON structures.
* **Error Handling:** You can implement robust error handling.
* **Performance:** Data transformation can be done efficiently in the programming language.

Experiment with different methods to determine the best approach for your specific JSON data and Neo4j use case.

To ensure a seamless and reliable data import experience, prioritize the APOC method or the Python script for complex data structures.
