---
title: "How to Use Middleware in FastAPI"
date: 2026-01-17T21:47:32-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Middleware-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Middleware-in-FastAPI-1024x512.jpg"
slug: "how-to-use-middleware-in-fastapi"
---
FastAPI’s middleware system provides a powerful mechanism for intercepting and modifying requests and responses, enabling tasks like authentication, logging, and data transformation.

Middleware in FastAPI functions as a layer of software that sits between incoming HTTP requests and your application’s route handlers, allowing you to execute code before or after the request is processed. This feature promotes code reusability and separation of concerns by centralizing functionalities that would otherwise be scattered throughout your route handlers.

**Installation**

FastAPI’s middleware is built-in, so no separate installation is required. You simply need to import the necessary modules.

**Creating a Basic Middleware**

Let’s start by creating a simple middleware that logs the path of each incoming request.

```python
from fastapi import FastAPI, Request, Response
from fastapi.middleware import Middleware

app = FastAPI()

# Define a simple middleware function
async def log_path_middleware(request: Request, call_next):
    """
    Middleware function to log the path of incoming requests.
    """
    print(f"Request path: {request.url.path}")
    response = await call_next(request)  # Call the next middleware or route handler
    return response

# Add the middleware to the FastAPI application
app.add_middleware(Middleware(log_path_middleware))

@app.get("/")
async def read_root():
    return {"Hello": "World"}
```

In this example:

* `log_path_middleware` is our middleware function. It receives the `Request` object and a `call_next` function.
* `call_next(request)` is crucial; it passes control to the next middleware in the chain or, ultimately, to the route handler.
* `app.add_middleware(Middleware(log_path_middleware))` registers the middleware with the FastAPI application. The `Middleware` class is used to wrap the callable.

**Middleware with Request Body Access**

Middleware often needs to interact with the request body. Let’s create a middleware that converts the request body to JSON if it isn’t already. This is useful for APIs that expect JSON payloads but might receive them in different formats.

```python
from fastapi import FastAPI, Request, Response
from fastapi.middleware import Middleware
from typing import Optional
import json

app = FastAPI()

async def json_body_middleware(request: Request, call_next):
    """
    Middleware to convert request body to JSON if it's not already.
    """
    if request.headers.get("Content-Type") == "application/json":
        await call_next(request)  # Already JSON, skip conversion
        return
    
    try:
        body = await request.body()
        if body:
            try:
                request._replace(body=json.loads(body.decode())) #Convert bytes to JSON object
            except json.JSONDecodeError:
                pass #If not JSON, leave as is
    except Exception as e:
        print(f"Error processing request body: {e}")
    
    response = await call_next(request)
    return response

app.add_middleware(Middleware(json_body_middleware))

@app.post("/items/")
async def create_item(item: dict):
    """
    Endpoint that receives a JSON item.
    """
    return item
```

Key points in this example:

* The middleware checks the `Content-Type` header. If it’s already `application/json`, the middleware proceeds directly to the next step.
* `await request.body()` retrieves the raw request body as bytes.
* `json.loads(body.decode())` attempts to parse the body as JSON. Error handling is included in case the body is not valid JSON.
* `request._replace(body=...)` replaces the original request body with the parsed JSON object.

**Adding Headers to Responses with Middleware**

Middleware can also modify responses. Let’s create a middleware that adds a custom header to every response.

```python
from fastapi import FastAPI, Request, Response
from fastapi.middleware import Middleware

app = FastAPI()

async def add_header_middleware(request: Request, call_next):
    """
    Middleware to add a custom header to every response.
    """
    response = await call_next(request)
    response.headers["X-Custom-Header"] = "FastAPI Middleware"
    return response

app.add_middleware(Middleware(add_header_middleware))

@app.get("/items/")
async def read_items():
    return {"items": ["item1", "item2"]}
```

In this example:

* The middleware receives the `response` object from the route handler.
* `response.headers["X-Custom-Header"] = "FastAPI Middleware"` adds the custom header to the response.

**Order of Middleware**

The order in which you add middleware matters because they are executed sequentially. You can add multiple middleware, and their order of execution is determined by the order they were added.

```python
from fastapi import FastAPI, Request, Response
from fastapi.middleware import Middleware

app = FastAPI()

async def first_middleware(request: Request, call_next):
    print("First middleware")
    response = await call_next(request)
    return response

async def second_middleware(request: Request, call_next):
    print("Second middleware")
    response = await call_next(request)
    return response

app.add_middleware(Middleware(first_middleware))
app.add_middleware(Middleware(second_middleware))

@app.get("/test/")
async def test_route():
    return {"message": "Hello"}
```

In this case, “First middleware” will always execute before “Second middleware.”

**Global State and Middleware**

If you need to access global state within your middleware (e.g., a database connection), you can use a singleton pattern or dependency injection to manage it. However, be mindful of potential concurrency issues if the global state is mutable.

**Summary**

FastAPI middleware provides a flexible and powerful way to extend your application’s functionality without cluttering your route handlers. Explore FastAPI’s middleware to streamline your development process.
