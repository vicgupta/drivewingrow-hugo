---
title: "How to connect to Neo4j using a Python driver"
date: 2026-01-14T21:12:49-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-connect-to-Neo4j-using-a-Python-driver-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-connect-to-Neo4j-using-a-Python-driver-1024x512.jpg"
slug: "how-to-connect-to-neo4j-using-a-python-driver"
---
Neo4j, a leading graph database, offers a unique way to model and query data, but how do you actually interact with it from your [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) applications?

Graph databases, unlike relational databases, focus on relationships between data points, making them ideal for applications involving social networks, recommendation engines, and knowledge graphs. Connecting to Neo4j using a Python driver allows you to leverage this graph-focused approach within your Python workflows.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Connecting to Neo4j](#Connecting_to_Neo4j)
* [Executing Cypher Queries](#Executing_Cypher_Queries)
* [Closing the Connection](#Closing_the_Connection)

### Installation

Before you begin, you’ll need to install the Neo4j Python driver. Use pip, the Python package installer, for this:

```bash
pip install neo4j
```

### Connecting to Neo4j

The first step is establishing a connection to your Neo4j database. This involves providing the necessary connection details, such as the URI, username, and password.

```python
from neo4j import GraphDatabase

# Connection details - Replace with your Neo4j instance details
URI = "bolt://localhost:7687"
USERNAME = "neo4j"
PASSWORD = "your_password"

# Function to establish a connection
def connect_to_neo4j(uri, username, password):
    try:
        driver = GraphDatabase.driver(uri, auth=(username, password))
        return driver
    except Exception as e:
        print(f"Could not connect to Neo4j: {e}")
        return None
```

In this code:

* We import the `GraphDatabase` class from the `neo4j` module.
* We define connection parameters for URI, username, and password. **Important:** Replace `"localhost:7687"`, `"neo4j"`, and `"your_password"` with your actual Neo4j instance’s details.
* The `connect_to_neo4j` function attempts to create a `driver` object, which represents the connection pool to the Neo4j database. It also includes error handling.

### Executing Cypher Queries

Once you have a connection, you can execute Cypher queries against your Neo4j database. Cypher is Neo4j’s query language, designed to be intuitive and expressive for graph data.

```python
def execute_query(driver, query_string, parameters=None):
    try:
        with driver.session() as session:
            result = session.run(query_string, parameters)
            return result
    except Exception as e:
        print(f"Error executing query: {e}")
        return None
```

This code defines `execute_query` to run Cypher queries, taking the driver, the query string, and optional parameters as input.

* The `driver.session()` creates a session to interact with the database. The `with` statement ensures the session is properly closed afterward.
* `session.run()` executes the Cypher query. If parameters are provided, they are passed safely to the query, preventing Cypher injection vulnerabilities.

Let’s illustrate this with some examples:

**1. Creating a Node:**

```python
driver = connect_to_neo4j(URI, USERNAME, PASSWORD)

if driver:
    query = "CREATE (p:Person {name: $name, age: $age})"
    parameters = {"name": "Alice", "age": 30}
    result = execute_query(driver, query, parameters)

    if result:
        print("Node created successfully.")
    driver.close()
```

This code snippet creates a `Person` node with the properties `name` and `age`. The `$name` and `$age` are parameter placeholders, which are safely substituted by the driver.

**2. Creating a Relationship:**

```python
driver = connect_to_neo4j(URI, USERNAME, PASSWORD)

if driver:
    query = """
    MATCH (a:Person {name: $name_a}), (b:Person {name: $name_b})
    CREATE (a)-[:KNOWS]->(b)
    """
    parameters = {"name_a": "Alice", "name_b": "Bob"}
    result = execute_query(driver, query, parameters)

    if result:
        print("Relationship created successfully.")
    driver.close()
```

This example creates a `KNOWS` relationship between two `Person` nodes named Alice and Bob. The `MATCH` clause finds the nodes, and the `CREATE` clause establishes the relationship.

**3. Querying Data:**

```python
driver = connect_to_neo4j(URI, USERNAME, PASSWORD)

if driver:
    query = "MATCH (p:Person) WHERE p.age > $age_limit RETURN p.name, p.age"
    parameters = {"age_limit": 25}
    result = execute_query(driver, query, parameters)

    if result:
        for record in result:
            print(f"Name: {record['name']}, Age: {record['age']}")
    driver.close()
```

This query retrieves the names and ages of all `Person` nodes with an age greater than the specified `age_limit`. The results are iterated through, and the properties are printed.

**4. Handling Records**

The `result` object returned by `session.run()` is an iterable containing `Record` objects. Each `Record` object has named properties, which correspond to the column names in the `RETURN` clause of your Cypher query.

```python
driver = connect_to_neo4j(URI, USERNAME, PASSWORD)

if driver:
    query = "MATCH (p:Person) RETURN p.name AS Name, p.age AS Age"
    result = execute_query(driver, query)
    
    if result:
        for record in result:
            name = record["Name"]
            age = record["Age"]
            print(f"Name: {name}, Age: {age}")
    driver.close()
```

In this example, the `RETURN` clause uses `AS` to alias the properties `p.name` and `p.age` as `Name` and `Age` respectively. You can then access these properties from the `Record` objects using `record["Name"]` and `record["Age"]`.

### Closing the Connection

It is crucial to close the connection when you are finished interacting with the database. This releases resources and ensures proper database operation.

```python
driver.close()
```

The `driver.close()` method closes the connection pool, effectively disconnecting the Python driver from the Neo4j database. This should be done within a `finally` block to ensure it’s always executed, even if exceptions occur.

Explore the power of graph data by experimenting with these examples and crafting your own Cypher queries.
