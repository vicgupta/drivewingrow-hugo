---
title: "How to Write and Run Your First Python Program"
date: 2026-01-03T21:33:54-05:00
author: "Kay"
categories:
  - beginners-guide-to-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Write-and-Run-Your-First-Python-Program-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Write-and-Run-Your-First-Python-Program-1024x512.jpg"
slug: "how-to-write-and-run-your-first-python-program"
---
Ever wondered how lines of code can transform into interactive applications? [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), a versatile and readable programming language, allows you to begin this journey with a simple program. Programming involves giving instructions to a computer, and Python provides a clear and accessible way to do so.

This guide will walk you through writing and executing your first Python program, covering the essentials from installation to execution, all while explaining the underlying concepts.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Writing Your First Python Program](#Writing_Your_First_Python_Program)
* [Running Your Python Program](#Running_Your_Python_Program)
* [Deeper Dive into the Code](#Deeper_Dive_into_the_Code)
* [Variables and Basic Operations](#Variables_and_Basic_Operations)
* [Input from the User](#Input_from_the_User)
* [Why This is Effective](#Why_This_is_Effective)
* [Conclusion](#Conclusion)

### Installation

Before you can write and run Python code, you’ll need to install the Python interpreter on your system.

1. **Download Python:** Visit the official Python website (<https://www.python.org/downloads/>) and download the latest version suitable for your operating system (Windows, macOS, or Linux).
2. **Run the Installer:** Execute the downloaded installer.
   * **Windows:** Make sure to check the box that says “Add Python to PATH” during the installation process. This adds Python to your system’s environment variables, allowing you to run Python from the command line.
   * **macOS:** The installer will likely guide you through the process.
   * **Linux:** Python is often pre-installed on most Linux distributions. If not, use your distribution’s package manager (e.g., `apt` for Debian/Ubuntu, `yum` for CentOS/RHEL) to install it.
3. **Verify Installation:** Open a command prompt (Windows) or terminal (macOS/Linux) and type `python --version` or `python3 --version`. If Python is installed correctly, you should see the Python version number displayed.

### Writing Your First Python Program

Let’s create a simple program that prints the text “Hello, World!” to the console.

1. **Open a Text Editor:** Use a plain text editor such as Notepad (Windows), TextEdit (macOS), or a code editor like VS Code, Sublime Text, or Atom. Code editors provide features like syntax highlighting and auto-completion, but are not strictly required for this basic example.
2. **Write the Code:** Type the following code into the text editor:

```
# This is a comment.  Comments are ignored by the Python interpreter.
# They are used to explain the code.

print("Hello, World!")
```

3. **Save the File:** Save the file with a `.py` extension. For example, `hello.py`. Choose a location you can easily find.

### Running Your Python Program

Now, let’s execute the program.

1. **Open a Command Prompt/Terminal:** Navigate to the directory where you saved the `hello.py` file using the `cd` command. For example, if you saved the file in your “Documents” folder, you might type `cd Documents`.
2. **Run the Program:** Type `python hello.py` (or `python3 hello.py` if you have multiple Python versions installed) and press Enter.

You should see the following output in the console:

```
Hello, World!
```

### Deeper Dive into the Code

Let’s break down the code line by line:

* `# This is a comment...`: Lines starting with `#` are comments. Comments are for human readers and are ignored by the Python interpreter. They enhance code readability and explain its purpose.
* `print("Hello, World!")`: This is the core statement of the program. The `print()` function is a built-in Python function that displays the provided argument on the console. The text `"Hello, World!"` is a string literal, which is a sequence of characters enclosed in double quotes.

### Variables and Basic Operations

Let’s extend our program to include a variable and a basic operation.

```
# Assign a value to a variable
message = "Hello, World!"

# Print the value of the variable
print(message)

# Perform a simple calculation
x = 10
y = 5
sum_result = x + y

# Print the result of the calculation
print(sum_result)
```

In this example:

* `message = "Hello, World!"`: This line creates a variable named `message` and assigns it the string value “Hello, World!”. Variables store data.
* `print(message)`: This line prints the value stored in the `message` variable.
* `x = 10` and `y = 5`: These lines create two variables, `x` and `y`, and assign them the integer values 10 and 5, respectively.
* `sum_result = x + y`: This line performs addition on the values of `x` and `y` and stores the result in a variable named `sum_result`.
* `print(sum_result)`: This line prints the value stored in the `sum_result` variable.

### Input from the User

Python programs can also accept input from the user.

```
# Get input from the user
name = input("Enter your name: ")

# Greet the user
print("Hello, " + name + "!")
```

Here’s what’s happening:

* `name = input("Enter your name: ")`: This line prompts the user to enter their name. The `input()` function displays the provided message (“Enter your name: “) to the user and waits for them to type something and press Enter. The entered text is then stored in the `name` variable.
* `print("Hello, " + name + "!")`: This line constructs a greeting string by concatenating the literal “Hello, “, the value of the `name` variable, and the literal “!”. The resulting string is then printed to the console.

### Why This is Effective

This approach effectively introduces Python programming by building from the most basic concepts. Starting with a simple “Hello, World!” program provides a quick win and reinforces the process of writing and running code. Gradually introducing variables, basic operations, and user input expands understanding in manageable steps.

### Conclusion

Writing and running your first Python program is a fundamental step in your programming journey; experiment with the code, modify it, and explore the vast capabilities of Python. Now, try modifying the “Hello, World!” program to print something else or to perform a different calculation.
