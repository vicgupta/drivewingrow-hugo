---
title: "How to evaluate knowledge graph accuracy and completeness in GraphRAG"
date: 2026-01-09T19:45:37-05:00
author: "Vic Gupta"
categories:
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-evaluate-knowledge-graph-accuracy-and-completeness-in-GraphRAG-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-evaluate-knowledge-graph-accuracy-and-completeness-in-GraphRAG-1024x512.jpg"
slug: "how-to-evaluate-knowledge-graph-accuracy-and-completeness-in-graphrag"
---
Knowledge graphs, increasingly vital in Retrieval-Augmented Generation (RAG) systems, aren’t inherently flawless – their accuracy and completeness directly impact the quality of generated responses. Evaluating these characteristics within a GraphRAG framework is crucial for ensuring reliable and trustworthy outputs.

Knowledge graphs represent information as interconnected entities and relationships, enabling more nuanced and contextually relevant responses compared to traditional RAG. Assessing their quality—accuracy (correctness of information) and completeness (coverage of relevant information)—is paramount to a successful GraphRAG implementation.

No specific installation is required for the evaluation methods described below, as they rely on existing GraphRAG infrastructure and data. However, familiarity with the underlying graph database (e.g., Neo4j, Milvus) and evaluation metrics is assumed.

Table of Contents

[Toggle](#)

* [Assessing Knowledge Graph Accuracy](#Assessing_Knowledge_Graph_Accuracy)
* [Assessing Knowledge Graph Completeness](#Assessing_Knowledge_Graph_Completeness)
* [Why These Methods Are Effective](#Why_These_Methods_Are_Effective)

### Assessing Knowledge Graph Accuracy

Accuracy refers to the correctness of the factual information stored within the knowledge graph. Evaluating this requires a multi-faceted approach, combining automated checks with human validation.

**1. Automated Fact Verification using External Knowledge Sources:**

This method leverages external knowledge bases (e.g., Wikidata, DBpedia) to cross-validate claims made within the knowledge graph. The core idea is to check if the relationships and attributes asserted in your knowledge graph are also confirmed by these reliable sources.

```python
import requests
import json

def verify_fact_with_wikidata(entity_label, relation, value):
    """
    Verifies a fact against Wikidata using SPARQL queries.

    Args:
        entity_label: The label of the entity (e.g., "Albert Einstein").
        relation: The relation to verify (e.g., "P106" for country of citizenship).
        value: The value to verify (e.g., "Germany").

    Returns:
        True if the fact is confirmed by Wikidata, False otherwise.
    """
    sparql_query = f"""
    SELECT ?result
    WHERE {{
      bd:serviceParam bd:lang "en" .
      ?entity rdfs:label "{entity_label}"@en .
      ?entity {relation} ?result .
    }}
    """

    url = "https://query.wikidata.org/sparql"
    try:
        response = requests.get(url, params={"query": sparql_query})
        response.raise_for_status()  # Raise an exception for bad status codes
        data = response.json()

        if data["results"]["bindings"]:
            wikidata_value = data["results"]["bindings"][0]["result"]["value"]
            return wikidata_value == value
        else:
            return False # Fact not found in Wikidata
    except requests.exceptions.RequestException as e:
        print(f"Error querying Wikidata: {e}")
        return False # Assume fact is incorrect in case of error
```

*Example Usage:*

```python
# Assume our KG states: Albert Einstein was a citizen of Germany.
entity_label = "Albert Einstein"
relation = "P106"  # Country of citizenship in Wikidata
value = "Germany"

is_accurate = verify_fact_with_wikidata(entity_label, relation, value)

if is_accurate:
    print(f"Fact '{entity_label} {relation} {value}' is accurate according to Wikidata.")
else:
    print(f"Fact '{entity_label} {relation} {value}' is inaccurate or not found in Wikidata.")
```

**2. Human-in-the-Loop Validation:**

Automated methods are imperfect; human review remains crucial. Implement a workflow where a team of experts manually reviews a sample of facts from the knowledge graph, comparing them against trusted sources and resolving discrepancies. This can be incorporated into a regular audit process.

### Assessing Knowledge Graph Completeness

Completeness measures the extent to which the knowledge graph covers the relevant information domain. It’s not just about having facts, but having *all* the necessary facts for your application.

**1. Coverage Analysis based on Query Logs:**

Analyze the queries users are making against the GraphRAG system. If a query consistently fails to produce a satisfactory response due to missing information, it indicates a gap in the knowledge graph.

```python
from collections import Counter

def analyze_query_log(query_log, knowledge_graph_entities):
    """
    Analyzes a query log to identify potential completeness gaps.

    Args:
        query_log: A list of user queries.
        knowledge_graph_entities: A list of all entities present in the knowledge graph.

    Returns:
        A list of entities that are frequently mentioned in queries but missing from the KG.
    """

    mentioned_entities = []
    for query in query_log:
        # Simple entity extraction (replace with more sophisticated NLP techniques)
        # This is a placeholder; a proper NER model would be needed.
        entities = [word.capitalize() for word in query.split() if word.capitalize() in knowledge_graph_entities or word.capitalize().istitle()]  #Naive entity extraction
        mentioned_entities.extend(entities)

    entity_counts = Counter(mentioned_entities)
    missing_entities = [entity for entity, count in entity_counts.items() if entity not in knowledge_graph_entities and count > 0]

    return missing_entities
```

*Example Usage:*

```python
# Sample Query Log (simulated)
query_log = [
    "What is the capital of France?",
    "Who directed the movie Inception?",
    "Tell me about the history of chocolate",
    "What is the population of Mars?", # Mars isn't in our KG
    "What is the capital of France?"
]

# Assume our KG contains entities like: France, Christopher Nolan, Inception, Chocolate
knowledge_graph_entities = ["France", "Christopher Nolan", "Inception", "Chocolate"]

missing_entities = analyze_query_log(query_log, knowledge_graph_entities)

if missing_entities:
    print("Potential Completeness Gaps:")
    for entity in missing_entities:
        print(f"- {entity}")
else:
    print("No apparent completeness gaps detected in the query log.")
```

**2. Domain Expert Review:**

Engage domain experts to systematically review the knowledge graph against a pre-defined scope of relevant information. They can identify areas where coverage is lacking or where important relationships are missing.

### Why These Methods Are Effective

These evaluation approaches provide a comprehensive understanding of knowledge graph quality. Automated verification ensures factual correctness at scale, while human validation and query log analysis identify critical gaps in coverage. Combining these techniques leads to a more reliable and accurate GraphRAG system.

Explore further how these evaluation methods can be integrated into a continuous improvement pipeline for your GraphRAG application.
