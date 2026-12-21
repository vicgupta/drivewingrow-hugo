---
title: "How to Import Data from CSV into Neo4j"
date: 2026-01-14T21:14:18-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Import-Data-from-CSV-into-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Import-Data-from-CSV-into-Neo4j-1024x512.jpg"
slug: "how-to-import-data-from-csv-into-neo4j"
---
Neo4j, a leading graph database, excels at managing and querying highly connected data – but how do you get your data *into* it? This post will guide you through importing data from Comma Separated Value (CSV) files into Neo4j, a common and often necessary task for any Neo4j project.

CSV files are a ubiquitous format for storing tabular data, and Neo4j provides robust tools to leverage this data for graph analysis. Importing CSV data allows you to build your graph model from existing data sources, facilitating a wide range of applications, from social network analysis to knowledge graphs.

**Prerequisites & Installation**

Before you begin, ensure you have a running Neo4j instance. Neo4j Desktop is the simplest way to get started, providing a user-friendly environment for managing databases. If you’re using a different deployment method (e.g., Docker, cloud services), ensure the Neo4j service is accessible. No specific drivers need to be installed for CSV import; the Neo4j Browser and Cypher query language are sufficient.

**Understanding the Approach**

The primary method for importing CSV data into Neo4j involves using the `LOAD CSV` Cypher statement. This command allows you to read data directly from a CSV file and execute Cypher statements for each row, creating nodes and relationships within your graph. The flexibility of Cypher means you can precisely control how each CSV row is transformed into graph elements.

**Example: Importing a Comma-Separated Movie Dataset**

Let’s illustrate with a concrete example: importing a movie dataset from a CSV file. Assume `movies.csv` contains the following data:

```csv
title,released,rating
The Shawshank Redemption,1994,9.3
The Godfather,1972,9.2
The Dark Knight,2008,9.0
Pulp Fiction,1994,8.9
```

The following Cypher code demonstrates the import process:

```cypher
// Clear the database (optional, but recommended for testing)
MATCH (n) DETACH DELETE n;

// Define the CSV file path.  Relative paths are relative to the Neo4j server's data directory.
//  For Neo4j Desktop, this is typically under the "neo4j/data/databases" folder.
//  If using a server deployment, adjust accordingly.
WITH 'file:///path/to/your/movies.csv' AS csvFilePath

// Load the CSV data and create Movie nodes
LOAD CSV WITH HEADERS FROM csvFilePath AS row
FIELDTERMINATOR ','
CREATE (m:Movie {title: row.title, released: toInteger(row.released), rating: toFloat(row.rating)})
RETURN m;

//Example of adding a node using external parameter
WITH 'file:///path/to/your/movies.csv' AS csvFilePath
LOAD CSV WITH HEADERS FROM csvFilePath AS row
WITH row
CREATE (m:Movie {title: row.title, released: toInteger(row.released), rating: toFloat(row.rating)})
RETURN m;

//Example using a parameter for the file location
WITH 'file:///movies.csv' AS csvFilePath
LOAD CSV WITH HEADERS FROM csvFilePath AS row
CREATE (m:Movie {title: row.title, released: toInteger(row.released), rating: toFloat(row.rating)})
RETURN m;
```

**Explanation of the Code:**

1. **`MATCH (n) DETACH DELETE n;`**: This line is optional, but useful for testing. It clears the entire database, removing all nodes and relationships. Use with caution in production environments.
2. **`WITH 'file:///path/to/your/movies.csv' AS csvFilePath`**: This statement defines a variable `csvFilePath` holding the location of your CSV file. The `file://` protocol is essential for Neo4j to recognize the file path. *Replace `'file:///path/to/your/movies.csv'` with the actual path to your CSV file.* The path is relative to the Neo4j server’s data directory.
3. **`LOAD CSV WITH HEADERS FROM csvFilePath AS row`**: This is the core statement. It instructs Neo4j to load data from the specified CSV file. `WITH HEADERS` indicates that the first row of the CSV file contains the column headers. `AS row` assigns an alias to each row of the CSV file, allowing you to access individual fields.
4. **`FIELDTERMINATOR ','`**: Specifies the delimiter used in the CSV file. Here, it’s a comma.
5. **`CREATE (m:Movie {title: row.title, released: toInteger(row.released), rating: toFloat(row.rating)})`**: This is the Cypher statement that creates a `Movie` node for each row in the CSV file. `m:Movie` creates a node with the label `Movie`. The properties of the node are set based on the values in the CSV row. `toInteger()` and `toFloat()` are used to convert the string values from the CSV file into the appropriate data types (integer for `released` and float for `rating`). If your CSV columns contain dates or other complex data types, you’ll need to use appropriate conversion functions.
6. **`RETURN m;`**: This line returns the newly created Movie nodes, allowing you to verify the import process in the Neo4j Browser.

**Important Considerations:**

* **Data Types:** Ensure that you’re using the correct data type conversion functions. Incorrect data types can lead to errors or unexpected behavior.
* **Error Handling:** The `LOAD CSV` command is relatively simple and doesn’t provide extensive error handling. Consider implementing more robust error checking and data validation in production environments.
* **Relationships:** To create relationships between nodes, you’ll need to extend the Cypher statement to incorporate the relevant identifiers from the CSV data. For example, if your CSV file contained information about actors and their movies, you’d need to create `Actor` nodes and then create `ACTED_IN` relationships between them and the `Movie` nodes.
* **Performance:** For very large CSV files, consider using Neo4j’s bulk import features for better performance.
* **CSV path**: The file path should be relative to the Neo4j server.

**Advanced Usage: Creating Relationships**

Let’s say `movies_actors.csv` contains movie and actor information:

```csv
movie_title,actor_name
The Shawshank Redemption,Tim Robbins
The Shawshank Redemption,Morgan Freeman
The Godfather,Marlon Brando
The Godfather,Al Pacino
```

The following Cypher code creates `ACTED_IN` relationships:

```cypher
// Create Actor nodes if they don't exist
LOAD CSV WITH HEADERS FROM 'file:///path/to/your/movies_actors.csv' AS row
MERGE (a:Actor {name: row.actor_name})

// Find the Movie node
LOAD CSV WITH HEADERS FROM 'file:///path/to/your/movies_actors.csv' AS row
MATCH (m:Movie {title: row.movie_title})
MERGE (a:Actor {name: row.actor_name})
CREATE (a)-[:ACTED_IN]->(m);
```

This code first creates actor nodes using `MERGE` to avoid duplicates. Then, for each row in the `movies_actors.csv` file, it finds the corresponding `Movie` node by its title and creates an `ACTED_IN` relationship between the `Actor` node and the `Movie` node. The `MERGE` command ensures that each actor is only created once, even if they appear in multiple movies.

Experiment with these examples and adapt them to your specific CSV data and graph model.

Start building your graph database today by exploring the power of CSV imports!
