---
title: "How to update node properties in Neo4j"
date: 2026-01-14T21:13:06-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-update-node-properties-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-update-node-properties-in-Neo4j-1024x512.jpg"
slug: "how-to-update-node-properties-in-neo4j"
---
Neo4j, a leading graph database, allows you to modify existing node properties with ease, a fundamental operation for maintaining data accuracy and reflecting evolving information. Updating node properties is a core task in any Neo4j application, enabling you to represent changes in your data model and keep your graph synchronized with real-world events.

Node properties in Neo4j store information associated with a node, and these properties can be modified after the node has been created. This flexibility is essential because data is rarely static; it changes over time, and the ability to update node properties ensures your graph database remains a living representation of your data.

There are no specific installation steps required to update node properties as it is a standard function within Neo4j. You will require a Neo4j database instance running and access via the Neo4j Browser or a connected application.

Here’s a breakdown of how to update node properties, along with detailed code examples:

Table of Contents

[Toggle](#)

* [1. Finding the Node to Update](#1_Finding_the_Node_to_Update)
* [2. Using SET to Update Properties](#2_Using_SET_to_Update_Properties)
* [3. Using MERGE to Set Properties Conditionally](#3_Using_MERGE_to_Set_Properties_Conditionally)
* [4. Updating Properties of Multiple Nodes](#4_Updating_Properties_of_Multiple_Nodes)
* [5. Using Parameterized Queries](#5_Using_Parameterized_Queries)
* [6. Using Transactions for Atomic Updates](#6_Using_Transactions_for_Atomic_Updates)

### 1. Finding the Node to Update

Before updating a property, you need to identify the node you want to modify. This typically involves a `MATCH` clause in your Cypher query.

```cypher
// Find a node with the name "London"
MATCH (n:City {name: "London"})
RETURN n;
```

This query finds all nodes labeled as `City` that have a `name` property equal to "London". The `RETURN n` clause makes the node available for further operations. If no such node exists, the query returns an empty result set.

### 2. Using `SET` to Update Properties

The `SET` clause is the primary mechanism for updating node properties in Neo4j. It allows you to assign new values to existing properties or create new properties if they don’t already exist.

**Example 1: Updating an Existing Property**

Let’s say you want to update the `population` property of the "London" city node.

```cypher
MATCH (n:City {name: "London"})
SET n.population = 8982000
RETURN n;
```

This query finds the "London" city node and sets its `population` property to 8,982,000. The `RETURN n` is optional, but it allows you to see the updated node in the Neo4j Browser.

**Example 2: Creating a New Property**

If a node doesn’t have a property, you can create one using the `SET` clause:

```cypher
MATCH (n:City {name: "London"})
SET n.country = "United Kingdom"
RETURN n;
```

This query adds a `country` property to the "London" city node and sets its value to "United Kingdom." If the `country` property already existed, its previous value would be overwritten.

**Example 3: Updating Multiple Properties**

You can update multiple properties in a single query by separating them with commas within the `SET` clause.

```cypher
MATCH (n:City {name: "London"})
SET n.population = 8982000, n.country = "United Kingdom", n.currency = "GBP"
RETURN n;
```

This query updates the `population`, `country`, and `currency` properties of the "London" city node.

**Example 4: Using Expressions in `SET`**

The `SET` clause allows you to use expressions to dynamically calculate property values. For example, you might want to calculate a derived property based on an existing one.

```cypher
MATCH (n:Person {name: "Alice"})
SET n.age = n.birthYear + 2024 - n.birthYear
RETURN n;
```

This example sets the `age` property for a person named Alice by adding 2024 to their birth year.

### 3. Using `MERGE` to Set Properties Conditionally

The `MERGE` clause is useful when you want to set a property only if it doesn’t already exist. This prevents accidental overwriting of existing data.

```cypher
MATCH (n:City {name: "Paris"})
MERGE (n)
SET n.country = "France"
RETURN n;
```

This query will only set the `country` property of the "Paris" city node to "France" if the property does *not* already exist. If the `country` property already exists, the query does nothing to that property.

### 4. Updating Properties of Multiple Nodes

You can update properties of multiple nodes at once by using the `WHERE` clause to filter the nodes you want to modify.

```cypher
MATCH (c:City)
WHERE c.population < 1000000
SET c.status = "Small City"
RETURN c;
```

This query finds all nodes labeled as `City` with a `population` less than 1,000,000 and sets their `status` property to "Small City."

### 5. Using Parameterized Queries

Parameterized queries are crucial for preventing Cypher injection attacks and improving query performance. They allow you to pass values to the query as parameters, rather than embedding them directly in the Cypher string.

```cypher
// Neo4j Browser Example
MATCH (n:City {name: $cityName})
SET n.population = $newPopulation
RETURN n;

// Parameters:
// {cityName: "London", newPopulation: 9000000}
```

In this example, `$cityName` and `$newPopulation` are parameters. When you execute the query, you provide values for these parameters. The Neo4j driver handles substituting the values into the query string safely. This separation of data and code is a vital security practice.

### 6. Using Transactions for Atomic Updates

For complex updates involving multiple property modifications, it’s best practice to wrap them in a transaction to ensure atomicity. A transaction guarantees that either all changes are applied, or none are. This maintains data consistency. The way transactions are handled depends on the driver you’re using, but it generally involves starting a transaction, executing multiple Cypher statements within the transaction, and then either committing (saving) or rolling back (discarding) the changes.

By mastering these techniques, you can effectively manage and update node properties in your Neo4j graph database.

Explore the Neo4j documentation for more advanced use cases and syntax variations.
