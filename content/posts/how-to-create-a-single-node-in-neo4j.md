---
title: "How to create a single node in Neo4j"
date: 2026-01-14T21:13:09-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-single-node-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-single-node-in-Neo4j-1024x512.jpg"
slug: "how-to-create-a-single-node-in-neo4j"
---
Neo4j, the leading graph database, allows you to model data as nodes and relationships, offering a powerful alternative to relational databases for certain use cases. This post will explore how to create a single node in Neo4j, covering both the Cypher query language and programmatic approaches.

A node in Neo4j represents an entity, much like a row in a relational database, but with the added benefit of representing complex relationships with other entities. Nodes are fundamental building blocks in a graph database, providing a structure to store and connect data.

**Installation (if needed)**

If you don’t have Neo4j installed, you can download it from the Neo4j website (<https://neo4j.com/download/>). Follow the instructions for your operating system. Once installed, you can access Neo4j via the Neo4j Browser, a web-based interface for interacting with the database.

**Creating a Node with Cypher**

Cypher is Neo4j’s graph query language. It’s designed to be relatively easy to read and write. The simplest way to create a node is using the `CREATE` clause.

```cypher
CREATE (n:Person {name: 'Alice', age: 30, city: 'London'})
RETURN n
```

Let’s break down this query:

* `CREATE (n:Person {name: 'Alice', age: 30, city: 'London'})`: This is the core command. It instructs Neo4j to create a node.
  + `(n)`: This declares a variable `n`. The variable `n` is a reference to the node that will be created. You can use any valid variable name here.
  + `:Person`: This defines the *label* of the node. Labels are like categories or types. In this example, we’re labeling the node as `Person`. A node can have one or more labels. Labels are mandatory.
  + `{name: 'Alice', age: 30, city: 'London'}`: This is a *map* that defines the properties of the node. Properties are key-value pairs that hold data about the node. Here, we’re setting the `name` property to ‘Alice’, the `age` property to 30, and the `city` property to ‘London’.
* `RETURN n`: This clause specifies what data to return after the operation completes. In this case, we’re returning the newly created node (`n`).

Executing this Cypher query in the Neo4j Browser will create a node with the label "Person" and the specified properties, and return the node to the browser.

**Creating a Node Programmatically (using the Neo4j Driver)**

The Neo4j Driver allows you to interact with Neo4j from various programming languages. Here’s an example using [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/):

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"  # Replace with your Neo4j URI
username = "neo4j"  # Replace with your Neo4j username
password = "your_password"  # Replace with your Neo4j password

driver = GraphDatabase.driver(uri, auth=(username, password))

def create_person_node(tx, name, age, city):
    query = (
        "CREATE (p:Person {name: $name, age: $age, city: $city})"
        "RETURN p"
    )
    result = tx.run(query, name=name, age=age, city=city)
    return result.single()

with driver.session() as session:
    person_node = session.run(create_person_node, "Bob", 42, "New York")
    print(person_node)

driver.close()
```

Explanation:

* `from neo4j import GraphDatabase`: Imports the necessary class from the Neo4j Driver.
* `uri`, `username`, `password`: These variables store the connection details for your Neo4j instance. *Replace the placeholder values with your actual credentials.*
* `driver = GraphDatabase.driver(...)`: Creates a driver instance, which handles the connection to the Neo4j database.
* `create_person_node(tx, name, age, city)`: This function defines a transaction that creates the person node.
  + `tx`: Represents the transaction being executed. Transactions ensure atomicity – either all operations succeed, or none do.
  + `query`: The Cypher query is embedded here, using parameters (`$name`, `$age`, `$city`) to prevent Cypher injection vulnerabilities and improve readability.
  + `tx.run(query, name=name, age=age, city=city)`: Executes the Cypher query within the transaction, passing the parameters.
  + `result.single()`: Retrieves the first result from the query (in this case, the created node).
* `with driver.session() as session:`: This creates a session, which allows you to execute multiple queries within a single context. The `with` statement ensures that the session is properly closed after use.
* `session.run(create_person_node, "Bob", 42, "New York")`: Executes the `create_person_node` transaction, passing the values for `name`, `age`, and `city`.
* `print(person_node)`: Prints the created node object to the console.
* `driver.close()`: Closes the connection to the Neo4j database.

This Python code demonstrates creating a node with the label "Person" and properties `name`, `age`, and `city`, using parameterized queries for security and clarity.

**Creating Nodes with Multiple Labels**

Neo4j nodes can have multiple labels, which is useful for classifying nodes into different categories.

```cypher
CREATE (n:Person:Customer {name: 'Charlie', email: 'charlie@example.com'})
RETURN n
```

In this example, the node `n` has two labels: `Person` and `Customer`. This means the node is both a person and a customer.

**Adding Properties After Node Creation**

If you need to add properties to a node after it has already been created, use the `MERGE` or `SET` clauses.

```cypher
MATCH (n:Person) WHERE n.name = 'Alice'
SET n.phone = '555-123-4567'
RETURN n
```

This query finds the node with the name ‘Alice’ and adds a `phone` property. `MERGE` is more appropriate when you want to ensure the node exists before adding properties, creating it if it doesn’t.

Explore the power of graph databases by experimenting with different node properties and relationship types.
