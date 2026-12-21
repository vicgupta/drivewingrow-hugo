---
title: "How to filter results using the WHERE clause in Neo4j"
date: 2026-01-14T21:13:03-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-filter-results-using-the-WHERE-clause-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-filter-results-using-the-WHERE-clause-in-Neo4j-1024x512.jpg"
slug: "how-to-filter-results-using-the-where-clause-in-neo4j"
---
Neo4j, a leading graph database, allows for powerful querying capabilities, and understanding how to filter results is crucial for extracting meaningful insights.

The `WHERE` clause in Neo4j’s Cypher query language acts as a gatekeeper, enabling you to specify conditions that rows must meet to be included in the result set, ensuring you retrieve precisely the data you need. It’s akin to the `WHERE` clause in SQL, but tailored for the graph data model.

No installation is required as Neo4j provides a readily usable environment. You can access it through the Neo4j Browser, which is included in the Neo4j Desktop application, or by connecting programmatically using a driver.

Let’s delve into practical examples to illustrate how to effectively utilize the `WHERE` clause. We’ll begin with a simple graph and progressively demonstrate various filtering techniques.

**Example Graph:**

Imagine a graph representing a social network where nodes are `Person` and `Movie`, and relationships connect them via `ACTED_IN` and `LIKES`.

```cypher
CREATE (a:Person {name: 'Alice', age: 30})
CREATE (b:Person {name: 'Bob', age: 25})
CREATE (c:Person {name: 'Charlie', age: 40})
CREATE (d:Movie {title: 'Movie A', year: 2020})
CREATE (e:Movie {title: 'Movie B', year: 2022})
CREATE (f:Movie {title: 'Movie C', year: 2018})

CREATE (a)-[:ACTED_IN]->(d)
CREATE (a)-[:LIKES]->(e)
CREATE (b)-[:ACTED_IN]->(d)
CREATE (b)-[:LIKES]->(f)
CREATE (c)-[:ACTED_IN]->(e)
```

**1. Basic Filtering with Equality:**

The simplest application of the `WHERE` clause filters based on equality. Let’s say you want to find all `Person` nodes named ‘Alice’:

```cypher
MATCH (p:Person)
WHERE p.name = 'Alice'
RETURN p
```

This query matches all nodes labeled `Person` and then filters the results, returning only those where the `name` property is exactly ‘Alice’.

**2. Filtering with Numerical Comparisons:**

Filtering based on numerical comparisons is useful for age ranges or other quantifiable properties. To find all people older than 28:

```cypher
MATCH (p:Person)
WHERE p.age > 28
RETURN p
```

This query returns all `Person` nodes whose `age` property is greater than 28. You can use other comparison operators like `>=`, `<`, `<=`, and `<>` (not equal to).

**3. Filtering with String Comparisons:**

String comparisons allow for more complex filtering based on text content. To find movies whose titles start with "Movie":

```cypher
MATCH (m:Movie)
WHERE m.title STARTS WITH 'Movie'
RETURN m
```

The `STARTS WITH` operator checks if the `title` property begins with the specified string. Similar operators exist: `ENDS WITH` and `CONTAINS`. `CONTAINS` is case-sensitive by default.

**4. Filtering with `IN` Operator:**

The `IN` operator is useful when checking if a property’s value exists within a set of values. To find people whose names are either ‘Alice’ or ‘Bob’:

```cypher
MATCH (p:Person)
WHERE p.name IN ['Alice', 'Bob']
RETURN p
```

This query is equivalent to `(p.name = 'Alice') OR (p.name = 'Bob')`, but is often more readable when dealing with multiple values.

**5. Filtering with `AND` and `OR` Operators:**

You can combine multiple conditions using `AND` and `OR` to create more sophisticated filters. To find people older than 25 who like "Movie B":

```cypher
MATCH (p:Person)-[:LIKES]->(m:Movie)
WHERE p.age > 25 AND m.title = 'Movie B'
RETURN p, m
```

This query returns all `Person` nodes who are older than 25 and have a relationship `[:LIKES]` to a `Movie` node with the title ‘Movie B’.

**6. Filtering with `NOT` Operator:**

The `NOT` operator inverts a condition. To find people who are *not* named Alice:

```cypher
MATCH (p:Person)
WHERE NOT p.name = 'Alice'
RETURN p
```

This query returns all `Person` nodes where the `name` property is not ‘Alice’.

**7. Filtering with `IS NULL` and `IS NOT NULL`:**

These operators are essential for handling missing data. If you wanted to find people where the `email` property is missing (NULL), you would use:

```cypher
MATCH (p:Person)
WHERE p.email IS NULL
RETURN p
```

Conversely, to find people who have an email address, you use `p.email IS NOT NULL`.

**8. Filtering on Relationship Properties:**

You can also filter based on properties of the relationships. Let’s say the `ACTED_IN` relationship has a `role` property. To find people who acted as ‘Lead’ in ‘Movie A’:

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE m.title = 'Movie A' AND r.role = 'Lead'
RETURN p, m, r
```

This query retrieves the person, movie, and relationship where the movie title is ‘Movie A’ and the role on the relationship is ‘Lead’.

**9. Using Regular Expressions in `WHERE` Clause:**

Neo4j supports regular expressions for advanced string matching. To find movies whose titles contain the pattern "A":

```cypher
MATCH (m:Movie)
WHERE m.title =~ 'A'
RETURN m
```

The `=~` operator performs a regular expression match. Be mindful of performance implications when using regular expressions, as they can be more computationally expensive.

**Performance Considerations:**

* **Indexing:** For frequently filtered properties, create indexes to speed up query execution. For example, `CREATE INDEX ON :Person(age)`
* **Query Optimization:** Analyze query plans to identify potential bottlenecks and rewrite queries for better efficiency.
* **Data Modeling:** A well-designed graph schema can significantly impact query performance.

To maximize your Neo4j querying skills, explore the advanced features and optimizations available within the Cypher query language.
