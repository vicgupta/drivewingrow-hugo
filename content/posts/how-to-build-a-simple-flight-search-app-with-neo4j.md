---
title: "How to Build a Simple Flight Search App with Neo4j"
date: 2026-01-12T18:43:08-05:00
author: "Kay"
categories:
  - airlines
  - airlines-use-cases-with-neo4j
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Simple-Flight-Search-App-with-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Simple-Flight-Search-App-with-Neo4j-1024x512.jpg"
slug: "how-to-build-a-simple-flight-search-app-with-neo4j"
---
Table of Contents

[Toggle](#)

* [How to Build a Simple Flight Search App with Neo4j](#How_to_Build_a_Simple_Flight_Search_App_with_Neo4j)
  + [Prerequisites and Installation](#Prerequisites_and_Installation)
  + [Data Modeling](#Data_Modeling)
  + [Creating Initial Data](#Creating_Initial_Data)
  + [Python Code for Flight Search](#Python_Code_for_Flight_Search)
  + [Running the Application](#Running_the_Application)
  + [Further Enhancements](#Further_Enhancements)

## How to Build a Simple Flight Search App with Neo4j

Ever wondered how to leverage graph databases to power a flight search application, revealing hidden connections and offering richer insights than traditional relational databases? This post will guide you through building a basic flight search app using Neo4j, demonstrating how to model flight data as a graph and query it to find optimal routes.

The core concept involves representing flights, airports, and connections between them as nodes and relationships within a graph database. This allows for efficient traversal to find routes with specific criteria, such as minimizing travel time or number of stops, which are complex to achieve with relational databases.

### Prerequisites and Installation

Before we begin, ensure you have the following:

* **Neo4j:** Download and install Neo4j Desktop from the official website (<https://neo4j.com/download/>). Create a new project within Neo4j Desktop.
* **[Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) 3.x:** This tutorial uses Python. Verify that Python is installed on your system.
* **Neo4j Python Driver:** Install the Neo4j Python driver using pip:

  ```bash
  pip install neo4j
  ```

### Data Modeling

First, let’s define how we’ll represent our data in Neo4j. We’ll have three node types: `Airport`, `Flight`, and `Stop`. The `Airport` nodes store airport information (name, IATA code). `Flight` nodes represent individual flights and connect two `Airport` nodes using a `FLIES` relationship. `Stop` nodes will record intermediate airports in a route.

### Creating Initial Data

We’ll populate our Neo4j database with some sample data. Connect to Neo4j via Neo4j Desktop and execute the following Cypher queries in the Neo4j Browser:

```cypher
// Create Airports
CREATE (london:Airport {name: 'London Heathrow', iata: 'LHR'})
CREATE (paris:Airport {name: 'Paris Charles de Gaulle', iata: 'CDG'})
CREATE (newyork:Airport {name: 'New York JFK', iata: 'JFK'})
CREATE (tokyo:Airport {name: 'Tokyo Haneda', iata: 'HND'})
CREATE (frankfurt:Airport {name: 'Frankfurt Airport', iata: 'FRA'})

// Create Flights
CREATE (london)-[:FLIES {flightNumber: 'BA001'}]->(frankfurt)
CREATE (frankfurt)-[:FLIES {flightNumber: 'AF123'}]->(paris)
CREATE (paris)-[:FLIES {flightNumber: 'KL456'}]->(newyork)
CREATE (newyork)-[:FLIES {flightNumber: 'JL789'}]->(tokyo)
CREATE (london)-[:FLIES {flightNumber: 'VS234'}]->(newyork)
CREATE (frankfurt)-[:FLIES {flightNumber: 'LH567'}]->(tokyo)
```

### Python Code for Flight Search

Now, let’s create a Python script to interact with our Neo4j database and implement a simple flight search function.

```python
from neo4j import GraphDatabase

class FlightSearchApp:
    def __init__(self, uri, user, password):
        self.uri = uri
        self.user = user
        self.password = password
        self.driver = GraphDatabase.driver(self.uri, auth=(self.user, self.password))

    def find_flights(self, origin, destination, limit=5):
        """
        Finds flight routes between origin and destination airports.

        Args:
            origin (str): The IATA code of the origin airport.
            destination (str): The IATA code of the destination airport.
            limit (int): The maximum number of routes to return.

        Returns:
            list: A list of flight route dictionaries.
        """
        with self.driver.session() as session:
            query = """
            MATCH p = (origin:Airport {iata: $origin})-[:FLIES*]->(destination:Airport {iata: $destination})
            RETURN p
            LIMIT $limit
            """
            result = session.run(query, origin=origin, destination=destination, limit=limit)
            routes = []
            for record in result:
                route = {}
                path = record[0]
                stops = []
                for i in range(path.length - 1):
                    stops.append(path.nodes[i+1])
                route['stops'] = [stop.properties['name'] for stop in stops]
                routes.append(route)
            return routes

    def close(self):
        """Closes the connection to Neo4j."""
        self.driver.close()

if __name__ == '__main__':
    # Replace with your Neo4j connection details
    uri = "bolt://localhost:7687"
    user = "neo4j"
    password = "your_password"

    app = FlightSearchApp(uri, user, password)

    try:
        routes = app.find_flights("LHR", "HND", limit=3)

        if routes:
            print("Flight Routes:")
            for i, route in enumerate(routes):
                print(f"Route {i+1}: {route}")
        else:
            print("No routes found.")

    finally:
        app.close()
```

**Explanation:**

1. **`FlightSearchApp` Class:** This class encapsulates the connection to Neo4j and the flight search functionality.
2. **`__init__` Method:** Initializes the connection to the Neo4j database using the provided URI, username, and password.
3. **`find_flights` Method:**
   * This method takes the origin and destination airport IATA codes and a limit as input.
   * It constructs a Cypher query to find paths between the origin and destination airports using the `FLIES` relationship. The `*` in `[:FLIES*]` allows for paths of varying lengths (multiple stops).
   * The `LIMIT` clause restricts the number of routes returned.
   * The query is executed using `session.run()`.
   * The results are processed to extract the names of the airports in each route and return a list of dictionaries, where each dictionary represents a flight route.
4. **`close` Method:** Closes the connection to the Neo4j database, releasing resources.
5. **`if __name__ == '__main__':` Block:** This ensures that the following code is executed only when the script is run directly (not when it’s imported as a module). It creates an instance of the `FlightSearchApp` class, calls the `find_flights` method to search for flights between London Heathrow (LHR) and Tokyo Haneda (HND), and prints the results. The `finally` block ensures the connection to Neo4j is closed, even if errors occur.

### Running the Application

Save the Python code as a `.py` file (e.g., `flight_search.py`) and run it from your terminal:

```bash
python flight_search.py
```

The script will connect to your Neo4j database, execute the query, and print the flight routes found between London Heathrow and Tokyo Haneda. The output will list the airports in each route.

### Further Enhancements

This is a very basic example. You can expand this app by:

* Adding more properties to the nodes and relationships (e.g., price, duration, layover time).
* Implementing more sophisticated query logic to find routes based on specific criteria (e.g., shortest travel time, cheapest price, specific airlines).
* Creating a user interface (e.g., using [Flask](https://www.drivewingrow.com/how-to-use-string-formatting-with-f-strings/) or Django) to provide a more user-friendly experience.
* Adding error handling and validation.

Explore Neo4j’s powerful graph capabilities to build richer and more insightful flight search applications.
