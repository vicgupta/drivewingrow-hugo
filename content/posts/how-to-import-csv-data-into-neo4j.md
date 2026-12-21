---
title: "How to import CSV data into Neo4j"
date: 2026-01-14T21:13:02-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-import-CSV-data-into-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-import-CSV-data-into-Neo4j-1024x512.jpg"
slug: "how-to-import-csv-data-into-neo4j"
---
Neo4j, a leading graph database, excels at representing and querying relationships, making it ideal for complex data analysis. But what if your data currently resides in a simple CSV file? This post will guide you through the process of importing CSV data into Neo4j, transforming tabular data into a powerful graph.

The core idea behind importing CSV data into Neo4j involves treating each row as a potential node or relationship. You’ll define a Cypher query that maps CSV columns to node properties or relationship types and properties, effectively translating structured data into a graph structure.

**Prerequisites & Installation**

Before you begin, ensure you have Neo4j installed and running. You can download the Neo4j Desktop application from the official website: <https://neo4j.com/download/>. Neo4j Desktop simplifies the process of managing Neo4j instances. If you’re using a different deployment method (e.g., Docker), make sure your instance is accessible. You’ll also need a text editor for crafting your Cypher queries and potentially a CSV editor for data preparation.

**The CSV Data**

For this example, let’s assume we have a CSV file named `movies.csv` with the following structure:

```csv
id,title,year,genre
1,The Matrix,1999,Science Fiction
2,Inception,2010,Science Fiction
3,The Dark Knight,2008,Action
4,Pulp Fiction,1994,Crime
```

**Importing with Cypher’s `LOAD CSV`**

Neo4j provides the `LOAD CSV` command within Cypher for importing data from CSV files. Here’s a breakdown of the process with detailed code examples.

1. **Basic `LOAD CSV`:**

   The most fundamental use loads the entire CSV into a variable. Remember to replace `/var/lib/neo4j/movies.csv` with the actual path to your CSV file if it’s different.

   ```cypher
   LOAD CSV WITH HEADERS FROM '/var/lib/neo4j/movies.csv' AS movies
   RETURN movies
   ```

   * `LOAD CSV WITH HEADERS`: This tells Neo4j to load the CSV file and treat the first row as headers (column names).
   * `FROM '/var/lib/neo4j/movies.csv'`: Specifies the path to the CSV file. The path is relative to the Neo4j server’s file system. For remote CSV files, you might need to use a URL.
   * `AS movies`: Assigns the loaded CSV data to a variable named `movies`. Each row becomes a list within the `movies` variable.
   * `RETURN movies`: Returns the loaded `movies` variable, allowing you to inspect the data.
2. **Creating Nodes from CSV Data:**

   Now, let’s use the data to create `Movie` nodes.

   ```cypher
   LOAD CSV WITH HEADERS FROM '/var/lib/neo4j/movies.csv' AS movies
   CREATE (m:Movie {id: toInteger(movies.id), title: movies.title, year: toInteger(movies.year), genre: movies.genre})
   RETURN m
   ```

   * `CREATE (m:Movie { ... })`: This creates a node labeled `Movie`.
   * `id: toInteger(movies.id)`: Assigns the value from the `id` column in the CSV to the `id` property of the `Movie` node. `toInteger()` converts the string value to an integer. Similar conversions are used for the `year` property.
   * `title: movies.title`: Assigns the value from the `title` column to the `title` property.
   * `genre: movies.genre`: Assigns the value from the `genre` column to the `genre` property.
   * `RETURN m`: Returns the created `Movie` node so you can verify the import.
3. **Adding Relationships (Example – Connecting to a Director):**

   Assume you have another CSV file named `directors.csv`:

   ```csv
   id,name
   1,Wachowski
   2,Nolan
   3,Christopher
   4,Quentin
   ```

   You can now create Director nodes and link them to the movies.

   ```cypher
   LOAD CSV WITH HEADERS FROM '/var/lib/neo4j/movies.csv' AS movies
   LOAD CSV WITH HEADERS FROM '/var/lib/neo4j/directors.csv' AS directors
   CREATE (m:Movie {id: toInteger(movies.id), title: movies.title, year: toInteger(movies.year), genre: movies.genre})
   CREATE (d:Director {id: toInteger(directors.id), name: directors.name})
   // Example relationship - assumes 'Wachowski' directed 'The Matrix' and 'Inception'
   MATCH (m:Movie {title: 'The Matrix'})
   MATCH (d:Director {name: 'Wachowski'})
   CREATE (d)-[:DIRECTED]->(m)

   MATCH (m:Movie {title: 'Inception'})
   MATCH (d:Director {name: 'Wachowski'})
   CREATE (d)-[:DIRECTED]->(m)
   RETURN m, d
   ```

   * We load both CSV files.
   * We create `Director` nodes based on the `directors.csv` data.
   * We use `MATCH` to find the existing Movie and Director nodes based on their title and name.
   * `CREATE (d)-[:DIRECTED]->(m)` creates a directed relationship of type `DIRECTED` from the Director node `d` to the Movie node `m`.
4. **Handling Data Types and Errors:**

   * **Data Type Conversion:** Always use appropriate conversion functions like `toInteger()`, `toFloat()`, `toBoolean()`, and `toString()` when assigning values from the CSV to node properties. Failure to do so can lead to string-based properties instead of numeric or boolean types, impacting query performance and data integrity.
   * **Error Handling:** CSV files often contain errors (missing values, incorrect formatting). Use `CASE` statements within your Cypher query to handle these gracefully, providing default values or skipping problematic rows. For example:

   ```cypher
   LOAD CSV WITH HEADERS FROM '/var/lib/neo4j/movies.csv' AS movies
   CREATE (m:Movie {
       id: CASE
           WHEN movies.id IS NOT NULL THEN toInteger(movies.id)
           ELSE null
       END,
       title: CASE
           WHEN movies.title IS NOT NULL THEN movies.title
           ELSE 'Unknown'
       END,
       year: CASE
           WHEN movies.year IS NOT NULL THEN toInteger(movies.year)
           ELSE 1900  // Default year
       END,
       genre: CASE
           WHEN movies.genre IS NOT NULL THEN movies.genre
           ELSE 'Unknown'
       END
   })
   RETURN m
   ```
5. **Using Parameters**

   To make your queries more reusable and secure, use parameters. This is particularly important when dealing with user-provided data.

   ```cypher
   LOAD CSV WITH HEADERS FROM '/var/lib/neo4j/movies.csv' AS movies
   WITH movies
   WHERE movies.title = 'The Matrix'
   CREATE (m:Movie {title: movies.title, year: toInteger(movies.year), genre: movies.genre})
   RETURN m
   ```

   In Neo4j Browser, you can execute this by providing ‘The Matrix’ as the parameter value. This makes the code more secure and easier to maintain.

**Important Considerations**

* **File Paths:** Ensure the file paths in your `LOAD CSV` statements are correct and accessible by the Neo4j server.
* **Transaction Size:** Large CSV files can cause transaction size limits. Consider batching your imports into smaller transactions.
* **Indexing:** After importing, create indexes on frequently queried properties to improve query performance.
* **Data Validation:** Validate your data after importing to ensure accuracy and consistency.

Explore the power of graph databases by importing your CSV data into Neo4j and uncovering hidden connections.
