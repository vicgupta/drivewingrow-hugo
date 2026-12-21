---
title: "How to customize entity extraction prompts in GraphRAG"
date: 2026-01-09T19:45:44-05:00
author: "Vic Gupta"
categories:
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-customize-entity-extraction-prompts-in-GraphRAG-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-customize-entity-extraction-prompts-in-GraphRAG-1024x512.jpg"
slug: "how-to-customize-entity-extraction-prompts-in-graphrag"
---
GraphRAG allows you to leverage knowledge graphs to enhance retrieval-augmented generation, but its power truly shines when you tailor the entity extraction process to your specific domain. Fine-tuning these prompts can drastically improve the accuracy and relevance of the entities extracted from your documents, directly impacting the quality of the generated responses.

Entity extraction is the process of identifying and classifying named entities within text, such as people, organizations, locations, dates, and more. GraphRAG utilizes prompts to guide a language model in identifying these entities, which are then used to construct a subgraph representing the relevant knowledge. Customizing these prompts provides granular control over what constitutes an entity and how it should be interpreted within your domain.

There are no specific installation steps beyond having GraphRAG set up and running. The customization focuses on modifying the prompt templates used during entity extraction. We’ll assume you have a working GraphRAG environment and are familiar with its basic functionality.

Let’s consider a scenario where we’re working with a corpus of medical research papers and want to extract specific entities beyond the standard offerings. We want to extract "genes," "diseases," and "treatment protocols," with a specific emphasis on accurately differentiating between synonyms and related concepts.

Here’s how we can customize the entity extraction prompts. The core of customization lies within the `entity_extraction_prompt_template`. Let’s assume your GraphRAG configuration file (`config.yaml` or similar) contains the default template. We’ll modify it.

```yaml
entity_extraction_prompt_template: |
  "Extract the following entities from the text below.  Provide only the entity names, one per line.
  Entities to extract: genes, diseases, treatment protocols.
  
  Specifically, a 'gene' refers to a segment of DNA encoding a protein. A 'disease' is a disorder or condition affecting a human being.
  A 'treatment protocol' is a detailed plan or procedure for treating a specific disease or condition.  Do not include generic terms like 'therapy' or 'intervention' unless explicitly part of a protocol name.

  Text:
  {text}"
```

Now, let’s delve into the [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) code demonstrating how to apply this modified prompt and process the results. This example assumes you’re using a Langchain-based GraphRAG implementation and have the necessary libraries installed (Langchain, GraphRAG, etc.).

```python
from langchain.llms import OpenAI
from graphrag.entity_extraction import extract_entities_from_text

# Initialize the language model (replace with your preferred model and API key)
llm = OpenAI(temperature=0.1, api_key="YOUR_OPENAI_API_KEY") #Using OpenAI for demonstration

# The text to extract entities from.
text = """
The study investigated the role of BRCA1 gene mutations in the development of breast cancer. 
Patients with BRCA1 mutations exhibited a higher incidence of triple-negative breast cancer. 
The treatment protocol involved a combination of chemotherapy and targeted therapy with PARP inhibitors. 
Further research is needed to explore the efficacy of immunotherapy for these patients.
"""

# Define the customized prompt template (same as the YAML content)
prompt_template = """
Extract the following entities from the text below.  Provide only the entity names, one per line.
Entities to extract: genes, diseases, treatment protocols.

Specifically, a 'gene' refers to a segment of DNA encoding a protein. A 'disease' is a disorder or condition affecting a human being.
A 'treatment protocol' is a detailed plan or procedure for treating a specific disease or condition.  Do not include generic terms like 'therapy' or 'intervention' unless explicitly part of a protocol name.

Text:
{text}
"""

# Extract entities using the customized prompt.
extracted_entities = extract_entities_from_text(
    text,
    llm=llm,
    prompt_template=prompt_template
)

# Print the extracted entities.
print(extracted_entities)
# Expected Output (may vary slightly depending on the LLM):
# ['BRCA1', 'breast cancer', 'chemotherapy', 'targeted therapy', 'PARP inhibitors', 'immunotherapy']
```

In a real-world GraphRAG implementation, this `extract_entities_from_text` function would be integrated into your document processing pipeline. The extracted entities would then be used to query the knowledge graph and augment the generation process. You might also want to incorporate a post-processing step to normalize entity names and resolve synonyms.

This approach is effective because it provides explicit instructions to the language model, reducing ambiguity and improving accuracy. Specificity in the prompt definitions helps the model understand the nuances of the domain. By leveraging clear examples and defining what *not* to include, we prevent the extraction of irrelevant or generic terms.

Explore different prompt variations and iterate on your customizations to achieve the desired entity extraction precision.
