---
title: "How to access the Neo4j Browser interface"
date: 2026-01-14T21:13:12-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-access-the-Neo4j-Browser-interface-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-access-the-Neo4j-Browser-interface-1024x512.jpg"
slug: "how-to-access-the-neo4j-browser-interface"
---
The Neo4j Browser provides a powerful and intuitive way to interact with your graph database.

The Neo4j Browser is a web-based user interface that allows you to explore, query, and visualize your graph data stored in a Neo4j database. It offers a convenient environment for developers, data scientists, and analysts to interact directly with the database without needing to write complex code.

**Installation & Setup (if needed)**

The Neo4j Browser is typically bundled with the Neo4j Desktop application or the Neo4j server. If you have Neo4j Desktop installed, the browser is automatically available. If you are using the server edition, the browser is accessible through a web interface.

**Accessing the Neo4j Browser**

The primary method of accessing the Neo4j Browser is through a web browser using a specific URL. The exact URL depends on how Neo4j is deployed.

**1. Neo4j Desktop Users:**

* Launch Neo4j Desktop.
* Start a Neo4j database instance.
* Once the database is running, a "Connect" button will appear next to the database instance.
* Click the "Connect" button. This will automatically open the Neo4j Browser in your default web browser, connected to the running database.
* The URL typically looks like `http://localhost:7474/browser/`.

**2. Neo4j Server (Standalone):**

* Ensure your Neo4j server is running. The default port is 7474.
* Open your web browser and navigate to `http://localhost:7474/browser/`. Replace `localhost` with the server’s IP address or hostname if it’s not running locally.
* If you changed the default port during Neo4j server installation, adjust the URL accordingly (e.g., `http://localhost:8080/browser/`).

**3. Neo4j Server (Docker):**

```
* If Neo4j is running in a Docker container, you need to expose the port 7474 (or whatever port is configured) from the container to the host machine.
* Find the IP address or hostname of your Docker host. This will depend on your Docker environment and configuration.
* Open your web browser and navigate to `http://<docker_host_ip>:7474/browser/`. Replace `<docker_host_ip>` with the actual IP address.
```

**Authentication**

Upon accessing the Neo4j Browser for the first time (or after a server restart), you will be prompted to authenticate.

* **Default Credentials:** The default username is `neo4j` and the default password is `neo4j`. It’s *highly* recommended to change these credentials for security reasons.

**Using the Browser Interface**

Once authenticated, you’ll see the Neo4j Browser interface. Here’s a breakdown of key elements:

* **Cypher Query Editor:** The main area is the query editor where you type Cypher queries. Cypher is Neo4j’s graph query language.
* **Run Button:** Executes the Cypher query you’ve typed.
* **History:** A list of your previously executed queries.
* **Schema View:** Provides a visual representation of your database schema (nodes and relationships).
* **Graph View:** Displays the results of your query as a graph visualization.
* **Profile Tab:** Provides information about the database, including statistics and performance metrics.

**Example Cypher Queries**

Let’s illustrate with a few simple Cypher queries:

1. **Create a Node:**

   ```cypher
   CREATE (n:Person {name: 'Alice', age: 30})
   RETURN n
   ```

   This query creates a node labeled `Person` with properties `name` and `age`. The `RETURN n` clause returns the created node. The result will be displayed graphically in the browser.
2. **Create a Relationship:**

   ```cypher
   MATCH (a:Person {name: 'Alice'}), (b:Person {name: 'Bob'})
   CREATE (a)-[:KNOWS]->(b)
   RETURN a, b
   ```

   This query finds two nodes labeled `Person` with names ‘Alice’ and ‘Bob’ and creates a relationship of type `KNOWS` from Alice to Bob.
3. **Querying Data:**

   ```cypher
   MATCH (p:Person)-[:KNOWS]->(friend:Person)
   RETURN p.name, friend.name
   ```

   This query finds all persons (`p`) who have a `KNOWS` relationship to another person (`friend`) and returns their names. This showcases how to retrieve related data in the graph.
4. **Using Parameters:**

   ```cypher
   WITH {name: 'Alice'} AS aliceParams
   MATCH (p:Person {name: aliceParams.name})
   RETURN p
   ```

   This query showcases using parameters which is more efficient and safer than directly embedding values into the query string.
5. **Visualization Options**

The Neo4j Browser offers several options to customize the visualization of your graph. You can adjust node size, edge thickness, labels, and colors through the browser’s settings.

**Changing the Neo4j Password**

It’s crucial to change the default password. You can do this via Cypher:

```cypher
SET PASSWORD 'YourNewStrongPassword'
```

Replace `'YourNewStrongPassword'` with your desired new password. You will be prompted to enter your current password (`neo4j`) for authentication. After executing this query, you’ll need to use the new password when logging into the Neo4j Browser.

Explore the Neo4j Browser’s documentation for more advanced features and query options.
