---
title: "How to Use Flask-SQLAlchemy for ORM"
date: 2026-01-10T10:12:23-05:00
author: "Kay"
categories:
  - saas-boilerplate-with-python-flask
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Flask-SQLAlchemy-for-ORM-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Flask-SQLAlchemy-for-ORM-1024x512.jpg"
slug: "how-to-use-flask-sqlalchemy-for-orm"
---
The power to effortlessly translate [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) code into database interactions lies within a specific combination of tools. Object-Relational Mapping (ORM) simplifies database interactions by allowing you to work with objects instead of raw SQL queries, and Flask-SQLAlchemy provides that capability within the [Flask](https://www.drivewingrow.com/how-to-use-string-formatting-with-f-strings/) web framework. This integration allows developers to define database models using Python classes, which are then mapped to database tables, abstracting away much of the complexity of direct SQL manipulation.

To get started with Flask-SQLAlchemy, you’ll need to install it using pip. Open your terminal or command prompt and run the following command:

```bash
pip install Flask-SQLAlchemy
```

Now, let’s create a practical example. We will build a simple application to manage a list of books, demonstrating how to define models, create a database connection, and perform basic CRUD (Create, Read, Update, Delete) operations.

**1. Project Setup:**

Create a new Flask project directory. Inside this directory, create a file named `app.py`.

**2. Import Necessary Modules:**

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
```

**3. Initialize Flask and SQLAlchemy:**

```python
app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///books.db'  # Use SQLite for simplicity.  Change this for other databases.
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False  # Disable modification tracking.
db = SQLAlchemy(app)
```

*Explanation:*

* `Flask(__name__)`: Initializes the Flask application.
* `SQLALCHEMY_DATABASE_URI`: Specifies the database connection string. In this case, we’re using SQLite and storing the database in `books.db`. For PostgreSQL, MySQL, or other databases, you’ll need to adjust this string accordingly (e.g., `postgresql://user:password@host:port/database`).
* `SQLALCHEMY_TRACK_MODIFICATIONS`: Disables the modification tracking feature, which can sometimes generate unnecessary warnings.
* `SQLAlchemy(app)`: Creates a SQLAlchemy instance and associates it with the Flask application.

**4. Define the Book Model:**

```python
class Book(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(255), nullable=False)
    author = db.Column(db.String(255), nullable=False)
    published_date = db.Column(db.Date)

    def __repr__(self):
        return f'<Book {self.title}>'
```

*Explanation:*

* `db.Model`: Inherits from the SQLAlchemy base model class.
* `id`: An integer primary key that uniquely identifies each book.
* `title`: A string column for the book’s title, cannot be empty.
* `author`: A string column for the book’s author, cannot be empty.
* `published_date`: A date column for the publication date.
* `__repr__`: Defines how the Book object is represented as a string.

**5. Create Database Tables:**

```python
with app.app_context():
    db.create_all()
```

*Explanation:*

* `app.app_context()`: Creates a Flask application context, which is required to interact with the SQLAlchemy engine.
* `db.create_all()`: Creates all tables defined in the models. This should be run only once to initialize the database.

**6. CRUD Operations:**

Here’s how to perform Create, Read, Update, and Delete operations using Flask-SQLAlchemy.

* **Create (Add a Book):**

```python
def create_book(title, author, published_date):
    new_book = Book(title=title, author=author, published_date=published_date)
    db.session.add(new_book)
    db.session.commit()
    return new_book
```

* **Read (Query Books):**

```python
def get_all_books():
    books = Book.query.all()
    return books

def get_book_by_id(book_id):
    book = Book.query.get(book_id)
    return book
```

* **Update (Modify a Book):**

```python
def update_book(book_id, new_title=None, new_author=None, new_published_date=None):
    book = Book.query.get(book_id)
    if book:
        if new_title:
            book.title = new_title
        if new_author:
            book.author = new_author
        if new_published_date:
            book.published_date = new_published_date
        db.session.commit()
    return book
```

* **Delete (Remove a Book):**

```python
def delete_book(book_id):
    book = Book.query.get(book_id)
    if book:
        db.session.delete(book)
        db.session.commit()
    return book
```

**7. Example Usage (within a Flask route – illustrative):**

```python
@app.route('/add_book')
def add_book_route():
    new_book = create_book("The Lord of the Rings", "J.R.R. Tolkien", "1954-07-29")
    return f"Book added: {new_book}"

@app.route('/get_books')
def get_books_route():
    books = get_all_books()
    return str(books) #Return as a string for simplicity
```

**8. Complete `app.py` File:**

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///books.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)

class Book(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(255), nullable=False)
    author = db.Column(db.String(255), nullable=False)
    published_date = db.Column(db.Date)

    def __repr__(self):
        return f'<Book {self.title}>'

with app.app_context():
    db.create_all()

def create_book(title, author, published_date):
    new_book = Book(title=title, author=author, published_date=published_date)
    db.session.add(new_book)
    db.session.commit()
    return new_book

def get_all_books():
    books = Book.query.all()
    return books

def get_book_by_id(book_id):
    book = Book.query.get(book_id)
    return book

def update_book(book_id, new_title=None, new_author=None, new_published_date=None):
    book = Book.query.get(book_id)
    if book:
        if new_title:
            book.title = new_title
        if new_author:
            book.author = new_author
        if new_published_date:
            book.published_date = new_published_date
        db.session.commit()
    return book

def delete_book(book_id):
    book = Book.query.get(book_id)
    if book:
        db.session.delete(book)
        db.session.commit()
    return book

@app.route('/add_book')
def add_book_route():
    new_book = create_book("The Lord of the Rings", "J.R.R. Tolkien", "1954-07-29")
    return f"Book added: {new_book}"

@app.route('/get_books')
def get_books_route():
    books = get_all_books()
    return str(books)

if __name__ == '__main__':
    app.run(debug=True)
```

This approach significantly reduces boilerplate code by allowing you to interact with the database using Python objects, improving code readability and maintainability. Furthermore, the ORM layer handles complexities like SQL injection prevention and database portability, making development safer and more efficient. By abstracting away the underlying SQL queries, you can focus on the application’s logic, leading to a faster development cycle.

Explore the Flask-SQLAlchemy documentation to unlock more advanced features and techniques for efficient database management.
