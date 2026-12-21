---
title: "How to validate data models using Pydantic and Python"
date: 2026-01-24T20:32:50-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-validate-data-models-using-Pydantic-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-validate-data-models-using-Pydantic-and-Python-1024x512.jpg"
slug: "how-to-validate-data-models-using-pydantic-and-python"
---
Data validation is a crucial aspect of any application that interacts with external data sources, ensuring data integrity and preventing unexpected errors. Pydantic, a Python library, provides a powerful and elegant way to define and validate data models, simplifying the process and enhancing code reliability.

Data models define the structure and constraints of your data, and validation ensures that incoming data conforms to these specifications. Pydantic uses Python type hints to define these models, automatically generating validation logic and providing informative error messages when data doesn’t meet the criteria.

**Installation**

To get started with Pydantic, you’ll need to install it using pip:

```bash
pip install pydantic
```

**Defining Data Models**

Let’s begin by defining a simple data model using Pydantic. Consider a scenario where we need to represent a user with a name, age, and email address.

```python
from pydantic import BaseModel, validator
from typing import ClassVar

class User(BaseModel):
    id: int
    name: str
    age: int
    email: str | None = None  # Email is optional

    class Config:
        schema_extra = {
            "example": {
                "id": 123,
                "name": "John Doe",
                "age": 30,
                "email": "john.doe@example.com"
            }
        }

    @validator('age')
    def age_must_be_positive(cls, value):
        if value <= 0:
            raise ValueError('Age must be positive')
        return value
```

In this code:

* We inherit from `BaseModel`, which provides the core functionality for data validation.
* We define fields like `name`, `age`, and `email` with their respective Python types. The `| None` annotation indicates that the email field is optional.
* The `Config` class allows us to customize the behavior of Pydantic, including providing an example schema for documentation purposes.
* The `@validator` decorator allows us to define custom validation logic for specific fields, such as ensuring that the age is a positive value.

**Validating Data**

Now, let’s see how to validate data against our `User` model.

```python
# Valid data
valid_data = {"id": 1, "name": "Alice", "age": 25, "email": "alice@example.com"}
try:
    user = User(**valid_data)
    print(f"Valid User: {user}")
except Exception as e:
    print(f"Validation Error: {e}")

# Invalid data (age is negative)
invalid_data = {"id": 2, "name": "Bob", "age": -5, "email": "bob@example.com"}
try:
    user = User(**invalid_data)
    print(f"Valid User: {user}")
except Exception as e:
    print(f"Validation Error: {e}")

# Invalid data (missing required field - id)
invalid_data_missing_id = {"name": "Charlie", "age": 40, "email": "charlie@example.com"}
try:
    user = User(**invalid_data_missing_id)
    print(f"Valid User: {user}")
except Exception as e:
    print(f"Validation Error: {e}")

# Validating with a dictionary
user_dict = {"id": 3, "name": "David", "age": 35}
validated_user = User.model_validate(user_dict)
print(f"Validated User from Dictionary: {validated_user}")

# Validating with a JSON string
import json
json_string = json.dumps({"id": 4, "name": "Eve", "age": 28, "email": "eve@example.com"})
validated_user_json = User.model_validate(json.loads(json_string))
print(f"Validated User from JSON: {validated_user_json}")
```

This code demonstrates several scenarios:

* **Valid Data:** When providing valid data that conforms to the model’s structure and constraints, Pydantic creates a `User` object.
* **Invalid Data:** If the data is invalid (e.g., negative age), Pydantic raises a `ValidationError` with detailed information about the error.
* **Missing Required Field:** Demonstrates what happens when a required field is missing from the input data.
* **`model_validate()`:** This class method offers an alternative way to validate data, returning a validated `User` instance directly.
* **JSON Validation:** Shows how to validate data provided as a JSON string by parsing it into a Python dictionary first.

**Custom Validation with Validators**

Pydantic’s `@validator` decorator lets you define custom validation logic. The previous example already demonstrated how to validate the age. Let’s create a more complex example that validates the email format.

```python
from pydantic import BaseModel, validator
import re

class User(BaseModel):
    id: int
    name: str
    age: int
    email: str | None = None

    @validator('email')
    def email_must_be_valid(cls, value):
        if value:
            email_regex = r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
            if not re.match(email_regex, value):
                raise ValueError("Invalid email format")
        return value
```

Here:

* We import the `re` module for regular expression matching.
* The `@validator('email')` decorator defines a custom validator specifically for the `email` field.
* Inside the validator, we check if the email value is not None and if it matches a basic email format using a regular expression. If the email is invalid, a `ValueError` is raised.

**Using `root_validator` for Cross-Field Validation**

Sometimes, validation requires checking relationships between multiple fields. Pydantic provides the `@root_validator` decorator for this purpose.

```python
from pydantic import BaseModel, root_validator

class User(BaseModel):
    id: int
    age: int
    name: str

    @root_validator(pre=True)
    def check_id_and_age(cls, values):
        if 'id' in values and 'age' in values:
            if values['id'] > values['age']:
                raise ValueError("User ID must be less than or equal to age")
        return values
```

In this example:

* The `@root_validator(pre=True)` decorator indicates that this validator should run before any field-level validators.
* The validator checks if both ‘id’ and ‘age’ are present in the input data and raises a `ValueError` if the ID is greater than the age. This ensures a specific relationship between these two fields.

**Conclusion**

Pydantic offers a robust and convenient solution for data validation in Python, improving code quality and data integrity. Its type hinting-based approach and clear error messages make it easy to define and enforce data constraints, leading to more reliable applications.

Explore Pydantic’s documentation to unlock its full potential for data modeling and validation.
