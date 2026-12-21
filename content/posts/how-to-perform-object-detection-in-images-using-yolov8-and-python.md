---
title: "How to perform object detection in images using YOLOv8 and Python"
date: 2026-01-24T20:32:44-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-object-detection-in-images-using-YOLOv8-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-perform-object-detection-in-images-using-YOLOv8-and-Python-1024x512.jpg"
slug: "how-to-perform-object-detection-in-images-using-yolov8-and-python"
---
Object detection, a cornerstone of computer vision, allows machines to not only identify objects within an image but also locate them with bounding boxes – and with YOLOv8 and Python, this capability is more accessible than ever. Object detection is the process of identifying and localizing multiple objects within an image or video, assigning them class labels and bounding boxes. This technology powers a wide range of applications, from autonomous vehicles to security systems, and YOLOv8 represents a significant advancement in its efficiency and accuracy.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Code Implementation](#Code_Implementation)
* [Understanding Results](#Understanding_Results)
* [Model Selection](#Model_Selection)

### Installation

Before we begin, ensure you have Python 3.7 or higher installed. We will utilize `pip`, the Python package installer, to install the necessary libraries. Open your terminal or command prompt and execute the following commands:

```bash
pip install torch torchvision torchaudio
pip install ultralytics
```

`torch` is PyTorch, a popular deep learning framework. `torchvision` provides datasets and image transformation tools for PyTorch. `ultralytics` is the library housing the YOLOv8 implementation. The installation process might take a few minutes depending on your internet connection and system configuration.

### Code Implementation

Let’s dive into the code. The following script demonstrates how to perform object detection on an image using YOLOv8.

```python
from ultralytics import YOLO
import cv2

# Load the YOLOv8 model
# The 'yolov8n.pt' is a small, fast model.  Consider 'yolov8s.pt', 'yolov8m.pt', 'yolov8l.pt', or 'yolov8x.pt' for higher accuracy but slower performance.
model = YOLO('yolov8n.pt')

# Define the image path
image_path = 'path/to/your/image.jpg' # Replace with the actual path to your image

# Read the image using OpenCV
image = cv2.imread(image_path)

# Check if the image was loaded successfully
if image is None:
    print(f"Error: Could not read image at {image_path}")
    exit()

# Perform inference on the image
# 'predict' returns a list of results, one for each detected object.
results = model.predict(image)

# Process the results
for result in results:
    boxes = result.boxes  # Boxes object for bounding boxes
    # Iterate through each detected object
    for box in boxes:
        # Extract bounding box coordinates
        x1, y1, x2, y2 = box.xyxy[0]
        x1, y1, x2, y2 = int(x1), int(y1), int(x2), int(y2)  # Convert to integers

        # Extract confidence score
        confidence = box.conf[0]

        # Extract class ID
        class_id = int(box.cls[0])

        # Get class name
        class_name = model.names[class_id]

        # Draw bounding box and label on the image
        label = f"{class_name} {confidence:.2f}"
        cv2.rectangle(image, (x1, y1), (x2, y2), (0, 255, 0), 2)  # Green rectangle
        cv2.putText(image, label, (x1, y1 - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)

# Display the image with detections
cv2.imshow('YOLOv8 Object Detection', image)
cv2.waitKey(0)
cv2.destroyAllWindows()

# Optional: Save the image with detections
output_path = 'path/to/your/output/image.jpg' # Replace with your desired output path
cv2.imwrite(output_path, image)
```

**Explanation:**

1. **Import Libraries:** We import the necessary libraries: `ultralytics` for YOLOv8 and `cv2` (OpenCV) for image processing.
2. **Load the Model:** The `YOLO('yolov8n.pt')` line loads the pre-trained YOLOv8 model. The `.pt` file contains the trained weights. The `n` in `yolov8n.pt` signifies a nano model – a smaller model optimized for speed. Larger models (s, m, l, x) offer higher accuracy at the cost of speed.
3. **Read the Image:** The `cv2.imread()` function reads the image from the specified path. Error handling is included to check if the image was loaded correctly.
4. **Perform Inference:** `model.predict(image)` runs the object detection algorithm on the image. The `predict` function returns a `Results` object.
5. **Process Results:** The code iterates through the `results` to extract information about each detected object:
   * `box.xyxy[0]` provides the bounding box coordinates (x1, y1, x2, y2). `xyxy` represents the top-left and bottom-right corner coordinates of the bounding box.
   * `box.conf[0]` gives the confidence score, indicating the model’s certainty about the detection.
   * `box.cls[0]` provides the class ID, which maps to a specific object category (e.g., person, car, dog).
   * `model.names[class_id]` retrieves the human-readable name of the detected class.
6. **Draw Bounding Boxes and Labels:** `cv2.rectangle()` draws a green rectangle around each detected object, and `cv2.putText()` adds a label above the bounding box showing the class name and confidence score.
7. **Display and Save:** The `cv2.imshow()` function displays the image with the detections in a window. `cv2.waitKey(0)` waits for a key press before closing the window. `cv2.imwrite()` saves the modified image to the specified output path.

### Understanding Results

The `Results` object returned by `model.predict()` contains a wealth of information. Besides `boxes`, it also includes:

* `masks`: Segmentation masks, if the model is trained for segmentation.
* `probs`: Class probabilities for each detected object.
* `labels`: The predicted class labels.
* `segments`: Segmentation masks for each object.

### Model Selection

YOLOv8 offers several model sizes: `yolov8n.pt`, `yolov8s.pt`, `yolov8m.pt`, `yolov8l.pt`, and `yolov8x.pt`. The `n` model is the smallest and fastest, suitable for resource-constrained devices or real-time applications where speed is paramount. The `x` model is the largest and most accurate, but it requires more computational resources. Choose the model that best suits your application’s requirements for speed and accuracy.

Experiment with different images and model sizes to optimize performance for your specific use case.
