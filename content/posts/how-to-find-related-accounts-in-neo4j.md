---
title: "How to Find Related Accounts in Neo4j"
date: 2026-01-14T20:54:57-05:00
author: "Kay"
categories:
  - banking
  - banking-use-cases-with-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Find-Related-Accounts-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Find-Related-Accounts-in-Neo4j-1024x512.jpg"
slug: "how-to-find-related-accounts-in-neo4j"
---
Table of Contents

[Toggle](#)

* [How to Find Related Accounts in Neo4j](#How_to_Find_Related_Accounts_in_Neo4j)
  + [Installation](#Installation)
  + [Data Setup](#Data_Setup)
  + [Finding Accounts Followed by a Specific Account](#Finding_Accounts_Followed_by_a_Specific_Account)
  + [Finding Accounts that Follow a Specific Account](#Finding_Accounts_that_Follow_a_Specific_Account)
  + [Finding Accounts with Mutual Followers](#Finding_Accounts_with_Mutual_Followers)
  + [Finding Accounts within a ‘Hop’ Distance](#Finding_Accounts_within_a_%E2%80%98Hop_Distance)
  + [Using Path Finding with gds.path.findShortestPaths (Graph Data Science)](#Using_Path_Finding_with_gdspathfindShortestPaths_Graph_Data_Science)
  + [Conclusion](#Conclusion)

## How to Find Related Accounts in Neo4j

Ever wondered how to uncover hidden connections between seemingly disparate entities within a complex network? Understanding how to efficiently query for related accounts is a foundational skill when working with graph databases like Neo4j.

The power of a graph database lies in its ability to represent relationships explicitly. Finding related accounts involves traversing these relationships to discover connections that might not be immediately obvious through traditional relational database queries; it allows for uncovering patterns and insights based on proximity and shared connections.

### Installation

No specific installation steps are required for this demonstration, assuming you have a working Neo4j instance. You can download and install Neo4j Desktop or Neo4j Aura from the official website (<https://neo4j.com/>). For this example, we will assume a local Neo4j instance is accessible.

### Data Setup

Let’s assume we have a graph database representing social media accounts. We have nodes representing accounts and relationships indicating follows. Here’s a Cypher query to create a sample dataset:

```cypher
CREATE
  (a1:Account {username: 'alice'}),
  (a2:Account {username: 'bob'}),
  (a3:Account {username: 'charlie'}),
  (a4:Account {username: 'david'}),
  (a5:Account {username: 'eve'}),
  (a6:Account {username: 'frank'}),

  (a1)-[:FOLLOWS]->(a2),
  (a1)-[:FOLLOWS]->(a3),
  (a2)-[:FOLLOWS]->(a4),
  (a3)-[:FOLLOWS]->(a4),
  (a4)-[:FOLLOWS]->(a5),
  (a5)-[:FOLLOWS]->(a6),
  (a2)-[:FOLLOWS]->(a6)
```

This query creates six `Account` nodes (a1 through a6) and several `FOLLOWS` relationships between them, simulating a simple social network.

### Finding Accounts Followed by a Specific Account

The most basic related account query involves finding the accounts that a specific account follows. Here’s how to achieve this using Cypher:

```cypher
MATCH (account:Account {username: 'alice'})-[:FOLLOWS]->(followedAccount:Account)
RETURN followedAccount
```

This query matches the `Account` node with the username ‘alice’ and traces the outgoing `FOLLOWS` relationships to find the nodes connected by those relationships, which are the accounts that Alice follows. The `RETURN followedAccount` clause specifies that we want to retrieve the properties of the followed accounts.

### Finding Accounts that Follow a Specific Account

To find accounts that *follow* a specific account, we reverse the direction of the relationship.

```cypher
MATCH (follower:Account)-[:FOLLOWS]->(account:Account {username: 'bob'})
RETURN follower
```

This query finds all accounts that have a `FOLLOWS` relationship *pointing to* the ‘bob’ account. This gives us the accounts who follow Bob.

### Finding Accounts with Mutual Followers

Finding mutual followers is a more complex query. We want to find accounts that *both* Alice and Bob follow. This can be achieved with the following query:

```cypher
MATCH (alice:Account {username: 'alice'})-[:FOLLOWS]->(mutualFollower:Account)-[:FOLLOWS]->(bob:Account {username: 'bob'})
RETURN mutualFollower
```

This query locates nodes labeled `Account` that Alice follows and that also follow Bob. This identifies the common accounts followed by both Alice and Bob.

### Finding Accounts within a ‘Hop’ Distance

Neo4j’s graph traversal capabilities let you find accounts related within a specific "hop" distance. A hop represents traversing one relationship. We can use the `RELATIONSHIP()` pattern with the `OPTIONAL MATCH` clause to achieve this, for example to find accounts two hops away from Alice:

```cypher
MATCH (alice:Account {username: 'alice'})
MATCH (alice)-[:FOLLOWS]->(hop1:Account)-[:FOLLOWS]->(hop2:Account)
RETURN hop2
```

This query finds accounts `hop2` that are two hops away from Alice through `FOLLOWS` relationships. `hop1` represents the account that Alice follows, and `hop2` represents the account that `hop1` follows.

### Using Path Finding with `gds.path.findShortestPaths` (Graph Data Science)

For more complex relationship finding or when you need to define constraints on the path, Neo4j’s Graph Data Science (GDS) library can be very powerful. This assumes you have GDS installed and enabled in your Neo4j instance.

First, load the graph into a GDS graph:

```cypher
CALL gds.graph.project(
  'accountGraph',
  'Account',
  'FOLLOWS',
  {
    nodeProperties: ['username']
  }
)
YIELD graph;
```

This query creates a graph projection named ‘accountGraph’ from the `Account` nodes and the `FOLLOWS` relationships. The node properties ‘username’ are included for later identification.

Next, find the shortest paths of length 2 from Alice to other accounts:

```cypher
MATCH (alice:Account {username: 'alice'})
CALL gds.path.findShortestPaths(
  'accountGraph',
  {
    relationship: 'FOLLOWS',
    direction: 'BOTH',
    maxDepth: 2,
    rootNodes: [alice.username]
  }
)
YIELD path
RETURN path
```

This query uses `gds.path.findShortestPaths` to find paths up to a depth of 2 (two hops) from Alice, considering relationships in both directions (though in this scenario, FOLLOWS is unidirectional). The function returns a list of paths, each representing a sequence of accounts connected by `FOLLOWS` relationships. The `rootNodes` parameter specifies the starting point for pathfinding, in this case, Alice’s username.

### Conclusion

Neo4j’s graph traversal capabilities offer extensive options for discovering related accounts, ranging from simple relationship tracing to advanced pathfinding techniques with Graph Data Science. By mastering these techniques, you can unlock valuable insights hidden within your graph data.

Explore the full capabilities of Neo4j to uncover even more complex relationships within your data.
