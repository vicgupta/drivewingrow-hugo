---
title: "How to handle variable length paths in Neo4j"
date: 2026-01-14T21:13:01-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-handle-variable-length-paths-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-handle-variable-length-paths-in-Neo4j-1024x512.jpg"
slug: "how-to-handle-variable-length-paths-in-neo4j"
---
Neo4j’s strength lies in traversing relationships, but what happens when those relationships don’t have a predictable, fixed length? Handling variable length paths requires a nuanced understanding of Cypher’s capabilities.

Variable length paths in graph databases are sequences of nodes connected by relationships where the number of relationship hops between the start and end nodes isn’t predetermined – it can vary. This presents a challenge when querying because traditional path matching patterns require specifying a fixed number of relationships. Effectively handling them unlocks deeper insights from your graph data, revealing connections that would otherwise be missed.

No specific installation is required as variable length path handling is a core feature of Neo4j and is supported in all recent versions (4.x and 5.x). Ensure you have a Neo4j instance running and a graph with some data to experiment with. For this example, we’ll assume a simple graph with `Person` nodes and `KNOWS` relationships.

Let’s consider a dataset containing `Person` nodes and `KNOWS` relationships, representing connections between individuals. The goal is to find all paths between two people, regardless of the number of `KNOWS` relationships connecting them.

**1. Sample Data Creation**

First, populate the Neo4j database with some sample data. This code creates five `Person` nodes and establishes several `KNOWS` relationships between them.

```cypher
CREATE (a:Person {name: 'Alice'})
CREATE (b:Person {name: 'Bob'})
CREATE (c:Person {name: 'Charlie'})
CREATE (d:Person {name: 'David'})
CREATE (e:Person {name: 'Eve'})

CREATE (a)-[:KNOWS]->(b)
CREATE (a)-[:KNOWS]->(c)
CREATE (b)-[:KNOWS]->(d)
CREATE (c)-[:KNOWS]->(d)
CREATE (d)-[:KNOWS]->(e)
CREATE (e)-[:KNOWS]->(a)
```

**2. Using `*` for Variable Length Paths**

The simplest way to handle variable length paths is by using the `*` operator in your Cypher pattern. The `*` signifies “zero or more” relationships of the specified type.

```cypher
MATCH (start:Person {name: 'Alice'}), (end:Person {name: 'Eve'})
MATCH p=shortestPath((start)-[*..6]-(end))
RETURN p
```

* `MATCH (start:Person {name: 'Alice'}), (end:Person {name: 'Eve'})`: This part identifies the starting and ending nodes for the path.
* `MATCH p=shortestPath((start)-[*..6]-(end))`: This is the core of the variable-length path matching. The `[*..6]` specifies that we’re looking for paths with zero to six `KNOWS` relationships. Adjust the number according to your needs. If no upper bound is provided `[*]` will match paths of arbitrary length, which could lead to long query times and potentially impact performance.
* `RETURN p`: This returns the matched path `p`.

**3. Limiting Path Length with `[*1..5]`**

Sometimes, you need to restrict the maximum path length. The `[*1..5]` syntax allows you to specify a range for the number of relationships. This improves performance and prevents excessively long paths from being returned.

```cypher
MATCH (start:Person {name: 'Alice'}), (end:Person {name: 'Eve'})
MATCH p=shortestPath((start)-[*1..5]-(end))
RETURN p
```

This query finds paths between Alice and Eve with a minimum of 1 relationship and a maximum of 5 relationships.

**4. Using `OPTIONAL MATCH` for Non-Existent Paths**

If a path between the start and end nodes might not exist, using `OPTIONAL MATCH` ensures the query doesn’t fail and allows you to handle the absence of a path gracefully.

```cypher
MATCH (start:Person {name: 'Alice'})
OPTIONAL MATCH p=shortestPath((start)-[*..6]-(end:Person {name: 'Bob'}))
RETURN p
```

In this case, if a path between Alice and Bob exists, `p` will contain the path. If no path exists, `p` will be `null`. This allows you to check for the existence of a path within your application logic.

**5. Extracting Information from Variable Length Paths**

You can extract specific information from the nodes within a variable length path. For example, you might want to get the names of all the people in a path between Alice and Eve.

```cypher
MATCH (start:Person {name: 'Alice'})
MATCH p=shortestPath((start)-[*..6]-(end:Person {name: 'Eve'}))
UNWIND p.nodes AS node
RETURN node.name
```

This query retrieves all the node names encountered within the shortest path between Alice and Eve. The `UNWIND` clause expands the path `p` into individual nodes, allowing you to process each node independently.

**6. Using `RELATIONSHIP()` to access relationship properties**

If your relationships have properties, you can access them directly within the path pattern.

```cypher
CREATE (a:Person {name: 'Alice'})
CREATE (b:Person {name: 'Bob'})
CREATE (c:Person {name: 'Charlie'})
CREATE (d:Person {name: 'David'})
CREATE (e:Person {name: 'Eve'})

CREATE (a)-[r1:KNOWS {confidence: 0.8}]->(b)
CREATE (b)-[r2:KNOWS {confidence: 0.9}]->(d)
CREATE (d)-[r3:KNOWS {confidence: 0.7}]->(e)

MATCH (start:Person {name: 'Alice'})
MATCH p=shortestPath((start)-[*..3]-(end:Person {name: 'Eve'}))
RETURN p
```

This would return the path, but now if you were to access the `confidence` property of the `KNOWS` relationship, you can access it.

**7. Performance Considerations**

* **Limit Path Length:** Always define a reasonable upper bound on the path length using `[*1..n]` to prevent the query from exploring excessively long and potentially non-existent paths.
* **Use `shortestPath`:** Using `shortestPath` can significantly improve performance by limiting the search to the shortest possible paths.
* **Indexes:** Ensure that you have indexes on the properties used in your `MATCH` clauses (e.g., `Person.name`) to speed up node lookup.
* **Profile Queries:** Use Neo4j’s query profiling tools to analyze query execution and identify potential bottlenecks.

By mastering these techniques, you can unlock the power of variable length paths to uncover complex relationships within your graph data.

Explore the possibilities and experiment with your own graph data to discover the hidden connections within.
