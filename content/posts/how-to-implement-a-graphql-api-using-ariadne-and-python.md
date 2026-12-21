---
title: "How to implement a GraphQL API using Ariadne and Python"
date: 2026-01-24T20:32:42-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-implement-a-GraphQL-API-using-Ariadne-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-implement-a-GraphQL-API-using-Ariadne-and-Python-1024x512.jpg"
slug: "how-to-implement-a-graphql-api-using-ariadne-and-python"
---
Table of Contents

[Toggle](#)

* [How to implement a GraphQL API using Ariadne and Python](#How_to_implement_a_GraphQL_API_using_Ariadne_and_Python)
  + [Installation](#Installation)
  + [Setting up a Basic GraphQL Schema](#Setting_up_a_Basic_GraphQL_Schema)
  + [Running the GraphQL Server](#Running_the_GraphQL_Server)
  + [Adding Mutations](#Adding_Mutations)
  + [Example Mutation Query](#Example_Mutation_Query)
  + [Context and Arguments](#Context_and_Arguments)

## How to implement a GraphQL API using Ariadne and Python

Ever wondered how to build a blazing-fast and efficient API with Python?

GraphQL offers a powerful alternative to traditional REST APIs, allowing clients to request precisely the data they need and nothing more. It’s essentially a query language for your API and a server-side runtime for executing those queries. Ariadne is a popular Python library that simplifies the implementation of GraphQL servers.

### Installation

Before we dive into the code, you’ll need to install Ariadne. Use pip for this:

```bash
pip install ariadne
```

### Setting up a Basic GraphQL Schema

Let’s start by defining a very basic GraphQL schema. This schema will describe the types of data our API can provide and the operations (queries, mutations, subscriptions) available to clients.

```python
from ariadne import ObjectType, Scalar, StringType, QueryType

# Define custom scalar type (optional)
class Email(Scalar):
    def serialize(self, value):
        return value

    def parse_value(self, value):
        return value

    def parse_literal(self, ast):
        return ast

# Define object types
class User:
    def __init__(self, id, name, email):
        self.id = id
        self.name = name
        self.email = email

user1 = User(id="1", name="Alice", email="alice@example.com")
user2 = User(id="2", name="Bob", email="bob@example.com")

users = [user1, user2]

type_user = ObjectType("User")
type_user.set_field("id", StringType())
type_user.set_field("name", StringType())
type_user.set_field("email", Email())

# Define query type
type_query = QueryType("Query")
type_query.set_field("hello", StringType())
type_query.set_field("user", type_user)
type_query.set_field("allUsers", type_user.get_type())

# Resolvers
def resolve_hello(parent, args, context, info):
    return "Hello, World!"

def resolve_user(parent, args, context, info):
    user_id = args.get("id")
    if user_id:
        for user in users:
            if user.id == user_id:
                return user
    return None

def resolve_allUsers(parent, args, context, info):
    return users

# Connect resolvers to fields
type_query.set_resolver("hello", resolve_hello)
type_query.set_resolver("user", resolve_user)
type_query.set_resolver("allUsers", resolve_allUsers)

schema = type_query.resolve_object()
```

In this example:

* We define a custom `Email` scalar type. This is optional and allows you to define custom validation or formatting for specific data types.
* We define a `User` object with `id`, `name`, and `email` fields. These represent the structure of a user object in our API.
* We define a `Query` type, which will contain the entry points for our queries. The `hello` field simply returns a string. The `user` field fetches a specific user by ID, and the `allUsers` field returns a list of all users.
* Resolvers are Python functions that fetch the data for each field in our schema. The `resolve_hello` function returns a simple string. `resolve_user` retrieves a specific user based on the provided `id`. `resolve_allUsers` returns the entire list of users.
* Finally, we combine the resolvers with the query type to build the GraphQL schema.

### Running the GraphQL Server

Now, let’s create a simple Ariadne GraphQL server to execute our schema.

```python
from ariadne import GraphQL
from ariadne.engine import Engine

# Create a GraphQL engine and run the query
engine = Engine(schema)

# Create a GraphQL instance
graphql_app = GraphQL(engine, debug=True)

# Example Query
query = """
    query {
        hello
        user(id: "1") {
            id
            name
            email
        }
        allUsers {
            id
            name
            email
        }
    }
"""

result = graphql_app.execute(query)

print(result)
```

This code:

* Creates an Ariadne `Engine` using our schema.
* Creates a `GraphQL` application using the engine. The `debug=True` flag enables helpful debugging information.
* Defines a sample GraphQL query that fetches the `hello` string, a specific user (with ID "1"), and all users.
* Executes the query using the `execute` method of the GraphQL application.
* Prints the result of the query. The output will be a dictionary containing the data returned by the query.

### Adding Mutations

Mutations are used to modify data on the server. Let’s add a simple mutation to create a new user.

```python
from ariadne import ObjectType, Scalar, StringType, QueryType, MutationType

# (Previous code for User, type_user, type_query, schema remains the same)

# Define mutation type
type_mutation = MutationType("Mutation")
type_mutation.set_field("createUser", type_user)

# Resolver for createUser mutation
def resolve_create_user(parent, args, context, info):
    new_user_id = str(len(users) + 1)  # Simple ID generation
    new_user = User(id=new_user_id, name=args["name"], email=args["email"])
    users.append(new_user)
    return new_user

# Connect resolver to mutation field
type_mutation.set_resolver("createUser", resolve_create_user)

schema = type_query.resolve_object() | type_mutation.resolve_object()
```

In this example:

* We define a `MutationType` named "Mutation".
* We add a `createUser` field to the mutation type, which returns a `User` object.
* We define a resolver `resolve_create_user` that creates a new user with the provided `name` and `email`, assigns a unique ID, and adds the new user to the `users` list.
* We connect the resolver to the `createUser` field in the mutation type.
* We update the schema to include the mutation type.

### Example Mutation Query

To test the mutation:

```python
mutation_query = """
    mutation {
        createUser(name: "Charlie", email: "charlie@example.com") {
            id
            name
            email
        }
    }
"""

result = graphql_app.execute(mutation_query)
print(result)
```

This query will create a new user named "Charlie" with the email "charlie@example.com" and return the newly created user’s details. You will also observe that the list of users has been updated.

### Context and Arguments

Ariadne allows you to pass context and arguments to your resolvers, which can be extremely useful for things like authentication, data fetching, and logging. The `context` argument is a dictionary that can be used to store server-side state or data that is accessible to all resolvers. The `info` argument contains information about the query being executed.

For example, you can extend the `resolve_user` function to use the context to fetch the user’s data from a database instead of a simple list.

```python
def resolve_user(parent, args, context, info):
    # Access context data
    db_connection = context.get("db_connection")
    user_id = args.get("id")
    if user_id:
        # Fetch user from database using db_connection and user_id
        user = db_connection.get_user(user_id)
        return user
    return None
```

Remember to pass the context when creating the `GraphQL` application:

```python
graphql_app = GraphQL(engine, context={"db_connection": your_db_connection}, debug=True)
```

These examples demonstrate the core concepts of implementing a GraphQL API using Ariadne and Python. Building more complex APIs will involve defining more types, resolvers, and mutations, but this foundation provides a solid starting point.

Explore the Ariadne documentation to dive deeper into advanced features like subscriptions, directives, and more complex schema validation.
