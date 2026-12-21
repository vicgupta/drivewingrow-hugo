---
title: "How to Query a Knowledge Graph using Cypher"
date: 2026-01-10T21:57:49-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
  - knowledge-graphs
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Query-a-Knowledge-Graph-using-Cypher-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Query-a-Knowledge-Graph-using-Cypher-1024x512.jpg"
slug: "how-to-query-a-knowledge-graph-using-cypher"
---
Knowledge graphs are revolutionizing how we store and retrieve information, but accessing their power requires specialized querying techniques.

A knowledge graph represents information as entities, relationships, and attributes, allowing for complex and nuanced data exploration. Cypher is Neo4j’s graph query language, designed for intuitive and efficient traversal and manipulation of graph data, enabling users to unlock insights hidden within interconnected datasets.

**Installation**

To work with Cypher, you’ll need a Neo4j database. You can download a free Community Edition from the Neo4j website (<https://neo4j.com/download/>). Follow the installation instructions for your operating system. Once installed, you can access the Neo4j database through the Neo4j Browser, a web-based interface for interacting with your graph.

**Basic Cypher Queries**

Let’s assume we have a knowledge graph representing a simple movie network. We have nodes representing movies, actors, and genres, and relationships connecting them (e.g., `ACTED_IN`, `HAS_GENRE`).

First, create some sample data within Neo4j using the following Cypher statements via the Neo4j Browser:

```cypher
// Create Movies
CREATE (movie1:Movie {title: "The Matrix", released: 1999})
CREATE (movie2:Movie {title: "Inception", released: 2010})
CREATE (movie3:Movie {title: "Interstellar", released: 2014})

// Create Actors
CREATE (actor1:Actor {name: "Keanu Reeves"})
CREATE (actor2:Actor {name: "Leonardo DiCaprio"})
CREATE (actor3:Actor {name: "Matthew McConaughey"})

// Create Genres
CREATE (genre1:Genre {name: "Sci-Fi"})
CREATE (genre2:Genre {name: "Action"})
CREATE (genre3:Genre {name: "Thriller"})

// Create Relationships
CREATE (actor1)-[:ACTED_IN {role: "Neo"}]->(movie1)
CREATE (actor2)-[:ACTED_IN {role: "Dom Cobb"}]->(movie2)
CREATE (actor3)-[:ACTED_IN {role: "Cooper"}]->(movie3)
CREATE (movie1)-[:HAS_GENRE]->(genre1)
CREATE (movie1)-[:HAS_GENRE]->(genre2)
CREATE (movie2)-[:HAS_GENRE]->(genre3)
CREATE (movie3)-[:HAS_GENRE]->(genre1)
```

**1. Matching Nodes:**

The `MATCH` clause is used to find nodes that satisfy a specific pattern.

```cypher
MATCH (m:Movie)
RETURN m
```

This query will return all `Movie` nodes in the graph. We are identifying the `Movie` nodes and explicitly `RETURN`ing them.

**2. Matching Relationships:**

You can also specify relationships to match. For example, to find all actors who acted in "The Matrix":

```cypher
MATCH (a:Actor)-[:ACTED_IN]->(m:Movie {title: "The Matrix"})
RETURN a.name
```

This query finds `Actor` nodes connected to a `Movie` node with the title "The Matrix" via an `ACTED_IN` relationship and returns the actor’s name.

**3. Using Variables:**

Variables in Cypher make queries more flexible and readable.

```cypher
WITH "The Matrix" AS movieTitle
MATCH (a:Actor)-[:ACTED_IN]->(m:Movie {title: movieTitle})
RETURN a.name
```

Here, we assign the movie title to a variable `movieTitle` and then use it in the `MATCH` clause. This makes it easier to change the movie being queried.

**4. Filtering with `WHERE`:**

The `WHERE` clause filters the results based on a condition. To find all movies released after 2000:

```cypher
MATCH (m:Movie)
WHERE m.released > 2000
RETURN m.title, m.released
```

This query returns the title and release year of all movies where the `released` property is greater than 2000.

**5. Pattern Matching with Multiple Clauses:**

Cypher allows complex patterns using multiple `MATCH` clauses and combining them with `UNION` or `WHERE`. For example, to find actors who acted in either "The Matrix" or "Inception":

```cypher
MATCH (a:Actor)-[:ACTED_IN]->(m1:Movie {title: "The Matrix"})
UNION
MATCH (a:Actor)-[:ACTED_IN]->(m2:Movie {title: "Inception"})
RETURN DISTINCT a.name
```

This query finds actors who acted in "The Matrix" using the first `MATCH` clause, then finds actors who acted in "Inception" using the second `MATCH` clause, and combines the results using `UNION`. `DISTINCT` ensures that each actor’s name is returned only once.

**6. Using `OPTIONAL MATCH`:**

`OPTIONAL MATCH` allows for finding patterns that may or may not exist. It helps handle cases where a relationship might be missing without causing the query to fail. For example, to find movies and their associated genres, even if a movie doesn’t have a genre:

```cypher
MATCH (m:Movie)
OPTIONAL MATCH (m)-[:HAS_GENRE]->(g:Genre)
RETURN m.title, g.name
```

If a movie doesn’t have a `HAS_GENRE` relationship, the `g` variable will be `null`.

**7. Aggregation with `GROUP BY` and Functions:**

Cypher provides aggregation functions like `count()`, `sum()`, `avg()`, `min()`, and `max()` combined with `GROUP BY` to perform calculations. To find the number of actors who acted in each movie:

```cypher
MATCH (a:Actor)-[:ACTED_IN]->(m:Movie)
WITH m.title AS movieTitle, count(a) AS actorCount
RETURN movieTitle, actorCount
ORDER BY actorCount DESC
```

This query counts the number of actors for each movie, returns the movie title and the actor count, and orders the results by actor count in descending order.

**Why Cypher is Effective**

Cypher’s syntax is designed to mimic graph structures, making it intuitive to learn and use. Its declarative nature allows you to focus on what you want to retrieve, rather than how to retrieve it. This enables users to explore relationships and gain insights that would be difficult to uncover with relational databases.

Explore the power of your knowledge graph by crafting more complex Cypher queries.
