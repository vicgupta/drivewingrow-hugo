---
title: "How to Use Dependency Injection in FastAPI"
date: 2026-01-17T21:47:34-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Dependency-Injection-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Dependency-Injection-in-FastAPI-1024x512.jpg"
slug: "how-to-use-dependency-injection-in-fastapi"
---
Dependency injection is a powerful technique that can significantly improve the testability and maintainability of your FastAPI applications, but understanding how it works can initially seem complex. Dependency injection is a design pattern that allows you to supply dependencies to a class or function from an external source rather than having the class or function create them itself. This promotes loose coupling, making your code more modular and easier to test.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Basic Dependency Injection with FastAPI](#Basic_Dependency_Injection_with_FastAPI)
* [Scoping Dependencies](#Scoping_Dependencies)
* [Overriding Dependencies](#Overriding_Dependencies)
* [Using Typed Dependencies with Annotated](#Using_Typed_Dependencies_with_Annotated)
* [Summary](#Summary)

### Installation

No specific packages are required beyond a standard FastAPI installation. You’ll likely already have the necessary tools. If not, you can install FastAPI with:

```bash
pip install fastapi
pip install uvicorn
```

### Basic Dependency Injection with FastAPI

FastAPI has built-in support for dependency injection, streamlining the process of managing dependencies within your application. Let’s start with a simple example. Imagine you have a service that fetches data from a database.

```python
from fastapi import FastAPI, Depends
from typing import Annotated

app = FastAPI()

# A simple data source (simulating a database)
class Database:
    def __init__(self):
        self.data = {"item1": "value1", "item2": "value2"}

    def get_data(self, item_id):
        return self.data.get(item_id)

# A dependency – a class that relies on the Database
class DataService:
    def __init__(self, database: Database):
        self.database = database

    def get_item(self, item_id):
        return self.database.get_data(item_id)

# A function dependency (alternative to a class dependency)
def get_database() -> Database:
    return Database()

# Route that uses the DataService class as a dependency
@app.get("/item/{item_id}")
async def read_item(item_id: str, data_service: DataService = Depends()):
    item = data_service.get_item(item_id)
    if item:
        return {"item_id": item_id, "value": item}
    else:
        return {"item_id": item_id, "value": None}

# Route that uses the function dependency
@app.get("/item_function/{item_id}")
async def read_item_function(item_id: str, database: Database = Depends(get_database)):
    item = database.get_data(item_id)
    if item:
        return {"item_id": item_id, "value": item}
    else:
        return {"item_id": item_id, "value": None}
```

In this example:

* `Database` simulates a data source.
* `DataService` *depends* on the `Database`. Instead of creating a `Database` instance itself, it receives one as an argument to its constructor.
* `get_database` is a function that returns a new `Database` instance. This function is registered as a dependency.
* The `read_item` endpoint utilizes `DataService` as a dependency using `Depends()`. FastAPI automatically creates an instance of `DataService` and injects a `Database` instance into it.
* The `read_item_function` endpoint uses the `get_database` function and injects the returned `Database` instance.

### Scoping Dependencies

FastAPI supports different dependency scopes:

* **Request:** A new instance is created for each request. This is the default.
* **Session:** A single instance is created per user session.
* **Singleton:** A single instance is created for the entire application lifecycle.

You can control the scope using the `scope` parameter when defining dependencies.

```python
from fastapi import FastAPI, Depends
from typing import Annotated

app = FastAPI()

class SingletonService:
    def __init__(self):
        self.counter = 0

    def increment_counter(self):
        self.counter += 1
        return self.counter

# Register the singleton dependency
singleton_service = Annotated[SingletonService(), scope="singleton"]

@app.get("/singleton")
async def read_singleton(service: SingletonService = Depends(singleton_service)):
    service.increment_counter()
    return {"counter": service.counter}
```

In this example, `SingletonService` is registered with a scope of "singleton." This means only one instance of `SingletonService` will be created for the entire application. Each request to `/singleton` will increment the counter on that single instance.

### Overriding Dependencies

Sometimes, you need to provide a specific implementation of a dependency for a particular endpoint or dependency. FastAPI allows you to override dependencies.

```python
from fastapi import FastAPI, Depends

app = FastAPI()

class ProductionDatabase:
    def get_data(self, item_id):
        return f"Production data for {item_id}"

class TestDatabase:
    def get_data(self, item_id):
        return f"Test data for {item_id}"

@app.get("/production_data/{item_id}")
async def get_production_data(item_id: str, db: ProductionDatabase = Depends()):
    return {"data": db.get_data(item_id)}

@app.get("/test_data/{item_id}")
async def get_test_data(item_id: str, db: TestDatabase = Depends()):
    return {"data": db.get_data(item_id)}
```

Here, `ProductionDatabase` and `TestDatabase` provide different data retrieval implementations. The `/production_data` endpoint uses `ProductionDatabase`, while the `/test_data` endpoint uses `TestDatabase`.

### Using Typed Dependencies with `Annotated`

FastAPI’s `Annotated` type allows you to add metadata to dependencies, which can be useful for documentation, validation, and more.

```python
from fastapi import FastAPI, Depends
from typing import Annotated

app = FastAPI()

class MyService:
    def do_something(self):
        return "Something done"

# Annotated with a description for documentation
my_service = Annotated[MyService(), description="Performs a specific action"]

@app.get("/do_something")
async def perform_action(service: Annotated[MyService(), description="Performs a specific action] = Depends()):
    return {"result": service.do_something()}
```

The `Annotated` type provides a flexible way to enrich your dependency definitions.

### Summary

Dependency injection in FastAPI facilitates cleaner, more testable, and maintainable code by decoupling components and promoting modularity. Explore different scopes and overriding techniques to tailor your dependencies to your application’s specific needs.

Experiment with dependency injection to unlock a new level of flexibility and testability in your FastAPI projects.
