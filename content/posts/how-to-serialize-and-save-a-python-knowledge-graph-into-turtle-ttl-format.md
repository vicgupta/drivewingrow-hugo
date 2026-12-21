---
title: "How-to serialize and save a Python knowledge graph into Turtle ttl format"
date: 2026-01-06T18:07:23-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-serialize-and-save-a-Python-knowledge-graph-into-Turtle-ttl-format-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-serialize-and-save-a-Python-knowledge-graph-into-Turtle-ttl-format-1024x512.jpg"
slug: "how-to-serialize-and-save-a-python-knowledge-graph-into-turtle-ttl-format"
---
Knowledge graphs, increasingly vital for representing complex relationships, often require persistence for long-term storage and sharing – but how do you ensure your Python-built graph survives a system reboot? This post will guide you through serializing and saving a [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) knowledge graph into the Turtle TTL format, a standard for representing RDF data.

A knowledge graph is essentially a network of entities and their relationships, providing a structured representation of knowledge. Turtle (Terse RDF Triple Language) is a human-readable text-based format for expressing RDF (Resource Description Framework) triples, making it ideal for storing and exchanging knowledge graph data.

**Installation**

To work with Turtle TTL format in Python, you’ll need to install the `rdflib` library. This library provides functionalities for creating, manipulating, and serializing RDF graphs. Open your terminal or command prompt and execute the following command:

```bash
pip install rdflib
```

**Code Implementation**

Let’s walk through creating a simple knowledge graph, serializing it, and saving it to a Turtle TTL file.

```python
from rdflib import Graph, Literal, Namespace, RDF, URIRef
from datetime import datetime

# Define a namespace for your knowledge graph
ns = Namespace("http://example.org/")

# Create a graph object
graph = Graph()

# Define some entities (nodes)
entity1 = URIRef(ns["Alice"])
entity2 = URIRef(ns["Bob"])
entity3 = URIRef(ns["London"])

# Define some literals (data values)
name1 = Literal("Alice Smith")
name2 = Literal("Bob Johnson")
location = Literal("London, UK")

# Create some triples (relationships)
graph.add((entity1, RDF.type, ns["Person"]))
graph.add((entity1, ns["name"], name1))
graph.add((entity2, RDF.type, ns["Person"]))
graph.add((entity2, ns["name"], name2))
graph.add((entity3, RDF.type, ns["City"]))
graph.add((entity3, ns["location"], location))

graph.add((entity1, ns["knows"], entity2))
graph.add((entity1, ns["lives_in"], entity3))

# Serialize the graph to Turtle TTL format
ttl_string = graph.serialize(format="turtle").decode("utf-8")

# Save the graph to a file
filename = "knowledge_graph.ttl"
with open(filename, "w") as f:
    f.write(ttl_string)

print(f"Knowledge graph serialized and saved to {filename}")
```

**Explanation**

1. **Import Libraries:** The code begins by importing the necessary classes from `rdflib`: `Graph`, `Literal`, `Namespace`, `RDF`, and `URIRef`. The `datetime` module isn’t strictly necessary for this example, but it’s commonly used when dealing with timestamps in knowledge graphs.
2. **Define Namespace:** A namespace is defined using `Namespace`. This provides a structured way to create URIs (Uniform Resource Identifiers) for entities and relationships within the knowledge graph. Using namespaces avoids naming conflicts and promotes clarity.
3. **Create Graph:** An empty graph is created using `Graph()`. This graph will hold the RDF triples.
4. **Define Entities and Literals:** `URIRef` creates unique identifiers for entities, while `Literal` creates data values associated with those entities. These elements are then added to the graph using `graph.add()`.
5. **Create Triples:** Triples are the fundamental building blocks of RDF. They consist of a subject, predicate, and object. The code adds triples to the graph, defining the type of each entity (e.g., "Person", "City") and the relationships between them (e.g., "knows", "lives\_in").
6. **Serialize to Turtle TTL:** The `graph.serialize(format="turtle")` method converts the graph into a Turtle TTL string. `.decode("utf-8")` ensures the output is a standard string.
7. **Save to File:** The Turtle TTL string is then written to a file named "knowledge\_graph.ttl" using a `with open()` block to ensure the file is properly closed afterward.

**Why this is Effective**

This method offers a standardized and human-readable format for your knowledge graph. Turtle TTL’s text-based nature allows for easy inspection and modification. The use of `rdflib` simplifies the serialization process, minimizing the code required and maximizing efficiency.

Explore the saved `knowledge_graph.ttl` file to examine the structured representation of your knowledge graph.
