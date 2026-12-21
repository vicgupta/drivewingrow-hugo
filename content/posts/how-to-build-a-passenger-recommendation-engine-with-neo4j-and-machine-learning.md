---
title: "How to Build a Passenger Recommendation Engine with Neo4j and Machine Learning"
date: 2026-01-12T18:43:02-05:00
author: "Kay"
categories:
  - airlines
  - airlines-use-cases-with-neo4j
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Passenger-Recommendation-Engine-with-Neo4j-and-Machine-Learning-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Build-a-Passenger-Recommendation-Engine-with-Neo4j-and-Machine-Learning-1024x512.jpg"
slug: "how-to-build-a-passenger-recommendation-engine-with-neo4j-and-machine-learning"
---
Table of Contents

[Toggle](#)

* [How to Build a Passenger Recommendation Engine with Neo4j and Machine Learning](#How_to_Build_a_Passenger_Recommendation_Engine_with_Neo4j_and_Machine_Learning)
  + [Setting Up Your Environment](#Setting_Up_Your_Environment)
  + [Data Preparation and Neo4j Graph Population](#Data_Preparation_and_Neo4j_Graph_Population)
  + [Machine Learning Model Training](#Machine_Learning_Model_Training)
  + [Generating Recommendations](#Generating_Recommendations)
  + [Closing the Connection](#Closing_the_Connection)

## How to Build a Passenger Recommendation Engine with Neo4j and Machine Learning

Imagine a system that anticipates your travel preferences, suggesting flights and destinations you’ll love before you even search – this is the power of a passenger recommendation engine. Recommendation engines leverage data to predict user preferences and offer personalized suggestions, a crucial component for modern travel platforms seeking to enhance user experience and drive sales.

At its core, a passenger recommendation engine uses collaborative filtering and content-based filtering techniques to identify patterns and similarities between passengers. Collaborative filtering finds users with similar travel history and suggests items favored by those users, while content-based filtering recommends items similar to those the user has interacted with previously. Combining a graph database like Neo4j with machine learning models allows us to efficiently manage complex relationships between passengers, flights, destinations, and preferences, ultimately leading to more accurate and relevant recommendations.

### Setting Up Your Environment

Before diving into the code, ensure you have the necessary tools installed:

1. **Neo4j:** Download and install the Neo4j Community Edition from <https://neo4j.com/download/>. Start the Neo4j instance.
2. **[Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/):** Python 3.7 or higher is recommended.
3. **Libraries:** Install the required Python libraries using pip:

   ```bash
   pip install neo4j python-neo4j scikit-learn pandas numpy
   ```

### Data Preparation and Neo4j Graph Population

For demonstration, we’ll create a small synthetic dataset. In a real-world scenario, you would integrate this with your existing data sources. The dataset includes passengers, flights, destinations, and passenger preferences.

```python
import neo4j
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error

# Neo4j Connection Details
NEO4J_URI = "bolt://localhost:7687"
NEO4J_USER = "neo4j"
NEO4J_PASSWORD = "neo4j"

# Connect to Neo4j
driver = neo4j.GraphDriver(NEO4J_URI, auth=(NEO4J_USER, NEO4J_PASSWORD))

# Sample Data (Replace with your actual data)
data = {
    'passenger_id': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
    'flight_id': [101, 102, 103, 101, 104, 102, 105, 106, 103, 107],
    'destination': ['London', 'Paris', 'New York', 'London', 'Tokyo', 'Paris', 'Sydney', 'Rome', 'New York', 'Berlin'],
    'rating': [5, 4, 3, 4, 2, 5, 3, 4, 5, 2] # Rating of flight/destination
}

df = pd.DataFrame(data)

def create_neo4j_nodes(driver, df):
    with driver.session() as session:
        session.run("""
            CREATE INDEX passenger_id_index ON :Passenger(passenger_id)
            CREATE INDEX flight_id_index ON :Flight(flight_id)
            CREATE INDEX destination_index ON :Destination(destination)
        """)
        for _, row in df.iterrows():
            session.run("""
                MERGE (p:Passenger {passenger_id: $passenger_id})
                MERGE (f:Flight {flight_id: $flight_id})
                MERGE (d:Destination {destination: $destination})
                CREATE (p)-[:FLIGHTED]->(f)
                CREATE (f)-[:GOES_TO]->(d)
                CREATE (p)-[:RATED {rating: $rating}]->(d)
            """, passenger_id=row['passenger_id'], flight_id=row['flight_id'], destination=row['destination'], rating=row['rating'])

create_neo4j_nodes(driver, df)
```

The code first establishes a connection to the Neo4j database. It then iterates through the Pandas DataFrame, creating `Passenger`, `Flight`, and `Destination` nodes. Relationships (`FLIGHTED`, `GOES_TO`, `RATED`) are created between these nodes, representing flight history and ratings. The index creation improves query performance significantly.

### Machine Learning Model Training

We’ll use a simplified content-based filtering approach using linear regression to predict ratings.

```python
def train_recommendation_model(driver):
    with driver.session() as session:
        ratings = session.run("""
            MATCH (p)-[:RATED]->(d)
            RETURN p.passenger_id AS passenger_id, d.destination AS destination, p.rating AS rating
        """)
        ratings_df = pd.DataFrame(ratings.data())

    # Prepare data for linear regression (simplified example)
    X = ratings_df[['passenger_id']]
    y = ratings_df['rating']

    # Split data into training and testing sets
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

    # Train linear regression model
    model = LinearRegression()
    model.fit(X_train, y_train)

    # Evaluate model
    y_pred = model.predict(X_test)
    mse = mean_squared_error(y_test, y_pred)
    print(f"Mean Squared Error: {mse}")

    return model

model = train_recommendation_model(driver)
```

This code retrieves ratings data from Neo4j. It then prepares this data for training a simple linear regression model that predicts the rating a passenger would give to a destination. The code splits the data into training and testing sets, trains the model, and evaluates its performance using mean squared error. In a production environment, more sophisticated feature engineering and potentially other machine learning models would be implemented.

### Generating Recommendations

```python
def generate_recommendations(driver, model, passenger_id, top_n=3):
    with driver.session() as session:
        # Get destinations the passenger has not rated
        unrated_destinations = session.run("""
            MATCH (d:Destination)
            WHERE NOT EXISTS(
                MATCH (p:Passenger {passenger_id: $passenger_id})-[:RATED]->(d)
            )
            RETURN d.destination AS destination
        """, passenger_id=passenger_id)

        unrated_destinations_list = [row['destination'] for row in unrated_destinations.data()]

        # Predict ratings for unrated destinations
        predictions = []
        for destination in unrated_destinations_list:
            # Use model to predict rating (simplified - needs more sophisticated feature engineering)
            predicted_rating = model.predict([[passenger_id]])[0]  # predict rating for passenger_id
            predictions.append((destination, predicted_rating))

        # Sort destinations by predicted rating and return top N
        predictions.sort(key=lambda x: x[1], reverse=True)
        top_recommendations = predictions[:top_n]

        return top_recommendations

# Example Usage
passenger_id_to_recommend = 1
top_recommendations = generate_recommendations(driver, model, passenger_id_to_recommend)
print(f"Top Recommendations for Passenger {passenger_id_to_recommend}:")
for destination, rating in top_recommendations:
    print(f"- {destination}: {rating}")
```

This function queries Neo4j for destinations that a particular passenger has not yet rated. It then uses the trained machine learning model to predict ratings for these destinations. The destinations are sorted based on predicted ratings, and the top *N* recommendations are returned. This provides personalized suggestions for the passenger.

### Closing the Connection

```python
driver.close()
```

Proper resource management is crucial; this line closes the connection to the Neo4j database.

Explore integrating more sophisticated machine learning models and advanced graph algorithms to refine your passenger recommendation engine.
