---
title: "How to Install Python and Flask"
date: 2026-01-04T10:20:52-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-flask-sqlalchemy
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Install-Python-and-Flask-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Install-Python-and-Flask-1024x512.jpg"
slug: "how-to-install-python-and-flask"
---
Ever wondered how to build dynamic web applications with just a few lines of code? This guide will walk you through installing [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) and the [Flask](https://www.drivewingrow.com/how-to-use-string-formatting-with-f-strings/) web framework, enabling you to embark on your web development journey.

Flask is a lightweight and flexible micro web framework for Python, providing the essential tools to build web applications without imposing heavy restrictions or complex architectures. It’s designed to be easy to learn and use, while still offering the scalability needed for larger projects.

Table of Contents

[Toggle](#)

* [Installing Python](#Installing_Python)
* [Installing Flask](#Installing_Flask)
* [Creating a Simple Flask Application](#Creating_a_Simple_Flask_Application)
* [Why this approach is effective](#Why_this_approach_is_effective)

### Installing Python

Before you can install Flask, you need to have Python installed on your system. Here’s how to do it, with instructions for different operating systems:

**1. Checking for Existing Python Installation:**

First, open your terminal or command prompt and type `python --version` or `python3 --version`. If Python is already installed, it will display the version number. If not, you’ll need to install it.

**2. Installing Python (Windows):**

* Go to the official Python website: <https://www.python.org/downloads/windows/>
* Download the latest stable version of Python. Ensure you select the “Windows installer (64-bit)” or “Windows installer (32-bit)” version appropriate for your system.
* Run the installer. **Important:** Make sure to check the box “Add Python to PATH” during installation. This is crucial for accessing Python from the command line.
* Click “Install Now” to proceed with the default installation.

**3. Installing Python (macOS):**

* macOS usually comes with Python pre-installed, but it’s often an older version. It’s recommended to use a package manager like Homebrew.
* If you don’t have Homebrew, install it from: <https://brew.sh/>. Open your terminal and run: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
* Once Homebrew is installed, run `brew install python3`. This will install the latest stable version of Python 3.

**4. Installing Python (Linux):**

* The installation process varies depending on your Linux distribution. Here are examples for common distributions:
  + **Ubuntu/Debian:** `sudo apt update && sudo apt install python3 python3-pip`
  + **Fedora:** `sudo dnf install python3 python3-pip`
  + **CentOS/RHEL:** `sudo yum install python3 python3-pip`
* Verify the installation with `python3 --version`.

### Installing Flask

Once Python is installed, you can install Flask using `pip`, Python’s package installer.

**1. Using pip:**

Open your terminal or command prompt and run the following command:

```
pip install Flask
```

If you have multiple Python versions installed, you might need to use `pip3` instead:

```
pip3 install Flask
```

**2. Verifying the Installation:**

To confirm that Flask is installed correctly, run:

```
flask --version
```

This should display the Flask version number.

### Creating a Simple Flask Application

Let’s create a basic “Hello, World!” application to test your installation.

**1. Create a Project Directory:**

Create a new directory for your Flask project (e.g., `my_flask_app`).

**2. Create an `app.py` File:**

Inside the project directory, create a file named `app.py` and add the following code:

```
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"

if __name__ == '__main__':
    app.run(debug=True)
```

**Explanation of the Code:**

* `from flask import Flask`: This line imports the `Flask` class from the Flask library.
* `app = Flask(__name__)`: This creates an instance of the Flask class, which represents your web application. The `__name__` argument is a special Python variable that represents the name of the current module.
* `@app.route("/")`: This is a decorator that associates the `hello_world` function with the root URL (“/”) of your web application. When a user visits the root URL, the `hello_world` function will be executed.
* `def hello_world():`: This defines a function named `hello_world` that will be executed when a user visits the root URL.
* `return "<p>Hello, World!</p>"`: This line returns the HTML string “Hello, World!”. This string will be displayed in the user’s web browser.
* `if __name__ == '__main__':`: This is a standard Python idiom that ensures the code inside the `if` block is only executed when the script is run directly (not when it’s imported as a module).
* `app.run(debug=True)`: This starts the Flask development server. The `debug=True` argument enables debug mode, which provides helpful error messages and automatic reloading when you make changes to your code.

**3. Running the Application:**

Open your terminal or command prompt, navigate to your project directory, and run the following command:

```
python app.py
```

or

```
python3 app.py
```

**4. Accessing the Application:**

You should see output indicating that the Flask development server is running. Open your web browser and go to `http://127.0.0.1:5000/`. You should see the “Hello, World!” message displayed in your browser.

### Why this approach is effective

This method provides a streamlined path to web development with Python. The combination of Python’s readability and Flask’s simplicity allows for rapid prototyping and development. It also sets a strong foundation for more complex web applications by introducing core concepts early on.

To solidify your understanding, try modifying the `app.py` file to display different content and experiment with Flask’s routing capabilities.
