---
title: "How to create a WebSocket server for real-time chat with FastAPI and Python"
date: 2026-01-24T20:32:52-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-WebSocket-server-for-real-time-chat-with-FastAPI-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-WebSocket-server-for-real-time-chat-with-FastAPI-and-Python-1024x512.jpg"
slug: "how-to-create-a-websocket-server-for-real-time-chat-with-fastapi-and-python"
---
FastAPI provides a surprisingly elegant way to build real-time applications, and combining it with WebSockets unlocks a powerful potential for interactive experiences.

WebSockets establish a persistent, bi-directional communication channel between a client and a server, enabling real-time data transfer without the overhead of repeated HTTP requests. This contrasts with traditional HTTP, which is request-response based, making WebSockets ideal for applications like chat, live dashboards, and collaborative editing.

**Installation**

Before we begin, ensure you have the necessary libraries installed. You’ll need FastAPI, Uvicorn (an ASGI server), and Websockets. Use pip to install them:

```bash
pip install fastapi uvicorn websockets
```

**Basic WebSocket Server with FastAPI**

Let’s start with a foundational WebSocket server using FastAPI. This example will demonstrate the basic structure for handling connections and sending messages.

```python
from fastapi import FastAPI
from fastapi.websockets import WebSocket

app = FastAPI()

@app.websocket("/chat")
async def chat_endpoint(websocket: WebSocket):
    """
    WebSocket endpoint for a simple chat application.
    Handles incoming messages and broadcasts them to all connected clients.
    """
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive()
            await websocket.send_text(f"Received: {data}") # Echo the message back to the client
    except Exception as e:
        print(f"WebSocket connection closed with error: {e}")
    finally:
        await websocket.close()
```

In this code:

* `from fastapi import FastAPI, WebSocket`: Imports necessary modules from FastAPI.
* `app = FastAPI()`: Initializes the FastAPI application.
* `@app.websocket("/chat")`: This decorator defines a WebSocket endpoint at the `/chat` path. Any WebSocket connection attempts to this path will be routed to the `chat_endpoint` function.
* `async def chat_endpoint(websocket: WebSocket)`: Defines the asynchronous function that handles the WebSocket connection. The `websocket: WebSocket` argument provides an object representing the WebSocket connection.
* `await websocket.accept()`: This is crucial. It acknowledges the WebSocket handshake and establishes the connection. Without this, the connection will fail.
* `while True`: Creates an infinite loop to continuously receive and process messages.
* `data = await websocket.receive()`: Awaits and receives data from the WebSocket. This is a blocking operation until data is received.
* `await websocket.send_text(f"Received: {data}")`: Sends a text message back to the client. This is a basic echo to confirm message reception. The `f-string` formatting is used to prepend "Received:" to the received message.
* `try...except...finally`: Includes error handling. The `try` block handles the main logic. The `except` block catches any exceptions that might occur during the connection or message processing. The `finally` block ensures that the WebSocket connection is closed gracefully, regardless of whether an exception occurred. This is important for resource management.
* `await websocket.close()`: Closes the WebSocket connection when the loop exits (due to an error or the client disconnecting).

To run this server, save the code as `main.py` and execute the following command in your terminal:

```bash
uvicorn main:app --reload
```

The `--reload` flag enables automatic reloading of the server on code changes, which is helpful during development. You can then connect to the WebSocket endpoint using a WebSocket client (e.g., a browser-based client or a tool like `wscat`).

**Broadcasting Messages to Multiple Clients**

The previous example only echoed messages back to the client that sent them. To create a true chat application, you need to broadcast messages to all connected clients. Here’s how to modify the server to achieve this:

