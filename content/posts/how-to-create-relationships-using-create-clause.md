---
title: "How to Create Relationships Using `CREATE` Clause"
date: 2026-01-14T21:14:20-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Create-Relationships-Using-CREATE-Clause-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Create-Relationships-Using-CREATE-Clause-1024x512.jpg"
slug: "how-to-create-relationships-using-create-clause"
---
The power to define how data connects within your database can be unlocked with a seemingly simple clause. The `CREATE` clause, often overlooked, offers a powerful and flexible way to establish relationships between entities within a graph database, moving beyond the limitations of traditional relational constraints. It enables the definition of relationship types, properties, and directionality, providing a granular control over how nodes are linked.

No specific installation is required to utilize the `CREATE` clause; it’s a fundamental part of most graph database query languages like Cypher (Neo4j), Gremlin, or SPARQL. The syntax and specific options will vary depending on the chosen graph database system. This explanation will focus on Cypher, given its prevalence and readability.

Let’s explore creating relationships using Cypher, focusing on clarity and detail. We’ll construct a simple knowledge graph representing authors and their books.

```cypher
// Create an Author node
CREATE (author:Author {name: 'George Orwell'})

// Create a Book node
CREATE (book:Book {title: '1984', year: 1949})

// Create a relationship between the Author and the Book
// The relationship type is 'WROTE' and it's directed from Author to Book.
CREATE (author)-[:WROTE {pages: 328}]->(book)

// Verify the created nodes and relationship
MATCH (a:Author)-[w:WROTE]->(b:Book)
RETURN a.name AS AuthorName, w.pages AS Pages, b.title AS BookTitle
```

This initial example establishes a basic relationship. The `CREATE` clause combined with the relationship syntax `-[RELATIONSHIP_TYPE]->` defines the link. The `WROTE` relationship has a property `pages`, demonstrating that relationships can hold their own data. The `MATCH` statement then retrieves the data to confirm the creation.

Now, let’s illustrate creating multiple relationships in a single `CREATE` statement for efficiency:

```cypher
// Create another Author and Book node
CREATE (author2:Author {name: 'Jane Austen'})
CREATE (book2:Book {title: 'Pride and Prejudice', year: 1813})

// Create multiple relationships in one statement
CREATE (author2)-[:WROTE {pages: 432}]->(book2)
  WITH author2
  CREATE (author2)-[:INFLUENCED]->(author) // author from the previous create statement

//Verify created nodes and relationships
MATCH (a:Author)-[w:WROTE]->(b:Book)
RETURN a.name AS AuthorName, w.pages AS Pages, b.title AS BookTitle

MATCH (a2:Author)-[i:INFLUENCED]->(a)
RETURN a2.name AS InfluencedAuthor, a.name AS InfluencedByAuthor
```

This code snippet creates two new nodes and then efficiently links them using a single `CREATE` clause with multiple relationship definitions. The `WITH` clause is crucial here; it carries the `author2` variable from the first `CREATE` statement to the second, allowing the `INFLUENCED` relationship to reference the previously created `author` node.

Let’s consider relationships with unique properties applied conditionally. This requires using `CASE` statements within the relationship properties:

```cypher
// Create an Author and a Book node
CREATE (author3:Author {name: 'J.R.R. Tolkien'})
CREATE (book3:Book {title: 'The Hobbit', year: 1937})

// Create a relationship with conditional property assignment based on the book's year
CREATE (author3)-[:WROTE {pages: 310, published_early: CASE WHEN book3.year < 1950 THEN true ELSE false END}]->(book3)

//Verify the created node and relationship
MATCH (a:Author)-[w:WROTE]->(b:Book)
RETURN a.name AS AuthorName, w.pages AS Pages, b.title AS BookTitle, w.published_early AS PublishedEarly
```

In this example, the `published_early` property of the `WROTE` relationship is dynamically set based on the `book3.year`. The `CASE` statement demonstrates how to embed logic directly within the relationship definition.

Finally, let’s discuss creating relationships with indexes to improve query performance. While this doesn’t directly modify the `CREATE` clause syntax, it’s a vital consideration when designing a graph database.

```cypher
//Create an index on the Author name property
CREATE INDEX author_name FOR (a:Author) ON (a.name)

//Create an index on the Book title property
CREATE INDEX book_title FOR (b:Book) ON (b.title)

//Create an Author and Book node
CREATE (author4:Author {name: 'C.S. Lewis'})
CREATE (book4:Book {title: 'The Lion, the Witch and the Wardrobe', year: 1950})

// Create a relationship, now with potential index usage
CREATE (author4)-[:WROTE {pages: 208}]->(book4)

//Query the graph using the index
MATCH (a:Author)-[w:WROTE]->(b:Book)
WHERE a.name = 'C.S. Lewis'
RETURN a.name AS AuthorName, b.title AS BookTitle
```

The `CREATE INDEX` statements establish indexes on the `name` property of `Author` nodes and the `title` property of `Book` nodes. Subsequent queries that filter based on these properties will leverage these indexes for faster retrieval. Although the `CREATE` clause for the relationship itself remains unchanged, the presence of indexes greatly enhances overall database performance.

Experiment with these examples and adapt them to your specific graph modeling needs.

Explore further the capabilities of the `CREATE` clause to build complex and interconnected relationships within your graph database.
