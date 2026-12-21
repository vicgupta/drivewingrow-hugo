---
title: "How to Define and Call Functions in Python"
date: 2026-01-03T21:37:42-05:00
author: "Kay"
categories:
  - beginners-guide-to-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Define-and-Call-Functions-in-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Define-and-Call-Functions-in-Python-1024x512.jpg"
slug: "how-to-define-and-call-functions-in-python"
---
Ever wondered how to package reusable blocks of code into manageable units? Functions are the key to organizing and streamlining your [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) programs.

Functions are fundamental building blocks in any programming language; they allow you to encapsulate a set of instructions and execute them repeatedly with different inputs. Defining functions promotes code reusability, modularity, and improves overall readability and maintainability.

Table of Contents

[Toggle](#)

* [Defining a Function](#Defining_a_Function)
* [Calling a Function](#Calling_a_Function)
* [Functions with Multiple Parameters](#Functions_with_Multiple_Parameters)
* [Default Parameter Values](#Default_Parameter_Values)
* [Keyword Arguments](#Keyword_Arguments)
* [Installation](#Installation)
* [Why Functions are Effective](#Why_Functions_are_Effective)

## Defining a Function

In Python, you define a function using the `def` keyword, followed by the function name, parentheses `()`, and a colon `:`. The code block that makes up the function’s body is indented.

Here’s a simple example of defining a function called `greet`:

```
def greet(name):
    """
    This function greets the person passed in as a parameter.
    """
    print("Hello, " + name + "!")
```

Let’s break this down:

* `def greet(name):`: This line defines the function named `greet` which accepts a single parameter named `name`.
* `"""This function greets the person passed in as a parameter."""`: This is a docstring, which is a multiline string used to document the function’s purpose. It’s good practice to include docstrings.
* `print("Hello, " + name + "!")`: This line is the body of the function, which will be executed when the function is called. It prints a greeting to the console, incorporating the provided `name`.

## Calling a Function

Once a function is defined, you can call it by using its name followed by parentheses `()`. If the function expects arguments (parameters), you need to provide those arguments within the parentheses.

Here’s how to call the `greet` function:

```
greet("Alice")  # Output: Hello, Alice!
greet("Bob")    # Output: Hello, Bob!
```

In this example, `greet("Alice")` calls the `greet` function with the argument “Alice”. The function then executes, printing “Hello, Alice!”. Similarly, `greet("Bob")` calls the function with the argument “Bob”, printing “Hello, Bob!”.

## Functions with Multiple Parameters

Functions can accept multiple parameters. You simply list them separated by commas within the parentheses when defining the function, and provide them in the same order when calling it.

```
def add_numbers(x, y):
    """
    This function adds two numbers and returns the sum.
    """
    sum = x + y
    return sum

result = add_numbers(5, 3)
print(result)  # Output: 8
```

* `def add_numbers(x, y):`: This defines a function that takes two parameters, `x` and `y`.
* `sum = x + y`: This line calculates the sum of `x` and `y`.
* `return sum`: This line returns the calculated `sum` value. The `return` statement is crucial as it allows the function to provide a result back to the caller.
* `result = add_numbers(5, 3)`: This calls the function `add_numbers` with the arguments 5 and 3, and assigns the returned value to the variable `result`.

## Default Parameter Values

You can provide default values for function parameters. This means that if a caller doesn’t provide a value for that parameter, the default value will be used.

```
def power(base, exponent=2):
    """
    This function calculates the power of a base to an exponent.
    If the exponent is not provided, it defaults to 2.
    """
    result = base ** exponent
    return result

print(power(3))      # Output: 9 (3 to the power of 2)
print(power(3, 3))   # Output: 27 (3 to the power of 3)
```

* `def power(base, exponent=2):`: This defines the `power` function. The `exponent` parameter has a default value of 2.
* `print(power(3))`: When calling `power(3)`, the `base` is 3, and because the `exponent` is not provided, it uses the default value of 2.
* `print(power(3, 3))`: When calling `power(3, 3)`, both `base` and `exponent` are provided, so the default value for `exponent` is not used.

## Keyword Arguments

When calling a function, you can explicitly specify which argument corresponds to which parameter using keyword arguments. This is especially useful when a function has multiple parameters, and you want to provide values for some but not all of them.

```
def describe_person(name, age, city="Unknown"):
    """
    This function describes a person's name, age, and city.
    """
    print(f"Name: {name}, Age: {age}, City: {city}")

describe_person(name="Charlie", age=30)  # Output: Name: Charlie, Age: 30, City: Unknown
describe_person(age=25, name="David", city="New York") # Output: Name: David, Age: 25, City: New York
```

* `describe_person(name="Charlie", age=30)`: This calls the function using keyword arguments, explicitly assigning “Charlie” to the `name` parameter and 30 to the `age` parameter. The `city` parameter uses its default value, “Unknown.”
* `describe_person(age=25, name="David", city="New York")`: This calls the function with all parameters specified using keywords, demonstrating that the order of keyword arguments doesn’t matter.

## Installation

No installation is required. Python functions are a core part of the language and are readily available without any additional setup.

## Why Functions are Effective

Functions provide a way to structure your code for better organization. They increase code reusability, making it easier to avoid repetition. Modularity, facilitated by functions, makes debugging and maintenance significantly easier.

To master Python programming, start defining and calling your own functions to improve code quality and efficiency.
