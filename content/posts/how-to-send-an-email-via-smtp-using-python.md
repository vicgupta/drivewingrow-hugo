---
title: "How to send an email via SMTP using Python"
date: 2026-01-24T20:33:00-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-send-an-email-via-SMTP-using-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-send-an-email-via-SMTP-using-Python-1024x512.jpg"
slug: "how-to-send-an-email-via-smtp-using-python"
---
Sending emails programmatically is a crucial skill for developers, enabling automated notifications, reports, and more, but have you ever wondered how to bypass traditional email clients and send directly through a mail server? SMTP (Simple Mail Transfer Protocol) is the standard protocol used to transmit emails between servers, and Python provides robust libraries to facilitate this process. This post will guide you through the process of sending emails via SMTP using Python, covering everything from setup to error handling.

The SMTP protocol facilitates the transfer of email messages between mail servers, allowing you to directly interact with a mail server to send emails instead of relying on a local email client. By understanding and implementing SMTP in Python, you gain greater control over email sending processes, enabling automation and integration with other applications.

To begin, you’ll need the `smtplib` library, which is typically included in standard Python installations. If, for some reason, it’s missing, you can install it using pip:

```bash
pip install smtplib
```

Here’s a comprehensive example demonstrating how to send an email using Python’s `smtplib` library:

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Email details
sender_email = "your_email@example.com"  # Replace with your email address
sender_password = "your_password"  # Replace with your email password or App Password
receiver_email = "recipient_email@example.com"  # Replace with the recipient's email address
subject = "Python SMTP Email"
body = "This is the email body sent via Python and SMTP."

# Create a MIMEText object for the email body
message = MIMEText(body)

# Create a MIMEMultipart object to hold the email
msg = MIMEMultipart()
msg['From'] = sender_email
msg['To'] = receiver_email
msg['Subject'] = subject

# Attach the email body to the MIMEMultipart object
msg.attach(message)

try:
    # Connect to the SMTP server
    # Replace 'smtp.gmail.com' and port with your mail server's details.
    # For Gmail, you often need to enable "Less secure app access" or use an App Password.
    with smtplib.SMTP('smtp.gmail.com', 587) as server: #Use port 465 for SSL
        # Start TLS encryption (if available)
        server.starttls()

        # Login to the email server
        server.login(sender_email, sender_password)

        # Send the email
        server.sendmail(sender_email, receiver_email, msg.as_string())
    print("Email sent successfully!")

except smtplib.SMTPAuthenticationError as e:
    print(f"Authentication error: {e}")
    print("Please check your email and password, or ensure you've enabled 'Less secure app access' or using an App Password.")
except smtplib.SMTPException as e:
    print(f"SMTP error: {e}")
except Exception as e:
    print(f"An unexpected error occurred: {e}")
```

Key improvements and explanations:

* **Clearer Variable Names:** Uses more descriptive variable names (e.g., `sender_email`, `receiver_email`).
* **MIME Handling:** Uses `MIMEText` and `MIMEMultipart` for proper email formatting. This allows for more complex email structures (e.g., HTML content, attachments – which are not included in this example but can be readily added).
* **`with` Statement:** Uses a `with` statement to ensure the SMTP connection is properly closed, even if errors occur. This is a best practice for resource management.
* **TLS Encryption:** Includes `server.starttls()` to enable TLS encryption, which is essential for security. This protects your email credentials during transmission. Note the alternative port 465 for SSL.
* **Authentication Error Handling:** Explicitly catches `smtplib.SMTPAuthenticationError` and provides a helpful error message, guiding the user to check their credentials or enable "Less secure app access" (if using Gmail).
* **General Exception Handling:** Includes a broader `except Exception as e:` to catch any unforeseen errors during the email sending process.
* **Comments and Documentation:** Added detailed comments to explain each step of the process.
* **Gmail Specific Notes:** Included specific notes about Gmail’s security requirements ("Less secure app access" or App Passwords). This is a common point of confusion for users.
* **Port Configuration:** Clarified the commonly used ports (587 for TLS and 465 for SSL).

**Explanation of Code Sections:**

1. **Import Necessary Modules:**

   * `smtplib`: Provides the SMTP client functionalities.
   * `email.mime.text`: Used to create the email body as a text message.
   * `email.mime.multipart`: Used to create a container for different parts of the email (headers, body, attachments, etc.).
2. **Email Details:**

   * `sender_email`: Your email address. This is where the email will appear to be coming from.
   * `sender_password`: Your email password. **Important:** For services like Gmail, you may need to generate an "App Password" instead of using your regular password due to security restrictions.
   * `receiver_email`: The email address of the recipient.
   * `subject`: The subject line of the email.
   * `body`: The main text content of the email.
3. **Create MIME Objects:**

   * `message = MIMEText(body)`: Creates a MIMEText object containing the email body. This prepares the text content for inclusion in the email.
   * `msg = MIMEMultipart()`: Creates a MIMEMultipart object to act as a container for the email’s different parts (headers, body, attachments – if any).
   * `msg['From'] = sender_email`: Sets the "From" header of the email.
   * `msg['To'] = receiver_email`: Sets the "To" header of the email.
   * `msg['Subject'] = subject`: Sets the subject line of the email.
   * `msg.attach(message)`: Attaches the MIMEText object (containing the body) to the MIMEMultipart object.
4. **SMTP Connection and Authentication:**

   * `with smtplib.SMTP('smtp.gmail.com', 587) as server:`: Establishes a connection to the SMTP server. The `with` statement ensures the connection is closed properly afterward. Replace `'smtp.gmail.com'` and `587` with the correct server address and port for your email provider.
   * `server.starttls()`: Initiates TLS (Transport Layer Security) encryption. This protects the email contents during transmission. This is crucial for security.
   * `server.login(sender_email, sender_password)`: Authenticates with the SMTP server using your email address and password (or App Password).
5. **Sending the Email:**

   * `server.sendmail(sender_email, receiver_email, msg.as_string())`: Sends the email. `msg.as_string()` converts the MIMEMultipart object into a string that can be transmitted.
6. **Error Handling:**

   * `try...except` blocks are used to handle potential errors during the email sending process. Specific exceptions like `smtplib.SMTPAuthenticationError` and `smtplib.SMTPException` are caught to provide more informative error messages. A general `Exception` block catches any other unexpected errors.

Remember to replace the placeholder values for email addresses, passwords, and server details with your actual information.

Experiment with sending emails programmatically to automate tasks and enhance your applications.
