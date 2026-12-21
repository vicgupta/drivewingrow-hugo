---
title: "How to use the Neo4j Profiler for query analysis"
date: 2026-01-14T21:12:54-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-the-Neo4j-Profiler-for-query-analysis-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-the-Neo4j-Profiler-for-query-analysis-1024x512.jpg"
slug: "how-to-use-the-neo4j-profiler-for-query-analysis"
---
The Neo4j Profiler offers a powerful lens into query performance, revealing bottlenecks and optimization opportunities that might otherwise remain hidden.

The Neo4j Profiler is a built-in tool designed to analyze Cypher query execution, providing insights into plan stages, node scans, relationship scans, and overall execution time, ultimately aiding in performance tuning. It captures detailed information about each stage of query execution, allowing developers and database administrators to pinpoint areas for improvement.

Table of Contents

[Toggle](#)

* [Installation and Setup](#Installation_and_Setup)
* [Basic Profiling with the PROFILE Keyword](#Basic_Profiling_with_the_PROFILE_Keyword)
* [Analyzing the Profiling Report](#Analyzing_the_Profiling_Report)
* [Advanced Profiling with Plugins and APIs](#Advanced_Profiling_with_Plugins_and_APIs)
* [Indexing and Query Optimization](#Indexing_and_Query_Optimization)

### Installation and Setup

The Neo4j Profiler is enabled by default in Neo4j Desktop and Neo4j Aura. For Neo4j server installations, profiling is generally enabled, but it’s crucial to verify. To enable profiling globally, edit the `neo4j.conf` file (location varies depending on your installation) and ensure the `db_profiling_enabled` property is set to `true`. For example:

```
db_profiling_enabled=true
```

Restart the Neo4j server after making this change. Profiling can also be enabled for individual queries using the `PROFILE` keyword within the Cypher query itself.

### Basic Profiling with the `PROFILE` Keyword

The simplest way to start profiling is by prefixing your Cypher query with the `PROFILE` keyword. This will execute the query and display a detailed profiling report within the Neo4j Browser.

**Example:**

```cypher
PROFILE MATCH (n:Person {name: 'Alice'}) RETURN n
```

This query will execute and the results panel in Neo4j Browser will be replaced with a profiling report. This report will show the time spent in each stage of execution, the number of nodes and relationships scanned, and the query plan.

### Analyzing the Profiling Report

The profiling report is structured to provide a hierarchical view of query execution. Key sections include:

* **Query Plan:** A visual representation of the query’s execution path. Clicking on individual nodes in the plan will highlight the corresponding stage in the details panel.
* **Stages:** A breakdown of the query into distinct stages, each with associated timings and statistics.
* **Scan Statistics:** Detailed information about node and relationship scans, including the number of records examined.
* **Memory Usage:** Information on memory allocation during query execution.

Let’s consider a more complex example to demonstrate profiling in greater detail. Suppose we have a graph with `Person`, `Movie`, and `ACTED_IN` relationship types.

```cypher
// Sample Graph Setup (execute these queries in Neo4j Browser)
CREATE (a:Person {name: 'Alice'})
CREATE (b:Person {name: 'Bob'})
CREATE (c:Person {name: 'Charlie'})
CREATE (m1:Movie {title: 'Movie1'})
CREATE (m2:Movie {title: 'Movie2'})
CREATE (m3:Movie {title: 'Movie3'})

CREATE (a)-[:ACTED_IN]->(m1)
CREATE (a)-[:ACTED_IN]->(m2)
CREATE (b)-[:ACTED_IN]->(m1)
CREATE (c)-[:ACTED_IN]->(m3)
```

Now, let’s profile a query retrieving movies acted in by Alice, sorted by title:

```cypher
PROFILE MATCH (a:Person {name: 'Alice'})-[:ACTED_IN]->(m:Movie)
RETURN m.title
ORDER BY m.title
```

The profiling report for this query will reveal crucial information:

* **Node Lookup (Person):** The time taken to find the ‘Alice’ node. If this is consistently high, consider adding an index on the `name` property of the `Person` node.
* **Relationship Scan (ACTED\_IN):** The time taken to traverse the `ACTED_IN` relationships from ‘Alice’. This might suggest a problem if the graph has many relationships emanating from Alice.
* **Sorting:** The time spent sorting the results. Sorting on indexed properties is generally faster. If `m.title` is not indexed, consider creating one: `CREATE INDEX ON :Movie(title)`.
* **Scan Statistics**: This section will detail the number of nodes/relationships scanned during each stage. A large number indicates inefficiency and a potential area for optimization.

### Advanced Profiling with Plugins and APIs

Neo4j’s profiling capabilities extend beyond the basic `PROFILE` keyword. Plugins and APIs provide more granular control and automation.

* **APOC Plugin:** The APOC (Awesome Procedures On Cypher) plugin provides procedures that can be used to capture and analyze query profiles programmatically. This is particularly useful for automated performance monitoring and testing.

  ```cypher
  // Example using APOC to capture profiling data
  CALL apoc.profile.run(
      'MATCH (n:Person {name: "Alice"})-[:ACTED_IN]->(m:Movie) RETURN m.title ORDER BY m.title',
      {profile: true}
  ) YIELD value
  RETURN value
  ```

  This call executes the query and returns a JSON document containing detailed profiling information. The `value` variable will contain a detailed JSON report similar to the one displayed in the browser, but structured for programmatic access.
* **Neo4j Driver API:** The Neo4j driver for various programming languages (e.g., Java, [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), Node.js) allows you to retrieve profiling information as part of the query result. The specific API calls depend on the driver being used.

### Indexing and Query Optimization

The Profiler often highlights the need for indexes. Let’s illustrate creating an index and observing its effect. Using the example graph and query from before:

```cypher
// Create index on Movie.title
CREATE INDEX ON :Movie(title)
```

Now run the original `PROFILE` query again:

```cypher
PROFILE MATCH (a:Person {name: 'Alice'})-[:ACTED_IN]->(m:Movie)
RETURN m.title
ORDER BY m.title
```

Compare the profiling reports. The "Sorting" stage should now be significantly faster due to the index on `m.title`. The overall query execution time should also be reduced.

The Neo4j Profiler provides the data necessary for informed decisions about query optimization. Understanding and utilizing its features is fundamental to building high-performance graph applications.

Dive deeper into Neo4j’s performance tuning capabilities by exploring the official Neo4j documentation.
