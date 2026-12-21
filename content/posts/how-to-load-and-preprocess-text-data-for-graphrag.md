---
title: "How to load and preprocess text data for GraphRAG"
date: 2026-01-09T19:45:48-05:00
author: "Vic Gupta"
categories:
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-load-and-preprocess-text-data-for-GraphRAG-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-load-and-preprocess-text-data-for-GraphRAG-1024x512.jpg"
slug: "how-to-load-and-preprocess-text-data-for-graphrag"
---
GraphRAG leverages the power of graph databases to enhance Retrieval-Augmented Generation (RAG) systems, enabling more nuanced and contextually rich responses. GraphRAG moves beyond traditional RAG by incorporating relationships between data points, allowing the model to consider a broader range of information when generating answers. This post details how to effectively load and preprocess text data to be used within a GraphRAG pipeline.

To build a GraphRAG system, your text data needs to be transformed into a graph structure where nodes represent text chunks and edges represent relationships between them. This process involves chunking your text, creating node embeddings, and defining how to connect those nodes based on semantic similarity or other defined relationships.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Data Loading and Chunking](#Data_Loading_and_Chunking)
* [Embedding Generation](#Embedding_Generation)
* [Graph Construction](#Graph_Construction)
* [Why This Is Effective](#Why_This_Is_Effective)

### Installation

Before proceeding, ensure you have the necessary libraries installed. This example uses `langchain`, `chromadb`, `sentence-transformers`, and `networkx`.

```bash
pip install langchain chromadb sentence-transformers networkx
```

### Data Loading and Chunking

The first step is to load your text data. For this example, let’s assume you have a plain text file named `data.txt`.

```python
from langchain.document_loaders import TextLoader
import os

# Load the text data
loader = TextLoader("data.txt")
documents = loader.load()

# Print the first document to inspect
print(documents[0].page_content)
```

Next, we need to chunk these documents into smaller, more manageable pieces. Langchain provides various chunking strategies. We’ll use `CharacterTextSplitter` for this purpose.

```python
from langchain.text_splitter import CharacterTextSplitter

# Split the documents into chunks
text_splitter = CharacterTextSplitter(chunk_size=1000, chunk_overlap=0)
chunks = text_splitter.split_documents(documents)

print(f"Number of chunks: {len(chunks)}")
print(chunks[0].page_content[:100]) # Print the first 100 characters of the first chunk
```

### Embedding Generation

Now, we generate embeddings for each text chunk. Embeddings are vector representations of text that capture their semantic meaning. `sentence-transformers` is used here for embedding generation.

```python
from langchain.embeddings import HuggingFaceEmbeddings

# Initialize embeddings
embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")

# Example: Get the embedding for the first chunk
first_chunk_embedding = embeddings.embed_documents([chunks[0].page_content])[0]
print(f"Embedding dimensions: {len(first_chunk_embedding)}")
```

### Graph Construction

This is the core of GraphRAG. We’ll use `chromadb` to store the embeddings and build a graph based on the similarity between them. The process involves storing the chunks and their embeddings in a Chroma vectorstore and then building a graph based on similarity scores.

```python
import chromadb
from chromadb.utils import embedding_functions

# Initialize ChromaDB
chroma_client = chromadb.PersistentClient(path="graphrag_db")  # Specify a path for persistence

# Create a collection
collection_name = "my_collection"
if collection_name not in chroma_client.list_collections():
    collection = chroma_client.create_collection(
        name=collection_name,
        embedding_function=embedding_functions.SentenceTransformerEmbedding
    )
else:
    collection = chroma_client.get_collection(name=collection_name)

# Add documents and embeddings to ChromaDB
ids = [str(i) for i in range(len(chunks))]
collection.add(
    documents=[chunk.page_content for chunk in chunks],
    embeddings=[embeddings.embed_documents([chunk.page_content])[0] for chunk in chunks],
    ids=ids
)

# Query ChromaDB for similar documents
query = chunks[0].page_content
results = collection.query(
    query_texts=[query],
    n_results=5  # Retrieve top 5 most similar chunks
)

print(results)
```

The code above creates a ChromaDB collection, adds the text chunks and their embeddings, and then queries the collection to find the 5 most similar chunks to the first chunk. This similarity is based on the cosine similarity between the embedding vectors.

To explicitly build the graph using `networkx`, you’d iterate through the similar chunks and create edges connecting them. This example shows how to create edges connecting chunks based on similarity scores derived from the ChromaDB query.

```python
import networkx as nx

# Create a graph
graph = nx.Graph()

# Add nodes to the graph
for i in range(len(chunks)):
    graph.add_node(str(i))

# Add edges based on similarity
query = chunks[0].page_content
results = collection.query(
    query_texts=[query],
    n_results=5
)

similar_ids = results['ids'][0]  # Get IDs of similar chunks

for i in range(len(chunks)):
    for similar_id in similar_ids:
        if str(i) != similar_id:
            # Calculate the similarity score (chromadb provides this)
            similarity_score = results['distances'][0][results['ids'][0].index(similar_id)]
            graph.add_edge(str(i), similar_id, weight=-similarity_score) # Weight is negative so higher similarity is lower weight

# Print graph information
print(f"Number of nodes: {graph.number_of_nodes()}")
print(f"Number of edges: {graph.number_of_edges()}")

# You can then visualize the graph (requires matplotlib)
# import matplotlib.pyplot as plt
# nx.draw(graph, with_labels=True)
# plt.show()
```

### Why This Is Effective

GraphRAG’s graph structure allows for richer contextual understanding. By explicitly representing relationships between text chunks, the model can access more relevant information. This leads to more accurate and nuanced responses compared to traditional RAG approaches.

To further refine your GraphRAG system, explore different similarity metrics and graph construction strategies.
