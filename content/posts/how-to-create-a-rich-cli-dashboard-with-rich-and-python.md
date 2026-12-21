---
title: "How to create a rich CLI dashboard with Rich and Python"
date: 2026-01-24T20:32:43-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-rich-CLI-dashboard-with-Rich-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-rich-CLI-dashboard-with-Rich-and-Python-1024x512.jpg"
slug: "how-to-create-a-rich-cli-dashboard-with-rich-and-python"
---
The command line interface (CLI) doesn’t have to be a drab, text-only experience; it can be a visually appealing and highly informative tool. Rich is a Python library that allows you to render rich text and styled output directly in your terminal, and when combined with Python’s data manipulation capabilities, you can create surprisingly sophisticated dashboards. This approach elevates the CLI from a basic utility to a powerful data visualization and monitoring platform.

A CLI dashboard, at its core, presents real-time or near real-time data in a structured and easily digestible format within the terminal environment. By utilizing libraries like Rich, we can go beyond simple text output to include color, markdown formatting, tables, progress bars, syntax highlighting, and even custom layouts, transforming the CLI into an interactive and visually engaging experience.

**Installation**

Before diving into code, you need to install the `rich` library. You can easily do so using pip:

```bash
pip install rich
```

**Basic Rich Usage: Styling Text**

Let’s start with the fundamentals: styling text. Rich uses Markdown-like syntax for styling.

```python
from rich import print

print("[bold blue]This is blue and bold text.[/bold blue]")
print("[italic]This is italic text.[/italic]")
print("[underline]This is underlined text.[/underline]")
print("[link=https://www.example.com]This is a link.[/link]")
```

This code demonstrates basic styling options like bolding, italics, underlining, and creating links. The brackets `[]` enclose the style name and the text to be styled. The closing tag `[/style name]` signifies the end of the style.

**Displaying Data Tables**

One of the most valuable features for dashboards is the ability to display data in tables.

```python
from rich.table import Table

table = Table(title="System Resources")
table.add_column("Resource", style="cyan")
table.add_column("Value", style="magenta")
table.add_row("CPU Usage", "25%")
table.add_row("Memory Usage", "60%")
table.add_row("Disk Usage", "80%")

print(table)
```

Here, a `Table` object is created and configured with a title and column headers. The `add_column` method defines the column headers and their styling. Then, `add_row` adds data rows to the table. The `print(table)` command renders the formatted table in the terminal.

**Adding Progress Bars**

Dashboards frequently display progress indicators. Rich’s `progress` module provides easy-to-use progress bars.

```python
from rich.progress import Progress, BarColumn, TextColumn, TimeRemainingColumn

with Progress(
    "[cyan]Processing...[/cyan] {task.description}",
    BarColumn(),
    TextColumn({"measured": "{task.percentage:>3.0f}%",}),
    TimeRemainingColumn(),
) as progress:
    task = progress.add_task("...", total=100)
    for i in range(100):
        progress.update(task, advance=1)
```

This example creates a `Progress` object with a description, a progress bar (`BarColumn`), a percentage display (`TextColumn`), and an estimated time remaining (`TimeRemainingColumn`). The `add_task` method adds a task to the progress bar, and `update` advances the progress. The `total` argument defines the maximum value for the progress bar.

**Syntax Highlighting**

For displaying code snippets or configuration files, syntax highlighting is essential.

```python
from rich.console import Console
from rich.syntax import Syntax

console = Console()

code = """
def greet(name):
    print(f"Hello, {name}!")

greet("World")
"""

python_syntax = Syntax(code, language="python")
console.print(python_syntax)
```

This code utilizes `Syntax` to parse the `code` string and apply Python syntax highlighting. The `Console` object is then used to print the syntax-highlighted code.

**Combining Components for a Dashboard**

Let’s combine these elements to build a basic dashboard. This example simulates fetching data from different sources.

```python
from rich.console import Console
from rich.table import Table
from rich.progress import Progress, BarColumn, TextColumn, TimeRemainingColumn
from time import sleep

console = Console()

def get_system_metrics():
    # Simulate fetching system metrics
    cpu_usage = 35
    memory_usage = 75
    disk_usage = 90
    return cpu_usage, memory_usage, disk_usage

def get_network_stats():
    # Simulate fetching network statistics
    sent_bytes = 123456789
    received_bytes = 987654321
    return sent_bytes, received_bytes

def display_dashboard():
    console.print("[bold magenta]System Dashboard[/bold magenta]")
    console.print("-" * 20)

    # System Metrics
    cpu_usage, memory_usage, disk_usage = get_system_metrics()
    system_table = Table(title="System Resources")
    system_table.add_column("Resource", style="cyan")
    system_table.add_column("Value", style="magenta")
    system_table.add_row("CPU Usage", f"{cpu_usage}%")
    system_table.add_row("Memory Usage", f"{memory_usage}%")
    system_table.add_row("Disk Usage", f"{disk_usage}%")
    console.print(system_table)

    # Network Statistics
    sent_bytes, received_bytes = get_network_stats()
    console.print("-" * 20)
    console.print(f"Sent: {sent_bytes} bytes")
    console.print(f"Received: {received_bytes} bytes")

    # Simulate a long-running task
    with Progress(
        "[cyan]Processing Data...[/cyan] {task.description}",
        BarColumn(),
        TextColumn({"measured": "{task.percentage:>3.0f}%",}),
        TimeRemainingColumn(),
    ) as progress:
        task = progress.add_task("...", total=100)
        for i in range(20):
            sleep(0.2)
            progress.update(task, advance=5)

    console.print("[bold green]Dashboard Update Complete![/bold green]")

display_dashboard()
```

This script encapsulates the previously demonstrated features into a `display_dashboard` function. It retrieves simulated data, formats it into tables, and includes a progress bar for a long-running process, demonstrating a simple CLI dashboard structure.

By experimenting with different styling options, data sources, and layout configurations, you can build a highly customized and informative CLI dashboard using Rich and Python.

Explore the Rich documentation to discover the full range of possibilities for creating captivating and useful command-line interfaces.
