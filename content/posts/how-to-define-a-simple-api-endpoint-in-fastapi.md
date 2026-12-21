---
title: "How to Define a Simple API Endpoint in FastAPI"
date: 2026-01-17T21:47:39-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Define-a-Simple-API-Endpoint-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Define-a-Simple-API-Endpoint-in-FastAPI-1024x512.jpg"
slug: "how-to-define-a-simple-api-endpoint-in-fastapi"
---
FastAPI simplifies the creation of robust APIs, but understanding how to define a basic endpoint is the crucial first step.

An API endpoint represents a specific URL that clients can access to request data or perform actions, and FastAPI makes defining these endpoints surprisingly straightforward through path operations and request/response handling. FastAPI leverages [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) type hints for data validation and automatic API documentation generation, greatly reducing boilerplate and potential errors.

**Installation**

Before we begin, you’ll need FastAPI and a ASGI server like Uvicorn. Install them using pip:

```bash
pip install fastapi uvicorn
```

**Defining a Simple Endpoint**

Let’s build a simple API endpoint that returns a greeting. We will use the `@app.get()` decorator to define a GET request.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def read_root():
    return {"Hello": "World"}
```

In this code:

* `from fastapi import FastAPI`: This line imports the `FastAPI` class from the `fastapi` library.
* `app = FastAPI()`: This creates an instance of the FastAPI application. This `app` object will be used to define and run your API.
* `@app.get("/")`: This is a decorator. Decorators modify the behavior of a function. Here, `@app.get("/")` tells FastAPI that the function immediately following it (`read_root`) should handle GET requests to the root path ("/"). The path "/" indicates the base URL of your API.
* `async def read_root():`: This defines an asynchronous function named `read_root`. The `async` keyword indicates that this function can perform asynchronous operations, which is ideal for I/O-bound tasks like network requests.
* `return {"Hello": "World"}`: This line returns a Python dictionary. FastAPI automatically converts this dictionary into a JSON response, which is a standard format for APIs.

**Running the Application**

To run the application, use Uvicorn:

```bash
uvicorn main:app --reload
```

Replace `main` with the name of your Python file (if it’s not `main.py`). The `--reload` flag enables automatic reloading of the server whenever you make changes to the code.

Now, open your web browser and navigate to `http://127.0.0.1:8000/`. You should see the JSON response:

```json
{"Hello": "World"}
```

**Adding Path Parameters**

Path parameters allow you to create endpoints that accept values from the URL. For example, to create an endpoint that greets a specific name, you can use the following code:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/greeting/{name}")
async def read_greeting(name: str):
    return {"greeting": f"Hello, {name}!"}
```

In this code:

* `@app.get("/greeting/{name}")`: The `{name}` part indicates a path parameter. FastAPI will capture the value from the URL and pass it as an argument to the function.
* `async def read_greeting(name: str):`: The `name: str` part declares that the `name` argument should be a string. FastAPI uses this type hint for data validation. If the URL provides a value that cannot be converted to a string, FastAPI will return an error.
* `return {"greeting": f"Hello, {name}!"}`: This line constructs a greeting message using an f-string and returns it as a JSON response.

To test this endpoint, navigate to `http://127.0.0.1:8000/greeting/Alice`. You should see:

```json
{"greeting": "Hello, Alice!"}
```

**Query Parameters**

Query parameters are passed in the URL after a question mark (`?`). They are optional and are used to filter or refine the results.

```python
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/items/")
async def read_items(limit: int = Query(10, default=10)):
    return {"items": [f"Item {i}" for i in range(limit)]}
```

Here:

* `@app.get("/items/")`: Defines a GET endpoint for `/items/`.
* `limit: int = Query(10, default=10)`: Declares a query parameter named `limit` of type `int`. `Query(10, default=10)` sets the default value to 10 if the parameter is not provided in the URL.
* `return {"items": [f"Item {i}" for i in range(limit)]}`: Creates a list of items and returns it as a JSON response.

Now, you can access this endpoint with or without the `limit` query parameter.  
`http://127.0.0.1:8000/items/` will return 10 items, while `http://127.0.0.1:8000/items/?limit=20` will return 20 items.

**Request Body**

To process data sent by the client, you can use request bodies, often in formats like JSON.

```python
from fastapi import FastAPI, Request

app = FastAPI()

@app.post("/calculate_sum/")
async def calculate_sum(request: Request):
    data = await request.json()
    a = data.get("a", 0)
    b = data.get("b", 0)
    return {"sum": a + b}
```

Key points:

* `@app.post("/calculate_sum/")`: Defines a POST endpoint for `/calculate_sum/`. POST is typically used for creating or updating resources.
* `async def calculate_sum(request: Request):`: The `request: Request` parameter receives the incoming request object.
* `data = await request.json()`: Retrieves the JSON data from the request body. The `await` keyword is necessary because reading the request body is an asynchronous operation.
* `a = data.get("a", 0)` and `b = data.get("b", 0)`: Extracts the values of "a" and "b" from the JSON data. The `.get(key, default)` method safely retrieves values, providing a default value of 0 if the key is not found.
* `return {"sum": a + b}`: Calculates the sum of "a" and "b" and returns it as a JSON response.

To test this endpoint, send a POST request to `http://127.0.0.1:8000/calculate_sum/` with the following JSON body:

```json
{"a": 5, "b": 3}
```

You should receive the response:

```json
{"sum": 8}
```

This covers the fundamentals of defining simple API endpoints in FastAPI.

Explore the automatic API documentation at `/docs` to deepen your understanding.
