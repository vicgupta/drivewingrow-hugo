---
title: "How to Configure Environment Variables"
date: 2026-01-10T10:12:18-05:00
author: "Kay"
categories:
  - saas-boilerplate-with-python-flask
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Configure-Environment-Variables-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Configure-Environment-Variables-1024x512.jpg"
slug: "how-to-configure-environment-variables"
---
Environment variables are the silent architects of our software’s adaptability, subtly shaping its behavior without altering the core code. These variables provide a way to configure applications without hardcoding values directly into the source code, enabling flexibility and security across different deployments. They are name-value pairs that define the environment an application runs in, allowing for customization of behavior based on factors like deployment target, user preferences, or operational settings.

Let’s explore how to configure and utilize them effectively.

Table of Contents

[Toggle](#)

* [Setting Environment Variables](#Setting_Environment_Variables)
* [Accessing Environment Variables in Code (Python Example)](#Accessing_Environment_Variables_in_Code_Python_Example)
* [Why Use Environment Variables?](#Why_Use_Environment_Variables)

### Setting Environment Variables

The method for setting environment variables varies depending on your operating system and shell. Here’s a breakdown for common environments:

**1. Linux/macOS (Bash/Zsh):**

* **Temporary (Current Session Only):**

  ```bash
  export VARIABLE_NAME="value"
  ```

  This sets the variable for the current terminal session. Once the session ends, the variable is lost.
* **Permanent (User-Specific):**

  Edit your shell’s configuration file (e.g., `.bashrc`, `.zshrc`) and add the `export` command:

  ```bash
  nano ~/.bashrc  # or nano ~/.zshrc
  ```

  Add this line to the end of the file:

  ```bash
  export VARIABLE_NAME="value"
  ```

  Save the file and then either restart your terminal or source the configuration file:

  ```bash
  source ~/.bashrc  # or source ~/.zshrc
  ```
* **Permanent (System-Wide):**

  Edit the `/etc/environment` file (requires root privileges):

  ```bash
  sudo nano /etc/environment
  ```

  Add the variable in the format `VARIABLE_NAME="value"`. This affects all users on the system. Changes require a system reboot or logout/login for them to take effect.

**2. Windows:**

* **Temporary (Current Session Only):**

  ```powershell
  $env:VARIABLE_NAME = "value"
  ```

  (in PowerShell) or

  ```cmd
  set VARIABLE_NAME=value
  ```

  (in Command Prompt).
* **Permanent (User-Specific):**

  1. Search for "Environment Variables" in the Start Menu and select "Edit the system environment variables."
  2. Click the "Environment Variables…" button.
  3. Under "User variables for [your username]," click "New…"
  4. Enter the variable name and value.
  5. Click "OK" on all dialogs.
* **Permanent (System-Wide):**

  Follow steps 1-3 above, but modify the "System variables" section instead of the user variables. Requires administrator privileges.

### Accessing Environment Variables in Code (Python Example)

Here’s a demonstration using [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/). The principles apply to most programming languages.

```python
import os

# Get the value of an environment variable
api_key = os.environ.get("API_KEY")

# Check if the variable is set
if api_key:
    print(f"API Key: {api_key}")
else:
    print("API_KEY environment variable not set.")

# Setting a default value if the environment variable is not present
database_url = os.environ.get("DATABASE_URL", "default_database_url")
print(f"Database URL: {database_url}")

# Accessing multiple environment variables
def configure_application():
    host = os.environ.get("HOST", "localhost")
    port = int(os.environ.get("PORT", "8000")) #Convert to integer
    debug_mode = os.environ.get("DEBUG", "False").lower() == "true"

    print(f"Application Configuration:")
    print(f"  Host: {host}")
    print(f"  Port: {port}")
    print(f"  Debug Mode: {debug_mode}")

configure_application()

# Using environment variables for configuration files
config_file_path = os.environ.get("CONFIG_FILE_PATH", "default_config.ini")
print(f"Configuration file path: {config_file_path}")
```

**Explanation:**

* `os.environ`: This is a dictionary-like object that holds all the environment variables.
* `os.environ.get("VARIABLE_NAME")`: This retrieves the value of the specified environment variable. If the variable is not set, it returns `None`.
* `os.environ.get("VARIABLE_NAME", "default_value")`: This provides a default value if the environment variable isn’t found. This prevents errors and ensures your application can still run with reasonable defaults.
* Error Handling: The code checks if `api_key` is not `None` before attempting to use it, preventing `NameError` exceptions. The port is explicitly converted to an integer using `int()`.

### Why Use Environment Variables?

* **Enhanced Security:** Sensitive information like API keys and database passwords are kept out of the codebase, preventing accidental exposure.
* **Increased Flexibility:** Configuration changes can be made without modifying and redeploying the application code. This simplifies deployments and updates.
* **Improved Portability:** Applications become more adaptable to different environments, reducing the need for environment-specific code.

Consider implementing environment variables to safeguard your application and streamline your workflow.
