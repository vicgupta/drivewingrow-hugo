---
title: "How to Use the Neo4j Browser Auto-Completion"
date: 2026-01-14T21:14:22-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-the-Neo4j-Browser-Auto-Completion-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-the-Neo4j-Browser-Auto-Completion-1024x512.jpg"
slug: "how-to-use-the-neo4j-browser-auto-completion"
---
The Neo4j Browser offers a surprisingly powerful, yet often overlooked, feature that can dramatically speed up your query writing: auto-completion.

Auto-completion in the Neo4j Browser is a dynamic assistance tool that predicts and suggests keywords, property names, relationship types, and even entire query fragments as you type, minimizing errors and boosting efficiency. It leverages the graph schema and existing data to provide context-aware suggestions, transforming the query writing process from laborious to intuitive.

No installation is required as the Neo4j Browser auto-completion functionality is built-in and available with any standard Neo4j installation. It works seamlessly within the browser interface.

Let’s explore how to leverage this feature effectively with some detailed examples.

**Basic Auto-Completion of Node Labels and Relationship Types**

When you begin typing in the Neo4j Browser query editor, the browser starts suggesting labels and relationship types that exist in your graph.

```cypher
// Start typing 'Person'
// The browser might suggest:
//  Person
//  Movie
//  :ACTED_IN
```

This is incredibly helpful when you’re working with complex graph schemas. Instead of needing to remember the exact label or relationship name, you can simply start typing and choose from the suggestions. Notice the colon prefixing `ACTED_IN`; this indicates a relationship type.

**Auto-Completion of Property Names**

Once you’ve specified a node label or relationship type, the auto-completion feature extends to suggesting property names associated with them.

```cypher
// After typing 'Person'
// If Person nodes have properties like 'name', 'age', and 'born'
// The browser might suggest:
//  name
//  age
//  born
```

This significantly reduces the potential for typos, and it provides a constant reminder of the available properties.

**Auto-Completion with Relationship Directions**

The Neo4j Browser’s auto-completion intelligently considers relationship directions when providing suggestions.

```cypher
// Let's assume we have a relationship 'ACTED_IN' between Person and Movie.
// If you type:
// MATCH (p:Person)-
// The browser will suggest:
//  ACTED_IN
//  DIRECTED
//  FRIEND_OF

// If you type:
// MATCH (p:Person)-[:ACTED_IN]->
// The browser will suggest:
//  Movie
```

This directional awareness is invaluable for constructing precise queries.

**Auto-Completion within Functions and Built-in Functions**

Neo4j’s auto-completion extends to built-in functions and functions you might be using.

```cypher
// Typing 'toLower' will suggest:
// toLower

// Typing 'apoc.date.format' (assuming APOC is installed) will suggest:
// apoc.date.format
```

This helps prevent errors when using complex functions and reduces the need to consult documentation.

**Auto-Completion for Variable Names**

The browser intelligently suggests variable names as you construct your queries, particularly when using patterns and clauses like `WITH` or `WHERE`.

```cypher
// Consider this query:
// MATCH (p:Person {name: 'Alice'}) WITH p
// Typing 'p.' will suggest:
//  age
//  born
//  name

// Typing 'WITH r AS' will suggest previously defined variables.
```

This enhances readability and reduces the chances of using the wrong variable.

**Using `WHERE` Clause with Auto-Completion**

The `WHERE` clause benefits significantly from auto-completion, suggesting available properties and functions for filtering.

```cypher
// Matching a Person and filtering by age
// MATCH (p:Person)
// WHERE p.age >
// The browser will suggest:
//  age
//  name
//  born
```

**Advanced Usage: Utilizing Schema-Awareness**

The power of auto-completion comes from its schema awareness. If you’ve created constraints on your graph, the suggestions become even more targeted and accurate.

For instance, if you have a constraint like `CREATE CONSTRAINT name_unique ON (p:Person) ASSERT p.name IS UNIQUE`, typing `p.name` in the `WHERE` clause will ensure you’re referencing the correct property.

**Illustrative Complex Query with Extensive Auto-Completion**

Let’s craft a more involved query and showcase the auto-completion in action:

```cypher
// Find all movies acted in by Alice, sorted by release year, limited to 10.
// MATCH (p:Person {name: 'Alice'})-[:ACTED_IN]->(m:Movie)
// The browser helps with suggestions for labels, relationship types and properties

// Typing 'RETURN m.title, m.releaseYear' suggests 'releaseYear'
// Typing 'ORDER BY m.' suggests 'releaseYear' again
// Typing 'LIMIT' suggests '10'
// MATCH (p:Person {name: 'Alice'})-[:ACTED_IN]->(m:Movie)
// RETURN m.title, m.releaseYear
// ORDER BY m.releaseYear DESC
// LIMIT 10
```

**Troubleshooting Auto-Completion**

If the auto-completion doesn’t work as expected, consider these points:

* **Graph Schema:** Ensure your graph schema is well-defined with labels, relationships, and properties. The more structure your graph has, the more accurate the auto-completion will be.
* **Browser Cache:** Clear your browser’s cache and cookies. Sometimes, outdated data can interfere with the auto-completion.
* **Neo4j Version:** Make sure you’re running a supported version of Neo4j. Older versions might have limitations in auto-completion functionality.

Mastering the Neo4j Browser’s auto-completion capabilities will undoubtedly elevate your graph query writing efficiency.
