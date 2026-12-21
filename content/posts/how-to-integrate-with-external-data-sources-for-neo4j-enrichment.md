---
title: "How to Integrate with External Data Sources for Neo4j Enrichment"
date: 2026-01-11T16:00:16-05:00
author: "Kay"
categories:
  - insurance
  - insurance-use-cases-with-neo4j-insurance
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Integrate-with-External-Data-Sources-for-Neo4j-Enrichment-2-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Integrate-with-External-Data-Sources-for-Neo4j-Enrichment-2-1024x512.jpg"
slug: "how-to-integrate-with-external-data-sources-for-neo4j-enrichment"
---
Neo4j, at its core, is a graph database, and while it excels at managing relationships, it often needs to draw data from external sources to become truly powerful. Enriching your Neo4j graph with external data allows you to build a more complete and contextualized knowledge representation, unlocking deeper insights and more sophisticated applications.

Data enrichment is the process of augmenting existing graph data with information from other sources, such as relational databases, APIs, or flat files. This process involves extracting data from the external source, transforming it into a format compatible with Neo4j, and then loading it into the graph, either as new nodes and relationships or as properties on existing ones.

Table of Contents

[Toggle](#)

* [Installation and Setup](#Installation_and_Setup)
* [Example: Enriching Neo4j with Data from a CSV File](#Example_Enriching_Neo4j_with_Data_from_a_CSV_File)
* [Example: Enriching Neo4j with Data from a REST API](#Example_Enriching_Neo4j_with_Data_from_a_REST_API)
* [Benefits of Data Enrichment](#Benefits_of_Data_Enrichment)

### Installation and Setup

Before you begin, ensure you have a working Neo4j instance. For interacting with Neo4j, we’ll utilize the Neo4j [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) driver. Install it using pip:

```bash
pip install neo4j
```

You will also need a tool to handle the data integration, in this case we will use Apache Beam. Apache Beam is a unified programming model for defining and executing data processing pipelines. You will need to install Apache Beam:

```bash
pip install apache-beam[gcp]
```

### Example: Enriching Neo4j with Data from a CSV File

Let’s illustrate enrichment by incorporating data from a CSV file into our Neo4j graph. Assume we have a CSV file named `products.csv` with the following structure:

```csv
product_id,product_name,price,category
1,Laptop,1200,Electronics
2,T-Shirt,25,Clothing
3,Coffee Maker,50,Appliances
```

Here’s a Python script using Apache Beam to read this CSV and add corresponding nodes to Neo4j:

```python
import apache_beam as beam
from neo4j import GraphDatabase

# Neo4j connection details
NEO4J_URI = "bolt://localhost:7687"
NEO4J_USER = "neo4j"
NEO4J_PASSWORD = "your_password"

def create_product_node(product):
    """Creates a Neo4j Cypher query to create a product node."""
    return f"""
    CREATE (p:Product {{
      product_id: {product['product_id']},
      product_name: '{product['product_name']}',
      price: {product['price']},
      category: '{product['category']}'
    }})
    RETURN p
    """

def run_beam_pipeline(input_file):
    """
    Runs an Apache Beam pipeline to read the CSV file,
    convert each row to a dictionary, and create Neo4j nodes.
    """

    with beam.Pipeline() as pipeline:
        # Read the CSV file into a PCollection of lines
        lines = pipeline | 'ReadCSV' >> beam.io.ReadFromText(input_file, skip_header_lines=1)

        # Convert each line to a dictionary (assuming comma as delimiter)
        products = lines | 'ParseCSV' >> beam.Map(lambda line: dict(item.strip() for item in line.split(',')))

        # Create a PCollection of Neo4j Cypher queries
        queries = products | 'CreateQueries' >> beam.Map(create_product_node)

        # Execute the Cypher queries against Neo4j
        def execute_query(uri, user, password, query):
            with GraphDatabase.driver(uri, auth=(user, password)) as driver:
                with driver.session() as session:
                    session.run(query)

        queries | 'ExecuteNeo4j' >> beam.FlatMap(lambda query: [execute_query(NEO4J_URI, NEO4J_USER, NEO4J_PASSWORD, query)])
        
        # The pipeline is executed when the 'with' block ends.

if __name__ == "__main__":
    input_csv_file = "products.csv"
    run_beam_pipeline(input_csv_file)
```

This script first reads the CSV file, parses each line into a dictionary representing a product, then constructs a Cypher query for each product. Finally, it executes these Cypher queries against your Neo4j database using the Neo4j Python driver.

### Example: Enriching Neo4j with Data from a REST API

Let’s expand on the previous example. Suppose you want to enrich the products with details fetched from a REST API, such as inventory levels. Here’s an example:

```python
import apache_beam as beam
from neo4j import GraphDatabase
import requests

# Neo4j connection details (same as before)
NEO4J_URI = "bolt://localhost:7687"
NEO4J_USER = "neo4j"
NEO4J_PASSWORD = "your_password"

API_ENDPOINT = "https://your-api-endpoint.com/products/{product_id}" # Replace with your API endpoint

def fetch_inventory(product_id):
    """Fetches inventory from the REST API."""
    try:
        response = requests.get(API_ENDPOINT.format(product_id=product_id))
        response.raise_for_status()  # Raise HTTPError for bad responses (4xx or 5xx)
        return response.json()
    except requests.exceptions.RequestException as e:
        print(f"Error fetching inventory for product {product_id}: {e}")
        return None

def create_product_node(product):
    """Creates a Neo4j Cypher query to create a product node."""
    return f"""
    CREATE (p:Product {{
      product_id: {product['product_id']},
      product_name: '{product['product_name']}',
      price: {product['price']},
      category: '{product['category']}'
    }})
    RETURN p
    """

def enrich_product(product):
    """Enriches a product with inventory data from the API."""
    inventory = fetch_inventory(product['product_id'])
    if inventory:
        product['inventory'] = inventory.get('stock_level', 0) # Default to 0 if 'stock_level' is missing
    return product

def create_inventory_update_query(product):
    """Creates a Neo4j Cypher query to update the inventory."""
    return f"""
    MATCH (p:Product {{product_id: '{product['product_id']'}})
    SET p.inventory = {product['inventory']}
    """

def run_beam_pipeline(input_file):
    """
    Runs an Apache Beam pipeline to read the CSV file,
    enrich products, and create/update Neo4j nodes.
    """

    with beam.Pipeline() as pipeline:
        # Read the CSV file into a PCollection of lines
        lines = pipeline | 'ReadCSV' >> beam.io.ReadFromText(input_file, skip_header_lines=1)

        # Convert each line to a dictionary (assuming comma as delimiter)
        products = lines | 'ParseCSV' >> beam.Map(lambda line: dict(item.strip() for item in line.split(',')))

        # Enrich products with inventory data
        enriched_products = products | 'EnrichProducts' >> beam.Map(enrich_product)

        # Create product nodes
        create_queries = enriched_products | 'CreateQueries' >> beam.Map(create_product_node)

        # Update inventory properties on existing nodes
        update_queries = enriched_products | 'UpdateInventory' >> beam.Map(create_inventory_update_query)

        # Execute Cypher queries against Neo4j
        def execute_query(uri, user, password, query):
            with GraphDatabase.driver(uri, auth=(user, password)) as driver:
                with driver.session() as session:
                    session.run(query)

        create_queries | 'ExecuteNeo4jCreate' >> beam.FlatMap(lambda query: [execute_query(NEO4J_URI, NEO4J_USER, NEO4J_PASSWORD, query)])
        update_queries | 'ExecuteNeo4jUpdate' >> beam.FlatMap(lambda query: [execute_query(NEO4J_URI, NEO4J_USER, NEO4J_PASSWORD, query)])

if __name__ == "__main__":
    input_csv_file = "products.csv"
    run_beam_pipeline(input_csv_file)
```

This revised script fetches inventory data for each product from a REST API and adds an ‘inventory’ property to the corresponding Neo4j node. It handles potential errors during API requests gracefully. The script now creates the product node if it doesn’t exist, and updates the `inventory` property if it does.

### Benefits of Data Enrichment

Integrating external data sources is highly effective because it creates a more comprehensive view of your data, fostering richer relationships and patterns. This results in more accurate insights and better decision-making. Furthermore, it allows you to leverage specialized data from external providers to expand your graph’s capabilities.

Explore advanced enrichment techniques and tailor your integration strategy to meet the unique needs of your application.
