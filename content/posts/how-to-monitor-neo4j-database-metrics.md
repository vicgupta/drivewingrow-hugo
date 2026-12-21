---
title: "How to monitor Neo4j database metrics"
date: 2026-01-14T21:12:47-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-monitor-Neo4j-database-metrics-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-monitor-Neo4j-database-metrics-1024x512.jpg"
slug: "how-to-monitor-neo4j-database-metrics"
---
Neo4j database monitoring is crucial for maintaining performance, identifying bottlenecks, and ensuring overall system health. Understanding key metrics and implementing robust monitoring practices allows for proactive issue resolution and optimized resource allocation. This post will delve into the techniques and tools to effectively monitor your Neo4j database.

Database metrics provide quantifiable data points reflecting the internal state and behavior of a system. Monitoring these metrics enables you to understand performance characteristics, diagnose problems, and proactively optimize your database environment.

Table of Contents

[Toggle](#)

* [Installation and Setup](#Installation_and_Setup)
* [Key Neo4j Metrics](#Key_Neo4j_Metrics)
* [Retrieving Metrics via the Metrics Receiver](#Retrieving_Metrics_via_the_Metrics_Receiver)
* [Exporting Metrics to Prometheus using a Plugin](#Exporting_Metrics_to_Prometheus_using_a_Plugin)
* [Advanced Monitoring Tools](#Advanced_Monitoring_Tools)

### Installation and Setup

Neo4j offers several built-in mechanisms for exposing metrics, and also integrates with popular monitoring solutions. The simplest approach is enabling the Neo4j Metrics Receiver.

1. **Enable Metrics Receiver:** Edit the `neo4j.conf` file (typically located in the `conf` directory of your Neo4j installation). Add the following lines:

   ```
   neo4j.metrics.receiver.enabled=true
   neo4j.metrics.receiver.port=8080  # Choose a port
   ```

   Restart Neo4j for these changes to take effect.
2. **Neo4j Metric Export to Prometheus (Optional):** To integrate with Prometheus, you’ll need to install the Prometheus client library for Java. You can add the following dependency to your Neo4j plugin project’s `build.gradle`:

   ```gradle
   dependencies {
       implementation 'io.prometheus:client:0.16.0'
   }
   ```

   Create a plugin to export the metrics into Prometheus format.

### Key Neo4j Metrics

Several metrics are vital for assessing Neo4j performance. Here’s a breakdown of some key indicators and how to interpret them:

* **JVM Memory Usage:** (Heap, Non-Heap, Metaspace) – Excessive garbage collection cycles or near-full heap usage indicates memory pressure.
* **Cache Hit Ratios:** (Page Cache, Result Cache) – Low hit ratios suggest inefficient query patterns or inadequate cache size.
* **Query Performance:** (Execution Time, Query Count, Errors) – Long execution times or a high error rate points to poorly optimized queries or resource contention.
* **Storage Usage:** (Disk Space, Number of Nodes, Number of Relationships) – High storage usage can lead to performance degradation and potential data loss if not managed.
* **Transaction Statistics:** (Committed Transactions, Aborted Transactions) – High abort rates may indicate locking issues or deadlocks.
* **Network I/O:** (Bytes Received, Bytes Sent) – Identify network bottlenecks that might affect performance.
* **CPU Utilization:** (System, User) – High CPU utilization can point to query bottlenecks or resource contention.

### Retrieving Metrics via the Metrics Receiver

The Metrics Receiver exposes metrics via an HTTP endpoint. By default, it provides metrics in a simple text format.

1. **Access the Endpoint:** After enabling the Metrics Receiver, navigate to `http://localhost:8080/metrics` (replace `8080` with the port you configured) in your web browser. This will display a list of available metrics.
2. **Example Metric Interpretation:** A typical metric might look like this:

   ```
   neo4j.cache.page.hitratio{group=PAGE,instance=PageCache} 0.85
   neo4j.cache.result.hitratio{group=RESULT,instance=ResultCache} 0.92
   neo4j.transaction.committed 12345
   neo4j.transaction.aborted 123
   ```

   This shows the page cache hit ratio is 0.85 (85%), the result cache hit ratio is 0.92 (92%), 12345 transactions have been committed, and 123 have been aborted.

### Exporting Metrics to Prometheus using a Plugin

To integrate Neo4j with Prometheus, create a Java plugin that registers metrics using the Prometheus client library.

1. **Plugin Project Structure:** Create a new project (e.g., `neo4j-prometheus-exporter`) with a suitable build system (e.g., Gradle).
2. **Plugin Code (neo4j-prometheus-exporter/src/main/java/org/example/Neo4jPrometheusExporter.java):**

   ```java
   import io.prometheus.client.Collector;
   import io.prometheus.client.Gauge;
   import neo4j.Neo4j;
   import neo4j.Session;
   import neo4j.Transaction;
   import neo4j.Transaction.Work;
   import org.neo4j.driver.Record;
   import org.neo4j.driver.Result;
   import org.neo4j.driver.exceptions.ServiceUnavailableException;
   import java.util.Map;

   public class Neo4jPrometheusExporter {

       private static final Gauge metrics = Gauge.build("neo4j_metrics", "description").register();

       public void exportMetrics(Neo4j neo4j) {
           try (Session session = neo4j.session()) {
               Work<Result> work = new Work<Result>() {
                   @Override
                   public Result execute(Transaction tx) {
                       return tx.run("MATCH (n) RETURN size(n) AS nodeCount, count(relationships(n)) AS relationshipCount");
                   }
               };

               Result result = session.readTransaction(work);

               Map<String, Object> keys = result.keys();
               Double nodeCount = result.get("nodeCount").asDouble();
               Double relationshipCount = result.get("relationshipCount").asDouble();

               metrics.add(nodeCount, nodeCount);
               metrics.add(relationshipCount, relationshipCount);

               return result;
           } catch (ServiceUnavailableException e) {
               System.err.println("Failed to connect to Neo4j: " + e.getMessage());
           }
       }
   }
   ```
3. **Plugin Build File (neo4j-prometheus-exporter/build.gradle):**

   ```gradle
   dependencies {
       implementation 'org.neo4j:neo4j-java-driver:4.4.10' // or your Neo4j Java driver version
       implementation 'io.prometheus:client:0.16.0'
   }

   jar {
       manifest {
           attributes 'Plugin-Class' : 'org.example.Neo4jPrometheusExporter'
       }
   }
   ```
4. **Install the Plugin:** Copy the generated JAR file (e.g., `neo4j-prometheus-exporter.jar`) into the `plugins` directory of your Neo4j installation. Restart Neo4j.
5. **Prometheus Configuration:** Configure Prometheus to scrape the Neo4j plugin endpoint. Add a scrape job to your `prometheus.yml` file:

   ```yaml
   scrape_configs:
     - job_name: 'neo4j'
       static_configs:
         - targets: ['localhost:8080'] # Or the port your Metrics Receiver is on
           labels:
             neo4j_plugin: 'neo4j-prometheus-exporter'
   ```

### Advanced Monitoring Tools

* **Neo4j Bloom:** Neo4j’s visual graph exploration and monitoring tool provides a user-friendly interface for inspecting metrics and query performance.
* **Third-Party APM Solutions:** Tools like Datadog, New Relic, and Dynatrace offer comprehensive application performance monitoring, including Neo4j integration.
* **Grafana:** A popular data visualization tool that can be connected to Prometheus to create custom dashboards for Neo4j metrics.

By actively monitoring these metrics, you can gain valuable insights into your Neo4j database’s health and optimize its performance.
