---
title: "How-to visualize a local knowledge graph using the Pyvis library for interactive HTML maps"
date: 2026-01-06T18:07:22-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-visualize-a-local-knowledge-graph-using-the-Pyvis-library-for-interactive-HTML-maps-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-visualize-a-local-knowledge-graph-using-the-Pyvis-library-for-interactive-HTML-maps-1024x512.jpg"
slug: "how-to-visualize-a-local-knowledge-graph-using-the-pyvis-library-for-interactive-html-maps"
---
Imagine transforming your structured data into an interactive, explorable map – a knowledge graph brought to life. Knowledge graphs represent information as interconnected entities, capturing relationships and context in a way that traditional databases often miss. Visualizing these graphs allows for intuitive exploration, pattern discovery, and a deeper understanding of the data’s underlying structure.

Pyvis is a [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) library that simplifies the process of creating interactive visualizations of graphs using the popular JavaScript library, Vis.js. It bridges the gap between Python’s data processing capabilities and the dynamism of web-based visualizations, enabling the creation of HTML-based interactive maps.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Creating a Knowledge Graph Visualization](#Creating_a_Knowledge_Graph_Visualization)
* [Advanced Customization](#Advanced_Customization)
* [Why Pyvis is Effective](#Why_Pyvis_is_Effective)

### Installation

To begin, install the Pyvis library using pip:

```bash
pip install pyvis
```

### Creating a Knowledge Graph Visualization

Let’s illustrate the process with a detailed code example. We will construct a simple knowledge graph representing relationships between authors, books, and genres.

```python
import pyvis as pv

# Create a graph object
graph = pv.Graph(notebook=True)  # notebook=True for Jupyter Notebook compatibility

# Add nodes (entities)
graph.add_node(1, label="J.R.R. Tolkien", color="skyblue", title="Author of The Lord of the Rings")
graph.add_node(2, label="The Hobbit", color="lightgreen", title="A fantasy adventure novel")
graph.add_node(3, label="The Lord of the Rings", color="lightgreen", title="An epic fantasy trilogy")
graph.add_node(4, label="Fantasy", color="orange", title="A genre of speculative fiction")
graph.add_node(5, label="Adventure", color="orange", title="A genre emphasizing action and excitement")

# Add edges (relationships)
graph.add_edge(1, 2, label="Wrote", color="gray", width=2)
graph.add_edge(1, 3, label="Wrote", color="gray", width=2)
graph.add_edge(2, 4, label="Genre", color="gray", width=1)
graph.add_edge(2, 5, label="Genre", color="gray", width=1)
graph.add_edge(3, 4, label="Genre", color="gray", width=1)
graph.add_edge(3, 5, label="Genre", color="gray", width=1)

# Customize node and edge appearance (optional)
graph.node_color = "skyblue"
graph.node_size = 30
graph.edge_color = "gray"
graph.edge_width = 1.5

# Render the graph to an HTML file
graph.render("knowledge_graph.html")
```

**Explanation:**

1. **Import Pyvis:** We import the `pyvis` library.
2. **Create a Graph Object:** `pv.Graph(notebook=True)` initializes a graph object. `notebook=True` is crucial if you are working within a Jupyter Notebook environment; otherwise, remove this argument.
3. **Add Nodes:** `graph.add_node()` adds nodes to the graph. The arguments include:
   * A unique ID for the node.
   * The label displayed on the node.
   * `color`: The color of the node.
   * `title`: A tooltip that appears when hovering over the node (optional).
4. **Add Edges:** `graph.add_edge()` adds edges connecting nodes. Arguments include:
   * The source node ID.
   * The target node ID.
   * `label`: The label displayed on the edge (optional).
   * `color`: The color of the edge.
   * `width`: The width of the edge.
5. **Customize Appearance (Optional):** These lines provide some basic customization of the graph’s visual style.
6. **Render to HTML:** `graph.render("knowledge_graph.html")` generates an HTML file named "knowledge\_graph.html" containing the interactive graph visualization. This file can be opened in any web browser.

### Advanced Customization

Pyvis offers extensive customization options:

* **Node and Edge Layout:** Experiment with different graph layout algorithms (e.g., `layout_spring`, `layout_random`) using the `graph.layout()` method. This significantly affects how the graph is arranged.
* **Node Interaction:** Customize node click and hover behavior using JavaScript callbacks (advanced topic).
* **Dynamic Data:** Integrate the graph with dynamic data sources, updating the visualization in real-time.
* **Data from Pandas DataFrames:** Pyvis can directly read graph data from Pandas DataFrames for efficient data handling.

```python
import pandas as pd
import pyvis as pv

# Sample data (replace with your actual data)
data = {'source': [1, 1, 2, 2, 3, 3],
        'target': [2, 3, 4, 5, 4, 5],
        'label': ['Wrote', 'Wrote', 'Genre', 'Genre', 'Genre', 'Genre']}

df = pd.DataFrame(data)

# Create a graph object
graph = pv.Graph(notebook=True)

# Add nodes from a list (you'll need to determine unique nodes)
nodes = list(pd.unique(df['source'].tolist() + df['target'].tolist()))
for node_id in nodes:
    graph.add_node(node_id)  # Adding nodes without labels initially

# Add edges from the DataFrame
for index, row in df.iterrows():
    graph.add_edge(row['source'], row['target'], label=row['label'], color="gray")

graph.render("knowledge_graph_dataframe.html")
```

### Why Pyvis is Effective

Pyvis provides a powerful and accessible means of graph visualization. The interactive nature fosters a deeper understanding of relationships within data, allowing users to explore connections dynamically. Ultimately, it transforms complex data into an easily digestible and engaging visual format.

Explore the possibilities of your data by creating your own interactive knowledge graph today.
