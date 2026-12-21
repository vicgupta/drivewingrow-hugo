---
title: "How to implement rate limiting in a Python API with Flask-Limiter"
date: 2026-01-24T20:32:46-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-implement-rate-limiting-in-a-Python-API-with-Flask-Limiter-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-implement-rate-limiting-in-a-Python-API-with-Flask-Limiter-1024x512.jpg"
slug: "how-to-implement-rate-limiting-in-a-python-api-with-flask-limiter"
---
Table of Contents

[Toggle](#)

* [How to implement rate limiting in a Python API with Flask-Limiter](#How_to_implement_rate_limiting_in_a_Python_API_with_Flask-Limiter)
  + [Installation](#Installation)
  + [Basic Implementation](#Basic_Implementation)
  + [Configuration Options](#Configuration_Options)
  + [Fine-Grained Control with Keyed Rate Limiting](#Fine-Grained_Control_with_Keyed_Rate_Limiting)
  + [Customizing Storage](#Customizing_Storage)
  + [Advanced Usage: Time Windows and Burst Limits](#Advanced_Usage_Time_Windows_and_Burst_Limits)
  + [Using Headers](#Using_Headers)

## How to implement rate limiting in a Python API with Flask-Limiter

Ever wondered how to prevent your API from being overwhelmed by excessive requests? Rate limiting is a crucial technique for protecting your API’s stability and ensuring fair usage among your users. It’s a mechanism that restricts the number of requests a client can make within a specific time frame, preventing abuse, denial-of-service attacks, and maintaining consistent performance. This post will guide you through implementing rate limiting in a Python API using Flask and the Flask-Limiter extension.

### Installation

First, you need to install Flask and Flask-Limiter. You can do this using pip:

```bash
pip install flask flask-limiter
```

### Basic Implementation

Let’s start with a simple Flask application and integrate Flask-Limiter.

```python
from flask import Flask, jsonify
from flask_limiter import Limiter
from flask_limiter.adapt import RateLimitExceeded

app = Flask(__name__)

# Configure the rate limiter
limiter = Limiter(
    app=app,
    default_limits="60/minute",  # Allow 60 requests per minute
    storage_uri="memory://"  # Use in-memory storage for simplicity (not suitable for production)
)

@app.route('/')
def hello_world():
    return jsonify({'message': 'Hello, world!'})

@app.route('/api/data')
def get_data():
    # Simulate fetching data
    data = {'status': 'success', 'message': 'Data retrieved successfully'}
    return jsonify(data)

@app.errorhandler(RateLimitExceeded)
def rate_limit_exceeded(e):
    return jsonify({'message': 'Rate limit exceeded. Please try again later.'}), 429

if __name__ == '__main__':
    app.run(debug=True)
```

In this code, we initialize `Limiter` with a default limit of 60 requests per minute and use in-memory storage. The `/` and `/api/data` routes are defined, and a custom error handler is created for `RateLimitExceeded` exceptions, returning a 429 status code and a user-friendly message.

### Configuration Options

The `Limiter` constructor accepts several parameters to customize your rate limiting:

* `app`: The Flask application instance.
* `default_limits`: A string specifying the default rate limit. The format is `requests/period` (e.g., "60/minute", "100/hour", "3000/day").
* `storage_uri`: The URI for the rate limit storage. Options include:
  + `"memory://"`: In-memory storage (suitable for development).
  + `"redis://your_redis_host:your_redis_port"`: Redis storage (recommended for production).
  + `"file://your_file_path"`: File-based storage.
* `on_breach`: A function to handle rate limit breaches. The default is a Flask error handler.

### Fine-Grained Control with Keyed Rate Limiting

Sometimes, you need to apply different rate limits to different users or API keys. Flask-Limiter allows you to do this using *keyed rate limiting*.

```python
from flask import Flask, jsonify, request
from flask_limiter import Limiter
from flask_limiter.adapt import RateLimitExceeded

app = Flask(__name__)
limiter = Limiter(app=app, default_limits="60/minute", storage_uri="memory://")

@app.route('/api/data')
@limiter.limit("10/minute", keys=lambda: request.remote_addr)
def get_data():
    # Simulate fetching data
    data = {'status': 'success', 'message': 'Data retrieved successfully'}
    return jsonify(data)

@app.errorhandler(RateLimitExceeded)
def rate_limit_exceeded(e):
    return jsonify({'message': 'Rate limit exceeded. Please try again later.'}), 429

if __name__ == '__main__':
    app.run(debug=True)
```

Here, the `keys` parameter is used in the `@limiter.limit` decorator. The lambda function `lambda: request.remote_addr` extracts the client’s IP address as the key. This means each IP address will have its own rate limit of 10 requests per minute. You can use other keys such as API keys passed in headers or query parameters.

### Customizing Storage

For production environments, using in-memory storage is not recommended as it’s not persistent. Redis is a popular choice for rate limit storage due to its speed and durability.

First, you’ll need to have Redis installed and running. Then, modify the `storage_uri` in your `Limiter` initialization:

```python
limiter = Limiter(
    app=app,
    default_limits="60/minute",
    storage_uri="redis://localhost:6379/0"  # Connect to Redis
)
```

### Advanced Usage: Time Windows and Burst Limits

Flask-Limiter also supports more advanced configurations, such as defining time windows and burst limits. The `time_window` parameter specifies the duration over which the rate limit is enforced. The `burst` parameter allows clients to make a certain number of requests above the rate limit in a short period.

```python
from flask import Flask, jsonify, request
from flask_limiter import Limiter
from flask_limiter.adapt import RateLimitExceeded

app = Flask(__name__)
limiter = Limiter(app=app, default_limits="60/minute", storage_uri="memory://")

@app.route('/api/data')
@limiter.limit("60/minute", time_window=60, burst=5)
def get_data():
    # Simulate fetching data
    data = {'status': 'success', 'message': 'Data retrieved successfully'}
    return jsonify(data)

@app.errorhandler(RateLimitExceeded)
def rate_limit_exceeded(e):
    return jsonify({'message': 'Rate limit exceeded. Please try again later.'}), 429

if __name__ == '__main__':
    app.run(debug=True)
```

In this example, the rate limit is 60 requests per minute, enforced over a 60-second time window, and allows a burst of 5 requests above the rate limit.

### Using Headers

You can also include rate limiting information in the response headers, providing clients with insights into their usage.

```python
from flask import Flask, jsonify, request
from flask_limiter import Limiter
from flask_limiter.adapt import RateLimitExceeded

app = Flask(__name__)
limiter = Limiter(app=app, default_limits="60/minute", storage_uri="memory://")

@app.route('/api/data')
@limiter.limit("60/minute")
def get_data():
    data = {'status': 'success', 'message': 'Data retrieved successfully'}
    return jsonify(data), 200, {'X-RateLimit-Limit': '60', 'X-RateLimit-Remaining': limiter.get_remaining(), 'X-RateLimit-Reset': limiter.get_reset()}
```

This code adds headers like `X-RateLimit-Limit` (maximum requests allowed), `X-RateLimit-Remaining` (requests remaining), and `X-RateLimit-Reset` (time until rate limit resets) to the response.

By implementing these strategies, you can effectively protect your Flask API from abuse and ensure fair usage for all users.

Consider deploying a robust rate limiting solution for your production environment to maintain API reliability.
