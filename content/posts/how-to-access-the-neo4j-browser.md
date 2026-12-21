---
title: "How to Access the Neo4j Browser"
date: 2026-01-14T21:14:24-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Access-the-Neo4j-Browser-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Access-the-Neo4j-Browser-1024x512.jpg"
slug: "how-to-access-the-neo4j-browser"
---
The Neo4j Browser offers a convenient and intuitive interface for interacting with your graph database, but getting started can initially seem daunting.

The Neo4j Browser is a web application that provides a user-friendly environment for exploring, querying, and visualizing graph data stored in a Neo4j database. It’s the primary tool for developers and analysts to directly interact with their Neo4j instances, offering features for both Cypher query execution and graph visualization.

Table of Contents

[Toggle](#)

* [Installation and Setup](#Installation_and_Setup)
* [Accessing the Browser](#Accessing_the_Browser)
* [Browser Interface and Basic Usage](#Browser_Interface_and_Basic_Usage)
* [Advanced Features](#Advanced_Features)

### Installation and Setup

The Neo4j Browser is typically included with the Neo4j Desktop application or when you install Neo4j Community Edition. You don’t need to install it separately. The installation process for Neo4j Desktop is straightforward and can be found on the Neo4j website. Ensure that Neo4j is running before attempting to access the browser.

### Accessing the Browser

The primary method for accessing the Neo4j Browser depends on your Neo4j setup: Neo4j Desktop, standalone Neo4j instance, or a cloud environment.

**1. Using Neo4j Desktop:**

* Launch Neo4j Desktop.
* Select your Neo4j project.
* Click the "Open Browser" button. This will launch the browser in a new tab, automatically connected to the running Neo4j instance associated with the project.

**2. Accessing a Standalone Neo4j Instance:**

* By default, a standalone Neo4j instance runs on `localhost:7474`.
* Open a web browser and navigate to `http://localhost:7474`.
* You will be prompted for a username and password. The default credentials are:
  + Username: `neo4j`
  + Password: `neo4j`
* If you have changed the default password, use your custom credentials.

**3. Accessing Neo4j in a Cloud Environment (e.g., Neo4j Aura):**

```
- Cloud environments, like Neo4j Aura, provide URLs for accessing your database.
- The specific URL will be provided in your Aura dashboard.
- Navigate to the provided URL in a web browser and authenticate with the credentials configured for your Aura project.
```

### Browser Interface and Basic Usage

Once you’ve successfully logged in, you’ll see the Neo4j Browser interface. Let’s explore some of the core functionalities with examples.

**1. Cypher Query Editor:**

* The main area is the Cypher query editor. This is where you’ll write and execute Cypher queries.
* Cypher is Neo4j’s graph query language.

**2. Executing a Simple Query:**

* Type the following Cypher query into the editor:

  ```cypher
  MATCH (n:Person)
  RETURN n.name
  LIMIT 5
  ```
* This query retrieves the `name` property of the first five nodes labeled `Person`.
* Click the "Play" button to execute the query. The results will be displayed below the editor in a tabular format.

**3. Visualizing the Graph:**

* Neo4j Browser excels at graph visualization. After executing a query that returns nodes and relationships, the browser automatically renders a visual representation.
* Let’s execute a query that returns a connected subgraph:

  ```cypher
  MATCH p=(n:Person)-[:FRIEND_OF]->(m:Person)
  RETURN p
  LIMIT 10
  ```
* This query finds paths of length one, where a `Person` node is `FRIEND_OF` another `Person` node.
* Execute this query, and you’ll see a visual graph displayed, showing the `Person` nodes and the `FRIEND_OF` relationships connecting them. You can zoom, pan, and interact with the nodes and relationships in the visualization.

**4. Using the Auto-Completion Feature:**

* As you type Cypher queries, the Neo4j Browser provides auto-completion suggestions. This helps with syntax accuracy and discovery of available properties and relationships.
* Start typing `MATCH (n:` and observe the suggestions appear. This can significantly speed up query development.

**5. Exploring Data with Relationships:**

* Let’s retrieve a person and their friends:

  ```cypher
  MATCH (p:Person {name:"Alice"})-[:FRIEND_OF]->(friend:Person)
  RETURN p, friend
  ```
* This query finds a person named "Alice" and their friends connected by a `FRIEND_OF` relationship. The results will display both "Alice" and her friends.

**6. Creating a Node:**

```
```cypher
CREATE (p:Person {name:"Bob", age:30})
RETURN p
```

This statement will create a new node with a label 'Person', properties 'name' and 'age'.
```

**7. Creating a Relationship:**  
`cypher MATCH (a:Person {name:"Alice"}), (b:Person {name:"Bob"}) CREATE (a)-[:FRIEND_OF]->(b) RETURN a,b`   
This statement creates a relationship between two Person nodes, Alice and Bob, linking them with a FRIEND\_OF relationship.

### Advanced Features

* **Graph Algorithms:** The Neo4j Browser integrates with graph algorithms, allowing you to visually explore things like shortest paths and centrality measures.
* **Plugins:** The browser supports plugins, extending its functionality.
* **Profile:** The Profile tab allows you to review recent queries and sessions.

Explore the Neo4j Browser to unlock the full potential of your graph database.
