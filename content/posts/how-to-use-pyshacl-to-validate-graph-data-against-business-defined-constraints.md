---
title: "How-to use pySHACL to validate graph data against business-defined constraints"
date: 2026-01-10T12:00:43-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-pySHACL-to-validate-graph-data-against-business-defined-constraints-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-pySHACL-to-validate-graph-data-against-business-defined-constraints-1024x512.jpg"
slug: "how-to-use-pyshacl-to-validate-graph-data-against-business-defined-constraints"
---
Ensuring data quality in knowledge graphs is crucial for reliable applications, but how can you systematically enforce complex rules? pySHACL provides a powerful solution for validating graph data against constraints defined using the SHACL (Shapes and Constraints Language), allowing businesses to embed their rules directly into the validation process.

SHACL is a W3C standard that offers a declarative way to express constraints on RDF data. These constraints, represented as "shapes," define expected patterns, data types, and relationships within the graph, and pySHACL allows you to execute these shapes against your data to identify inconsistencies.

**Installation**

To begin using pySHACL, you’ll need to install it using pip:

```bash
pip install pyshacl
```

**Defining SHACL Shapes**

Let’s illustrate with a practical example. Imagine a knowledge graph representing books, with properties for title, author, publication year, and ISBN. We want to define some constraints to ensure data integrity.

```python
from rdflib import Graph
from pyshacl import SHACLValidator, validate

# Define the SHACL shape
shacl_graph = Graph()
shacl_graph.parse(
    """
    @prefix sh: <http://www.w3.org/ns/shacl#> .
    @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix ex: <http://example.org/> .

    ex:BookShape a sh:Shape ;
      sh:target ex:Book ;
      sh:property [
        sh:property ex:title ;
        sh:hasValue "string"
      ] ;
      sh:property [
        sh:property ex:author ;
        sh:hasValue "string"
      ] ;
      sh:property [
        sh:property ex:publicationYear ;
        sh:hasValue "integer"
      ] ;
      sh:property [
        sh:property ex:isbn ;
        sh:hasValue "string"
      ] .
    """
)
```

This SHACL definition specifies a shape named `BookShape` targeting resources of type `ex:Book`. It then asserts that the `title`, `author`, and `isbn` properties must have string values, and `publicationYear` must be an integer.

**Creating RDF Data**

Now, let’s create some sample RDF data to validate. This data will include both conforming and non-conforming instances.

```python
# Create a graph to hold the RDF data
rdf_graph = Graph()
rdf_graph.parse(
    """
    @prefix ex: <http://example.org/> .

    ex:book1 a ex:Book ;
      ex:title "The Lord of the Rings" ;
      ex:author "J.R.R. Tolkien" ;
      ex:publicationYear 1954 ;
      ex:isbn "978-0618260293" .

    ex:book2 a ex:Book ;
      ex:title "Pride and Prejudice" ;
      ex:author "Jane Austen" ;
      ex:publicationYear 1813 ;
      ex:isbn "978-0141439518" .

    ex:book3 a ex:Book ;
      ex:title 123 ;
      ex:author "Unknown" ;
      ex:publicationYear 2000 ;
      ex:isbn "invalid" .
    """
)
```

Here, we define three books. `ex:book3` deliberately violates the SHACL constraints (title is not a string).

**Validation**

Next, we use pySHACL to validate the RDF data against the SHACL shape.

```python
# Create a SHACL validator
validator = SHACLValidator(shacl_graph)

# Validate the graph
validation_results = validator.validate(rdf_graph)

# Print the results
print(validation_results)
```

The `validate` method returns a `ValidationResult` object. This object contains information about the validation process, including any errors encountered. The print statement will display these results, highlighting the violation by `ex:book3`.

**Analyzing Validation Results**

To programmatically analyze the validation results, you can iterate through the errors:

```python
# Iterate through the validation results
for error in validation_results.errors:
    print(f"Error: {error.message}")
    print(f"Node: {error.subject.id()} {error.predicate.id()} {error.object.id()}")
```

This code will print the error message and the affected RDF triple for each validation error.

**Advanced Features**

pySHACL offers more advanced features:

* **Node Shapes:** Constraints applied to individual nodes within a triple.
* **Arc Shapes:** Constraints applied to the relationships (predicates) between nodes.
* **Functional Constraints:** Using SPARQL queries within shapes to define more complex validation rules. For example, ensuring unique ISBNs.
* **Data Typing and Value Constraints:** More granular control over data types and allowed values.
* **Disjoint Shapes:** Defining shapes that should not overlap.

**Effectiveness**

This approach enhances data quality by providing automated, rule-based validation. By formally defining constraints in SHACL, inconsistencies can be detected early in the data lifecycle. This leads to more reliable and trustworthy knowledge graphs for downstream applications.

Explore the SHACL documentation and experiment with pySHACL to solidify your understanding and tailor validations to your specific knowledge graph needs.
