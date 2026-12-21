---
title: "How to Run Your First Flask App"
date: 2026-01-04T10:25:24-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-flask-sqlalchemy
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Run-Your-First-Flask-App-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Run-Your-First-Flask-App-1024x512.jpg"
slug: "how-to-run-your-first-flask-app"
---
Ever wondered how a simple web application springs to life with just a few lines of code? [Flask](https://www.drivewingrow.com/how-to-use-string-formatting-with-f-strings/), a micro web framework for [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), allows you to do just that, providing the tools you need to build everything from small personal projects to complex web applications.

Flask is a lightweight WSGI (Web Server Gateway Interface) framework that gives developers the flexibility to choose their tools and libraries, unlike larger, more opinionated frameworks. It offers a simple core with extensible features, making it an excellent choice for beginners and experienced developers alike.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Your First Flask Application](#Your_First_Flask_Application)
* [Explanation](#Explanation)
* [Running the Application](#Running_the_Application)
* [Why This Is Effective](#Why_This_Is_Effective)

### Installation

Before you can begin, you’ll need to install Flask. It’s best to create a virtual environment to isolate your project dependencies. Open your terminal and follow these steps:

1. **Create a virtual environment:** `python3 -m venv venv`
2. **Activate the virtual environment:**
   * **On Linux/macOS:**  
     `bash source venv/bin/activate`
   * **On Windows:**  
     `bash venv\Scripts\activate`
3. **Install Flask:**  
   `bash pip install flask`

### Your First Flask Application

Let’s create a basic Flask application. Create a new file named `app.py` (or any name you prefer) and add the following code:

```
from flask import Flask, render_template, request, redirect, url_for

# Initialize the Flask application
app = Flask(__name__)

# Define a route for the root URL ("/")
@app.route("/")
def hello_world():
    """
    This function handles requests to the root URL.
    It returns a simple "Hello, World!" message.
    """
    return "Hello, World!"

# Define a route that accepts a name parameter
@app.route("/hello/<name>")
def hello_name(name):
    """
    This function handles requests to the /hello/<name> URL.
    It returns a personalized greeting with the provided name.
    """
    return f"Hello, {name}!"

# Example of using request arguments.
@app.route("/add")
def add():
  """
  This route demonstrates how to accept parameters via query string.
  """
  num1 = request.args.get('num1', 1) # Default to 1 if not provided
  num2 = request.args.get('num2', 1) # Default to 1 if not provided
  try:
    num1 = int(num1)
    num2 = int(num2)
  except ValueError:
    return "Invalid input. Please provide numbers."

  result = num1 + num2
  return f"The sum is: {result}"

# Example of using a template
@app.route("/template")
def template_example():
    """
    This route uses a Jinja2 template to render HTML.
    """
    name = "Flask User"
    items = ["Item 1", "Item 2", "Item 3"]
    return render_template("index.html", name=name, items=items)

# Example of redirecting
@app.route("/redirect")
def redirect_example():
    """
    This route redirects the user to the root URL.
    """
    return redirect(url_for('hello_world'))

# Run the application
if __name__ == "__main__":
    app.run(debug=True)
```

Create a folder named `templates` in the same directory as `app.py`. Inside the `templates` folder, create a file named `index.html` with the following content:

```
<!DOCTYPE html>
<html>
<head>
    <title>Flask Template Example</title>
</head>
<body>
    <h1>Hello, {{ name }}!</h1>
    <ul>
        {% for item in items %}
            <li>{{ item }}</li>
        {% endfor %}
    </ul>
</body>
</html>
```

### Explanation

* **`from flask import Flask`:** This line imports the `Flask` class from the `flask` module.
* **`app = Flask(__name__)`:** This creates an instance of the Flask class, which represents your web application. The `__name__` argument is a special variable that refers to the name of the current module.
* **`@app.route("/")`:** This is a decorator that associates the function `hello_world` with the root URL (“/”). When a user visits the root URL, Flask will execute the `hello_world` function.
* **`def hello_world():`:** This is a simple function that returns the string “Hello, World!”. This string will be displayed in the user’s browser.
* **`@app.route("/hello/<name>")`:** This defines a route with a variable part, `<name>`. Flask will capture the value provided in the URL and pass it as an argument to the `hello_name` function.
* **`render_template("index.html", name=name, items=items)`:** This function renders the HTML template named “index.html”. It passes the variables `name` and `items` to the template, which can then be used to dynamically generate the HTML content.
* **`redirect(url_for('hello_world'))`:** This function redirects the user to another URL. The `url_for()` function generates the URL for the `hello_world` function.
* **`if __name__ == "__main__":`:** This ensures that the `app.run()` line is only executed when the script is run directly (not when it’s imported as a module).
* **`app.run(debug=True)`:** This starts the Flask development server. The `debug=True` argument enables debugging mode, which provides helpful error messages and automatic code reloading.

### Running the Application

1. **Save the files:** Make sure you’ve saved both `app.py` and `index.html` in their respective locations.
2. **Run the application:** In your terminal, navigate to the directory where `app.py` is located and run the following command: `python app.py`
3. **Access the application:** Open your web browser and go to the following URLs:
   * `http://127.0.0.1:5000/` (or `http://localhost:5000/`) – This will display “Hello, World!”
   * `http://127.0.0.1:5000/hello/YourName` – Replace `YourName` with any name you like.
   * `http://127.0.0.1:5000/add?num1=10&num2=5` – This will display “The sum is: 15”.
   * `http://127.0.0.1:5000/template` – This will render the index.html template.
   * `http://127.0.0.1:5000/redirect` – This will redirect you to the root URL.

### Why This Is Effective

Flask’s minimalistic nature accelerates development and fosters a deep understanding of web application architecture. The framework’s flexibility allows for customized solutions, integrating seamlessly with various tools and libraries. Furthermore, the extensive documentation and supportive community ensure a smooth learning curve and ample resources for overcoming challenges.

Now that you’ve built your first Flask app, explore more advanced features and start building your own web applications.
