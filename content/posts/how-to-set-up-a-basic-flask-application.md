---
title: "How to Set Up a Basic Flask Application"
date: 2026-01-04T10:24:29-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-flask-sqlalchemy
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Set-Up-a-Basic-Flask-Application-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Set-Up-a-Basic-Flask-Application-1024x512.jpg"
slug: "how-to-set-up-a-basic-flask-application"
---
Ever wondered how a simple web application can be built from just a few lines of code? [Flask](https://www.drivewingrow.com/how-to-use-string-formatting-with-f-strings/), a micro web framework for [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), allows you to do just that, offering flexibility and control over every aspect of your web development project. Flask’s core concept revolves around a minimal foundation that can be extended with various tools and libraries to meet the needs of a project, making it ideal for both beginners and experienced developers alike.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Creating Your First Flask Application](#Creating_Your_First_Flask_Application)
* [Running Your Application](#Running_Your_Application)
* [Why is this effective?](#Why_is_this_effective)
* [Conclusion](#Conclusion)

### Installation

Before we begin, you’ll need to have Python installed on your system. You can download the latest version from [python.org](https://www.python.org/downloads/). To install Flask, open your terminal or command prompt and run the following command:

```
pip install Flask
```

This command uses `pip`, Python’s package installer, to download and install Flask and its dependencies.

### Creating Your First Flask Application

Let’s create a basic Flask application. Create a new file named `app.py` (or any name you prefer) and paste the following code into it:

```
from flask import Flask, render_template

# Create a Flask application instance
app = Flask(__name__)

# Define a route for the root URL ("/")
@app.route("/")
def hello_world():
    """
    This function handles requests to the root URL.
    It returns a simple "Hello, World!" message.
    """
    return "Hello, World!"

# Define a route that uses a template
@app.route("/template")
def hello_template():
    """
    This function handles requests to the /template URL.
    It renders a simple HTML template.
    """
    return render_template("index.html")

# Define a route with a variable part
@app.route("/user/<username>")
def show_user_profile(username):
    """
    This function handles requests to the /user/<username> URL.
    It returns a message including the username.
    """
    return f"Hello, {username}!"

# Define a route with multiple variables
@app.route("/post/<int:post_id>/<comment_id>")
def show_post_and_comment(post_id, comment_id):
    """
    This function handles requests to the /post/<int:post_id>/<comment_id> URL.
    It returns a message including the post and comment IDs.
    """
    return f"Post ID: {post_id}, Comment ID: {comment_id}"

# Run the application
if __name__ == "__main__":
    app.run(debug=True)
```

Let’s break down this code:

1. **`from flask import Flask, render_template`**: This line imports the `Flask` class and the `render_template` function from the `flask` module. The `Flask` class is used to create a Flask application instance, and `render_template` is used to render HTML templates.
2. **`app = Flask(__name__)`**: This creates an instance of the Flask class. The `__name__` variable is a special Python variable that represents the name of the current module. It’s important for Flask to determine the root path of the application.
3. **`@app.route("/")`**: This is a decorator that associates the `hello_world` function with the root URL (“/”). When a user accesses the root URL, Flask will execute this function.
4. **`def hello_world():`**: This is a simple function that returns the string “Hello, World!”. This string will be displayed in the user’s browser.
5. **`@app.route("/template")`**: This decorator associates the `hello_template` function with the “/template” URL.
6. **`def hello_template():`**: This function uses `render_template("index.html")` to render an HTML template file named “index.html”. To use this, you’ll need to create an `index.html` file in a folder named `templates` in the same directory as your `app.py` file. A simple `index.html` file could be: `<!DOCTYPE html> <html> <head> <title>My Flask Template</title> </head> <body> <h1>Hello from a Template!</h1> </body> </html>`
7. **`@app.route("/user/<username>")`**: This decorator defines a route with a variable part. The `<username>` part of the URL will be passed as an argument to the `show_user_profile` function.
8. **`def show_user_profile(username):`**: This function takes the `username` as an argument and returns a greeting that includes the username.
9. **`@app.route("/post/<int:post_id>/<comment_id>")`**: This demonstrates a route with two variable parts, one of which is constrained to be an integer (`int:post_id`).
10. **`def show_post_and_comment(post_id, comment_id):`**: This function receives the `post_id` and `comment_id` and returns a string including those values.
11. **`if __name__ == "__main__":`**: This is a standard Python idiom that ensures the code inside the block is only executed when the script is run directly (not when it’s imported as a module).
12. **`app.run(debug=True)`**: This starts the Flask development server. The `debug=True` option enables debug mode, which provides useful error messages and automatic reloading when you make changes to your code. **Do not use `debug=True` in a production environment.**

### Running Your Application

To run your application, open your terminal or command prompt, navigate to the directory where you saved `app.py`, and run the following command:

```
python app.py
```

This will start the Flask development server, and you’ll see output indicating the server is running, usually on `http://127.0.0.1:5000/`. You can now access your application in a web browser by entering that URL. Try the following:

* `http://127.0.0.1:5000/` – Should display “Hello, World!”
* `http://127.0.0.1:5000/template` – Should display the contents of `index.html`.
* `http://127.0.0.1:5000/user/John` – Should display “Hello, John!”
* `http://127.0.0.1:5000/post/123/456` – Should display “Post ID: 123, Comment ID: 456”

### Why is this effective?

Flask’s lightweight design promotes rapid development cycles by eliminating unnecessary complexity. The routing system provides a clear and organized way to map URLs to Python functions. The ability to integrate templates allows for dynamic content generation and separation of concerns, leading to more maintainable applications.

### Conclusion

By following these steps, you’ve successfully set up a basic Flask application and taken your first steps into the world of Python web development; now, explore Flask’s extensive documentation and begin building more complex and feature-rich web applications.
