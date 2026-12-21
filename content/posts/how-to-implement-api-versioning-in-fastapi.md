---
title: "How to Implement API Versioning in FastAPI"
date: 2026-01-17T21:47:28-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Implement-API-Versioning-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Implement-API-Versioning-in-FastAPI-1024x512.jpg"
slug: "how-to-implement-api-versioning-in-fastapi"
---
API versioning is a crucial aspect of software development, ensuring backward compatibility and allowing for gradual changes without disrupting existing integrations. API versioning is the practice of providing different versions of an API to accommodate evolving needs, allowing developers to migrate at their own pace while maintaining support for older implementations.

**Installation**

To begin, ensure you have FastAPI and Uvicorn installed. If not, you can install them using pip:

```bash
pip install fastapi uvicorn
```

**Implementation Strategies**

There are several common strategies for implementing API versioning in FastAPI. We will explore three primary methods: URL-based versioning, header-based versioning, and Accept header-based versioning. Each has its advantages and disadvantages, and the best choice depends on your specific requirements.

**1. URL-Based Versioning**

This is arguably the most common and straightforward approach. It involves including the version number in the URL path.

```python
from fastapi import FastAPI, APIRouter

app = FastAPI()

router_v1 = APIRouter(prefix="/v1", tags="v1")
router_v2 = APIRouter(prefix="/v2", tags="v2")

@router_v1.get("/items/{item_id}")
async def read_item_v1(item_id: int):
    return {"item_id": item_id, "version": "v1"}

@router_v2.get("/items/{item_id}")
async def read_item_v2(item_id: int):
    return {"item_id": item_id, "version": "v2", "additional_field": "new_feature"}

app.include_router(router_v1)
app.include_router(router_v2)
```

In this example, `/v1/items/123` would access the version 1 endpoint, while `/v2/items/123` would access version 2. The `prefix` parameter in `APIRouter` automatically adds the version to the URL path. The `tags` parameter is for documentation purposes.

**Advantages:**

* Simple to understand and implement.
* Easy for clients to discover available versions.
* Clear separation of API versions in URLs.

**Disadvantages:**

* Can make URLs longer and potentially less clean.
* May require more URL routing logic in complex applications.

**2. Header-Based Versioning**

With header-based versioning, clients specify the desired API version in a custom HTTP header.

```python
from fastapi import FastAPI, Header, HTTPException
from typing import Optional

app = FastAPI()

async def read_items_with_version(item_id: int, version: Optional[str] = Header(None)):
    if version == "v1":
        return {"item_id": item_id, "version": "v1"}
    elif version == "v2":
        return {"item_id": item_id, "version": "v2", "additional_field": "new_feature"}
    else:
        raise HTTPException(status_code=400, detail="Invalid API version specified in header")

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return await read_items_with_version(item_id)
```

In this example, a client would send a request with a header like `X-API-Version: v2`. The `Header` function extracts the header value. If the version is not specified or is invalid, an HTTP 400 error is returned.

**Advantages:**

* Cleaner URLs.
* Allows for more flexibility in version negotiation.

**Disadvantages:**

* Requires clients to explicitly specify the version.
* Can be less discoverable for clients.
* Adds complexity to request parsing.

**3. Accept Header-Based Versioning**

This method leverages the standard `Accept` header to indicate the preferred media type, which can include version information.

```python
from fastapi import FastAPI, Header, HTTPException
from typing import Optional

app = FastAPI()

async def read_items_with_accept_version(item_id: int, accept: Optional[str] = Header(None)):
    if accept == "application/vnd.myapp.v1+json":
        return {"item_id": item_id, "version": "v1"}
    elif accept == "application/vnd.myapp.v2+json":
        return {"item_id": item_id, "version": "v2", "additional_field": "new_feature"}
    else:
        raise HTTPException(status_code=400, detail="Invalid API version specified in Accept header")

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return await read_items_with_accept_version(item_id)
```

Here, the client would include an `Accept` header like `application/vnd.myapp.v2+json`. The endpoint logic then checks this header value. This method is generally considered more RESTful. The `vnd.myapp` part is a reverse domain name notation to identify the API provider.

**Advantages:**

* Leverages standard HTTP headers.
* More RESTful approach.

**Disadvantages:**

* Requires clients to understand and use the `Accept` header correctly.
* Can be verbose and less intuitive for clients.
* Requires careful planning of media type formats.

**Deprecation and Sunsetting**

When deprecating older API versions, it’s crucial to provide clear communication and a reasonable transition period. Include deprecation notices in your API documentation and consider sending warnings in response headers for older versions. Eventually, older versions should be sunsetted, and clients should be migrated to the latest version.

**Choosing the Right Strategy**

The best versioning strategy depends on your specific needs and the constraints of your project. URL-based versioning is often a good starting point due to its simplicity. Header-based versioning provides more flexibility, while Accept header-based versioning is more RESTful but can be more complex.

Explore the possibilities and choose the approach that best aligns with your application’s architecture and client expectations.

Consider implementing a comprehensive versioning strategy to maintain a robust and adaptable API.
