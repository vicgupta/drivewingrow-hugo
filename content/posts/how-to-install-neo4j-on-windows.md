---
title: "How to install Neo4j on Windows"
date: 2026-01-14T21:13:14-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-install-Neo4j-on-Windows-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-install-Neo4j-on-Windows-1024x512.jpg"
slug: "how-to-install-neo4j-on-windows"
---
Neo4j, the leading graph database, might seem complex, but getting it up and running on your Windows machine is surprisingly straightforward.

Graph databases differ from traditional relational databases by focusing on relationships between data points, making them ideal for applications involving complex connections. Neo4j, in particular, leverages a property graph model, where data is represented as nodes and relationships, allowing for efficient traversal and analysis of interconnected data.

Here’s a detailed guide to installing Neo4j on Windows, covering the steps from download to verification.

Table of Contents

[Toggle](#)

* [1. Downloading the Neo4j Desktop Application](#1_Downloading_the_Neo4j_Desktop_Application)
* [2. Installation Procedure](#2_Installation_Procedure)
* [3. Launching Neo4j Desktop and Creating a Database](#3_Launching_Neo4j_Desktop_and_Creating_a_Database)
* [4. Verifying the Installation](#4_Verifying_the_Installation)
* [5. Exploring Neo4j with Cypher](#5_Exploring_Neo4j_with_Cypher)
* [6. Security Considerations](#6_Security_Considerations)

### 1. Downloading the Neo4j Desktop Application

The recommended method for installing Neo4j on Windows is through Neo4j Desktop, which provides a user-friendly interface for managing graph databases.

* Navigate to the official Neo4j download page: <https://neo4j.com/download-center/#desktop>
* Locate the "Neo4j Desktop for Windows" section.
* Download the appropriate installer for your system (usually the latest version).

### 2. Installation Procedure

The installation is a standard Windows process:

* **Run the Installer:** Double-click the downloaded `.exe` file to launch the installation wizard.
* **Accept License Agreement:** Read and accept the license agreement.
* **Choose Installation Directory:** Select a directory to install Neo4j Desktop. The default location is usually suitable.
* **Choose Start Menu Folder:** Specify the name of the Start Menu folder or accept the default.
* **Select Additional Tasks:** Choose whether to create a desktop icon or a quick launch icon.
* **Install:** Click the "Install" button to begin the installation process.
* **Finish:** Once the installation is complete, click "Finish."

### 3. Launching Neo4j Desktop and Creating a Database

* **Launch Neo4j Desktop:** Find Neo4j Desktop in your Start Menu and launch the application.
* **Start Neo4j:** The application will display an "Getting Started" screen. Click the "Get Started" button. You might be prompted to create an account or sign in. You can often skip this for local development.
* **Create a New Database:** Click the "+ New" button. You’ll be presented with options for creating a new project. Choose the default Neo4j graph database option.
* **Name Your Database:** Give your database a descriptive name. This name will be used to identify the database within Neo4j Desktop.
* **Start the Database:** Click the "Create" button. Neo4j Desktop will download the necessary components and start the database. This might take a few minutes.

### 4. Verifying the Installation

Once the database is started, you need to verify that the installation was successful.

* **Open the Neo4j Browser:** In the Neo4j Desktop interface, you should see a "Play" button next to your newly created database. Click this button to launch the Neo4j Browser.
* **Default Credentials:** The Neo4j Browser will open in a new tab or window. The default username is `neo4j` and the default password is `neo4j`. Enter these credentials when prompted.
* **Cypher Query:** After successfully logging in, you should see a Cypher query editor. Type the following Cypher query into the editor:

  ```cypher
  RETURN "Hello, Neo4j!"
  ```

  This is a simple query that returns the string "Hello, Neo4j!".
* **Execute the Query:** Click the "Play" button (or press Ctrl+Enter) to execute the query.
* **Verify the Result:** If the installation is successful, the result pane will display:

  ```
  ⊛  Hello, Neo4j!
  ```

### 5. Exploring Neo4j with Cypher

The Neo4j Browser provides a powerful interface for interacting with your graph database using the Cypher query language. Let’s create a simple graph to illustrate.

* **Creating Nodes:** The following Cypher code creates two nodes, a `Person` node representing Alice and a `Movie` node representing "The Matrix."

  ```cypher
  CREATE (a:Person {name: "Alice"})
  CREATE (m:Movie {title: "The Matrix"})
  RETURN a, m
  ```

  This code does the following:

  + `CREATE`: Specifies that we want to create new nodes.
  + `(a:Person {name: "Alice"})`: Creates a node labeled `Person` and assigns it the property `name` with the value "Alice". The `a` is a variable that refers to the newly created node.
  + `(m:Movie {title: "The Matrix"})`: Creates a node labeled `Movie` and assigns it the property `title` with the value "The Matrix". The `m` is a variable.
  + `RETURN a, m`: Returns the newly created nodes so you can see them in the results.
* **Creating Relationships:** Now, let’s create a relationship between Alice and "The Matrix," indicating that Alice has watched the movie.

  ```cypher
  MATCH (a:Person {name: "Alice"}), (m:Movie {title: "The Matrix"})
  CREATE (a)-[w:WATCHED]->(m)
  RETURN a, m, w
  ```

  This code does the following:

  + `MATCH (a:Person {name: "Alice"}), (m:Movie {title: "The Matrix"})`: Finds the nodes we created previously, assigning them to the variables `a` and `m`. The `MATCH` clause is crucial for finding existing nodes before creating relationships.
  + `CREATE (a)-[w:WATCHED]->(m)`: Creates a relationship between nodes `a` and `m`. `[w:WATCHED]` defines the relationship type as `WATCHED` and assigns the variable `w` to the relationship. The `->` indicates the direction of the relationship.
  + `RETURN a, m, w`: Returns the nodes and the relationship so you can see the result in the browser.
* **Querying the Graph:** Finally, let’s query the graph to find all movies that Alice has watched.

  ```cypher
  MATCH (a:Person {name: "Alice"})-[w:WATCHED]->(m:Movie)
  RETURN m.title
  ```

  This code does the following:

  + `MATCH (a:Person {name: "Alice"})-[w:WATCHED]->(m:Movie)`: Finds the `Person` node with the name "Alice" and follows the `WATCHED` relationships to find connected `Movie` nodes.
  + `RETURN m.title`: Returns the `title` property of the connected `Movie` nodes.

### 6. Security Considerations

* **Change Default Password:** Immediately change the default `neo4j` password. This is crucial for security. In Neo4j Desktop, you can do this from the database settings. Use the following Cypher query to change the password:

  ```cypher
  SET PASSWORD "YourNewPassword"
  ```

  Execute this query from the Neo4j browser after logging in with the default credentials. Replace `"YourNewPassword"` with a strong, unique password.
* **Enable SSL/TLS:** For production environments, enable SSL/TLS to encrypt communication between clients and the database. Neo4j Desktop provides options to configure this.

Experiment with the Neo4j Browser and Cypher to start exploring the power of graph databases.
