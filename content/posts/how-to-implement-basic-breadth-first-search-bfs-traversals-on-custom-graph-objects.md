---
title: "How-to implement basic Breadth-First Search BFS traversals on custom graph objects"
date: 2026-01-10T12:00:50-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-implement-basic-Breadth-First-Search-BFS-traversals-on-custom-graph-objects-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-implement-basic-Breadth-First-Search-BFS-traversals-on-custom-graph-objects-1024x512.jpg"
slug: "how-to-implement-basic-breadth-first-search-bfs-traversals-on-custom-graph-objects"
---
Breadth-First Search (BFS) is a powerful algorithm used to explore graphs and trees in a systematic manner – but how do you apply it when your graph isn’t a simple list of nodes? This post will delve into the implementation of BFS traversals on custom graph objects, providing a detailed, step-by-step guide.

BFS is a graph traversal algorithm that starts at a designated node and explores all of its neighbors before moving to the next level of neighbors. It systematically explores the graph layer by layer, ensuring that nodes closer to the starting node are visited before those farther away, thus guaranteeing the shortest path discovery.

No specific installations are required for this implementation, as it uses standard [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) libraries.

Table of Contents

[Toggle](#)

* [Graph Representation and BFS Implementation](#Graph_Representation_and_BFS_Implementation)
* [Example Usage](#Example_Usage)
* [Why BFS is Effective](#Why_BFS_is_Effective)

### Graph Representation and BFS Implementation

Let’s define a `Graph` class to represent our custom graph. This class will store nodes as keys in a dictionary, where each key maps to a list of its adjacent nodes. We’ll then implement the BFS traversal algorithm.

```python
class Graph:
    def __init__(self):
        self.nodes = {}

    def add_node(self, node):
        self.nodes[node] = []

    def add_edge(self, node1, node2):
        if node1 in self.nodes and node2 in self.nodes:
            self.nodes[node1].append(node2)
            # If the graph is undirected, add the reverse edge as well
            # self.nodes[node2].append(node1)
        else:
            raise ValueError("One or both nodes not in graph")

    def bfs(self, start_node):
        """
        Performs a breadth-first search traversal starting from the given node.

        Args:
            start_node: The node to start the traversal from.

        Returns:
            A list of nodes visited in BFS order.
        """
        visited = set()  # Keep track of visited nodes
        queue = [start_node]  # Initialize the queue with the starting node
        visited.add(start_node)
        traversal_order = []  # Store the order of visited nodes

        while queue:
            node = queue.pop(0)  # Dequeue a node
            traversal_order.append(node)

            # Enqueue unvisited neighbors
            for neighbor in self.nodes[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

        return traversal_order
```

**Explanation:**

1. **`Graph` Class:** This class encapsulates the graph’s structure. The `add_node` method adds a new node to the graph. The `add_edge` method establishes a connection between two nodes, representing a directed edge (or an undirected edge if you uncomment the reverse edge addition).
2. **`bfs(start_node)` Method:**
   * `visited`: A set to keep track of visited nodes, preventing cycles and redundant visits.
   * `queue`: A list acting as a queue, crucial for the breadth-first nature of the algorithm. Nodes are added (enqueued) and removed (dequeued) from the front.
   * `traversal_order`: A list to record the sequence in which nodes are visited.
   * The `while queue:` loop continues as long as there are nodes to explore.
   * `queue.pop(0)`: Removes the first node in the queue (FIFO – First-In, First-Out).
   * The inner `for neighbor in self.nodes[node]:` loop iterates through the node’s neighbors. If a neighbor hasn’t been visited, it’s added to the `visited` set and enqueued.

### Example Usage

Let’s create a graph and run BFS on it.

```python
# Create a graph
graph = Graph()
graph.add_node("A")
graph.add_node("B")
graph.add_node("C")
graph.add_node("D")
graph.add_node("E")

# Add edges
graph.add_edge("A", "B")
graph.add_edge("A", "C")
graph.add_edge("B", "D")
graph.add_edge("C", "E")

# Perform BFS starting from node 'A'
bfs_result = graph.bfs("A")
print(f"BFS traversal starting from A: {bfs_result}")
```

**Output:**

```
BFS traversal starting from A: ['A', 'B', 'C', 'D', 'E']
```

### Why BFS is Effective

BFS guarantees finding the shortest path from the starting node to all other reachable nodes in an unweighted graph. Its systematic layer-by-layer exploration ensures that closer nodes are prioritized, and it is relatively simple to implement. This approach is valuable for applications like network routing and determining the proximity of nodes in a social network.

Explore graph algorithms further to expand your knowledge and tackle more complex problems.
