---
title: "How-to perform basic reasoning to infer new facts from existing graph relationships"
date: 2026-01-06T18:07:15-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-basic-reasoning-to-infer-new-facts-from-existing-graph-relationships-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-basic-reasoning-to-infer-new-facts-from-existing-graph-relationships-1024x512.jpg"
slug: "how-to-perform-basic-reasoning-to-infer-new-facts-from-existing-graph-relationships"
---
Graphs, with their nodes and edges, hold a surprising power to reveal hidden truths if you know how to look. Graph databases and knowledge graphs are increasingly used to represent complex relationships, and the ability to infer new facts from these relationships is crucial for extracting valuable insights. Reasoning over graphs involves applying logical rules to existing relationships to deduce new connections that weren’t explicitly stored.

The core idea behind reasoning in graphs is to leverage the relationships between entities to generate new knowledge. Given a graph where nodes represent entities and edges represent relationships, we can define rules that, when applied, create new edges or nodes, thereby expanding the graph with inferred information. This process allows us to discover implicit connections and build a more complete picture of the data.

No installation is required as this demonstration utilizes [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) and the `networkx` library which is readily available. Ensure Python is installed on your system; `networkx` can then be installed using pip: `pip install networkx`.

Here’s a Python example using `networkx` to illustrate basic reasoning:

```python
import networkx as nx

# Create a simple graph
graph = nx.Graph()

# Add nodes representing entities
graph.add_node("Alice")
graph.add_node("Bob")
graph.add_node("Charlie")
graph.add_node("David")

# Add edges representing relationships (e.g., "knows")
graph.add_edge("Alice", "Bob", relation="knows")
graph.add_edge("Bob", "Charlie", relation="knows")
graph.add_edge("Charlie", "David", relation="knows")

# Define a reasoning rule: If A knows B and B knows C, then A indirectly knows C
def infer_indirect_knows(graph):
    """
    Infers indirect 'knows' relationships based on a simple transitive rule.
    """
    for source in graph.nodes():
        for target in graph.nodes():
            if source != target:
                # Check if there's a path of length 2 (A -> B -> C) representing "knows" relationships
                try:
                    path = nx.shortest_path(graph, source=source, target=target)
                    if len(path) == 3:
                        # Verify that the edges along the path have the 'knows' relation
                        relation1 = graph.get_edge_data(path[0], path[1], relation="relation")
                        relation2 = graph.get_edge_data(path[1], path[2], relation="relation")
                        if relation1 and relation2 and relation1['relation'] == 'knows' and relation2['relation'] == 'knows':
                            # If the path exists and all edges are 'knows', add a direct 'knows' relationship
                            if not graph.has_edge(source, target):
                                graph.add_edge(source, target, relation="indirectly knows")
                except nx.NetworkXNoPath:
                    pass # No path found, skip

# Apply the reasoning rule
infer_indirect_knows(graph)

# Print the graph's edges to see the inferred relationships
for u, v, data in graph.edges(data=True):
    print(f"({u}, {v}, {data})")

# Example of a more complex rule (e.g., if A is parent of B and B is parent of C, then A is grandparent of C)
def infer_grandparent(graph):
    """
    Infers 'grandparent' relationships based on a 'parent' relationship.
    """
    for source in graph.nodes():
        for target in graph.nodes():
            if source != target:
                try:
                    path = nx.shortest_path(graph, source=source, target=target)
                    if len(path) == 3:
                        relation1 = graph.get_edge_data(path[0], path[1], relation="relation")
                        relation2 = graph.get_edge_data(path[1], path[2], relation="relation")
                        if relation1 and relation2 and relation1['relation'] == 'parent' and relation2['relation'] == 'parent':
                            if not graph.has_edge(source, target):
                                graph.add_edge(source, target, relation="grandparent")
                except nx.NetworkXNoPath:
                    pass

# Add parent relationships for grandparent inference example
graph.add_edge("Alice", "Bob", relation="parent")
graph.add_edge("Bob", "Charlie", relation="parent")

# Apply the grandparent inference rule
infer_grandparent(graph)

# Print the graph's edges to see the inferred relationships
for u, v, data in graph.edges(data=True):
    print(f"({u}, {v}, {data})")
```

The reasoning rules are simple yet effective for extracting implicit connections. By defining logical rules, we enable the graph to automatically derive new facts, expanding our knowledge. This approach also improves the overall accuracy and completeness of the knowledge graph.

Explore the possibilities of defining your own reasoning rules to uncover deeper insights within your graph data.
