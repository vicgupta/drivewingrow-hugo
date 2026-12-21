---
title: "How to Detect Simple Fraud Patterns using Neo4j"
date: 2026-01-14T20:54:59-05:00
author: "Kay"
categories:
  - banking
  - banking-use-cases-with-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Detect-Simple-Fraud-Patterns-using-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Detect-Simple-Fraud-Patterns-using-Neo4j-1024x512.jpg"
slug: "how-to-detect-simple-fraud-patterns-using-neo4j"
---
Table of Contents

[Toggle](#)

* [How to Detect Simple Fraud Patterns using Neo4j](#How_to_Detect_Simple_Fraud_Patterns_using_Neo4j)
  + [Setting Up Your Neo4j Environment](#Setting_Up_Your_Neo4j_Environment)
  + [Data Model and Initial Data Insertion](#Data_Model_and_Initial_Data_Insertion)
  + [Detecting Anomalous Transaction Patterns](#Detecting_Anomalous_Transaction_Patterns)
  + [Identifying Transactions Involving Multiple Accounts](#Identifying_Transactions_Involving_Multiple_Accounts)
  + [Using Python and the Neo4j Driver](#Using_Python_and_the_Neo4j_Driver)
  + [Further Exploration](#Further_Exploration)

## How to Detect Simple Fraud Patterns using Neo4j

Have you ever considered how graph databases can be leveraged to unmask hidden connections and detect fraudulent activities? Graph databases, particularly Neo4j, offer a powerful approach to fraud detection by visualizing and analyzing relationships between entities, which is a significant departure from traditional relational database methods. This approach allows us to identify patterns that would be difficult or impossible to detect using conventional methods focused on individual records.

### Setting Up Your Neo4j Environment

Before diving into the code, you’ll need a Neo4j environment. If you don’t already have one, you can download and install Neo4j Desktop from the Neo4j website (<https://neo4j.com/download/>). Once installed, start a Neo4j instance. For this example, we’ll assume you’re using Neo4j Browser, accessible through your web browser once the instance is running. You can also interact with Neo4j using drivers in various programming languages like [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), Java, etc., which we’ll demonstrate later.

### Data Model and Initial Data Insertion

Let’s define a simple data model for our fraud detection scenario. We’ll have three node labels: `Person`, `Transaction`, and `Account`. `Person` represents individuals, `Transaction` represents financial transactions, and `Account` represents bank accounts. The relationships will be: `PERSON-[:MADE]->TRANSACTION`, `TRANSACTION-[:INVOLVES]->ACCOUNT`, and `PERSON-[:OWNS]->ACCOUNT`.

Now, let’s insert some initial data to populate our graph. This Cypher query creates a few people, accounts, transactions, and relationships between them.

```cypher
// Create some people
CREATE (p1:Person {name: 'Alice'})
CREATE (p2:Person {name: 'Bob'})
CREATE (p3:Person {name: 'Charlie'})
CREATE (p4:Person {name: 'David'})

// Create some accounts
CREATE (a1:Account {accountNumber: '12345'})
CREATE (a2:Account {accountNumber: '67890'})
CREATE (a3:Account {accountNumber: '13579'})

// Create some transactions
CREATE (t1:Transaction {amount: 100, timestamp: datetime("2024-10-26T10:00:00")})
CREATE (t2:Transaction {amount: 200, timestamp: datetime("2024-10-26T11:00:00")})
CREATE (t3:Transaction {amount: 50, timestamp: datetime("2024-10-26T12:00:00")})
CREATE (t4:Transaction {amount: 300, timestamp: datetime("2024-10-26T13:00:00")})
CREATE (t5:Transaction {amount: 150, timestamp: datetime("2024-10-26T14:00:00")})
CREATE (t6:Transaction {amount: 250, timestamp: datetime("2024-10-26T15:00:00")})

// Create relationships
CREATE (p1)-[:OWNS]->(a1)
CREATE (p2)-[:OWNS]->(a2)
CREATE (p3)-[:OWNS]->(a3)
CREATE (p1)-[:MADE]->(t1)
CREATE (t1)-[:INVOLVES]->(a1)
CREATE (p2)-[:MADE]->(t2)
CREATE (t2)-[:INVOLVES]->(a2)
CREATE (p3)-[:MADE]->(t3)
CREATE (t3)-[:INVOLVES]->(a3)
CREATE (p4)-[:MADE]->(t4)
CREATE (t4)-[:INVOLVES]->(a2)
CREATE (p2)-[:MADE]->(t5)
CREATE (t5)-[:INVOLVES]->(a3)
CREATE (p4)-[:MADE]->(t6)
CREATE (t6)-[:INVOLVES]->(a2)
```

### Detecting Anomalous Transaction Patterns

One common fraud pattern involves multiple people making transactions into the same account within a short timeframe. Let’s write a Cypher query to identify this:

```cypher
MATCH (p:Person)-[:MADE]->(t:Transaction)-[:INVOLVES]->(a:Account)
WITH a, collect(p) AS makers
WHERE size(makers) > 1 AND datetime(t.timestamp) >= datetime("2024-10-26T10:00:00") AND datetime(t.timestamp) <= datetime("2024-10-26T15:00:00")
RETURN a, makers
```

This query finds accounts that have received transactions from more than one person within the specified timeframe. The `collect(p)` function gathers all the `Person` nodes involved in transactions to the same account. The `size(makers) > 1` clause identifies accounts with multiple "makers." The time filter ensures we’re only looking at transactions within a defined period.

### Identifying Transactions Involving Multiple Accounts

Another fraud pattern can involve a person making transactions to several different accounts. The following Cypher query identifies this pattern:

```cypher
MATCH (p:Person)-[:MADE]->(t:Transaction)-[:INVOLVES]->(a:Account)
WITH p, collect(a) AS accounts
WHERE size(accounts) > 1
RETURN p, accounts
```

This query lists individuals who have transacted with more than one account. The `collect(a)` function gathers all the `Account` nodes a person has interacted with. `size(accounts) > 1` signifies that a person has dealt with multiple accounts, which may warrant further investigation.

### Using Python and the Neo4j Driver

To automate these checks and integrate them into a larger fraud detection system, we can use the Neo4j driver for Python. First, install the driver:

```bash
pip install neo4j
```

Then, the following Python code connects to the database, executes the query, and prints the results:

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"  # Replace with your Neo4j connection URI
username = "neo4j"  # Replace with your Neo4j username
password = "your_password"  # Replace with your Neo4j password

driver = GraphDatabase.driver(uri, auth=(username, password))

def detect_multiple_makers(driver):
    with driver.session() as session:
        query = """
        MATCH (p:Person)-[:MADE]->(t:Transaction)-[:INVOLVES]->(a:Account)
        WITH a, collect(p) AS makers
        WHERE size(makers) > 1 AND datetime(t.timestamp) >= datetime("2024-10-26T10:00:00") AND datetime(t.timestamp) <= datetime("2024-10-26T15:00:00")
        RETURN a, makers
        """
        results = session.run(query)
        for record in results:
            print(f"Account: {record['a'].properties['accountNumber']}, Makers: {record['makers']}")

def detect_multiple_accounts(driver):
    with driver.session() as session:
        query = """
        MATCH (p:Person)-[:MADE]->(t:Transaction)-[:INVOLVES]->(a:Account)
        WITH p, collect(a) AS accounts
        WHERE size(accounts) > 1
        RETURN p, accounts
        """
        results = session.run(query)
        for record in results:
            print(f"Person: {record['p'].properties['name']}, Accounts: {record['accounts']}")

detect_multiple_makers(driver)
detect_multiple_accounts(driver)

driver.close()
```

This script demonstrates how to connect to Neo4j, execute the Cypher queries, and retrieve the results. Remember to replace the placeholder values for the URI, username, and password with your actual Neo4j credentials.

### Further Exploration

These are just a few examples of how Neo4j can be used for fraud detection. More sophisticated patterns can be identified by exploring relationships of relationships (e.g., identifying a chain of transactions between multiple accounts), utilizing graph algorithms (e.g., community detection to find groups of related individuals), and incorporating machine learning techniques to score nodes and relationships based on their risk profile.

Explore the graph to uncover more complex fraud patterns.
