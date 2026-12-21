---
title: "How to Visualize Airline Hubs and Spokes in Neo4j"
date: 2026-01-12T18:43:04-05:00
author: "Kay"
categories:
  - airlines
  - airlines-use-cases-with-neo4j
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Visualize-Airline-Hubs-and-Spokes-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Visualize-Airline-Hubs-and-Spokes-in-Neo4j-1024x512.jpg"
slug: "how-to-visualize-airline-hubs-and-spokes-in-neo4j"
---
The seemingly simple act of flying can be a complex network of interconnected routes and strategic locations.

Airline hubs and spokes represent a fundamental network topology where a central hub airport connects to numerous smaller spoke airports, facilitating passenger transfers and route optimization. Understanding this structure within a graph database like Neo4j allows for powerful analysis of airline networks, identifying key players, analyzing route dependencies, and even simulating disruptions.

**Setting up your Neo4j Environment**

Before we dive into the code, ensure you have Neo4j installed and running. You can download the Neo4j Desktop application from the official website (<https://neo4j.com/download/>). Once installed, create a new Neo4j project and start the database. We’ll be using the Neo4j Browser, accessible through the Desktop application, to execute the Cypher queries.

**Data Model and Sample Data**

Let’s define a simple data model. We’ll have nodes representing airports (both hubs and spokes) and relationships representing flight routes. Each airport will have a name and an airport code. Hub airports will be designated as such. We’ll populate the graph with a small, representative dataset.

```cypher
// Create Airport Nodes
CREATE (hub1:Airport {name: "Atlanta Hartsfield-Jackson", code: "ATL", isHub: true})
CREATE (spoke1:Airport {name: "Dallas Love Field", code: "DAL", isHub: false})
CREATE (spoke2:Airport {name: "Denver International", code: "DEN", isHub: false})
CREATE (spoke3:Airport {name: "Seattle-Tacoma", code: "SEA", isHub: false})
CREATE (spoke4:Airport {name: "Chicago O'Hare", code: "ORD", isHub: false})

// Create Flight Route Relationships
CREATE (hub1)-[:FLIES_TO {airline: "Delta"}]->(spoke1)
CREATE (hub1)-[:FLIES_TO {airline: "Delta"}]->(spoke2)
CREATE (hub1)-[:FLIES_TO {airline: "Delta"}]->(spoke3)
CREATE (hub1)-[:FLIES_TO {airline: "Delta"}]->(spoke4)

CREATE (spoke1)-[:FLIES_TO {airline: "Southwest"}]->(spoke2)
CREATE (spoke2)-[:FLIES_TO {airline: "United"}]->(spoke4)
CREATE (spoke3)-[:FLIES_TO {airline: "Alaska"}]->(spoke4)
```

This Cypher code creates five airport nodes (one hub and four spokes) and defines flight routes between them using `FLIES_TO` relationships. The `airline` property on the relationship indicates which airline operates the route.

**Visualizing the Hub and Spoke Pattern**

Now, let’s craft Cypher queries to visualize the hub-and-spoke structure.

**1. Finding the Hub and its Spokes**

The following query identifies the hub and its directly connected spoke airports.

```cypher
MATCH (hub:Airport {isHub: true})-[r:FLIES_TO]->(spoke:Airport)
RETURN hub.name AS Hub, spoke.name AS Spoke, type(r) AS RelationshipType, r.airline AS Airline
```

This query retrieves the name of the hub airport, the names of the spoke airports it connects to, the type of relationship (FLIES\_TO), and the airline operating the route. The results will visually represent the direct connections emanating from the hub.

**2. Visualizing all Spokes Connected to any Hub**

This query returns all airports that are spokes to any hub airport. It’s useful for identifying all the "spokes" within the network, irrespective of the specific hub they connect to.

```cypher
MATCH (spoke:Airport)-[r:FLIES_TO]->(hub:Airport {isHub: true})
RETURN spoke.name AS Spoke, type(r) AS RelationshipType, r.airline AS Airline
```

This query finds the spoke airports and the routes they are connected by. It shows a broader perspective of the network’s spoke structure.

**3. Visualizing a Hub with its Spokes and Routes (Advanced)**

To create a more comprehensive visual representation, including route details, we can use the following query. This query produces a graph visualization showing the hub, its spokes, and the flight routes between them, along with the airline details.

```cypher
MATCH (hub:Airport {isHub: true})-[r:FLIES_TO]->(spoke:Airport)
WITH hub, spoke, r
RETURN hub, spoke, r
```

This query provides a detailed graph visualization. Neo4j Browser will display the hub node, the spoke nodes connected to it, and the `FLIES_TO` relationships, making the hub-and-spoke pattern immediately apparent. The `WITH` clause ensures that all three elements (hub, spoke, and relationship) are passed to the `RETURN` clause.

**4. Identifying Hubs and Spokes with Degrees**

We can also use degree centrality to understand the relative importance of each airport in the network. Degree centrality measures the number of connections a node has. Hubs will naturally have a higher degree centrality.

```cypher
MATCH (n:Airport)
WITH n, size((n)-[:FLIES_TO]->()) AS outgoingConnections, size((n)<-[:FLIES_TO]-()) AS incomingConnections
RETURN n.name, outgoingConnections, incomingConnections
ORDER BY (outgoingConnections + incomingConnections) DESC
```

This query calculates the number of outgoing and incoming connections for each airport and orders the results by the total number of connections (degree centrality) in descending order. This helps identify the most connected airports, which are likely hubs or important spoke airports.

**5. Adding Visual Styling for Clarity**

Neo4j’s visualization capabilities allow us to add styling to the graph for enhanced clarity. For instance, we can highlight hub airports in a distinct color.

```cypher
MATCH (n:Airport)
WHERE n.isHub = true
SET n.highlighted = true;

MATCH (n:Airport)
RETURN n;
```

This query sets a property `highlighted` to true for all hub nodes. In the Neo4j Browser, you can then use styling options to display nodes with the `highlighted` property in a specific color, making the hubs visually prominent.

**Further Exploration**

These examples provide a foundation for analyzing airline hub-and-spoke networks in Neo4j. You can expand upon these queries to explore various aspects of the network, such as identifying routes with high traffic volume, analyzing the impact of airport closures, or detecting potential bottlenecks. Remember to explore different graph algorithms and visualization techniques to uncover hidden patterns and insights.

Experiment with these queries and expand upon them to further investigate your airline network data.
