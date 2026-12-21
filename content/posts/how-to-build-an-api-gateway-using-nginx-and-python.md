---
title: "How to build an API gateway using Nginx and Python"
date: 2026-01-24T20:32:44-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-build-an-API-gateway-using-Nginx-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-build-an-API-gateway-using-Nginx-and-Python-1024x512.jpg"
slug: "how-to-build-an-api-gateway-using-nginx-and-python"
---
An API gateway can be the unsung hero of a microservices architecture, elegantly managing traffic and complexity—but how do you build one? An API gateway acts as a single entry point for all client requests, routing them to the appropriate backend services while handling tasks like authentication, rate limiting, and request transformation. This centralized approach simplifies the client experience and enhances the security and manageability of your overall system.

Table of Contents

[Toggle](#)

* [Prerequisites](#Prerequisites)
* [Installation Steps](#Installation_Steps)
* [Core Components](#Core_Components)
* [Nginx Configuration](#Nginx_Configuration)
* [Python Flask Application](#Python_Flask_Application)
* [Running the Application](#Running_the_Application)
* [Testing](#Testing)
* [Authentication and Rate Limiting](#Authentication_and_Rate_Limiting)
* [Conclusion](#Conclusion)

### Prerequisites

Before diving into the implementation, ensure you have the following installed:

* **Python 3.6 or higher:** Essential for the Python script that handles request processing.
* **Nginx:** The web server that will act as the API gateway.
* **pip:** Python’s package installer.

### Installation Steps

1. **Install Nginx:**  
   The installation method varies based on your operating system. For Debian/Ubuntu:

   ```bash
   sudo apt update
   sudo apt install nginx
   ```

   For CentOS/RHEL:

   ```bash
   sudo yum update
   sudo yum install nginx
   ```
2. **Install Python Dependencies:**  
   Create a `requirements.txt` file with the following content:

   ```
   flask
   requests
   ```

   Then, install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### Core Components

Our API gateway will consist of two primary components:

1. **Nginx Configuration:** Nginx will be configured to proxy requests to our Python Flask application.
2. **Python Flask Application:** This application will receive requests from Nginx, process them (e.g., route to different backend services), and return responses.

### Nginx Configuration

Create a new Nginx configuration file (e.g., `api_gateway.conf`) in `/etc/nginx/conf.d/`:

```nginx
upstream backend_service {
    server backend1:8000; # Replace with your backend service address
    server backend2:8001; # Add more servers as needed
}

server {
    listen 80;
    server_name api.example.com; # Replace with your domain

    location / {
        proxy_pass http://backend_service;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_headers;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Explanation:**

* `upstream backend_service`: Defines a group of backend servers. Nginx can load balance requests across these servers.
* `server`: Defines a virtual server block.
* `listen`: Specifies the port Nginx will listen on.
* `server_name`: Specifies the domain name for the server block.
* `location /`: Matches all requests to the root path.
* `proxy_pass`: Forwards the request to the `backend_service` upstream.
* `proxy_set_header`: Sets HTTP headers to pass client information to the backend services.

Enable the configuration:

```bash
sudo nginx -t  # Test the configuration
sudo systemctl restart nginx
```

### Python Flask Application

Create a Python Flask application (e.g., `api_gateway.py`):

```python
from flask import Flask, request, jsonify
import requests

app = Flask(__name__)

BACKEND_SERVICES = {
    "/service1": "http://localhost:8000", # Replace with your service URLs
    "/service2": "http://localhost:8001"
}

@app.route('/api', methods=['GET', 'POST'])
def api_endpoint():
    path = request.path
    backend_url = BACKEND_SERVICES.get(path)

    if not backend_url:
        return jsonify({"error": "Service not found"}), 404

    try:
        if request.method == 'GET':
            response = requests.get(backend_url, params=request.args)
        elif request.method == 'POST':
            response = requests.post(backend_url, json=request.get_json())
        else:
            return jsonify({"error": "Method not allowed"}), 405

        return response.text, response.status_code

    except requests.exceptions.RequestException as e:
        return jsonify({"error": str(e)}), 500

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

**Explanation:**

* `BACKEND_SERVICES`: A dictionary mapping API paths to backend service URLs. This is the routing table for your gateway.
* `api_endpoint`: The main endpoint that receives requests from Nginx.
* `request.path`: Retrieves the requested path from the client.
* `BACKEND_SERVICES.get(path)`: Looks up the corresponding backend URL based on the path.
* `requests.get` and `requests.post`: Makes requests to the backend services, passing along the original request parameters and body.
* Error handling for cases where a backend service is not found or encounters an exception.

### Running the Application

Run the Flask application:

```bash
python api_gateway.py
```

### Testing

Send a request to your API gateway:

```bash
curl -X GET http://api.example.com/api/service1?param1=value1
```

This request will be routed to your backend service (`http://localhost:8000`) by the Flask application, which in turn is proxied by Nginx.

### Authentication and Rate Limiting

For enhanced security and performance, you can implement authentication and rate limiting in the Flask application or within Nginx itself. For example, in Flask, you could add middleware to verify JWT tokens or implement a simple rate-limiting mechanism based on IP address. Within Nginx, modules like `ngx_http_limit_req_module` offer robust rate-limiting capabilities.

### Conclusion

Building an API gateway with Nginx and Python provides a flexible and powerful way to manage your microservices architecture. This setup allows for centralized control, improved security, and simplified client interactions.

Experiment with different configurations and routing rules to tailor your API gateway to your specific needs.
