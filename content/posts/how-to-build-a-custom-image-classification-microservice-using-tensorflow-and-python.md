---
title: "How to build a custom image classification microservice using TensorFlow and Python"
date: 2026-01-24T20:32:42-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-build-a-custom-image-classification-microservice-using-TensorFlow-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-build-a-custom-image-classification-microservice-using-TensorFlow-and-Python-1024x512.jpg"
slug: "how-to-build-a-custom-image-classification-microservice-using-tensorflow-and-python"
---
Table of Contents

[Toggle](#)

* [How to build a custom image classification microservice using TensorFlow and Python](#How_to_build_a_custom_image_classification_microservice_using_TensorFlow_and_Python)
  + [Prerequisites and Installation](#Prerequisites_and_Installation)
  + [Code Implementation](#Code_Implementation)
  + [Key Considerations](#Key_Considerations)

## How to build a custom image classification microservice using TensorFlow and Python

Ever wondered how to transform a machine learning model into a readily accessible service? This post will guide you through constructing a custom image classification microservice using TensorFlow and Python, enabling you to deploy your models with ease.

Image classification microservices offer a powerful way to encapsulate machine learning models, allowing them to be accessed and utilized by various applications over a network. By containerizing a trained model and serving predictions via an API, you can decouple model training from deployment, facilitating scalability, maintainability, and independent updates.

### Prerequisites and Installation

Before we begin, ensure you have Python 3.7 or higher installed. We’ll be using TensorFlow, Flask, and NumPy. Install these using pip:

```bash
pip install tensorflow flask numpy
```

### Code Implementation

Let’s break down the creation of this microservice into manageable steps. We’ll cover model training, model saving, and the Flask API for serving predictions.

**1. Model Training (image\_classifier.py)**

This script defines a simple convolutional neural network (CNN) for image classification. For demonstration purposes, we’ll use a placeholder dataset. In a real-world scenario, you would replace this with your own trained model and dataset.

```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense
import numpy as np

# Define the model
model = Sequential([
    Conv2D(32, (3, 3), activation='relu', input_shape=(128, 128, 3)),
    MaxPooling2D((2, 2)),
    Conv2D(64, (3, 3), activation='relu'),
    MaxPooling2D((2, 2)),
    Flatten(),
    Dense(10, activation='softmax') # Assuming 10 classes
])

# Compile the model
model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])

# Generate dummy data for demonstration
num_samples = 1000
img_height = 128
img_width = 128
num_classes = 10

x_train = np.random.rand(num_samples, img_height, img_width, 3)
y_train = np.random.randint(0, num_classes, num_samples)
x_test = np.random.rand(num_samples // 5, img_height, img_width, 3)
y_test = np.random.randint(0, num_classes, num_samples // 5)

# Train the model
model.fit(x_train, y_train, epochs=2, validation_data=(x_test, y_test))

# Save the model
model.save('image_classification_model.h5')

print("Model trained and saved.")
```

**2. Microservice API (app.py)**

This script utilizes Flask to create a REST API endpoint for image classification. It loads the saved TensorFlow model and processes image data received from the client.

```python
from flask import Flask, request, jsonify
import tensorflow as tf
import numpy as np
from PIL import Image
import io

app = Flask(__name__)

# Load the saved model
model = tf.keras.models.load_model('image_classification_model.h5')

# Define the prediction endpoint
@app.route('/predict', methods=['POST'])
def predict():
    if request.method == 'POST':
        try:
            # Read the image file from the request
            image_file = request.files['image']

            # Preprocess the image
            img = Image.open(image_file).resize((128, 128))
            img_array = tf.keras.preprocessing.image.img_to_array(img)
            img_array = tf.expand_dims(img_array, 0) # Create a batch

            # Make the prediction
            predictions = model.predict(img_array)

            # Decode the predictions
            predicted_class = np.argmax(predictions[0])

            # Return the prediction as JSON
            return jsonify({'class': str(predicted_class)})

        except Exception as e:
            return jsonify({'error': str(e)})

    else:
        return jsonify({'error': 'Method not allowed'})

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

**Explanation:**

* **Model Loading:** The `tf.keras.models.load_model()` function loads the pre-trained `image_classification_model.h5` file.
* **API Endpoint (`/predict`):** This endpoint accepts POST requests containing an image file.
* **Image Preprocessing:** The code opens the image file, resizes it to 128×128 pixels, converts it to a NumPy array, and expands its dimensions to create a batch. This is crucial for compatibility with the model’s expected input shape.
* **Prediction:** The `model.predict()` function performs the image classification.
* **Decoding:** `np.argmax()` identifies the class with the highest probability.
* **JSON Response:** The predicted class is returned as a JSON object.
* **Error Handling:** A `try...except` block handles potential errors during image processing or prediction.

**3. Running the Microservice**

Execute the Flask application:

```bash
python app.py
```

This will start a development server, typically accessible at `http://localhost:5000`.

**4. Testing the API**

You can test the API using `curl` or a tool like Postman. Here’s an example using `curl`:

```bash
curl -X POST -F 'image=@/path/to/your/image.jpg' http://localhost:5000/predict
```

Replace `/path/to/your/image.jpg` with the actual path to an image file. The response will be a JSON object containing the predicted class.

### Key Considerations

* **Model Optimization:** For production environments, optimize the model for inference speed and memory usage using techniques like quantization or pruning.
* **Input Validation:** Implement robust input validation to handle malformed or invalid image requests.
* **Containerization:** Package the microservice into a Docker container for easy deployment and portability.
* **Scaling:** Use a load balancer and multiple instances to handle increased traffic.

This comprehensive example provides a solid foundation for building custom image classification microservices. Experiment with different models, datasets, and deployment strategies to tailor your service to specific requirements.

Now, explore deploying your model with Docker to enhance its scalability and resilience.
