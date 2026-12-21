---
title: "How to Implement Basic Authentication in FastAPI"
date: 2026-01-17T21:47:35-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Implement-Basic-Authentication-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Implement-Basic-Authentication-in-FastAPI-1024x512.jpg"
slug: "how-to-implement-basic-authentication-in-fastapi"
---
FastAPI offers a flexible and straightforward approach to implementing authentication, and understanding the basics is crucial for securing your APIs.

Basic authentication, a simple yet fundamental security scheme, relies on transmitting usernames and passwords directly in each request, encoded using Base64. While not suitable for highly sensitive applications due to its inherent lack of encryption during transmission, it can be useful for internal APIs, development environments, or as a foundational layer for more robust authentication schemes.

To get started, ensure you have FastAPI and Uvicorn installed. If not, you can install them using pip:

```bash
pip install fastapi uvicorn passlib
```

`passlib` is used for securely hashing passwords.

Let’s build a simple FastAPI application demonstrating basic authentication.

```python
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import HTMLResponse
from base64 import b64encode
from passlib.hash import sha256_hash
from typing import Optional

app = FastAPI()

# In a real application, store this in a secure database or configuration file.
# DO NOT hardcode credentials in production.
valid_users = {
    "user1": sha256_hash("password1"),
    "user2": sha256_hash("password2")
}

def authenticate_user(username: str, password: str):
    """Authenticates a user against a predefined list of valid users."""
    if username in valid_users:
        hashed_password = valid_users[username]
        if sha256_hash(password) == hashed_password:
            return True
    return False

def create_basic_auth_header(username: str, password: str) -> str:
    """Creates a Base64 encoded Basic Authentication header."""
    auth_string = f"{username}:{password}"
    encoded_auth_string = b64encode(auth_string.encode()).decode()
    return f"Basic {encoded_auth_string}"

# A simple route requiring basic authentication.
@app.get("/protected", response_class=HTMLResponse)
async def protected_route(request: Request):
    """
    This route requires basic authentication.  It checks the Authorization header
    and returns a message if authentication is successful.
    """
    auth_header = request.headers.get("Authorization")

    if not auth_header:
        raise HTTPException(status_code=401, detail="Authentication required")

    if not auth_header.startswith("Basic "):
        raise HTTPException(status_code=400, detail="Invalid Authentication Header")

    try:
        auth_type, auth_string = auth_header.split(" ", 1)
        username, password = auth_string.split(":")
    except ValueError:
        raise HTTPException(status_code=400, detail="Invalid Authentication Header")

    if authenticate_user(username, password):
        return HTMLResponse("<html><body><h1>You are authenticated!</h1></body></html>")
    else:
        raise HTTPException(status_code=401, detail="Invalid credentials")

@app.get("/")
async def root():
    """
    This is the root endpoint.  It provides instructions on how to authenticate.
    """
    html = """
    <html>
        <body>
            <h1>Welcome to the Protected Area!</h1>
            <p>To access the protected area, you need to authenticate using Basic Authentication.</p>
            <p>Here's how you can authenticate:</p>
            <ol>
                <li>Encode the string "username:password" using Base64. Replace "username" and "password" with your actual credentials.</li>
                <li>Add the resulting Base64 encoded string as the value of the "Authorization" header in your HTTP request.</li>
                <li>The header should look like this: "Authorization: Basic {base64_encoded_string}"</li>
            </ol>
            <p>For example, if your username is "user1" and your password is "password1", the Authorization header would be:</p>
            <p><code>Authorization: Basic dXB1cDE6cGFzc3dvcmQx</code></p>
        </body>
    </html>
    """
    return HTMLResponse(html)
```

**Explanation:**

1. **`valid_users` Dictionary:** This dictionary stores valid usernames and their securely hashed passwords. **Important:** In a real-world application, you would store this information in a secure database.
2. **`authenticate_user(username, password)` Function:** This function checks if the provided username and password combination is valid by comparing the hashed password with what’s stored in the `valid_users` dictionary.
3. **`create_basic_auth_header(username, password)` Function:** This function constructs the `Authorization` header required for Basic Authentication. It combines the username and password, encodes them using Base64, and prefixes the result with "Basic ".
4. **`/protected` Route:** This route is protected by basic authentication.
   * It retrieves the `Authorization` header from the request.
   * If the header is missing or doesn’t start with "Basic ", it raises a 401 Unauthorized error.
   * It then decodes the Base64 encoded string from the header to extract the username and password.
   * The `authenticate_user` function is called to verify the credentials.
   * If authentication is successful, a success message is returned. Otherwise, a 401 Unauthorized error is raised.
5. **`/` Route:** This route provides instructions to the user on how to perform basic authentication.

**To run this application:**

1. Save the code as a [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) file (e.g., `main.py`).
2. Run the following command in your terminal: `uvicorn main:app --reload`
3. Open your web browser and navigate to `http://127.0.0.1:8000/`. This will display the instructions.
4. To access the `/protected` route, use a tool like `curl` or Postman, including the appropriate `Authorization` header (e.g., `Authorization: Basic dXB1cDE6cGFzc3dvcmQx`). You can also use the browser’s developer tools to manually add the header to the request.

Remember to replace `"user1"` and `"password1"` with the actual username and password from the `valid_users` dictionary (after Base64 encoding).

Explore the possibilities of securing your FastAPI applications further.
