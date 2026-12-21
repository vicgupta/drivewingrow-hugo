---
title: "How to Build a Simple Product Recommendation Engine with Neo4j"
date: 2026-01-14T20:54:54-05:00
author: "Kay"
categories:
  - banking
  - banking-use-cases-with-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Simple-Product-Recommendation-Engine-with-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Simple-Product-Recommendation-Engine-with-Neo4j-1024x512.jpg"
slug: "how-to-build-a-simple-product-recommendation-engine-with-neo4j"
---
Table of Contents

[Toggle](#)

* [How to Build a Simple Product Recommendation Engine with Neo4j](#How_to_Build_a_Simple_Product_Recommendation_Engine_with_Neo4j)
  + [Setting up Neo4j](#Setting_up_Neo4j)
  + [Data Modeling](#Data_Modeling)
  + [Code Implementation](#Code_Implementation)
  + [Further Enhancements](#Further_Enhancements)

## How to Build a Simple Product Recommendation Engine with Neo4j

Ever wondered how e-commerce giants like Amazon seem to know exactly what you want to buy before you even realize it? This post will guide you through building a basic product recommendation engine using Neo4j, a graph database that excels at relationship-driven data.

Product recommendation engines are systems designed to predict user preferences and suggest items they might be interested in. These systems analyze user behavior, product attributes, and relationships between items to provide personalized recommendations, enhancing user experience and driving sales.

### Setting up Neo4j

Before we dive into the code, you’ll need a Neo4j environment. You can download and install Neo4j Desktop from the official website (<https://neo4j.com/download/>). Alternatively, you can use a cloud-based Neo4j Aura instance for a simpler setup. Once Neo4j is running, you can access the Neo4j browser at `http://localhost:7474/`.

### Data Modeling

The foundation of any graph database is its data model. For our simple product recommendation engine, we’ll model two primary nodes: `Product` and `User`. The relationship between them will be `PURCHASED`. We’ll also add a `Rating` relationship to capture user feedback on products.

### Code Implementation

Let’s start by creating the initial nodes and relationships within Neo4j using Cypher, Neo4j’s query language.

**1. Creating Products:**

```cypher
CREATE (p1:Product {name: "Laptop", price: 1200})
CREATE (p2:Product {name: "Mouse", price: 25})
CREATE (p3:Product {name: "Keyboard", price: 75})
CREATE (p4:Product {name: "Monitor", price: 300})
CREATE (p5:Product {name: "Webcam", price: 50})
```

This code snippet creates five product nodes with their respective names and prices.

**2. Creating Users and Purchases:**

```cypher
CREATE (u1:User {name: "Alice"})
CREATE (u2:User {name: "Bob"})
CREATE (u3:User {name: "Charlie"})

CREATE (u1)-[:PURCHASED]->(p1)
CREATE (u1)-[:PURCHASED]->(p2)
CREATE (u2)-[:PURCHASED]->(p1)
CREATE (u2)-[:PURCHASED]->(p3)
CREATE (u3)-[:PURCHASED]->(p4)
CREATE (u3)-[:PURCHASED]->(p5)
```

Here, we create three user nodes and establish `PURCHASED` relationships between users and the products they’ve purchased.

**3. Adding Ratings (Optional):**

Ratings provide an extra layer of information for more refined recommendations.

```cypher
CREATE (u1)-[:RATED {rating: 5}]->(p1)
CREATE (u1)-[:RATED {rating: 4}]->(p2)
CREATE (u2)-[:RATED {rating: 3}]->(p1)
CREATE (u3)-[:RATED {rating: 5}]->(p4)
```

This code adds rating relationships, indicating how users felt about the products they purchased.

**4. A Simple Recommendation Query:**

This query finds products purchased by users who have also purchased a specific product. This is a basic collaborative filtering approach.

```cypher
MATCH (u:User)-[:PURCHASED]->(purchased_product:Product)
MATCH (other_user:User)-[:PURCHASED]->(recommended_product:Product)
WHERE other_user <> u AND NOT (u)-[:PURCHASED]->(recommended_product)
RETURN recommended_product.name AS RecommendedProduct, COUNT(*) AS Similarity
ORDER BY Similarity DESC
LIMIT 5
```

Let’s break this down:

* `MATCH (u:User)-[:PURCHASED]->(purchased_product:Product)`: Finds all users (`u`) and the product they purchased (`purchased_product`).
* `MATCH (other_user:User)-[:PURCHASED]->(recommended_product:Product)`: Finds another user (`other_user`) and the product they purchased (`recommended_product`).
* `WHERE other_user <> u AND NOT (u)-[:PURCHASED]->(recommended_product)`: Ensures we’re comparing different users and that the initial user hasn’t already purchased the recommended product.
* `RETURN recommended_product.name AS RecommendedProduct, COUNT(*) AS Similarity`: Returns the name of the recommended product and the number of users who have purchased both the initial product and the recommended product (a measure of similarity).
* `ORDER BY Similarity DESC LIMIT 5`: Orders the results by similarity in descending order and returns the top 5 recommendations.

To execute this query, replace `p1` in the query with the actual product ID or name. For example, to find products similar to "Laptop," you would substitute `(purchased_product:Product {name: "Laptop"})` in the query.

**5. Incorporating Ratings into the Recommendation:**

We can refine our query to factor in ratings when calculating similarity. This gives more weight to products that similar users rated highly.

```cypher
MATCH (u:User)-[:PURCHASED]->(purchased_product:Product)
MATCH (other_user:User)-[:PURCHASED]->(recommended_product:Product)
WHERE other_user <> u AND NOT (u)-[:PURCHASED]->(recommended_product)
OPTIONAL MATCH (u)-[:RATED]->(rated_product:Product)
OPTIONAL MATCH (other_user)-[:RATED]->(rated_product)
RETURN recommended_product.name AS RecommendedProduct,
       CASE
           WHEN other_user-[:RATED]->(rated_product) THEN 1
           ELSE 0
       END AS Similarity
ORDER BY Similarity DESC
LIMIT 5
```

In this enhanced query, if both users have rated a product, the similarity score increases. This prioritizes recommendations based on shared preferences and ratings.

### Further Enhancements

This is a rudimentary example, and a production-ready recommendation engine would incorporate more sophisticated techniques:

* **Content-Based Filtering:** Analyze product attributes (e.g., category, brand, features) to recommend similar items.
* **Matrix Factorization:** Decompose the user-product interaction matrix to uncover latent factors influencing preferences.
* **Graph Algorithms:** Utilize Neo4j’s graph algorithms (e.g., PageRank, community detection) to identify influential users and clusters of related products.
* **Cold Start Problem:** Implement strategies to handle new users or products with limited interaction data.
* **Scalability:** Optimize queries and data structures for handling large datasets.

Start experimenting with the Neo4j browser to explore these ideas and build your own customized recommendation engine.
