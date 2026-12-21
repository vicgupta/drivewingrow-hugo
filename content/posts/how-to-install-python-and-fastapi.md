---
title: "How to Install Python and FastAPI"
date: 2026-01-17T21:47:40-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Install-Python-and-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Install-Python-and-FastAPI-1024x512.jpg"
slug: "how-to-install-python-and-fastapi"
---
FastAPI offers a remarkably efficient way to build APIs with [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), but getting started requires a few key steps.

FastAPI is a modern, high-performance web framework for building APIs with Python 3.7+ based on standard Python type hints. Its design prioritizes speed, ease of use, and automatic documentation generation, making it a compelling choice for developers of all levels.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Creating a Simple FastAPI Application](#Creating_a_Simple_FastAPI_Application)
* [Running the Application](#Running_the_Application)
* [Accessing the API and Documentation](#Accessing_the_API_and_Documentation)
* [Advanced Usage: Data Validation and Type Hints](#Advanced_Usage_Data_Validation_and_Type_Hints)

### Installation

The first step is to install Python. If you don’t already have it, download the latest version from the official Python website (<https://www.python.org/downloads/>). Make sure to select the option to add Python to your PATH during the installation process. This simplifies access to the Python interpreter and associated tools from your command line.

Next, install FastAPI and Uvicorn (an ASGI server that FastAPI uses to handle requests) using pip, Python’s package installer. Open your terminal or command prompt and run the following command:

```bash
pip install fastapi uvicorn
```

### Creating a Simple FastAPI Application

Let’s create a basic FastAPI application to demonstrate the installation and core concepts. Create a new file named `main.py` and add the following code:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
async def read_item(item_id: int, q: str = None):
    return {"item_id": item_id, "q": q}
```

**Explanation:**

* **`from fastapi import FastAPI`**: This line imports the `FastAPI` class from the `fastapi` library. This class serves as the foundation for your FastAPI application.
* **`app = FastAPI()`**: This line creates an instance of the `FastAPI` class and assigns it to the variable `app`. This is your application object.
* **`@app.get("/")`**: This is a decorator that registers the function `read_root` to handle GET requests to the root path ("/"). Decorators are a concise way to associate a function with a specific route and HTTP method.
* **`async def read_root():`**: This defines an asynchronous function called `read_root`. The `async` keyword indicates that this function can perform asynchronous operations, improving performance and responsiveness. Asynchronous functions are a key component of FastAPI’s efficiency.
* **`return {"Hello": "World"}`**: This line returns a JSON response containing a dictionary with the key "Hello" and the value "World". FastAPI automatically converts Python dictionaries into JSON responses.
* **`@app.get("/items/{item_id}")`**: This decorator registers the function `read_item` to handle GET requests to the path "/items/{item\_id}". The `{item_id}` part defines a path parameter.
* **`async def read_item(item_id: int, q: str = None):`**: This defines an asynchronous function called `read_item` that accepts two parameters: `item_id` and `q`. `item_id` is a path parameter, and its type is specified as `int` using Python type hints. `q` is a query parameter with a default value of `None`. Type hints are crucial for FastAPI’s automatic data validation and documentation generation.
* **`return {"item_id": item_id, "q": q}`**: This line returns a JSON response containing the values of `item_id` and `q`.

### Running the Application

To run your FastAPI application, use the Uvicorn command-line tool. In your terminal, navigate to the directory containing `main.py` and execute the following command:

```bash
uvicorn main:app --reload
```

**Explanation:**

* **`uvicorn`**: This invokes the Uvicorn server.
* **`main:app`**: This specifies the module (`main.py`) and the FastAPI instance (`app`) that Uvicorn should serve. The colon separates the module name from the variable name.
* **`--reload`**: This option enables automatic code reloading. Whenever you make changes to your `main.py` file, Uvicorn will automatically restart the server, allowing you to see the changes reflected in your API without manually stopping and starting the server. This is extremely valuable during development.

### Accessing the API and Documentation

Once the server is running, you can access your API using a web browser or a tool like `curl`.

* **Root Path:** Open your web browser and navigate to `http://127.0.0.1:8000/`. You should see a JSON response: `{"Hello": "World"}`.
* **Item Path:** Navigate to `http://127.0.0.1:8000/items/5?q=somequery`. This will access the `/items/5` path with a query parameter `q` set to "somequery". The response will be: `{"item_id": 5, "q": "somequery"}`.
* **Automatic Documentation:** FastAPI automatically generates interactive API documentation. Navigate to `http://127.0.0.1:8000/docs` to access the Swagger UI documentation, or to `http://127.0.0.1:8000/redoc` to access the ReDoc documentation. These tools allow you to explore your API endpoints, view request parameters, and even test the API directly from your browser.

### Advanced Usage: Data Validation and Type Hints

FastAPI leverages Python type hints for data validation and automatic documentation. Let’s modify the `read_item` function to include more robust data validation:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    item_id: int
    q: str | None = None  # Allows q to be either a string or None

@app.get("/items/{item_id}")
async def read_item(item: Item):
    if item.item_id < 0:
        raise HTTPException(status_code=400, detail="Item ID must be a positive integer")
    return {"item_id": item.item_id, "q": item.q}
```

**Explanation:**

* **`from fastapi import HTTPException`**: Imports the `HTTPException` class for raising HTTP errors.
* **`from pydantic import BaseModel`**: Imports the `BaseModel` class from the Pydantic library, which is used for data validation and parsing.
* **`class Item(BaseModel):`**: Defines a Pydantic model called `Item` that inherits from `BaseModel`. This model defines the structure of the expected data.
* **`item_id: int`**: Specifies that the `item_id` field should be an integer.
* **`q: str | None = None`**: Specifies that the `q` field should be a string or `None`, and it has a default value of `None`.
* **`async def read_item(item: Item):`**: The `read_item` function now accepts an `Item` object as input. FastAPI automatically parses the request parameters and validates them against the `Item` model.
* **`if item.item_id < 0:`**: Checks if the `item_id` is negative.
* **`raise HTTPException(status_code=400, detail="Item ID must be a positive integer")`**: If the `item_id` is negative, this raises an HTTP 400 Bad Request error with a descriptive message.

Now, if you try to access `/items/-1`, you’ll receive an HTTP 400 error with the message "Item ID must be a positive integer". FastAPI automatically handles the error response based on the `HTTPException` you raise.

Explore the interactive documentation to see how FastAPI uses type hints to define the structure of your API endpoints and generate clear and concise documentation.

Start building your next API with FastAPI to experience its speed and simplicity.
