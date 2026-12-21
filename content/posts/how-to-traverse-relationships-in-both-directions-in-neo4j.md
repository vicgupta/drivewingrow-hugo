---
title: "How to traverse relationships in both directions in Neo4j"
date: 2026-01-14T21:12:57-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-traverse-relationships-in-both-directions-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-traverse-relationships-in-both-directions-in-Neo4j-1024x512.jpg"
slug: "how-to-traverse-relationships-in-both-directions-in-neo4j"
---
Neo4j, the world’s leading graph database, excels at representing and querying complex relationships, but understanding how to traverse these relationships in both directions is crucial for unlocking its full potential.

Bidirectional relationship traversal in Neo4j allows you to move from a node to its connected nodes in either direction along a relationship, providing a more complete view of your data and enabling more flexible queries. This is particularly important when relationships are not explicitly defined with directionality or when you need to explore connections from different perspectives.

No installation is required, assuming you already have a Neo4j database set up and running. You’ll need a Neo4j client such as the Neo4j Browser, a driver for your programming language (e.g., [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), Java), or the Cypher shell.

Let’s illustrate bidirectional traversal with several examples using Cypher, Neo4j’s query language. We’ll create a simple graph and then explore how to traverse relationships in both directions.

**1. Creating a Sample Graph**

First, we’ll create a small graph consisting of a few nodes and relationships. This will serve as the foundation for our traversal examples.

```cypher
// Create a person node
CREATE (p1:Person {name: 'Alice'})

// Create another person node
CREATE (p2:Person {name: 'Bob'})

// Create a person node
CREATE (p3:Person {name: 'Charlie'})

// Create a relationship between Alice and Bob (Alice KNOWS Bob)
CREATE (p1)-[:KNOWS]->(p2)

// Create a relationship between Bob and Charlie (Bob KNOWS Charlie)
CREATE (p2)-[:KNOWS]->(p3)

// Create a relationship between Charlie and Alice (Charlie KNOWS Alice)
CREATE (p3)-[:KNOWS]->(p1)
```

This code creates three `Person` nodes (Alice, Bob, and Charlie) and establishes `KNOWS` relationships between them, forming a connected graph.

**2. Traversing Relationships Using `()`**

The simplest way to traverse relationships is using the `()` notation. This allows you to follow a relationship in either direction.

```cypher
// Find all nodes connected to Alice (in either direction)
MATCH (node)
WHERE node-[r]-() OR ()-[r]-node
RETURN node
```

This query uses the `WHERE` clause with an OR condition. It searches for nodes connected to Alice either as the start node or as the end node of a relationship.

**3. Specifying Relationship Direction with `>` and `<`**

You can explicitly specify the direction of traversal using the `>` (outgoing) and `<` (incoming) operators. While `()` traverses in both directions, `>` and `<` offer more granular control.

```cypher
// Find people that Alice knows (outgoing relationship)
MATCH (alice:Person {name: 'Alice'})-[r:KNOWS]->(knows:Person)
RETURN knows

// Find people who know Alice (incoming relationship)
MATCH (alice:Person {name: 'Alice'})<-[r:KNOWS]-(knows:Person)
RETURN knows
```

The first query finds all persons Alice `KNOWS` using `->`. The second query finds all persons who `KNOWS` Alice using `<-`.

**4. Traversing Multiple Relationship Hops**

Bidirectional traversal becomes particularly powerful when traversing multiple relationship hops.

```cypher
// Find people who know someone who knows Alice
MATCH (alice:Person {name: 'Alice'})-[:KNOWS*1..2]->(friend)-[:KNOWS]->(friendOfFriend)
RETURN friendOfFriend
```

This query finds nodes that are within one or two `KNOWS` relationship hops from Alice. The `*1..2` indicates a variable-length path between one and two hops.

**5. Using `OPTIONAL MATCH` for Robustness**

When traversing relationships, it’s possible that a path might not exist. `OPTIONAL MATCH` is useful for handling these cases gracefully, preventing queries from failing.

```cypher
// Find people who might know someone who knows Alice.
MATCH (alice:Person {name: 'Alice'})
MATCH (alice)-[:KNOWS*1..2]->(friend)
OPTIONAL MATCH (friend)-[:KNOWS]->(friendOfFriend)
RETURN friendOfFriend
```

This query attempts to find nodes that know someone who knows Alice, but if a connection isn’t found it won’t throw an error. The `friendOfFriend` variable will be null in cases where the path doesn’t exist.

**6. Traversing with Properties**

Relationships can have properties. You can use these properties in your traversal queries.

```cypher
// Create a relationship with a property
MATCH (p1:Person {name: 'Alice'})
CREATE (p1)-[:KNOWS {since: 2020}]->(p2:Person {name: 'Bob'})

// Find all relationships where 'since' is greater than 2019.
MATCH ()-[r:KNOWS]->()
WHERE r.since > 2019
RETURN r
```

The query retrieves all `KNOWS` relationships where the `since` property is greater than 2019. This demonstrates how to combine bidirectional traversal with property filtering.

**7. Using `IN` and `OUT` for Concise Patterns**

Neo4j 4.0 introduced `IN` and `OUT` keywords for more concise pattern matching when dealing with incoming and outgoing relationships, respectively.

```cypher
// Find all people who either know Alice or are known by Alice
MATCH (p:Person)
WHERE p.name = 'Alice'
MATCH (p)<-[r]-() | (p)-[r]->()
RETURN r
```

This query succinctly identifies all relationships connected to Alice, regardless of direction, utilizing the `IN` and `OUT` keywords. The pattern `(p)<-[r]-()` represents incoming relationships to `p`, and `(p)-[r]->()` represents outgoing relationships from `p`.

Mastering bidirectional relationship traversal will significantly enhance your ability to query and analyze data within your Neo4j graph database.
