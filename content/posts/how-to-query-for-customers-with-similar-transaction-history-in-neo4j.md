---
title: "How to Query for Customers with Similar Transaction History in Neo4j"
date: 2026-01-14T20:54:56-05:00
author: "Kay"
categories:
  - banking
  - banking-use-cases-with-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Query-for-Customers-with-Similar-Transaction-History-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Query-for-Customers-with-Similar-Transaction-History-in-Neo4j-1024x512.jpg"
slug: "how-to-query-for-customers-with-similar-transaction-history-in-neo4j"
---
Neo4j graph databases excel at uncovering hidden relationships, but what if you need to find customers who behave similarly, based on their transaction patterns? This post will explore how to query for customers with similar transaction history in Neo4j, leveraging graph algorithms and property graph capabilities.

The core idea revolves around representing customer transactions as a graph and then utilizing algorithms, specifically collaborative filtering or graph similarity measures, to identify customers who share common transaction patterns. By modelling transactions as relationships between customers and products, we can explore the network to find customers who have interacted with similar products or in similar sequences.

**Prerequisites and Setup**

Ensure you have a Neo4j instance running. The latest version is recommended and can be downloaded from the Neo4j website (<https://neo4j.com/download/>). This post assumes familiarity with basic Neo4j concepts like nodes, relationships, properties, and Cypher query language.

**Data Model**

Let’s define a simple data model:

* **Customer Node:** Represents a customer, with properties like `id` and `name`.
* **Product Node:** Represents a product, with properties like `id` and `name`.
* **PURCHASED Relationship:** Connects a Customer node to a Product node, indicating a purchase. This relationship can have properties like `timestamp` to represent the order of purchases.

**Sample Data Creation (Cypher)**

```cypher
// Create some sample customers
CREATE (c1:Customer {id: 'cust1', name: 'Alice'})
CREATE (c2:Customer {id: 'cust2', name: 'Bob'})
CREATE (c3:Customer {id: 'cust3', name: 'Charlie'})
CREATE (c4:Customer {id: 'cust4', name: 'David'})
CREATE (c5:Customer {id: 'cust5', name: 'Eve'})

// Create some sample products
CREATE (p1:Product {id: 'prod1', name: 'Laptop'})
CREATE (p2:Product {id: 'prod2', name: 'Mouse'})
CREATE (p3:Product {id: 'prod3', name: 'Keyboard'})
CREATE (p4:Product {id: 'prod4', name: 'Monitor'})
CREATE (p5:Product {id: 'prod5', name: 'Webcam'})

// Simulate purchases with timestamps (important for sequence analysis)
CREATE (c1)-[:PURCHASED {timestamp: 1678886400}]->(p1) // Alice buys Laptop
CREATE (c1)-[:PURCHASED {timestamp: 1678890000}]->(p2) // Alice buys Mouse
CREATE (c1)-[:PURCHASED {timestamp: 1678893600}]->(p3) // Alice buys Keyboard

CREATE (c2)-[:PURCHASED {timestamp: 1678900000}]->(p1) // Bob buys Laptop
CREATE (c2)-[:PURCHASED {timestamp: 1678903600}]->(p4) // Bob buys Monitor
CREATE (c2)-[:PURCHASED {timestamp: 1678907200}]->(p2) // Bob buys Mouse

CREATE (c3)-[:PURCHASED {timestamp: 1678914400}]->(p2) // Charlie buys Mouse
CREATE (c3)-[:PURCHASED {timestamp: 1678918000}]->(p3) // Charlie buys Keyboard
CREATE (c3)-[:PURCHASED {timestamp: 1678921600}]->(p5) // Charlie buys Webcam

CREATE (c4)-[:PURCHASED {timestamp: 1678928800}]->(p1) // David buys Laptop
CREATE (c4)-[:PURCHASED {timestamp: 1678932400}]->(p5) // David buys Webcam
CREATE (c4)-[:PURCHASED {timestamp: 1678936000}]->(p3) // David buys Keyboard

CREATE (c5)-[:PURCHASED {timestamp: 1678943200}]->(p4) // Eve buys Monitor
CREATE (c5)-[:PURCHASED {timestamp: 1678946800}]->(p2) // Eve buys Mouse
```

**Querying for Similar Customers – Collaborative Filtering Approach**

This approach focuses on identifying customers who have purchased similar products. It can be implemented using Cypher and leveraging pattern matching.

```cypher
// Find customers who have purchased at least two of the same products as Alice
MATCH (cust:Customer {name: 'Alice'})-[:PURCHASED]->(prod1:Product)
WITH cust, prod1
MATCH (cust)-[:PURCHASED]->(prod2:Product)
WHERE prod1 <> prod2
WITH cust, prod1, prod2
MATCH (othercust:Customer)-[:PURCHASED]->(prod1)
MATCH (othercust)-[:PURCHASED]->(prod2)
WHERE othercust <> cust
RETURN othercust.name AS SimilarCustomer, count(*) AS SharedProducts
ORDER BY SharedProducts DESC
LIMIT 3
```

This query works by first identifying products purchased by Alice. Then, it searches for other customers who have purchased *both* of those products, indicating similarity. The `ORDER BY` and `LIMIT` clauses control the number of similar customers returned.

**Querying for Similar Customers – Sequence Similarity Approach**

If purchase order is important, we can analyze the sequence of products bought. A basic approach involves checking for overlapping sequences:

```cypher
//Find customers with similar purchase sequences to Alice
MATCH (alice:Customer {name: 'Alice'})-[:PURCHASED*..3]->(prod) // Get up to 3 purchases
WITH alice, collect(prod.id) AS alicePurchases
MATCH (other:Customer)
MATCH (other)-[:PURCHASED*..3]->(prod)
WITH other, collect(prod.id) AS otherPurchases
RETURN other.name AS SimilarCustomer,
       similar(alicePurchases, otherPurchases) AS SimilarityScore
ORDER BY SimilarityScore DESC
LIMIT 3
```

Here, `[:PURCHASED*..3]` gets up to 3 purchases made by each customer. The `similar()` function (available in Neo4j 4.x and later) computes a similarity score between the lists of product IDs, considering the order of purchases. The `LIMIT` clause restricts the results to the top 3 most similar customers. This method is sensitive to the depth parameter.

**Calculating a Combined Similarity Score**

For a more robust approach, combine collaborative filtering and sequence similarity:

```cypher
// Placeholder for combined score calculation. This is a conceptual example.
// In practice, you'd need to normalize the individual scores and weigh them appropriately.
// Also, the shared products score requires the collaborative filtering query from above.

// This is illustrative and will need adapting based on the specific logic
// and available functions in your Neo4j version.
```

**Considerations**

* **Scalability:** For very large datasets, consider using Neo4j’s graph algorithms library (e.g., the Path Expansion algorithm) for more efficient similarity calculations.
* **Normalization:** Normalize properties like purchase timestamps to handle variations in purchase frequency.
* **Weighted Relationships:** Assign weights to relationships based on factors like recency or purchase value.
* **Thresholds:** Establish thresholds for similarity scores to filter out less relevant results.
* **Data Volume**: Query performance heavily relies on appropriate indexing. Ensure indexes are created on properties used in the `MATCH` clauses (e.g., `Customer.name`, `Product.id`).

Explore Neo4j’s graph algorithms library to refine your customer similarity analysis.
