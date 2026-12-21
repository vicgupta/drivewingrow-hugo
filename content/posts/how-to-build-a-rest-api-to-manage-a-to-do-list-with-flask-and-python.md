---
title: "How to build a REST API to manage a to-do list with Flask and Python"
date: 2026-01-24T20:32:58-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-build-a-REST-API-to-manage-a-to-do-list-with-Flask-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-build-a-REST-API-to-manage-a-to-do-list-with-Flask-and-Python-1024x512.jpg"
slug: "how-to-build-a-rest-api-to-manage-a-to-do-list-with-flask-and-python"
---
Building a REST API to manage a to-do list with Flask and Python offers a practical introduction to web development concepts and API design. REST APIs enable communication between different software systems using standard HTTP methods, and this example demonstrates how to create one for a common application.

REST (Representational State Transfer) is an architectural style for designing networked applications. It leverages standard HTTP methods (GET, POST, PUT, DELETE) to interact with resources, providing a clean and scalable approach to building web services.

**Prerequisites:**

* Python 3.6 or higher
* Basic understanding of Python and HTTP concepts

**Installation:**

1. **Install Flask:**

   ```bash
   pip install Flask
   ```
2. **Install Flask-RESTful:**

   ```bash
   pip install Flask-RESTful
   ```

**Project Structure:**

Create a directory for your project, and inside it, create the following files:

* `app.py`: This will contain the Flask application code.

**Code Implementation (app.py):**

```python
from flask import Flask, request, jsonify
from flask_restful import Resource, Api
import uuid

app = Flask(__name__)
api = Api(app)

# In-memory data store (replace with a database for persistence)
todos = {}

class Todo(Resource):
    def get(self, todo_id):
        if todo_id in todos:
            return jsonify(todos[todo_id])
        else:
            return {'message': 'Todo not found'}, 404

    def put(self, todo_id):
        if todo_id in todos:
            data = request.get_json()
            todos[todo_id] = {'task': data['task'], 'completed': data['completed']}
            return jsonify(todos[todo_id])
        else:
            return {'message': 'Todo not found'}, 404

    def delete(self, todo_id):
        if todo_id in todos:
            del todos[todo_id]
            return {'message': 'Todo deleted'}, 200
        else:
            return {'message': 'Todo not found'}, 404

class TodoList(Resource):
    def get(self):
        return jsonify(list(todos.values()))

    def post(self):
        data = request.get_json()
        todo_id = str(uuid.uuid4())  # Generate a unique ID
        todos[todo_id] = {'task': data['task'], 'completed': False}
        return jsonify({'id': todo_id, 'task': data['task'], 'completed': False}), 201

api.add_resource(TodoList, '/todos')
api.add_resource(Todo, '/todos/<string:todo_id>')

if __name__ == '__main__':
    app.run(debug=True)
```

**Explanation:**

1. **Import Libraries:** The code begins by importing the necessary libraries: `Flask` for creating the web application, `request` and `jsonify` for handling requests and responses, `Resource` and `Api` from `Flask-RESTful` for building the API, and `uuid` for generating unique identifiers.
2. **Initialize Flask and Flask-RESTful:** An instance of the `Flask` class is created to represent the web application, and an instance of the `Api` class is created, linking it to the Flask application.
3. **In-Memory Data Store:** A dictionary called `todos` is used to store the to-do items. In a real-world application, this would be replaced with a database.
4. **`Todo` Resource Class:** This class handles operations on a single to-do item.

   * `get(self, todo_id)`: Retrieves a specific to-do item by its ID. It returns the item as a JSON response if found, or a 404 error if not found.
   * `put(self, todo_id)`: Updates an existing to-do item. It expects a JSON payload with the updated `task` and `completed` status. Returns the updated item.
   * `delete(self, todo_id)`: Deletes a to-do item by its ID. Returns a success message.
5. **`TodoList` Resource Class:** This class handles operations on the collection of to-do items.

   * `get(self)`: Retrieves all to-do items. It returns a JSON array of all items.
   * `post(self)`: Creates a new to-do item. It expects a JSON payload containing the `task` description. A unique ID is generated, the item is added to the `todos` dictionary, and the newly created item’s information (including the ID) is returned in a JSON response with a 201 Created status code.
6. **API Endpoint Mapping:** The `api.add_resource()` calls register the resource classes with specific URL endpoints. `TodoList` is mapped to `/todos`, and `Todo` is mapped to `/todos/<todo_id>`. The `<todo_id>` part is a URL parameter that gets passed to the `Todo` resource’s methods.
7. **Run the Application:** The `if __name__ == '__main__':` block ensures that the Flask application is run only when the script is executed directly (not when it’s imported as a module). `app.run(debug=True)` starts the Flask development server in debug mode, which provides helpful error messages and automatic code reloading during development.

**Running the Application:**

1. Save the code as `app.py`.
2. Open a terminal and navigate to the directory where you saved `app.py`.
3. Run the command `python app.py`.
4. The application will start, and you’ll see a message indicating that the Flask development server is running.

**Testing the API:**

You can use tools like `curl`, `Postman`, or browser extensions to test the API endpoints.

* **Create a new todo (POST):**

  ```bash
  curl -X POST -H "Content-Type: application/json" -d '{"task": "Buy groceries"}' http://127.0.0.1:5000/todos
  ```
* **Get all todos (GET):**

  ```bash
  curl http://127.0.0.1:5000/todos
  ```
* **Get a specific todo (GET):**

  ```bash
  curl http://127.0.0.1:5000/todos/<todo_id>  (replace <todo_id> with the actual ID)
  ```
* **Update a todo (PUT):**

  ```bash
  curl -X PUT -H "Content-Type: application/json" -d '{"task": "Buy organic groceries", "completed": true}' http://127.0.0.1:5000/todos/<todo_id>
  ```
* **Delete a todo (DELETE):**

  ```bash
  curl -X DELETE http://127.0.0.1:5000/todos/<todo_id>
  ```

This example provides a foundational understanding of building REST APIs with Flask; explore database integration and authentication for more advanced implementations.
