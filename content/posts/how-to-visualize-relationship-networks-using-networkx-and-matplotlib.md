---
title: "How-to visualize relationship networks using networkx and Matplotlib"
date: 2026-01-10T12:00:52-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-visualize-relationship-networks-using-networkx-and-Matplotlib-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-visualize-relationship-networks-using-networkx-and-Matplotlib-1024x512.jpg"
slug: "how-to-visualize-relationship-networks-using-networkx-and-matplotlib"
---
Unveiling the hidden connections within data can transform raw information into actionable insights.

Relationship networks, also known as graphs, visually represent entities and their connections, enabling a deeper understanding of complex systems. This post explores how to leverage NetworkX, a powerful [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) library, and Matplotlib for creating and visualizing these networks.

**Installation**

Before we begin, ensure you have NetworkX and Matplotlib installed. Use pip to install them:

```bash
pip install networkx matplotlib
```

**Code Implementation**

Let’s create a simple example demonstrating how to visualize a relationship network. We’ll represent a social network where individuals are nodes and friendships are edges.

```python
import networkx as nx
import matplotlib.pyplot as plt

# Create an empty graph
graph = nx.Graph()

# Add nodes (individuals)
graph.add_nodes_from(["Alice", "Bob", "Charlie", "David", "Eve"])

# Add edges (friendships)
graph.add_edges_from([
    ("Alice", "Bob"),
    ("Alice", "Charlie"),
    ("Bob", "Charlie"),
    ("Bob", "David"),
    ("Charlie", "Eve")
])

# Define node positions using a layout algorithm (spring layout is common)
pos = nx.spring_layout(graph)

# Draw nodes
nx.draw_networkx_nodes(graph, pos, node_size=700, node_color="skyblue")

# Draw edges
nx.draw_networkx_edges(graph, pos, width=2, edge_color="gray")

# Draw node labels
nx.draw_networkx_labels(graph, pos, font_size=12, font_family="sans-serif")

# Customize the plot
plt.axis("off")  # Turn off the axis
plt.title("Social Network Visualization")
plt.show()
```

**Explanation:**

1. **Import Libraries:** We import `networkx` for graph manipulation and `matplotlib.pyplot` for plotting.
2. **Create Graph:** An empty graph object `graph` is initialized using `nx.Graph()`. This signifies an undirected graph, which is appropriate for representing friendships.
3. **Add Nodes:** `graph.add_nodes_from()` adds the individuals ("Alice", "Bob", "Charlie", "David", "Eve") as nodes to the graph.
4. **Add Edges:** `graph.add_edges_from()` defines the friendships. Each tuple in the list represents an edge connecting two nodes. For example, `("Alice", "Bob")` indicates that Alice and Bob are friends.
5. **Layout Algorithm:** `nx.spring_layout(graph)` calculates the positions of the nodes in the visualization. The spring layout algorithm attempts to arrange the nodes in a way that minimizes edge crossings and spreads them out evenly. Other layouts, such as `nx.circular_layout`, `nx.random_layout`, or `nx.shell_layout`, can be used to explore different visual representations.
6. **Drawing Components:** The code then uses `nx.draw_networkx_nodes`, `nx.draw_networkx_edges`, and `nx.draw_networkx_labels` to draw the nodes, edges, and labels, respectively. Arguments like `node_size`, `node_color`, `width`, `edge_color`, and `font_size` are used to customize the appearance.
7. **Plot Customization:** `plt.axis("off")` removes the axes from the plot, and `plt.title()` adds a title. `plt.show()` displays the visualization.

**Advanced Customization**

The basic example above can be significantly extended to create more complex and informative visualizations. Here are a few examples:

* **Node Attributes:** You can assign attributes to nodes (e.g., age, gender, importance) and use them to vary node size, color, or shape.

```python
import networkx as nx
import matplotlib.pyplot as plt

graph = nx.Graph()
graph.add_nodes_from(["Alice", "Bob", "Charlie", "David", "Eve"],
                     attr={'age': [25, 30, 22, 28, 35]})

graph.add_edges_from([
    ("Alice", "Bob"),
    ("Alice", "Charlie"),
    ("Bob", "Charlie"),
    ("Bob", "David"),
    ("Charlie", "Eve")
])

pos = nx.spring_layout(graph)

# Scale node size by age
node_sizes = [v['age'] * 50 for v in graph.nodes(data=True)]
nx.draw_networkx_nodes(graph, pos, node_size=node_sizes, node_color="skyblue")
nx.draw_networkx_edges(graph, pos, width=2, edge_color="gray")
nx.draw_networkx_labels(graph, pos, font_size=12, font_family="sans-serif")
plt.axis("off")
plt.title("Social Network Visualization with Age")
plt.show()
```

* **Edge Attributes:** Assign attributes to edges (e.g., weight representing strength of connection) to vary edge thickness or color.

```python
import networkx as nx
import matplotlib.pyplot as plt

graph = nx.Graph()
graph.add_nodes_from(["Alice", "Bob", "Charlie", "David", "Eve"])

graph.add_edges_from([
    ("Alice", "Bob", {"weight": 5}),
    ("Alice", "Charlie", {"weight": 2}),
    ("Bob", "Charlie", {"weight": 3}),
    ("Bob", "David", {"weight": 4}),
    ("Charlie", "Eve", {"weight": 1})
])

pos = nx.spring_layout(graph)

# Scale edge width by weight
edge_widths = [d['weight'] * 0.5 for (u, v, d) in graph.edges(data=True)]
nx.draw_networkx_nodes(graph, pos, node_size=700, node_color="skyblue")
nx.draw_networkx_edges(graph, pos, width=edge_widths, edge_color="gray")
nx.draw_networkx_labels(graph, pos, font_size=12, font_family="sans-serif")
plt.axis("off")
plt.title("Social Network Visualization with Edge Weights")
plt.show()
```

* **Different Layouts:** Experiment with different layout algorithms to find the most visually appealing and informative arrangement for your network.

**Why is this Effective?**

Visualizations of relationship networks quickly reveal patterns and clusters that might be missed in tabular data. The graphical representation facilitates intuitive understanding of connections and dependencies. It’s an effective method for exploring complex relationships and communicating insights to a wider audience.

Explore the possibilities and create your own captivating visualizations by implementing the techniques explained here.
