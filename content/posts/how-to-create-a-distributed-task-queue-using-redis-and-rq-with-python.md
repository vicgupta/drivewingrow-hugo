---
title: "How to create a distributed task queue using Redis and RQ with Python"
date: 2026-01-24T20:32:41-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-distributed-task-queue-using-Redis-and-RQ-with-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-distributed-task-queue-using-Redis-and-RQ-with-Python-1024x512.jpg"
slug: "how-to-create-a-distributed-task-queue-using-redis-and-rq-with-python"
---
Imagine seamlessly executing time-consuming tasks in the background without blocking your main application—that’s the power of a distributed task queue. A distributed task queue allows you to offload long-running processes, such as image processing, sending emails, or complex calculations, to separate worker processes, freeing up your main application to remain responsive. This architecture improves overall system performance, scalability, and resilience.

To achieve this, we’ll leverage Redis, a fast in-memory data store, and RQ (Redis Queue), a Python library that simplifies the creation and management of task queues. RQ provides a simple API for defining, enqueuing, and processing tasks, while Redis acts as a reliable message broker.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Core Concepts](#Core_Concepts)
* [Task Definition](#Task_Definition)
* [Queuing the Task](#Queuing_the_Task)
* [Worker Process](#Worker_Process)
* [Error Handling and Logging](#Error_Handling_and_Logging)
* [Task Status](#Task_Status)
* [Considerations](#Considerations)

### Installation

Before we begin, ensure you have Redis installed and running. You can typically install it using your system’s package manager (e.g., `apt-get install redis-server` on Debian/Ubuntu, `brew install redis` on macOS). Next, install RQ using pip:

```bash
pip install redis rq
```

### Core Concepts

RQ operates on the principle of a queue. Tasks are added to the queue, and worker processes pull tasks from the queue and execute them. Redis provides persistence, so tasks aren’t lost if a worker crashes or the system restarts. The core components are the task definition, queuing the task, and a worker process that consumes and executes the queued tasks.

### Task Definition

Let’s start by defining a simple task. This example will define a function that calculates the factorial of a number.

```python
# task.py
import math

def factorial(n):
    """
    Calculates the factorial of a non-negative integer.
    """
    if n < 0:
        return None  # Factorial is not defined for negative numbers
    result = math.factorial(n)
    print(f"Calculating factorial of {n}...")
    return result
```

This function, `factorial(n)`, is our candidate for a background task. It’s crucial that this function is defined in a file that can be imported.

### Queuing the Task

Now, let’s create a script to enqueue this task. This script connects to Redis, creates a queue (or uses a default one), and adds the `factorial` function with an argument to the queue.

```python
# enqueue_task.py
import redis
from rq import Queue

# Connect to Redis
redis_connection = redis.Redis(host='localhost', port=6379, db=0)

# Create a queue (or use the default queue)
q = Queue('my_queue', connection=redis_connection)

# Define the task arguments
task_value = 5

# Enqueue the task
job = q.enqueue(factorial, task_value)

print(f"Task enqueued with ID: {job.id}")
```

In this script:

* We establish a connection to a Redis server. Adjust the `host` and `port` if your Redis instance is running elsewhere.
* We create a queue named ‘my\_queue’. You can name your queues as needed; RQ provides a default queue if no name is given.
* We define `task_value` which serves as the argument for our factorial function.
* We use `q.enqueue(factorial, task_value)` to add the `factorial` function to the queue, passing `task_value` as the argument. This returns a `Job` object, which contains information about the enqueued task, including its ID.

### Worker Process

The worker process is responsible for fetching tasks from the queue and executing them. You’ll need to start the RQ worker separately from your enqueueing script.

```bash
rq worker my_queue
```

This command tells RQ to connect to Redis and start a worker listening on the ‘my\_queue’ queue. The worker will continuously pull tasks from the queue and execute them. If you omit the queue name, it will default to the ‘default’ queue.

Here’s a Python script to control the worker (useful for more complex deployments or programmatic control):

```python
# worker.py
import redis
from rq import Worker, Queue, Connection

# Connect to Redis
redis_connection = redis.Redis(host='localhost', port=6379, db=0)

# Create a worker
worker = Worker(redis_connection)

# Start the worker
worker.work()
```

This script explicitly creates a `Worker` object, connects it to Redis, and calls `worker.work()` to start the worker process. This allows you to embed the worker within a larger application or control its behavior programmatically.

### Error Handling and Logging

Robust task queues require proper error handling and logging. RQ provides mechanisms for both.

```python
# task_with_error_handling.py
import redis
from rq import Queue
import traceback

def potentially_failing_task(n):
    """
    A task that might raise an exception.
    """
    print(f"Starting potentially_failing_task with {n}")
    if n < 0:
        raise ValueError("Input must be non-negative")
    result = 1 / n
    print(f"Result: {result}")
    return result

# Connect to Redis
redis_connection = redis.Redis(host='localhost', port=6379, db=0)
q = Queue('error_queue', connection=redis_connection)

job = q.enqueue(potentially_failing_task, -1)

print(f"Task enqueued with ID: {job.id}")
```

When a task raises an exception, RQ captures it and stores the traceback in Redis. The worker will log this error, preventing it from silently disappearing. You can inspect the job details in the Redis console (using `redis-cli`) to see the error message and traceback.

### Task Status

RQ provides a way to check the status of your tasks. You can get the status, result, and execution information.

```python
# check_task_status.py
import redis
from rq import Queue, Job

redis_connection = redis.Redis(host='localhost', port=6379, db=0)
q = Queue('my_queue', connection=redis_connection)

# Get the job ID (replace with the actual ID from enqueue_task.py)
job_id = '1979976576749061440'  # Example ID, replace with your job ID

job = q.fetch_job(job_id)

if job:
    print(f"Job ID: {job.id}")
    print(f"Status: {job.get_status()}")
    if job.result:
        print(f"Result: {job.result}")
    if job.exc_info:
        print(f"Exception: {job.exc_info}")
else:
    print(f"Job with ID {job_id} not found.")
```

This script retrieves a job by its ID and prints its status, result, and any exception information. The `job.get_status()` method returns a string indicating the task’s status (e.g., ‘queued’, ‘started’, ‘finished’, ‘failed’).

### Considerations

* **Serialization:** RQ uses `pickle` for serialization by default. Be mindful of potential security risks when unpickling data from untrusted sources. Consider using a safer serialization method like `json`.
* **Redis Configuration:** Tune your Redis configuration (e.g., `maxmemory`, `appendonly`) to optimize performance and durability.
* **Worker Scaling:** For high-volume task processing, consider running multiple worker processes to distribute the load.
* **Task Dependencies:** RQ doesn’t natively support task dependencies. You may need to implement custom logic to manage dependencies between tasks.

By implementing a distributed task queue using Redis and RQ, you can significantly improve the performance and scalability of your Python applications.

Explore RQ’s advanced features, such as scheduling and custom error handlers, to further optimize your task queue implementation.
