---
title: "How to Build a Basic Customer 360 View with Neo4j"
date: 2026-01-14T20:54:58-05:00
author: "Kay"
categories:
  - banking
  - banking-use-cases-with-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Basic-Customer-360-View-with-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Basic-Customer-360-View-with-Neo4j-1024x512.jpg"
slug: "how-to-build-a-basic-customer-360-view-with-neo4j"
---
Table of Contents

[Toggle](#)

* [How to Build a Basic Customer 360 View with Neo4j](#How_to_Build_a_Basic_Customer_360_View_with_Neo4j)
  + [Setting up Neo4j](#Setting_up_Neo4j)
  + [Data Model Design](#Data_Model_Design)
  + [Creating the Graph](#Creating_the_Graph)
  + [Querying the Graph for a Customer 360 View](#Querying_the_Graph_for_a_Customer_360_View)
  + [Expanding the Customer 360 View](#Expanding_the_Customer_360_View)
  + [Considerations](#Considerations)

## How to Build a Basic Customer 360 View with Neo4j

Ever wondered how businesses seamlessly combine customer data from disparate sources to deliver personalized experiences?

A Customer 360 view consolidates data from various touchpoints – marketing, sales, support, and more – into a unified profile for each customer. This provides a holistic understanding of their behavior, preferences, and needs, allowing for more targeted interactions and improved customer satisfaction.

### Setting up Neo4j

For this guide, we’ll assume you have a Neo4j instance running, either locally or in the cloud. You can download Neo4j Desktop for a local installation or use a cloud service like Neo4j Aura. If you’re using Neo4j Desktop, ensure a database is created and running. This tutorial will utilize Cypher, Neo4j’s query language.

### Data Model Design

Before we dive into the code, let’s define our basic data model. We’ll represent customers, their orders, support tickets, and marketing campaigns as nodes. Relationships will connect these nodes to establish the connections between them.

* **Customer Node:** Represents a customer with properties like `customerId`, `firstName`, `lastName`, `email`, and `phoneNumber`.
* **Order Node:** Represents an order placed by a customer, with properties like `orderId` and `orderDate`.
* **SupportTicket Node:** Represents a support ticket raised by a customer, with properties like `ticketId` and `description`.
* **MarketingCampaign Node:** Represents a marketing campaign a customer has been exposed to, with properties like `campaignId` and `campaignName`.

### Creating the Graph

The following Cypher code creates these node labels and some example data:

```cypher
// Create Customer nodes
CREATE (c1:Customer {customerId: '123', firstName: 'Alice', lastName: 'Smith', email: 'alice.smith@example.com', phoneNumber: '555-123-4567'})
CREATE (c2:Customer {customerId: '456', firstName: 'Bob', lastName: 'Johnson', email: 'bob.johnson@example.com', phoneNumber: '555-987-6543'})

// Create Order nodes
CREATE (o1:Order {orderId: 'A101', orderDate: '2023-10-26'})
CREATE (o2:Order {orderId: 'A102', orderDate: '2023-10-27'})
CREATE (o3:Order {orderId: 'B101', orderDate: '2023-10-28'})

// Create SupportTicket nodes
CREATE (t1:SupportTicket {ticketId: 'T001', description: 'Issue with order A101'})
CREATE (t2:SupportTicket {ticketId: 'T002', description: 'Question about campaign X'})

// Create MarketingCampaign nodes
CREATE (m1:MarketingCampaign {campaignId: 'X', campaignName: 'Summer Sale'})
CREATE (m2:MarketingCampaign {campaignId: 'Y', campaignName: 'New Product Launch'})

// Create Relationships
CREATE (c1)-[:PLACED]->(o1)
CREATE (c1)-[:PLACED]->(o2)
CREATE (c2)-[:PLACED]->(o3)
CREATE (c1)-[:HAS_TICKET]->(t1)
CREATE (c2)-[:HAS_TICKET]->(t2)
CREATE (c1)-[:EXPOSED_TO]->(m1)
CREATE (c2)-[:EXPOSED_TO]->(m2)
```

This code snippet first creates the nodes representing customers, orders, support tickets, and marketing campaigns. Then, it establishes relationships between these nodes, such as a customer placing an order, having a support ticket, or being exposed to a marketing campaign.

### Querying the Graph for a Customer 360 View

Now, let’s query the graph to retrieve a basic Customer 360 view for Alice Smith (customerId ‘123’).

```cypher
MATCH (c:Customer {customerId: '123'})
OPTIONAL MATCH (c)-[r:PLACED]->(o:Order)
OPTIONAL MATCH (c)-[r:HAS_TICKET]->(t:SupportTicket)
OPTIONAL MATCH (c)-[r:EXPOSED_TO]->(m:MarketingCampaign)
RETURN
    c {.*},
    collect(o) AS Orders,
    collect(t) AS SupportTickets,
    collect(m) AS MarketingCampaigns
```

Let’s break down this query:

* `MATCH (c:Customer {customerId: '123'})`: This finds the Customer node with the specified `customerId`.
* `OPTIONAL MATCH (c)-[r:PLACED]->(o:Order)`: This finds all Order nodes connected to the customer through a `PLACED` relationship. `OPTIONAL` allows the query to proceed even if the customer has no orders.
* `OPTIONAL MATCH (c)-[r:HAS_TICKET]->(t:SupportTicket)`: This finds all SupportTicket nodes connected to the customer through a `HAS_TICKET` relationship.
* `OPTIONAL MATCH (c)-[r:EXPOSED_TO]->(m:MarketingCampaign)`: This finds all MarketingCampaign nodes connected to the customer through an `EXPOSED_TO` relationship.
* `RETURN c {.*}, collect(o) AS Orders, collect(t) AS SupportTickets, collect(m) AS MarketingCampaigns`: This returns the customer’s properties, along with lists of their orders, support tickets, and marketing campaigns. The `collect()` function aggregates related nodes into lists.

### Expanding the Customer 360 View

This is a basic example. You can expand the Customer 360 view significantly by:

* **Adding more node labels:** Introduce nodes for things like website visits, product reviews, loyalty program participation, etc.
* **Including more properties:** Add more relevant properties to each node to capture more granular data.
* **Using more complex relationships:** Define relationships with properties to capture details about the interaction (e.g., a `PLACED` relationship might have a `shippingAddress` property).
* **Leveraging graph algorithms:** Utilize Neo4j’s graph algorithms (e.g., PageRank, community detection) to uncover hidden patterns and insights. For example, identifying customers with similar purchase patterns.

### Considerations

* **Data Integration:** Integrating data from disparate systems is a critical challenge. You’ll need strategies for data cleansing, transformation, and loading. Neo4j’s APOC library provides tools for data import.
* **Scalability:** As your data grows, consider Neo4j’s clustering capabilities to ensure scalability and performance.
* **Security:** Implement appropriate security measures to protect sensitive customer data.

Explore Neo4j’s documentation and community resources to delve deeper into building sophisticated Customer 360 solutions.

Start building your Customer 360 view today to unlock valuable insights and improve customer experiences.
