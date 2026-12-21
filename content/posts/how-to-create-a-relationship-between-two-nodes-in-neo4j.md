---
title: "How to create a relationship between two nodes in Neo4j"
date: 2026-01-14T21:13:08-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-relationship-between-two-nodes-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-relationship-between-two-nodes-in-Neo4j-1024x512.jpg"
slug: "how-to-create-a-relationship-between-two-nodes-in-neo4j"
---
Neo4j, a graph database, excels at representing and querying relationships, but establishing those relationships initially is a core skill for any Neo4j developer.

At its heart, a graph database is composed of nodes and relationships, where nodes represent entities and relationships define how those entities are connected. Creating relationships between nodes is how you build the structure of your graph, and it’s essential for leveraging Neo4j’s powerful query capabilities.

**Setting up Neo4j**

Before you can create relationships, you’ll need a Neo4j instance. This can be done in several ways:

* **Desktop Edition:** Download and install the Neo4j Desktop application from the Neo4j website (<https://neo4j.com/download/>). This is ideal for development and experimentation.
* **Cloud:** Neo4j Aura is a fully managed cloud database service. It’s an excellent option for production environments and offers a free tier for getting started.
* **Standalone:** You can download the Neo4j server and run it directly on your machine, but this requires more manual configuration.

Once Neo4j is running, access it via the Neo4j Browser at `http://localhost:7474/`. You’ll be prompted to create a password for the `neo4j` user during the initial setup.

**Creating Relationships with Cypher**

Cypher is Neo4j’s graph query language, and it’s the primary tool for creating relationships. Let’s break down how to do this with progressively complex examples.

**1. Basic Relationship Creation**

The simplest form of relationship creation involves connecting two existing nodes.

```cypher
// Create two nodes: Person and Movie
CREATE (p:Person {name: 'Alice'})
CREATE (m:Movie {title: 'The Matrix'})

// Create a KNOWS relationship between Alice and Bob
MATCH (p:Person {name: 'Alice'}), (m:Movie {title: 'The Matrix'})
CREATE (p)-[:KNOWS]->(m)

// Verify the relationship exists
MATCH (p:Person {name: 'Alice'})-[r:KNOWS]->(m:Movie {title: 'The Matrix'})
RETURN p, r, m
```

*Explanation:*

* `CREATE (p:Person {name: 'Alice'})` and `CREATE (m:Movie {title: 'The Matrix'})`: These statements create two nodes. The `(p:Person)` and `(m:Movie)` define the nodes and assign them labels (`Person` and `Movie`, respectively). The `{name: 'Alice'}` and `{title: 'The Matrix'}` specify the properties of each node.
* `MATCH (p:Person {name: 'Alice'}), (m:Movie {title: 'The Matrix'})`: This `MATCH` clause finds the nodes created in the previous step, ensuring we’re connecting to the correct nodes.
* `CREATE (p)-[:KNOWS]->(m)`: This is the core relationship creation statement. `(p)-[:KNOWS]->(m)` defines a directed relationship named `KNOWS` from node `p` to node `m`. The `->` indicates the direction of the relationship. If you want an undirected relationship, use `-[:KNOWS]-(m)`.
* `MATCH (p:Person {name: 'Alice'})-[r:KNOWS]->(m:Movie {title: 'The Matrix'}) RETURN p, r, m`: This query verifies that the relationship was created successfully. It matches a `Person` node named ‘Alice’, a `KNOWS` relationship (`r`), and a `Movie` node named ‘The Matrix’, and then returns those nodes and the relationship.

**2. Creating Nodes and Relationships in a Single Statement**

You can streamline the process by creating nodes and relationships in a single statement.

```cypher
// Create a Person node and a Movie node, and create a KNOWS relationship between them
CREATE (p:Person {name: 'Bob'})-[:LIKES]->(m:Movie {title: 'Inception'})
RETURN p, m
```

*Explanation:*

This statement combines node creation and relationship creation. The `CREATE (p:Person {name: 'Bob'})-[:LIKES]->(m:Movie {title: 'Inception'})` construct creates a `Person` node named ‘Bob’, a `Movie` node named ‘Inception’, and a directed `LIKES` relationship from ‘Bob’ to ‘Inception’ in a single operation. This is more efficient than creating them separately.

**3. Specifying Relationship Properties**

Relationships can also have properties to store additional information about the connection.

```cypher
// Create a relationship with properties
CREATE (p:Person {name: 'Charlie'})-[r:FOLLOWS {since: 2020, frequency: 'weekly'}]->(m:Movie {title: 'Interstellar'})
RETURN p, r, m
```

*Explanation:*

* `CREATE (p:Person {name: 'Charlie'})-[r:FOLLOWS {since: 2020, frequency: 'weekly'}]->(m:Movie {title: 'Interstellar'})`: This creates a `Person` node named ‘Charlie’, a `Movie` node named ‘Interstellar’, and a directed `FOLLOWS` relationship from ‘Charlie’ to ‘Interstellar’. Crucially, it includes a properties map `{since: 2020, frequency: 'weekly'}` directly within the relationship definition. The relationship is assigned to the variable `r`.
* `RETURN p, r, m`: This returns the Person node, the relationship itself, and the Movie node so we can confirm the relationship properties were created.

**4. Using Variables and Parameters**

Using variables and parameters makes your Cypher queries more dynamic and reusable.

```cypher
// Define parameters
WITH {personName: 'David', movieTitle: 'Blade Runner'} AS params

// Create a relationship using the parameters
CREATE (p:Person {name: params.personName})-[:WATCHED]->(m:Movie {title: params.movieTitle})
RETURN p, m
```

*Explanation:*

* `WITH {personName: 'David', movieTitle: 'Blade Runner'} AS params`: This defines a map (dictionary) called `params` containing the names for a `Person` and `Movie`. This allows you to pass values into your query dynamically, rather than hardcoding them.
* `CREATE (p:Person {name: params.personName})-[:WATCHED]->(m:Movie {title: params.movieTitle})`: This creates a `Person` and a `Movie` node using the values from the `params` map.

**5. Creating Relationships Based on Existing Data**

Often, you’ll want to create relationships based on data you’ve already loaded into Neo4j.

```cypher
// Assuming you have Person and Movie nodes already created

// Create relationships based on existing data
MATCH (p:Person), (m:Movie)
WHERE p.age > 25 AND m.year < 1990
CREATE (p)-[:FAN_OF]->(m)
```

*Explanation:*

* `MATCH (p:Person), (m:Movie)`: This matches all existing `Person` and `Movie` nodes in the graph.
* `WHERE p.age > 25 AND m.year < 1990`: This filters the matching nodes based on properties; it only considers people older than 25 and movies released before 1990.
* `CREATE (p)-[:FAN_OF]->(m)`: This creates a `FAN_OF` relationship between the filtered `Person` and `Movie` nodes.

**Important Considerations:**

* **Unique Constraints:** If you want to ensure relationships are unique, consider using unique constraints.
* **Indexes:** For large datasets, indexes on node properties used in `MATCH` clauses can significantly improve query performance.
* **Error Handling:** Cypher queries can fail if nodes don’t exist or if there are constraints violations. Implement error handling in your application to gracefully handle these situations.

Explore the Neo4j documentation to delve deeper into advanced relationship creation techniques.
