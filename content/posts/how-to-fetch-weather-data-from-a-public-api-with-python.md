---
title: "How to fetch weather data from a public API with Python"
date: 2026-01-24T20:33:01-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-fetch-weather-data-from-a-public-API-with-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-fetch-weather-data-from-a-public-API-with-Python-1024x512.jpg"
slug: "how-to-fetch-weather-data-from-a-public-api-with-python"
---
The ability to predict the weather can be incredibly useful, and surprisingly, it’s readily accessible through publicly available Application Programming Interfaces (APIs). Weather APIs offer a standardized way to request weather information, transforming raw data into a format easily digestible by programs. This post will guide you through the process of fetching weather data from a public API using Python, demonstrating the core concepts and techniques involved.

To interact with web APIs, you’ll need a library that can handle HTTP requests; the `requests` library is a popular and user-friendly choice in Python. Before we begin, ensure that the `requests` library is installed in your Python environment. If not, use pip to install it:

```bash
pip install requests
```

Let’s explore how to retrieve weather data. We will use the OpenWeatherMap API for this example, which requires you to sign up for a free account and obtain an API key.

**1. Obtaining an API Key**

* Navigate to the OpenWeatherMap website: <https://openweathermap.org/>
* Create a free account.
* After logging in, go to your profile and generate an API key. This key allows you to access their weather data.

**2. Basic Weather Data Retrieval**

The following code demonstrates how to fetch current weather data for a specified city. Replace `"YOUR_API_KEY"` with your actual API key.

```python
import requests
import json

def get_weather(city, api_key):
    """
    Fetches current weather data for a given city from OpenWeatherMap API.

    Args:
        city (str): The name of the city.
        api_key (str): Your OpenWeatherMap API key.

    Returns:
        dict: A dictionary containing weather data, or None if an error occurred.
    """
    base_url = "http://api.openweathermap.org/data/2.5/weather"
    params = {
        'q': city,
        'appid': api_key,
        'units': 'metric'  # Use metric units for Celsius
    }

    try:
        response = requests.get(base_url, params=params)
        response.raise_for_status()  # Raise an exception for bad status codes (4xx or 5xx)

        data = response.json()
        return data

    except requests.exceptions.RequestException as e:
        print(f"Error fetching data: {e}")
        return None
    except json.JSONDecodeError as e:
        print(f"Error decoding JSON: {e}")
        return None

# Example usage:
city_name = "London"
api_key = "YOUR_API_KEY" # Replace with your actual API key

weather_data = get_weather(city_name, api_key)

if weather_data:
    print(json.dumps(weather_data, indent=4)) # Print the data in a readable JSON format
else:
    print("Failed to retrieve weather data.")
```

**Explanation:**

* **Import Libraries:** The code begins by importing the `requests` and `json` libraries. `requests` is used to make the HTTP request to the API, and `json` is used to parse the JSON response.
* **`get_weather` Function:** This function encapsulates the logic for fetching weather data. It takes the city name and API key as input.
* **Base URL and Parameters:** `base_url` stores the OpenWeatherMap API endpoint for current weather data. `params` is a dictionary containing query parameters:
  + `q`: Specifies the city name.
  + `appid`: Your unique API key.
  + `units`: Sets the units for the data. We set it to ‘metric’ to retrieve temperatures in Celsius.
* **Error Handling:** The `try...except` block handles potential errors:
  + `requests.exceptions.RequestException`: Catches network-related errors (e.g., connection problems, timeouts).
  + `json.JSONDecodeError`: Catches errors that occur when trying to parse the JSON response if the API returns something unexpected.
  + `response.raise_for_status()`: This line is crucial. It checks the HTTP status code returned by the API (e.g., 200 OK, 404 Not Found, 500 Internal Server Error). If the status code indicates an error (4xx or 5xx), it raises an exception, which is then caught by the `except` block.
* **Making the Request:** `requests.get(base_url, params=params)` sends a GET request to the OpenWeatherMap API with the specified parameters.
* **Parsing the Response:** `response.json()` parses the JSON response from the API into a Python dictionary.
* **Printing the Data:** If the data retrieval is successful, `json.dumps(weather_data, indent=4)` pretty-prints the JSON data to the console, making it easier to read.
* **Example Usage:** The code demonstrates how to call the `get_weather` function with a city name and API key, and then prints the returned data or an error message.

**3. Accessing Specific Data Points**

Once you have the weather data in a dictionary format, you can access specific data points using their keys.

```python
if weather_data:
    temperature = weather_data['main']['temp']
    humidity = weather_data['main']['humidity']
    description = weather_data['weather'][0]['description']

    print(f"Temperature: {temperature}°C")
    print(f"Humidity: {humidity}%")
    print(f"Description: {description}")
```

**Explanation:**

* The code checks if `weather_data` is not `None` (meaning the API call was successful).
* It then accesses the temperature, humidity, and description from the `weather_data` dictionary. The structure of the dictionary reflects the JSON response from the API.
* `weather_data['main']['temp']` accesses the temperature.
* `weather_data['main']['humidity']` accesses the humidity.
* `weather_data['weather'][0]['description']` accesses the weather description (the first element of the `weather` list).

**4. Advanced Usage: Handling Different Weather Conditions**

APIs often return detailed information about weather conditions. You can extend the code to handle different conditions and provide more informative output.

```python
if weather_data:
    if weather_data['weather']:
        condition = weather_data['weather'][0]['description'].lower()
        if "rain" in condition:
            print("It's raining!")
        elif "cloud" in condition:
            print("It's cloudy.")
        elif "clear" in condition:
            print("It's sunny!")
        else:
            print("The weather is:", condition)
    else:
        print("No weather information available.")
```

**Explanation:**

* The code checks if the `weather` list is not empty.
* It extracts the weather description and converts it to lowercase.
* It uses `if/elif/else` statements to provide specific messages based on the weather conditions.

By incorporating error handling and specific data point access, you can build robust and informative weather applications.

Experiment with different cities and API parameters to explore the full capabilities of the OpenWeatherMap API and similar weather APIs.
