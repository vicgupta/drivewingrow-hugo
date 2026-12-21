---
title: "How to read and write to a CSV file with Python"
date: 2026-01-24T20:33:01-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-read-and-write-to-a-CSV-file-with-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-read-and-write-to-a-CSV-file-with-Python-1024x512.jpg"
slug: "how-to-read-and-write-to-a-csv-file-with-python"
---
Python’s versatility extends to data manipulation, and understanding how to interact with CSV (Comma Separated Values) files is a core skill for any data enthusiast. CSV files are ubiquitous for storing tabular data, and Python provides straightforward methods to both read data from and write data to them.

CSV files store data in a simple, text-based format where each line represents a row and values within each row are separated by commas (or other delimiters). This structure makes them easily readable by humans and compatible with a wide range of applications, making them a popular choice for data exchange and storage.

The Python `csv` module simplifies working with CSV files, handling the complexities of parsing and formatting. No installation is typically required as it’s part of the Python standard library.

Table of Contents

[Toggle](#)

* [Reading from a CSV File](#Reading_from_a_CSV_File)
* [Writing to a CSV File](#Writing_to_a_CSV_File)
* [Using Dictionaries with csv.DictWriter](#Using_Dictionaries_with_csvDictWriter)

### Reading from a CSV File

Let’s start by demonstrating how to read data from an existing CSV file. Assume we have a file named `data.csv` with the following content:

```csv
Name,Age,City
Alice,30,New York
Bob,25,London
Charlie,35,Paris
```

Here’s the Python code to read and print this data:

```python
import csv

def read_csv_file(filename):
    """
    Reads data from a CSV file and prints each row.

    Args:
        filename (str): The name of the CSV file to read.
    """
    try:
        with open(filename, 'r', newline='') as csvfile:
            csvreader = csv.reader(csvfile)
            header = next(csvreader)  # Skip the header row
            print(f"Header: {header}")

            for row in csvreader:
                print(row)

    except FileNotFoundError:
        print(f"Error: File '{filename}' not found.")
    except Exception as e:
        print(f"An error occurred: {e}")

# Example usage:
read_csv_file('data.csv')
```

**Explanation:**

1. **`import csv`**: This line imports the necessary `csv` module.
2. **`read_csv_file(filename)`**: This defines a function to encapsulate the reading process. It accepts the filename as an argument.
3. **`with open(filename, 'r', newline='') as csvfile:`**: This opens the file in read mode (`'r'`). The `newline=''` argument is crucial, especially on Windows, to prevent extra blank rows from being inserted due to newline character handling. The `with` statement ensures the file is automatically closed even if errors occur.
4. **`csvreader = csv.reader(csvfile)`**: This creates a `csv.reader` object, which is responsible for iterating over the rows of the CSV file.
5. **`header = next(csvreader)`**: This retrieves the first row from the `csvreader` and assigns it to the `header` variable, effectively skipping the header row. Printing the header provides insight into the data structure.
6. **`for row in csvreader:`**: This loop iterates through each subsequent row in the CSV file.
7. **`print(row)`**: This prints each `row` as a list of strings.
8. **Error Handling**: The `try...except` block handles potential errors such as `FileNotFoundError` (if the file doesn’t exist) and other exceptions during file processing.

### Writing to a CSV File

Now, let’s explore how to write data to a CSV file. Here’s an example of creating a new CSV file and writing data to it:

```python
import csv

def write_csv_file(filename, data):
    """
    Writes data to a CSV file.

    Args:
        filename (str): The name of the CSV file to create or overwrite.
        data (list of lists): The data to write, where each inner list represents a row.
    """
    try:
        with open(filename, 'w', newline='') as csvfile:
            csvwriter = csv.writer(csvfile)
            csvwriter.writerows(data)  # Write all rows at once

    except Exception as e:
        print(f"An error occurred: {e}")

# Example usage:
data = [
    ['Name', 'Age', 'City'],
    ['David', 40, 'Berlin'],
    ['Eve', 28, 'Tokyo']
]

write_csv_file('output.csv', data)
```

**Explanation:**

1. **`import csv`**: Imports the `csv` module.
2. **`write_csv_file(filename, data)`**: Defines a function to encapsulate the writing process, accepting the filename and the data to be written.
3. **`with open(filename, 'w', newline='') as csvfile:`**: Opens the file in write mode (`'w'`). This will create the file if it doesn’t exist, or overwrite it if it does. `newline=''` prevents extra blank rows. The `with` statement handles file closing.
4. **`csvwriter = csv.writer(csvfile)`**: Creates a `csv.writer` object, which handles the formatting and writing of data to the CSV file.
5. **`csvwriter.writerows(data)`**: This writes all rows from the `data` list to the CSV file at once. Using `writerows` is generally more efficient than writing one row at a time in a loop.
6. **Error Handling**: The `try...except` block handles potential errors during file writing.

### Using Dictionaries with `csv.DictWriter`

For more structured data, writing dictionaries to CSV can be beneficial. The `csv.DictWriter` class allows you to write data using dictionary objects, where keys represent the header names.

```python
import csv

def write_dict_csv(filename, data, fieldnames):
    """
    Writes data from a list of dictionaries to a CSV file using DictWriter.

    Args:
        filename (str): The name of the CSV file to create or overwrite.
        data (list of dict): The data to write, where each dict represents a row.
        fieldnames (list): A list of field names for the header row.
    """
    try:
        with open(filename, 'w', newline='') as csvfile:
            writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
            writer.writeheader()  # Write the header row
            writer.writerows(data)

    except Exception as e:
        print(f"An error occurred: {e}")

# Example usage:
data = [
    {'Name': 'Grace', 'Age': 32, 'City': 'Sydney'},
    {'Name': 'Henry', 'Age': 27, 'City': 'Rome'}
]
fieldnames = ['Name', 'Age', 'City']

write_dict_csv('dict_output.csv', data, fieldnames)
```

**Explanation:**

1. **`write_dict_csv(filename, data, fieldnames)`**: This function writes a list of dictionaries to a CSV file.
2. **`csv.DictWriter(csvfile, fieldnames=fieldnames)`**: This creates a `csv.DictWriter` object, specifying the file and the header field names.
3. **`writer.writeheader()`**: This writes the header row to the CSV file using the provided `fieldnames`.
4. **`writer.writerows(data)`**: This writes all rows of data (dictionaries) to the CSV file. The keys in the dictionaries should match the `fieldnames` to ensure correct column alignment.

These examples provide a foundation for working with CSV files in Python. Mastering these techniques unlocks significant capabilities for data analysis and processing.

Experiment with different delimiters and quoting characters to adapt to various CSV formats.
