---
title: "How to build a real-time stock price monitor using WebSockets and Python"
date: 2026-01-24T20:32:48-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-build-a-real-time-stock-price-monitor-using-WebSockets-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-build-a-real-time-stock-price-monitor-using-WebSockets-and-Python-1024x512.jpg"
slug: "how-to-build-a-real-time-stock-price-monitor-using-websockets-and-python"
---
The allure of tracking stock prices in real-time can transform casual investors into informed, proactive traders. Real-time stock price monitoring involves establishing a persistent connection between a client application and a data source to receive immediate updates on stock prices without repeatedly querying a server. This approach significantly reduces latency and resource consumption compared to traditional polling methods.

**Installation**

Before we begin, ensure you have Python 3.7 or higher installed. We’ll utilize several libraries, so let’s install them using pip:

```bash
pip install websocket-client aiohttp
```

**Code Implementation**

Let’s outline the creation of a real-time stock price monitor using WebSockets and Python. We will cover both the client-side (receiving data) and the server-side (simulating a data feed, which in a real-world scenario would connect to a stock market data API). For simplicity, the server will generate mock data.

**1. WebSocket Server (Simulating Stock Data Feed)**

```python
import asyncio
import websockets
import json
import random

async def send_stock_data(websocket, path):
    while True:
        # Simulate stock price changes
        ticker = "AAPL"  # Example ticker
        price = round(random.uniform(150, 170), 2) # Simulate price between 150 and 170
        data = {"ticker": ticker, "price": price}
        message = json.dumps(data)
        await websocket.send(message)
        print(f"Sent: {message}")
        await asyncio.sleep(1) # Send data every 1 second

async def main():
    server = await websockets.serve(send_stock_data, "localhost", 8765)
    print("WebSocket server started at ws://localhost:8765")
    await server.wait_closed()

if __name__ == "__main__":
    asyncio.run(main())
```

*Explanation:*

* `send_stock_data(websocket, path)`: This function handles each WebSocket connection. It continuously generates mock stock data (ticker "AAPL" with a random price) and sends it to the client as a JSON string. `asyncio.sleep(1)` pauses the execution for 1 second to simulate a data refresh interval.
* `websockets.serve(send_stock_data, "localhost", 8765)`: This creates a WebSocket server, binding it to localhost on port 8765. The `send_stock_data` function is the handler for incoming WebSocket connections.
* `asyncio.run(main())`: This starts the asynchronous event loop and runs the `main` function.

**2. WebSocket Client (Receiving and Displaying Stock Data)**

```python
import asyncio
import websockets
import json

async def receive_stock_data(uri):
    async with websockets.connect(uri) as websocket:
        try:
            while True:
                message = await websocket.recv()
                data = json.loads(message)
                print(f"Received: {data}")
                # Here you would typically update a UI element with the received data
                # For example, update a label in a GUI framework like Tkinter or PyQt.
        except websockets.exceptions.ConnectionClosedError as e:
            print(f"Connection closed: {e}")
        except Exception as e:
            print(f"An error occurred: {e}")

async def main():
    uri = "ws://localhost:8765"
    await receive_stock_data(uri)

if __name__ == "__main__":
    asyncio.run(main())
```

*Explanation:*

* `receive_stock_data(uri)`: This function establishes a connection to the WebSocket server at the specified URI. It then enters a loop to continuously receive messages from the server. Each received message is parsed as JSON, and the data is printed to the console.
* `websocket.recv()`: This awaits a message from the WebSocket connection.
* `json.loads(message)`: This parses the JSON string into a Python dictionary.
* Error Handling: The `try...except` block handles potential connection errors (`websockets.exceptions.ConnectionClosedError`) and other exceptions.
* `asyncio.run(main())`: This starts the asynchronous event loop and runs the `main` function.

**Running the Code**

1. **Start the Server:** Run the server script first: `python your_server_script_name.py`
2. **Start the Client:** Then, run the client script in a separate terminal: `python your_client_script_name.py`

The client will connect to the server, and you’ll see the simulated stock data (AAPL price) being printed in the client’s console every second.

**Important Considerations:**

* **Real-World Data:** In a production environment, replace the mock data generation with a connection to a real-time stock market data API (e.g., IEX Cloud, Alpha Vantage). These APIs often require authentication and may have rate limits.
* **Error Handling:** Implement robust error handling to gracefully manage connection errors, API errors, and data parsing issues.
* **UI Integration:** Integrate the received data into a user interface (e.g., using Tkinter, PyQt, or a web framework like Flask or Django) to visually display the stock prices. The comments in the client code highlight this area.
* **Data Persistence:** Consider storing historical data for analysis and charting purposes.
* **Scalability:** For high-volume data streams, explore more scalable WebSocket server implementations (e.g., using libraries like `websockets[asyncio]` with a more sophisticated event loop or a dedicated message queue).

Explore the power of real-time data by building your own trading application.
