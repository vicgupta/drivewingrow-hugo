---
title: "How-to calculate graph metrics like PageRank and Betweenness Centrality on your data"
date: 2026-01-06T18:07:19-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-calculate-graph-metrics-like-PageRank-and-Betweenness-Centrality-on-your-data-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-calculate-graph-metrics-like-PageRank-and-Betweenness-Centrality-on-your-data-1024x512.jpg"
slug: "how-to-calculate-graph-metrics-like-pagerank-and-betweenness-centrality-on-your-data"
---
Understanding the hidden influence within a network can unlock profound insights, and calculating graph metrics is the key to revealing these connections. Graph metrics offer a quantitative way to analyze the structure and properties of networks, revealing influential nodes and critical pathways. These metrics help to identify key players, understand information flow, and understand the overall organization of a system, making them invaluable in fields ranging from social network analysis to infrastructure planning.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [PageRank Calculation](#PageRank_Calculation)
* [Betweenness Centrality Calculation](#Betweenness_Centrality_Calculation)
* [Conclusion](#Conclusion)

### Installation

To work with graph metrics, we’ll primarily use the NetworkX library in [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/). If you don’t have it installed, you can install it using pip:

```bash
pip install networkx
```

### PageRank Calculation

PageRank, originally developed by Google, assesses a node’s importance based on the quantity and quality of incoming links. It models the web as a directed graph where links represent citations. A page’s PageRank is higher if it receives links from pages with high PageRank, essentially quantifying a "vote of confidence" from other influential nodes.

Here’s how to calculate PageRank using NetworkX:

```python
import networkx as nx

# Create a sample graph
graph = nx.DiGraph()
graph.add_edges_from([
    ('A', 'B'),
    ('A', 'C'),
    ('B', 'C'),
    ('C', 'D'),
    ('D', 'A')
])

# Calculate PageRank
pagerank_scores = nx.pagerank(graph)

# Print the PageRank scores
print("PageRank Scores:")
for node, score in pagerank_scores.items():
    print(f"{node}: {score:.4f}")
```

In this code, `nx.DiGraph()` creates a directed graph. `graph.add_edges_from()` adds the edges, defining the connections between nodes. `nx.pagerank(graph)` calculates the PageRank for each node, and finally, the code iterates through the `pagerank_scores` dictionary to display the result for each node. The `:.4f` format specifier limits the output to four decimal places for readability.

PageRank effectively identifies influential nodes within a network. It prioritizes nodes linked to by other important nodes, reflecting the concept of authority. By quantifying the relative importance of nodes, PageRank facilitates targeted analysis and strategic decision-making.

### Betweenness Centrality Calculation

Betweenness centrality measures the number of times a node lies on the shortest path between two other nodes. Nodes with high betweenness centrality act as critical intermediaries in the network, controlling information flow and potentially wielding significant influence. A high betweenness centrality score indicates a node’s importance in connecting different parts of the network.

Here’s the code for calculating betweenness centrality:

```python
import networkx as nx

# Create a sample graph
graph = nx.Graph()
graph.add_edges_from([
    ('A', 'B'),
    ('A', 'C'),
    ('B', 'D'),
    ('C', 'E'),
    ('D', 'E')
])

# Calculate Betweenness Centrality
betweenness_scores = nx.betweenness_centrality(graph)

# Print the Betweenness Centrality scores
print("\nBetweenness Centrality Scores:")
for node, score in betweenness_scores.items():
    print(f"{node}: {score:.4f}")
```

This code first creates an undirected graph using `nx.Graph()`. The `graph.add_edges_from()` function populates the graph with edges. `nx.betweenness_centrality(graph)` computes the betweenness centrality for each node. The results are printed in a user-friendly format.

Betweenness centrality highlights crucial nodes facilitating network connectivity. It identifies potential bottlenecks or key points for information dissemination. Analyzing betweenness centrality enables understanding of network robustness and influence.

### Conclusion

Calculating graph metrics like PageRank and Betweenness Centrality provides valuable insights into network structure and node importance. Start exploring your data with NetworkX to uncover the hidden patterns within your networks.
