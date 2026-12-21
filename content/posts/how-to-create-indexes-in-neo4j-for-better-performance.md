---
title: "How to create indexes in Neo4j for better performance"
date: 2026-01-14T21:12:58-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-indexes-in-Neo4j-for-better-performance-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-indexes-in-Neo4j-for-better-performance-1024x512.jpg"
slug: "how-to-create-indexes-in-neo4j-for-better-performance"
---
Neo4j, a leading graph database, thrives on relationships, but without proper optimization, querying these relationships can become a performance bottleneck.

Indexes in Neo4j are crucial for accelerating query execution by providing a lookup mechanism that avoids full table scans. They essentially create a secondary data structure that maps property values to node or relationship identifiers, allowing the database to quickly locate relevant data.

**Creating Indexes**

Neo4j provides two primary index types: node indexes and relationship indexes. The choice depends on the properties you frequently filter or sort on. Indexes are created using Cypher, Neo4j’s query language.

**Node Indexes**

Node indexes are used to speed up queries that filter or sort based on properties of nodes. Let’s illustrate with an example. Suppose you have a graph representing movies and actors, and you often search for actors by their name.

```cypher
// Create a node index on the 'actor' label for the 'name' property
CREATE INDEX actor_name_index FOR (n:Actor) ON (n.name);
```

This statement creates an index named `actor_name_index` for nodes with the label `Actor`, indexing the `name` property. The index name should be descriptive and follow a consistent naming convention.

Let’s insert some sample data and then query it using and without the index.

```cypher
// Insert some actor nodes
CREATE (a1:Actor {name: 'Tom Hanks', born: 1956});
CREATE (a2:Actor {name: 'Meryl Streep', born: 1949});
CREATE (a3:Actor {name: 'Tom Hanks', born: 1970}); // Duplicate name for demonstration
CREATE (a4:Actor {name: 'Robert De Niro', born: 1943});

// Query without the index (will be slow)
PROFILE MATCH (a:Actor {name: 'Tom Hanks'}) RETURN a;

// Query with the index (will be much faster)
PROFILE MATCH (a:Actor {name: 'Tom Hanks'}) RETURN a;
```

The `PROFILE` command in Cypher allows you to compare the execution plan of a query with and without the index. You’ll notice a significant difference in execution time—especially as your dataset grows. The query plan shows Neo4j utilizing the `actor_name_index`.

**Relationship Indexes**

Relationship indexes are used when you need to filter or sort based on properties of relationships. These are less common than node indexes, but vital in certain scenarios. Consider a graph representing movies and the actors who star in them. The relationship `ACTED_IN` connects actors to movies.

```cypher
// Create a relationship index on the 'acted_in' relationship for the 'role' property
CREATE INDEX acted_in_role_index FOR (n)-[r:ACTED_IN]->() ON (r.role);
```

This creates an index named `acted_in_role_index` for `ACTED_IN` relationships, indexing the `role` property.

Now, let’s insert some data and query:

```cypher
// Create some nodes and relationships
CREATE (m:Movie {title: 'Forrest Gump'});
CREATE (a:Actor {name: 'Tom Hanks'});
CREATE (a)-[:ACTED_IN {role: 'Forrest Gump'}]->(m);
CREATE (a2:Actor {name: 'Robin Wright'});
CREATE (a2)-[:ACTED_IN {role: 'Jenny Curran'}]->(m);

// Query without the index
PROFILE MATCH (a:Actor)-[r:ACTED_IN]->(m:Movie) WHERE r.role = 'Jenny Curran' RETURN a;

// Query with the index
PROFILE MATCH (a:Actor)-[r:ACTED_IN]->(m:Movie) WHERE r.role = 'Jenny Curran' RETURN a;
```

Again, the `PROFILE` command will demonstrate the performance gain from using the relationship index.

**Composite Indexes**

Sometimes, you need to filter or sort based on a combination of properties. This is where composite indexes come in.

```cypher
// Create a composite index on the 'Actor' label for both 'name' and 'born' properties
CREATE INDEX actor_name_born_index FOR (n:Actor) ON (n.name, n.born);
```

This index will be used when queries filter on both `name` and `born` properties, or when sorting by these properties. The order of properties within the composite index matters; Neo4j can only efficiently use the index if the query filters include the leading properties in the index definition.

**Unique Indexes**

To ensure data integrity, Neo4j allows you to create unique indexes. This constraint prevents duplicate values for the indexed properties.

```cypher
// Create a unique index on the 'Actor' label for the 'name' property
CREATE UNIQUE INDEX actor_name_unique_index FOR (n:Actor) ON (n.name);
```

Attempting to insert a node with a duplicate `name` will result in an error.

**Index Maintenance and Considerations**

* **Over-indexing is detrimental:** Each index consumes storage space and adds overhead to write operations. Carefully analyze your query patterns before creating indexes.
* **Index statistics:** Neo4j automatically maintains statistics about index usage. These statistics help the query optimizer choose the best execution plan.
* **Index rebuilding:** In rare cases, index corruption can occur. Neo4j provides commands for rebuilding indexes.
* **Partial Indexes (Neo4j 4.0 and later):** These indexes only index a subset of nodes based on a filter condition, reducing index size and improving performance.

```cypher
//Partial Index. Only index actors born before 1950
CREATE INDEX actor_born_before_1950_index FOR (n:Actor) ON (n.born) WHERE n.born < 1950;
```

By judiciously creating and maintaining indexes, you can significantly enhance the performance of your Neo4j graph database.

Explore the Neo4j documentation for a more exhaustive understanding of indexing options and best practices.
