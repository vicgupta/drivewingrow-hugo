---
title: "How to start the Neo4j database server"
date: 2026-01-14T21:13:13-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-start-the-Neo4j-database-server-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-start-the-Neo4j-database-server-1024x512.jpg"
slug: "how-to-start-the-neo4j-database-server"
---
Neo4j, a graph database, can unlock powerful insights from your data, but getting it up and running is the crucial first step.

Neo4j is a native graph database, meaning it’s specifically designed to store and manage data as interconnected nodes and relationships, unlike relational databases that primarily focus on tables. This foundational difference allows Neo4j to efficiently handle complex relationships and queries that would be cumbersome in traditional databases.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Starting the Neo4j Server](#Starting_the_Neo4j_Server)
* [Connecting to the Neo4j Browser](#Connecting_to_the_Neo4j_Browser)

### Installation

The installation process varies depending on your operating system. Neo4j offers packages for Windows, macOS, and Linux. Detailed instructions are available on the Neo4j website: <https://neo4j.com/download/>.

For demonstration purposes, we’ll assume a standard installation on a Linux-based system, which often involves downloading a `.deb` or `.rpm` package and using your system’s package manager. The steps will then be generalized.

### Starting the Neo4j Server

There are several ways to start the Neo4j server, each offering varying degrees of control and configuration. We will cover the core methods and illustrate them with commands you can adapt to your environment.

**1. Using the `neo4j` command-line tool**

This is the most common and straightforward method. After installation, a `neo4j` command-line tool is typically available. This tool manages all aspects of the Neo4j server lifecycle: starting, stopping, restarting, and checking status.

* **Starting the Server:**

  The simplest way to start the server is using:

  ```bash
  neo4j start
  ```

  This command initiates the server using the default configuration. You’ll likely be prompted for the Neo4j password if you haven’t changed it from the default.
* **Starting with a Specific Configuration File:**

  Neo4j’s behavior is governed by a configuration file, usually located at `/etc/neo4j/neo4j.conf` or a similar path based on your installation. To start the server using a specific configuration file, use:

  ```bash
  neo4j start --config-file=/path/to/your/neo4j.conf
  ```

  Replace `/path/to/your/neo4j.conf` with the actual path to your configuration file.
* **Starting in Debug Mode:**

  For troubleshooting or development purposes, you might want to start the server in debug mode. This provides verbose logging and other diagnostic information:

  ```bash
  neo4j start --debug
  ```
* **Checking the Server Status:**

  Before attempting to connect, verify that the server is running. Use the following command:

  ```bash
  neo4j status
  ```

  This command will display the server’s status (e.g., "Running," "Stopped," "Starting," "Stopping"). It also shows the Neo4j version and the port it’s listening on.

**2. Using Systemd (on Linux systems with systemd)**

If your Linux system uses systemd (most modern distributions do), Neo4j usually provides a systemd service file. This allows you to manage Neo4j as a system service, similar to how you manage other system components.

* **Starting the Service:**

  ```bash
  sudo systemctl start neo4j
  ```
* **Stopping the Service:**

  ```bash
  sudo systemctl stop neo4j
  ```
* **Restarting the Service:**

  ```bash
  sudo systemctl restart neo4j
  ```
* **Checking the Service Status:**

  ```bash
  sudo systemctl status neo4j
  ```

  The `systemctl status neo4j` command will display detailed information about the service, including its status, PID, memory usage, and any recent log messages.

**3. Using the `neo4j-admin` tool**

The `neo4j-admin` tool is a powerful command-line utility for performing administrative tasks on a running Neo4j instance. While primarily used for maintenance, it can also be used (with caution) to manage the server. It requires the server to already be running.

* **Starting the server via admin tool (discouraged for initial startup):** While technically possible in some scenarios, starting the server directly with `neo4j-admin` is not the typical or recommended approach for initial server startup. It’s better suited for specialized administration tasks.

**Configuration File Considerations**

The `neo4j.conf` file is crucial for customizing Neo4j’s behavior. Key configuration options include:

* **`listen_address`:** Specifies the IP address the server listens on. The default is `0.0.0.0` (all interfaces).
* **`port`:** Specifies the port the server listens on. The default is `7687`.
* **`bolt_listen_address`:** Specifies the IP address for the Bolt protocol (used by Neo4j drivers).
* **`bolt_port`:** Specifies the port for the Bolt protocol. The default is `7687`.
* **`db_path`:** Specifies the directory where the graph database data is stored.
* **`http_listen_address`:** Specifies the IP address for the HTTP interface (used by the Neo4j Browser).
* **`http_port`:** Specifies the port for the HTTP interface. The default is `7687`.
* **`auth_enabled`:** Enables or disables authentication.

**Example `neo4j.conf` snippet:**

```properties
# Listen on all interfaces
listen_address=0.0.0.0

# HTTP port
http_port=7687

# Bolt port
bolt_port=7687

# Database path
db_path=/var/lib/neo4j/data
```

### Connecting to the Neo4j Browser

Once the server is running, you can connect to it using the Neo4j Browser, a web-based interface for interacting with the database. Open your web browser and navigate to `http://localhost:7687`. You will be prompted for the username (`neo4j`) and password (the default is `neo4j`, but you should change it for security).

Explore the Neo4j Browser to execute Cypher queries, visualize your graph data, and familiarize yourself with the database’s capabilities. Remember to change the default password for enhanced security.

Discover the intricate relationships within your data by exploring Neo4j’s features.
