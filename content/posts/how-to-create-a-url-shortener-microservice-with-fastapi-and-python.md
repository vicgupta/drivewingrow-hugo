---
title: "How to create a URL shortener microservice with FastAPI and Python"
date: 2026-01-24T20:32:55-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-URL-shortener-microservice-with-FastAPI-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-URL-shortener-microservice-with-FastAPI-and-Python-1024x512.jpg"
slug: "how-to-create-a-url-shortener-microservice-with-fastapi-and-python"
---
Let’s build a URL shortener microservice using FastAPI and Python, a surprisingly powerful combination.

URL shortening services, like bit.ly or TinyURL, take long, unwieldy URLs and transform them into concise, memorable strings, offering benefits such as improved readability, trackability, and ease of sharing. We’ll implement a simplified version of this, covering the core functionality of shortening URLs and redirecting users to their original destinations.

**Prerequisites**

Before we start, ensure you have Python 3.7 or higher installed. We’ll utilize `pip` for package management.

**Installation**

Install the required packages using pip:

```bash
pip install fastapi uvicorn python-dotenv
```

* `fastapi`: The framework for building the API.
* `uvicorn`: An ASGI server to run the FastAPI application.
* `python-dotenv`: To manage environment variables (for storing the base URL, which we’ll use for generating shortened URLs).

**Project Structure**

Create a basic project structure. For this example, we’ll have a single file `main.py`. You can expand this as your microservice grows.

**Code Implementation (main.py)**

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import Optional
import hashlib
import os
from dotenv import load_dotenv

load_dotenv()

app = FastAPI()

BASE_URL = os.getenv("BASE_URL", "http://localhost:8000")  # Default if not set in .env

class Url(BaseModel):
    original_url: str

class ShortUrl(BaseModel):
    short_url: str

def generate_short_code(url: str) -> str:
    """
    Generates a short code (string) from the original URL using SHA-256 hashing.
    The hash is then truncated to a manageable length.
    """
    encoded_url = url.encode('utf-8')
    hash_object = hashlib.sha256(encoded_url)
    hex_dig = hash_object.hexdigest()
    return hex_dig[:8]  # Truncate to 8 characters for brevity

url_map = {}  # In-memory storage for URL mappings.  Replace with a database for production.

@app.post("/shorten", response_model=ShortUrl)
async def shorten_url(url: Url):
    """
    Shortens a given URL and returns the shortened URL.
    """
    short_code = generate_short_code(url.original_url)
    short_url = f"{BASE_URL}/{short_code}"
    url_map[short_code] = url.original_url
    return ShortUrl(short_url=short_url)

@app.get("/{short_code}")
async def redirect_to_original(short_code: str):
    """
    Redirects the user to the original URL based on the short code.
    """
    if short_code in url_map:
        original_url = url_map[short_code]
        return {"url": original_url}
    else:
        raise HTTPException(status_code=404, detail="Short URL not found")
```

**Explanation**

1. **Imports:** We import necessary libraries: `FastAPI` for the framework, `BaseModel` and `Optional` from `pydantic` for data validation and type hinting, `hashlib` for generating unique codes, and `os` and `dotenv` to load environment variables.
2. **Environment Variables:** The `load_dotenv()` function loads environment variables from a `.env` file. This allows us to configure the `BASE_URL` (the base of our shortened URLs) without hardcoding it in the application. If the `BASE_URL` isn’t defined in the `.env` file, it defaults to "http://localhost:8000".
3. **Data Models (Pydantic):** We define two Pydantic models: `Url` for the input (original URL) and `ShortUrl` for the output (shortened URL). Pydantic models provide data validation and serialization.
4. **`generate_short_code(url)` Function:** This function is the heart of the shortening logic. It takes an original URL as input. It encodes the URL into UTF-8, calculates the SHA-256 hash, and truncates the hash to the first 8 characters. SHA-256 is a cryptographic hash function that produces a unique (though not guaranteed to be unique across all possible URLs) string based on the input. Truncating to 8 characters provides a reasonably short and manageable code while minimizing collision possibilities. More sophisticated implementations may use a counter or more complex hashing algorithms and collision resolution.
5. **`url_map` Dictionary:** This is an in-memory dictionary that stores the mapping between short codes and original URLs. **Important:** This is for demonstration purposes only. For a production environment, this *must* be replaced with a persistent database (e.g., PostgreSQL, MySQL, Redis).
6. **`/shorten` Endpoint (POST):**

   * This endpoint accepts POST requests to shorten a URL.
   * It takes a `Url` object as input (containing the `original_url`).
   * It calls `generate_short_code()` to create a short code.
   * It constructs the shortened URL by combining the `BASE_URL` and the short code.
   * It stores the mapping in the `url_map` dictionary.
   * It returns a `ShortUrl` object containing the `short_url`.
7. **`/{short_code}` Endpoint (GET):**

   * This endpoint handles redirection requests.
   * It takes the `short_code` as a path parameter.
   * It checks if the `short_code` exists in the `url_map`.
   * If the code exists, it retrieves the corresponding `original_url` and returns it in a JSON response.
   * If the code doesn’t exist, it raises an `HTTPException` with a 404 status code, indicating that the short URL was not found.

**Running the Application**

1. Create a `.env` file in the same directory as `main.py` (optional, but recommended):

   ```
   BASE_URL=http://your-domain.com
   ```
2. Run the Uvicorn server:

   ```bash
   uvicorn main:app --reload
   ```

   The `--reload` flag enables automatic reloading when you make changes to the code.

**Testing**

1. **Shortening a URL:**  
   Send a POST request to `/shorten` with a JSON payload like this:

   ```json
   {
     "original_url": "https://www.example.com/very/long/path/to/resource"
   }
   ```

   The response will be something like:

   ```json
   {
     "short_url": "http://localhost:8000/some_random_code"
   }
   ```
2. **Redirection:**  
   Open the `short_url` returned in the previous step in your web browser. You should be redirected to the original URL ("https://www.example.com/very/long/path/to/resource").

**Important Considerations for Production**

* **Database:** Replace the in-memory `url_map` with a persistent database (e.g., PostgreSQL, MySQL, Redis) to store URL mappings.
* **Collision Handling:** Implement a robust collision resolution mechanism in case two URLs generate the same short code. This could involve retrying with a different hash, using a counter, or other techniques.
* **URL Validation:** Validate the input URL to ensure it’s a valid URL before shortening it.
* **Rate Limiting:** Implement rate limiting to prevent abuse of the service.
* **Analytics:** Add tracking and analytics to monitor URL usage and click-through rates.
* **Custom Short Codes:** Consider allowing users to specify custom short codes.
* **Security:** Implement appropriate security measures, such as input sanitization and protection against cross-site scripting (XSS) attacks.
* **Base URL Configuration:** Allow configuration of the BASE\_URL via environment variables.

Explore the possibilities of building your own microservices.
