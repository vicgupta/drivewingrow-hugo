---
title: "How to Filter Nodes Using `WHERE` Clause"
date: 2026-01-14T21:14:22-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Filter-Nodes-Using-WHERE-Clause-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Filter-Nodes-Using-WHERE-Clause-1024x512.jpg"
slug: "how-to-filter-nodes-using-where-clause"
---
Imagine you have a vast network of interconnected data points, and you need to isolate a specific subset – how do you do it? The `WHERE` clause in graph databases provides a powerful mechanism for precisely selecting the nodes you need, refining your queries to extract meaningful insights.

The `WHERE` clause acts as a filter, allowing you to specify conditions that nodes must satisfy to be included in your query results. It’s analogous to the `WHERE` clause in SQL, providing a standard way to restrict the data retrieved based on node properties or relationships.

No specific installation is required as the `WHERE` clause is a fundamental part of most graph query languages like Cypher (Neo4j), Gremlin (Amazon Neptune, JanusGraph, etc.), and SPARQL (RDF databases). The examples provided below will use Cypher syntax for clarity, but the principles apply broadly.

Table of Contents

[Toggle](#)

* [Filtering by Node Properties](#Filtering_by_Node_Properties)
* [Filtering Based on Relationships](#Filtering_Based_on_Relationships)
* [Using IS NULL and IS NOT NULL](#Using_IS_NULL_and_IS_NOT_NULL)
* [Using Regular Expressions in the WHERE Clause](#Using_Regular_Expressions_in_the_WHERE_Clause)
* [Combining WHERE with other clauses](#Combining_WHERE_with_other_clauses)

### Filtering by Node Properties

The most common use of the `WHERE` clause is to filter nodes based on their properties. Let’s assume a graph database with nodes representing people, each having properties like `name`, `age`, and `city`.

**Example (Cypher):**

```cypher
// Find all people who are older than 30
MATCH (p:Person)
WHERE p.age > 30
RETURN p;
```

In this example, `MATCH (p:Person)` finds all nodes labeled `Person`. The `WHERE p.age > 30` clause then filters these nodes, only returning those where the `age` property is greater than 30. The `RETURN p` clause specifies which nodes should be returned.

**Example with Multiple Conditions:**

```cypher
// Find all people who are older than 30 and live in London
MATCH (p:Person)
WHERE p.age > 30 AND p.city = 'London'
RETURN p;
```

This query demonstrates combining multiple conditions within the `WHERE` clause using the `AND` operator. Both `p.age > 30` and `p.city = 'London'` must be true for a node to be included in the results.

**Example using `OR` operator:**

```cypher
// Find all people who are either older than 30 or live in London
MATCH (p:Person)
WHERE p.age > 30 OR p.city = 'London'
RETURN p;
```

This query utilizes the `OR` operator, meaning a node will be included if either the `age` is greater than 30 *or* the `city` is London, or both.

**Example with `IN` operator:**

```cypher
// Find all people who live in London, Paris, or New York
MATCH (p:Person)
WHERE p.city IN ['London', 'Paris', 'New York']
RETURN p;
```

The `IN` operator provides a concise way to check if a property’s value is within a specified list. This is more readable and efficient than multiple `OR` conditions.

### Filtering Based on Relationships

The `WHERE` clause isn’t limited to node properties; it can also filter based on relationship properties. Consider a graph where `Person` nodes have a relationship `FRIENDS_WITH` to other `Person` nodes, and the relationship has a property `since` indicating the year they became friends.

**Example:**

```cypher
// Find all friendships that started after 2020
MATCH (p1)-[r:FRIENDS_WITH]->(p2)
WHERE r.since > 2020
RETURN r;
```

This query selects all `FRIENDS_WITH` relationships where the `since` property is greater than 2020. `p1` and `p2` represent the nodes connected by the relationship `r`.

**Example: Filtering Relationships with Node Properties:**

```cypher
// Find all friendships between people older than 25 and people younger than 40
MATCH (p1:Person)-[r:FRIENDS_WITH]->(p2:Person)
WHERE p1.age > 25 AND p2.age < 40
RETURN r;
```

This demonstrates how to combine relationship property filtering with node property filtering within the `WHERE` clause, providing a powerful way to refine your queries.

### Using `IS NULL` and `IS NOT NULL`

Sometimes you need to find nodes where a property is missing or explicitly present. You can achieve this using `IS NULL` and `IS NOT NULL`.

**Example:**

```cypher
// Find all people who do not have an age specified
MATCH (p:Person)
WHERE p.age IS NULL
RETURN p;
```

This query will return all `Person` nodes where the `age` property is not defined.

**Example:**

```cypher
// Find all people who have an age specified
MATCH (p:Person)
WHERE p.age IS NOT NULL
RETURN p;
```

This query finds all `Person` nodes that have an `age` property defined.

### Using Regular Expressions in the `WHERE` Clause

Graph query languages often provide the ability to use regular expressions within the `WHERE` clause for more complex pattern matching.

**Example (Cypher – uses `CONTAINS` which is similar to `LIKE` in SQL):**

```cypher
// Find all people whose name starts with 'A'
MATCH (p:Person)
WHERE p.name CONTAINS 'A'
RETURN p;
```

The `CONTAINS` function performs a case-insensitive substring search. The specific function might vary depending on the graph database system.

### Combining `WHERE` with other clauses

The `WHERE` clause frequently works in conjunction with other clauses like `MATCH`, `OPTIONAL MATCH`, `ORDER BY`, and `LIMIT` to construct complex and precise queries. Experiment combining these clauses to achieve your specific data extraction goals.

To unlock more targeted insights from your graph data, practice crafting your queries with the `WHERE` clause.