```python
from fastapi import FastAPI
from fastapi.websockets import WebSocket
import asyncio

app = FastAPI()

connected_clients = set()

@app.websocket("/chat")
async def chat_endpoint(websocket: WebSocket):
    """
    WebSocket endpoint for a chat application that broadcasts messages to all connected clients.
    """
    connected_clients.add(websocket)
    try:
        while True:
            data = await websocket.receive()
            await broadcast(data, websocket)  # Broadcast the message
    except Exception as e:
        print(f"WebSocket connection closed with error: {e}")
    finally:
        connected_clients.remove(websocket)
        await websocket.close()

async def broadcast(message: str, sender: WebSocket):
    """
    Broadcasts a message to all connected WebSocket clients except the sender.
    """
    for client in connected_clients:
        if client != sender:
            try:
                await client.send_text(f"[{sender.url}]: {message}") # Include sender's URL in the message
            except Exception as e:
                print(f"Error broadcasting message: {e}")
```

Key changes:

* `connected_clients = set()`: A set is used to store references to all currently connected WebSocket clients. Sets provide efficient membership checking (adding and removing clients).
* `connected_clients.add(websocket)`: When a new client connects, its WebSocket object is added to the `connected_clients` set.
* `await broadcast(data, websocket)`: The received message is passed to the `broadcast` function along with the sending client.
* `connected_clients.remove(websocket)`: When a client disconnects, its WebSocket object is removed from the `connected_clients` set.
* `async def broadcast(message: str, sender: WebSocket)`: This asynchronous function iterates through the `connected_clients` set and sends the message to each client *except* the sender. The sender’s URL is included in the message to identify who sent it.
* `client != sender`: Prevents the sender from receiving their own message. This avoids unnecessary duplication.
* The broadcasting process is wrapped in a `try...except` block within the `broadcast` function to handle potential errors during message sending to individual clients.

**Example Client-Side JavaScript (Browser)**

Here’s a simple HTML/JavaScript example to connect to and interact with the WebSocket server:

```html
<!DOCTYPE html>
<html>
<head>
    <title>FastAPI WebSocket Chat</title>
</head>
<body>
    <h1>FastAPI WebSocket Chat</h1>
    <input type="text" id="messageInput" placeholder="Enter your message">
    <button onclick="sendMessage()">Send</button>
    <div id="chatLog"></div>

    <script>
        const websocket = new WebSocket("ws://localhost:8000/chat"); // Adjust URL if needed

        websocket.onopen = () => {
            console.log("Connected to WebSocket");
        };

        websocket.onmessage = (event) => {
            const chatLog = document.getElementById("chatLog");
            const message = document.createElement("p");
            message.textContent = event.data;
            chatLog.appendChild(message);
            chatLog.scrollTop = chatLog.scrollHeight; // Auto-scroll to the bottom
        };

        websocket.onclose = () => {
            console.log("Disconnected from WebSocket");
        };

        websocket.onerror = (error) => {
            console.error("WebSocket error:", error);
        };

        function sendMessage() {
            const messageInput = document.getElementById("messageInput");
            const message = messageInput.value;
            websocket.send(message);
            messageInput.value = "";
        }
    </script>
</body>
</html>
```

**Explanation of Client-Side Code:**

* `const websocket = new WebSocket("ws://localhost:8000/chat");`: Creates a new WebSocket object, connecting to the server endpoint.
* `websocket.onopen`: Handles the `open` event, which is triggered when the WebSocket connection is successfully established.
* `websocket.onmessage`: Handles the `message` event, which is triggered when a message is received from the server. The received message is displayed in the `chatLog` div.
* `websocket.onclose`: Handles the `close` event, which is triggered when the WebSocket connection is closed.
* `websocket.onerror`: Handles the `error` event, which is triggered if an error occurs during the WebSocket connection.
* `sendMessage()`: Sends a message to the server. It retrieves the message from the input field, sends it using `websocket.send()`, and clears the input field.

**Further Considerations**

* **Authentication:** Implement authentication to secure your WebSocket endpoint.
* **Error Handling:** Add more robust error handling on both the server and client sides.
* **Message Serialization:** Consider using a more structured message format (e.g., JSON) for complex data.
* **Scaling:** For high-traffic applications, explore technologies like Redis or message queues to handle broadcasting efficiently.
* **Connection Management**: Implement connection timeouts and heartbeats to gracefully handle inactive clients.

Explore FastAPI’s WebSocket capabilities to build interactive and responsive applications.
