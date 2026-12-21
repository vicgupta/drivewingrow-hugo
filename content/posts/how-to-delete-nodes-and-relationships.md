---
title: "How to Delete Nodes and Relationships"
date: 2026-01-14T21:14:20-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Delete-Nodes-and-Relationships-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Delete-Nodes-and-Relationships-1024x512.jpg"
slug: "how-to-delete-nodes-and-relationships"
---
Table of Contents

[Toggle](#)

* [Introduction](#Introduction)
  + [Installation](#Installation)
  + [Deleting Nodes](#Deleting_Nodes)
  + [Deleting Relationships](#Deleting_Relationships)

## Introduction

Ever felt the need to tidy up your graph database, removing outdated or irrelevant information?

Deleting nodes and relationships is a fundamental operation in graph databases, essential for maintaining data integrity and optimizing performance. This process involves identifying the specific nodes and relationships to be removed and executing the appropriate commands to permanently erase them from the database.

### Installation

No specific installation is required as this pertains to graph database operations using a client library. Ensure you have a graph database (like Neo4j, JanusGraph, etc.) installed and a suitable client library for your programming language. The examples below use Neo4j with the [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) driver.

### Deleting Nodes

Deleting nodes can be straightforward or require careful consideration of connected relationships. Simply deleting a node without handling its relationships can lead to orphaned relationships, which can negatively impact query performance and data consistency.

Here’s a breakdown with examples using Neo4j and the Python driver:

**1. Deleting a Node by ID:**

This is the most direct method when you know the node’s internal ID.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def delete_node_by_id(tx, node_id):
    query = f"MATCH (n) WHERE id(n) = $node_id DELETE n"
    tx.run(query, node_id=node_id)

with driver.session() as session:
    session.execute_write(delete_node_by_id, 123) # Replace 123 with the actual node ID
    print("Node deleted successfully by ID.")

driver.close()
```

**Explanation:**

* The code establishes a connection to the Neo4j database using the provided URI, username, and password.
* `delete_node_by_id` function takes a transaction and a node ID as input.
* The Cypher query `MATCH (n) WHERE id(n) = $node_id DELETE n` finds the node with the specified ID and deletes it.
* `session.execute_write` ensures the operation is performed within a transaction, maintaining data consistency. The `execute_write` method guarantees atomicity; the operation either completes fully or has no effect.

**2. Deleting a Node by Properties:**

If you don’t know the node’s ID, you can delete it based on its properties.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def delete_node_by_properties(tx, name, age):
    query = f"MATCH (n) WHERE n.name = $name AND n.age = $age DELETE n"
    tx.run(query, name=name, age=age)

with driver.session() as session:
    session.execute_write(delete_node_by_properties, "Alice", 30) # Replace with actual name and age
    print("Node deleted successfully by properties.")

driver.close()
```

**Explanation:**

* The `delete_node_by_properties` function uses a Cypher query that matches a node based on its ‘name’ and ‘age’ properties.
* The `WHERE` clause filters the nodes to find the one with the specified properties.
* This method is useful when you don’t have the internal node ID but know some identifying characteristics.

**3. Deleting a Node and its Relationships (Cascading Delete):**

This approach removes the node and all relationships connected to it.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def delete_node_with_relationships(tx, name, age):
    query = f"""
    MATCH (n)
    WHERE n.name = $name AND n.age = $age
    DETACH DELETE n
    """
    tx.run(query, name=name, age=age)

with driver.session() as session:
    session.execute_write(delete_node_with_relationships, "Bob", 25)
    print("Node and its relationships deleted successfully.")

driver.close()
```

**Explanation:**

* The `DETACH DELETE` clause in the Cypher query is crucial for cascading deletion.
* `DETACH` first removes the relationships connected to the node.
* Then, `DELETE` removes the node itself.
* Be very cautious when using `DETACH DELETE`, as it can remove a significant amount of data. Ensure you fully understand the consequences before executing this.

### Deleting Relationships

Deleting relationships involves specifying the type of relationship and the nodes it connects.

**1. Deleting a Relationship by Type and Node IDs:**

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def delete_relationship_by_ids(tx, node1_id, node2_id, relationship_type):
    query = f"""
    MATCH (n1)-[r:{relationship_type}]->(n2)
    WHERE id(n1) = $node1_id AND id(n2) = $node2_id
    DELETE r
    """
    tx.run(query, node1_id=node1_id, node2_id=node2_id, relationship_type=relationship_type)

with driver.session() as session:
    session.execute_write(delete_relationship_by_ids, 123, 456, "KNOWS")
    print("Relationship deleted successfully by IDs.")

driver.close()
```

**Explanation:**

* The Cypher query `MATCH (n1)-[r:{relationship_type}]->(n2)` identifies the relationship `r` of a specific type connecting nodes `n1` and `n2`.
* The `WHERE` clause filters by the IDs of the nodes connected by the relationship.
* The `DELETE r` statement removes the relationship.

**2. Deleting a Relationship by Properties:**

Similar to nodes, relationships can be deleted based on their properties.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def delete_relationship_by_properties(tx, relationship_type, property_name, property_value):
    query = f"""
    MATCH (n)-[r:{relationship_type}]->(m)
    WHERE r.{property_name} = $property_value
    DELETE r
    """
    tx.run(query, relationship_type=relationship_type, property_name=property_name, property_value=property_value)

with driver.session() as session:
    session.execute_write(delete_relationship_by_properties, "LIKES", "rating", 5)
    print("Relationship deleted successfully by properties.")

driver.close()
```

**Explanation:**

* This approach uses a property on the relationship itself to identify the relationship to be deleted.
* The query matches relationships of a specific type (`relationship_type`) and filters based on a property (`property_name`) with a specific value (`property_value`).

**3. Deleting All Relationships of a Certain Type:**

This removes all relationships of a specific type regardless of the connected nodes.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def delete_all_relationships_by_type(tx, relationship_type):
    query = f"MATCH ()-[r:{relationship_type}]->() DELETE r"
    tx.run(query, relationship_type=relationship_type)

with driver.session() as session:
    session.execute_write(delete_all_relationships_by_type, "FRIEND_OF")
    print("All relationships of the specified type deleted.")

driver.close()
```

**Explanation:**

* The `MATCH ()-[r:{relationship_type}]->()` pattern matches any relationship of the specified type, regardless of the nodes it connects.
* `DELETE r` removes all those relationships. This is a powerful operation and requires careful consideration as it impacts a large portion of your graph.

Always back up your graph database before performing large-scale delete operations.

Explore the possibilities of graph data manipulation to refine your database.
