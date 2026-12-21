---
title: "How to Deploy a Flask Application Simple Example"
date: 2026-01-04T12:00:52-05:00
author: "Vic Gupta"
categories:
  - beginners-guide-to-python-flask-sqlalchemy
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Deploy-a-Flask-Application-Simple-Example-1-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Deploy-a-Flask-Application-Simple-Example-1-1024x512.jpg"
slug: "how-to-deploy-a-flask-application-simple-example"
---
Table of Contents

[Toggle](#)

* [How to Deploy a Flask Application: A Simple Example](#How_to_Deploy_a_Flask_Application_A_Simple_Example)
  + [Installation](#Installation)
  + [Code Implementation](#Code_Implementation)
  + [Running the Application](#Running_the_Application)
  + [Deployment Considerations](#Deployment_Considerations)
  + [Why This is Effective](#Why_This_is_Effective)

## How to Deploy a Flask Application: A Simple Example

Ever wondered how to transform a simple [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) script into a live, accessible web application? [Flask](https://www.drivewingrow.com/how-to-use-string-formatting-with-f-strings/), a lightweight and flexible Python web framework, provides a straightforward path to achieving this, and this post will guide you through a simple deployment example.

Flask simplifies web development by providing tools and features for building web applications with Python. It’s a microframework, meaning it focuses on the core functionality and allows developers to choose and integrate additional components as needed, offering both simplicity and extensibility.

### Installation

Before we begin, ensure you have Python installed (version 3.7 or higher is recommended). You can check your Python version by opening a terminal and typing `python --version`. To install Flask, use pip, the Python package installer:

```bash
pip install flask
```

### Code Implementation

Let’s create a very basic Flask application. Save the following code as `app.py`:

```python
from flask import Flask, render_template, request, jsonify

app = Flask(__name__)

@app.route('/')
def index():
    """
    Handles the root route ('/') and renders an index.html template.
    """
    return render_template('index.html')

@app.route('/about')
def about():
    """
    Handles the '/about' route and returns a simple heading.
    """
    return "<h1>About Us</h1><p>This is a simple Flask application.</p>"

@app.route('/user/<username>')
def show_user_profile(username):
    """
    Handles routes like '/user/John' and returns a greeting with the username.
    """
    return f"Hello, {username}!"

@app.route('/api/data', methods=['GET', 'POST'])
def api_data():
    """
    Handles API requests to '/api/data'.  Accepts GET and POST requests.
    """
    if request.method == 'POST':
        data = request.get_json()
        # Process the data (e.g., save to a database)
        print(f"Received data: {data}")
        return jsonify({'message': 'Data received successfully'}), 201
    else:
        # Handle GET requests
        return jsonify({'data': [1, 2, 3, 4, 5]}), 200

@app.errorhandler(404)
def page_not_found(error):
    """
    Handles 404 errors (Page Not Found) and renders a custom error page.
    """
    return render_template('404.html'), 404

if __name__ == '__main__':
    app.run(debug=True) # Development server.  Set debug=False for production.
```

To make the index route functional, we need a basic `index.html` file in a folder named `templates`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Flask App</title>
</head>
<body>
    <h1>Welcome to My Flask App!</h1>
    <p>This is the homepage.</p>
</body>
</html>
```

And a `404.html` file for the error handler:

```html
<!DOCTYPE html>
<html>
<head>
    <title>404 Not Found</title>
</head>
<body>
    <h1>404 Not Found</h1>
    <p>The requested page could not be found.</p>
</body>
</html>
```

### Running the Application

Navigate to the directory containing `app.py` in your terminal and run the following command:

```bash
python app.py
```

This will start the Flask development server. You should see output indicating that the server is running, typically on `http://127.0.0.1:5000/`. Open this URL in your web browser to view the application. You can also access the `/about` and `/user/your_username` routes to see their respective outputs. The `/api/data` route can be tested using tools like `curl` or Postman. For example, to send a POST request with data:

```bash
curl -X POST -H "Content-Type: application/json" -d '{"name": "John", "age": 30}' http://127.0.0.1:5000/api/data
```

### Deployment Considerations

While `app.run(debug=True)` is suitable for development, it’s *not* appropriate for production. For production deployment, you would use a WSGI server like Gunicorn or uWSGI, along with a web server like Nginx or Apache. Here’s a simplified example using Gunicorn:

1. **Install Gunicorn:** `pip install gunicorn`
2. **Run Gunicorn:** `gunicorn app:app` (This assumes your Flask app instance is named ‘app’ and is in the ‘app.py’ file). Note that a proper production setup will include configuration files for Gunicorn and the webserver.

### Why This is Effective

This approach utilizes Flask’s routing system to easily map URLs to Python functions. The use of templates allows for dynamic content generation and separation of concerns. Finally, the error handling ensures a user-friendly experience even when errors occur.

To further explore and enhance your Flask applications, consider deploying it to a cloud platform such as Heroku or AWS.
