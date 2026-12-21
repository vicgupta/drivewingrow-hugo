---
title: "How-to connect Python to a Neoj database using the official Neoj Python Driver"
date: 2026-01-06T18:07:18-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-connect-Python-to-a-Neoj-database-using-the-official-Neoj-Python-Driver-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-connect-Python-to-a-Neoj-database-using-the-official-Neoj-Python-Driver-1024x512.jpg"
slug: "how-to-connect-python-to-a-neoj-database-using-the-official-neoj-python-driver"
---
Neo4j, a graph database, allows for the exploration of relationships between data points in a way that relational databases often struggle with—but how do you actually interact with it programmatically? Connecting [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) to a Neo4j database unlocks the power of graph algorithms and enables you to build sophisticated data applications.

Graph databases store data as nodes and relationships, offering a flexible and intuitive structure for representing complex connections. Unlike traditional relational databases that rely on tables and joins, Neo4j allows you to traverse relationships directly, making it highly efficient for analyzing connected data. This approach is particularly valuable in scenarios such as social network analysis, recommendation engines, and fraud detection.

To begin, you’ll need to install the official Neo4j Python driver. This can be achieved using pip, the Python package installer. Open your terminal or command prompt and run the following command:

```bash
pip install neo4j
```

Now, let’s dive into the code. The following example demonstrates how to connect to a Neo4j database, create a node, establish a relationship, and query data.

```python
from neo4j import GraphDatabase

# Replace with your Neo4j connection details
uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password" # Replace with your password

# Establish a connection to the Neo4j database
driver = GraphDatabase.driver(uri, auth=(username, password))

def create_node_and_relationship(tx, node_label, node_properties, relationship_start_node, relationship_end_node, relationship_type, relationship_properties):
    query = (
        "CREATE (startNode: " + node_label + " " +  # create the start node with provided label and properties
        "SET startNode = $start_properties)" + # set properties for start node
        " CREATE (endNode: " + node_label + " " + # create the end node with provided label and properties
        "SET endNode = $end_properties)" + # set properties for end node
        " CREATE (startNode)-[:" + relationship_type + " " + # create the relationship with provided type and properties
        "SET " + relationship_type + " = $relationship_properties" + # set properties for the relationship
        " {target: endNode})" # end the relationship at endNode
    )
    tx.run(query, start_properties=node_properties, end_properties=node_properties, relationship_properties=relationship_properties)

def query_data(tx, query_string, parameters=None):
    result = tx.run(query_string, parameters)
    return result.data()

# Example usage:
try:
    with driver.session() as session:
        # Create a node
        session.execute_write(create_node_and_relationship, "Person", {"name": "Alice", "age": 30}, None, "Person", "FRIENDS_WITH", {"since": 2020})
        session.execute_write(create_node_and_relationship, "Person", {"name": "Bob", "age": 25}, None, "Person", "FRIENDS_WITH", {"since": 2021})

        # Query data
        query = "MATCH (p:Person) WHERE p.name = $name RETURN p"
        result = session.run(query, name="Alice")
        print("Found node:", result.single()[0])

        query = "MATCH (a:Person)-[:FRIENDS_WITH]->(b:Person) WHERE a.name = $name RETURN a, b"
        result = session.run(query, name="Alice")
        print("Alice's friends:", [record['b']]['name'] for record in result])

except Exception as e:
    print(f"An error occurred: {e}")
finally:
    if driver:
        driver.close()
```

This code establishes a connection to your Neo4j instance, defines functions to create nodes and relationships, and demonstrates querying data. Note that the `execute_write` function is used to ensure atomicity of the operations. The parameterized queries enhance security and readability.

This approach simplifies graph data interaction by leveraging the Neo4j driver’s robust functionality. Parameterized queries significantly improve security and maintainability of the code. By directly integrating with Neo4j’s query language, Cypher, you can perform sophisticated graph traversals with ease.

Explore the capabilities of Neo4j and Python by experimenting with different queries and data models.
