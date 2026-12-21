---
title: "How to find the shortest path between nodes in Neo4j"
date: 2026-01-14T21:13:01-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-find-the-shortest-path-between-nodes-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-find-the-shortest-path-between-nodes-in-Neo4j-1024x512.jpg"
slug: "how-to-find-the-shortest-path-between-nodes-in-neo4j"
---
Neo4j, a graph database, excels at representing and querying relationships, and finding the shortest path between nodes is a common and crucial operation. Understanding how to efficiently determine these paths unlocks powerful insights within your data.

The shortest path problem aims to find the path between two nodes in a graph with the minimum total weight, where weight often represents distance or cost; in unweighted graphs, like those typically found in Neo4j, the shortest path simply refers to the path with the fewest number of relationships. Neo4j provides several methods to achieve this, ranging from simple pattern matching to more sophisticated algorithms.

No installation steps are required if you already have Neo4j set up. You’ll need a Neo4j instance running, either locally or in the cloud, and access to the Neo4j Browser or a client library (e.g., [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), Java).

Here’s a detailed exploration of finding the shortest path between nodes in Neo4j, along with illustrative code examples using Cypher.

**1. The `shortestPath` Function**

The most straightforward approach utilizes the built-in `shortestPath` function. This function directly returns the shortest path between two specified nodes.

```cypher
MATCH p = shortestPath((startNode:Label1 {property:'value'})-[*..]->(endNode:Label2 {property:'value'}))
RETURN p
```

*Explanation:*

* `MATCH p = shortestPath((startNode:Label1 {property:'value'})-[*..]->(endNode:Label2 {property:'value'}))` : This clause finds the shortest path (`p`) between a node with label `Label1` and property `property` set to `'value'` (the `startNode`) and a node with label `Label2` and property `property` set to `'value'` (the `endNode`). The `[*..]` allows for any number of relationships between the start and end nodes. Replace `Label1`, `Label2`, and `property:'value'` with your specific node labels and property values.
* `RETURN p`: This clause returns the path `p` found by the `shortestPath` function.

**Example:** Imagine a graph representing a social network, where nodes represent people, and relationships represent "friend" connections. To find the shortest chain of friends between Alice and Bob:

```cypher
MATCH p = shortestPath((alice:Person {name: 'Alice'})-[*..]->(bob:Person {name: 'Bob'}))
RETURN p
```

This query will return the path (if one exists) showing the minimum number of "friend" relationships needed to connect Alice and Bob.

**2. Using `ALL SHORTEST PATHS`**

If multiple shortest paths exist with the same length, you might want to find all of them. The `ALL SHORTEST PATHS` function provides this functionality.

```cypher
MATCH p = ALL SHORTEST PATHS((startNode:Label1 {property:'value'})-[*..]->(endNode:Label2 {property:'value'}))
RETURN p
```

*Explanation:*

* `MATCH p = ALL SHORTEST PATHS((startNode:Label1 {property:'value'})-[*..]->(endNode:Label2 {property:'value'}))` : This finds all paths with the minimum number of relationships between the start and end nodes. The rest of the syntax is the same as `shortestPath`.
* `RETURN p`: Returns all paths found.

**3. Controlling Relationship Direction with `WHERE` Clause**

You can add constraints to the path traversal using a `WHERE` clause. This is useful if you want to restrict the direction of relationships or other path characteristics.

```cypher
MATCH p = shortestPath((startNode:Label1 {property:'value'})-[*..]->(endNode:Label2 {property:'value'}))
WHERE ALL(rel IN relationships(p) WHERE rel.direction > 0)
RETURN p
```

*Explanation:*

* `WHERE ALL(rel IN relationships(p) WHERE rel.direction > 0)` : This clause filters the paths. It checks that *all* relationships (`rel`) within the found path `p` have a positive direction (`rel.direction > 0`). You might change `rel.direction > 0` to something like `rel.type = 'LIKES'` to only traverse ‘LIKES’ relationships.

**4. Limiting the Path Length**

Sometimes, you know there’s a limit to how far you need to search for a path. The `[*maxDepth]` syntax restricts the depth of the search, which can significantly improve performance.

```cypher
MATCH p = shortestPath((startNode:Label1 {property:'value'})-[*0..5]->(endNode:Label2 {property:'value'}))
RETURN p
```

*Explanation:*

* `[*0..5]` : This limits the path to a maximum depth of 5 relationships, meaning the path can be 0, 1, 2, 3, 4, or 5 relationships long. Increasing `maxDepth` extends the search but also increases computation time. Setting it to `[*..]` (or omitting it) removes the depth limit.

**5. Handling Weighted Graphs (Custom Cost)**

Neo4j natively supports unweighted graphs. If you need to find the shortest path based on a custom weight (e.g., distance, cost), you can model it using properties on the relationship and leverage the `algo.shortestPath.weighted` procedure. This procedure is available from the Neo4j Graph Algorithms library.

*Installation of Graph Algorithms Library*

1. Download the appropriate `.jar` file from the Neo4j Graph Algorithms releases page: <https://neo4j.com/labs/graph-algorithms/>
2. Place the `.jar` file into the `plugins` directory of your Neo4j installation.
3. Edit the `neo4j.conf` file (usually located in the `conf` directory) and add the following line:  
   `org.neo4j.graphalgorithms.GraphAlgorithms=./plugins/graphalgorithms-*.jar` (replace `*` with the actual version number)
4. Restart Neo4j.

*Code Example*

Let’s assume relationships have a `distance` property representing the distance between nodes.

```cypher
CALL algo.shortestPath.weighted((startNode:Label1 {property:'value'}), (endNode:Label2 {property:'value'}), 'distance')
YIELD path, weight
RETURN path, weight
```

*Explanation:*

* `CALL algo.shortestPath.weighted((startNode:Label1 {property:'value'}), (endNode:Label2 {property:'value'}), 'distance')`: This calls the `algo.shortestPath.weighted` procedure to find the shortest path between the specified start and end nodes, using the `distance` property as the weight.
* `YIELD path, weight`: This clause retrieves the path and the total weight of the shortest path.
* `RETURN path, weight`: Returns the path and its corresponding weight.

**6. Using Dijkstra’s Algorithm with `algo.dijkstra.all` (for more complex weighted scenarios)**

For more complex scenarios with highly varying edge weights or constraints, you might consider the `algo.dijkstra.all` procedure. This provides more control and flexibility than `algo.shortestPath.weighted`. Dijkstra’s algorithm guarantees finding the shortest path from a single source node to all other nodes.

```cypher
CALL algo.dijkstra.all((startNode:Label1 {property:'value'}), 'distance')
YIELD node, cost
RETURN node, cost
```

*Explanation:*

* `CALL algo.dijkstra.all((startNode:Label1 {property:'value'}), 'distance')`: This executes Dijkstra’s algorithm, starting from the `startNode` and using the `distance` property as the cost for traversal.
* `YIELD node, cost`: This returns each visited node (`node`) along with the cost (`cost`) to reach it from the starting node.
* `RETURN node, cost`: Returns the node and its cost. You can then filter this result to find the node you’re interested in and its associated cost.

By understanding these techniques, you can effectively query your Neo4j graph to uncover the shortest paths between nodes, revealing valuable relationships and patterns within your data.

Explore the Neo4j documentation for a deeper dive into graph algorithms and their various options.
