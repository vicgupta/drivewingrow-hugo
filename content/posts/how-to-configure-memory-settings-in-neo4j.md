---
title: "How to configure memory settings in Neo4j"
date: 2026-01-14T21:12:50-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-configure-memory-settings-in-Neo4j-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-configure-memory-settings-in-Neo4j-1024x512.jpg"
slug: "how-to-configure-memory-settings-in-neo4j"
---
Neo4j’s performance is intricately linked to how memory is managed, and understanding how to configure these settings is crucial for optimal graph database operation.

Memory management in Neo4j dictates how much RAM the database engine utilizes for caching data and executing queries, directly influencing its speed and responsiveness. Proper configuration ensures the database has sufficient memory to operate efficiently while avoiding excessive consumption that can negatively impact the host system.

Table of Contents

[Toggle](#)

* [Configuration Files and Their Significance](#Configuration_Files_and_Their_Significance)
* [Key Memory-Related Configuration Parameters](#Key_Memory-Related_Configuration_Parameters)
* [Practical Configuration Scenarios](#Practical_Configuration_Scenarios)
* [Monitoring and Adjustment](#Monitoring_and_Adjustment)
* [Important Considerations](#Important_Considerations)

### Configuration Files and Their Significance

Neo4j’s memory settings are primarily controlled through the `neo4j.conf` file. This file, located in the Neo4j configuration directory (often `/var/lib/neo4j/neo4j.conf` on Linux or in the Neo4j installation directory on Windows), dictates various operational parameters. The specific location may vary based on your Neo4j installation method. It’s vital to back up this file before making any changes.

### Key Memory-Related Configuration Parameters

Here’s a breakdown of the most important memory-related settings within `neo4j.conf` and their implications, along with illustrative configuration examples:

**1. `neo4j.memory.initial_size`**:

* **Description:** This setting defines the initial amount of memory (in megabytes) that Neo4j allocates when the database starts. It’s the foundation upon which subsequent memory allocations are built.
* **Example:**

  ```
  neo4j.memory.initial_size=2048m
  ```

  This sets the initial memory allocation to 2GB.

**2. `neo4j.memory.max_size`**:

* **Description:** This parameter establishes the maximum amount of memory (in megabytes) Neo4j can consume. Exceeding this limit will trigger Out-of-Memory (OOM) errors or force the JVM to perform garbage collection more frequently, impacting performance.
* **Example:**

  ```
  neo4j.memory.max_size=4096m
  ```

  This allows Neo4j to use a maximum of 4GB.

**3. `neo4j.memory.working_size`**:

* **Description:** This is arguably the most critical parameter. It dictates the amount of memory reserved for the Neo4j working set, which encompasses data structures used for query execution and caching. It’s generally recommended to set this to a value significantly less than `max_size`, typically between 25% and 75% of the available RAM on the server.
* **Example:**

  ```
  neo4j.memory.working_size=2048m
  ```

  This allocates 2GB for the working set.

**4. `neo4j.memory.offheap_size`**:

* **Description:** This setting controls the amount of memory (in megabytes) allocated *outside* the JVM heap, known as off-heap memory. This memory is used for storing large data structures like page cache and can help reduce garbage collection pressure on the JVM heap.
* **Example:**

  ```
  neo4j.memory.offheap_size=1024m
  ```

  This assigns 1GB to off-heap memory.

**5. `neo4j.memory.page_cache_max_size`**:

* **Description:** This parameter limits the amount of memory the page cache can use. The page cache stores frequently accessed data pages in memory to speed up query performance.
* **Example:**

  ```
  neo4j.memory.page_cache_max_size=512m
  ```

**6. `neo4j.memory.shared_memory_size`**:

* **Description:** This specifies the amount of shared memory used by Neo4j. Shared memory is primarily utilized for inter-process communication in clustered environments.
* **Example:**

  ```
  neo4j.memory.shared_memory_size=256m
  ```

### Practical Configuration Scenarios

Let’s illustrate how these parameters might be configured in different scenarios.

**Scenario 1: A Small Development Environment (8GB RAM)**

```
neo4j.memory.initial_size=512m
neo4j.memory.max_size=2048m
neo4j.memory.working_size=1024m
neo4j.memory.offheap_size=256m
neo4j.memory.page_cache_max_size=128m
neo4j.memory.shared_memory_size=64m
```

**Scenario 2: A Production Environment (16GB RAM)**

```
neo4j.memory.initial_size=1024m
neo4j.memory.max_size=8192m
neo4j.memory.working_size=4096m
neo4j.memory.offheap_size=1024m
neo4j.memory.page_cache_max_size=512m
neo4j.memory.shared_memory_size=128m
```

**Scenario 3: Prioritizing Off-Heap Memory (32GB RAM) – Suitable for graphs with very large datasets.**

```
neo4j.memory.initial_size=2048m
neo4j.memory.max_size=16384m
neo4j.memory.working_size=4096m
neo4j.memory.offheap_size=8192m
neo4j.memory.page_cache_max_size=512m
neo4j.memory.shared_memory_size=256m
```

### Monitoring and Adjustment

After initial configuration, it’s critical to monitor Neo4j’s memory usage. Tools like the Neo4j Browser’s "Server Metrics" and JVM monitoring tools (e.g., JConsole, VisualVM) provide valuable insights. Observe garbage collection frequency, heap usage patterns, and overall system performance. If excessive garbage collection occurs or the system experiences slowdowns, adjust the `working_size` and `offheap_size` parameters accordingly. Gradual changes are always preferable to drastic shifts.

### Important Considerations

* **Operating System Limits:** Ensure that the configured memory values don’t exceed the physical RAM available on the server and the operating system’s memory limits.
* **JVM Version:** Different JVM versions may have varying garbage collection algorithms and memory management strategies. Consult the Neo4j documentation for recommendations specific to your JVM version.
* **Clustering:** In clustered environments, memory settings must be carefully coordinated across all nodes.

Experiment with different configurations, monitor performance, and fine-tune your settings to optimize Neo4j’s memory utilization for your specific workload.
