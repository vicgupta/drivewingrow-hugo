---
title: "How-to calculate graph centrality and PageRank to identify influential business entities"
date: 2026-01-10T12:00:42-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-calculate-graph-centrality-and-PageRank-to-identify-influential-business-entities-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-calculate-graph-centrality-and-PageRank-to-identify-influential-business-entities-1024x512.jpg"
slug: "how-to-calculate-graph-centrality-and-pagerank-to-identify-influential-business-entities"
---
Network analysis offers a powerful lens through which to understand the relationships and influence within complex systems. Graph centrality and PageRank are mathematical formalisms that quantify the importance of nodes within a network, revealing the most influential business entities. These algorithms provide insights into who holds sway, who connects key players, and who acts as a central hub for information flow.

Graph centrality and PageRank are algorithms used to determine the relative importance of nodes within a network. Centrality measures assess a node’s position relative to other nodes, while PageRank evaluates a node’s importance based on the quantity and quality of links pointing to it – mirroring how Google ranks web pages. By applying these techniques to business networks, we can identify organizations with substantial influence and leverage this knowledge for strategic decision-making.

**Installation**

To execute the code examples provided, you will need [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) installed on your system. We will utilize the `NetworkX` library for graph manipulation and analysis. Install it using pip:

```bash
pip install networkx
```

**Code Implementation**

Let’s illustrate these concepts with Python and the NetworkX library. We’ll create a sample business network, calculate different centrality measures, and then apply PageRank.

```python
import networkx as nx

# Create a sample business network.  Nodes represent companies, and edges represent collaborations or partnerships.
# Example companies: A, B, C, D, E, F, G, H, I
business_network = nx.Graph()
business_network.add_edges_from([
    ('A', 'B'), ('A', 'C'), ('B', 'C'), ('B', 'D'),
    ('C', 'E'), ('D', 'F'), ('E', 'G'), ('F', 'H'),
    ('G', 'I'), ('H', 'I'), ('A', 'H')
])

# Degree Centrality: Measures the number of connections a node has.
degree_centrality = nx.degree_centrality(business_network)
print("Degree Centrality:", degree_centrality)

# Betweenness Centrality: Measures the number of times a node lies on the shortest path between two other nodes.
betweenness_centrality = nx.betweenness_centrality(business_network)
print("Betweenness Centrality:", betweenness_centrality)

# Closeness Centrality: Measures the average distance from a node to all other nodes in the network.
closeness_centrality = nx.closeness_centrality(business_network)
print("Closeness Centrality:", closeness_centrality)

# Eigenvector Centrality: Measures the influence of a node in the network, based on the influence of its neighbors.
eigenvector_centrality = nx.eigenvector_centrality(business_network)
print("Eigenvector Centrality:", eigenvector_centrality)

# PageRank: Measures the importance of a node based on the quantity and quality of incoming links.
pagerank = nx.pagerank(business_network)
print("PageRank:", pagerank)

# Visualizing the Graph with Centrality Scores (optional - requires matplotlib)
import matplotlib.pyplot as plt

pos = nx.spring_layout(business_network)  # You can experiment with different layout algorithms

# Node sizes proportional to PageRank
node_sizes = [pagerank[node] * 5000 for node in business_network.nodes()]

# Node colors based on a centrality measure (e.g., PageRank)
node_colors = [pagerank[node] for node in business_network.nodes()]

plt.figure(figsize=(10, 8))
nx.draw(business_network, pos, with_labels=True, node_size=node_sizes, node_color=node_colors, cmap=plt.cm.viridis)
plt.title("Business Network with Node Size representing PageRank")
plt.show()
```

The code creates a sample network, calculates and prints the degree, betweenness, closeness, eigenvector centrality, and PageRank for each node. The optional visualization demonstrates how to represent these centrality scores graphically. Note that eigenvector centrality may take longer to compute on large graphs and, in some cases, may not converge.

**Effectiveness**

These analyses reveal the critical nodes within the network, offering a clear understanding of influence. Centrality measures highlight companies acting as information hubs or forming key connections. By identifying these influential entities, businesses can strategically forge partnerships, target marketing campaigns, or understand the flow of information.

Explore your own network data and uncover the hidden connections and influential players within your industry.
