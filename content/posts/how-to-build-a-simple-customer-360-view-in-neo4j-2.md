---
title: "How to Build a Simple Customer 360 View in Neo4j"
date: 2026-01-11T16:00:22-05:00
author: "Kay"
categories:
  - insurance
  - insurance-use-cases-with-neo4j-insurance
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Simple-Customer-360-View-in-Neo4j-2-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Simple-Customer-360-View-in-Neo4j-2-1024x512.jpg"
slug: "how-to-build-a-simple-customer-360-view-in-neo4j-2"
---
Table of Contents

[Toggle](#)

* [How to Build a Simple Customer 360 View in Neo4j](#How_to_Build_a_Simple_Customer_360_View_in_Neo4j)
  + [Prerequisites & Installation](#Prerequisites_Installation)
  + [Data Modeling & Graph Creation](#Data_Modeling_Graph_Creation)
  + [Why This is Effective](#Why_This_is_Effective)

## How to Build a Simple Customer 360 View in Neo4j

Ever wondered how to consolidate fragmented customer data into a unified, insightful view?

A Customer 360 view aims to consolidate all data points related to a single customer into a single, accessible location, enabling a holistic understanding of their interactions, preferences, and behaviors. This unified view breaks down data silos and empowers businesses to personalize experiences, improve service, and drive better business outcomes.

### Prerequisites & Installation

To follow this guide, you’ll need:

1. **Neo4j Desktop:** Download and install Neo4j Desktop from <https://neo4j.com/download-center/#desktop>. This provides a convenient environment for managing Neo4j instances.
2. **Neo4j Driver:** You’ll need a Neo4j driver for your preferred programming language ([Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) is used in the examples below). Install the Python driver using pip: `pip install neo4j`

### Data Modeling & Graph Creation

Let’s model a simplified Customer 360 scenario. We’ll represent customers, their orders, support tickets, and website visits. We’ll use Neo4j’s graph data model to connect these entities.

**1. Defining Nodes (Entities):**

* **Customer:** Holds basic customer information.
* **Order:** Represents a customer order.
* **SupportTicket:** Represents a customer support interaction.
* **WebsiteVisit:** Records a customer’s visit to the website.

**2. Defining Relationships (Connections):**

* **PLACED:** Connects a Customer to an Order.
* **HAS\_TICKET:** Connects a Customer to a SupportTicket.
* **VISITED:** Connects a Customer to a WebsiteVisit.

**3. Initial Data Population (Python Example):**

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"  # Replace with your Neo4j connection details
username = "neo4j"
password = "your_password" #Replace with your Neo4j password

driver = GraphDatabase.driver(uri, auth=(username, password))

def create_customer_360_data(tx, customer_data, order_data, ticket_data, visit_data):
    """Creates customer data, orders, tickets and visits in Neo4j."""

    # Create Customer Nodes
    for customer in customer_data:
        tx.run("CREATE (c:Customer {customerId: $customerId, name: $name, email: $email})",
               customer_id=customer['customerId'], name=customer['name'], email=customer['email'])

    # Create Order Nodes and Relationships
    for order in order_data:
        tx.run("CREATE (o:Order {orderId: $orderId, total: $total, orderDate: $orderDate})",
               orderId=order['orderId'], total=order['total'], orderDate=order['orderDate'])
        tx.run("MATCH (c:Customer {customerId: $customerId}) "
               "CREATE (c)-[:PLACED]->(o)", customerId=order['customerId'])

    # Create Support Ticket Nodes and Relationships
    for ticket in ticket_data:
        tx.run("CREATE (t:SupportTicket {ticketId: $ticketId, subject: $subject, status: $status})",
               ticketId=ticket['ticketId'], subject=ticket['subject'], status=ticket['status'])
        tx.run("MATCH (c:Customer {customerId: $customerId}) "
               "CREATE (c)-[:HAS_TICKET]->(t)", customerId=ticket['customerId'])

    # Create Website Visit Nodes and Relationships
    for visit in visit_data:
        tx.run("CREATE (v:WebsiteVisit {visitId: $visitId, page: $page, timestamp: $timestamp})",
               visitId=visit['visitId'], page=visit['page'], timestamp=visit['timestamp'])
        tx.run("MATCH (c:Customer {customerId: $customerId}) "
               "CREATE (c)-[:VISITED]->(v)", customerId=visit['customerId'])

# Sample Data
customer_data = [
    {'customerId': '1', 'name': 'Alice Smith', 'email': 'alice.smith@example.com'},
    {'customerId': '2', 'name': 'Bob Johnson', 'email': 'bob.johnson@example.com'}
]

order_data = [
    {'orderId': '101', 'total': 120.00, 'orderDate': '2023-10-26', 'customerId': '1'},
    {'orderId': '102', 'total': 55.50, 'orderDate': '2023-11-15', 'customerId': '2'}
]

ticket_data = [
    {'ticketId': 'T001', 'subject': 'Order Inquiry', 'status': 'Open', 'customerId': '1'},
    {'ticketId': 'T002', 'subject': 'Shipping Issue', 'status': 'Resolved', 'customerId': '2'}
]

visit_data = [
    {'visitId': 'V001', 'page': '/products', 'timestamp': '2023-11-20', 'customerId': '1'},
    {'visitId': 'V002', 'page': '/contact', 'timestamp': '2023-11-21', 'customerId': '2'}
]

with driver.session() as session:
    session.execute_write(create_customer_360_data, customer_data, order_data, ticket_data, visit_data)

driver.close()
```

This script first establishes a connection to your Neo4j database. It then defines functions to create the various nodes (Customer, Order, SupportTicket, WebsiteVisit) and relationships (PLACED, HAS\_TICKET, VISITED). Sample data is used to populate the graph. Remember to replace the placeholder password with your actual Neo4j password.

**4. Querying the Graph (Retrieving Customer 360 View):**

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"
username = "neo4j"
password = "your_password"

driver = GraphDatabase.driver(uri, auth=(username, password))

def get_customer_360_view(tx, customerId):
    """Retrieves a Customer 360 view from the graph."""
    query = """
    MATCH (c:Customer {customerId: $customerId})-[:PLACED]->(o:Order)
    MATCH (c)-[:HAS_TICKET]->(t:SupportTicket)
    MATCH (c)-[:VISITED]->(v:WebsiteVisit)
    RETURN c, collect(o) AS Orders, collect(t) AS Tickets, collect(v) AS Visits
    """
    result = tx.run(query, customerId=customerId)
    return result.single()

with driver.session() as session:
    customer_360 = session.run(get_customer_360_view, '1').data()[0]

    customer = customer_360['c']
    orders = customer_360['Orders']
    tickets = customer_360['Tickets']
    visits = customer_360['Visits']

    print(f"Customer: {customer['name']} ({customer['email']})")
    print("Orders:")
    for order in orders:
        print(f"  - Order ID: {order['orderId']}, Total: {order['total']}, Date: {order['orderDate']}")
    print("Tickets:")
    for ticket in tickets:
        print(f"  - Ticket ID: {ticket['ticketId']}, Subject: {ticket['subject']}, Status: {ticket['status']}")
    print("Website Visits:")
    for visit in visits:
        print(f"  - Visit ID: {visit['visitId']}, Page: {visit['page']}, Timestamp: {visit['timestamp']}")

driver.close()
```

This query retrieves a customer’s information along with their associated orders, support tickets, and website visits. `collect()` aggregates the related entities into lists, providing a comprehensive Customer 360 view.

### Why This is Effective

This approach leverages the graph database’s ability to efficiently traverse relationships. It consolidates disparate data points into a unified representation, providing a more complete picture of the customer. The graph structure allows for flexible querying and easy expansion to include more data sources.

Consider exploring the advanced features of Neo4j, such as graph algorithms and APOC procedures, to enhance your Customer 360 view further.

Let’s build upon this foundation to integrate additional data sources and create more personalized customer experiences.
