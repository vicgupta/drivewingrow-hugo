---
title: "How to perform graph data science algorithms with Neo4j"
date: 2026-01-14T21:12:48-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-graph-data-science-algorithms-with-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-graph-data-science-algorithms-with-Neo4j-1024x512.jpg"
slug: "how-to-perform-graph-data-science-algorithms-with-neo4j"
---
Graph data science is rapidly transforming how we analyze and extract insights from complex datasets, and Neo4j provides a powerful platform for leveraging this paradigm. Graph databases inherently represent data as nodes and relationships, making them exceptionally suited for graph data science algorithms that uncover patterns and connections that traditional relational databases often miss. This post will explore how to perform graph data science algorithms using Neo4j, detailing the necessary steps and providing illustrative code examples.

Graph data science combines graph theory with machine learning and data mining techniques to analyze the structure and relationships within graph data. By applying algorithms like community detection, pathfinding, and node embeddings, we can identify influential nodes, predict future connections, and gain a deeper understanding of the underlying system being modeled.

**Installation & Setup**

Before diving into the algorithms, ensure you have Neo4j installed and running. You can download it from the official Neo4j website (<https://neo4j.com/download/>). The installation process varies depending on your operating system. Once installed, you can access Neo4j through the Neo4j Browser, which provides a user interface for interacting with the database.

For executing the Cypher code examples, you’ll need access to a Neo4j instance, either local or cloud-based. The Neo4j Desktop application is a convenient way to manage local instances. [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) will be used as the scripting language for interacting with Neo4j. Install the `neo4j` Python driver:

```bash
pip install neo4j
```

**Creating Sample Data**

Let’s start by creating a small graph dataset for demonstration. This dataset represents a simple network of people and their friendships.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"  # Replace with your Neo4j URI
username = "neo4j"
password = "your_password"  # Replace with your Neo4j password

driver = GraphDatabase.driver(uri, auth=(username, password))

def create_sample_graph(driver):
    with driver.session() as session:
        session.run("""
            CREATE (a:Person {name: 'Alice'})
            CREATE (b:Person {name: 'Bob'})
            CREATE (c:Person {name: 'Charlie'})
            CREATE (d:Person {name: 'David'})
            CREATE (e:Person {name: 'Eve'})

            CREATE (a)-[:FRIENDS_WITH]->(b)
            CREATE (a)-[:FRIENDS_WITH]->(c)
            CREATE (b)-[:FRIENDS_WITH]->(d)
            CREATE (c)-[:FRIENDS_WITH]->(e)
            CREATE (d)-[:FRIENDS_WITH]->(e)
        """)

create_sample_graph(driver)
driver.close()
```

**1. Centrality Measures**

Centrality measures identify the most important nodes in a graph. We’ll explore degree centrality, betweenness centrality, and closeness centrality.

* **Degree Centrality:** Measures the number of connections a node has.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def calculate_degree_centrality(driver):
    with driver.session() as session:
        result = session.run("""
            MATCH (n)
            RETURN n.name AS Name, size((n)-[:FRIENDS_WITH]-(n))-1 AS Degree
            ORDER BY Degree DESC
        """)
        for record in result:
            print(f"Name: {record['Name']}, Degree: {record['Degree']}")

calculate_degree_centrality(driver)
driver.close()
```

* **Betweenness Centrality:** Measures how often a node lies on the shortest path between two other nodes.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def calculate_betweenness_centrality(driver):
    with driver.session() as session:
        result = session.run("""
            MATCH p = shortestPath((n)-[:FRIENDS_WITH]-(m))
            WHERE n <> m
            RETURN count(p) AS Betweenness
        """)
        for record in result:
            print(f"Betweenness: {record['Betweenness']}")

calculate_betweenness_centrality(driver)
driver.close()
```

* **Closeness Centrality:** Measures the average distance from a node to all other nodes in the graph.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def calculate_closeness_centrality(driver):
    with driver.session() as session:
        result = session.run("""
            MATCH (n)
            RETURN n.name AS Name, 1/size((n)-[:FRIENDS_WITH]-(n)) AS Closeness
        """)
        for record in result:
            print(f"Name: {record['Name']}, Closeness: {record['Closeness']}")

calculate_closeness_centrality(driver)
driver.close()
```

**2. Community Detection (Louvain Algorithm)**

Community detection algorithms identify groups of nodes that are densely connected within themselves but sparsely connected to other groups. Neo4j provides a plugin for the Louvain algorithm, a popular community detection method.

1. **Install the Algorithm Plugin:** You can install the Louvain algorithm plugin through the Neo4j Plugins configuration. Follow the instructions on the Neo4j documentation page: <https://neo4j.com/labs/louvain/>
2. **Run the Algorithm:**

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def run_louvain_community_detection(driver):
    with driver.session() as session:
        session.run("""
            CALL gds.louvain.run(
                'MATCH (n) RETURN n',
                {
                    'batchSize': 1000,
                    'resolution': 0.5  // Adjust resolution as needed
                }
            )
            YIELD communities, sizes
            RETURN communities, sizes
        """)

run_louvain_community_detection(driver)
driver.close()
```

**3. Node Embeddings (Graph Neural Networks)**

Node embeddings represent nodes as vectors in a low-dimensional space, capturing their structural relationships. Neo4j’s Graph Data Science (GDS) library offers various embedding algorithms. This example demonstrates the DeepWalk algorithm.

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def generate_node_embeddings(driver):
    with driver.session() as session:
        session.run("""
            CALL gds.deepwalk.run(
                'MATCH (n) RETURN n',
                {
                    'batchSize': 1000,
                    'embeddingSize': 16,  // Adjust embedding size as needed
                    'numSimulations': 10,
                    'walkLength': 30,
                    'windowSize': 10
                }
            )
            YIELD embeddings
            EXPORT embeddings AS 'node_embeddings.csv'
        """)

generate_node_embeddings(driver)
driver.close()
```

This generates a CSV file (‘node\_embeddings.csv’) containing the node embeddings.

**Further Exploration**

Neo4j’s GDS library provides many more graph data science algorithms, including pathfinding, link prediction, and graph visualization. Experiment with different algorithms and configurations to extract valuable insights from your graph data.

Explore Neo4j’s Graph Data Science documentation for more advanced techniques and use cases: <https://neo4j.com/graph-data-science/>

Delve deeper into graph algorithms to unlock the hidden patterns and connections within your data.
