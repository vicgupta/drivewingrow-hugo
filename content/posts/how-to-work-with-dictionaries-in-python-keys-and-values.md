---
title: "How to Work with Dictionaries in Python: Keys and Values"
date: 2026-01-04T09:39:00-05:00
author: "Kay"
categories:
  - beginners-guide-to-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Work-with-Dictionaries-in-Python-Keys-and-Values-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Work-with-Dictionaries-in-Python-Keys-and-Values-1024x512.jpg"
slug: "how-to-work-with-dictionaries-in-python-keys-and-values"
---
Ever wondered how to efficiently store and retrieve related pieces of information? Dictionaries in [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) provide a powerful way to do just that, associating data using key-value pairs.

Dictionaries are fundamental data structures in Python that store collections of data in `key: value` pairs, allowing for efficient data retrieval using unique keys. Each key must be immutable (like strings, numbers, or tuples), while the values can be of any data type. This structure enables a flexible and organized way to represent and manipulate data.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Creating Dictionaries](#Creating_Dictionaries)
* [Accessing Values](#Accessing_Values)
* [Adding and Modifying Key-Value Pairs](#Adding_and_Modifying_Key-Value_Pairs)
* [Iterating Through Dictionaries](#Iterating_Through_Dictionaries)
* [Dictionary Methods](#Dictionary_Methods)
* [Using get() for Safe Value Retrieval](#Using_get_for_Safe_Value_Retrieval)
* [Advanced Use Case: Nested Dictionaries](#Advanced_Use_Case_Nested_Dictionaries)
* [Why are Dictionaries Effective?](#Why_are_Dictionaries_Effective)

### Installation

No installation is required; dictionaries are a built-in data type in Python.

### Creating Dictionaries

Let’s start by creating a simple dictionary:

```
# Creating a dictionary of student names and their corresponding grades
student_grades = {
    "Alice": 95,
    "Bob": 88,
    "Charlie": 76,
    "David": 92
}

print(student_grades)
# Output: {'Alice': 95, 'Bob': 88, 'Charlie': 76, 'David': 92}
```

This code initializes a dictionary named `student_grades`. The keys are student names (strings), and the values are their grades (integers).

### Accessing Values

To retrieve a value, use its associated key within square brackets:

```
# Accessing Alice's grade
alice_grade = student_grades["Alice"]
print(alice_grade)  # Output: 95

# Accessing Bob's grade
bob_grade = student_grades["Bob"]
print(bob_grade)  # Output: 88

# Handling KeyErrors - Safe Access
try:
    eve_grade = student_grades["Eve"]
    print(eve_grade)
except KeyError:
    print("Key 'Eve' not found in the dictionary.")
```

Here, we access the grades of Alice and Bob using their names as keys. The `try-except` block demonstrates how to handle cases where a key might not exist, preventing a `KeyError`.

### Adding and Modifying Key-Value Pairs

Adding a new key-value pair is straightforward:

```
# Adding a new student and their grade
student_grades["Eve"] = 80
print(student_grades)
# Output: {'Alice': 95, 'Bob': 88, 'Charlie': 76, 'David': 92, 'Eve': 80}
```

Modifying an existing value is also simple:

```
# Updating Charlie's grade
student_grades["Charlie"] = 82
print(student_grades)
# Output: {'Alice': 95, 'Bob': 88, 'Charlie': 82, 'David': 92, 'Eve': 80}
```

### Iterating Through Dictionaries

You can iterate through a dictionary using a `for` loop. By default, iteration occurs over the keys:

```
# Iterating through the keys
for name in student_grades:
    print(name)
# Output: Alice, Bob, Charlie, David, Eve (order may vary)
```

To iterate through both keys and values, use the `.items()` method:

```
# Iterating through key-value pairs
for name, grade in student_grades.items():
    print(f"{name}: {grade}")
# Output: Alice: 95, Bob: 88, Charlie: 82, David: 92, Eve: 80 (order may vary)
```

To iterate through the values alone, use the `.values()` method:

```
# Iterating through values
for grade in student_grades.values():
    print(grade)
# Output: 95, 88, 82, 92, 80 (order may vary)
```

### Dictionary Methods

Python dictionaries offer several useful methods:

```
# Checking if a key exists
if "Alice" in student_grades:
    print("Alice's grade is available.")

# Getting the keys
keys = student_grades.keys()
print(keys) # Output: dict_keys(['Alice', 'Bob', 'Charlie', 'David', 'Eve'])

# Getting the values
values = student_grades.values()
print(values) # Output: dict_values([95, 88, 82, 92, 80])

# Removing a key-value pair
del student_grades["Bob"]
print(student_grades) # Output: {'Alice': 95, 'Charlie': 82, 'David': 92, 'Eve': 80}

# Getting the number of key-value pairs
num_pairs = len(student_grades)
print(num_pairs) # Output: 4

# Clearing the dictionary
# student_grades.clear()
# print(student_grades) # Output: {}
```

These methods provide efficient ways to manage dictionary content.

### Using get() for Safe Value Retrieval

The `get()` method provides a safer way to access values, as it returns `None` (or a specified default value) if the key doesn’t exist:

```
# Using get() to retrieve a grade
eve_grade = student_grades.get("Eve")
print(eve_grade)  # Output: 80

frank_grade = student_grades.get("Frank", 0) #Default value when key is not present
print(frank_grade) # Output: 0
```

### Advanced Use Case: Nested Dictionaries

Dictionaries can contain other dictionaries, allowing for hierarchical data organization:

```
# Nested dictionary representing student information
student_info = {
    "Alice": {
        "grade": 95,
        "major": "Computer Science"
    },
    "Bob": {
        "grade": 88,
        "major": "Engineering"
    }
}

# Accessing Alice's major
alices_major = student_info["Alice"]["major"]
print(alices_major) # Output: Computer Science
```

### Why are Dictionaries Effective?

Dictionaries offer very fast data retrieval due to their hashing mechanism. They enable structured storage of data, providing clear relationships between keys and values. This efficient organization simplifies code and enhances readability.

To solidify your understanding, practice creating and manipulating dictionaries to represent various real-world datasets.
