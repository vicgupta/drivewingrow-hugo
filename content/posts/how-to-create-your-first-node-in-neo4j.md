---
title: "How to Create Your First Node in Neo4j"
date: 2026-01-14T21:14:24-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Create-Your-First-Node-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Create-Your-First-Node-in-Neo4j-1024x512.jpg"
slug: "how-to-create-your-first-node-in-neo4j"
---
Neo4j graph databases offer a unique approach to data modeling and querying, and the fundamental building block within Neo4j is the node. This post will guide you through the process of creating your first node in Neo4j, setting the stage for exploring more complex graph structures.

Nodes represent entities within your graph and hold properties that describe them. Think of them as the “nouns” in your data model; they encapsulate information about people, places, things, or events.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Creating a Node with Cypher](#Creating_a_Node_with_Cypher)
* [Creating Multiple Nodes](#Creating_Multiple_Nodes)
* [Creating Nodes with Constraints](#Creating_Nodes_with_Constraints)
* [Creating Nodes from Data](#Creating_Nodes_from_Data)
* [Node Labels](#Node_Labels)

### Installation

Before creating nodes, you’ll need a Neo4j environment. You can download and install Neo4j Desktop, which provides a convenient way to manage Neo4j databases locally. Alternatively, you can use Neo4j Aura, a cloud-based Neo4j service, or set up a Neo4j server on your own infrastructure. Once Neo4j is installed and running, you can access it through the Neo4j Browser.

### Creating a Node with Cypher

Cypher is Neo4j’s graph query language, and it’s used to interact with the database. The `CREATE` clause is used to add new nodes and relationships to the graph.

Here’s how to create a simple node representing a person:

```cypher
CREATE (p:Person {name: 'Alice', age: 30, city: 'New York'})
RETURN p
```

Let’s break down this Cypher query:

* `CREATE`: This keyword indicates that we want to create something in the graph database.
* `(p:Person)`: This defines a new node. `p` is a variable we’re assigning to the node for later reference. `:Person` defines a label for the node. Labels are categories or types that you assign to nodes and relationships to organize and query your graph data. Think of labels like hashtags for your nodes – they help you classify and find them.
* `{name: 'Alice', age: 30, city: 'New York'}`: This is a map containing properties. Properties are key-value pairs that store information about the node. In this case, we’re adding three properties to the `Person` node: `name` (with the value ‘Alice’), `age` (with the value 30), and `city` (with the value ‘New York’).
* `RETURN p`: This clause returns the newly created node (`p`) so that you can see it in the Neo4j Browser.

When you execute this query in the Neo4j Browser, a node representing Alice will be created. You’ll see it displayed in the browser’s visualization.

### Creating Multiple Nodes

You can create multiple nodes in a single query using parentheses:

```cypher
CREATE (p1:Person {name: 'Bob', age: 25, city: 'London'}),
       (p2:Person {name: 'Charlie', age: 35, city: 'Paris'})
RETURN p1, p2
```

This query creates two `Person` nodes, Bob and Charlie, with their respective properties. The comma separates the node creation expressions, allowing you to create several nodes in a single operation.

### Creating Nodes with Constraints

To ensure data integrity, Neo4j allows you to define constraints. For example, you might want to ensure that each `Person` node has a unique name. You can create a uniqueness constraint like this:

```cypher
CREATE CONSTRAINT unique_person_name ON (p:Person) ASSERT p.name IS UNIQUE
```

This constraint will prevent you from creating two `Person` nodes with the same name. If you try to create a duplicate, the constraint will be violated, and the operation will fail.

Now, let’s try to create two nodes with the same name, after defining the constraint:

```cypher
CREATE (p3:Person {name: 'Alice', age: 40, city: 'Tokyo'})
```

This query will fail because a `Person` node with the name ‘Alice’ already exists.

### Creating Nodes from Data

Sometimes, you’ll want to create nodes from data stored in a collection, such as a list or an array. Here’s an example of how to create nodes from a list of people:

```cypher
// Assuming you have a list of people data in a programming language
// For example:  [ {name: 'David', age: 28, city: 'Berlin'}, {name: 'Eve', age: 22, city: 'Rome'}]

// The following Cypher query assumes this list is accessible within the Neo4j session.
// The exact syntax for passing data from your application to Neo4j will depend on the driver you're using.

CREATE (p:Person)
FOREACH (person IN [{name: 'David', age: 28, city: 'Berlin'}, {name: 'Eve', age: 22, city: 'Rome'}]
    | MERGE (p:Person {name: person.name})
      SET p.age = person.age, p.city = person.city
)
RETURN p
```

The `FOREACH` clause iterates through the list of person objects. Inside the `FOREACH` loop, `MERGE` is used to create the node if it doesn’t already exist. If the node exists based on the property specified in the MERGE clause (in this case, the `name` property), the existing node is updated instead of creating a new one. This prevents duplicate nodes and ensures data consistency.

### Node Labels

Labels are a core concept in Neo4j. They provide a way to categorize nodes and relationships. In the examples above, `:Person` is a label. You can assign multiple labels to a single node:

```cypher
CREATE (p:Person:Customer {name: 'Grace', age: 45, city: 'Sydney'})
RETURN p
```

This creates a node labeled as both `Person` and `Customer`. Labels allow you to query and filter nodes based on their categories.

Now you can begin to build your Neo4j graph database by crafting more complex node structures and relationships.
