---
title: "How-to use Pandas to map structured CSV data into a Knowledge Graph format"
date: 2026-01-06T18:07:20-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-Pandas-to-map-structured-CSV-data-into-a-Knowledge-Graph-format-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-Pandas-to-map-structured-CSV-data-into-a-Knowledge-Graph-format-1024x512.jpg"
slug: "how-to-use-pandas-to-map-structured-csv-data-into-a-knowledge-graph-format"
---
The seamless transformation of tabular data into a knowledge graph can unlock profound insights and connections previously hidden within. Knowledge graphs represent information as entities, relationships, and attributes, offering a flexible and powerful way to model complex domains. This allows for advanced querying, reasoning, and data integration capabilities, surpassing the limitations of traditional relational databases in certain scenarios.

To effectively leverage this capability, this post will demonstrate how to use the Pandas library in [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) to map structured CSV data into a Knowledge Graph format. Pandas provides robust data manipulation capabilities, making it an ideal tool for extracting and structuring data from CSV files, which are then formatted for Knowledge Graph construction. The resulting structure facilitates the creation of a graph representation suitable for graph databases or other knowledge representation systems.

**Installation**

To get started, ensure you have Pandas installed. If not, you can install it using pip:

```bash
pip install pandas
```

**Code Implementation**

Let’s assume we have a CSV file named `data.csv` containing information about movies, actors, and directors. The CSV has the following columns: `movie_title`, `actor`, `director`.

```csv
movie_title,actor,director
The Shawshank Redemption,Tim Robbins,Frank Darabont
The Godfather,Marlon Brando,Francis Ford Coppola
The Dark Knight,Christian Bale,Christopher Nolan
```

Here’s a Python script using Pandas to transform this CSV data into a format suitable for a knowledge graph, represented as a list of dictionaries, where each dictionary represents a relationship (or "edge").

```python
import pandas as pd

# Load the CSV data into a Pandas DataFrame
df = pd.read_csv("data.csv")

# Initialize an empty list to store the knowledge graph edges
knowledge_graph = []

# Iterate through the DataFrame rows
for index, row in df.iterrows():
    movie_title = row['movie_title']
    actor = row['actor']
    director = row['director']

    # Create edges representing the relationships
    edge1 = {
        "subject": movie_title,
        "predicate": "ACTED_IN",
        "object": actor
    }
    edge2 = {
        "subject": movie_title,
        "predicate": "DIRECTED_BY",
        "object": director
    }

    # Append the edges to the knowledge graph list
    knowledge_graph.append(edge1)
    knowledge_graph.append(edge2)

# Print the resulting knowledge graph
print(knowledge_graph)
```

**Explanation:**

1. **Import Pandas:** Imports the Pandas library for data manipulation.
2. **Load CSV:** Reads the CSV file into a Pandas DataFrame.
3. **Initialize Knowledge Graph:** Creates an empty list to hold the knowledge graph edges.
4. **Iterate through Rows:** Loops through each row of the DataFrame.
5. **Extract Data:** Extracts the `movie_title`, `actor`, and `director` from each row.
6. **Create Edges:** Constructs dictionaries representing the relationships between entities. The dictionaries have three keys: "subject" (the origin of the relationship), "predicate" (the type of relationship), and "object" (the destination of the relationship). For instance, `edge1` defines that an actor "ACTED\_IN" a movie.
7. **Append to Knowledge Graph:** Appends the created edges to the `knowledge_graph` list.
8. **Print Knowledge Graph:** Prints the final `knowledge_graph` list, which contains the structured data in a format ready for ingestion into a graph database.

**Output:**

The script will produce the following output:

```
[{'subject': 'The Shawshank Redemption', 'predicate': 'ACTED_IN', 'object': 'Tim Robbins'}, {'subject': 'The Shawshank Redemption', 'predicate': 'DIRECTED_BY', 'object': 'Frank Darabont'}, {'subject': 'The Godfather', 'predicate': 'ACTED_IN', 'object': 'Marlon Brando'}, {'subject': 'The Godfather', 'predicate': 'DIRECTED_BY', 'object': 'Francis Ford Coppola'}, {'subject': 'The Dark Knight', 'predicate': 'ACTED_IN', 'object': 'Christian Bale'}, {'subject': 'The Dark Knight', 'predicate': 'DIRECTED_BY', 'object': 'Christopher Nolan'}]
```

**Why This is Effective**

This method simplifies the conversion of structured data into a knowledge graph representation, providing a clear and understandable format. Pandas’ data manipulation capabilities enable efficient processing of CSV data and easy extraction of relationships. The resulting knowledge graph format facilitates seamless integration with various graph databases and knowledge representation tools.

Explore more complex data structures and relationship types to expand your knowledge graph’s representation capabilities.
