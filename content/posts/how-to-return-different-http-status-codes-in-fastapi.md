---
title: "How to Return Different HTTP Status Codes in FastAPI"
date: 2026-01-17T21:47:35-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Return-Different-HTTP-Status-Codes-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Return-Different-HTTP-Status-Codes-in-FastAPI-1024x512.jpg"
slug: "how-to-return-different-http-status-codes-in-fastapi"
---
FastAPI allows for granular control over your API’s responses, extending beyond the standard 200 OK to convey detailed information about the outcome of a request. HTTP status codes are essential for communicating the outcome of an API request, informing clients about success, errors, or other relevant conditions. Understanding how to return different status codes in FastAPI is crucial for building robust and informative APIs.

While FastAPI automatically handles a successful 200 OK response when a function returns a value, you often need to signal other outcomes, like resource not found (404), unauthorized access (401), or server errors (500). FastAPI provides straightforward mechanisms for returning these various codes, enhancing the clarity and reliability of your API.

No specific installation steps are needed, as this functionality is included in the core FastAPI library.

Let’s explore how to return different HTTP status codes in FastAPI with detailed examples:

**1. Returning 201 Created**

The 201 Created status code is typically used after successfully creating a new resource.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

@app.post("/items/", response_model=Item, status_code=201)
async def create_item(item: Item):
    """
    Creates a new item.

    Args:
        item: The item data to be created.

    Returns:
        The created item.
    """
    # In a real application, you would save the item to a database here.
    # For this example, we just return the item as is.
    return item
```

In this example, `status_code=201` is passed to the `create_item` function, explicitly telling FastAPI to return a 201 status code upon successful execution. The `response_model` ensures that the response body conforms to the `Item` schema.

**2. Returning 400 Bad Request**

The 400 Bad Request status code signifies that the client sent an invalid request. This can be due to missing parameters, incorrect data types, or validation errors.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

@app.post("/items/")
async def create_item(item: Item):
    if item.price <= 0:
        raise HTTPException(status_code=400, detail="Price must be positive")
    return item
```

Here, we use `HTTPException` to raise a 400 error. The `detail` argument provides a human-readable error message to the client. FastAPI automatically converts the `HTTPException` into a properly formatted HTTP response.

**3. Returning 401 Unauthorized**

The 401 Unauthorized status code indicates that authentication is required to access the resource.

```python
from fastapi import FastAPI, HTTPException
from fastapi.security import http
from typing import Optional

app = FastAPI()

async def authenticate(username: str, password: str):
    """
    Dummy authentication function.  Replace with actual authentication logic.
    """
    if username == "admin" and password == "secret":
        return True
    return False

@app.get("/admin/", response_class=dict)
async def admin_route(username: Optional[http.HTTPBearerCredentials] = None):
    if username is None or not await authenticate(username.username, username.password):
        raise HTTPException(status_code=401, detail="Invalid credentials")
    return {"message": "Access granted to admin route."}
```

This example utilizes FastAPI’s `HTTPBearer` for authentication. If authentication fails, an `HTTPException` with a 401 status code and a descriptive message is raised. Note that authentication logic should be replaced with production-ready techniques.

**4. Returning 404 Not Found**

The 404 Not Found status code is used when the requested resource doesn’t exist.

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    """
    Retrieves an item by its ID.

    Args:
        item_id: The ID of the item to retrieve.

    Returns:
        The item if found, otherwise raises a 404 error.
    """
    # Simulate checking if the item exists in a database.
    item_exists = False # Replace with actual database query

    if not item_exists:
        raise HTTPException(status_code=404, detail="Item not found")
    return {"item_id": item_id}
```

This example demonstrates raising an `HTTPException` with a 404 status code when an item is not found. The `detail` argument provides a user-friendly error message.

**5. Returning 500 Internal Server Error**

The 500 Internal Server Error status code indicates a generic server-side error. It’s typically used when an unexpected error occurs during request processing.

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

@app.get("/error-route/")
async def trigger_error():
    """
    Simulates an internal server error.
    """
    try:
        result = 1 / 0  # This will cause a ZeroDivisionError
        return {"result": result}
    except ZeroDivisionError:
        raise HTTPException(status_code=500, detail="An internal server error occurred")
```

In this example, a `try...except` block catches a `ZeroDivisionError` and raises an `HTTPException` with a 500 status code. In production, you would log the error details for debugging.

**6. Returning Arbitrary Status Codes with `HTTPResponse`**

For more control, you can use the `HTTPResponse` class directly.

```python
from fastapi import FastAPI, Response

app = FastAPI()

@app.get("/custom-status/")
async def custom_status():
    """
    Returns a custom status code using HTTPResponse.
    """
    return Response("Custom status code.", status_code=302, headers={"Location": "https://example.com"})
```

This example demonstrates returning a 302 Found status code with a custom message and a `Location` header, redirecting the client to `https://example.com`.

By mastering the use of HTTP status codes, you can create APIs that are not only functional but also communicative and user-friendly.

Explore FastAPI’s exception handling and security features to build robust and secure APIs.
