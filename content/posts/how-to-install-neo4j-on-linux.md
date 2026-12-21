---
title: "How to install Neo4j on Linux"
date: 2026-01-14T21:13:13-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-install-Neo4j-on-Linux-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-install-Neo4j-on-Linux-1024x512.jpg"
slug: "how-to-install-neo4j-on-linux"
---
Neo4j, the world’s leading graph database, empowers you to explore relationships within your data – but getting it up and running can seem daunting.

Graph databases represent data as nodes and relationships, offering significant advantages for applications dealing with interconnected data like social networks, recommendation engines, and knowledge graphs. Neo4j excels in these scenarios, providing a powerful and flexible platform for storing and querying relational data.

Here’s a detailed guide on how to install Neo4j on a Linux system. The following instructions are geared towards Debian/Ubuntu-based distributions, but the principles can be adapted for other distributions with slight variations.

Table of Contents

[Toggle](#)

* [Prerequisites](#Prerequisites)
* [Installation Steps](#Installation_Steps)
* [Automating Neo4j Startup with Systemd](#Automating_Neo4j_Startup_with_Systemd)
* [Security Considerations](#Security_Considerations)

### Prerequisites

Before beginning, ensure your system meets the minimum requirements and has the necessary tools.

* **Java:** Neo4j requires a Java Development Kit (JDK). It’s recommended to use a supported version; check the Neo4j documentation for the currently supported versions. OpenJDK is a viable option.
* **`apt` Package Manager:** This guide utilizes the `apt` package manager.
* **User with `sudo` privileges:** You’ll need a user account that can execute commands with `sudo`.

### Installation Steps

1. **Update Package Lists:**  
   Begin by updating your system’s package lists to ensure you have the latest information about available software.

   ```bash
   sudo apt update
   ```
2. **Install OpenJDK (if not already present):**  
   Check the installed Java version:

   ```bash
   java -version
   ```

   If Java is not installed, install a supported version of OpenJDK:

   ```bash
   sudo apt install openjdk-11-jdk  # or a compatible version like openjdk-17-jdk
   ```
3. **Download the Neo4j Package:**  
   Navigate to the Neo4j download page (<https://neo4j.com/download/>) and identify the appropriate package for your Linux distribution and architecture. Copy the direct download link for the Debian/Ubuntu package. Use `wget` to download it directly to your server. Replace `<download_link>` with the actual link.

   ```bash
   wget <download_link>
   ```

   For example, a possible link would be: `wget https://neo4j.com/file/8251/neo4j-4.5.7-linux-x64.tar.gz`
4. **Extract the Package:**  
   Extract the downloaded archive to a suitable location. The `/opt` directory is a common choice for installing software.

   ```bash
   sudo tar -xzf neo4j-*.tar.gz -C /opt
   ```

   This command extracts the contents of the downloaded file (`neo4j-*.tar.gz`) and places them in the `/opt` directory.
5. **Set Permissions:**  
   Ensure that the Neo4j installation directory has appropriate permissions.

   ```bash
   sudo chown -R $(whoami):$(whoami) /opt/neo4j
   ```

   This command changes the ownership of the `/opt/neo4j` directory and its contents to the current user.
6. **Configure Neo4j:**  
   Neo4j’s configuration files are located within the `conf` directory inside the installation directory. Before starting Neo4j for the first time, you need to configure it. Specifically, you may want to change the bind address to allow remote connections.

   ```bash
   sudo nano /opt/neo4j/conf/neo4j.conf
   ```

   Within the editor, locate the `bind` setting and modify it if necessary. The default is usually `127.0.0.1`, which only allows local connections. To enable remote connections, change it to `0.0.0.0` (allowing connections from any IP address – be aware of the security implications).

   Example Modification:

   ```
   bind=0.0.0.0
   ```

   Save the file and exit the editor.
7. **Start Neo4j:**  
   Navigate to the `bin` directory within the Neo4j installation and execute the startup script.

   ```bash
   /opt/neo4j/bin/neo4j start
   ```

   This command starts the Neo4j database server. The first time you run it, it might take a few minutes to initialize the database. You should see output indicating the progress.
8. **Check Neo4j Status:**  
   You can check the status of the Neo4j server using the following command:

   ```bash
   /opt/neo4j/bin/neo4j status
   ```

   This command will display information about the Neo4j server, including its status (running or stopped), uptime, and memory usage.
9. **Access Neo4j:**  
   Open a web browser and navigate to `http://localhost:7474`. You’ll be prompted to create a password for the `neo4j` user.

### Automating Neo4j Startup with Systemd

To ensure Neo4j starts automatically on boot, create a systemd service file.

1. **Create the Systemd Service File:**

   ```bash
   sudo nano /etc/systemd/system/neo4j.service
   ```
2. **Add the Service Configuration:**

   Paste the following configuration into the file. Adjust the `Neo4jHome` and `ExecStart` paths if you installed Neo4j in a different location.

   ```ini
   [Unit]
   Description=Neo4j Graph Database
   After=network.target

   [Service]
   Type=forking
   User=neo4j  # Create a 'neo4j' user if you plan to run as a dedicated user
   Group=neo4j
   WorkingDirectory=/opt/neo4j
   ExecStart=/opt/neo4j/bin/neo4j start
   Restart=on-failure
   Neo4jHome=/opt/neo4j

   [Install]
   WantedBy=multi-user.target
   ```
3. **Enable and Start the Service:**

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable neo4j
   sudo systemctl start neo4j
   ```

   These commands reload the systemd daemon, enable the Neo4j service to start on boot, and start the service immediately.
4. **Verify Service Status:**

   ```bash
   sudo systemctl status neo4j
   ```

   This command will display the status of the Neo4j service, including any errors.

### Security Considerations

* **Bind Address:** Be extremely cautious when setting the `bind` address to `0.0.0.0`. This allows connections from *any* IP address. Restrict access using firewalls and strong passwords. Consider using a reverse proxy with authentication for enhanced security.
* **Neo4j User Password:** Change the default `neo4j` password immediately after installation. Use a strong, unique password.
* **Firewall:** Configure your firewall to only allow connections to port 7474 (the default Neo4j browser port) from trusted IP addresses.
* **User Creation:** For production environments, create dedicated user accounts with limited privileges.

To unlock the power of interconnected data, experiment with Neo4j and its query language, Cypher.
