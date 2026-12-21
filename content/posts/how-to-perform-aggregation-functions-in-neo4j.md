---
title: "How to perform aggregation functions in Neo4j"
date: 2026-01-14T21:12:59-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-aggregation-functions-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-aggregation-functions-in-Neo4j-1024x512.jpg"
slug: "how-to-perform-aggregation-functions-in-neo4j"
---
Neo4j, a leading graph database, excels at managing relationships, but efficiently extracting insights from connected data often requires aggregation – calculating results based on groups of nodes or edges. This post will explore how to perform aggregation functions in Neo4j, harnessing the power of Cypher to derive meaningful information from your graph data.

Aggregation functions allow you to summarize data within your graph, providing valuable insights beyond simple traversal. By grouping nodes or edges based on specific properties and then applying aggregation functions like `sum`, `avg`, `min`, `max`, or `count`, you can derive statistics and patterns that would be difficult to uncover otherwise.

No installation is required as these functions are built into Neo4j’s Cypher query language, assuming you have a working Neo4j instance and a basic understanding of graph databases.

Let’s assume we have a graph representing a simple e-commerce scenario. We have `Product` nodes with properties like `name`, `price`, and `category`, and `Review` nodes with properties `rating` and `product`. A `Review` node has a relationship to a `Product` node. We’ll use this graph to demonstrate aggregation.

First, let’s create the graph with some sample data:

```cypher
CREATE (p1:Product {name: 'Laptop', price: 1200, category: 'Electronics'})
CREATE (p2:Product {name: 'Book', price: 20, category: 'Books'})
CREATE (p3:Product {name: 'Smartphone', price: 800, category: 'Electronics'})
CREATE (p4:Product {name: 'T-Shirt', price: 30, category: 'Clothing'})

CREATE (r1:Review {rating: 5})
CREATE (r2:Review {rating: 4})
CREATE (r3:Review {rating: 3})
CREATE (r4:Review {rating: 5})
CREATE (r5:Review {rating: 2})

CREATE (r1)-[:REVIEWS]->(p1)
CREATE (r2)-[:REVIEWS]->(p1)
CREATE (r3)-[:REVIEWS]->(p2)
CREATE (r4)-[:REVIEWS]->(p3)
CREATE (r5)-[:REVIEWS]->(p3)
```

**1. Aggregating Ratings for a Single Product:**

To calculate the average rating for a specific product (e.g., the ‘Laptop’), we use `AVG()` within a `MATCH` and `WHERE` clause, and then combine it with the product’s properties.

```cypher
MATCH (p:Product {name: 'Laptop'})
MATCH (r:Review)-[:REVIEWS]->(p)
RETURN p.name AS ProductName, AVG(r.rating) AS AverageRating
```

This query first finds the `Product` node with the name ‘Laptop’. Then, it finds all `Review` nodes related to that product via the `REVIEWS` relationship. Finally, it calculates the average rating from these `Review` nodes and returns the product name and the average rating.

**2. Aggregating Ratings by Product Category:**

This example demonstrates how to calculate the average rating for each product category. We use the `GROUP BY` clause to group reviews by product category and then apply the `AVG()` function.

```cypher
MATCH (p:Product)-[:REVIEWS]->(r:Review)
WITH p.category, AVG(r.rating) AS AverageRating
RETURN p.category AS ProductCategory, AverageRating
ORDER BY AverageRating DESC
```

This query matches all `Product` nodes connected to `Review` nodes. It then groups these matches by the `category` property of the `Product` node and calculates the average rating for each category. The `ORDER BY` clause sorts the results in descending order of average rating.

**3. Counting Products in Each Category:**

To determine the number of products within each category, we use the `COUNT()` function in conjunction with `GROUP BY`.

```cypher
MATCH (p:Product)
WITH p.category
RETURN p.category AS ProductCategory, COUNT(p) AS ProductCount
ORDER BY ProductCount DESC
```

This query matches all `Product` nodes and groups them by category. The `COUNT(p)` function then counts the number of products in each category, returning the category and the corresponding product count.

**4. Finding the Most Expensive Product in Each Category:**

This example showcases how to find the product with the maximum price within each category. We combine `MAX()` with `ORDER BY` and `LIMIT`.

```cypher
MATCH (p:Product)
WITH p.category, MAX(p.price) AS MaxPrice
MATCH (p2:Product)
WHERE p2.category = p.category AND p2.price = p.MaxPrice
RETURN p2.category AS ProductCategory, p2.name AS ProductName, p2.price AS MaxPrice
ORDER BY MaxPrice DESC
```

This query first determines the maximum price for each category. Then, it finds the product with that maximum price within each category, returning the category, product name, and maximum price.

**5. Using `SUM()` to Calculate Total Sales:**

Let’s say we have a `Sale` node linked to `Product` nodes, representing the number of sales of each product. We want to calculate the total sales for each product.

```cypher
CREATE (s1:Sale {product: 'Laptop', quantity: 5})
CREATE (s2:Sale {product: 'Book', quantity: 20})
CREATE (s3:Sale {product: 'Smartphone', quantity: 10})

MATCH (p:Product)-[:HAS_SALE]->(s:Sale)
RETURN p.name AS ProductName, SUM(s.quantity) AS TotalSales
```

This code creates `Sale` nodes and then matches `Product` nodes to `Sale` nodes, calculating the sum of the `quantity` for each product.

**6. Using `MIN()` and `MAX()` with Properties:**

To find the minimum and maximum rating across all reviews:

```cypher
MATCH (r:Review)
RETURN MIN(r.rating) AS MinimumRating, MAX(r.rating) AS MaximumRating
```

This query finds the minimum and maximum rating from all the `Review` nodes in the graph.

These examples highlight the versatility of aggregation functions in Neo4j. By combining these functions with various `MATCH` patterns and `GROUP BY` clauses, you can unlock powerful insights and patterns hidden within your graph data.

Experiment with these techniques and adapt them to your specific graph data to extract the information you need.
