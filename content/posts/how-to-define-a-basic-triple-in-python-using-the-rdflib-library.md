---
title: "How-to define a basic triple in Python using the rdflib library"
date: 2026-01-10T12:00:52-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-define-a-basic-triple-in-Python-using-the-rdflib-library-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-define-a-basic-triple-in-Python-using-the-rdflib-library-1024x512.jpg"
slug: "how-to-define-a-basic-triple-in-python-using-the-rdflib-library"
---
Introducing a foundational concept in semantic web technologies – defining a basic triple in [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) using the `rdflib` library, which unlocks the potential to represent knowledge in a machine-readable format. Triples are the fundamental building blocks of RDF (Resource Description Framework), enabling the construction of knowledge graphs that can be queried and reasoned upon. A triple consists of a subject, a predicate, and an object, representing a relationship between two resources.

Before we delve into the code, ensure that the `rdflib` library is installed. If you haven’t already, you can install it using pip:

```bash
pip install rdflib
```

Now, let’s create a basic triple. The following Python code demonstrates how to define a triple using `rdflib`:

```python
# Import the rdflib library
import rdflib

# Create a new graph
graph = rdflib.Graph()

# Define the subject, predicate, and object
subject = rdflib.URIRef("http://example.org/resource1")
predicate = rdflib.URIRef("http://example.org/relationship")
object_ = rdflib.URIRef("http://example.org/resource2")  # Renamed 'object' to 'object_' to avoid shadowing the built-in 'object' function.

# Add the triple to the graph
graph.add((subject, predicate, object_))

# Print the graph's contents (optional, for verification)
for s, p, o in graph:
    print(f"Subject: {s} | Predicate: {p} | Object: {o}")

# You can serialize the graph to various formats (e.g., Turtle, XML, JSON-LD)
# For example, to serialize to Turtle:
# graph.serialize(destination="example.ttl", format="turtle")
```

**Explanation:**

1. **Import `rdflib`:** This line imports the necessary library for working with RDF graphs.
2. **Create a graph:** `rdflib.Graph()` creates an empty RDF graph, which will store our triples.
3. **Define Subject, Predicate, and Object:**
   * `rdflib.URIRef()` is used to create Uniform Resource Identifiers (URIs), which uniquely identify resources. Subjects and predicates are typically URIs.
   * The subject represents the resource we’re describing.
   * The predicate represents the relationship or property.
   * The object represents the value or another resource related to the subject. Objects can be URIs or literals (strings, numbers, dates, etc.).
4. **Add the triple:** `graph.add((subject, predicate, object_))` adds the defined triple to the graph. The triple is represented as a tuple of three elements: subject, predicate, and object.
5. **Print the graph (optional):** The `for` loop iterates through the triples in the graph and prints them. This is helpful for verifying that the triple was added correctly.
6. **Serialize the graph (optional):** The `graph.serialize()` method allows you to save the graph to a file in a standard RDF serialization format like Turtle, XML, or JSON-LD. The example shows how to serialize to Turtle format and save it as "example.ttl."

Here’s an example of defining a triple with a literal object:

```python
import rdflib

graph = rdflib.Graph()

subject = rdflib.URIRef("http://example.org/person")
predicate = rdflib.URIRef("http://example.org/name")
object_ = rdflib.Literal("Alice") #Literal object

graph.add((subject, predicate, object_))

for s, p, o in graph:
    print(f"Subject: {s} | Predicate: {p} | Object: {o}")

#graph.serialize(destination="example_literal.ttl", format="turtle")
```

This example demonstrates how to assign a string value to the object part of a triple. `rdflib.Literal()` creates a literal object that can be a string, integer, date, or other datatype.

Defining triples in this manner allows for a structured and unambiguous representation of data. The use of URIs ensures that resources are uniquely identifiable, which is crucial for data integration and interoperability. This approach facilitates automated reasoning and knowledge discovery, empowering applications to derive new insights from interconnected data.

Explore the capabilities of `rdflib` further by experimenting with different serialization formats and complex graph structures.
