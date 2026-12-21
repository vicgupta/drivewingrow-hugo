---
title: "How to create a file uploader service using Flask and Python"
date: 2026-01-24T20:32:53-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-file-uploader-service-using-Flask-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-file-uploader-service-using-Flask-and-Python-1024x512.jpg"
slug: "how-to-create-a-file-uploader-service-using-flask-and-python"
---
The ability to upload files is a cornerstone of many web applications, enabling users to share documents, images, and other data with ease. File upload services allow users to transmit files from their devices to a server for storage or processing, and Flask, a lightweight Python web framework, provides a robust and flexible platform for building such services. This post will explore how to construct a file uploader service using Flask, covering everything from basic setup to secure handling of uploaded files.

Building a file uploader service involves creating an endpoint accessible via HTTP (typically POST) where users can send files. The server receives this file, validates it (checking size, type, etc.), and then stores it in a designated location, often on the server’s file system or in cloud storage.

**Installation**

Before we begin, ensure you have Python and `pip` installed. Then, install Flask using the following command:

```bash
pip install flask
```

**Basic File Uploader Service**

Let’s start with a simple Flask application to handle file uploads. Create a file named `app.py` and add the following code:

```python
from flask import Flask, request, flash, redirect, url_for
import os

app = Flask(__name__)
app.config['UPLOAD_FOLDER'] = 'uploads'  # Directory to store uploaded files
app.secret_key = 'your_secret_key' #Important for security. Change this in production.

# Create the upload folder if it doesn't exist
if not os.path.exists(app.config['UPLOAD_FOLDER']):
    os.makedirs(app.config['UPLOAD_FOLDER'])

@app.route('/', methods=['GET', 'POST'])
def upload_file():
    if request.method == 'POST':
        if 'file' not in request.files:
            flash('No file part')
            return redirect(request.url)
        
        file = request.files['file']
        if file.filename == '':
            flash('No file selected')
            return redirect(request.url)
        
        if file:
            filename = file.filename
            file.save(os.path.join(app.config['UPLOAD_FOLDER'], filename))
            flash('File uploaded successfully!')
            return redirect(url_for('upload_file'))
    
    return '''
    <!doctype html>
    <html>
    <head>
        <title>Flask File Upload</title>
    </head>
    <body>
        <h1>Upload File</h1>
        <form method="post" enctype="multipart/form-data">
            <input type="file" name="file">
            <input type="submit" value="Upload">
        </form>
    </body>
    </html>
    '''

if __name__ == '__main__':
    app.run(debug=True)
```

In this code:

* `Flask(__name__)` initializes the Flask application.
* `app.config['UPLOAD_FOLDER']` defines the directory where uploaded files will be stored. It is crucial to configure this appropriately.
* `app.secret_key` is essential for session management and security; replace `'your_secret_key'` with a strong, randomly generated key in production environments.
* `os.makedirs(app.config['UPLOAD_FOLDER'])` ensures the upload directory exists.
* The `@app.route('/')` decorator defines the route for the upload page.
* The `upload_file()` function handles both GET and POST requests.
* For POST requests, it checks if a file was provided and if a file was selected.
* `request.files['file']` accesses the uploaded file.
* `file.save()` saves the file to the designated upload folder.
* The HTML form provides a simple interface for users to select and upload files. The `enctype="multipart/form-data"` attribute is essential for file uploads.

Run the application from your terminal:

```bash
python app.py
```

Open your browser and navigate to `http://127.0.0.1:5000/`. You should see a form that allows you to upload files.

**Enhancements: File Type and Size Validation**

The previous example lacks essential security and usability features. Let’s enhance it with file type and size validation:

```python
from flask import Flask, request, flash, redirect, url_for
import os
from werkzeug.utils import secure_filename

app = Flask(__name__)
app.config['UPLOAD_FOLDER'] = 'uploads'
app.secret_key = 'your_secret_key'

if not os.path.exists(app.config['UPLOAD_FOLDER']):
    os.makedirs(app.config['UPLOAD_FOLDER'])

app.config['ALLOWED_EXTENSIONS'] = {'txt', 'pdf', 'png', 'jpg', 'jpeg', 'gif'}
app.config['MAX_FILE_SIZE'] = 16 * 1024 * 1024  # 16MB

def allowed_file(filename):
    return '.' in filename and \
           filename.rsplit('.', 1)[1].lower() in app.config['ALLOWED_EXTENSIONS']

def check_file_size(file):
    return file.content_length <= app.config['MAX_FILE_SIZE']

@app.route('/', methods=['GET', 'POST'])
def upload_file():
    if request.method == 'POST':
        if 'file' not in request.files:
            flash('No file part')
            return redirect(request.url)
        
        file = request.files['file']
        
        if file.filename == '':
            flash('No file selected')
            return redirect(request.url)
        
        if not allowed_file(file.filename):
            flash('Invalid file type. Allowed types: ' + ', '.join(app.config['ALLOWED_EXTENSIONS']))
            return redirect(request.url)
        
        if not check_file_size(file):
            flash('File too large. Maximum size is 16MB.')
            return redirect(request.url)

        if file:
            filename = secure_filename(file.filename) #Sanitizes the filename
            file.save(os.path.join(app.config['UPLOAD_FOLDER'], filename))
            flash('File uploaded successfully!')
            return redirect(url_for('upload_file'))
    
    return '''
    <!doctype html>
    <html>
    <head>
        <title>Flask File Upload</title>
    </head>
    <body>
        <h1>Upload File</h1>
        <form method="post" enctype="multipart/form-data">
            <input type="file" name="file">
            <input type="submit" value="Upload">
        </form>
    </body>
    </html>
    '''

if __name__ == '__main__':
    app.run(debug=True)
```

Key changes:

* `ALLOWED_EXTENSIONS`: A set of allowed file extensions.
* `MAX_FILE_SIZE`: Maximum file size in bytes.
* `allowed_file()`: Checks if a file’s extension is in the allowed list.
* `check_file_size()`: Verifies that the file’s size is within the limit.
* `secure_filename()`: Sanitizes the filename to prevent potential security vulnerabilities.

**Secure File Storage and Handling**

For production environments, consider storing uploaded files outside the web server’s document root and using a more robust storage solution (e.g., cloud storage). Also, implement proper access controls and security measures to protect the files.

This example provides a foundation for building a file uploader service using Flask. Explore advanced features like progress tracking, resumable uploads, and integration with cloud storage services to create more sophisticated solutions.
