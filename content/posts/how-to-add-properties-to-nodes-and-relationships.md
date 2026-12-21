---
title: "How to Add Properties to Nodes and Relationships"
date: 2026-01-14T21:14:23-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Add-Properties-to-Nodes-and-Relationships-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Add-Properties-to-Nodes-and-Relationships-1024x512.jpg"
slug: "how-to-add-properties-to-nodes-and-relationships"
---
Imagine extending your graph database’s capabilities by imbuing its nodes and relationships with custom data—let’s explore how to do exactly that.

Adding properties to nodes and relationships is a fundamental aspect of graph database modeling, allowing you to represent richer, more nuanced information within your graph structure. Properties are key-value pairs that provide additional context and data associated with a node or a relationship, expanding their descriptive power beyond just their labels.

**Neo4j Setup**

This guide assumes you are using Neo4j. If you haven’t already, download and install Neo4j from the official website (<https://neo4j.com/download/>). Neo4j typically comes with a pre-populated graph database for testing purposes. You can access the Neo4j browser at `http://localhost:7474/browser/`.

**Adding Properties to Nodes**

Let’s begin by demonstrating how to add properties to nodes. We’ll create a `Person` node and add properties like `name`, `age`, and `city`.

```cypher
// Create a Person node with properties
CREATE (p:Person {name: 'Alice', age: 30, city: 'New York'})

// Set properties on an existing node
MATCH (p:Person {name: 'Alice'})
SET p.occupation = 'Software Engineer'

// Merge properties; adds if non-existent, updates if it does exist
MERGE (p:Person {name: 'Bob'})
ON CREATE SET p.name = 'Bob', p.age = 25, p.city = 'London'
ON MATCH SET p.occupation = 'Data Scientist'

// Add multiple properties at once
MATCH (p:Person {name: 'Charlie'})
SET p.email = 'charlie@example.com', p.phone = '555-1234'

// Using parameters for dynamic property values
WITH 'David' AS newName, 40 AS newAge, 'Paris' AS newCity
CREATE (d:Person {name: newName, age: newAge, city: newCity})
```

The `CREATE` statement creates a new node labeled `Person` and immediately assigns properties to it. The `SET` statement modifies existing properties or adds new ones to a node that already exists. `MERGE` is valuable to ensure that a node either is created or is updated.

**Adding Properties to Relationships**

Now, let’s see how to add properties to relationships. We’ll create a `KNOWS` relationship between two `Person` nodes, adding a property `since` to indicate when they met.

```cypher
// Create a relationship with a property
MATCH (a:Person {name: 'Alice'}), (b:Person {name: 'Bob'})
CREATE (a)-[k:KNOWS {since: 2020}]->(b)

// Set properties on an existing relationship
MATCH (a:Person {name: 'Alice'})-[k:KNOWS]->(b:Person {name: 'Bob'})
SET k.frequency = 'weekly'

// Merge properties on relationship
MERGE (a:Person {name: 'Alice'})-[k:KNOWS]->(b:Person {name: 'Charlie'})
ON CREATE SET k.since = 2022, k.interactionType = 'online'
ON MATCH SET k.frequency = 'monthly'

// Add multiple properties at once
MATCH (a:Person {name: 'Eve'})-[k:KNOWS]->(b:Person {name: 'Frank'})
SET k.distance = 10, k.transport = 'car'

// Using parameters to set relationship properties
WITH 'Grace' AS person1Name, 'Heidi' AS person2Name, 2018 AS firstMet
MATCH (g:Person {name: person1Name}), (h:Person {name: person2Name})
CREATE (g)-[r:KNOWS {since: firstMet}]->(h)
```

The `CREATE` statement, similar to nodes, establishes a relationship and allows property assignment during creation. `SET` and `MERGE` behave in the same way as they do with nodes.

**Using Indexes for Efficient Property Lookups**

To speed up queries based on node or relationship properties, create indexes.

```cypher
// Create an index on the Person node for the 'age' property
CREATE INDEX person_age FOR (p:Person) ON (p.age)

// Create an index on the KNOWS relationship for the 'since' property
CREATE INDEX knows_since FOR (k:KNOWS) ON (k.since)
```

Indexes enable significantly faster searches when filtering based on property values.

**Retrieving Nodes and Relationships with Properties**

```cypher
// Retrieve the Person node named 'Alice' and access her properties
MATCH (p:Person {name: 'Alice'})
RETURN p.name, p.age, p.city

// Retrieve the KNOWS relationship between Alice and Bob, and access its property
MATCH (a:Person {name: 'Alice'})-[k:KNOWS]->(b:Person {name: 'Bob'})
RETURN k.since, k.frequency

// Retrieve nodes with a specific age
MATCH (p:Person)
WHERE p.age > 28
RETURN p
```

These queries demonstrate how to retrieve nodes and relationships and access their associated properties. The `RETURN` clause specifies which properties to display in the result set.

**Important Considerations**

* **Data Types:** Neo4j supports various data types for properties, including strings, integers, booleans, dates, and more.
* **Null Values:** Properties can have null values, representing the absence of data.
* **Property Uniqueness:** While property values themselves don’t need to be unique, consider creating unique indexes on properties that should have unique values.

Now that you’ve mastered the basics of adding properties, explore the advanced querying and modeling capabilities of your graph database.
