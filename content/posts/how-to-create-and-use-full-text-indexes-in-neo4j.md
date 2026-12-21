---
title: "How to create and use full-text indexes in Neo4j"
date: 2026-01-14T21:12:53-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-and-use-full-text-indexes-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-and-use-full-text-indexes-in-Neo4j-1024x512.jpg"
slug: "how-to-create-and-use-full-text-indexes-in-neo4j"
---
Neo4j’s full-text indexing capabilities can drastically improve query performance when searching for nodes or relationships based on text content – but are often misunderstood. Full-text indexes in Neo4j provide a way to search text data within properties for relevance, offering a powerful alternative to exact match queries. These indexes analyze text, breaking it down into tokens and creating an inverted index that maps terms to the entities containing them.

Table of Contents

[Toggle](#)

* [Installation and Setup](#Installation_and_Setup)
* [Creating a Full-Text Index](#Creating_a_Full-Text_Index)
* [Using the Full-Text Index in Queries](#Using_the_Full-Text_Index_in_Queries)
* [Advanced Full-Text Search Features](#Advanced_Full-Text_Search_Features)
* [Analyzing Index Usage](#Analyzing_Index_Usage)
* [Limitations and Considerations](#Limitations_and_Considerations)

### Installation and Setup

Neo4j’s full-text indexing is included with the core Neo4j database, so no separate installation is typically required. Ensure you’re running Neo4j version 4.0 or later to have access to the latest features and improvements. You can verify your Neo4j version by running the following Cypher query:

```cypher
MATCH (n:Neo4j) RETURN n.version
```

### Creating a Full-Text Index

The core of full-text indexing lies in creating an index on the property you wish to search. The `CREATE INDEX` statement is used for this purpose. Here’s the basic syntax:

```cypher
CREATE FULLTEXT INDEX ON :Label(propertyName)
```

Let’s illustrate this with an example. Assume we have a label `Article` with a property called `content` that stores the article body. To create a full-text index on the `content` property of all `Article` nodes:

```cypher
CREATE FULLTEXT INDEX ON :Article(content)
```

This index will analyze the text within the `content` property of each `Article` node and create the inverted index.

### Using the Full-Text Index in Queries

Once the index is created, you can utilize it in your Cypher queries using the `MATCH` clause with the `CONTAINS` operator. The `CONTAINS` operator searches for the presence of a given term within the indexed property.

Consider a query to find all `Article` nodes that contain the word "Neo4j":

```cypher
MATCH (a:Article)
WHERE a.content CONTAINS 'Neo4j'
RETURN a
```

This query searches the `content` property of each `Article` node, leveraging the full-text index to efficiently identify nodes where the term "Neo4j" appears.

### Advanced Full-Text Search Features

Neo4j’s full-text indexing offers several advanced features for refining your searches:

* **Language Support:** You can specify the language of the text being indexed, which affects stemming and tokenization rules. This improves the accuracy of searches for languages with complex morphology.

  ```cypher
  CREATE FULLTEXT INDEX ON :Article(content) LANGUAGE 'en'
  ```
* **Stemming:** Stemming reduces words to their root form (e.g., "running" becomes "run"), allowing you to find matches even if the exact word isn’t present. Language-specific stemming rules are used based on the `LANGUAGE` setting.
* **Stop Words:** Common words like "the," "a," and "is" (stop words) are often ignored during indexing and searching to improve performance and reduce noise. The default stop word list is language-specific.
* **Phrase Search:** The `CONTAINS` operator can also handle phrases. Enclose the phrase in double quotes to search for an exact sequence of words.

  ```cypher
  MATCH (a:Article)
  WHERE a.content CONTAINS '"graph database"'
  RETURN a
  ```
* **Ranking/Scoring:** Neo4j automatically ranks results based on how many times a term appears and its distribution within the text. Higher scores indicate greater relevance. While you don’t directly control the ranking algorithm, the ordering of results reflects this score.
* **Fuzziness:** Neo4j does not natively support fuzzy matching (searching for words that are similar but not exact) directly through the `CONTAINS` operator. However, it is a feature that has been requested. Consider using APOC procedures for fuzzy search if needed.

### Analyzing Index Usage

You can examine the performance of your full-text indexes using the `EXPLAIN` command. This provides insight into the query plan, including whether the index is being utilized.

```cypher
EXPLAIN MATCH (a:Article)
WHERE a.content CONTAINS 'Neo4j'
RETURN a
```

The `EXPLAIN` output will indicate if the full-text index on `content` is being used, and if not, suggest potential reasons why (e.g., the query is too complex or the index is not appropriate for the search).

### Limitations and Considerations

* **Index Size:** Full-text indexes can be large, especially if you’re indexing large text properties across many nodes. Consider the storage implications.
* **Update Performance:** Full-text indexes are rebuilt when the underlying data changes. Frequent updates to indexed properties can impact write performance.
* **Relevance Tuning:** Neo4j’s ranking is automatic, and direct fine-grained control is limited. For very complex relevance requirements, consider alternatives like external search engines.

Explore Neo4j’s full-text indexing capabilities to enhance your graph data searching capabilities.
