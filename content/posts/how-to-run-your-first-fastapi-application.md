---
title: "How to Run Your First FastAPI Application"
date: 2026-01-17T21:47:40-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Run-Your-First-FastAPI-Application-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Run-Your-First-FastAPI-Application-1024x512.jpg"
slug: "how-to-run-your-first-fastapi-application"
---
FastAPI offers a modern and efficient way to build APIs with [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), but where do you even begin?

FastAPI is a high-performance web framework for building APIs with Python 3.7+ based on standard Python type hints. It simplifies the development process with automatic data validation, serialization, and interactive API documentation, enabling developers to create robust and maintainable applications quickly.

**Installation**

Before you can start building, you need to install FastAPI and Uvicorn, an ASGI server. Open your terminal and execute the following command:

```bash
pip install fastapi uvicorn
```

**Your First FastAPI Application**

Let’s build a simple FastAPI application that returns "Hello, World!".

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def read_root():
    return {"Hello": "World"}
```

Let’s break down this code:

1. **`from fastapi import FastAPI`**: This line imports the `FastAPI` class from the `fastapi` library. This class is the core of your FastAPI application.
2. **`app = FastAPI()`**: This creates an instance of the `FastAPI` class. This `app` object will be used to define your API endpoints and configure its behavior.
3. **`@app.get("/")`**: This is a decorator that registers the `read_root` function as a handler for HTTP GET requests to the root path ("/"). The `@app.get` decorator tells FastAPI that this function should be executed when a client makes a GET request to the root URL.
4. **`async def read_root():`**: This defines an asynchronous function called `read_root`. The `async` keyword indicates that this function can perform asynchronous operations, making it more efficient for handling concurrent requests. This is particularly important for I/O-bound operations like network requests or database interactions.
5. **`return {"Hello": "World"}`**: This line returns a Python dictionary. FastAPI automatically converts this dictionary into a JSON response that will be sent back to the client. FastAPI handles the serialization of Python objects to JSON format automatically, removing the need for manual JSON encoding.

**Running the Application**

To run your FastAPI application, use Uvicorn. Navigate to the directory where you saved your Python file (e.g., `main.py`) in your terminal and execute:

```bash
uvicorn main:app --reload
```

* `main`: This refers to the Python file name (without the `.py` extension).
* `app`: This refers to the FastAPI instance variable within the `main.py` file.
* `--reload`: This option enables automatic reloading of the server whenever you make changes to your code, facilitating faster development.

Once the server is running, open your web browser and go to `http://127.0.0.1:8000/`. You should see a JSON response:

```json
{"Hello": "World"}
```

**Adding a Path Parameter**

Let’s extend our application to include a path parameter. This allows us to pass data to our API endpoint via the URL.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}
```

In this example:

1. **`@app.get("/items/{item_id}")`**: The path `/items/{item_id}` now includes a path parameter `item_id`. The `{}` brackets denote a variable part of the URL.
2. **`async def read_item(item_id: int):`**: The `read_item` function now accepts an argument `item_id`. The `: int` type hint specifies that `item_id` is expected to be an integer. FastAPI will automatically validate that the value passed in the URL is indeed an integer. If not, it will return an error.

Now, if you navigate to `http://127.0.0.1:8000/items/5`, you’ll see:

```json
{"item_id": 5}
```

If you try to access `http://127.0.0.1:8000/items/abc`, you will receive an HTTP 400 error because "abc" cannot be converted to an integer.

**Adding Query Parameters**

Query parameters are key-value pairs appended to the URL after a question mark (`?`). They are used to pass optional data to an API endpoint.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/")
async def read_items(q: str = None):
    return {"q": q}
```

Here:

1. **`@app.get("/items/")`**: The path is `/items/`.
2. **`async def read_items(q: str = None):`**: The `read_items` function accepts an optional query parameter `q` of type string. `= None` provides a default value of `None` if the parameter is not provided in the URL.

Now, if you access `http://127.0.0.1:8000/items/`, you’ll see:

```json
{"q": null}
```

If you access `http://127.0.0.1:8000/items/?q=somequery`, you’ll see:

```json
{"q": "somequery"}
```

**Automatic API Documentation**

FastAPI automatically generates interactive API documentation using Swagger UI and ReDoc. You can access these at the following URLs:

* **Swagger UI:** `http://127.0.0.1:8000/docs`
* **ReDoc:** `http://127.0.0.1:8000/redoc`

These documents allow you to explore your API endpoints, view their parameters, and even test them directly from the browser. This significantly simplifies API development and testing.

Explore FastAPI’s rich feature set and start building your own APIs today.
