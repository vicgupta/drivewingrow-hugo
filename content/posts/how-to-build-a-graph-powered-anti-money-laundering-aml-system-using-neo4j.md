---
title: "How to Build a Graph-Powered Anti-Money Laundering AML System using Neo4j"
date: 2026-01-14T20:54:45-05:00
author: "Kay"
categories:
  - banking
  - banking-use-cases-with-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Graph-Powered-Anti-Money-Laundering-AML-System-using-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Graph-Powered-Anti-Money-Laundering-AML-System-using-Neo4j-1024x512.jpg"
slug: "how-to-build-a-graph-powered-anti-money-laundering-aml-system-using-neo4j"
---
Table of Contents

[Toggle](#)

* [How to Build a Graph-Powered Anti-Money Laundering AML System using Neo4j](#How_to_Build_a_Graph-Powered_Anti-Money_Laundering_AML_System_using_Neo4j)
  + [Setting up Neo4j](#Setting_up_Neo4j)
  + [Data Model](#Data_Model)
  + [Creating Initial Data](#Creating_Initial_Data)
  + [Graph Traversal for Suspicious Activity Detection](#Graph_Traversal_for_Suspicious_Activity_Detection)
  + [Adding Additional Features](#Adding_Additional_Features)

## How to Build a Graph-Powered Anti-Money Laundering AML System using Neo4j

Ever wonder how a seemingly innocuous transaction can be linked to a complex web of illicit financial activity? Graph databases, particularly Neo4j, offer a powerful solution for combating money laundering by revealing hidden relationships and patterns that traditional relational databases often miss.

Graph databases represent data as nodes (entities) and relationships (connections between entities), making them ideally suited for AML. Unlike relational databases that require complex joins to uncover connections, graph databases traverse relationships directly, enabling the rapid identification of suspicious networks and actors involved in money laundering schemes.

### Setting up Neo4j

1. **Download and Install:** Download the Neo4j Desktop application from the official website (<https://neo4j.com/download/>). Follow the installation instructions for your operating system.
2. **Start Neo4j:** Launch Neo4j Desktop and create a new project. Neo4j will provide a default `neo4j` user with the password `neo4j`.
3. **Connect:** Use the Neo4j Browser, accessible at `http://localhost:7474/`, to connect to your Neo4j instance.

### Data Model

For this example, we’ll use a simplified data model. The nodes will represent:

* **Person:** Individuals involved in transactions. Properties: `id`, `name`.
* **Account:** Bank accounts used for transfers. Properties: `id`, `accountNumber`, `bank`.
* **Transaction:** Financial transactions. Properties: `id`, `amount`, `date`, `currency`.

The relationships will represent:

* `OWNS`: A Person owns an Account.
* `MADE_TRANSACTION`: A Person made a Transaction.
* `RECEIVED_TRANSACTION`: A Person received a Transaction.
* `TRANSFER_TO`: A Transaction transferred funds to an Account.
* `TRANSFER_FROM`: A Transaction transferred funds from an Account.

### Creating Initial Data

Using the Neo4j Browser, execute the following Cypher queries to create the initial data:

```cypher
// Create Persons
CREATE (p1:Person {id: 'P1', name: 'Alice'})
CREATE (p2:Person {id: 'P2', name: 'Bob'})
CREATE (p3:Person {id: 'P3', name: 'Charlie'})
CREATE (p4:Person {id: 'P4', name: 'David'})
CREATE (p5:Person {id: 'P5', name: 'Eve'})

// Create Accounts
CREATE (a1:Account {id: 'A1', accountNumber: '12345', bank: 'BankAlpha'})
CREATE (a2:Account {id: 'A2', accountNumber: '67890', bank: 'BankBeta'})
CREATE (a3:Account {id: 'A3', accountNumber: '11223', bank: 'BankAlpha'})

// Create Transactions
CREATE (t1:Transaction {id: 'T1', amount: 1000, date: '2023-10-26', currency: 'USD'})
CREATE (t2:Transaction {id: 'T2', amount: 500, date: '2023-10-27', currency: 'USD'})
CREATE (t3:Transaction {id: 'T3', amount: 2000, date: '2023-10-28', currency: 'USD'})
CREATE (t4:Transaction {id: 'T4', amount: 300, date: '2023-10-29', currency: 'USD'})

// Create Relationships
CREATE (p1)-[:OWNS]->(a1)
CREATE (p2)-[:OWNS]->(a2)
CREATE (p3)-[:OWNS]->(a3)

CREATE (p1)-[:MADE_TRANSACTION]->(t1)
CREATE (p2)-[:RECEIVED_TRANSACTION]->(t1)
CREATE (t1)-[:TRANSFER_TO]->(a2)

CREATE (p2)-[:MADE_TRANSACTION]->(t2)
CREATE (p3)-[:RECEIVED_TRANSACTION]->(t2)
CREATE (t2)-[:TRANSFER_TO]->(a3)

CREATE (p3)-[:MADE_TRANSACTION]->(t3)
CREATE (p4)-[:RECEIVED_TRANSACTION]->(t3)
CREATE (t3)-[:TRANSFER_TO]->(a1)

CREATE (p4)-[:MADE_TRANSACTION]->(t4)
CREATE (p5)-[:RECEIVED_TRANSACTION]->(t4)
CREATE (t4)-[:TRANSFER_TO]->(a2)
```

### Graph Traversal for Suspicious Activity Detection

Now, let’s craft some Cypher queries to detect potential suspicious activity.

**1. Find all transactions involving a specific person:**

```cypher
MATCH (p:Person {name: 'Alice'})-[:MADE_TRANSACTION|RECEIVED_TRANSACTION]->(t:Transaction)
RETURN t
```

This query finds all transactions where Alice either made or received money. Analyzing these transactions in conjunction with the other parties involved and the amounts can reveal unusual patterns.

**2. Identify accounts involved in multiple transactions from different people (potential layering):**

```cypher
MATCH (a:Account)-[:TRANSFER_TO]->(t:Transaction)-[:MADE_TRANSACTION]->(p:Person)
WITH a, collect(p) AS involved_persons
WHERE size(involved_persons) > 2 // Accounts used by more than 2 people
RETURN a, involved_persons
```

This query identifies accounts that are used in transactions made by several different individuals. This is a classic indication of layering – obscuring the source of funds by moving them through multiple accounts.

**3. Detect potential ‘smurfing’ (breaking up large transactions into smaller ones):**

```cypher
MATCH (p:Person)-[:MADE_TRANSACTION]->(t:Transaction)
WITH p, collect(t.amount) AS transaction_amounts
WHERE reduce(sum = 0, amt IN transaction_amounts | sum + amt) > 10000 // Total amount > $10,000
RETURN p
```

This query identifies individuals who have made a series of smaller transactions that, when aggregated, exceed a predetermined threshold (e.g., $10,000). This helps detect "smurfing," where large sums are broken down into smaller transactions to avoid reporting requirements.

**4. Find paths of transactions between two persons (money flow analysis):**

```cypher
MATCH p=shortestPath((p1:Person {name: 'Alice'})-[*..6]->(p2:Person {name: 'Eve'}))
RETURN p
```

This query finds the shortest path of transactions linking Alice and Eve. The `[*..6]` limits the path length to 6 hops, which can be adjusted based on the complexity of expected money laundering schemes. The path itself shows the accounts and transactions involved, providing a clear picture of the money flow.

### Adding Additional Features

* **Risk Scoring:** Assign risk scores to persons, accounts, and transactions based on various factors (e.g., geographic location, transaction history, industry).
* **Real-time Monitoring:** Integrate Neo4j with real-time transaction streams to detect suspicious activity as it happens.
* **Machine Learning:** Utilize Neo4j’s graph algorithms and integration with machine learning libraries to predict and prevent money laundering.
* **Visualization:** Employ Neo4j Bloom or other visualization tools to provide intuitive interfaces for AML analysts.

To deepen your understanding, explore Neo4j’s documentation and experiment with different graph queries to tailor your AML system to specific risks.
