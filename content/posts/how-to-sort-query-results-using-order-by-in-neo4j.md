---
title: "How to sort query results using ORDER BY in Neo4j"
date: 2026-01-14T21:12:59-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-sort-query-results-using-ORDER-BY-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-sort-query-results-using-ORDER-BY-in-Neo4j-1024x512.jpg"
slug: "how-to-sort-query-results-using-order-by-in-neo4j"
---
Neo4j’s power extends far beyond simply retrieving data; effectively organizing that data is crucial for meaningful insights.

The `ORDER BY` clause in Neo4j’s Cypher query language allows you to sort the results returned by your queries, presenting them in a specific order based on property values. This is essential for tasks ranging from displaying data in a user-friendly way to performing analytical calculations that require ordered data.

No specific installation is required to use `ORDER BY` as it’s a core component of the Cypher query language and is available by default in all Neo4j installations.

Let’s delve into detailed examples of how to utilize the `ORDER BY` clause in Neo4j. We’ll start with simple sorting and progress to more complex scenarios. For this demonstration, we’ll assume a graph database populated with nodes representing movies, each with properties like `title` and `year`.

**1. Basic Ascending Order**

The simplest use case involves sorting results in ascending order based on a single property. For example, to retrieve all movies sorted by their release year, ascending:

```cypher
MATCH (m:Movie)
RETURN m.title, m.year
ORDER BY m.year ASC;
```

* `MATCH (m:Movie)`: This part of the query identifies all nodes labeled "Movie."
* `RETURN m.title, m.year`: This returns the `title` and `year` properties of each movie node.
* `ORDER BY m.year ASC`: This is the core of the sorting operation. It sorts the results based on the `m.year` property in ascending order (`ASC`). If `ASC` is omitted, ascending order is assumed by default.

**2. Descending Order**

To sort in descending order, use the `DESC` keyword. Let’s retrieve movies sorted by year, from newest to oldest:

```cypher
MATCH (m:Movie)
RETURN m.title, m.year
ORDER BY m.year DESC;
```

Here, `ORDER BY m.year DESC` sorts the results in descending order based on the `year` property.

**3. Sorting by Multiple Properties**

You can sort by multiple properties, providing priority to the first property and then breaking ties with subsequent properties. For example, let’s sort movies first by year (descending) and then by title (ascending) for movies released in the same year:

```cypher
MATCH (m:Movie)
RETURN m.title, m.year
ORDER BY m.year DESC, m.title ASC;
```

In this case, Neo4j will first order by `m.year` in descending order. If two movies have the same year, they will then be sorted by `m.title` in ascending order.

**4. Sorting on Node Labels**

You can also sort by the label of a node. Let’s consider a graph with multiple node labels and we want to see how many nodes are present in each label.

```cypher
MATCH (n)
RETURN labels(n) AS label, count(*) AS count
ORDER BY label ASC;
```

* `MATCH (n)`: Matches all nodes.
* `RETURN labels(n) AS label, count(*) AS count`: Returns the labels of the nodes as ‘label’ and counts the number of occurrences as ‘count’.
* `ORDER BY label ASC`: Sorts the results in ascending order by the node label.

**5. Sorting on Relationship Properties**

Neo4j allows you to store properties directly on relationships. If you have a relationship between two nodes with a property you want to sort by, you can use it in the `ORDER BY` clause. Let’s assume a `RATED` relationship between `Movie` and `Person` nodes, with a `rating` property.

```cypher
MATCH (m:Movie)-[r:RATED]->(p:Person)
RETURN m.title, r.rating
ORDER BY r.rating DESC;
```

This query retrieves the title of each movie and its rating, then sorts the results by the rating in descending order.

**6. Sorting with `LIMIT` and `SKIP`**

The `ORDER BY` clause often works hand-in-hand with `LIMIT` and `SKIP` for pagination or retrieving a specific range of results. For example, to get the top 10 movies by year, starting from the 20th movie (assuming 20th is the ‘skip’ value):

```cypher
MATCH (m:Movie)
RETURN m.title, m.year
ORDER BY m.year DESC
SKIP 19
LIMIT 10;
```

* `SKIP 19`: Skips the first 19 results. Remember that `SKIP` starts from 0, so `SKIP 19` skips the first 20 entries.
* `LIMIT 10`: Returns only the next 10 results after the skip.

**7. Sorting with `CASE` Expressions (Conditional Sorting)**

For more complex sorting scenarios, you can use `CASE` expressions within the `ORDER BY` clause. Let’s say we want to sort movies, prioritizing those released before 2000 (putting them first) and then sorting by year (descending) for movies released in 2000 or later.

```cypher
MATCH (m:Movie)
RETURN m.title, m.year
ORDER BY
  CASE
    WHEN m.year < 2000 THEN 0
    ELSE 1
  END ASC,
  m.year DESC;
```

* `CASE WHEN m.year < 2000 THEN 0 ELSE 1 END`: This expression assigns a value of 0 to movies released before 2000 and 1 to movies released in 2000 or later.
* `ASC`: The `CASE` expression is sorted in ascending order, so movies with a value of 0 (released before 2000) appear first.
* `m.year DESC`: Movies released in 2000 or later are then sorted by year in descending order.

**8. Sorting Null Values**

Neo4j treats `NULL` values differently depending on the sorting order. By default, `NULL` values are sorted last when using `ASC` and first when using `DESC`. You can control this behavior using the `NULLS FIRST` or `NULLS LAST` keywords.

```cypher
MATCH (m:Movie)
RETURN m.title, m.year
ORDER BY m.year ASC NULLS FIRST;
```

This will place any movies with a `NULL` year value at the beginning of the results when sorted in ascending order.

Experiment with `ORDER BY` to unlock more advanced querying capabilities.
