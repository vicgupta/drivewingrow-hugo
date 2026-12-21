---
title: "How to Use Flask-Mail for Email Sending"
date: 2026-01-10T10:12:19-05:00
author: "Kay"
categories:
  - saas-boilerplate-with-python-flask
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Flask-Mail-for-Email-Sending-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Use-Flask-Mail-for-Email-Sending-1024x512.jpg"
slug: "how-to-use-flask-mail-for-email-sending"
---
Flask-Mail simplifies the process of sending emails from your [Flask](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) application, abstracting away the complexities of SMTP configuration. This library provides a clean and Pythonic interface for handling email tasks, improving developer productivity and code readability. It leverages the standard `smtplib` library under the hood, offering flexibility while streamlining the email sending process.

**Installation**

To begin, install Flask-Mail using pip:

```bash
pip install Flask-Mail
```

**Configuration and Basic Usage**

First, configure the email settings in your Flask application’s configuration. This typically includes the SMTP server address, port, username, password, and sender email address.

```python
from flask import Flask
from flask_mail import Mail, Message

app = Flask(__name__)

app.config['MAIL_SERVER'] = 'smtp.example.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = 'your_username'
app.config['MAIL_PASSWORD'] = 'your_password'
app.config['MAIL_DEFAULT_SENDER'] = 'sender@example.com'

mail = Mail(app)
```

**Sending a Simple Email**

The following code illustrates sending a basic email with a subject and body.

```python
from flask import Flask
from flask_mail import Mail, Message

app = Flask(__name__)

app.config['MAIL_SERVER'] = 'smtp.example.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = 'your_username'
app.config['MAIL_PASSWORD'] = 'your_password'
app.config['MAIL_DEFAULT_SENDER'] = 'sender@example.com'

mail = Mail(app)

def send_email(recipient, subject, body):
    msg = Message(subject, recipients=[recipient], sender=app.config['MAIL_DEFAULT_SENDER'])
    msg.body = body
    try:
        msg.send()
        print(f"Email sent successfully to {recipient}")
    except Exception as e:
        print(f"Error sending email: {e}")

if __name__ == '__main__':
    send_email('recipient@example.com', 'Hello from Flask-Mail', 'This is a test email.')
    app.run(debug=True)
```

**Sending HTML Emails**

Flask-Mail allows sending HTML formatted emails. You can use the `html` parameter of the `Message` object to set the HTML content.

```python
from flask import Flask
from flask_mail import Mail, Message

app = Flask(__name__)

app.config['MAIL_SERVER'] = 'smtp.example.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = 'your_username'
app.config['MAIL_PASSWORD'] = 'your_password'
app.config['MAIL_DEFAULT_SENDER'] = 'sender@example.com'

mail = Mail(app)

def send_html_email(recipient, subject, html_body):
    msg = Message(subject, recipients=[recipient], sender=app.config['MAIL_DEFAULT_SENDER'])
    msg.html = html_body
    try:
        msg.send()
        print(f"HTML email sent successfully to {recipient}")
    except Exception as e:
        print(f"Error sending email: {e}")

if __name__ == '__main__':
    html = """
    <html>
      <body>
        <h1>Hello!</h1>
        <p>This is an <b>HTML</b> email sent from Flask-Mail.</p>
      </body>
    </html>
    """
    send_html_email('recipient@example.com', 'HTML Email Test', html)
    app.run(debug=True)
```

**Attachments**

You can easily attach files to your emails using Flask-Mail. The `attach` method allows you to specify the filename and data of the attachment.

```python
from flask import Flask
from flask_mail import Mail, Message

app = Flask(__name__)

app.config['MAIL_SERVER'] = 'smtp.example.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = 'your_username'
app.config['MAIL_PASSWORD'] = 'your_password'
app.config['MAIL_DEFAULT_SENDER'] = 'sender@example.com'

mail = Mail(app)

def send_email_with_attachment(recipient, subject, body, filename, data):
    msg = Message(subject, recipients=[recipient], sender=app.config['MAIL_DEFAULT_SENDER'])
    msg.body = body
    msg.attach(filename, data)
    try:
        msg.send()
        print(f"Email with attachment sent successfully to {recipient}")
    except Exception as e:
        print(f"Error sending email: {e}")

if __name__ == '__main__':
    with open('example.txt', 'r') as f:
        file_data = f.read()
    send_email_with_attachment('recipient@example.com', 'Email with Attachment', 'See attached file.', 'example.txt', file_data.encode())
    app.run(debug=True)
```

**Error Handling**

Proper error handling is critical for reliable email sending. The examples above include basic `try...except` blocks to catch potential exceptions during the sending process.

**Why Flask-Mail is Effective**

Flask-Mail simplifies email integration into your Flask applications by providing an easy-to-use API. It promotes code organization and reduces the boilerplate required for email sending tasks. Furthermore, it offers flexibility to send plain text, HTML, and attachments, catering to diverse email communication needs.

Explore the documentation and experiment with different features to unlock the full potential of Flask-Mail in your projects.
