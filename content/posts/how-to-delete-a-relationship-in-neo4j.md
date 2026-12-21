---
title: "How to delete a relationship in Neo4j"
date: 2026-01-14T21:13:06-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-delete-a-relationship-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-delete-a-relationship-in-Neo4j-1024x512.jpg"
slug: "how-to-delete-a-relationship-in-neo4j"
---
Neo4j graph databases store data as nodes and relationships, and occasionally, you’ll need to remove those connections. Understanding how to delete relationships effectively is crucial for maintaining data integrity and optimizing your graph.

Relationships in Neo4j represent connections between nodes and are fundamental to how data is linked and traversed within the graph. Deleting a relationship involves identifying the specific connection you want to remove and executing a Cypher query that targets that relationship for deletion, ensuring the graph structure accurately reflects your data.

No installation is required; Neo4j’s Cypher query language is built into the database. You’ll interact with Neo4j using either the Neo4j Browser, a desktop application, or a connected client library.

Here’s a detailed explanation, accompanied by Cypher code examples, demonstrating how to delete relationships in Neo4j.

**1. Identifying Relationships for Deletion**

Before deleting any relationship, you must precisely identify it. Relationships are defined by:

* **The two nodes it connects:** Each relationship has a start node and an end node.
* **The relationship type:** This specifies the nature of the connection (e.g., `KNOWS`, `WORKS_AT`, `LOCATED_IN`).
* **Properties (optional):** Relationships can have their own properties, which can be used to further identify the specific relationship.

**2. Basic Relationship Deletion**

The most straightforward way to delete a relationship is to specify the start node, relationship type, and end node.

```cypher
MATCH (startNode:Person {name: 'Alice'})-[rel:KNOWS]->(endNode:Person {name: 'Bob'})
DELETE rel
```

This query matches a relationship of type `KNOWS` between a person named ‘Alice’ and a person named ‘Bob’, and then deletes that `rel` relationship. If multiple relationships match the criteria, all will be deleted.

**3. Deleting Relationships with Properties**

If the relationship has properties, you must include them in the `MATCH` clause to specifically target the desired relationship.

```cypher
MATCH (startNode:Person {name: 'Alice'})-[rel:KNOWS {since: 2020}]->(endNode:Person {name: 'Bob'})
DELETE rel
```

This example deletes only the `KNOWS` relationship between Alice and Bob that has a `since` property equal to `2020`. This is more specific than the previous example.

**4. Deleting Relationships Based on Node IDs**

Sometimes you may not know the node properties, but you have the internal IDs. Using node IDs is efficient and precise.

```cypher
MATCH (startNode)--(rel:KNOWS)->(endNode)
WHERE id(startNode) = 123 AND id(endNode) = 456
DELETE rel
```

Here, `id(startNode)` and `id(endNode)` refer to the internal node IDs. This is useful when node properties might change, but the IDs remain constant.

**5. Deleting Relationships with Cascading Deletion (Careful!)**

Neo4j offers cascading deletion, where deleting a node also removes all relationships connected to it. This can be powerful, but it should be used cautiously to avoid unintended consequences.

```cypher
MATCH (n:Person {name: 'Bob'})
DETACH DELETE n
```

This query deletes the person named ‘Bob’ *and* all relationships associated with that node. The `DETACH` keyword is essential here; without it, relationships connected to the node would remain, pointing to a non-existent node.

**Important Note:** Cascading deletion is permanent. It’s vital to fully understand the impact before executing such a query, as it can be difficult or impossible to recover deleted data and relationships.

**6. Using Relationship IDs (Rarely Necessary)**

Each relationship has a unique internal ID. You can delete a relationship directly by its ID, although this is less common and generally discouraged unless you have a specific reason to use it (like recovering from a corrupted database state).

```cypher
MATCH (startNode)--(rel:KNOWS)->(endNode)
WHERE rel.internalId = 789
DELETE rel
```

`rel.internalId` is a rare way to identify a specific relationship. Finding this `internalId` usually requires other processes or queries.

**7. Deleting Multiple Relationships at Once**

You can delete multiple relationships that match a certain pattern.

```cypher
MATCH (a:Artist)-[r:CREATED]->(b:Album)
WHERE a.name = 'The Beatles'
DELETE r
```

This statement removes all `CREATED` relationships from artists named ‘The Beatles’ to any album.

**8. Considerations and Best Practices**

* **Transactions:** Wrap your deletion queries within transactions (using `BEGIN TRANSACTION` and `COMMIT TRANSACTION`) to ensure atomicity. If an error occurs during the process, the entire transaction can be rolled back, preventing partial data loss.
* **Backup:** Always back up your Neo4j database before performing large-scale deletions.
* **Testing:** Test your deletion queries on a development or staging environment before executing them on your production database.
* **Indexing:** Ensure you have appropriate indexes on the properties used in your `MATCH` clauses to optimize query performance.
* **Relationship Direction:** Pay close attention to the direction of the relationship when specifying the `MATCH` clause. `-[rel]->` is different from `<-[rel]-`.
* **Impact Analysis:** Before deleting relationships, analyze the potential impact on other queries and applications that rely on the data.

By understanding these techniques and carefully considering the potential consequences, you can effectively and safely manage your Neo4j graph data.

Explore the Neo4j documentation for further details and advanced techniques.
