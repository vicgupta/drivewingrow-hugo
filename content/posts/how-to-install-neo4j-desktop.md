---
title: "How to Install Neo4j Desktop"
date: 2026-01-14T21:14:26-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Install-Neo4j-Desktop-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Install-Neo4j-Desktop-1024x512.jpg"
slug: "how-to-install-neo4j-desktop"
---
Neo4j Desktop allows you to easily create, develop, and test graph databases locally before deploying them to a production environment. It provides a user-friendly interface and simplifies the process of working with Neo4j, especially for developers and those new to graph databases. This post will guide you through the installation process, ensuring a smooth setup for your graph database journey.

Neo4j Desktop is a desktop application that bundles a Neo4j instance, Neo4j Browser, and Neo4j Bloom. This combination provides a complete environment for graph database development, offering both a graphical interface (Bloom) and a query language interface (Browser).

Table of Contents

[Toggle](#)

* [Installation Steps](#Installation_Steps)
* [Starting Your First Neo4j Database](#Starting_Your_First_Neo4j_Database)
* [Basic Cypher Query Example](#Basic_Cypher_Query_Example)
* [Understanding Neo4j Bloom](#Understanding_Neo4j_Bloom)
* [Troubleshooting](#Troubleshooting)

### Installation Steps

The installation process is straightforward and differs slightly depending on your operating system. Here’s a breakdown for Windows, macOS, and Linux.

**1. Download Neo4j Desktop:**

* Navigate to the official Neo4j website: <https://neo4j.com/download-center/#desktop>
* Choose the appropriate installer for your operating system (Windows, macOS, or Linux).

**2. Installation on Windows:**

* Double-click the downloaded `.exe` file.
* Follow the on-screen prompts in the installation wizard. Accept the license agreement and choose an installation directory (the default is usually recommended).
* During installation, you may be prompted to install necessary dependencies. Allow the installation to proceed.
* Once the installation is complete, launch Neo4j Desktop from the Start Menu.

**3. Installation on macOS:**

* Double-click the downloaded `.dmg` file.
* Drag the Neo4j Desktop icon to the Applications folder.
* Open Neo4j Desktop from the Applications folder. You may be prompted to confirm that you want to open an application downloaded from the internet.

**4. Installation on Linux (Debian/Ubuntu):**

* Download the `.deb` package from the Neo4j website.
* Open a terminal and navigate to the directory where you downloaded the package.
* Run the following command to install:

  ```bash
  sudo apt install ./neo4j-desktop-<version>.deb
  ```

  Replace `<version>` with the actual version number of the downloaded package. You may need to resolve dependencies using `sudo apt --fix-broken install` if prompted.

**5. Installation on Linux (RPM based systems – Fedora, CentOS, etc):**

* Download the `.rpm` package from the Neo4j website.
* Open a terminal and navigate to the directory where you downloaded the package.
* Run the following command to install:

  ```bash
  sudo rpm -i neo4j-desktop-<version>.rpm
  ```

  Replace `<version>` with the actual version number. Resolve any dependencies that may arise.

### Starting Your First Neo4j Database

Once Neo4j Desktop is installed, you’ll be greeted with its interface. To create and start a database:

1. **Click "+ Create":** This initiates the database creation wizard.
2. **Choose a Name and Version:** Give your database a meaningful name (e.g., "my-graph-db") and select a Neo4j version. The latest stable version is generally recommended.
3. **Click "Create":** Neo4j Desktop will create a new database instance based on your specifications.
4. **Start the Database:** After creation, the database will be in a "Stopped" state. Click the "Start" button next to the database to begin the Neo4j server. This may take a few moments.
5. **Open Neo4j Browser:** Once the database is running, you can access the Neo4j Browser by clicking the "Open" button. This will open a new tab in your default browser.

### Basic Cypher Query Example

The Neo4j Browser allows you to execute Cypher queries, Neo4j’s graph query language. Here’s a simple example to create a node and a relationship:

```cypher
// Create a person node
CREATE (p:Person {name: 'Alice'})

// Create another person node
CREATE (q:Person {name: 'Bob'})

// Create a relationship between Alice and Bob
MATCH (p:Person {name: 'Alice'}), (q:Person {name: 'Bob'})
CREATE (p)-[:KNOWS]->(q)

// Visualize the graph
RETURN p, q
```

To run this query:

1. Copy the code into the Neo4j Browser editor.
2. Click the "play" button (execute).
3. The browser will display the resulting graph, showing Alice and Bob connected by a "KNOWS" relationship.

### Understanding Neo4j Bloom

Neo4j Bloom is a data exploration and visualization tool integrated within Neo4j Desktop. To access Bloom:

1. Start a Neo4j database within Neo4j Desktop.
2. Click the "Bloom" button next to the database.

Bloom provides various visualizations, such as node degree distributions and path patterns, to help you understand the structure and characteristics of your graph data. It’s especially useful for exploratory data analysis and gaining insights from your graph database.

### Troubleshooting

* **Port Conflicts:** Neo4j uses port 7687 by default. If another application is using this port, you’ll need to configure Neo4j to use a different port. This can be done in the Neo4j Desktop settings.
* **Java Version:** Neo4j requires a compatible Java version. Neo4j Desktop typically handles this, but if you encounter issues, ensure you have a supported Java version installed.
* **Permissions:** On Linux, ensure you have the necessary permissions to install and run Neo4j Desktop. Use `sudo` where appropriate.

Explore the Neo4j Browser and Bloom to fully grasp the capabilities of your newly installed Neo4j environment.
