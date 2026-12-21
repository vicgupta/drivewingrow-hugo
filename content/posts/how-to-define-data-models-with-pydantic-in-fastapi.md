---
title: "How to Define Data Models with Pydantic in FastAPI"
date: 2026-01-17T21:47:38-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Define-Data-Models-with-Pydantic-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Define-Data-Models-with-Pydantic-in-FastAPI-1024x512.jpg"
slug: "how-to-define-data-models-with-pydantic-in-fastapi"
---
Pydantic and FastAPI work together to provide a robust and developer-friendly approach to data validation and serialization, which can significantly enhance the reliability and maintainability of your APIs.

Data models, at their core, are blueprints that define the structure and expected data types for the information your application handles, ensuring consistency and preventing errors. Pydantic, a [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) library, excels at defining these data models, and FastAPI, a modern, fast (high-performance) web framework for building APIs, seamlessly integrates with Pydantic to validate incoming data and serialize outgoing responses.

**Installation**

First, you’ll need to install Pydantic and FastAPI. Using pip, run the following command:

```bash
pip install pydantic fastapi uvicorn
```

Uvicorn is an ASGI server that will be used to run the FastAPI application.

**Defining Data Models with Pydantic**

Let’s start by defining a simple data model for a `User` using Pydantic. This model will include fields for `id`, `name`, and `email`.

```python
from pydantic import BaseModel, validator
from typing import Optional

class User(BaseModel):
    id: int
    name: str
    email: Optional[str] = None  # Optional field with a default value of None

    @validator('email')
    def validate_email(cls, value):
        if value is not None and "@" not in value:
            raise ValueError("Invalid email format")
        return value
```

In this code:

* `BaseModel` is the base class for Pydantic models.
* `id: int` defines an integer field named `id`.
* `name: str` defines a string field named `name`.
* `email: Optional[str] = None` defines an optional string field named `email`. The `Optional` type hint from `typing` indicates that the field can be `str` or `None`. The `= None` provides a default value if the field is not provided.
* `@validator('email')` is a decorator that registers a custom validator function for the `email` field.
* `validate_email(cls, value)` is the validator function. It checks if the email contains an "@" symbol. If not, it raises a `ValueError`. Validators provide a way to perform custom validation logic on your data models.

**Integrating Pydantic Models with FastAPI**

Now, let’s integrate this `User` model into a FastAPI application.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    id: int
    name: str
    email: Optional[str] = None

    @validator('email')
    def validate_email(cls, value):
        if value is not None and "@" not in value:
            raise ValueError("Invalid email format")
        return value

@app.post("/users/", response_model=User)
async def create_user(user: User):
    """
    Creates a new user.

    Args:
        user: The user data in JSON format.

    Returns:
        The created user data.
    """
    # In a real application, this would save the user to a database
    return user

@app.get("/users/{user_id}", response_model=User)
async def read_user(user_id: int):
    """
    Retrieves a user by ID.

    Args:
        user_id: The ID of the user to retrieve.

    Returns:
        The user data.
    """
    # Simulate fetching a user from a database
    user = User(id=user_id, name="John Doe", email="john.doe@example.com")
    return user
```

In this code:

* `app = FastAPI()` initializes a FastAPI application.
* `@app.post("/users/", response_model=User)` defines a POST endpoint at `/users/`. The `response_model=User` argument tells FastAPI to serialize the response using the `User` Pydantic model.
* `async def create_user(user: User)` defines the asynchronous function that handles the POST request. The `user: User` argument tells FastAPI to automatically parse the request body as JSON and validate it against the `User` Pydantic model. If the data doesn’t conform to the model, FastAPI will return an HTTP 422 Unprocessable Entity error with detailed validation errors.
* `@app.get("/users/{user_id}", response_model=User)` defines a GET endpoint at `/users/{user_id}`. Similar to the POST endpoint, `response_model=User` tells FastAPI to serialize the response using the `User` model.
* `async def read_user(user_id: int)` is the asynchronous function that handles the GET request. The `user_id: int` argument automatically converts the path parameter to an integer.

**Running the Application**

Save the code above as `main.py` and run the following command to start the FastAPI application using Uvicorn:

```bash
uvicorn main:app --reload
```

The `--reload` flag enables automatic reloading of the server on code changes, which is convenient during development.

**Testing the API**

Now, you can test the API using tools like `curl` or Postman.

**Example using `curl`:**

**Create a user (POST):**

```bash
curl -X POST -H "Content-Type: application/json" -d '{"id": 1, "name": "Alice", "email": "alice@example.com"}' http://127.0.0.1:8000/users/
```

**Retrieve a user (GET):**

```bash
curl http://127.0.0.1:8000/users/1
```

**Demonstrating Validation Errors**

If you send invalid data, Pydantic will raise validation errors. For example:

```bash
curl -X POST -H "Content-Type: application/json" -d '{"id": "abc", "name": "Bob"}' http://127.0.0.1:8000/users/
```

This request will fail because the `id` field is expected to be an integer, not a string. FastAPI will return a 422 Unprocessable Entity error with details about the validation failure. Similarly, sending an email without an "@" symbol will also trigger a validation error due to the custom validator.

**Advanced Usage**

* **Nested Models:** Pydantic supports nested models, allowing you to define complex data structures.
* **Custom Types:** You can define custom types and validation logic for specific fields.
* **Serialization and Deserialization:** Pydantic handles both serialization (converting Python objects to JSON) and deserialization (converting JSON to Python objects).
* **Field Aliases:** You can use field aliases to map different field names in the request body and the model definition.
* **Data Classes:** Pydantic models can be easily generated from Python data classes.

By leveraging Pydantic’s validation capabilities within your FastAPI applications, you’ll create APIs that are more robust, easier to maintain, and provide better user experiences.

Explore the Pydantic documentation to discover the full range of features and customization options available.
