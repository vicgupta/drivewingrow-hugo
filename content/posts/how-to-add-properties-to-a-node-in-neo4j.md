---
title: "How to add properties to a node in Neo4j"
date: 2026-01-14T21:13:09-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-add-properties-to-a-node-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-add-properties-to-a-node-in-Neo4j-1024x512.jpg"
slug: "how-to-add-properties-to-a-node-in-neo4j"
---
Neo4j’s flexibility extends to how you represent data, and understanding how to augment nodes with specific characteristics is crucial for effective graph database design.

Adding properties to nodes in Neo4j allows you to store attributes directly with the node, enabling richer representations of your data and more powerful queries. This process is fundamental to building meaningful relationships and extracting valuable insights from your graph.

No installation is required as Neo4j includes this functionality by default. Ensure you have a Neo4j instance running, either locally or in a cloud environment. You can access it through the Neo4j Browser or by connecting with a driver from your preferred programming language.

Table of Contents

[Toggle](#)

* [Adding Properties Using Cypher](#Adding_Properties_Using_Cypher)
* [Important Considerations](#Important_Considerations)

### Adding Properties Using Cypher

Cypher, Neo4j’s query language, provides straightforward syntax for adding properties to nodes. The basic syntax is `MERGE (node:Label {propertyName: propertyValue}) ON MATCH (node) SET node.newPropertyName = newPropertyValue`. Let’s explore different scenarios with illustrative code examples.

**1. Creating a Node with Properties:**

When a node with specified properties does not exist, the `CREATE` clause will generate a new node.

```cypher
CREATE (p:Person {name: "Alice", age: 30, city: "London"})
RETURN p
```

This query creates a node labeled `Person` with the properties `name`, `age`, and `city`. The `RETURN p` clause displays the newly created node in the Neo4j Browser.

**2. Adding Properties to an Existing Node:**

If a node with the specified label and properties already exists, the `MERGE` clause avoids creating a duplicate and focuses on adding the new properties. If a node with identical properties exists, it will simply return the original.

```cypher
MERGE (p:Person {name: "Alice"})
ON MATCH (p)
SET p.occupation = "Software Engineer", p.country = "UK"
RETURN p
```

This query first attempts to merge a `Person` node with the name "Alice". If such a node doesn’t exist, it’s created. The `ON MATCH (p)` clause ensures we’re operating on the existing node. The `SET` clause then adds the `occupation` and `country` properties to that node.

**3. Using `CREATE` to Add Properties, Avoiding Duplicates:**

The `CREATE` clause with a `MERGE` condition combines creation and property addition.

```cypher
CREATE (p:Person {name: "Bob"})
MERGE (p)
ON MATCH (p)
SET p.age = 25, p.interests = ["reading", "hiking"]
RETURN p
```

This example first attempts to create a `Person` node named "Bob". Then, if the node exists, it sets the `age` and adds an `interests` property as an array.

**4. Adding Properties with Different Data Types:**

Neo4j supports various data types for properties, including strings, integers, booleans, dates, and lists.

```cypher
MERGE (p:Product {product_id: "P123"})
ON MATCH (p)
SET p.price = 99.99, p.in_stock = true, p.tags = ["electronics", "gadget"]
RETURN p
```

This query demonstrates setting a floating-point `price`, a boolean `in_stock`, and a list of `tags`.

**5. Using Parameterized Queries:**

Using parameters improves query security and readability.

```cypher
WITH "Charlie" AS name, 40 AS age
MERGE (p:Person {name: name})
ON MATCH (p)
SET p.age = age, p.title = "Manager"
RETURN p
```

This query uses variables to define the `name` and `age`, making the query more reusable and preventing Cypher injection vulnerabilities.

**6. Updating Multiple Properties Simultaneously:**

The `SET` clause allows updating multiple properties in a single query.

```cypher
MERGE (p:Movie {title: "The Matrix"})
ON MATCH (p)
SET p.release_year = 1999, p.rating = 8.7, p.genre = "Sci-Fi"
RETURN p
```

This example updates the `release_year`, `rating`, and `genre` properties of the `Movie` node.

**7. Adding Properties Based on Existing Data:**

You can use existing node properties to calculate and set new properties.

```cypher
MATCH (p:Person)
WHERE p.age >= 18
SET p.adult = true
RETURN p
```

This query sets the `adult` property to `true` for all `Person` nodes where the `age` is 18 or greater.

**8. Using Relationships to Add Properties:**

Properties can also be added through relationships using `CREATE` or `MERGE`.

```cypher
CREATE (a:Person {name: "Alice"})-[:LIKES]->(b:Movie {title: "Inception"})
SET a.last_viewed = date("2024-01-26")
RETURN a, b
```

This example creates a `LIKES` relationship between "Alice" and "Inception" and then sets a `last_viewed` property on the "Alice" node.

### Important Considerations

* **Uniqueness Constraints:** Consider using uniqueness constraints to ensure that certain properties have unique values across your graph. This can prevent data duplication and maintain data integrity.
* **Data Modeling:** Careful data modeling is crucial. Consider what properties are essential for each node type and how they will be used in your queries.
* **Performance:** Adding properties frequently can impact performance, especially on large graphs. Optimize your queries and consider batching updates when possible.
* **Null Values:** Neo4j handles null values gracefully. If a property is not explicitly set, it will be absent from the node, not set to `null`.

Explore the Neo4j documentation for more advanced techniques and data type details to further enhance your graph database capabilities.
