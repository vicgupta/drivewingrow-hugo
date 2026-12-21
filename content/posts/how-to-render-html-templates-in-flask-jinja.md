---
title: "How to Render HTML Templates in Flask Jinja"
date: 2026-01-04T10:29:47-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-flask-sqlalchemy
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Render-HTML-Templates-in-Flask-Jinja-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Render-HTML-Templates-in-Flask-Jinja-1024x512.jpg"
slug: "how-to-render-html-templates-in-flask-jinja"
---
Ever wondered how dynamic web pages are created without constant server-side processing? [Flask](https://www.drivewingrow.com/how-to-use-string-formatting-with-f-strings/), a popular [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) web framework, utilizes the Jinja templating engine to achieve this, separating presentation logic from application code.

Jinja is a powerful templating engine that allows you to embed Python expressions within HTML templates, enabling the dynamic generation of content. This separation of concerns improves code maintainability, readability, and security by keeping your Python code clean and your HTML structure separate.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Basic Template Rendering](#Basic_Template_Rendering)
* [Advanced Jinja Features](#Advanced_Jinja_Features)
* [Why Jinja is Effective](#Why_Jinja_is_Effective)

### Installation

Flask comes with Jinja pre-installed, so no extra installation steps are required. If you don’t have Flask installed, you can install it using pip:

```
pip install Flask
```

### Basic Template Rendering

Let’s illustrate with a simple example. Assume you have a Flask application file named `app.py`:

```
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    user = {'username': 'JohnDoe'}
    items = ['Apple', 'Banana', 'Orange']
    return render_template('index.html', user=user, items=items)

if __name__ == '__main__':
    app.run(debug=True)
```

In this code:

* We import `Flask` and `render_template` from the `flask` library.
* We create a Flask application instance.
* We define a route `/` that calls the `index` function.
* Inside `index`, we create a dictionary `user` and a list `items`.
* `render_template('index.html', user=user, items=items)` renders the `index.html` template and passes the `user` and `items` variables to the template.

Now, create a template file named `index.html` in a folder named `templates` (this folder *must* be named `templates`):

```
<!DOCTYPE html>
<html>
<head>
    <title>Flask Jinja Example</title>
</head>
<body>
    <h1>Hello, {{ user.username }}!</h1>

    <h2>Items:</h2>
    <ul>
        {% for item in items %}
            <li>{{ item }}</li>
        {% endfor %}
    </ul>

    <p>This is rendered using Jinja templating!</p>
</body>
</html>
```

In this template:

* `{{ user.username }}` is a Jinja expression that inserts the value of the `username` key from the `user` dictionary into the HTML.
* `{% for item in items %}` … `{% endfor %}` is a Jinja loop that iterates through the `items` list.
* `{{ item }}` inside the loop inserts the value of each `item` into a list item.
* `{% ... %}` is used for control flow statements like loops and conditionals.
* `{{ ... }}` is used for variable output.

To run this example:

1. Save the Python code as `app.py`.
2. Create a folder named `templates` in the same directory as `app.py`.
3. Save the HTML code as `index.html` inside the `templates` folder.
4. Run `app.py` from your terminal: `python app.py`.
5. Open your web browser and go to `http://127.0.0.1:5000/`. You should see the rendered HTML page.

### Advanced Jinja Features

Jinja provides several powerful features for template design:

* **Template Inheritance:** Allows creating base templates and extending them to avoid repetition. *`base.html`*: `<!DOCTYPE html> <html> <head> <title>{% block title %}My Website{% endblock %}</title> </head> <body> <header> <h1>My Website</h1> </header> <main> {% block content %}{% endblock %} </main> </body> </html>` *`child.html`*: `{% extends "base.html" %} {% block title %}Child Page{% endblock %} {% block content %} <p>This is the content of the child page.</p> {% endblock %}` In `app.py`: `from flask import Flask, render_template app = Flask(__name__) @app.route('/child') def child(): return render_template('child.html') if __name__ == '__main__': app.run(debug=True)`
* **Filters:** Modify the output of variables. `<p>Original text: {{ my_text }}</p> <p>Uppercase: {{ my_text | upper }}</p> <p>Replace spaces: {{ my_text | replace(' ', '-') }}</p>`
* **Macros:** Reusable template snippets. `{% macro input(name, value, type='text') %} <input type="{{ type }}" name="{{ name }}" value="{{ value }}"> {% endmacro %} {{ input('username', '','') }} {{ input('password', '', 'password') }}`
* **Control Structures:** `if`, `for`, `include`. `{% if user.is_admin %} <p>Welcome, Administrator!</p> {% else %} <p>Welcome, User!</p> {% endif %}`

### Why Jinja is Effective

Jinja templating significantly improves the development process. It promotes a clear separation of concerns between Python logic and HTML presentation, resulting in more maintainable and readable code. The template inheritance feature reduces code duplication, and the filters enable dynamic content transformation.

Explore the capabilities of Jinja templates to craft more dynamic and sophisticated web applications.
