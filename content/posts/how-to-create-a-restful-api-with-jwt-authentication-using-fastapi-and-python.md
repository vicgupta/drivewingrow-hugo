---
title: "How to create a RESTful API with JWT authentication using FastAPI and Python"
date: 2026-01-24T20:32:49-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-RESTful-API-with-JWT-authentication-using-FastAPI-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-RESTful-API-with-JWT-authentication-using-FastAPI-and-Python-1024x512.jpg"
slug: "how-to-create-a-restful-api-with-jwt-authentication-using-fastapi-and-python"
---
Building secure and scalable APIs is a cornerstone of modern web development, and combining FastAPI’s speed with JWT authentication offers a powerful solution.

RESTful APIs provide a standardized way for applications to communicate, and JSON Web Tokens (JWTs) are a widely accepted industry standard for secure authentication. They allow you to verify the identity of users without storing credentials on the server.

**Prerequisites:**

* Python 3.7 or higher
* Basic understanding of RESTful API principles
* Familiarity with Python and asynchronous programming concepts.

**Installation:**

First, install FastAPI and Uvicorn (an ASGI server) along with the PyJWT library.

```bash
pip install fastapi uvicorn pyjwt
```

**Project Structure:**

Let’s create a basic project structure to keep things organized.

```
my_api/
├── main.py
├── models.py
└── utils.py
```

**1. Defining Models (models.py):**

Let’s define a simple User model.

```python
from typing import Optional
from pydantic import BaseModel

class User(BaseModel):
    id: int
    username: str
    email: str
    password: Optional[str] = None  # Password should not be stored directly in the database
```

**2. Utility Functions (utils.py):**

This file will contain utility functions for JWT creation and verification.

```python
import jwt
import datetime

SECRET_KEY = "your-secret-key"  # Replace with a strong, randomly generated key
ALGORITHM = "HS256"

def encode_jwt(user_id: int, username: str) -> str:
    """
    Encodes user data into a JWT.
    """
    payload = {
        "user_id": user_id,
        "username": username,
        "exp": datetime.datetime.utcnow() + datetime.timedelta(days=7)  # Token expiration in 7 days
    }
    encoded_jwt = jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

def decode_jwt(token: str) -> dict:
    """
    Decodes a JWT and returns the payload.
    """
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except jwt.ExpiredSignatureError:
        return None  # Token has expired
    except jwt.InvalidTokenError:
        return None  # Token is invalid
```

**3. FastAPI Application (main.py):**

Now, let’s build the FastAPI application, including endpoints for user registration, login, and protected resources.

```python
from fastapi import FastAPI, HTTPException, Depends
from fastapi.security import OAuth2PasswordRequestForm
from pydantic import BaseModel
from models import User
from utils import encode_jwt, decode_jwt
from typing import Optional

app = FastAPI()

# In-memory user store (replace with a database in a real application)
users = {
    1: User(id=1, username="testuser", email="test@example.com"),
    2: User(id=2, username="anotheruser", email="another@example.com")
}

# Dependency to get user by username
def get_user_by_username(username: str) -> Optional[User]:
    for user_id, user in users.items():
        if user.username == username:
            return user
    return None

# Create a JWT dependency
def create_jwt(username: str) -> str:
    user = get_user_by_username(username)
    if user:
        return encode_jwt(user.id, user.username)
    else:
        raise HTTPException(status_code=401, detail="Invalid credentials")

# Registration endpoint
@app.post("/register/")
async def register(user: User):
    """
    Registers a new user.
    """
    if user.username in [u.username for u in users.values()]:
        raise HTTPException(status_code=400, detail="Username already exists")
    users[len(users) + 1] = user  # Simple in-memory storage
    return {"message": "User registered successfully"}

# Login endpoint
@app.post("/login/")
async def login(form_data: OAuth2PasswordRequestForm):
    """
    Authenticates a user and returns a JWT.
    """
    username = form_data.username
    password = form_data.password

    user = get_user_by_username(username)
    if user and user.password == password:
        return {"token": create_jwt(username)}
    else:
        raise HTTPException(status_code=401, detail="Invalid credentials")

# Protected endpoint (requires JWT authentication)
@app.get("/protected/")
async def protected(token: Optional[str] = None):
    """
    Accesses a protected resource.
    """
    if not token:
        raise HTTPException(status_code=401, detail="No token provided")

    payload = decode_jwt(token)
    if not payload:
        raise HTTPException(status_code=401, detail="Invalid token")

    return {"message": "Access granted to protected resource"}
```

**Explanation:**

1. **Models:** The `User` model defines the structure of user data.
2. **Utility Functions:** `encode_jwt` creates a JWT containing user information and an expiration time. `decode_jwt` verifies a JWT and returns the payload if valid.
3. **FastAPI Application:**
   * The `/register` endpoint registers new users.
   * The `/login` endpoint authenticates users and returns a JWT upon successful login. It uses `OAuth2PasswordRequestForm` to handle username and password.
   * The `/protected` endpoint is protected. It requires a JWT in the request header. The token is decoded and validated. If valid, the endpoint returns a success message.
4. **JWT Dependency:** The `create_jwt` function creates the JWT for a given user.

**Running the Application:**

Save the code into the respective files and run the following command.

```bash
uvicorn main:app --reload
```

This starts the FastAPI application using Uvicorn, with the `--reload` flag enabling automatic code reloading during development.

To test, you can use tools like `curl` or Postman to interact with the API endpoints. For example, to obtain a token, perform a POST request on the `/login/` endpoint with username and password. Afterwards, to access `/protected/`, add the token to the authorization header as `Bearer <token>`.

To further enhance the application, consider implementing a database for user storage and incorporating more robust error handling and security measures.

Explore FastAPI’s documentation and JWT specifications to deepen your understanding and tailor the solution to specific needs.
