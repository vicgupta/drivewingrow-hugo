---
title: "How-to create a RESTful API with FastAPI to serve graph data to external applications"
date: 2026-01-06T18:07:14-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-RESTful-API-with-FastAPI-to-serve-graph-data-to-external-applications-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-RESTful-API-with-FastAPI-to-serve-graph-data-to-external-applications-1024x512.jpg"
slug: "how-to-create-a-restful-api-with-fastapi-to-serve-graph-data-to-external-applications"
---
Imagine unlocking a powerful way to share your data with the world – let’s explore how to build a RESTful API using FastAPI to serve graph data.

Graph databases, like Neo4j, excel at managing relationships between data points, making them ideal for social networks, recommendation engines, and knowledge graphs. Serving this data through a RESTful API allows external applications to easily query and consume this graph information, promoting data interoperability and enabling new functionalities.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Setting up Neo4j](#Setting_up_Neo4j)
* [Code Implementation](#Code_Implementation)
* [Running the Application](#Running_the_Application)
* [Why this is Effective](#Why_this_is_Effective)

### Installation

Before we begin, ensure you have [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) 3.7 or higher installed. You’ll need to install FastAPI, Uvicorn (an ASGI server), and the Neo4j Python driver.

```bash
pip install fastapi uvicorn neo4j
```

### Setting up Neo4j

For this example, we’ll assume you have a Neo4j database running. You can download and install Neo4j from the official website: <https://neo4j.com/>. Populate it with some sample data for testing purposes. A simple graph could consist of nodes representing people and movies, with relationships indicating who acted in which movie.

### Code Implementation

Here’s a detailed breakdown of the code, complete with explanations. This example uses Neo4j as the graph database.

```python
from fastapi import FastAPI, HTTPException, Depends
from neo4j import GraphDatabase
from pydantic import BaseModel

app = FastAPI()

# Neo4j Connection Details
NEO4J_URI = "bolt://localhost:7687"
NEO4J_USER = "neo4j"
NEO4J_PASSWORD = "your_neo4j_password"  # Replace with your password

# Initialize Neo4j Connection
try:
    neo4j = GraphDatabase.driver(NEO4J_URI, auth=(NEO4J_USER, NEO4J_PASSWORD))
except Exception as e:
    print(f"Failed to connect to Neo4j: {e}")
    neo4j = None

# Define a Pydantic model for Person nodes
class Person(BaseModel):
    id: int
    name: str

# Dependency to get the Neo4j session
def get_neo4j_session():
    if neo4j is None:
        raise HTTPException(status_code=500, detail="Neo4j connection unavailable")
    return neo4j.session()

# API Endpoint to get all people
@app.get("/people/", response_model=list[Person])
async def get_people(session: Session = Depends(get_neo4j_session)):
    query = "MATCH (p:Person) RETURN p"
    result = session.run(query)
    people = [Person(**record['p'].properties) for record in result]
    return people

# API Endpoint to get a specific person by ID
@app.get("/people/{person_id}", response_model=Person)
async def get_person(person_id: int, session: Session = Depends(get_neo4j_session)):
    query = "MATCH (p:Person) WHERE p.id = $person_id RETURN p"
    result = session.run(query, person_id=person_id)
    record = result.single()
    if record is None:
        raise HTTPException(status_code=404, detail="Person not found")
    return Person(**record['p'].properties)

# API Endpoint to get movies acted in by a person
@app.get("/people/{person_id}/movies", response_model=list[str])
async def get_movies_by_person(person_id: int, session: Session = Depends(get_neo4j_session)):
    query = """
    MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
    WHERE p.id = $person_id
    RETURN m.title AS movie_title
    """
    result = session.run(query, person_id=person_id)
    movies = [record['movie_title'] for record in result]
    return movies

# API Endpoint to create a new person
@app.post("/people/", response_model=Person)
async def create_person(person: Person, session: Session = Depends(get_neo4j_session)):
    query = "CREATE (p:Person {id: $id, name: $name}) RETURN p"
    result = session.run(query, id=person.id, name=person.name)
    new_person = result.single()['p']
    return Person(**new_person.properties)

# Close the Neo4j connection when the application shuts down
@app.on_event("shutdown")
async def shutdown_event():
    if neo4j:
        neo4j.close()
```

**Explanation:**

* **Dependencies:** The `get_neo4j_session` function acts as a dependency. FastAPI automatically injects this session into any endpoint that declares it as a dependency, ensuring a connection to Neo4j is available.
* **Pydantic Models:** The `Person` class defines a Pydantic model. This automatically generates API documentation and provides data validation.
* **API Endpoints:**
  + `/people/`: Retrieves all people from the Neo4j database.
  + `/people/{person_id}`: Retrieves a specific person by their ID.
  + `/people/{person_id}/movies`: Retrieves movies acted in by a specific person.
  + `/people/`: Creates a new person in the Neo4j database.
* **Neo4j Interaction:** Cypher queries are executed using the Neo4j driver. Parameters are passed to prevent Cypher injection vulnerabilities.
* **Error Handling:** The code includes error handling to raise HTTP exceptions (e.g., 404 Not Found) when a resource is not found or the Neo4j connection fails.
* **Shutdown Hook:** Ensures the Neo4j connection is properly closed when the FastAPI application shuts down.

### Running the Application

Save the code as `main.py` and run the following command:

```bash
uvicorn main:app --reload
```

This starts the FastAPI server with automatic reloading on code changes. You can then access the API documentation at `http://127.0.0.1:8000/docs`.

### Why this is Effective

FastAPI’s automatic data validation and API documentation simplify development and ensure data consistency. The dependency injection system enhances code organization and testability. Finally, serving graph data via a RESTful API promotes data sharing and enables integration with a wide range of applications.

Explore the possibilities by experimenting with different graph queries and data models.
