---
title: "How to Deploy a FastAPI Application with Docker"
date: 2026-01-17T21:47:29-05:00
author: "Kay"
categories:
  - beginners-guide-to-python-fastapi
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Deploy-a-FastAPI-Application-with-Docker-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Deploy-a-FastAPI-Application-with-Docker-1024x512.jpg"
slug: "how-to-deploy-a-fastapi-application-with-docker"
---
FastAPI applications, known for their speed and ease of development, become even more robust and portable when deployed using Docker.

Docker allows you to package your application and all its dependencies into a standardized unit for consistent execution across different environments. This eliminates the "works on my machine" problem, ensuring predictable behavior regardless of the underlying infrastructure.

Table of Contents

[Toggle](#)

* [Prerequisites](#Prerequisites)
* [Project Setup](#Project_Setup)
* [Dockerfile](#Dockerfile)
* [Building the Docker Image](#Building_the_Docker_Image)
* [Running the Docker Container](#Running_the_Docker_Container)
* [Verification](#Verification)
* [Docker Compose (Optional)](#Docker_Compose_Optional)

### Prerequisites

Before we begin, ensure you have the following installed on your system:

* **Docker:** Download and install Docker Desktop from <https://www.docker.com/products/docker-desktop/>.
* **[Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) 3.7+:** Verify your Python version using `python --version`.
* **Poetry (Recommended):** Poetry is a dependency management and packaging tool. Install it from <https://python-poetry.org/>. If you prefer, you can use `pip`, but Poetry is highly recommended for managing dependencies effectively.

### Project Setup

Let’s create a simple FastAPI application for demonstration.

1. **Create a Project Directory:**

   ```bash
   mkdir fastapi-docker-example
   cd fastapi-docker-example
   ```
2. **Initialize Poetry:**

   ```bash
   poetry init
   ```

   This command will guide you through creating a `pyproject.toml` file. Accept the defaults for now.
3. **Install Dependencies:**

   ```bash
   poetry add fastapi uvicorn
   ```

   This adds FastAPI and Uvicorn (an ASGI server) to your project’s dependencies.
4. **Create `main.py`:**

   Create a file named `main.py` with the following content:

   ```python
   from fastapi import FastAPI

   app = FastAPI()

   @app.get("/")
   async def read_root():
       return {"Hello": "World"}

   @app.get("/items/{item_id}")
   async def read_item(item_id: int, q: str = None):
       return {"item_id": item_id, "q": q}
   ```

   This code defines a simple FastAPI application with two endpoints: `/` and `/items/{item_id}`.

### Dockerfile

The `Dockerfile` contains instructions for building your Docker image. Create a file named `Dockerfile` in the root of your project directory with the following content:

```dockerfile
# Use an official Python runtime as a parent image
FROM python:3.9-slim-buster

# Set the working directory to /app
WORKDIR /app

# Copy the project files into the container
COPY . /app

# Install the project dependencies using Poetry
RUN pip install --no-cache-dir --upgrade pip
RUN poetry install --no-interaction --no-ansi

# Expose port 8000
EXPOSE 8000

# Define the command to run the application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Explanation:**

* `FROM python:3.9-slim-buster`: Specifies the base image, a slim version of Python 3.9 based on Debian Buster. This keeps the image size relatively small.
* `WORKDIR /app`: Sets the working directory inside the container.
* `COPY . /app`: Copies all files from the current directory (your project) into the `/app` directory inside the container.
* `RUN pip install --no-cache-dir --upgrade pip`: Updates pip to the latest version. `--no-cache-dir` prevents caching of downloaded packages, reducing image size.
* `RUN poetry install --no-interaction --no-ansi`: Installs the project’s dependencies using Poetry. `--no-interaction` prevents Poetry from prompting for input, and `--no-ansi` disables ANSI color codes.
* `EXPOSE 8000`: Declares that the container will listen on port 8000. This doesn’t actually publish the port; that’s handled when you run the container.
* `CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]`: Defines the command to run when the container starts. It uses Uvicorn to serve the FastAPI application defined in `main.py`. `--host 0.0.0.0` makes the application accessible from outside the container, and `--port 8000` specifies the port.

### Building the Docker Image

Navigate to your project directory in the terminal and build the Docker image:

```bash
docker build -t fastapi-example .
```

* `docker build`: The command to build a Docker image.
* `-t fastapi-example`: Assigns the tag "fastapi-example" to the image. This makes it easier to identify and run.
* `.`: Specifies the build context (the current directory). Docker will look for the `Dockerfile` in this directory.

### Running the Docker Container

After the image is built successfully, run the container:

```bash
docker run -d -p 8000:8000 fastapi-example
```

* `docker run`: The command to run a Docker container.
* `-d`: Runs the container in detached mode (in the background).
* `-p 8000:8000`: Publishes port 8000 from the container to port 8000 on your host machine. This makes the application accessible from your browser.
* `fastapi-example`: Specifies the image to use for the container.

### Verification

Open your web browser and navigate to `http://localhost:8000/`. You should see the JSON response: `{"Hello": "World"}`. Also try `http://localhost:8000/items/123?q=test` to test the path parameters.

### Docker Compose (Optional)

For more complex applications, using Docker Compose is highly recommended. Create a `docker-compose.yml` file in the root of your project with the following content:

```yaml
version: "3.8"
services:
  web:
    build: .
    ports:
      - "8000:8000"
    restart: always
```

To run the application using Docker Compose:

```bash
docker-compose up -d
```

This command builds the image (if it doesn’t exist) and starts the container in detached mode. The `restart: always` directive ensures that the container restarts automatically if it crashes.

To stop the application:

```bash
docker-compose down
```

Docker Compose simplifies the management of multi-container Docker applications.

Now you’re equipped to deploy FastAPI applications reliably with Docker.
