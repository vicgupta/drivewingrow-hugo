---
title: "How to create a background task worker with Celery and Python"
date: 2026-01-24T20:32:45-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-background-task-worker-with-Celery-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-background-task-worker-with-Celery-and-Python-1024x512.jpg"
slug: "how-to-create-a-background-task-worker-with-celery-and-python"
---
Background task workers allow you to offload time-consuming operations from your main application thread, preventing blocking and improving responsiveness. Celery is a powerful, flexible, and distributed task queue system for Python, enabling you to execute asynchronous tasks in the background.

Celery fundamentally separates task definition and task execution. You define tasks within your application, and Celery workers, separate processes, consume and execute these tasks from a message broker like Redis or RabbitMQ. This architecture enables scalability, reliability, and the ability to distribute workloads across multiple machines.

**Installation**

Before diving into the code, you’ll need to install Celery and a message broker. Redis is a popular choice for simplicity; however, RabbitMQ is a more robust option for production environments.

```bash
pip install celery redis
```

**Project Structure**

A recommended project structure for Celery applications often looks like this:

```
my_project/
├── celery_app.py    # Celery application definition
├── tasks.py         # Task definitions
└── worker.py        # Worker script (optional, for development)
```

**Celery Application Definition (celery\_app.py)**

This file initializes the Celery application and configures it to connect to the message broker.

```python
from celery import Celery

# Replace 'redis://localhost:6379/0' with your broker URL
broker_url = 'redis://localhost:6379/0'

app = Celery('my_tasks', broker=broker_url)

# Optional: Configure result backend (for storing task results)
# result_backend = 'redis://localhost:6379/0'
# app.conf.update(result_backend=result_backend)

app.conf.update(
    task_serializer='json',
    result_serializer='json',
    accept_content=['json'],
)
```

**Task Definition (tasks.py)**

This file contains the definitions of the tasks you want to execute asynchronously.

```python
from celery_app import app
import time

@app.task
def add(x, y):
    """A simple task that adds two numbers."""
    time.sleep(5)  # Simulate a time-consuming operation
    return x + y

@app.task
def process_data(data):
    """A task that processes a list of data."""
    time.sleep(10)
    processed_data = [item * 2 for item in data]
    return processed_data

@app.task
def fetch_website_content(url):
    """A task that fetches content from a website.  Requires requests library."""
    try:
        import requests
        response = requests.get(url)
        response.raise_for_status() # Raise HTTPError for bad responses (4xx or 5xx)
        return response.text
    except requests.exceptions.RequestException as e:
        return f"Error fetching {url}: {e}"
```

**Explanation of Code**

* **`@app.task` decorator:** This decorator transforms a regular Python function into a Celery task. Celery will then manage the execution of this function.
* **`broker_url`:** Specifies the URL of the message broker (Redis in this case). Celery uses this to communicate with the workers.
* **`task_serializer`, `result_serializer`, `accept_content`:** These settings ensure proper serialization and deserialization of tasks and results, crucial for handling complex data types.
* **`time.sleep()`:** Used to simulate time-consuming operations. In a real-world scenario, this would be replaced with actual processing logic (database queries, API calls, etc.).
* **Error Handling:** The `fetch_website_content` task includes basic error handling using `try...except` to catch potential network issues.

**Running the Worker**

To execute the tasks, you need to start a Celery worker. This is typically done using the command line.

```bash
celery -A celery_app worker --loglevel=info
```

* **`-A celery_app`:** Specifies the Celery application module.
* **`worker`:** Indicates that you want to start a worker process.
* **`--loglevel=info`:** Sets the logging level to "info," providing more detailed output.

**Calling the Tasks**

You can now call the Celery tasks from your main application code. Note that these calls are *asynchronous*; they don’t block the main thread.

```python
from celery_app import add, process_data

# Call the add task asynchronously
result = add.delay(4, 4)

# Call the process_data task asynchronously
data_result = process_data.delay([1, 2, 3, 4, 5])

print(f"Task add.delay submitted.  Task ID: {result.id}")
print(f"Task process_data.delay submitted. Task ID: {data_result.id}")

# Later, retrieve the results
# print(f"Result of add: {result.get()}")  # Blocks until the result is ready
# print(f"Result of process_data: {data_result.get()}")
```

**Explanation of Code**

* **`.delay()`:** This is the key method for sending tasks to the Celery worker. It doesn’t execute the task immediately; it puts the task on the queue.
* **`result.id`:** Each task execution is assigned a unique ID. This is useful for tracking task status and retrieving results.
* **`result.get()`:** This method blocks until the task completes and returns the result. Be cautious when using this in the main thread, as it can cause blocking. Consider using callbacks or periodic tasks for result handling.

**Monitoring Tasks**

Celery provides tools for monitoring task status and managing workers. Flower is a popular web-based monitoring tool. Install it with:

```bash
pip install flower
```

Then, start it using:

```bash
celery -A celery_app flower
```

This will typically open a web interface at `http://127.0.0.1:5555` where you can monitor tasks, workers, and queues.

To better understand the benefits of Celery, try deploying a worker to a separate machine and observe the distributed task execution.
