---
title: "How to use the WITH clause in Neo4j Cypher"
date: 2026-01-14T21:12:56-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-the-WITH-clause-in-Neo4j-Cypher-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-the-WITH-clause-in-Neo4j-Cypher-1024x512.jpg"
slug: "how-to-use-the-with-clause-in-neo4j-cypher"
---
The WITH clause in Neo4j’s Cypher query language might seem mysterious at first, but it’s a powerful tool for transforming and carrying data between query stages. The `WITH` clause allows you to take the result set from one part of a query and use it as input for the next, essentially acting as a temporary variable or a pipeline for data manipulation.

The `WITH` clause isn’t about filtering or joining data like `WHERE` or `MATCH`; instead, it’s about re-organizing and renaming parts of your query’s execution flow. Think of it as breaking down a complex query into logical steps, making each stage more readable and manageable, and enabling complex calculations or aggregations that would otherwise be difficult to achieve in a single expression.

No installation steps are required, as the `WITH` clause is a core feature of the Cypher query language and is available in all standard Neo4j installations.

Let’s illustrate the use of the `WITH` clause with several examples.

Table of Contents

[Toggle](#)

* [Example 1: Renaming Variables](#Example_1_Renaming_Variables)
* [Example 2: Filtering with WITH](#Example_2_Filtering_with_WITH)
* [Example 3: Aggregation and WITH](#Example_3_Aggregation_and_WITH)
* [Example 4: Using WITH for Multiple Stages and Complex Calculations](#Example_4_Using_WITH_for_Multiple_Stages_and_Complex_Calculations)
* [Example 5: Chaining WITH Clauses](#Example_5_Chaining_WITH_Clauses)
* [Important Considerations](#Important_Considerations)

### Example 1: Renaming Variables

The most basic usage of `WITH` is simply to rename variables. This can be useful for clarity or to avoid naming conflicts.

```cypher
MATCH (p:Person {name: 'Alice'})
RETURN p.name AS personName
WITH personName
RETURN personName
```

In this simple example, we match a person named Alice and return their name, which is aliased as `personName`. The `WITH` clause then takes the value of `personName` and passes it to the subsequent `RETURN` statement, which displays the value again. This is functionally equivalent to simply `RETURN p.name`, but serves to demonstrate the renaming capability.

### Example 2: Filtering with `WITH`

While `WHERE` is typically used for filtering, `WITH` can be used to filter a result set *after* an initial operation. This approach can be beneficial when you want to perform an action on a large result set before narrowing it down.

```cypher
MATCH (m:Movie)
RETURN m.title, m.released
WITH m.title AS movieTitle, m.released AS releaseYear
WHERE releaseYear > 2000
RETURN movieTitle, releaseYear
```

This query retrieves all movies, then uses `WITH` to rename `m.title` to `movieTitle` and `m.released` to `releaseYear`. The subsequent `WHERE` clause filters the results to only include movies released after 2000.

### Example 3: Aggregation and `WITH`

`WITH` is particularly useful when performing aggregations because it allows you to carry aggregated results into subsequent stages of the query.

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
RETURN p.name, m.title
WITH p.name AS actorName, m.title AS movieTitle
GROUP BY actorName
RETURN actorName, count(movieTitle) AS movieCount
```

In this query, we first match all people who acted in movies. We then use `WITH` to rename the variables and group the results by actor name. The final `RETURN` statement shows each actor and the number of movies they appeared in. Without the `WITH`, the `GROUP BY` clause would not be possible directly after the `RETURN` statement in the first step.

### Example 4: Using `WITH` for Multiple Stages and Complex Calculations

Let’s imagine a scenario where you want to calculate a "popularity score" for each movie based on the number of actors who have acted in it, and then find the most popular movies.

```cypher
MATCH (a:Actor)-[:ACTED_IN]->(m:Movie)
RETURN m.title AS movieTitle
WITH movieTitle
MATCH (m:Movie)
WITH m, count(a) AS actorCount
RETURN m.title, actorCount
ORDER BY actorCount DESC
LIMIT 1
```

This query first obtains the movie titles, then re-matches movies based on the title. Then it calculates the number of actors for each movie. The query then orders by actor count in descending order and limits the result to the movie with the most actors. The `WITH` clauses are crucial for maintaining the context of the movie and carrying the number of actors through the different stages of the query.

### Example 5: Chaining `WITH` Clauses

You can chain multiple `WITH` clauses to perform a sequence of transformations. This is particularly useful for complex calculations involving multiple steps.

```cypher
MATCH (p:Person)-[:FRIEND_OF]->(f:Person)
RETURN p.name AS personName, f.name AS friendName
WITH personName, friendName
MATCH (p:Person {name: personName})-[:LIKES]->(l:Label)
WITH personName, friendName, l.name AS labelName
RETURN personName, friendName, labelName
```

This example retrieves a list of friends for each person, then links it to a label that the person likes. Using `WITH` allows us to chain the different match operations together and pass information between them.

### Important Considerations

* **Performance:** While `WITH` can improve readability, overuse can sometimes impact performance. Each `WITH` clause effectively creates a new result set, which can be costly if not used judiciously.
* **Alternatives:** Sometimes a `WHERE` clause or a subquery might be a better alternative to `WITH`, depending on the complexity and performance requirements.
* **Clarity:** Always prioritize clarity and readability when using `WITH`. It should make your query easier to understand, not harder.

Experiment with these examples and try modifying them to understand how `WITH` can be used to structure and manipulate your Cypher queries.

Explore the power of Cypher and build more complex and efficient graph queries today.
