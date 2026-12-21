---
title: "How to Validate Request Data using Pydantic in FastAPI"
date: 2026-01-17T21:47:37-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Validate-Request-Data-using-Pydantic-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Validate-Request-Data-using-Pydantic-in-FastAPI-1024x512.jpg"
slug: "how-to-validate-request-data-using-pydantic-in-fastapi"
---
FastAPI applications often require data validation to ensure the integrity and correctness of incoming requests. Pydantic, a [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) library for data validation and settings management, seamlessly integrates with FastAPI to provide a robust and type-safe solution for validating request data.

Pydantic uses Python type annotations to define the structure and types of data, and then automatically validates incoming data against these definitions, raising informative errors when validation fails. This not only enhances data quality but also significantly reduces boilerplate code compared to manual validation methods.

**Installation**

To begin, you’ll need to install Pydantic. You can do so using pip:

```bash
pip install pydantic
```

**Basic Validation with Pydantic Models**

Let’s explore how to define Pydantic models and utilize them for request data validation within a FastAPI application.

```python
from typing import Optional

from pydantic import BaseModel, validator
from fastapi import FastAPI

app = FastAPI()

class Item(BaseModel):
    id: int
    name: str
    description: Optional[str] = None
    price: float
    tax: Optional[float] = None

    @validator("price")
    def price_must_be_positive(cls, value):
        if value <= 0:
            raise ValueError("Price must be positive")
        return value

    # Example of a custom validator using root_validator
    @validator("tax")
    def tax_must_be_non_negative(cls, value):
        if value < 0:
            raise ValueError("Tax must be non-negative")
        return value
```

In this example, we define a Pydantic model named `Item` that represents a data structure with fields like `id`, `name`, `description`, `price`, and `tax`. The `Optional[str]` annotation indicates that `description` and `tax` are optional fields. A custom validator `price_must_be_positive` is defined to ensure that the `price` field is a positive number, and similarly `tax_must_be_non_negative` makes sure the tax is non-negative.

**Validating Request Data in a FastAPI Endpoint**

Now, let’s integrate this Pydantic model into a FastAPI endpoint.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, validator
from typing import Optional

app = FastAPI()

class Item(BaseModel):
    id: int
    name: str
    description: Optional[str] = None
    price: float
    tax: Optional[float] = None

    @validator("price")
    def price_must_be_positive(cls, value):
        if value <= 0:
            raise ValueError("Price must be positive")
        return value

    # Example of a custom validator using root_validator
    @validator("tax")
    def tax_must_be_non_negative(cls, value):
        if value < 0:
            raise ValueError("Tax must be non-negative")
        return value

@app.post("/items/")
async def create_item(item: Item):
    item.id = item.id # Simulate database assignment.  Important to assign ID to the model
    return item
```

In this code, the `create_item` endpoint accepts a request body that is automatically validated against the `Item` Pydantic model. If the request body does not conform to the model’s structure or if the validation rules are violated, FastAPI will automatically return an HTTP 422 Unprocessable Entity error with detailed validation errors. The `item.id = item.id` line simulates a database assignment and is crucial as FastAPI will not automatically assign an ID and it is important to do so to avoid issues with Pydantic’s post-validation.

**Handling Validation Errors**

FastAPI automatically handles validation errors, but you can also customize error handling.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, validator
from typing import Optional

app = FastAPI()

class Item(BaseModel):
    id: int
    name: str
    description: Optional[str] = None
    price: float
    tax: Optional[float] = None

    @validator("price")
    def price_must_be_positive(cls, value):
        if value <= 0:
            raise ValueError("Price must be positive")
        return value

    # Example of a custom validator using root_validator
    @validator("tax")
    def tax_must_be_non_negative(cls, value):
        if value < 0:
            raise ValueError("Tax must be non-negative")
        return value

@app.post("/items/")
async def create_item(item: Item):
    try:
        item.id = item.id
        return item
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))
```

In this updated example, we wrap the core logic within a `try...except` block. Any `ValueError` raised by Pydantic’s validation (such as the custom validator failing) is caught and converted into an `HTTPException` with a 400 Bad Request status code and a detailed error message.

**Using Field Definitions and Aliases**

Pydantic allows you to customize the field definitions within your models, including aliases for different field names.

```python
from typing import Optional

from pydantic import BaseModel, Field
from fastapi import FastAPI

app = FastAPI()

class Item(BaseModel):
    id: int = Field(..., gt=0)
    name: str = Field(...)
    description: Optional[str] = Field(None)
    price: float = Field(..., gt=0)
    tax: Optional[float] = Field(None)
```

Here, the `Field` function provides more control over individual fields. We’ve added constraints, such as `gt=0` to ensure that `id` and `price` are greater than zero, and specified that `name` is a required field. The `...` indicates that the field is required. These constraints will be checked during validation.

**Nested Models**

Pydantic models can be nested within other models for more complex data structures.

```python
from typing import Optional

from pydantic import BaseModel, Field

class Address(BaseModel):
    street: str
    city: str
    zip_code: str

class Item(BaseModel):
    id: int
    name: str
    description: Optional[str] = None
    price: float
    tax: Optional[float] = None
    address: Optional[Address] = None
```

In this example, `Address` is a nested Pydantic model. The `Item` model now has an optional `address` field, which is of type `Address`. This allows you to validate more complex and structured data.

**Root Validators**

Root validators operate on the entire model after all field-level validators have completed.

```python
from typing import Optional

from pydantic import BaseModel, validator

class Item(BaseModel):
    id: int
    name: str
    description: Optional[str] = None
    price: float
    tax: Optional[float] = None

    @validator("price", "tax")
    def price_and_tax_must_be_non_negative(cls, value):
        if isinstance(value, float) and value < 0:
            raise ValueError("Price and tax must be non-negative")
        return value
```

This `price_and_tax_must_be_non_negative` validator is applied to both `price` and `tax` fields, ensuring that neither field is negative.

By leveraging Pydantic models within your FastAPI applications, you can ensure data integrity, simplify validation logic, and create more robust and reliable APIs.

Explore the Pydantic documentation for advanced features such as custom data types, serialization, and deserialization to further refine your data validation strategies.
