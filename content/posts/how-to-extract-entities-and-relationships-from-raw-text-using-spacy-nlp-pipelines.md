---
title: "How-to extract entities and relationships from raw text using spaCy NLP pipelines"
date: 2026-01-10T12:00:50-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-extract-entities-and-relationships-from-raw-text-using-spaCy-NLP-pipelines-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-extract-entities-and-relationships-from-raw-text-using-spaCy-NLP-pipelines-1024x512.jpg"
slug: "how-to-extract-entities-and-relationships-from-raw-text-using-spacy-nlp-pipelines"
---
Unlocking the hidden meaning within raw text can be a game-changer for data analysis and knowledge discovery. Natural Language Processing (NLP) offers powerful tools to achieve this, and extracting entities and relationships is a core component of understanding textual data. This process involves identifying key elements (entities) and how they connect (relationships) within a given text, transforming unstructured data into structured information.

Entity and relationship extraction is a key task in NLP that allows us to move beyond simply understanding individual words to understanding the meaning and connections within a text. By identifying entities like people, organizations, and locations, and then defining the relationships between them (e.g., "works for," "located in"), we can build a knowledge graph or structured database from unstructured text. This facilitates advanced analytics, question answering, and knowledge discovery.

To begin, you’ll need to install spaCy. The following command will install spaCy and the English language model:

```bash
pip install spacy
python -m spacy download en_core_web_sm
```

Let’s now dive into the code. This example demonstrates entity recognition and dependency parsing to infer relationships.

```python
import spacy

# Load the English language model
nlp = spacy.load("en_core_web_sm")

def extract_entities_and_relationships(text):
    """
    Extracts entities and relationships from a given text using spaCy.

    Args:
        text (str): The input text.

    Returns:
        tuple: A tuple containing a list of entities and a list of relationships.
    """

    doc = nlp(text)

    # Extract entities
    entities = [(ent.text, ent.label_) for ent in doc.ents]

    # Extract relationships based on dependency parsing
    relationships = []
    for token in doc:
        if token.dep_ == "nsubj" and token.head.pos_ == "VERB":
            subject = token.text
            verb = token.head.text
            object_ = None
            for child in token.head.children:
                if child.dep_ == "dobj":
                    object_ = child.text
                    break
            if object_:
                relationships.append((subject, verb, object_))

    return entities, relationships

# Example text
text = "Elon Musk is the CEO of Tesla.  He was born in Pretoria, South Africa. Tesla manufactures electric vehicles."

# Extract entities and relationships
entities, relationships = extract_entities_and_relationships(text)

# Print the results
print("Entities:", entities)
print("Relationships:", relationships)
```

In this code, we first load the `en_core_web_sm` spaCy model. The `extract_entities_and_relationships` function processes the text, identifies entities using `doc.ents`, and then utilizes dependency parsing to find subject-verb-object relationships. The dependency parsing identifies the grammatical relationships between words, allowing us to infer connections between entities.

This approach is effective because spaCy’s pre-trained models provide accurate entity recognition. Dependency parsing allows us to capture relationships based on grammatical structure. Combining these techniques enables a structured understanding of the text, paving the way for knowledge extraction.

Explore spaCy’s documentation to experiment with different models and customize relationship extraction rules for your specific use case.
