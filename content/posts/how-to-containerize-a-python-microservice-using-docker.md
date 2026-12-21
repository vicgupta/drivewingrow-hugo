---
title: "How to containerize a Python microservice using Docker"
date: 2026-01-24T20:32:50-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-containerize-a-Python-microservice-using-Docker-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-containerize-a-Python-microservice-using-Docker-1024x512.jpg"
slug: "how-to-containerize-a-python-microservice-using-docker"
---
Containerizing a Python microservice with Docker allows for consistent deployment and execution across various environments. This post will guide you through the process of creating a Docker image for a simple Python microservice, ensuring portability and reproducibility.

Containers provide a standardized unit of software that packages code and all its dependencies, so you can be confident that your application will run the same way regardless of where it is deployed. Docker is the most popular containerization platform, simplifying the creation, deployment, and management of containers.

Table of Contents

[Toggle](#)

* [Prerequisites](#Prerequisites)
* [Creating the Python Microservice](#Creating_the_Python_Microservice)
* [Creating the Dockerfile](#Creating_the_Dockerfile)
* [Building the Docker Image](#Building_the_Docker_Image)
* [Running the Docker Container](#Running_the_Docker_Container)
* [Viewing Container Logs](#Viewing_Container_Logs)
* [Stopping and Removing the Container](#Stopping_and_Removing_the_Container)
* [Conclusion](#Conclusion)

### Prerequisites

Before we begin, ensure you have Docker installed on your system. You can download it from the official Docker website: <https://www.docker.com/get-started>. Verify the installation by running `docker --version` in your terminal.

### Creating the Python Microservice

Let’s start by defining a simple Python microservice. Create a directory for your project (e.g., `my-python-microservice`) and create a file named `app.py` with the following content:

```python
# app.py
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/', methods=['GET'])
def hello():
    return jsonify({'message': 'Hello from the Python microservice!'})

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0')
```

This code defines a Flask application that exposes a single endpoint at the root path (`/`) which returns a JSON message. The `host='0.0.0.0'` part ensures the service is accessible from outside the container.

Next, create a `requirements.txt` file to specify the project’s dependencies:

```
Flask==2.3.3
```

This file lists the packages required for the application to run, in this case, just Flask.

### Creating the Dockerfile

The `Dockerfile` is a text document that contains all the commands a user could call on the command line to assemble an image. It’s used to create a Docker image, which is a lightweight, standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries, and settings.

Create a file named `Dockerfile` (without any file extension) in the same directory as your `app.py` and `requirements.txt` files. Here’s the content of the `Dockerfile`:

```dockerfile
# Use an official Python runtime as a parent image
FROM python:3.9-slim-buster

# Set the working directory to /app
WORKDIR /app

# Copy the requirements file into the container at /app
COPY requirements.txt .

# Install any needed packages specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy the application source code into the container at /app
COPY app.py .

# Define environment variable
ENV NAME World

# Expose port 5000
EXPOSE 5000

# Run app.py when the container launches
CMD ["python", "app.py"]
```

Let’s break down each line of this `Dockerfile`:

* `FROM python:3.9-slim-buster`: Specifies the base image. We’re using a slim version of the Python 3.9 image based on Debian Buster. Slim images are smaller because they don’t include unnecessary tools.
* `WORKDIR /app`: Sets the working directory inside the container to `/app`. Subsequent commands will be executed from this directory.
* `COPY requirements.txt .`: Copies the `requirements.txt` file from your local directory into the `/app` directory within the container.
* `RUN pip install --no-cache-dir -r requirements.txt`: Executes a command within the container. Here, it runs `pip` to install the Python packages listed in `requirements.txt`. The `--no-cache-dir` flag prevents `pip` from caching packages, reducing the image size.
* `COPY app.py .`: Copies your `app.py` file into the `/app` directory in the container.
* `ENV NAME World`: Defines an environment variable named `NAME` and sets its value to `World`. This is just an example; you can use environment variables to configure your application.
* `EXPOSE 5000`: Informs Docker that the container listens on port 5000 at runtime. This doesn’t actually publish the port; it’s more like documentation.
* `CMD ["python", "app.py"]`: Specifies the command to run when the container starts. In this case, it executes the `app.py` script using the Python interpreter.

### Building the Docker Image

Now, it’s time to build the Docker image. Open a terminal, navigate to the directory containing the `Dockerfile`, and run the following command:

```bash
docker build -t my-python-microservice .
```

* `docker build`: The command to build a Docker image.
* `-t my-python-microservice`: The `-t` flag specifies a tag for the image. This gives your image a name (`my-python-microservice`) for easy identification.
* `.`: Indicates the build context. The build context is the set of files and directories that Docker can access during the build process. In this case, it’s the current directory.

Docker will now execute the instructions in the `Dockerfile`, downloading the base image, installing dependencies, and copying your application code. You will see output indicating the progress of each step.

### Running the Docker Container

Once the image is built successfully, you can run a container based on it:

```bash
docker run -d -p 5000:5000 my-python-microservice
```

* `docker run`: The command to run a container.
* `-d`: Runs the container in detached mode (in the background).
* `-p 5000:5000`: Publishes port 5000 from the container to port 5000 on the host machine. This allows you to access the application from your browser.
* `my-python-microservice`: The name of the image to use for creating the container.

To verify that the container is running, open a web browser and navigate to `http://localhost:5000/`. You should see the JSON response: `{"message": "Hello from the Python microservice!"}`.

### Viewing Container Logs

To see the output from your application, use the following command:

```bash
docker logs <container_id>
```

Replace `<container_id>` with the actual ID of the running container. You can get the container ID by running `docker ps`.

### Stopping and Removing the Container

To stop the container, use the following command:

```bash
docker stop <container_id>
```

To remove the container, use the following command:

```bash
docker rm <container_id>
```

### Conclusion

You’ve now successfully containerized a simple Python microservice using Docker, enabling portability and reproducibility. Explore more advanced Docker features like Docker Compose for managing multi-container applications and Docker Swarm for orchestration.

Experiment with different base images and Dockerfile configurations to further optimize your containerized Python microservice.
