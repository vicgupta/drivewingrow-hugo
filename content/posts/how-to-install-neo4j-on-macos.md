---
title: "How to install Neo4j on macOS"
date: 2026-01-14T21:13:14-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-install-Neo4j-on-macOS-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-install-Neo4j-on-macOS-1024x512.jpg"
slug: "how-to-install-neo4j-on-macos"
---
Neo4j, the leading graph database, offers a powerful way to model and query relationships within your data – but getting it up and running locally can seem daunting.

Neo4j is a native graph database, meaning it’s designed from the ground up to store and manage data as nodes and relationships, unlike relational databases which require complex joins to represent connections. This fundamental difference allows for highly efficient querying of interconnected data, making it ideal for applications like social networks, recommendation engines, and knowledge graphs.

Here’s a comprehensive guide to installing Neo4j on macOS. We’ll cover using the pre-built package, verifying the installation, and running a basic query.

Table of Contents

[Toggle](#)

* [Installation using the Neo4j Package](#Installation_using_the_Neo4j_Package)
* [Verifying the Installation](#Verifying_the_Installation)
* [Connecting with Neo4j using Neo4j Driver (Python Example)](#Connecting_with_Neo4j_using_Neo4j_Driver_Python_Example)

### Installation using the Neo4j Package

The easiest way to install Neo4j on macOS is using the pre-built package provided by Neo4j.

1. **Download the Package:** Navigate to the Neo4j download page (<https://neo4j.com/download/>) and download the package for macOS. Make sure you select the correct version – typically the "Desktop" version is suitable for local development.
2. **Install the Package:** Double-click the downloaded `.dmg` file to mount the disk image. Then, drag the Neo4j application icon into your `/Applications` folder.
3. **Start Neo4j:** Open the Neo4j application from your `/Applications` folder. It will likely request permissions to run; grant them. Neo4j will then start, creating a data directory in `/usr/local/var/neo4j/`.
4. **Access Neo4j:** Once started, Neo4j will display a welcome screen in your browser, usually at `http://localhost:7474/`. You will be prompted to set a password for the `neo4j` user. This is crucial for securing your database.

### Verifying the Installation

To confirm that Neo4j is running correctly, you can execute a simple Cypher query using the Neo4j browser.

1. **Open the Neo4j Browser:** Navigate to `http://localhost:7474/` in your web browser.
2. **Authenticate:** Enter the password you set during the initial setup for the `neo4j` user.
3. **Execute a Query:** In the query input field, type the following Cypher query:

   ```cypher
   MATCH (n) RETURN n
   ```

   This query retrieves all nodes in the database. If the installation is successful, you will see a list of nodes, including the default `neo4j` node and the `default` node.

### Connecting with Neo4j using Neo4j Driver (Python Example)

To illustrate how to interact with Neo4j programmatically, let’s use the Neo4j [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) driver. First, you need to install the driver:

```bash
pip install neo4j
```

Now, here’s a Python script that connects to the Neo4j database, creates a node, and then retrieves it:

```python
from neo4j import GraphDatabase

# Replace with your Neo4j username and password
uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_neo4j_password"  # Replace with your actual password

try:
    driver = GraphDatabase.driver(uri, auth=(username, password))

    def create_and_retrieve_node(tx, node_label, node_property_key, node_property_value):
        query = (
            "CREATE (n:" + node_label + " { " + node_property_key + ":$" + node_property_key + " })"
            "RETURN n"
        )
        result = tx.run(query, node_property_value)
        return result.single()

    with driver.session() as session:
        result = session.run(create_and_retrieve_node, "Person", "name", "Alice")
        node = result.data()[0]["n"]
        print(f"Created and retrieved node: {node}")

except Exception as e:
    print(f"An error occurred: {e}")
finally:
    if driver:
        driver.close()
```

**Explanation:**

* **Import `GraphDatabase`:** This imports the necessary class from the `neo4j` library.
* **Connection Parameters:** `uri`, `username`, and `password` define how to connect to your Neo4j database. *Crucially*, replace `"your_neo4j_password"` with the password you set during the Neo4j installation. The default `bolt://localhost:7687` is used for connections.
* **`GraphDatabase.driver()`:** Creates a driver instance to manage the connection pool to Neo4j.
* **`create_and_retrieve_node`:** This function takes a transaction object, a node label, a property key, and a property value as arguments. It constructs and executes a Cypher query to create a node with the specified label and property.
* **`session.run()`:** Executes the Cypher query against the Neo4j database within a session.
* **Error Handling:** The `try...except...finally` block handles potential exceptions during the connection and query execution. It ensures that the driver is closed properly even if errors occur.
* **Driver Closure:** The `finally` block closes the driver, releasing resources.

**To run this script:**

1. Save it as a Python file (e.g., `neo4j_example.py`).
2. Replace `"your_neo4j_password"` with your actual Neo4j password.
3. Run it from your terminal: `python neo4j_example.py`

The script will connect to Neo4j, create a node labeled "Person" with the property "name" set to "Alice", and then retrieve and print the newly created node. This demonstrates a basic interaction with the Neo4j database from a Python application.

Explore the Neo4j documentation to learn more about Cypher and the driver APIs.
