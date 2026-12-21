---
title: "How-to write and execute your first SPARQL SELECT query within a Python script"
date: 2026-01-06T18:07:20-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-write-and-execute-your-first-SPARQL-SELECT-query-within-a-Python-script-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-write-and-execute-your-first-SPARQL-SELECT-query-within-a-Python-script-1024x512.jpg"
slug: "how-to-write-and-execute-your-first-sparql-select-query-within-a-python-script"
---
Unlocking the power of structured data often involves querying knowledge graphs, and SPARQL is the standard query language for doing just that. SPARQL (SPARQL Protocol and RDF Query Language) allows you to retrieve and manipulate data stored in Resource Description Framework (RDF) format, a standard model for data on the Web. It functions much like SQL for relational databases, enabling you to specify the data you want to extract and how you want it organized.

To interact with SPARQL endpoints from [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), you’ll need a library to handle the communication and parsing of results. The `rdflib` library is a popular and robust choice for working with RDF data and SPARQL queries in Python. Let’s walk through the installation and execution of a basic `SELECT` query.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Code Implementation](#Code_Implementation)
* [Advanced Example: Binding Values](#Advanced_Example_Binding_Values)
* [Why This Approach is Effective](#Why_This_Approach_is_Effective)

### Installation

First, install `rdflib` using pip:

```bash
pip install rdflib
```

### Code Implementation

Here’s a Python script demonstrating how to write and execute a SPARQL `SELECT` query against a public endpoint (DBpedia). We’ll retrieve the names of the first 10 cities in the world.

```python
from rdflib import Graph, Namespace, Literal
from rdflib.query import Query
from rdflib.plugins.sparql import prepareDataset, updateLiteral

# Define the SPARQL endpoint URL
SPARQL_ENDPOINT = "https://dbpedia.org/sparql"

# Define a Namespace (optional, but good practice for clarity)
EX = Namespace("http://example.org/")

# Create a Graph object
graph = Graph()

# Construct the SPARQL query
query = """
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbr: <http://dbpedia.org/resource/>

SELECT ?cityLabel
WHERE {
  ?city a dbo:City .
  ?city rdfs:label ?cityLabel .
  FILTER (LANG(?cityLabel) = 'en')
}
LIMIT 10
"""

# Execute the query
results = graph.query(query, endpoint=SPARQL_ENDPOINT)

# Process the results
for row in results:
    city_label = row.cityLabel
    print(f"City: {city_label}")
```

**Explanation:**

1. **Import Libraries:** The code begins by importing necessary modules from `rdflib`. `Graph` is used to represent and manipulate RDF data, `Query` is used to structure the SPARQL query, and `prepareDataset` and `updateLiteral` are helpful for more complex queries.
2. **Define Endpoint and Namespace:** `SPARQL_ENDPOINT` stores the URL of the SPARQL endpoint you wish to query. Using Namespaces like `dbo` and `dbr` (Dublin Core and DBpedia Resource, respectively) improves query readability and avoids long URIs.
3. **Create a Graph Object:** The `graph = Graph()` line creates an instance of the `Graph` class, which will be used to execute the query and manage the results.
4. **Construct the SPARQL Query:** The `query` variable holds the SPARQL query string.
   * `PREFIX` declarations define shortcuts for commonly used namespaces.
   * `SELECT ?cityLabel` specifies that we want to retrieve the value bound to the variable `?cityLabel`.
   * `WHERE` clause defines the patterns to match against the RDF data. `?city a dbo:City .` means "find entities `?city` that are instances of the `dbo:City` class." `?city rdfs:label ?cityLabel .` means "find the `rdfs:label` (name) of the city and bind it to `?cityLabel`."
   * `FILTER (LANG(?cityLabel) = 'en')` ensures that we only retrieve labels in the English language.
   * `LIMIT 10` restricts the results to the first 10 matches.
5. **Execute the Query:** The `graph.query(query, endpoint=SPARQL_ENDPOINT)` line executes the SPARQL query against the specified endpoint. The results are returned as an iterator of `Bound` objects.
6. **Process Results:** The code then iterates through the results. For each row in the result set, `row.cityLabel` retrieves the value bound to the `?cityLabel` variable, which is then printed to the console.

### Advanced Example: Binding Values

SPARQL’s power extends to passing values into your query as parameters. This is useful for dynamic queries and improves security by preventing SQL/SPARQL injection.

```python
from rdflib import Graph, Namespace, Literal
from rdflib.query import Query
from rdflib.plugins.sparql import prepareDataset, updateLiteral

# Define the SPARQL endpoint URL
SPARQL_ENDPOINT = "https://dbpedia.org/sparql"

# Define a Namespace (optional, but good practice for clarity)
EX = Namespace("http://example.org/")

# Create a Graph object
graph = Graph()

# Define the value for the parameter
city_name = "Berlin"

# Construct the SPARQL query with a parameter
query = f"""
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbr: <http://dbpedia.org/resource/>

SELECT ?cityLabel
WHERE {
  VALUES ?cityName {{ "{city_name}" }}
  ?city a dbo:City .
  ?city rdfs:label ?cityLabel .
  FILTER (LANG(?cityLabel) = 'en')
  FILTER (?cityLabel = ?cityName)
}
"""

# Execute the query
results = graph.query(query, endpoint=SPARQL_ENDPOINT)

# Process the results
for row in results:
    city_label = row.cityLabel
    print(f"City: {city_label}")
```

**Explanation of Advanced Example:**

The query now uses `VALUES ?cityName {{ "{city_name}" }}`. This binds the value of the `city_name` variable to the variable `?cityName` within the SPARQL query. The `FILTER (?cityLabel = ?cityName)` clause then filters the results to only include cities whose labels match the provided city name. This demonstrates how to parameterize your SPARQL queries for more flexible and secure data retrieval.

### Why This Approach is Effective

This approach leverages the power of SPARQL for structured data querying, providing a standardized method for retrieving information from RDF datasets. Using `rdflib` simplifies the interaction with SPARQL endpoints, abstracting away the low-level communication details. Parameterized queries ensure security and flexibility for dynamically retrieving data based on varying conditions.

Explore different SPARQL endpoints and experiment with complex queries to further expand your knowledge graph querying capabilities.
