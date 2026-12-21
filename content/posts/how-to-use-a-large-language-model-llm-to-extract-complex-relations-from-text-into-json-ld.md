---
title: "How-to use a Large Language Model LLM to extract complex relations from text into JSON-LD"
date: 2026-01-06T18:07:15-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-a-Large-Language-Model-LLM-to-extract-complex-relations-from-text-into-JSON-LD-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-a-Large-Language-Model-LLM-to-extract-complex-relations-from-text-into-JSON-LD-1024x512.jpg"
slug: "how-to-use-a-large-language-model-llm-to-extract-complex-relations-from-text-into-json-ld"
---
Imagine transforming unstructured text into structured data with the precision of a database query – it’s now possible with Large Language Models ([LLMs](https://www.drivewingrow.com/11-large-language-model-capabilities-every-business-must-have/)). JSON-LD (JSON for Linking Data) provides a standardized way to represent data on the Web, enabling machines to understand relationships and meaning, and leveraging LLMs to extract these relations is a powerful combination. This post will guide you through the process of using an LLM to extract complex relationships from text and represent them in JSON-LD format.

The core idea is to leverage the reasoning capabilities of an LLM to identify entities and the relationships between them within a text passage. Once these relationships are identified, we can then structure them into JSON-LD, where each entity becomes a node and the relationship becomes a property connecting them, facilitating interoperability and semantic understanding.

**Installation**

Before we begin, ensure you have the necessary libraries installed. This example uses [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) and the `langchain` library for interacting with LLMs and `rdflib` for constructing and manipulating JSON-LD. Install them using pip:

```bash
pip install langchain openai rdflib
```

You will also need an OpenAI API key. Set it as an environment variable:

```bash
export OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
```

**Code Implementation**

Let’s outline the process with a practical example. Assume we have the following text:

```text
"Albert Einstein was born in Ulm, Germany, on March 14, 1879. He developed the theory of relativity and is considered one of the most influential physicists of the 20th century.  Einstein married Mileva Marić in 1903, and they had three children."
```

We want to extract relationships like "born in", "developed", "married", and "has child".

```python
import os
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from rdflib import Graph, Literal, URIRef
from rdflib.namespace import RDF, RDFS, XSD

# Initialize the OpenAI LLM
os.environ["OPENAI_API_KEY"] = "YOUR_OPENAI_API_KEY" # Replace with your actual API key
llm = OpenAI(temperature=0.0)  # Lower temperature for more deterministic results

# Define the text to extract relations from
text = "Albert Einstein was born in Ulm, Germany, on March 14, 1879. He developed the theory of relativity and is considered one of the most influential physicists of the 20th century.  Einstein married Mileva Marić in 1903, and they had three children."

# Create a prompt template for the LLM
prompt_template = """
You are a knowledge extraction expert. Given the following text, extract the entities and relationships in a JSON format.
The JSON should have the following keys:
- entities: A list of entities found in the text.
- relationships: A list of relationships found in the text, where each relationship is a dictionary with keys 'subject', 'predicate', and 'object'.

Text: {text}

JSON:
"""

prompt = PromptTemplate(template=prompt_template, input_variables=["text"])

# Generate the JSON output using the LLM
prompt_response = llm(prompt.format(text=text))

print("LLM Generated JSON:\n", prompt_response)

import json
try:
    json_output = json.loads(prompt_response)
except json.JSONDecodeError as e:
    print(f"Error decoding JSON: {e}")
    json_output = {"entities": [], "relationships": []}  # Handle invalid JSON

# Create an RDF graph
graph = Graph()

# Define namespaces
graph.bind("rdf", RDF)
graph.bind("rdfs", RDFS)
graph.bind("xsd", XSD)

# Extract entities and relationships from the JSON output
entities = json_output.get("entities", [])
relationships = json_output.get("relationships", [])

# Helper function to create URIs
def create_uri(name):
    return URIRef(f"http://example.org/{name.lower().replace(' ', '_')}")

# Add entities as nodes to the graph
for entity in entities:
    entity_uri = create_uri(entity)
    graph.add((entity_uri, RDF.type, RDFS.Resource))  # Use Resource for generic nodes

# Add relationships as triples to the graph
for relationship in relationships:
    subject = relationship["subject"]
    predicate = relationship["predicate"]
    object_ = relationship["object"]

    subject_uri = create_uri(subject)
    object_uri = create_uri(object_)

    graph.add((subject_uri, predicate, object_uri))

# Serialize the graph to JSON-LD
json_ld = graph.serialize(format="json-ld").decode("utf-8")

print("\nJSON-LD:\n", json_ld)
```

**Explanation**

1. **LLM Interaction:** We use Langchain’s `OpenAI` class to interact with the OpenAI LLM. A prompt template guides the LLM to extract entities and relationships and structure the output as a JSON.
2. **JSON Parsing:** The LLM’s output, which is a string, is parsed into a Python dictionary using `json.loads`. Error handling is included to gracefully manage potential parsing failures.
3. **RDF Graph Creation:** `rdflib` is employed to build an RDF graph, which serves as the foundation for the JSON-LD representation. Namespaces are bound for standard RDF vocabularies.
4. **URI Generation:** A helper function `create_uri` generates unique resource identifiers (URIs) for each entity. This ensures that each entity is uniquely identified within the graph.
5. **Node and Relationship Creation:** The code iterates through the extracted entities and relationships. Entities are added as nodes to the graph, and relationships are added as triples connecting the nodes.
6. **JSON-LD Serialization:** Finally, the RDF graph is serialized into JSON-LD format using `graph.serialize(format="json-ld")`.

**Why This is Effective**

This method allows for the automation of knowledge extraction from unstructured text. LLMs bring powerful reasoning capabilities to identify complex relationships, which are then transformed into a structured, machine-readable format. JSON-LD provides a standardized way to represent data, enhancing interoperability and semantic understanding across different systems.

Explore the potential of LLMs by experimenting with different texts and prompt engineering to refine the extraction process.
