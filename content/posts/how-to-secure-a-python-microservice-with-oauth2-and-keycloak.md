---
title: "How to secure a Python microservice with OAuth2 and Keycloak"
date: 2026-01-24T20:32:37-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-secure-a-Python-microservice-with-OAuth2-and-Keycloak-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-secure-a-Python-microservice-with-OAuth2-and-Keycloak-1024x512.jpg"
slug: "how-to-secure-a-python-microservice-with-oauth2-and-keycloak"
---
Table of Contents

[Toggle](#)

* [How to Secure a Python Microservice with OAuth2 and Keycloak](#How_to_Secure_a_Python_Microservice_with_OAuth2_and_Keycloak)
  + [Prerequisites](#Prerequisites)
  + [Installation](#Installation)
  + [Setting up Keycloak](#Setting_up_Keycloak)
  + [Code Implementation](#Code_Implementation)
  + [Explanation](#Explanation)
  + [Running the Application](#Running_the_Application)
  + [Testing](#Testing)

## How to Secure a Python Microservice with OAuth2 and Keycloak

Ever wondered how to build a secure microservice that seamlessly integrates with an identity provider like Keycloak? This post will guide you through the process of securing a Python microservice using OAuth2 and Keycloak, providing detailed code examples and explanations along the way.

OAuth 2.0 is an authorization framework that enables third-party applications to access resources on behalf of a user without needing their credentials. Keycloak is an open-source Identity and Access Management solution simplifying the integration of authentication and authorization into applications. Combining these two technologies allows you to offload authentication concerns from your microservice and centralize identity management.

### Prerequisites

Before we begin, ensure you have the following installed:

* Python 3.7 or higher
* pip package manager
* A running Keycloak instance (You can download and run Keycloak from the official website: <https://www.keycloak.org/>)
* A Keycloak realm configured with a client and user.

### Installation

Install the required Python libraries:

```bash
pip install flask oauthlib requests
```

### Setting up Keycloak

1. **Create a Realm:** If you haven’t already, create a realm in Keycloak (e.g., "myrealm").
2. **Create a Client:** Within the realm, create a client (e.g., "myclient").
   * Select "OpenID Connect" as the client protocol.
   * Configure the redirect URI. This will be the URL your microservice redirects to after authorization (e.g., `http://localhost:5000/callback`).
   * Enable "Confidential" client if you’re using a server-side application.
   * Note the Client ID and Client Secret.
3. **Create a User:** Create a user in the realm to test authentication.

### Code Implementation

Let’s build a simple Python Flask microservice to illustrate the integration.

```python
from flask import Flask, redirect, url_for, session, request
from oauthlib.oauth2 import WebApplicationClient
import requests
import os

app = Flask(__name__)
app.secret_key = os.environ.get('SECRET_KEY', 'your_secret_key')  # Use a strong secret key in production

# Configuration - Replace with your Keycloak details
KEYCLOAK_CLIENT_ID = os.environ.get('KEYCLOAK_CLIENT_ID', 'myclient')
KEYCLOAK_CLIENT_SECRET = os.environ.get('KEYCLOAK_CLIENT_SECRET', 'your_client_secret')
KEYCLOAK_DISCOVERY_URI = os.environ.get('KEYCLOAK_DISCOVERY_URI', 'http://localhost:8080/auth/realms/myrealm/.well-known/openid-configuration')
KEYCLOAK_REDIRECT_URI = os.environ.get('KEYCLOAK_REDIRECT_URI', 'http://localhost:5000/callback')
KEYCLOAK_BASE_URL = os.environ.get('KEYCLOAK_BASE_URL', 'http://localhost:8080/realms/myrealm')

client = WebApplicationClient(KEYCLOAK_CLIENT_ID, client_secret=KEYCLOAK_CLIENT_SECRET)

@app.route('/')
def index():
    if 'access_token' in session:
        return protected_resource()
    else:
        return redirect(url_for('login'))

@app.route('/login')
def login():
    r = requests.Request('GET', KEYCLOAK_DISCOVERY_URI)
    response = client.prepare_token_request(r.url, KEYCLOAK_CLIENT_ID, redirect_uri=KEYCLOAK_REDIRECT_URI)
    return redirect(response.get_authorization_url())

@app.route('/callback')
def callback():
    code = request.args.get('code')
    token = client.fetch_token(
        KEYCLOAK_DISCOVERY_URI,
        code=code,
        redirect_uri=KEYCLOAK_REDIRECT_URI,
        client_secret=KEYCLOAK_CLIENT_SECRET
    )
    session['access_token'] = token['access_token']
    return redirect(url_for('index'))

@app.route('/protected')
def protected_resource():
    access_token = session.get('access_token')
    if not access_token:
        return "Not authenticated", 401

    headers = {'Authorization': f'Bearer {access_token}'}
    try:
        response = requests.get('http://localhost:5000/resource', headers=headers) # Replace with your resource URL
        response.raise_for_status()  # Raise an exception for bad status codes
        return response.text
    except requests.exceptions.RequestException as e:
        return f"Error fetching resource: {e}", 500

@app.route('/resource')
def resource():
  # This is a dummy resource endpoint.  In a real application, this would be a protected endpoint
  return "This is a protected resource!"

if __name__ == '__main__':
    app.run(debug=True)
```

### Explanation

1. **Import Libraries:** Imports necessary libraries for Flask, OAuth 2.0, and making HTTP requests.
2. **Configuration:** Sets Keycloak related environment variables. Replace placeholder values with your actual Keycloak configuration. Using environment variables is best practice for production.
3. **Client Initialization:** Initializes a `WebApplicationClient` instance using the Client ID and Client Secret obtained from Keycloak.
4. **`index()` Route:** Checks if the user is authenticated (has an access token in the session). If authenticated, redirects to the protected resource; otherwise, redirects to the login page.
5. **`login()` Route:** Generates the authorization URL from Keycloak and redirects the user to it.
6. **`callback()` Route:** Handles the redirect from Keycloak after the user authenticates. Fetches the access token using the authorization code. Stores the access token in the session.
7. **`protected_resource()` Route:** Retrieves the access token from the session and uses it to access a protected resource. It makes a GET request to the resource endpoint, including the access token in the `Authorization` header.
8. **`resource()` Route:** A dummy resource endpoint. This endpoint would normally perform operations requiring authorization.

### Running the Application

1. Save the code as `app.py`.
2. Set the environment variables:

   ```bash
   export KEYCLOAK_CLIENT_ID=myclient
   export KEYCLOAK_CLIENT_SECRET=your_client_secret
   export KEYCLOAK_DISCOVERY_URI=http://localhost:8080/auth/realms/myrealm/.well-known/openid-configuration
   export KEYCLOAK_REDIRECT_URI=http://localhost:5000/callback
   export SECRET_KEY=your_secret_key # Replace with a strong secret
   ```
3. Run the Flask application:

   ```bash
   python app.py
   ```

### Testing

1. Open your browser and navigate to `http://localhost:5000/`. You should be redirected to Keycloak for login.
2. Enter the username and password of the user you created in Keycloak.
3. After successful authentication, you will be redirected back to `http://localhost:5000/` and the application will display the response from the protected resource.

This detailed walkthrough provides a foundation for securing your Python microservices with OAuth2 and Keycloak; consider further exploring role-based access control and token management for enhanced security.
