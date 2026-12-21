---
title: "How to Work with Query Parameters in FastAPI"
date: 2026-01-17T21:47:36-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Work-with-Query-Parameters-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Work-with-Query-Parameters-in-FastAPI-1024x512.jpg"
slug: "how-to-work-with-query-parameters-in-fastapi"
---
FastAPI allows you to build robust and flexible APIs, and understanding how to handle query parameters is crucial for creating dynamic endpoints.

Query parameters are key-value pairs appended to a URL after a question mark (`?`), used to pass additional information to a server, and FastAPI provides a clean and type-safe way to access and utilize them. They enable you to customize API behavior without altering the fundamental endpoint, making your APIs more versatile and user-friendly.

**Installation**

Ensure you have FastAPI and Uvicorn installed. If not, use pip:

```bash
pip install fastapi uvicorn
```

**Basic Query Parameters**

Let’s start with a simple example. Suppose you want to create an endpoint that retrieves products based on a given `limit`.

```python
from typing import Optional

from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/products/")
async def read_products(limit: int = Query(10, gt=0)):
    """
    Retrieves a list of products with a specified limit.

    - **limit**: The maximum number of products to return. Must be greater than 0.  Defaults to 10.
    """
    products = [
        {"id": 1, "name": "Product A"},
        {"id": 2, "name": "Product B"},
        {"id": 3, "name": "Product C"},
    ]
    return products[:limit]
```

In this example:

* We import `Query` from `fastapi`.
* `@app.get("/products/")` defines a GET endpoint at `/products/`.
* `limit: int = Query(10, gt=0)` declares a query parameter named `limit` of type `int`.
  + `Query(10)` sets the default value to 10.
  + `gt=0` is a constraint, ensuring that the `limit` value is greater than 0. FastAPI will automatically handle validation and return an error if the constraint is not met.
* The function `read_products` retrieves the `limit` value from the query parameters.
* The endpoint returns a slice of the `products` list based on the provided `limit`.

To test this, you can access the following URLs:

* `http://127.0.0.1:8000/products/` (returns the first 10 products – which in this case, are all 3 products).
* `http://127.0.0.1:8000/products/?limit=5` (returns the first 5 products).
* `http://127.0.0.1:8000/products/?limit=0` (returns an error because the `limit` is not greater than 0).

**Optional Query Parameters**

Sometimes, a query parameter might not always be necessary. In such cases, you can mark it as optional using `Optional`.

```python
from typing import Optional

from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/search/")
async def search_products(query: Optional[str] = Query(None, max_length=50)):
    """
    Searches for products based on a given query string.

    - **query**: The search query string.  Optional. Maximum length is 50 characters.
    """
    products = [
        {"id": 1, "name": "Product A"},
        {"id": 2, "name": "Product B"},
        {"id": 3, "name": "Product C"},
    ]

    if query:
        results = [product for product in products if query.lower() in product["name"].lower()]
    else:
        results = products

    return results
```

In this example:

* `query: Optional[str] = Query(None, max_length=50)` declares an optional query parameter `query` of type `str`.
  + `Optional[str]` means the parameter can be either a string or `None`.
  + `Query(None)` sets the default value to `None`.
  + `max_length=50` is a constraint that limits the maximum length of the query string to 50 characters.
* The function `search_products` checks if the `query` parameter is provided. If it is, it filters the products based on the query string. Otherwise, it returns all products.

You can test this with:

* `http://127.0.0.1:8000/search/` (returns all products).
* `http://127.0.0.1:8000/search/?query=product` (returns products containing "product" in their name).
* `http://127.0.0.1:8000/search/?query=verylongquerystringthatisover50characters` (returns an error because the query exceeds the maximum length).

**Multiple Query Parameters**

You can also define multiple query parameters in a single endpoint.

```python
from typing import Optional

from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/items/")
async def read_items(
    item_id: int = Query(..., gt=0),
    category: Optional[str] = Query(None),
    page: int = Query(1, gt=0)
):
    """
    Retrieves items based on various query parameters.

    - **item_id**: The ID of the item to retrieve. Required and must be greater than 0.
    - **category**: The category of the item. Optional.
    - **page**: The page number to retrieve. Required and must be greater than 0.
    """
    items = [
        {"id": 1, "name": "Item A", "category": "Electronics"},
        {"id": 2, "name": "Item B", "category": "Clothing"},
        {"id": 3, "name": "Item C", "category": "Electronics"},
    ]

    filtered_items = [
        item for item in items if item["id"] == item_id
    ]

    if category:
        filtered_items = [item for item in filtered_items if item["category"] == category]

    return filtered_items[:10]  # Simulate pagination
```

In this example:

* `item_id: int = Query(..., gt=0)` declares `item_id` as a required parameter (using `...` as the default value). It must be greater than 0.
* `category: Optional[str] = Query(None)` declares `category` as an optional parameter.
* `page: int = Query(1, gt=0)` declares `page` as a required parameter, defaulting to 1, and requiring it to be greater than 0.
* The function `read_items` filters the items based on the provided `item_id` and `category` parameters.

Test URLs:

* `http://127.0.0.1:8000/items/?item_id=1&page=2` (returns the item with ID 1 on page 2).
* `http://127.0.0.1:8000/items/?item_id=2&category=Clothing` (returns the item with ID 2 and category "Clothing").
* `http://127.0.0.1:8000/items/?item_id=-1` (returns an error because `item_id` must be greater than 0).

**Data Validation and Constraints**

FastAPI automatically validates query parameters based on their type annotations and any constraints you specify. Common constraints include:

* `gt`: Greater than
* `ge`: Greater than or equal to
* `lt`: Less than
* `le`: Less than or equal to
* `min_length`: Minimum length for strings
* `max_length`: Maximum length for strings
* `multiple_of`: The value must be a multiple of a specific number.
* `regex`: The value must match a specific regular expression.

FastAPI will return a 422 (Unprocessable Entity) error if a query parameter violates any of its constraints. This simplifies error handling and provides clear feedback to the client.

By effectively using query parameters, you can build flexible and dynamic APIs with FastAPI.

Explore the possibilities of query parameters to enhance your API’s functionality and user experience.
