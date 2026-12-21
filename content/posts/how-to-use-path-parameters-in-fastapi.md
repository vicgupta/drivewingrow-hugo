---
title: "How to Use Path Parameters in FastAPI"
date: 2026-01-17T21:47:37-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Path-Parameters-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Path-Parameters-in-FastAPI-1024x512.jpg"
slug: "how-to-use-path-parameters-in-fastapi"
---
FastAPI allows you to build flexible and dynamic APIs, and understanding how to incorporate path parameters is crucial for creating robust endpoints.

Path parameters are a fundamental part of building RESTful APIs, allowing you to define endpoints that accept values within the URL itself, enabling you to dynamically retrieve or manipulate resources. They provide a way to specify particular instances of a resource identified by the endpoint.

**Installation**

If you don’t have FastAPI and Uvicorn installed, you can install them using pip:

```bash
pip install fastapi uvicorn
```

**Defining Path Parameters**

Path parameters are defined within the path operation using curly braces `{}`. FastAPI automatically extracts these values from the URL and passes them as arguments to your endpoint function. Let’s look at a basic example:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    """
    This endpoint retrieves an item by its ID.

    Args:
        item_id: The ID of the item to retrieve.  Must be an integer.

    Returns:
        A dictionary containing the item ID.
    """
    return {"item_id": item_id}
```

In this example, `/items/{item_id}` defines a path parameter named `item_id`. The type annotation `int` specifies that the value passed for `item_id` must be an integer. If a non-integer value is provided, FastAPI will automatically return a 400 Bad Request error.

**Accessing Path Parameters**

The `item_id` is passed as an argument to the `read_item` function. You can then use this value within your function logic to retrieve data, perform calculations, or generate responses.

If you were to run this application and access the endpoint with a URL like `/items/5`, FastAPI would pass the value `5` to the `read_item` function, and the function would return `{"item_id": 5}`.

**Multiple Path Parameters**

You can define multiple path parameters within a single endpoint.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/{item_id}/{item_version}")
async def read_item_version(item_id: int, item_version: str):
    """
    This endpoint retrieves a specific version of an item.

    Args:
        item_id: The ID of the item.
        item_version: The version of the item.

    Returns:
        A dictionary containing the item ID and version.
    """
    return {"item_id": item_id, "item_version": item_version}
```

Here, the endpoint `/items/{item_id}/{item_version}` defines two path parameters: `item_id` (an integer) and `item_version` (a string). Accessing this endpoint with a URL like `/items/10/v2` would pass `10` as the value for `item_id` and `"v2"` as the value for `item_version`.

**Optional Path Parameters**

FastAPI does not directly support optional path parameters in the same way that some other frameworks might. However, you can achieve a similar effect by using query parameters or by defining multiple endpoints. Let’s illustrate with an example demonstrating an endpoint that *could* use a query parameter if the path parameter is omitted.

```python
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(
    item_id: int,
    q: str | None = Query(None) # Optional query parameter
):
    """
    This endpoint retrieves an item by its ID.  It can also optionally
    take a query parameter 'q' for additional filtering.

    Args:
        item_id: The ID of the item to retrieve.
        q: An optional query parameter for filtering.

    Returns:
        A dictionary containing the item ID and optionally the query.
    """
    result = {"item_id": item_id}
    if q:
        result["query"] = q
    return result
```

In this case, if you access `/items/12`, the `q` parameter will be `None`. If you access `/items/12?q=some_value`, the `q` parameter will be `"some_value"`. This emulates the optional behavior.

**Path Parameter Validation and Conversion**

FastAPI automatically validates and converts path parameters based on their type annotations. This means it handles type coercion and validation for you, reducing boilerplate code and improving API reliability.

For example, if you declare a path parameter as `int`, FastAPI will attempt to convert the value from the URL to an integer. If the conversion fails, it will raise a 400 Bad Request error.

**Path Parameter Constraints**

You can add constraints to path parameters to further restrict the allowed values. Let’s demonstrate with a regular expression constraint.

```python
from fastapi import FastAPI
from pydantic import validator

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: str):
    """
    This endpoint retrieves an item by its ID, which must match a specific pattern.

    Args:
        item_id: The ID of the item, which must match the regex pattern.

    Returns:
        A dictionary containing the item ID.
    """
    return {"item_id": item_id}
```

While the above code doesn’t *directly* show a constraint, the key is the type annotation. For more complex validation, you’d use `pydantic` models and the `@validator` decorator.

**Using Path Parameters with Pydantic Models**

For more complex data structures, it’s highly recommended to use Pydantic models to define your path parameters.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    item_id: int
    item_name: str

@app.get("/items/{item_id}")
async def read_item(item: Item):
    """
    This endpoint retrieves an item by its ID, using a Pydantic model.

    Args:
        item: The item data, extracted from the path parameters.

    Returns:
        A dictionary containing the item data.
    """
    return item.dict()
```

With this setup, if you access `/items/20`, FastAPI will try to parse the URL into a `Item` model. This allows you to enforce more complex validation and data transformation rules. In this case, the `item_id` will be extracted from the path and the request will fail if it’s not an integer.

Understanding and utilizing path parameters effectively is essential for building powerful and flexible APIs with FastAPI.

Explore the documentation for more advanced validation and customization options.
