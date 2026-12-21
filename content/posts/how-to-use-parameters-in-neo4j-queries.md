---
title: "How to use parameters in Neo4j queries"
date: 2026-01-14T21:13:04-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-parameters-in-Neo4j-queries-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-parameters-in-Neo4j-queries-1024x512.jpg"
slug: "how-to-use-parameters-in-neo4j-queries"
---
Neo4j’s query language, Cypher, becomes significantly more powerful when you leverage parameters, enabling dynamic and secure data retrieval. Parameters allow you to pass values into your Cypher queries, separating data from the query structure itself. This separation not only enhances security by preventing Cypher injection attacks but also improves query performance and readability.

Parameters are essentially variables that you define and then use within your Cypher query. Instead of directly embedding values within the query string, you bind these values to parameter symbols, which are then replaced during query execution. This technique is crucial for building flexible and maintainable graph applications.

No specific installation steps are required, as parameter usage is a core feature of Cypher supported by Neo4j. You simply need to ensure you’re using a Cypher driver (e.g., for [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), Java, JavaScript) that allows you to pass parameters with your queries. The exact syntax for parameter passing will vary depending on the driver you are using, but the underlying Cypher query remains consistent.

Let’s explore how to utilize parameters with detailed examples. We will assume a simple graph model containing `Person` nodes with properties `name` and `age`, and `Movie` nodes with a property `title`.

**1. Basic Parameter Usage**

The simplest case involves passing a single value as a parameter. Let’s retrieve all people named "Alice".

```cypher
MATCH (p:Person {name: $name})
RETURN p
```

In Python using the Neo4j driver, this would look like:

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password" # Replace with your password

driver = GraphDatabase.driver(uri, auth=(username, password))

def get_people_named_alice(driver):
    with driver.session() as session:
        result = session.run(
            "MATCH (p:Person {name: $name}) RETURN p",
            name="Alice"
        )
        for record in result:
            print(record["p"])

get_people_named_alice(driver)
driver.close()
```

Here, `$name` is the parameter symbol, and `"Alice"` is the value passed to it. The driver automatically handles escaping and quoting the value, preventing potential injection vulnerabilities.

**2. Multiple Parameters**

You can use multiple parameters in a single query. Suppose we want to find all people named `$name` who are older than `$age`.

```cypher
MATCH (p:Person {name: $name, age: $age})
RETURN p
```

Python example:

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"  # Replace with your password

driver = GraphDatabase.driver(uri, auth=(username, password))

def get_people_by_name_and_age(driver, name, age):
    with driver.session() as session:
        result = session.run(
            "MATCH (p:Person {name: $name, age: $age}) RETURN p",
            name=name,
            age=age
        )
        for record in result:
            print(record["p"])

get_people_by_name_and_age(driver, "Bob", 30)

driver.close()
```

This demonstrates how multiple parameters can be passed, each mapped to a symbol within the query.

**3. Parameters in `WHERE` Clauses**

Parameters are frequently used within the `WHERE` clause for more complex filtering. Let’s find all movies with titles containing `$substring`.

```cypher
MATCH (m:Movie)
WHERE m.title CONTAINS $substring
RETURN m
```

Python example:

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"  # Replace with your password

driver = GraphDatabase.driver(uri, auth=(username, password))

def get_movies_containing_substring(driver, substring):
    with driver.session() as session:
        result = session.run(
            "MATCH (m:Movie) WHERE m.title CONTAINS $substring RETURN m",
            substring=substring
        )
        for record in result:
            print(record["m"])

get_movies_containing_substring(driver, "Star")

driver.close()
```

**4. Parameters with Relationships**

Parameters are also effective when working with relationships. Let’s find all movies that a person with name `$name` acted in.

```cypher
MATCH (p:Person {name: $name})-[:ACTED_IN]->(m:Movie)
RETURN m
```

Python Example:

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password" # Replace with your password

driver = GraphDatabase.driver(uri, auth=(username, password))

def get_movies_acted_in_by_person(driver, name):
    with driver.session() as session:
        result = session.run(
            "MATCH (p:Person {name: $name})-[:ACTED_IN]->(m:Movie) RETURN m",
            name=name
        )
        for record in result:
            print(record["m"])

get_movies_acted_in_by_person(driver, "Alice")

driver.close()
```

**5. Using Parameters with `ORDER BY`**

Parameters can be incorporated into sorting operations. Find all people ordered by age in descending order using the `$sortOrder` parameter.

```cypher
MATCH (p:Person)
RETURN p
ORDER BY p.age DESC, $sortOrder
```

Python Example:

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"  # Replace with your password

driver = GraphDatabase.driver(uri, auth=(username, password))

def get_people_ordered_by_age(driver, sort_order):
    with driver.session() as session:
        result = session.run(
            "MATCH (p:Person) RETURN p ORDER BY p.age DESC, $sortOrder",
            sort_order=sort_order
        )
        for record in result:
            print(record["p"])

get_people_ordered_by_age(driver, "DESC")

driver.close()
```

**Benefits of Using Parameters:**

* **Security:** Prevents Cypher injection attacks.
* **Performance:** Allows Neo4j to cache and reuse query plans.
* **Readability:** Improves query clarity and maintainability.
* **Type Safety:** Some drivers provide type checking for parameters.

Experiment with different parameter types and combinations to fully harness the flexibility and power of Cypher queries.

Explore the advanced features of Cypher and Neo4j to optimize your graph database applications.
