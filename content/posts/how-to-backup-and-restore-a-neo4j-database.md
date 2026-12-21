---
title: "How to backup and restore a Neo4j database"
date: 2026-01-14T21:12:51-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-backup-and-restore-a-Neo4j-database-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-backup-and-restore-a-Neo4j-database-1024x512.jpg"
slug: "how-to-backup-and-restore-a-neo4j-database"
---
Neo4j database backups are crucial for data preservation and disaster recovery, ensuring business continuity and minimizing potential data loss. Backups involve creating a copy of your graph database at a specific point in time, allowing you to restore it if the primary database encounters issues like corruption or hardware failure. This process, when properly implemented, can significantly reduce downtime and protect valuable data assets.

Table of Contents

[Toggle](#)

* [Backup Methods](#Backup_Methods)
* [1. neo4j-admin backup](#1_neo4j-admin_backup)
* [2. neo4j-admin export](#2_neo4j-admin_export)
* [3. Neo4j Enterprise Online Backups](#3_Neo4j_Enterprise_Online_Backups)
* [Restoration Process](#Restoration_Process)
* [Scheduling Backups](#Scheduling_Backups)
* [Important Considerations](#Important_Considerations)

### Backup Methods

Neo4j offers several methods for backing up your database, each with its own advantages and considerations. We’ll explore the most common ones: `neo4j-admin backup`, `neo4j-admin export`, and utilizing Neo4j Enterprise features like online backups.

### 1. `neo4j-admin backup`

This is the simplest and most frequently used method for creating full backups. It creates a compressed archive of your database files.

**Installation:**

The `neo4j-admin` tool is included with the Neo4j distribution. Ensure Neo4j is installed and running to access it. You will typically find it in the `bin` directory of your Neo4j installation.

**Backup Command:**

```bash
neo4j-admin backup --backup=/path/to/backup/directory --password=<neo4j_password>
```

* `--backup`: Specifies the directory where the backup files will be stored. Ensure this directory has sufficient space.
* `--password`: If your Neo4j instance is password-protected, you must provide the password.

**Example:**

```bash
neo4j-admin backup --backup=/opt/neo4j_backups --password=Neo4j123
```

This command creates a backup of the running Neo4j database in the `/opt/neo4j_backups` directory, using the password "Neo4j123" for authentication. The backup will be a compressed archive file (e.g., `dump.db`).

**Verification:**

After the backup completes, verify the backup directory contains the expected files. A successful backup creates a `.dump` file and a `manifest` file.

### 2. `neo4j-admin export`

This method exports the database content as a Cypher script, allowing for portability and potential transformations during the restoration process.

**Export Command:**

```bash
neo4j-admin export --file=/path/to/export/file.cypher --password=<neo4j_password> --with-indexes
```

* `--file`: Specifies the name and location of the Cypher script file to be created.
* `--password`: Required if Neo4j is password-protected.
* `--with-indexes`: Includes index definitions in the exported script.

**Example:**

```bash
neo4j-admin export --file=/opt/neo4j_exports/my_database.cypher --password=Neo4j123 --with-indexes
```

This command exports the entire database content into a Cypher script named `my_database.cypher` located in `/opt/neo4j_exports`, using the password "Neo4j123" and including index definitions.

**Restoration from Export:**

To restore from an export, execute the Cypher script against a Neo4j instance using the Neo4j Browser or a Cypher client.

```cypher
// Within Neo4j Browser or Cypher client
CALL apoc.load.cypher(
    'file:///opt/neo4j_exports/my_database.cypher'
) YIELD graph AS importedGraph;
```

### 3. Neo4j Enterprise Online Backups

Neo4j Enterprise offers online, continuous backups, providing near real-time protection without interrupting database operations. This is configured through the Neo4j configuration file. Details on this method are beyond the scope of this introductory guide.

### Restoration Process

The restoration process depends on the backup method used.

**Restoring from `neo4j-admin backup`:**

1. **Stop the Neo4j instance:** Ensure the database is stopped before restoring.

   ```bash
   neo4j stop
   ```
2. **Restore the backup:** Use the `neo4j-admin restore` command.

   ```bash
   neo4j-admin restore --backup=/path/to/backup/directory --password=<neo4j_password>
   ```

**Example:**

```bash
neo4j-admin restore --backup=/opt/neo4j_backups --password=Neo4j123
```

This restores the database from the backup located in `/opt/neo4j_backups`, using the password "Neo4j123". Neo4j will automatically extract the contents of the backup archive and populate the data and index directories.

**Restoring from `neo4j-admin export`:**

1. Ensure a clean Neo4j instance exists.
2. Execute the Cypher script (as shown in the export section).

### Scheduling Backups

For regular backups, automate the backup process using cron jobs or scheduled tasks. Here’s a basic cron job example (Linux):

```crontab
0 2 * * * neo4j-admin backup --backup=/opt/neo4j_backups --password=Neo4j123
```

This schedules a full backup every day at 2:00 AM.

### Important Considerations

* **Storage Space:** Ensure sufficient storage space is available for backups.
* **Security:** Protect backup files with appropriate access controls.
* **Testing:** Regularly test your backup and restore procedures to ensure they function correctly.
* **Retention Policy:** Define a backup retention policy to manage the number of backups stored.
* **Consistency:** For critical applications, consider using transactions and ensuring data consistency before taking backups.

Implement a robust backup and restore strategy to protect your valuable Neo4j data.
