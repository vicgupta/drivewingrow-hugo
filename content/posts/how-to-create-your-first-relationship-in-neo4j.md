---
title: "How to Create Your First Relationship in Neo4j"
date: 2026-01-14T21:14:23-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Create-Your-First-Relationship-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Create-Your-First-Relationship-in-Neo4j-1024x512.jpg"
slug: "how-to-create-your-first-relationship-in-neo4j"
---
Table of Contents

[Toggle](#)

* [How to Create Your First Relationship in Neo4j](#How_to_Create_Your_First_Relationship_in_Neo4j)
  + [Installation & Setup](#Installation_Setup)
  + [Creating Nodes](#Creating_Nodes)
  + [Creating a Relationship](#Creating_a_Relationship)
  + [Adding Properties to Relationships](#Adding_Properties_to_Relationships)
  + [Creating a Relationship with a Node Creation](#Creating_a_Relationship_with_a_Node_Creation)
  + [Reading the Relationship](#Reading_the_Relationship)

## How to Create Your First Relationship in Neo4j

Ever wondered how to connect data points to reveal deeper insights? This post will guide you through the process of establishing your first relationship in Neo4j, the world’s leading graph database.

Graph databases excel at representing and querying relationships between data entities, unlike relational databases that struggle with complex connections. Relationships are the backbone of a graph database, defining how nodes (entities) are linked and providing context to the data stored within.

### Installation & Setup

Before we begin, ensure you have Neo4j installed and running. You can download the appropriate version for your operating system from the official Neo4j website (<https://neo4j.com/download/>). Once installed, start the Neo4j server and access the Neo4j Browser at `http://localhost:7474/browser/`. You’ll use the Neo4j Browser for interacting with the database.

### Creating Nodes

Before establishing a relationship, we need nodes to connect. Let’s create two nodes: a `Person` node named "Alice" and a `Person` node named "Bob".

```cypher
CREATE (alice:Person {name: "Alice"})
RETURN alice
```

This Cypher query creates a node with the label `Person` and the property `name` set to "Alice". The `RETURN alice` clause allows us to see the created node in the Neo4j Browser.

```cypher
CREATE (bob:Person {name: "Bob"})
RETURN bob
```

Similarly, this query creates a `Person` node named "Bob".

### Creating a Relationship

Now, let’s connect Alice and Bob with a `FRIENDS_WITH` relationship.

```cypher
MATCH (a:Person {name: "Alice"}), (b:Person {name: "Bob"})
CREATE (a)-[:FRIENDS_WITH]->(b)
RETURN a, b
```

Let’s break down this query:

* `MATCH (a:Person {name: "Alice"}), (b:Person {name: "Bob"})`: This part finds the nodes we created earlier. `a` and `b` are variables representing the nodes. The `:Person` specifies that we are looking for nodes with the `Person` label, and `{name: "Alice"}` and `{name: "Bob"}` specify the exact `name` property to match.
* `CREATE (a)-[:FRIENDS_WITH]->(b)`: This is the core of the relationship creation. `(a)-[:FRIENDS_WITH]->(b)` defines a directed relationship. `a` is the *source* node, `b` is the *target* node, and `FRIENDS_WITH` is the *relationship type*. The `->` indicates the direction of the relationship – Alice friends with Bob. If you wanted a mutual friendship, you would use `-[FRIENDS_WITH]->`.
* `RETURN a, b`: This clause returns the source and target nodes involved in the newly created relationship.

### Adding Properties to Relationships

Relationships, like nodes, can have properties. Let’s add a `since` property to the `FRIENDS_WITH` relationship to indicate when Alice and Bob became friends.

```cypher
MATCH (a:Person {name: "Alice"}), (b:Person {name: "Bob"})
MATCH (a)-[r:FRIENDS_WITH]->(b)
SET r.since = 2020
RETURN r
```

Here’s what’s happening:

* `MATCH (a:Person {name: "Alice"}), (b:Person {name: "Bob"})`: As before, this locates Alice and Bob.
* `MATCH (a)-[r:FRIENDS_WITH]->(b)`: This finds the existing `FRIENDS_WITH` relationship between Alice and Bob and assigns it to the variable `r`. The `[r:FRIENDS_WITH]` part specifies that we are looking for a relationship *of type* `FRIENDS_WITH`.
* `SET r.since = 2020`: This sets the `since` property of the relationship `r` to the value 2020.
* `RETURN r`: This returns the relationship with its newly added property.

### Creating a Relationship with a Node Creation

You can create a relationship and a node in a single query. For example, let’s create a `KNOWS` relationship from Alice to a new `Person` node named "Charlie".

```cypher
MATCH (alice:Person {name: "Alice"})
CREATE (alice)-[:KNOWS]->(charlie:Person {name: "Charlie"})
RETURN alice, charlie
```

This query creates a `KNOWS` relationship from Alice to a newly created `Person` node named Charlie. Notice that the node creation happens as part of the relationship creation.

### Reading the Relationship

To verify the relationships, you can use the following Cypher query:

```cypher
MATCH (p:Person)-[r]->(n:Person)
RETURN p.name AS Source, type(r) AS RelationshipType, n.name AS Target
```

This query will return all the relationships between `Person` nodes, showing the source person, the relationship type, and the target person.

By following these steps, you’ve successfully created your first relationships in Neo4j, laying the foundation for exploring connected data.

Now, explore more relationship types and properties to unlock the full potential of your graph database.
