---
title: "How to monitor system CPU and RAM usage with Psutil and Python"
date: 2026-01-24T20:32:53-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-monitor-system-CPU-and-RAM-usage-with-Psutil-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-monitor-system-CPU-and-RAM-usage-with-Psutil-and-Python-1024x512.jpg"
slug: "how-to-monitor-system-cpu-and-ram-usage-with-psutil-and-python"
---
The seemingly simple act of observing your system’s resources can unlock a wealth of understanding about its performance. Monitoring CPU and RAM usage is fundamental to diagnosing bottlenecks, optimizing resource allocation, and ensuring the stability of any system. This involves tracking how much processing power and memory are being utilized over time, allowing for proactive identification of potential issues.

To facilitate this, we’ll leverage Psutil, a powerful cross-platform Python library designed for retrieving system information and process utilities. Psutil provides a clean and consistent interface for interacting with system resources, abstracting away the complexities of platform-specific APIs.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Core Concepts and Code Examples](#Core_Concepts_and_Code_Examples)

### Installation

Before we begin, ensure Psutil is installed within your Python environment. You can install it using pip:

```bash
pip install psutil
```

### Core Concepts and Code Examples

Let’s explore how to monitor CPU and RAM usage using Psutil. We’ll cover both overall system usage and per-process metrics.

**1. CPU Usage**

Psutil offers several ways to access CPU utilization data. The `cpu_percent()` function provides an overall percentage of CPU usage. The `cpu_times()` function gives a breakdown of CPU time spent in various states.

```python
import psutil
import time

# Get overall CPU percentage usage
cpu_percent = psutil.cpu_percent(interval=1) # interval is in seconds. Returns percentage since last call
print(f"CPU Percentage Usage: {cpu_percent}%")

# Get CPU times
cpu_times = psutil.cpu_times()
print(f"CPU Times: {cpu_times}")

# CPU times attributes:
# user: Time spent executing processes in user space.
# system: Time spent executing processes in kernel space.
# idle: Time when the system was idle.
# iowait: Time spent waiting for I/O operations to complete.
# irq: Time spent handling hardware interrupts.
# softirq: Time spent handling software interrupts.
# steal: Time spent by virtual machines waiting for the host to become available.
# guest: Time spent running a virtual machine.
# guest_nice: Time spent running a virtual machine with a nice value.

# Monitoring CPU Usage over Time
print("Monitoring CPU usage every 2 seconds:")
for _ in range(5):
    cpu_percent = psutil.cpu_percent(interval=2)
    print(f"CPU Percentage Usage: {cpu_percent}%")
    time.sleep(2)
```

Explanation:

* `psutil.cpu_percent(interval=1)`: This call returns the CPU usage percentage since the last call. The `interval` argument specifies the time window (in seconds) over which the percentage is calculated. If no `interval` is provided, it returns immediately without waiting.
* `psutil.cpu_times()`: Returns a namedtuple containing the cumulative CPU time spent in different states. This provides insight into how the CPU is being utilized.
* The loop demonstrates monitoring CPU usage periodically.

**2. RAM Usage**

Psutil provides comprehensive RAM usage statistics, including total memory, available memory, used memory, and virtual memory details.

```python
import psutil

# Get virtual memory stats
virtual_memory = psutil.virtual_memory()
print(f"Total Memory: {virtual_memory.total / (1024**3):.2f} GB")
print(f"Available Memory: {virtual_memory.available / (1024**3):.2f} GB")
print(f"Used Memory: {virtual_memory.used / (1024**3):.2f} GB")
print(f"Memory Percentage Usage: {virtual_memory.percent}%")

# Get swap memory stats
swap_memory = psutil.swap_memory()
print(f"Total Swap: {swap_memory.total / (1024**3):.2f} GB")
print(f"Used Swap: {swap_memory.used / (1024**3):.2f} GB")
print(f"Free Swap: {swap_memory.free / (1024**3):.2f} GB")
print(f"Swap Percentage Usage: {swap_memory.percent}%")
```

Explanation:

* `psutil.virtual_memory()`: Returns a namedtuple containing virtual memory statistics.
* The code extracts the total, available, and used memory and displays them in gigabytes. The percentage shows the memory utilization.
* `psutil.swap_memory()`: Returns swap memory statistics, helpful when RAM is insufficient.

**3. Process-Specific CPU and RAM Usage**

Often, you’ll need to monitor resource usage for individual processes. Psutil allows this directly.

```python
import psutil

# Iterate through all running processes
for process in psutil.process_iter(['pid', 'name', 'cpu_percent', 'memory_info']):
    try:
        # Get process information
        pid = process.info['pid']
        name = process.info['name']
        cpu_usage = process.info['cpu_percent']
        memory_usage = process.info['memory_info'].rss / (1024**2)  # Resident Set Size in MB

        print(f"PID: {pid}, Name: {name}, CPU%: {cpu_usage}, Memory (MB): {memory_usage:.2f}")

    except (psutil.NoSuchProcess, psutil.AccessDenied, psutil.ZombieProcess):
        pass
```

Explanation:

* `psutil.process_iter(['pid', 'name', 'cpu_percent', 'memory_info'])`: This efficiently retrieves process information. The list specifies the attributes we want to fetch.
* The code iterates through each process and extracts its PID, name, CPU percentage, and resident set size (RSS) memory usage.
* Error handling (`try...except`) accounts for potential issues like processes exiting during iteration or access denied errors. `rss` represents the memory held in RAM.

**4. Combining CPU and Memory Monitoring**

To gain a holistic view, combine CPU and memory monitoring to observe how processes impact overall system performance.

```python
import psutil
import time

def monitor_system_resources(interval=1):
    """Monitors CPU and memory usage at a given interval."""
    cpu_percent = psutil.cpu_percent(interval=interval)
    virtual_memory = psutil.virtual_memory()
    swap_memory = psutil.swap_memory()

    print(f"--- System Resource Monitoring ---")
    print(f"CPU Percentage: {cpu_percent}%")
    print(f"Memory Usage: {virtual_memory.percent}%")
    print(f"Swap Usage: {swap_memory.percent}%")
    print(f"---------------------------------")

# Monitor resources every 5 seconds
while True:
    monitor_system_resources(interval=5)
    time.sleep(5)
```

Explanation:

* The `monitor_system_resources` function encapsulates the monitoring logic.
* The `while True` loop provides continuous monitoring, printing resource usage every 5 seconds. This can be easily adapted to log data or trigger alerts based on usage thresholds.

By using these techniques, you can effectively monitor CPU and RAM utilization, identify resource bottlenecks, and optimize your system’s performance.

Explore the Psutil documentation to discover its full range of capabilities for system monitoring and process management.
