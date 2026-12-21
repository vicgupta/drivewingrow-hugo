---
title: "How to match and return all nodes in Neo4j"
date: 2026-01-14T21:13:07-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-match-and-return-all-nodes-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-match-and-return-all-nodes-in-Neo4j-1024x512.jpg"
slug: "how-to-match-and-return-all-nodes-in-neo4j"
---
Neo4j, the world’s leading graph database, excels at traversing and querying relationships between data points, but sometimes you need to retrieve all nodes that satisfy a specific criteria. This post will explore various techniques to match and return all nodes in Neo4j, ranging from simple queries to more complex pattern matching.

Matching nodes in Neo4j involves defining a pattern that the database searches for within its graph structure, and returning all nodes that fit that pattern. This is fundamental to querying graph databases effectively, allowing you to extract specific subsets of data based on their properties or relationships to other nodes.

No installation is required as Neo4j is assumed to be already set up and running. You will need access to the Neo4j browser or a client library (e.g., Neo4j Driver for [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), Java, etc.) to execute the provided Cypher queries.

Let’s explore different approaches with illustrative Cypher code examples:

Table of Contents

[Toggle](#)

* [1. Matching All Nodes of a Specific Label](#1_Matching_All_Nodes_of_a_Specific_Label)
* [2. Matching Nodes Based on Node Properties](#2_Matching_Nodes_Based_on_Node_Properties)
* [3. Matching Nodes with Pattern Matching](#3_Matching_Nodes_with_Pattern_Matching)
* [4. Matching Nodes with Relationship Properties](#4_Matching_Nodes_with_Relationship_Properties)
* [5. Matching Nodes and Returning Specific Properties](#5_Matching_Nodes_and_Returning_Specific_Properties)
* [6. Using LIMIT and SKIP for Pagination](#6_Using_LIMIT_and_SKIP_for_Pagination)
* [7. Using DETACH DELETE to remove nodes](#7_Using_DETACH_DELETE_to_remove_nodes)
* [8. Using WITH for intermediate results](#8_Using_WITH_for_intermediate_results)

### 1. Matching All Nodes of a Specific Label

The simplest scenario involves retrieving all nodes with a specific label. Labels are used to categorize nodes in Neo4j.

```cypher
// Returns all nodes with the label 'Person'
MATCH (n:Person)
RETURN n
```

This query uses `MATCH (n:Person)` to select all nodes that have the label `Person`. The `RETURN n` clause specifies that we want to return the entire node object for each matched node.

### 2. Matching Nodes Based on Node Properties

Often, you’ll need to match nodes based on the values of their properties.

```cypher
// Returns all nodes with the label 'Product' where the 'price' property is greater than 100
MATCH (p:Product)
WHERE p.price > 100
RETURN p
```

Here, we extend the previous example. `MATCH (p:Product)` selects all `Product` nodes. The `WHERE p.price > 100` clause filters the results to only include nodes where the `price` property is greater than 100. `RETURN p` then returns these filtered nodes.

### 3. Matching Nodes with Pattern Matching

Neo4j’s power lies in its ability to match complex patterns within the graph. This allows us to retrieve nodes based on their relationships and the properties of those relationships.

```cypher
// Returns all 'Person' nodes who have a 'FRIENDS_WITH' relationship to another 'Person' node
MATCH (p:Person)-[r:FRIENDS_WITH]->(f:Person)
RETURN p
```

This query finds all `Person` nodes (`p`) that have an outgoing `FRIENDS_WITH` relationship (`r`) to another `Person` node (`f`). This demonstrates a basic pattern matching approach that retrieves nodes based on relationship connections.

### 4. Matching Nodes with Relationship Properties

Just like node properties, relationships can also have properties that we can use in our matching criteria.

```cypher
// Returns all 'Person' nodes who have a 'FRIENDS_WITH' relationship with a 'weight' property greater than 5
MATCH (p:Person)-[r:FRIENDS_WITH]->(f:Person)
WHERE r.weight > 5
RETURN p
```

This query builds upon the previous example, adding a `WHERE` clause to filter the results based on the `weight` property of the `FRIENDS_WITH` relationship. This showcases filtering based on relationship properties.

### 5. Matching Nodes and Returning Specific Properties

Sometimes you don’t need to return the entire node; you might only be interested in certain properties.

```cypher
// Returns the 'name' and 'age' properties of all 'Person' nodes
MATCH (p:Person)
RETURN p.name, p.age
```

This query uses the `RETURN` clause to specify exactly which properties should be returned. Instead of returning the entire node `n`, it returns only the `name` and `age` properties.

### 6. Using `LIMIT` and `SKIP` for Pagination

When dealing with large datasets, you often want to retrieve results in batches. The `LIMIT` and `SKIP` clauses are useful for pagination.

```cypher
// Returns the first 10 'Product' nodes, skipping the first 20 nodes
MATCH (p:Product)
RETURN p
ORDER BY p.name
SKIP 20
LIMIT 10
```

This query retrieves a page of results. `SKIP 20` skips the first 20 nodes based on the ordering specified by `ORDER BY p.name`, and `LIMIT 10` restricts the result set to the next 10 nodes. The ordering is crucial for consistent pagination.

### 7. Using `DETACH DELETE` to remove nodes

This is more advanced but is often necessary for cleaning up or restructuring your graph.

```cypher
// Deletes all nodes with the label 'OldProduct' and all their relationships
MATCH (n:OldProduct)
DETACH DELETE n
```

`DETACH DELETE` is essential when deleting nodes that have relationships. Without `DETACH`, Neo4j will prevent deletion due to referential integrity constraints. This query effectively removes the nodes and any connections they have.

### 8. Using `WITH` for intermediate results

The `WITH` clause allows you to pass results from one part of a query to another. This is important for more complex operations.

```cypher
// Find all 'Person' nodes, then find their 'FRIENDS_WITH' relationships, and finally return the 'friend' nodes
MATCH (p:Person)
WITH p
MATCH (p)-[r:FRIENDS_WITH]->(f:Person)
RETURN f
```

This example demonstrates a two-step process. The first `MATCH` clause finds all `Person` nodes and passes them to the second `MATCH` clause using `WITH p`. The second `MATCH` clause then finds the `FRIENDS_WITH` relationships connected to those `Person` nodes and returns the `friend` nodes.

To deepen your understanding, experiment with these queries and modify them to suit your specific data and requirements.
