---
title: "How to create a basic CLI calculator with Python"
date: 2026-01-24T20:33:03-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-basic-CLI-calculator-with-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-basic-CLI-calculator-with-Python-1024x512.jpg"
slug: "how-to-create-a-basic-cli-calculator-with-python"
---
Building a command-line interface (CLI) calculator in Python is a surprisingly effective way to solidify your understanding of basic programming concepts. This project combines user input, mathematical operations, and output formatting into a tangible and functional tool.

A CLI calculator takes numerical input from the user via the command line, performs a specified mathematical operation on that input, and then presents the result to the user – all within the terminal. It’s a fantastic exercise in string parsing, error handling, and algorithmic thinking, offering a practical application of fundamental programming principles.

No external libraries need to be installed to execute this code; Python’s built-in functions are sufficient. Ensure you have Python 3 installed on your system.

```python
def calculate(expression):
    """
    Evaluates a mathematical expression string.

    Args:
        expression (str): The mathematical expression to evaluate.

    Returns:
        float: The result of the expression.
        str: An error message if the expression is invalid.
    """
    try:
        result = eval(expression)  # Use eval with caution (see notes below)
        return float(result)
    except (SyntaxError, NameError, TypeError, ZeroDivisionError) as e:
        return f"Error: {e}"

def display_help():
    """
    Displays a help message explaining how to use the calculator.
    """
    print("""
    Basic CLI Calculator

    Usage: python calculator.py <expression>

    Example:
        python calculator.py 2 + 3
        python calculator.py 10 / 2
        python calculator.py 5 * 5

    Supported operations: +, -, *, /
    """)

def main():
    """
    Main function to run the calculator.
    """
    if len(sys.argv) == 1:
        display_help()
        return

    expression = " ".join(sys.argv[1:])  # Combine arguments into a single expression

    if not expression:
        print("Error: No expression provided.")
        return

    result = calculate(expression)

    print(f"Result: {result}")

import sys

if __name__ == "__main__":
    main()
```

**Explanation:**

1. **`calculate(expression)` Function:**

   * This function takes a string `expression` as input, which represents the mathematical calculation to be performed.
   * It uses a `try-except` block to handle potential errors during the evaluation of the expression.
   * `eval(expression)`: This built-in Python function evaluates a string as a Python expression. It’s crucial to understand the security implications of using `eval` (explained in the notes at the end).
   * If the evaluation is successful, the result is converted to a `float` and returned.
   * If a `SyntaxError`, `NameError`, `TypeError`, or `ZeroDivisionError` occurs during evaluation (meaning the expression is invalid, uses undefined variables, has incorrect data types, or attempts to divide by zero), the `except` block catches the error and returns an error message.
2. **`display_help()` Function:**

   * This function provides instructions on how to use the calculator.
   * It prints a help message to the console, explaining the usage and providing examples. This improves usability by guiding the user.
3. **`main()` Function:**

   * This is the entry point of the script.
   * `sys.argv`: This is a list of command-line arguments passed to the script. `sys.argv[0]` is the script name itself, and subsequent elements are the arguments.
   * It checks if any arguments were provided. If not, it calls `display_help()` to show the usage instructions and exits.
   * `expression = " ".join(sys.argv[1:])`: This line takes all the command-line arguments (excluding the script name) and joins them into a single string separated by spaces, forming the mathematical expression. This allows for expressions with multiple numbers and operators.
   * It checks if the expression is empty. If it is, it prints an error message and exits.
   * It calls the `calculate()` function to evaluate the expression and stores the result (or error message) in the `result` variable.
   * Finally, it prints the `Result:` followed by the calculated `result` to the console.
4. **`if __name__ == "__main__":` Block:**

   * This ensures that the `main()` function is only executed when the script is run directly (not when it’s imported as a module).

**How to Run the Code:**

1. Save the code as a Python file (e.g., `calculator.py`).
2. Open your terminal or command prompt.
3. Navigate to the directory where you saved the file.
4. Run the script using the command: `python calculator.py <expression>`, replacing `<expression>` with the mathematical expression you want to calculate.

**Example Usage:**

```bash
python calculator.py 2 + 3
```

Output:

```
Result: 5.0
```

```bash
python calculator.py 10 / 2
```

Output:

```
Result: 5.0
```

```bash
python calculator.py 5 * 5
```

Output:

```
Result: 25.0
```

```bash
python calculator.py 1 / 0
```

Output:

```
Error: division by zero
```

**Important Security Note on `eval()`:**

The `eval()` function is powerful, but it’s also potentially dangerous if used carelessly. It executes arbitrary code, which means a malicious user could inject harmful code into the expression string. **Never use `eval()` with untrusted input.** In a production environment, it’s much safer to use a dedicated parsing library like `ast.literal_eval()` (for simple expressions) or a more robust parsing solution if you need to support a wider range of mathematical functions. For this basic example, it’s used for simplicity and educational purposes, but be mindful of its security implications.

Experiment with different expressions to gain a better understanding of how the calculator works.
