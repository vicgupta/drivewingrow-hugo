---
title: "How to schedule a daily script execution with Python"
date: 2026-01-24T20:32:58-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-schedule-a-daily-script-execution-with-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-schedule-a-daily-script-execution-with-Python-1024x512.jpg"
slug: "how-to-schedule-a-daily-script-execution-with-python"
---
Ever wanted your Python scripts to run automatically, like a tireless digital assistant? Scheduling scripts allows you to automate repetitive tasks, ensuring they execute at predefined intervals without manual intervention. This capability is invaluable for tasks such as data processing, report generation, and system maintenance.

The core idea behind scheduling Python scripts involves leveraging operating system tools or dedicated scheduling libraries to trigger script execution at specific times or intervals. This eliminates the need for constant monitoring and frees up your time for other important activities. We will explore several methods, starting with the readily available task scheduler on Windows and cron on Linux/macOS, followed by the `schedule` Python library for more flexible scheduling options within your Python environment.

Table of Contents

[Toggle](#)

* [Using Windows Task Scheduler](#Using_Windows_Task_Scheduler)
* [Using Cron (Linux/macOS)](#Using_Cron_LinuxmacOS)
* [Using the schedule Python Library](#Using_the_schedule_Python_Library)
* [Considerations](#Considerations)

### Using Windows Task Scheduler

The Windows Task Scheduler is a built-in tool allowing you to automate tasks. To schedule a Python script, you’ll need to:

1. **Create a Python Script:** Let’s create a simple script named `my_script.py`:

   ```python
   # my_script.py
   import datetime

   now = datetime.datetime.now()
   with open("script_log.txt", "a") as f:
       f.write(f"Script executed at: {now}\n")
   ```

   This script appends the execution time to a log file each time it runs.
2. **Open Task Scheduler:** Search for "Task Scheduler" in the Windows search bar and open it.
3. **Create Basic Task:** In the right pane, click "Create Basic Task". Give the task a name (e.g., "Python Script Execution") and a description.
4. **Trigger Selection:** Choose a trigger—e.g., "Daily" for daily execution—and set the desired start time and frequency.
5. **Action Selection:** Choose "Start a program." In the "Program/script" field, enter `python`. In the "Add arguments (optional)" field, enter the full path to your Python script (e.g., `C:\path\to\my_script.py`). The "Start in" field should be the directory containing the script.
6. **Finish:** Review the task settings and click "Finish."
7. **Configure for User:** If the script requires specific user credentials, you may need to modify the task properties (right-click the task in Task Scheduler and select "Properties") and configure it to run under a specific user account. This is crucial if your script accesses network resources or requires specific permissions.

### Using Cron (Linux/macOS)

Cron is a time-based job scheduler in Unix-like operating systems.

1. **Create a Python Script:** Use the same `my_script.py` script as above.
2. **Open Crontab:** Open the crontab editor by running `crontab -e` in the terminal. This will open the crontab file in a text editor (usually `vi` or `nano`).
3. **Add a Cron Job:** Add a line to the crontab file to schedule your script. The format is:

   ```
   minute hour day_of_month month day_of_week command
   ```

   For example, to run the script every day at 3:00 AM, add the following line:

   ```
   0 3 * * * python /path/to/my_script.py
   ```

   Replace `/path/to/my_script.py` with the actual path to your script.
4. **Save and Exit:** Save the crontab file and exit the editor. Cron will automatically pick up the changes.
5. **Redirect Output (Important):** Cron jobs often run without a terminal, so any output from your script will be lost. To capture the output, redirect it to a file:

   ```
   0 3 * * * python /path/to/my_script.py >> /path/to/script_log.txt 2>&1
   ```

   `>> /path/to/script_log.txt` appends standard output to the log file. `2>&1` redirects standard error to the same file.

### Using the `schedule` Python Library

The `schedule` library provides a more Pythonic way to schedule tasks.

1. **Installation:** Install the library using pip:

   ```bash
   pip install schedule
   ```
2. **Code Example:**

   ```python
   # schedule_script.py
   import schedule
   import time
   import datetime

   def job():
       now = datetime.datetime.now()
       with open("schedule_log.txt", "a") as f:
           f.write(f"Job executed at: {now}\n")
       print(f"Job executed at: {now}")

   # Schedule the job to run every day at 3:00 AM
   schedule.every().day.at("03:00").do(job)

   while True:
       schedule.run_pending()
       time.sleep(60) # Check every minute
   ```

   This script defines a `job` function that writes the current time to a log file. It then uses `schedule.every().day.at("03:00").do(job)` to schedule the `job` function to run daily at 3:00 AM. The `while True` loop continuously checks for pending scheduled jobs and executes them.
3. **Running the Script:** Run the script: `python schedule_script.py`. The script will need to remain running for the scheduler to function. Consider using a process manager like `systemd` (on Linux) or `pm2` (cross-platform) to keep the script running in the background.
4. **Advanced Scheduling:** The `schedule` library offers various scheduling options:

   * `schedule.every().hour.do(job)`: Runs every hour.
   * `schedule.every().monday.do(job)`: Runs every Monday.
   * `schedule.every().wednesday.at("10:30").do(job)`: Runs every Wednesday at 10:30 AM.
   * `schedule.every(5).minutes.do(job)`: Runs every 5 minutes.
   * You can combine these options for complex scheduling needs.

### Considerations

* **Time Zones:** Be mindful of time zones when scheduling tasks. The Windows Task Scheduler and cron use the system’s time zone. The `schedule` library uses the local time zone of the machine it is running on.
* **Error Handling:** Implement error handling in your scripts to gracefully handle unexpected situations and prevent script failures from disrupting the schedule. Log errors to a file for debugging.
* **Resource Usage:** Consider the resource consumption of your scripts, especially when scheduling them to run frequently. Optimize scripts for efficiency.
* **Process Management:** If using the `schedule` library, employ a process manager to ensure the scheduling script remains running persistently, even after system reboots or accidental terminations.

Explore the possibilities of Python scheduling to automate your workflows today.
