---
title: "How to scrape website titles with BeautifulSoup and Python"
date: 2026-01-24T20:32:59-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-scrape-website-titles-with-BeautifulSoup-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-scrape-website-titles-with-BeautifulSoup-and-Python-1024x512.jpg"
slug: "how-to-scrape-website-titles-with-beautifulsoup-and-python"
---
Websites hold vast amounts of data, but extracting it manually can be tedious and inefficient; fortunately, Python’s BeautifulSoup library provides a powerful and elegant solution. Web scraping, at its core, involves programmatically extracting data from websites, and BeautifulSoup simplifies this process by parsing HTML and XML content, allowing developers to navigate and extract specific information with ease.

Before we begin, let’s set up our environment. We will need to install both the `requests` library (to fetch the HTML content) and `BeautifulSoup4` (to parse the HTML). You can easily install them using pip, the Python package manager.

```bash
pip install requests
pip install beautifulsoup4
```

Now, let’s dive into the code. The following example demonstrates how to scrape website titles from a list of URLs.

```python
import requests
from bs4 import BeautifulSoup

def scrape_website_titles(urls):
    """
    Scrapes the titles of websites from a list of URLs.

    Args:
        urls (list): A list of URLs to scrape.

    Returns:
        dict: A dictionary where keys are URLs and values are their corresponding titles.
              Returns an empty dictionary if an error occurs.
    """
    titles = {}
    for url in urls:
        try:
            response = requests.get(url)
            response.raise_for_status()  # Raise HTTPError for bad responses (4xx or 5xx)

            soup = BeautifulSoup(response.content, 'html.parser')

            # Find the title tag
            title_tag = soup.find('title')

            if title_tag:
                titles[url] = title_tag.text.strip() # Extract the text and remove leading/trailing whitespace
            else:
                titles[url] = "Title not found" # Handle cases where the title tag is missing

        except requests.exceptions.RequestException as e:
            print(f"Error fetching {url}: {e}")
            titles[url] = f"Error: {e}"
        except Exception as e:
            print(f"Error parsing {url}: {e}")
            titles[url] = f"Error: {e}"
    return titles

# Example Usage:
urls_to_scrape = [
    "https://www.example.com",
    "https://www.python.org",
    "https://www.beautifulsoup.com",
    "https://httpstat.us/404" # Example of a URL that will return an error.
]

website_titles = scrape_website_titles(urls_to_scrape)

for url, title in website_titles.items():
    print(f"URL: {url}")
    print(f"Title: {title}")
    print("-" * 20)
```

Let’s break down the code:

1. **Import Libraries:** We begin by importing the `requests` library to fetch the HTML content from the URLs and `BeautifulSoup` to parse the HTML.
2. **`scrape_website_titles` Function:** This function takes a list of URLs as input and returns a dictionary containing the website titles.
3. **Error Handling:** The `try...except` block is crucial for robust scraping. It handles potential errors during the process, such as network issues (`requests.exceptions.RequestException`) and parsing errors. `response.raise_for_status()` checks if the HTTP request was successful and raises an exception for bad status codes (4xx or 5xx).
4. **Fetching the HTML:** Inside the `try` block, `requests.get(url)` fetches the HTML content from the specified URL.
5. **Creating BeautifulSoup Object:** `soup = BeautifulSoup(response.content, 'html.parser')` creates a BeautifulSoup object. The `response.content` provides the raw HTML content, and `'html.parser'` specifies the parser to use. Other parsers like ‘lxml’ (faster but requires installation) can be used.
6. **Finding the Title Tag:** `soup.find('title')` searches the parsed HTML for the `<title>` tag, which contains the website’s title.
7. **Extracting and Cleaning the Title:** If the `<title>` tag is found, `title_tag.text.strip()` extracts the text content of the tag and removes any leading or trailing whitespace.
8. **Handling Missing Titles:** If the `<title>` tag is not found, the script assigns "Title not found" to the corresponding URL in the `titles` dictionary.
9. **Returning Results**: The function returns a dictionary where each key is a URL and the value is the title of that URL.
10. **Example Usage:** An example list of URLs is defined, and the `scrape_website_titles` function is called to scrape their titles. The results are then printed to the console.

This script provides a basic framework for scraping website titles. You can modify and extend it to extract other types of data, such as headings, paragraphs, links, and images. Remember to always respect the website’s `robots.txt` file and terms of service when scraping data.

Explore the BeautifulSoup documentation to learn more about its capabilities for parsing and extracting data from websites.
