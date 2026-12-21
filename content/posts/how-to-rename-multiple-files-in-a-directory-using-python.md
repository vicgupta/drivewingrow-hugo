---
title: "How to rename multiple files in a directory using Python"
date: 2026-01-24T20:33:03-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-rename-multiple-files-in-a-directory-using-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-rename-multiple-files-in-a-directory-using-Python-1024x512.jpg"
slug: "how-to-rename-multiple-files-in-a-directory-using-python"
---
Ever find yourself facing a mountain of files with inconsistent names, yearning for a streamlined solution? Renaming multiple files can be a tedious and error-prone task, but Python offers a powerful and efficient way to automate this process. This process, known as batch renaming, involves applying a specific transformation or pattern to the names of numerous files within a directory, significantly reducing manual effort and potential for mistakes.

No external libraries are strictly required for basic file renaming in Python, as the built-in `os` module provides the necessary functionalities. However, for more complex renaming scenarios involving regular expressions or advanced pattern matching, the `re` module is highly recommended and readily available in standard Python installations.

Here’s a detailed guide on how to rename multiple files in a directory using Python, demonstrating various techniques and addressing common use cases.

Table of Contents

[Toggle](#)

* [Basic Renaming with os.rename()](#Basic_Renaming_with_osrename)
* [Renaming with Regular Expressions using re](#Renaming_with_Regular_Expressions_using_re)
* [Renaming Files with Numbering and Padding](#Renaming_Files_with_Numbering_and_Padding)
* [Error Handling](#Error_Handling)

### Basic Renaming with `os.rename()`

The `os.rename()` function is the core tool for renaming files. It takes two arguments: the old file path and the new file path.

```python
import os

def rename_files_basic(directory, old_name, new_name):
    """
    Renames files in a directory based on a simple string replacement.

    Args:
        directory (str): The path to the directory containing the files.
        old_name (str): The substring to be replaced in the filenames.
        new_name (str): The substring to replace the old_name with.
    """
    for filename in os.listdir(directory):
        if old_name in filename:
            old_path = os.path.join(directory, filename)
            new_filename = filename.replace(old_name, new_name)
            new_path = os.path.join(directory, new_filename)
            os.rename(old_path, new_path)
            print(f"Renamed '{filename}' to '{new_filename}'")

# Example Usage:
directory_path = "/path/to/your/directory"  # Replace with the actual directory path
rename_files_basic(directory_path, "old_string", "new_string")
```

**Explanation:**

1. **Import `os`:** This line imports the `os` module, which provides functions for interacting with the operating system, including file system operations.
2. **Define `rename_files_basic`:** This function encapsulates the renaming logic. It takes the directory path, the substring to replace (`old_name`), and the replacement substring (`new_name`) as input.
3. **Iterate through files:** `os.listdir(directory)` returns a list of all files and directories within the specified directory. The code iterates through each item in this list.
4. **Check for `old_name`:** `if old_name in filename:` ensures that the renaming process only applies to files containing the target substring. This prevents unintended changes to files that shouldn’t be renamed.
5. **Construct paths:** `os.path.join(directory, filename)` constructs the full path to the old file. `new_filename = filename.replace(old_name, new_name)` creates the new filename by replacing the `old_name` with `new_name`. `new_path` then constructs the full path to the new file.
6. **Rename the file:** `os.rename(old_path, new_path)` performs the actual renaming operation.
7. **Print confirmation:** `print(f"Renamed '{filename}' to '{new_filename}'")` provides feedback to the user, indicating which files have been renamed.
8. **Example Usage:** Shows how to call the function with a directory path and the strings to replace. Remember to replace `/path/to/your/directory` with the actual location.

### Renaming with Regular Expressions using `re`

For more complex renaming scenarios, regular expressions provide a powerful means of pattern matching and replacement.

```python
import os
import re

def rename_files_regex(directory, pattern, replacement):
    """
    Renames files in a directory using a regular expression.

    Args:
        directory (str): The path to the directory.
        pattern (str): The regular expression pattern to search for.
        replacement (str): The replacement string.
    """
    for filename in os.listdir(directory):
        new_filename = re.sub(pattern, replacement, filename)
        if new_filename != filename:  # Only rename if there's a change
            old_path = os.path.join(directory, filename)
            new_path = os.path.join(directory, new_filename)
            os.rename(old_path, new_path)
            print(f"Renamed '{filename}' to '{new_filename}'")

# Example Usage:
directory_path = "/path/to/your/directory"  # Replace with the actual directory path
rename_files_regex(directory_path, r"_\d{4}", "") #Removes _ followed by four digits
```

**Explanation:**

1. **Import `re`:** This line imports the `re` module for regular expression operations.
2. **Define `rename_files_regex`:** This function takes the directory, a regular expression pattern (`pattern`), and a replacement string (`replacement`) as input.
3. **Iterate and replace:** `re.sub(pattern, replacement, filename)` searches for the `pattern` within the `filename` and replaces it with the `replacement` string. The result is assigned to `new_filename`.
4. **Conditional renaming:** `if new_filename != filename:` This check ensures that a file is only renamed if the regular expression substitution actually made a change. This prevents unnecessary renaming operations.
5. **Construct paths and rename:** Similar to the previous example, this section constructs the old and new paths and performs the renaming using `os.rename()`.
6. **Print confirmation:** This line prints a confirmation message indicating the renaming that occurred.
7. **Example Usage:** Shows how to call the function with a directory path, a regex pattern and replacement. The example provided removes a four-digit sequence preceded by an underscore.

### Renaming Files with Numbering and Padding

A common requirement is to rename files with sequential numbers, often requiring padding with leading zeros to maintain a consistent length.

```python
import os

def rename_files_numbered(directory, start_number=1, padding=3):
    """
    Renames files in a directory with sequential numbers, padded with zeros.

    Args:
        directory (str): The path to the directory.
        start_number (int): The starting number for the sequence.
        padding (int): The number of digits to use for padding.
    """
    files = os.listdir(directory)
    files.sort()  # Sort files alphabetically to ensure consistent numbering
    for i, filename in enumerate(files):
        file_extension = os.path.splitext(filename)[1]
        new_number = str(start_number + i).zfill(padding)
        new_filename = f"{new_number}{file_extension}"
        old_path = os.path.join(directory, filename)
        new_path = os.path.join(directory, new_filename)
        os.rename(old_path, new_path)
        print(f"Renamed '{filename}' to '{new_filename}'")

# Example Usage:
directory_path = "/path/to/your/directory"  # Replace with the actual directory path
rename_files_numbered(directory_path, start_number=10, padding=4)
```

**Explanation:**

1. **List and Sort:** `files = os.listdir(directory)` lists files, and `files.sort()` sorts them alphabetically. Sorting is crucial to ensure that the numbers are assigned in a predictable order.
2. **Extract extension:** `os.path.splitext(filename)[1]` extracts the file extension.
3. **Format Number:** `str(start_number + i).zfill(padding)` converts the sequential number to a string and pads it with leading zeros to achieve the specified `padding`.
4. **Construct new filename:** `f"{new_number}{file_extension}"` creates the new filename by combining the padded number and the original file extension.
5. **Rename:** The rest of the function constructs paths and performs the renaming using `os.rename()`.
6. **Print Confirmation:** Prints a confirmation message.
7. **Example Usage:** Shows how to call the function and specify a start number and padding.

### Error Handling

It’s crucial to add error handling to prevent unexpected script termination.

```python
import os

def rename_files_safe(directory, old_name, new_name):
    """
    Renames files in a directory, handling potential errors.

    Args:
        directory (str): The path to the directory.
        old_name (str): The substring to be replaced.
        new_name (str): The substring to replace the old_name with.
    """
    try:
        for filename in os.listdir(directory):
            if old_name in filename:
                old_path = os.path.join(directory, filename)
                new_filename = filename.replace(old_name, new_name)
                new_path = os.path.join(directory, new_filename)
                os.rename(old_path, new_path)
                print(f"Renamed '{filename}' to '{new_filename}'")
    except OSError as e:
        print(f"Error renaming files: {e}")

# Example Usage:
directory_path = "/path/to/your/directory"
rename_files_safe(directory_path, "old_string", "new_string")
```

**Explanation:**

1. **`try...except` block:** The code is wrapped in a `try...except` block to catch potential `OSError` exceptions, which can occur if a file cannot be renamed due to permission issues, file already exists, or other reasons.
2. **Error Reporting:** If an `OSError` occurs, the `except` block prints an error message including the specific error details. This helps in diagnosing and resolving the problem.

Consider exploring these techniques to streamline your file management workflow.
