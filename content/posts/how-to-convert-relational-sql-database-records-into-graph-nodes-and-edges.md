---
title: "How-to convert relational SQL database records into graph nodes and edges"
date: 2026-01-10T12:00:45-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-convert-relational-SQL-database-records-into-graph-nodes-and-edges-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-convert-relational-SQL-database-records-into-graph-nodes-and-edges-1024x512.jpg"
slug: "how-to-convert-relational-sql-database-records-into-graph-nodes-and-edges"
---
Imagine unlocking hidden relationships within your relational database that traditional queries simply can’t reveal – that’s the power of converting relational data into a graph. Graph databases excel at representing and querying relationships, and transforming your existing SQL data is a powerful way to leverage this capability. This process involves identifying entities as nodes and relationships between them as edges, effectively translating a tabular structure into a network.

The transformation from a relational SQL database to a graph involves identifying the entities that will become nodes and the relationships between those entities that will become edges. Nodes represent individual data points, while edges represent the connections between them, creating a visual and queryable representation of the data’s interconnectedness. This shift allows for efficient traversal and analysis of complex relationships that are often cumbersome to handle with traditional SQL queries.

**Installation and Prerequisites**

For demonstration purposes, we’ll use [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) and the `neo4j` library to interact with a Neo4j graph database. Neo4j is a popular graph database management system.

1. **Install Neo4j:** Download and install Neo4j Desktop from <https://neo4j.com/download/>. Follow the installation instructions for your operating system.
2. **Install the Neo4j Python Driver:**

   ```bash
   pip install neo4j
   ```

**Conceptual Example: Customers and Orders**

Let’s assume a simple relational database with two tables: `Customers` and `Orders`.

* **Customers:** `CustomerID`, `Name`, `City`
* **Orders:** `OrderID`, `CustomerID`, `OrderDate`, `TotalAmount`

In this scenario, `Customers` and `Orders` become nodes, and the relationship between them (a customer places an order) becomes an edge.

**Python Code for Conversion**

```python
from neo4j import GraphDatabase

# Neo4j connection details - replace with your credentials
uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"  # Replace with your Neo4j password

# Connect to Neo4j
driver = GraphDatabase.driver(uri, auth=(username, password))

def create_graph_from_sql(driver):
    """
    Converts data from SQL tables (Customers and Orders in this example)
    to a Neo4j graph.
    """

    with driver.session() as session:
        # Create Customer nodes
        session.run("""
            CREATE (c:Customer)
            SET c.CustomerID = row.CustomerID,
                c.Name = row.Name,
                c.City = row.City
            RETURN c
        """, result_per_row=True)
        
        # Create Order nodes
        session.run("""
            CREATE (o:Order)
            SET o.OrderID = row.OrderID,
                o.OrderDate = row.OrderDate,
                o.TotalAmount = row.TotalAmount
            RETURN o
        """, result_per_row=True)

        # Create relationships between Customers and Orders
        session.run("""
            MATCH (c:Customer), (o:Order)
            WHERE c.CustomerID = o.CustomerID
            CREATE (c)-[:PLACED]->(o)
        """)

# Example Usage - Assuming you've fetched data from your SQL database
# You would replace this with your actual SQL query execution and data retrieval
def fetch_customers_from_sql():
    # Placeholder - replace with your SQL query to fetch customer data
    return [
        {"CustomerID": 1, "Name": "Alice", "City": "New York"},
        {"CustomerID": 2, "Name": "Bob", "City": "London"},
    ]

def fetch_orders_from_sql():
    # Placeholder - replace with your SQL query to fetch order data
    return [
        {"OrderID": 101, "CustomerID": 1, "OrderDate": "2023-01-15", "TotalAmount": 100.00},
        {"OrderID": 102, "CustomerID": 2, "OrderDate": "2023-02-20", "TotalAmount": 250.00},
        {"OrderID": 103, "CustomerID": 1, "OrderDate": "2023-03-10", "TotalAmount": 75.00},
    ]

if __name__ == "__main__":
    customers = fetch_customers_from_sql()
    orders = fetch_orders_from_sql()

    create_graph_from_sql(driver)

    driver.close()

    print("Graph created successfully!")
```

**Explanation:**

1. **Connection:** The code establishes a connection to the Neo4j graph database using the provided URI, username, and password.
2. **Node Creation:** Cypher queries (`CREATE (c:Customer)`) are used to create nodes representing customers and orders. The `SET` clause assigns properties (e.g., `c.Name = row.Name`) to each node based on the data fetched from the SQL database. `result_per_row=True` is included to facilitate fetching results within the session.
3. **Relationship Creation:** Another Cypher query (`MATCH (c:Customer), (o:Order)`) finds existing customer and order nodes, and the `CREATE (c)-[:PLACED]->(o)` clause creates a directed relationship (an edge) named "PLACED" from the customer node to the order node. The `WHERE` clause links the nodes based on the `CustomerID`.
4. **Data Fetching:** The placeholder functions `fetch_customers_from_sql()` and `fetch_orders_from_sql()` represent the process of querying your SQL database and retrieving the data. You would replace these with actual SQL queries appropriate for your database schema.

**Effectiveness**

This approach unlocks powerful analytical capabilities by explicitly representing relationships. Graph traversal becomes efficient, revealing connections that are difficult to query with SQL. Furthermore, this method improves data understanding and visualization, making insights more accessible.

Explore the interconnectedness of your data by experimenting with graph queries to uncover hidden patterns and relationships.
