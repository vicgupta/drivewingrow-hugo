---
title: "How-to set up a local Neoj instance and connect via the official Python driver"
date: 2026-01-10T12:00:48-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-set-up-a-local-Neoj-instance-and-connect-via-the-official-Python-driver-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-set-up-a-local-Neoj-instance-and-connect-via-the-official-Python-driver-1024x512.jpg"
slug: "how-to-set-up-a-local-neoj-instance-and-connect-via-the-official-python-driver"
---
Setting up a local Neoj instance and connecting to it using the official [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) driver allows for rapid experimentation and development without relying on external services.

Neoj is a vector database designed for high-performance similarity search, enabling efficient storage and retrieval of vector embeddings. This setup facilitates offline development, testing, and exploration of Neoj’s capabilities in a controlled environment.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Connecting with the Python Driver](#Connecting_with_the_Python_Driver)
* [Why This Is Effective](#Why_This_Is_Effective)

### Installation

Before proceeding, ensure you have Docker installed and running on your system. Neoj is distributed as a Docker image for ease of deployment.

1. **Pull the Neoj Docker Image:**

   ```bash
   docker pull neoj.ai/neoj:latest
   ```
2. **Run the Neoj Container:**

   This command starts a Neoj container, mapping port 8080 on your host machine to the default port used by Neoj.

   ```bash
   docker run -d --name neoj -p 8080:8080 neoj.ai/neoj:latest
   ```

   Wait for the container to initialize, which may take a few moments. You can verify its status with:

   ```bash
   docker ps
   ```
3. **Install the Neoj Python Driver:**

   Use pip to install the official Neoj Python driver:

   ```bash
   pip install neoj-python
   ```

### Connecting with the Python Driver

Now, let’s write the code to connect to the local Neoj instance and perform basic operations.

```python
from neoj import NeoClient
import numpy as np

# Replace with your Neoj instance address if different
NEOJ_HOST = "http://localhost:8080"

# Create a NeoClient instance
client = NeoClient(NEOJ_HOST)

# Check the connection
try:
    client.info()
    print("Connection to Neoj successful!")
except Exception as e:
    print(f"Connection failed: {e}")
    exit()

# Create a collection
collection_name = "my_collection"
try:
    client.create_collection(collection_name)
    print(f"Collection '{collection_name}' created successfully.")
except Exception as e:
    print(f"Failed to create collection: {e}")

# Define a vector
vector = np.array([1.0, 2.0, 3.0, 4.0, 5.0])

# Insert a vector into the collection
try:
    client.insert(collection_name, vector)
    print("Vector inserted successfully.")
except Exception as e:
    print(f"Failed to insert vector: {e}")

# Query for similar vectors
query_vector = np.array([1.1, 2.1, 3.1, 4.1, 5.1])
try:
    results = client.query(collection_name, query_vector, top_k=2)
    print("Query results:")
    for i, result in enumerate(results):
        print(f"  {i+1}: {result}")
except Exception as e:
    print(f"Failed to query: {e}")

# Delete the collection (optional)
try:
    client.delete_collection(collection_name)
    print(f"Collection '{collection_name}' deleted successfully.")
except Exception as e:
    print(f"Failed to delete collection: {e}")

# Close the connection
client.close()
print("Connection to Neoj closed.")
```

**Explanation:**

1. **Import Libraries:** Imports the `NeoClient` from the `neoj` library and `numpy` for vector operations.
2. **Create NeoClient:** Initializes a `NeoClient` instance, providing the Neoj host address.
3. **Connection Test:** The `client.info()` method verifies the connection to the Neoj server.
4. **Create Collection:** The `client.create_collection()` method creates a new collection within Neoj. If a collection with the same name already exists, the command will fail.
5. **Define Vector:** Creates a NumPy array representing a vector.
6. **Insert Vector:** The `client.insert()` method adds the vector to the specified collection.
7. **Query Vectors:** The `client.query()` method searches for vectors similar to the query vector, returning the top `top_k` results.
8. **Delete Collection:** The `client.delete_collection()` method removes the collection. This is optional and useful for cleaning up after testing.
9. **Close Connection:** The `client.close()` method releases resources and closes the connection to the Neoj server.

### Why This Is Effective

This approach provides a local, reproducible environment for developing and testing Neoj applications. It avoids reliance on external services, reduces latency, and simplifies debugging. Furthermore, using Docker ensures consistent deployment across different machines.

Explore the advanced features of Neoj by experimenting with different data types and query parameters.
