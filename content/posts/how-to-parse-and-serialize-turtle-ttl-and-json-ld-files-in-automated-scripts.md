---
title: "How-to parse and serialize Turtle ttl and JSON-LD files in automated scripts"
date: 2026-01-10T12:00:51-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-parse-and-serialize-Turtle-ttl-and-JSON-LD-files-in-automated-scripts-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-parse-and-serialize-Turtle-ttl-and-JSON-LD-files-in-automated-scripts-1024x512.jpg"
slug: "how-to-parse-and-serialize-turtle-ttl-and-json-ld-files-in-automated-scripts"
---
Unlocking the power of structured data often involves grappling with complex serialization formats – but what if you could effortlessly manipulate them within your automated scripts? Turtle (TTL) and JSON-LD are common formats for representing semantic data, often used in knowledge graphs and linked data applications, and understanding how to programmatically parse and serialize them is crucial for many data-driven tasks. This post will guide you through parsing and serializing Turtle TTL and JSON-LD files using [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), providing a detailed understanding of the process.

Turtle (Terse RDF Triple Language) and JSON-LD (JSON for Linked Data) provide ways to represent Resource Description Framework (RDF) data, which is a standard model for data on the Web. Turtle is a textual representation, while JSON-LD is a JSON-based format that can embed RDF vocabularies and links, allowing for more complex data relationships. The ability to parse and serialize these formats enables automated data extraction, transformation, and integration within your scripts.

**Installation**

To work with Turtle and JSON-LD in Python, you’ll need the `rdflib` library. It’s the most popular and feature-rich library for RDF manipulation. Install it using pip:

```bash
pip install rdflib
```

**Parsing Turtle TTL Files**

Let’s start by parsing a Turtle TTL file. Assume you have a file named `data.ttl` with the following content:

```turtle
@prefix ex: <http://example.org/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

ex:person1 rdf:type ex:Person .
ex:person1 ex:name "Alice" .
ex:person1 ex:age 30 .

ex:person2 rdf:type ex:Person .
ex:person2 ex:name "Bob" .
ex:person2 ex:age 25 .
```

Here’s a Python script to parse this file:

```python
from rdflib import Graph, Namespace, Literal

# Create a Graph object
graph = Graph()

# Read the Turtle file
try:
    graph.parse("data.ttl")
except IOError:
    print("Error: Could not open data.ttl")
    exit()

# Define a namespace (optional, but good practice)
ex = Namespace("http://example.org/")
graph.namespace = ex

# Query the graph
for subject, predicate, object in graph:
    if predicate == rdf.type and subject == ex.person1:
        print(f"Person 1 type: {object}")
    if predicate == ex.name and subject == ex.person1:
        print(f"Person 1 name: {object}")
    if predicate == ex.age and subject == ex.person1:
        print(f"Person 1 age: {object}")
    if predicate == rdf.type and subject == ex.person2:
        print(f"Person 2 type: {object}")
    if predicate == ex.name and subject == ex.person2:
        print(f"Person 2 name: {object}")
    if predicate == ex.age and subject == ex.person2:
        print(f"Person 2 age: {object}")

# Print the number of triples in the graph
print(f"Number of triples in the graph: {len(graph)}")
```

This script first initializes an `rdflib.Graph` object. Then, it attempts to parse the `data.ttl` file. An IOError exception is handled to ensure graceful error management if the file is inaccessible. The code then iterates through the triples in the graph, printing specific information based on the subject, predicate, and object. The `namespace` attribute is set. Finally, the number of triples is printed.

**Serializing Turtle TTL Files**

Now, let’s serialize a graph into a Turtle file. First, create a `Graph` object, add some triples to it, and then serialize it to a file:

```python
from rdflib import Graph, Namespace, Literal
from rdflib import RDF, RDFS

# Create a Graph object
graph = Graph()

# Define a namespace
ex = Namespace("http://example.org/")

# Add triples to the graph
graph.add(RDF.type, ex.Person, ex.Alice)
graph.add(ex.name, ex.Alice, Literal("Alice"))
graph.add(ex.age, ex.Alice, Literal(30))
graph.add(RDF.type, ex.Person, ex.Bob)
graph.add(ex.name, ex.Bob, Literal("Bob"))
graph.add(ex.age, ex.Bob, Literal(25))

# Serialize the graph to a Turtle file
try:
    graph.serialize(destination="serialized_data.ttl", format="turtle")
    print("Graph serialized to serialized_data.ttl")
except IOError:
    print("Error: Could not write to serialized_data.ttl")
```

