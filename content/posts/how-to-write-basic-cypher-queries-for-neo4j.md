---
title: "How to write basic Cypher queries for Neo4j"
date: 2026-01-14T21:13:04-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-write-basic-Cypher-queries-for-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-write-basic-Cypher-queries-for-Neo4j-1024x512.jpg"
slug: "how-to-write-basic-cypher-queries-for-neo4j"
---
Neo4j’s query language, Cypher, offers a declarative approach to graph data, allowing you to express your data retrieval needs in a way that feels remarkably close to natural language. Cypher simplifies interacting with graph databases, enabling you to easily navigate relationships and extract meaningful insights from connected data.

Cypher is a declarative graph query language designed by Neo4j. It allows you to express the patterns you’re looking for in a graph database, rather than specifying how to find them, abstracting away the complexity of graph traversal.

**Installation & Setup**

Before you begin writing Cypher queries, you’ll need a Neo4j environment. You can download and install Neo4j Desktop, Neo4j Aura (a cloud-based service), or set up a standalone Neo4j server. This guide assumes you have a Neo4j instance running and accessible. You can access Neo4j through the Neo4j Browser, which is a web interface provided with Neo4j.

**Basic Cypher Syntax**

Cypher queries are structured around patterns representing relationships between nodes and constraints specifying what you want to retrieve. The core elements are:

* **Nodes:** Represented by parentheses `(node_name)`.
* **Relationships:** Represented by arrows `-[RELATIONSHIP_TYPE]->`.
* **Properties:** Represented by colons `:` after the node or relationship name, e.g., `(n:Person {name: 'Alice'})`.
* **Variables:** Preceded by a colon, e.g., `(n:Person)` defines `n` as a variable referencing a `Person` node.
* **Clauses:** `MATCH`, `WHERE`, `RETURN`, `CREATE`, `DELETE`, etc., define the actions you want to perform.

**1. Matching Nodes and Relationships**

The `MATCH` clause is used to find patterns in the graph.

```cypher
// Find all nodes with the label 'Person'
match (p:Person)
return p
```

This query matches all nodes labeled ‘Person’ and returns them. Let’s create some data to query first.

```cypher
//Create nodes
create (a:Person {name: 'Alice', age: 30})
create (b:Person {name: 'Bob', age: 25})
create (c:Movie {title: 'The Matrix'})

//Create relationships
create (a)-[:KNOWS]->(b)
create (b)-[:LIKES]->(c)
```

Now, the first query will return Alice and Bob.

```cypher
// Find Alice and her relationships
match (a:Person {name: 'Alice'})-[r]-()
return a, r
```

This query finds the ‘Alice’ node and all relationships connected to it, returning both the node and the relationship.

**2. Filtering with WHERE**

The `WHERE` clause lets you filter the results based on properties.

```cypher
// Find all people older than 28
match (p:Person)
where p.age > 28
return p
```

This query will return both Alice and any other person node where the `age` property is greater than 28.

**3. Returning Specific Properties**

The `RETURN` clause dictates what information is returned by the query. You can specify individual properties or entire nodes/relationships.

```cypher
// Return only the names of all people
match (p:Person)
return p.name
```

This query returns a list containing just the `name` property for each `Person` node.

You can also use aliases to simplify property access.

```cypher
// Return the name and age of people, using aliases
match (p:Person)
return p.name as name, p.age as age
```

This query returns two columns, ‘name’ and ‘age’, populated with the respective properties from the `Person` nodes.

**4. Creating Nodes and Relationships**

The `CREATE` clause is used to add new data to the graph.

```cypher
// Create a new person named Charlie
create (c:Person {name: 'Charlie', age: 40})
```

This creates a new `Person` node with the properties `name` set to ‘Charlie’ and `age` set to 40.

```cypher
// Create a relationship between Alice and Charlie (Alice KNOWS Charlie)
match (a:Person {name: 'Alice'})
match (c:Person {name: 'Charlie'})
create (a)-[:KNOWS]->(c)
```

This query first finds Alice and Charlie nodes and then creates a `KNOWS` relationship from Alice to Charlie.

**5. Deleting Nodes and Relationships**

The `DELETE` clause removes data from the graph. **Use with extreme caution!**

```cypher
// Delete the relationship between Alice and Bob
match (a:Person {name: 'Alice'})-[r]-()
where r.type = 'KNOWS'
delete r
```

This query finds the `KNOWS` relationship between Alice and Bob and removes it from the graph.

To delete nodes, you must also delete all relationships connected to them.

```cypher
//Delete Alice and all of her relationships
match (a:Person {name: 'Alice'})
delete a
```

**6. Using Parameters**

Parameters allow you to make queries more dynamic and secure by preventing Cypher injection attacks.

```cypher
// Use a parameter to find a person by name
WITH {name} AS personName
match (p:Person {name: personName})
return p
```

In Neo4j Browser, you would execute this query with a parameter like `{name: 'Bob'}`.

**7. Using Pattern Comprehension**

Pattern comprehension enables you to work with multiple patterns and variables in a single query.

```cypher
// Find all people who know someone who likes a movie
match (p:Person)-[:KNOWS]->(k:Person)-[:LIKES]->(m:Movie)
return p.name, m.title
```

This query finds people (`p`) who have a `KNOWS` relationship with another person (`k`), and that person (`k`) has a `LIKES` relationship with a movie (`m`). It returns the name of the person (`p`) and the title of the movie (`m`).

**Best Practices**

* **Use indexes:** Create indexes on properties you frequently filter or sort by to improve query performance.
* **Profile queries:** Use the `PROFILE` keyword to analyze query execution plans and identify bottlenecks.
* **Keep queries simple:** Break down complex queries into smaller, more manageable steps.
* **Understand the graph schema:** Knowing the structure and properties of your graph is essential for writing effective Cypher queries.

Explore the Neo4j documentation for more advanced Cypher features and functions.
