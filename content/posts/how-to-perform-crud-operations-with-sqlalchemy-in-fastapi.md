---
title: "How to Perform CRUD Operations with SQLAlchemy in FastAPI"
date: 2026-01-17T21:47:33-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Perform-CRUD-Operations-with-SQLAlchemy-in-FastAPI-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Perform-CRUD-Operations-with-SQLAlchemy-in-FastAPI-1024x512.jpg"
slug: "how-to-perform-crud-operations-with-sqlalchemy-in-fastapi"
---
Let’s explore how to build robust and scalable APIs with the powerful combination of FastAPI and [SQLAlchemy](https://www.drivewingrow.com/how-to-set-up-a-basic-flask-application/).

FastAPI, a modern, fast (high-performance), web framework for building APIs with [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), complements SQLAlchemy, a versatile and popular SQL toolkit and Object-Relational Mapper (ORM), exceptionally well. This pairing allows developers to define database interactions with Python objects rather than raw SQL queries, improving code readability, maintainability, and security.

**Installation**

Before we dive into the code, ensure you have the necessary packages installed. Use pip to install FastAPI, SQLAlchemy, and a database driver (e.g., `psycopg2` for PostgreSQL, `sqlite3` for SQLite, or `pymysql` for MySQL).

```bash
pip install fastapi uvicorn sqlalchemy psycopg2
# or, for SQLite:
# pip install fastapi uvicorn sqlalchemy
```

**Project Setup**

Create a new directory for your project and initialize a Python file, for example, `main.py`.

**Database Model Definition**

Let’s define a simple database model for a `User` using SQLAlchemy. This model will include attributes like `id`, `name`, and `email`.

```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

# Database URL - Replace with your database connection details
DATABASE_URL = "postgresql://user:password@host:port/database"  # Example PostgreSQL URL
# DATABASE_URL = "sqlite:///./test.db" # Example SQLite URL

engine = create_engine(DATABASE_URL)

Base = declarative_base()

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(50), index=True)
    email = Column(String(100), unique=True, index=True)

    def __repr__(self):
        return f"<User(id={self.id}, name='{self.name}', email='{self.email}')>"

Base.metadata.create_all(engine) # Create tables if they don't exist

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

**CRUD Operations with FastAPI**

Now, let’s create FastAPI endpoints to perform CRUD (Create, Read, Update, Delete) operations on the `User` model. We will use dependency injection to manage database sessions.

```python
from fastapi import FastAPI, HTTPException
from fastapi.depends import Depends
from sqlalchemy.orm import Session

app = FastAPI()

# Assuming the User model and get_db function are defined as above

# Create (POST)
@app.post("/users/", response_model=User)
def create_user(user: User, db: Session = Depends(get_db)):
    new_user = user
    db.add(new_user)
    db.commit()
    db.refresh(new_user)
    return new_user

# Read (GET) - Single User
@app.get("/users/{user_id}", response_model=User)
def read_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user

# Read (GET) - All Users
@app.get("/users/", response_model=list[User])
def read_users(db: Session = Depends(get_db)):
    users = db.query(User).all()
    return users

# Update (PUT)
@app.put("/users/{user_id}", response_model=User)
def update_user(user_id: int, user: User, db: Session = Depends(get_db)):
    existing_user = db.query(User).filter(User.id == user_id).first()
    if existing_user is None:
        raise HTTPException(status_code=404, detail="User not found")
    existing_user.name = user.name
    existing_user.email = user.email
    db.commit()
    return existing_user

# Delete (DELETE)
@app.delete("/users/{user_id}")
def delete_user(user_id: int, db: Session = Depends(get_db)):
    existing_user = db.query(User).filter(User.id == user_id).first()
    if existing_user is None:
        raise HTTPException(status_code=404, detail="User not found")
    db.delete(existing_user)
    db.commit()
    return {"message": "User deleted"}
```

**Running the Application**

To run the FastAPI application, use the following command:

```bash
uvicorn main:app --reload
```

This will start the server and automatically reload it when you make changes to the `main.py` file. You can then access the API endpoints using a tool like `curl` or Postman.

**Explanation and Key Considerations**

* **Database URL:** The `DATABASE_URL` variable is crucial. Ensure it accurately reflects your database’s connection details. Different database drivers (PostgreSQL, MySQL, SQLite) require different URL formats.
* **Session Management:** The `get_db` function is a dependency injection function that creates and manages database sessions. The `yield` statement ensures that the session is properly closed after each request, preventing resource leaks.
* **Error Handling:** The code includes basic error handling using `HTTPException`. This helps return informative error messages to the client when something goes wrong (e.g., user not found).
* **Response Models:** The `response_model` parameter in the route decorators specifies the data structure that the endpoint returns. This allows FastAPI to automatically generate OpenAPI documentation and perform data validation.
* **Data Validation:** While this example uses a simple `User` model, you can add more complex validation rules using Pydantic models, which FastAPI integrates seamlessly with.
* **Security:** In a production environment, you would need to implement authentication and authorization to protect your API endpoints.

This example provides a foundational understanding of how to perform CRUD operations with SQLAlchemy in FastAPI, enabling you to build powerful and maintainable data-driven applications.

Explore the possibilities and extend this foundation to build increasingly sophisticated applications.