This script creates a new graph, adds some triples related to people (Alice and Bob), and then serializes it to a file named `serialized_data.ttl` in Turtle format. The `try-except` block handles potential write errors.

**Parsing JSON-LD Files**

JSON-LD provides a more structured and extensible way to represent RDF data, often embedding vocabularies and contexts. Consider a `data.jsonld` file with the following content:

```jsonld
{
  "@context": {
    "ex": "http://example.org/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "name": "ex:name",
    "age": "ex:age"
  },
  "@graph": [
    {
      "@id": "ex:person1",
      "@type": "ex:Person",
      "name": "Alice",
      "age": 30
    },
    {
      "@id": "ex:person2",
      "@type": "ex:Person",
      "name": "Bob",
      "age": 25
    }
  ]
}
```

Here’s how you can parse this JSON-LD file:

```python
import json
from rdflib import Graph

# Load the JSON-LD data
try:
    with open("data.jsonld", "r") as f:
        data = json.load(f)
except FileNotFoundError:
    print("Error: Could not open data.jsonld")
    exit()
except json.JSONDecodeError:
    print("Error: Invalid JSON-LD format in data.jsonld")
    exit()

# Create a Graph object
graph = Graph()

# Process the @graph array
for node in data.get("@graph", []):
    subject = node.get("@id")
    if subject:
        predicate = node.get("@type")
        if predicate:
            graph.add((subject, RDF.type, predicate))
        for key, value in node.items():
            if key not in ("@id", "@type"):
                graph.add((subject, Namespace("http://example.org/").name if key == "name" else Namespace("http://example.org/").age, value))

# Print the graph
for subject, predicate, object in graph:
    print(f"Subject: {subject}, Predicate: {predicate}, Object: {object}")
```

This code loads the JSON-LD data from the file, then iterates through the nodes in the `@graph` array. It extracts the subject, predicate, and object from each node and adds them as triples to the `rdflib.Graph` object. Error handling is included for file access and JSON decoding.

**Serializing JSON-LD Files**

To serialize a graph to JSON-LD, you’ll first need to convert it into a JSON-LD compatible dictionary structure.

```python
import json
from rdflib import Graph

# Create a Graph object
graph = Graph()

# Add triples to the graph
graph.add(RDF.type, Namespace("http://example.org/").person1, Namespace("http://example.org/").Person)
graph.add(Namespace("http://example.org/").name, Namespace("http://example.org/").person1, "Alice")
graph.add(Namespace("http://example.org/").age, Namespace("http://example.org/").person1, 30)
graph.add(RDF.type, Namespace("http://example.org/").person2, Namespace("http://example.org/").Person)
graph.add(Namespace("http://example.org/").name, Namespace("http://example.org/").person2, "Bob")
graph.add(Namespace("http://example.org/").age, Namespace("http://example.org/").person2, 25)

# Convert the graph to a JSON-LD dictionary
jsonld_data = {
    "@context": {
        "ex": "http://example.org/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "name": "ex:name",
        "age": "ex:age"
    },
    "@graph": []
}

for subject, predicate, object in graph:
    jsonld_data["@graph"].append({
        "@id": str(subject),
        "@type": str(predicate),
        "name": str(object) if predicate == Namespace("http://example.org/").name else object,
        "age": int(object) if predicate == Namespace("http://example.org/").age else object
    })

# Serialize the JSON-LD data to a file
try:
    with open("serialized_data.jsonld", "w") as f:
        json.dump(jsonld_data, f, indent=2)
    print("Graph serialized to serialized_data.jsonld")
except IOError:
    print("Error: Could not write to serialized_data.jsonld")
```

This script builds the JSON-LD structure manually, iterating through the triples and converting them into the required dictionary format. The data is then serialized to a file named `serialized_data.jsonld`.

Parsing and serializing Turtle and JSON-LD files allows for structured data handling within automated processes. The `rdflib` library provides the necessary tools for manipulating RDF data. Consistent data formats facilitate interoperability and efficient data exchange.

Explore the possibilities of semantic web technologies by experimenting with different RDF datasets and complex serialization scenarios.
