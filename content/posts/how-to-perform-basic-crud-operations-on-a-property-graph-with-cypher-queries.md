---
title: "How-to perform basic CRUD operations on a property graph with Cypher queries"
date: 2026-01-10T12:00:47-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-basic-CRUD-operations-on-a-property-graph-with-Cypher-queries-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-basic-CRUD-operations-on-a-property-graph-with-Cypher-queries-1024x512.jpg"
slug: "how-to-perform-basic-crud-operations-on-a-property-graph-with-cypher-queries"
---
Property graphs offer a powerful way to model and query complex relationships between data, going beyond the capabilities of traditional relational databases. This post will explore how to perform fundamental Create, Read, Update, and Delete (CRUD) operations on a property graph using Cypher, the declarative graph query language used by Neo4j.

A property graph represents data as nodes and relationships, where both nodes and relationships can have properties – key-value pairs that describe them. This allows for a rich and flexible data model that mirrors real-world connections more naturally than a tabular structure, facilitating efficient traversal and analysis of interconnected data.

Table of Contents

[Toggle](#)

* [Installation and Setup](#Installation_and_Setup)
* [Creating Nodes (Create)](#Creating_Nodes_Create)
* [Reading Nodes (Read)](#Reading_Nodes_Read)
* [Creating Relationships (Create)](#Creating_Relationships_Create)
* [Reading Relationships (Read)](#Reading_Relationships_Read)
* [Updating Nodes (Update)](#Updating_Nodes_Update)
* [Deleting Nodes (Delete)](#Deleting_Nodes_Delete)
* [Why This is Effective](#Why_This_is_Effective)

### Installation and Setup

Before proceeding, you will need a Neo4j database instance. You can download and install Neo4j Community Edition from the official Neo4j website (<https://neo4j.com/download/>). Once installed, you can access the Neo4j browser, which provides a user interface for interacting with your graph database. Alternatively, you can connect using a driver from your preferred programming language (e.g., [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), Java).

### Creating Nodes (Create)

The `CREATE` clause in Cypher is used to add new nodes to the graph. Let’s create a few `Person` nodes:

```cypher
CREATE (p:Person {name: 'Alice', age: 30, city: 'London'})
RETURN p
```

This query creates a node labeled `Person` with properties `name`, `age`, and `city`. The `RETURN p` clause returns the created node for verification. You can create multiple nodes with a single query:

```cypher
CREATE (a:Person {name: 'Bob', age: 25, city: 'New York'}),
       (c:Person {name: 'Charlie', age: 35, city: 'Paris'})
RETURN a, c
```

### Reading Nodes (Read)

The `MATCH` clause is fundamental for retrieving data from the graph. Let’s retrieve all `Person` nodes:

```cypher
MATCH (p:Person)
RETURN p
```

This query finds all nodes with the label `Person` and returns them. You can filter results using `WHERE` clause:

```cypher
MATCH (p:Person)
WHERE p.age > 28
RETURN p
```

This query retrieves only `Person` nodes where the `age` property is greater than 28. You can also use parameters for dynamic filtering:

```cypher
MATCH (p:Person)
WHERE p.age > $minAge
RETURN p
```

In this case `$minAge` represents a parameter that must be passed during query execution to define the age threshold.

### Creating Relationships (Create)

Relationships connect nodes in a property graph. Let’s create a `KNOWS` relationship between Alice and Bob:

```cypher
MATCH (a:Person {name: 'Alice'}), (b:Person {name: 'Bob'})
CREATE (a)-[:KNOWS]->(b)
RETURN a, b
```

This query finds nodes named ‘Alice’ and ‘Bob’, and creates a directed relationship of type `KNOWS` from Alice to Bob. You can add properties to relationships:

```cypher
MATCH (a:Person {name: 'Alice'}), (b:Person {name: 'Bob'})
CREATE (a)-[:KNOWS {since: 2020}]->(b)
RETURN a, b
```

This query adds a `since` property with a value of 2020 to the `KNOWS` relationship.

### Reading Relationships (Read)

To read relationships, you use `MATCH` similarly to how you read nodes. Let’s find all relationships where Alice `KNOWS` someone:

```cypher
MATCH (a:Person {name: 'Alice'})-[r:KNOWS]->(b:Person)
RETURN a, r, b
```

This query matches a `Person` node named ‘Alice’, an outgoing relationship of type `KNOWS`, and another `Person` node. It returns all three components.

### Updating Nodes (Update)

The `SET` clause is used to update properties of nodes and relationships. Let’s update Alice’s city:

```cypher
MATCH (p:Person {name: 'Alice'})
SET p.city = 'Berlin'
RETURN p
```

This query finds the `Person` node named ‘Alice’ and sets its `city` property to ‘Berlin’. You can update multiple properties at once:

```cypher
MATCH (p:Person {name: 'Alice'})
SET p.city = 'Berlin', p.occupation = 'Engineer'
RETURN p
```

Updating relationship properties works similarly:

```cypher
MATCH (a:Person {name: 'Alice'})-[r:KNOWS]->(b:Person {name: 'Bob'})
SET r.strength = 0.8
RETURN a, r, b
```

### Deleting Nodes (Delete)

The `DELETE` clause removes nodes and relationships from the graph. Let’s delete the `KNOWS` relationship between Alice and Bob:

```cypher
MATCH (a:Person {name: 'Alice'})-[r:KNOWS]->(b:Person {name: 'Bob'})
DELETE r
RETURN a, b
```

To delete a node, you must first delete any relationships connected to it. Otherwise, the deletion will fail. This example deletes Alice:

```cypher
MATCH (p:Person {name: 'Alice'})-[r]-()
DELETE r
MATCH (p:Person {name: 'Alice'})
DELETE p
```

This first query deletes all relationships connected to Alice. The second query then deletes the Alice node itself. Be extremely cautious when deleting nodes, as this operation is irreversible.

### Why This is Effective

Graph databases, and Cypher specifically, are exceptionally efficient for managing interconnected data. Cypher’s declarative nature allows you to focus on *what* data you want, rather than *how* to retrieve it. This promotes code readability and maintainability, and makes complex queries easier to write and understand.

Explore more advanced Cypher features, such as pattern matching and graph algorithms, to unlock the full potential of your property graph.
