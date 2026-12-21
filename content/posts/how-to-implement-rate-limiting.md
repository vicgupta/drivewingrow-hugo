---
title: "How to Implement Rate Limiting"
date: 2026-01-10T10:12:17-05:00
author: "Kay"
categories:
  - saas-boilerplate-with-python-flask
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Implement-Rate-Limiting-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Implement-Rate-Limiting-1024x512.jpg"
slug: "how-to-implement-rate-limiting"
---
Rate limiting is a critical technique for ensuring the stability and security of any system exposed via an API or interface. It’s a mechanism that controls the rate at which users or applications can access resources, preventing abuse and maintaining service quality. Rate limiting restricts the number of requests a client can make within a given timeframe, safeguarding against denial-of-service (DoS) attacks, resource exhaustion, and unintended overload.

The core concept is simple: define a rate (e.g., 100 requests per minute) and enforce it. When a client exceeds this rate, their requests are typically rejected with an HTTP status code like 429 (Too Many Requests), often accompanied by headers indicating when the client can next attempt a request. Different strategies exist for implementing rate limiting, each with trade-offs in terms of complexity and accuracy.

Let’s explore a basic implementation using [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) and the `Flask` framework, incorporating a simple in-memory store for demonstration. This example will simulate rate limiting based on IP address. For production environments, consider more robust storage like Redis or a database.

**Installation:**

First, install Flask:

```bash
pip install Flask
```

**Code Example (Python/Flask):**

```python
from flask import Flask, request, jsonify
import time

app = Flask(__name__)

# In-memory rate limiting store (IP address -> request count -> timestamp)
RATE_LIMIT = {}
RATE_LIMIT_WINDOW = 60  # seconds
MAX_REQUESTS = 10

def rate_limit(ip_address):
    """
    Checks if an IP address has exceeded the rate limit.
    Returns True if rate limited, False otherwise.
    """
    now = time.time()

    if ip_address not in RATE_LIMIT:
        RATE_LIMIT[ip_address] = []

    # Clean up old requests
    RATE_LIMIT[ip_address] = [ts for ts in RATE_LIMIT[ip_address] if now - ts < RATE_LIMIT_WINDOW]

    if len(RATE_LIMIT[ip_address]) >= MAX_REQUESTS:
        # Rate limited
        return True

    # Add the current request timestamp
    RATE_LIMIT[ip_address].append(now)
    return False

@app.before_request
def check_rate_limit():
    """
    Middleware to check rate limit before each request.
    """
    ip_address = request.remote_addr
    if rate_limit(ip_address):
        return jsonify({"message": "Rate limit exceeded. Try again later."}), 429

@app.route('/resource')
def resource():
    """
    Simulates a resource endpoint.
    """
    return jsonify({"data": "This is a protected resource."})

if __name__ == '__main__':
    app.run(debug=True)
```

**Explanation:**

1. **`RATE_LIMIT` Dictionary:** This in-memory dictionary stores the timestamp of each request made by a specific IP address. It’s a simple key-value store where the key is the IP address and the value is a list of timestamps.
2. **`RATE_LIMIT_WINDOW`:** Defines the time window (in seconds) within which requests are counted. In this example, it’s set to 60 seconds.
3. **`MAX_REQUESTS`:** Defines the maximum number of requests allowed within the `RATE_LIMIT_WINDOW`. Here, it’s set to 10.
4. **`rate_limit(ip_address)` Function:** This function is the core of the rate limiting logic. It checks if the given IP address has exceeded the allowed request rate. It first cleans up expired timestamps (older than `RATE_LIMIT_WINDOW`). If the number of requests within the window exceeds `MAX_REQUESTS`, it returns `True` (rate limited). Otherwise, it adds the current timestamp to the request list and returns `False`.
5. **`check_rate_limit()` Function:** This function acts as a middleware. It’s executed before every request. It retrieves the IP address from the request object, calls the `rate_limit()` function to check if it’s rate limited, and returns a 429 error with a JSON message if it is.
6. **`/resource` Route:** This simulates a protected resource endpoint. Access to this endpoint will be rate-limited.

**Running the Example:**

1. Save the code as a Python file (e.g., `app.py`).
2. Run the file: `python app.py`
3. Send multiple requests to `/resource` from a single IP address within a short time frame (e.g., using `curl` or a browser). After sending more than 10 requests within 60 seconds, you will receive a 429 error.

**Why is this Effective?**

Rate limiting protects your API from abuse by preventing excessive requests. It ensures fair usage by all clients, maintaining consistent performance and availability. By defining limits, you can mitigate potential harm from malicious actors or unintentional overuse.

Explore more sophisticated rate limiting strategies to enhance your application’s resilience and scalability.
