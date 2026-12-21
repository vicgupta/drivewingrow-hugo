---
title: "How to create a basic GraphRAG knowledge graph from documents"
date: 2026-01-09T19:45:47-05:00
author: "Vic Gupta"
categories:
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-basic-GraphRAG-knowledge-graph-from-documents-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-basic-GraphRAG-knowledge-graph-from-documents-1024x512.jpg"
slug: "how-to-create-a-basic-graphrag-knowledge-graph-from-documents"
---
Ever wondered how to unlock the hidden relationships within your documents and transform them into a powerful, interconnected knowledge base? Knowledge graphs offer a structured way to represent information, enabling richer insights and more effective reasoning compared to traditional text-based methods. This post will guide you through building a basic GraphRAG (Graph-Retrieval Augmented Generation) knowledge graph directly from your document collection, leveraging the power of [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) and readily available libraries.

Knowledge graphs are essentially networks of entities (nodes) and the relationships between them (edges). Representing information in this manner moves beyond simple keyword searches, allowing for queries based on connections and context—essential for advanced understanding and retrieval.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Code Implementation](#Code_Implementation)
* [Graph Exploration (Simple Query):](#Graph_Exploration_Simple_Query)
* [Why This Is Effective](#Why_This_Is_Effective)

### Installation

Before we dive into the code, ensure you have the necessary libraries installed. You can install them using pip:

```bash
pip install langchain chromadb sentence-transformers
```

These libraries will provide the core functionality for text splitting, embedding generation, and graph construction. `chromadb` will be used for vector storage and `sentence-transformers` for creating semantic embeddings.

### Code Implementation

Let’s walk through creating a basic GraphRAG knowledge graph. We’ll start with a simple document and progressively build the graph.

**1. Document Preparation:**

First, we need a document. For this example, we will use a short text snippet. In a real-world scenario, you would load this from a file or a larger corpus.

```python
document = """
Albert Einstein was born in Ulm, Germany, on March 14, 1879. He developed the theory of relativity, one of the two pillars of modern physics.  The other pillar is quantum mechanics. Einstein received the Nobel Prize in Physics in 1921 for his explanation of the photoelectric effect.  He emigrated to the United States in 1933 due to the rise of Nazism.
"""
```

**2. Text Splitting:**

Large documents need to be broken down into smaller chunks for efficient processing and embedding. Langchain provides a convenient `RecursiveCharacterTextSplitter` for this purpose.

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(chunk_size=200, chunk_overlap=20)
texts = text_splitter.split_text(document)

print(f"Number of chunks: {len(texts)}")
```

This code splits the document into chunks of 200 characters with an overlap of 20 characters, creating smaller, manageable units of text.

**3. Embedding Generation:**

Next, we generate embeddings for each chunk. Embeddings are numerical representations of text that capture their semantic meaning. We’ll use a sentence transformer model for this.

```python
from langchain.embeddings import SentenceTransformerEmbeddings

embeddings = SentenceTransformerEmbeddings(model_name="all-MiniLM-L6-v2")
```

This selects the `all-MiniLM-L6-v2` model, a relatively small and fast sentence transformer.

**4. Creating the Knowledge Graph (Nodes and Relationships):**

Now we construct the knowledge graph. This example shows a rudimentary relationship extraction. In a real-world application, more sophisticated relationship extraction techniques (e.g., Named Entity Recognition, Relation Extraction models) would be employed. For this demonstration, we’ll identify potential entities and relationships based on keywords.

```python
import re

def extract_entities_and_relationships(text):
    """
    Rudimentary entity and relationship extraction.  Replace with a more sophisticated approach.
    """
    entities = []
    relationships = []

    # Simple pattern to find "X was born in Y"
    born_pattern = r"(\w+) was born in (\w+)"
    born_matches = re.findall(born_pattern, text)
    for person, place in born_matches:
        entities.append({"entity": person, "type": "person"})
        entities.append({"entity": place, "type": "place"})
        relationships.append((person, "born_in", place))

    # Simple pattern to find "X developed Y"
    developed_pattern = r"(\w+) developed (\w+)"
    developed_matches = re.findall(developed_pattern, text)
    for person, theory in developed_matches:
        entities.append({"entity": person, "type": "person"})
        entities.append({"entity": theory, "type": "theory"})
        relationships.append((person, "developed", theory))

    return entities, relationships

entities_and_relationships = []
for text in texts:
    entities, relationships = extract_entities_and_relationships(text)
    entities_and_relationships.extend(entities)
    entities_and_relationships.extend(relationships)

# Remove duplicates
unique_entities = []
unique_relationships = []
seen_entities = set()
seen_relationships = set()

for entity in entities_and_relationships:
    if isinstance(entity, dict):
        entity_tuple = (entity['entity'], entity['type'])
        if entity_tuple not in seen_entities:
            unique_entities.append(entity)
            seen_entities.add(entity_tuple)
    else:
        relationship_tuple = entity
        if relationship_tuple not in seen_relationships:
            unique_relationships.append(entity)
            seen_relationships.add(relationship_tuple)

print("Unique Entities:", unique_entities)
print("Unique Relationships:", unique_relationships)
```

This function performs a basic extraction. It identifies entities and relationships based on regular expressions. A more robust solution would involve advanced NLP techniques like NER and Relation Extraction.

**5. Storing in ChromaDB (Vector Database):**

We’ll now store the text chunks and their associated entities and relationships in ChromaDB. ChromaDB allows for efficient similarity search based on embeddings.

```python
import chromadb

client = chromadb.PersistentClient(path="my_knowledge_graph")
collection = client.get_or_create_collection(name="my_graph")

# Add documents to ChromaDB
collection.add(
    documents=texts,
    ids=[str(i) for i in range(len(texts))],
    metadatas=[{"entity": entity['entity'] if isinstance(entity, dict) else None} for entity in entities_and_relationships], # store entities as metadata
)

print(f"Documents added to ChromaDB. Total documents: {collection.count()}")
```

This code adds the text chunks and metadata to ChromaDB, making them searchable. The `ids` field provides unique identifiers for each document, and the `metadatas` field stores information about the entities found in each document.

### Graph Exploration (Simple Query):

We can now perform simple queries to explore the graph.

```python
query = "Einstein"
results = collection.query(
    query_texts=[query],
    n_results=3,
    where={"entity": "Einstein"}  # Filter results by entity
)

print(results)
```

This code searches ChromaDB for documents related to "Einstein" and retrieves the top 3 results, filtered to only include those mentioning the entity "Einstein." The `where` clause is crucial for filtering the results.

### Why This Is Effective

This approach allows for more nuanced information retrieval than traditional keyword search. By leveraging embeddings and a graph structure, the system can understand the context and relationships between concepts. This enables more accurate and relevant answers to complex questions.

GraphRAGs allow for the integration of external knowledge and a more flexible retrieval process. They represent a significant step towards more intelligent and human-like interaction with information systems.

To further refine your knowledge graph, explore advanced relationship extraction techniques and consider integrating more sophisticated query capabilities.
