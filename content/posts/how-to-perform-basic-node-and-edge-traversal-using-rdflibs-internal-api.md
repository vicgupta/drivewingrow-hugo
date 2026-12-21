---
title: "How-to perform basic node and edge traversal using RDFLib\u2019s internal API"
date: 2026-01-06T18:07:21-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-basic-node-and-edge-traversal-using-RDFLibs-internal-API-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-basic-node-and-edge-traversal-using-RDFLibs-internal-API-1024x512.jpg"
slug: "how-to-perform-basic-node-and-edge-traversal-using-rdflibs-internal-api"
---
RDFLib provides a powerful internal API that grants direct access to the underlying graph structure, enabling fine-grained control over node and edge traversal. Understanding how to leverage this API can significantly enhance your ability to manipulate and analyze RDF data beyond what’s offered by the higher-level query interface.

RDF graphs are fundamentally composed of nodes (representing resources or blank nodes) and edges (representing relationships between nodes, also known as triples). Traversing these nodes and edges programmatically allows you to explore the graph’s connections, identify patterns, and extract specific information, and manipulating the internal API provides a method to achieve that.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Code Implementation](#Code_Implementation)
* [Why this is Effective](#Why_this_is_Effective)

### Installation

If you haven’t already, install RDFLib using pip:

```bash
pip install rdflib
```

### Code Implementation

Let’s illustrate how to perform basic node and edge traversal using RDFLib’s internal API. We’ll start by creating a simple graph and then explore techniques to access and iterate through its nodes and edges.

```python
from rdflib import Graph, Literal, Namespace, URIRef
from rdflib.namespace import RDF, RDFS

# Define a namespace
EX = Namespace("http://example.org/")

# Create a graph
g = Graph()

# Add some triples
subject = URIRef(EX["Alice"])
predicate = URIRef(RDFS.label)
object_ = Literal("Alice Wonderland")
g.add((subject, predicate, object_))

object2 = URIRef(EX["Bob"])
predicate2 = URIRef(RDFS.label)
object2_ = Literal("Bob The Builder")
g.add((object2, predicate2, object2_))

edge = URIRef(EX["knows"])
g.add((subject, edge, object2))

# Accessing Nodes (Resources)

# Iterate through all nodes in the graph
print("Iterating through all nodes:")
for node in g.nodes():
    print(node)

# Accessing Edges (Triples)

# Iterate through all triples (edges) in the graph
print("\nIterating through all triples:")
for s, p, o in g:
    print(f"Subject: {s}, Predicate: {p}, Object: {o}")

# Accessing specific edges connected to a node

print("\nEdges connected to Alice:")
for s, p, o in g.triples((subject, None, None)):
    print(f"Subject: {s}, Predicate: {p}, Object: {o}")

#Accessing successors/neighbors of a node
print("\nSuccessors of Alice:")
for o in g.neighbors(subject, predicate=edge):
    print(o)

# Accessing predecessors of a node
print("\nPredecessors of Bob:")
for s in g.predecessors(object2, predicate=edge):
    print(s)

# Traversing Edges based on predicate
print("\nEdges with RDFS:label predicate:")
for s, p, o in g.triples((None, RDFS.label, None)):
    print(f"Subject: {s}, Predicate: {p}, Object: {o}")
```

The code constructs a simple RDF graph and demonstrates how to use `g.nodes()`, `g`, `g.triples()`, `g.neighbors()` and `g.predecessors()` to traverse it. These methods provide granular control over the traversal process, enabling access to specific nodes or edges based on various criteria. The `neighbors()` method allows you to find nodes connected by a specific predicate, while predecessors gives the nodes that connect to a given node with a particular predicate.

### Why this is Effective

This direct API access offers a level of control not achievable with SPARQL queries. It allows for customized graph processing logic tailored to specific needs. Furthermore, this approach can be more performant for certain graph manipulations compared to repeated SPARQL queries.

Explore the possibilities and experiment with RDFLib’s internal API to unlock deeper insights from your RDF data.
