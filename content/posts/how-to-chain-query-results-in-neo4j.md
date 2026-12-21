---
title: "How to chain query results in Neo4j"
date: 2026-01-14T21:12:55-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-chain-query-results-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-chain-query-results-in-Neo4j-1024x512.jpg"
slug: "how-to-chain-query-results-in-neo4j"
---
Neo4j’s power truly shines when you can traverse relationships to uncover hidden connections within your data – but what happens when you need to string multiple traversals together? This post explores the techniques for chaining query results in Neo4j, allowing for complex data exploration and manipulation.

Chaining query results enables you to use the output of one query as the input for another, effectively creating a pipeline for data processing. This is particularly useful when you need to perform several transformations or relationships traversals sequentially to reach a specific insight or outcome.

No specific installation steps are required beyond a working Neo4j database instance, which can be downloaded from the Neo4j website (<https://neo4j.com/download/>). Ensure you have a basic understanding of Cypher query language.

Let’s illustrate with a practical example. Imagine a knowledge graph representing a social network where nodes represent people and relationships indicate "FRIENDS\_WITH". We want to find all friends of friends of a specific person, and then retrieve the names of those second-degree connections.

**1. Initial Setup & Data Population**

First, we’ll create some sample data. This setup will include a few nodes (people) and some `FRIENDS_WITH` relationships. This can be executed directly in the Neo4j browser.

```cypher
CREATE (a:Person {name: "Alice"})
CREATE (b:Person {name: "Bob"})
CREATE (c:Person {name: "Charlie"})
CREATE (d:Person {name: "David"})
CREATE (e:Person {name: "Eve"})
CREATE (f:Person {name: "Frank"})

CREATE (a)-[:FRIENDS_WITH]->(b)
CREATE (a)-[:FRIENDS_WITH]->(c)
CREATE (b)-[:FRIENDS_WITH]->(d)
CREATE (c)-[:FRIENDS_WITH]->(e)
CREATE (d)-[:FRIENDS_WITH]->(f)
```

**2. First Query: Finding Friends of Friends**

This query finds all nodes that are friends of friends of "Alice." We’ll use the `RELATIONSHIP()` pattern to traverse two `FRIENDS_WITH` relationships.

```cypher
MATCH (alice:Person {name: "Alice"})-[:FRIENDS_WITH]->(friend)-[:FRIENDS_WITH]->(foaf:Person)
RETURN foaf
```

This query returns the nodes representing the friends of friends. The `foaf` variable holds these second-degree connections. However, we want to get their names directly, and this is where chaining comes in.

**3. Chaining with `UNWIND` and `APOC` (Advanced Graph Procedures)**

Neo4j’s built-in features provide some chaining capabilities, but for more complex scenarios, the APOC library significantly enhances the functionality. APOC provides a large collection of procedures that extend the Cypher language.

To use APOC, you need to ensure it’s installed in your Neo4j environment. This is generally done by downloading the APOC JAR file from the APOC GitHub releases page (<https://github.com/neo4j/apoc/releases>) and placing it in the `plugins` directory of your Neo4j installation, then restarting Neo4j.

Now, let’s chain the results using `UNWIND` within a single query:

```cypher
MATCH (alice:Person {name: "Alice"})-[:FRIENDS_WITH]->(friend)-[:FRIENDS_WITH]->(foaf:Person)
UNWIND [foaf] AS foaf_node
RETURN foaf_node.name AS friend_of_a_friend_name
```

The `UNWIND` clause takes the list of `foaf` nodes returned by the initial `MATCH` clause and expands it into multiple rows, allowing us to access the `name` property of each `foaf` node.

**4. Chaining with `WITH` Clause**

The `WITH` clause is a core feature in Cypher for chaining queries. It allows you to pass the results of one query as input to the next. Here’s how to achieve the same result using `WITH`.

```cypher
MATCH (alice:Person {name: "Alice"})-[:FRIENDS_WITH]->(friend)-[:FRIENDS_WITH]->(foaf:Person)
WITH foaf
RETURN foaf.name AS friend_of_a_friend_name
```

The `WITH foaf` clause takes the results of the `MATCH` clause (the `foaf` nodes) and passes them to the `RETURN` clause, allowing us to retrieve the `name` property directly.

**5. Chaining for Multiple Transformations**

Let’s build on this with another example. Suppose we want to find the names of all friends of friends of Alice, and then, for each of those friends of friends, retrieve their age if they have an age property. If they don’t, return "Unknown".

```cypher
MATCH (alice:Person {name: "Alice"})-[:FRIENDS_WITH]->(friend)-[:FRIENDS_WITH]->(foaf:Person)
WITH foaf
RETURN
  CASE
    WHEN foaf.age IS NOT NULL THEN foaf.age
    ELSE "Unknown"
  END AS age_of_friend_of_a_friend
```

This query demonstrates how the `WITH` clause can be used to pass intermediate results, enabling chained operations.

**6. Using `APOC.head` for Specific Element Extraction**

Sometimes, you might want to get a specific element from the results, rather than unwind them all. APOC’s `head` function helps with this.

```cypher
MATCH (alice:Person {name: "Alice"})-[:FRIENDS_WITH]->(friend)-[:FRIENDS_WITH]->(foaf:Person)
WITH head(collect(foaf)) AS first_foaf
RETURN first_foaf.name AS name_of_first_friend_of_a_friend
```

This query utilizes `collect` to gather all matching `foaf` nodes into a list and then `head` extracts the first element of the list. Finally, it returns the `name` property of that first `foaf` node.

By strategically combining `UNWIND`, `WITH`, and APOC procedures, you can build sophisticated chains to extract and transform data from your Neo4j graph database.

Explore Neo4j’s capabilities and start building your own complex data pipelines today.
