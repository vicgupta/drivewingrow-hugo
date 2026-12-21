---
title: "How to interact with a SQLite database using SQLAlchemy and Python"
date: 2026-01-24T20:32:54-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-interact-with-a-SQLite-database-using-SQLAlchemy-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-interact-with-a-SQLite-database-using-SQLAlchemy-and-Python-1024x512.jpg"
slug: "how-to-interact-with-a-sqlite-database-using-sqlalchemy-and-python"
---
Let’s explore how to seamlessly connect and manipulate data stored within a SQLite database using the powerful combination of SQLAlchemy and Python.

SQLAlchemy is a Python SQL toolkit and Object-Relational Mapper (ORM) that provides a flexible way to interact with databases, abstracting away the complexities of raw SQL queries. It allows you to define database schemas using Python code and execute queries in a Pythonic manner, making database interactions significantly more manageable and readable.

**Installation**

Before we begin, ensure you have SQLAlchemy installed. You can easily install it using pip:

```bash
pip install sqlalchemy
```

**Connecting to a SQLite Database**

The first step is to establish a connection to your SQLite database. This involves creating an engine that SQLAlchemy uses to manage the connection pool.

```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

# Define the database URL.  ':memory:' creates an in-memory database.  For a persistent database, use a file path.
database_url = 'sqlite:///my_database.db'  # Use a file path for persistent storage

# Create the SQLAlchemy engine
engine = create_engine(database_url, echo=True)  # echo=True logs SQL statements to the console

# Declare a base class for declarative models
Base = declarative_base()
```

The `create_engine()` function takes the database URL as input. The URL specifies the database type (SQLite), the dialect, and the location of the database file. `echo=True` is helpful for debugging as it prints the generated SQL statements. The `Base` class serves as a base for defining your database tables.

**Defining a Table Model**

Now, let’s define a table named `Users` with columns for `id`, `name`, and `email`.

```python
class Users(Base):
    __tablename__ = 'users'

    id = Column(Integer, primary_key=True)
    name = Column(String)
    email = Column(String)

    def __repr__(self):
        return f"<User(id={self.id}, name='{self.name}', email='{self.email}')>"
```

This code defines a class `Users` which maps to the `users` table in the database. Each attribute in the class corresponds to a column in the table, with type annotations defining the data type for each column. The `__repr__` method provides a user-friendly string representation of the object.

**Creating the Table in the Database**

To create the table in your database, you need to create all the tables defined in your models.

```python
# Create the tables in the database
Base.metadata.create_all(engine)
```

This line ensures that the `Users` table is created in the SQLite database if it doesn’t already exist.

**Creating a Session**

SQLAlchemy uses sessions to track changes made to objects and to execute database operations.

```python
# Create a session
Session = sessionmaker(bind=engine)
session = Session()
```

This code creates a `Session` class bound to the engine, and then creates an instance of the session. The session is the primary interface for interacting with the database.

**Adding Data to the Database**

Let’s add some users to our `Users` table.

```python
# Add some users
user1 = Users(name='Alice', email='alice@example.com')
user2 = Users(name='Bob', email='bob@example.com')
user3 = Users(name='Charlie', email='charlie@example.com')

session.add(user1)
session.add(user2)
session.add(user3)

# Commit the changes
session.commit()
```

These lines create three `Users` objects, adds them to the session, and then commits the changes to the database. The `session.commit()` method persists the changes made during the session.

**Querying the Database**

Now, let’s query the database to retrieve the users we added.

```python
# Query all users
users = session.query(Users).all()

for user in users:
    print(user)
```

This code executes a query to retrieve all rows from the `Users` table and prints each user object.

**Filtering Query Results**

You can filter your query results using the `filter()` method.

```python
# Query users with email containing 'example.com'
users = session.query(Users).filter(Users.email.contains('example.com')).all()

for user in users:
    print(user)
```

This code filters the results to only include users whose email address contains ‘example.com’.

**Updating Data**

Let’s update the email address of the first user.

```python
# Update the email of the first user
first_user = session.query(Users).first()
first_user.email = 'alice.updated@example.com'
session.commit()
```

This code retrieves the first user from the table, updates their email address, and commits the changes.

**Deleting Data**

Finally, let’s delete a user from the database.

```python
# Delete a user (e.g., the last one added)
last_user = session.query(Users).order_by(Users.id.desc()).first()
session.delete(last_user)
session.commit()
```

This code retrieves the user with the highest `id`, deletes them from the database, and commits the changes.

**Closing the Session**

It’s good practice to close the session when you are finished with it.

```python
session.close()
```

This closes the database connection.

Explore the diverse functionalities of SQLAlchemy to further refine your database interactions.
