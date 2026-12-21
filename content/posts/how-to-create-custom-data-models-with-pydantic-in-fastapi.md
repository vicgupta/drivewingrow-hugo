---
title: "How to Create Custom Data Models with Pydantic in FastAPI"
date: 2026-01-17T21:47:33-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Create-Custom-Data-Models-with-Pydantic-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Create-Custom-Data-Models-with-Pydantic-in-FastAPI-1024x512.jpg"
slug: "how-to-create-custom-data-models-with-pydantic-in-fastapi"
---
Pydantic’s power extends far beyond simple data validation, allowing you to sculpt the very structure of the data your FastAPI application handles.

Data models are fundamental building blocks in any application, defining the structure and types of data that your application processes; Pydantic provides a robust way to define these models, enabling data validation, serialization, and deserialization with remarkable ease.

**Installation**

First, ensure you have FastAPI and Pydantic installed. If not, install them using pip:

```bash
pip install fastapi pydantic
```

**Basic Data Models**

Let’s start with a very simple example. We’ll define a model for a `User` with a name and an age.

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
```

In this example, `User` inherits from `BaseModel`, the foundation for all Pydantic models. The `name` attribute is declared as a string (`str`), and `age` as an integer (`int`). Pydantic automatically enforces these types during validation.

**Creating an Instance and Validation**

Now, let’s create an instance of this model and see how Pydantic handles validation:

```python
# Valid User
user_data = {"name": "Alice", "age": 30}
user = User(**user_data)
print(user)

# Invalid User - Age is a string
invalid_user_data = {"name": "Bob", "age": "thirty"}
try:
    invalid_user = User(**invalid_user_data)
except Exception as e:
    print(e)
```

The first instance is created successfully, showcasing the model’s ability to handle valid data. The second instance, however, raises a validation error because the `age` is a string instead of an integer. This demonstrates Pydantic’s core functionality: data validation.

**Custom Validation with `validator`**

Pydantic allows you to define custom validation rules using the `@validator` decorator. This provides granular control over the data validation process. Let’s add a validator to ensure that the user’s age is within a reasonable range.

```python
from pydantic import BaseModel, validator

class User(BaseModel):
    name: str
    age: int

    @validator('age')
    def age_must_be_positive(cls, value):
        if value <= 0:
            raise ValueError('Age must be positive')
        return value
```

The `@validator('age')` decorator indicates that the `age_must_be_positive` method will be used to validate the `age` field. Inside the validator, we check if the value is less than or equal to zero; if it is, a `ValueError` is raised. Otherwise, the original value is returned.

**Validation Errors**

When a validation error occurs, Pydantic provides detailed error information that can be invaluable for debugging and providing user-friendly error messages. Let’s create an invalid user and examine the error output.

```python
invalid_user_data = {"name": "Charlie", "age": -5}

try:
    user = User(**invalid_user_data)
except Exception as e:
    print(e)
```

The error message clearly identifies the field that failed validation (`age`) and the reason for the failure (`Age must be positive`). This level of detail streamlines the debugging process.

**Using Models in FastAPI Endpoints**

Now, let’s integrate our `User` model into a FastAPI endpoint. FastAPI uses Pydantic models for request body validation and response serialization.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, validator

app = FastAPI()

class User(BaseModel):
    name: str
    age: int

    @validator('age')
    def age_must_be_positive(cls, value):
        if value <= 0:
            raise ValueError('Age must be positive')
        return value

@app.post("/users/", response_model=User)
async def create_user(user: User):
    """
    Creates a new user.
    """
    return user
```

In this endpoint, the `create_user` function accepts a `User` object as a request body parameter. FastAPI automatically validates the request body against the `User` model. If the validation fails, FastAPI returns an HTTP 422 Unprocessable Entity error with details about the validation errors. The `response_model=User` ensures that the response is serialized into a User object.

**Nested Models**

Pydantic enables defining models within models (nested models), useful for representing complex data structures. Let’s create a model for `Address` and embed it within the `User` model.

```python
from pydantic import BaseModel, validator

class Address(BaseModel):
    street: str
    city: str
    zip_code: str

class User(BaseModel):
    name: str
    age: int
    address: Address

    @validator('age')
    def age_must_be_positive(cls, value):
        if value <= 0:
            raise ValueError('Age must be positive')
        return value
```

Now, the `User` model includes an `address` field, which is itself a `Address` model. Validation and serialization will be applied recursively to both models.

**Example with Nested Model**

```python
user_data = {
    "name": "David",
    "age": 25,
    "address": {
        "street": "123 Main St",
        "city": "Anytown",
        "zip_code": "12345"
    }
}

user = User(**user_data)
print(user)
```

This code demonstrates how to create an instance of the `User` model with a nested `Address` model. Pydantic automatically handles the validation and serialization of both models.

**Inheritance and Customization**

Pydantic models can inherit from each other, allowing you to reuse validation logic and define specialized models.

```python
from pydantic import BaseModel, validator

class Person(BaseModel):
    first_name: str
    last_name: str

class User(Person):
    age: int

    @validator('age')
    def age_must_be_positive(cls, value):
        if value <= 0:
            raise ValueError('Age must be positive')
        return value
```

The `User` model inherits from the `Person` model, automatically inheriting the `first_name` and `last_name` fields. This promotes code reuse and reduces redundancy.

**Using `Config` for Customization**

The `Config` class within a Pydantic model provides a way to customize various aspects of the model’s behavior, such as field aliases and data serialization options.

```python
from pydantic import BaseModel, Config

class Product(BaseModel):
    product_id: int
    name: str

    model_config = Config(
        json_aliases = {
            "product_id": "id"
        }
    )
```

The `json_aliases` setting in `model_config` allows you to map the `product_id` field to `id` when serializing the model to JSON. This is useful when dealing with APIs that use different field names.

**Lists and Tuples**

Pydantic gracefully handles lists and tuples within models, enabling you to define models that work with collections of data.

```python
from pydantic import BaseModel, validator, Field

class Item(BaseModel):
    name: str
    quantity: int = Field(gt=0) # ensures quantity is greater than 0
    prices: list[float] = [] # allows list of floats
```

This `Item` model includes a `prices` field, which is a list of floats. Pydantic will validate that the `quantity` is a positive integer and that `prices` is a list containing only floats.

Experiment with Pydantic’s features to build robust data models that fit your FastAPI application’s specific needs.
