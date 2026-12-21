---
title: "How to generate QR codes dynamically with Python"
date: 2026-01-24T20:32:51-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-generate-QR-codes-dynamically-with-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-generate-QR-codes-dynamically-with-Python-1024x512.jpg"
slug: "how-to-generate-qr-codes-dynamically-with-python"
---
Dynamic QR codes, seemingly magical portals, offer a level of flexibility and data management that static QR codes simply cannot match.

Dynamic QR codes, unlike their static counterparts, redirect users to a URL that can be changed after the QR code has been generated and distributed, while the QR code itself remains the same. This capability allows for tracking, updating content, and correcting errors without reprinting physical materials – a significant advantage for marketing campaigns and data-driven applications.

To begin generating dynamic QR codes with Python, the `qrcode` and `requests` libraries are essential. The `qrcode` library facilitates QR code creation, and `requests` enables us to fetch data for dynamic redirection. Installation can be easily achieved through pip:

```bash
pip install qrcode requests
```

Now, let’s delve into a comprehensive example demonstrating dynamic QR code generation and redirection. This example uses a simple JSON endpoint for demonstrating the dynamic content change.

```python
import qrcode
import requests
import json

def generate_dynamic_qr_code(redirect_url):
    """
    Generates a dynamic QR code that redirects to a specified URL.

    Args:
        redirect_url (str): The URL to which the QR code will redirect.

    Returns:
        qrcode.image.pil.PilImage: A PIL Image object representing the QR code.
    """

    qr = qrcode.QRCode(
        version=1,
        error_correction=qrcode.constants.ERROR_CORRECT_L,
        box_size=10,
        border=4,
    )
    qr.add_data(redirect_url)
    qr.make(fit=True)

    img = qr.make_image(fill_color="black", back_color="white")
    return img

def update_dynamic_content(url, data):
    """
    Updates the content served at the dynamic URL.  For demonstration,
    we are simulating this with a requests.post to a placeholder endpoint.

    Args:
        url (str): The dynamic URL to update.
        data (dict): The data to send in the request.
    """

    try:
        response = requests.post(url, json=data)
        response.raise_for_status()  # Raise HTTPError for bad responses (4xx or 5xx)
        print(f"Successfully updated content at {url}. Response: {response.text}")
    except requests.exceptions.RequestException as e:
        print(f"Error updating content at {url}: {e}")

def main():
    """
    Main function to demonstrate dynamic QR code generation and content updating.
    """

    # 1. Define the initial redirect URL. This is what the QR code will point to.
    initial_redirect_url = "https://httpbin.org/post" # Replace with your dynamic URL

    # 2. Generate the QR code image.
    qr_image = generate_dynamic_qr_code(initial_redirect_url)

    # 3. Save the QR code image.
    qr_image.save("dynamic_qr_code.png")
    print("Dynamic QR code generated and saved as dynamic_qr_code.png")

    # 4. Simulate updating the dynamic content (example).
    update_data = {"message": "Hello from Python! Content updated."}
    update_dynamic_content(initial_redirect_url, update_data)

if __name__ == "__main__":
    main()
```

**Explanation:**

1. **`generate_dynamic_qr_code(redirect_url)`:** This function takes the target URL as input and uses the `qrcode` library to create a QR code image. The `version`, `error_correction`, `box_size`, and `border` parameters control the QR code’s complexity and appearance. The URL is encoded into the QR code.
2. **`update_dynamic_content(url, data)`:** This function simulates updating content at the URL pointed to by the QR code. It uses the `requests` library to send a POST request with the new data. This is crucial for dynamic redirection because changing the content at the target URL effectively changes what the QR code points to. The actual implementation of content updating depends on the backend server serving the URL.
3. **`main()`:** The main function orchestrates the process. It first defines the `initial_redirect_url`, then calls `generate_dynamic_qr_code` to create the QR code image and saves it as a PNG file. Finally, it simulates content updating using `update_dynamic_content`.

**Important Considerations:**

* **Dynamic URL:** The `initial_redirect_url` is the core of the dynamic QR code. It should point to a server that can handle requests and serve updated content.
* **Content Updates:** The `update_dynamic_content` function demonstrates a *simulation*. A real-world implementation would involve interacting with a database or content management system to modify the content served at the dynamic URL.
* **Shortening Services:** Consider using URL shortening services (like Bitly or TinyURL) to mask the longer, potentially complex dynamic URL and make it more user-friendly. These services often provide tracking and analytics capabilities.
* **Error Handling:** Implement robust error handling for network requests and data updates to ensure the system functions reliably.
* **Security:** If your dynamic content involves sensitive data, implement appropriate security measures (HTTPS, authentication, authorization) to protect it.

To explore the power of dynamic QR codes further, experiment with different URL shortening services and content management systems.
