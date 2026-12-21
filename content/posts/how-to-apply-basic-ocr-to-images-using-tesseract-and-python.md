---
title: "How to apply basic OCR to images using Tesseract and Python"
date: 2026-01-24T20:32:52-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-apply-basic-OCR-to-images-using-Tesseract-and-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-apply-basic-OCR-to-images-using-Tesseract-and-Python-1024x512.jpg"
slug: "how-to-apply-basic-ocr-to-images-using-tesseract-and-python"
---
Optical Character Recognition (OCR) allows computers to "read" text from images, transforming visual data into machine-readable text. This process unlocks a world of possibilities, from automating data entry to making scanned documents searchable.

OCR fundamentally involves analyzing an image, identifying characters, and then converting those characters into text based on learned patterns. This is a crucial task in many applications, including document digitization, automated form processing, and accessibility solutions.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Basic OCR Implementation](#Basic_OCR_Implementation)
* [Advanced OCR Configuration](#Advanced_OCR_Configuration)
* [Image Preprocessing](#Image_Preprocessing)
* [Handling Specific Characters and Languages](#Handling_Specific_Characters_and_Languages)

### Installation

Before we begin, ensure you have Python installed (version 3.6 or higher is recommended). We will need to install the `pytesseract` library (a Python wrapper for Tesseract OCR) and the Pillow library (for image manipulation). Tesseract OCR engine itself needs to be installed separately, as `pytesseract` is just a wrapper.

**Using pip:**

```bash
pip install pytesseract pillow
```

**Installing Tesseract OCR Engine:**

* **Windows:** Download the installer from <https://digi.bib.uni-mannheim.de/tesseract/>. During installation, make sure to add Tesseract to your PATH environment variable.
* **macOS:** You can use Homebrew: `brew install tesseract`
* **Linux (Debian/Ubuntu):** `sudo apt-get install tesseract-ocr`
* **Linux (Fedora/CentOS):** `sudo yum install tesseract`

### Basic OCR Implementation

Let’s explore a straightforward example of using Tesseract and Python to extract text from an image. We’ll start with a simple image and then gradually build upon the code to handle more complex scenarios.

```python
from PIL import Image
import pytesseract

# Define the path to the Tesseract executable (if not in your system's PATH)
# pytesseract.pytesseract.tesseract_cmd = r'<full_path_to_your_tesseract_executable>'

# Load the image
image_path = 'image.png'  # Replace with your image file
try:
    img = Image.open(image_path)
except FileNotFoundError:
    print(f"Error: Image file not found at {image_path}")
    exit()
except Exception as e:
    print(f"Error opening image: {e}")
    exit()

# Perform OCR on the image
try:
    text = pytesseract.image_to_string(img)
    print(text)
except Exception as e:
    print(f"OCR processing failed: {e}")
    exit()
```

In this code:

1. We import the necessary libraries: `PIL` (Pillow) for image handling and `pytesseract` for OCR.
2. We define the path to the Tesseract executable. This is only necessary if Tesseract is not in your system’s PATH. Remove the comment and replace `<full_path_to_your_tesseract_executable>` with the correct path.
3. We load the image using `Image.open()`. Error handling is included to deal with missing or corrupted image files.
4. We perform OCR using `pytesseract.image_to_string()`. This function takes the image as input and returns the extracted text as a string. Error handling is also included here.
5. We print the extracted text.

### Advanced OCR Configuration

The basic example above works well for clean, clear images. However, real-world images often contain noise, skew, or varying fonts, requiring more sophisticated configuration. `pytesseract` allows us to pass configuration options directly to the Tesseract engine.

```python
from PIL import Image
import pytesseract

# Define the path to the Tesseract executable (if not in your system's PATH)
# pytesseract.pytesseract.tesseract_cmd = r'<full_path_to_your_tesseract_executable>'

# Load the image
image_path = 'image.png'
img = Image.open(image_path)

# Define configuration options
config = r'--oem 3 --psm 6' #OEM 3 enables LSTM engine, PSM 6 assumes a single uniform block of text.

# Perform OCR with configuration
try:
    text = pytesseract.image_to_string(img, config=config)
    print(text)
except Exception as e:
    print(f"OCR processing failed: {e}")
    exit()
```

Let’s break down the `config` string:

* `--oem 3`: This option specifies the OCR Engine Mode. `3` enables the LSTM neural net engine, which generally provides more accurate results compared to the legacy engines. Other values are:
  + `0`: Legacy engine only.
  + `1`: Neural nets LSTM engine only.
  + `2`: Tesseract + LSTM engine.
  + `3`: Default, based on what is available.
* `--psm 6`: This option defines the Page Segmentation Mode. `6` assumes a single uniform block of text. Other useful values:
  + `0`: Orientation and script detection (OSD) only.
  + `1`: Automatic page segmentation with OSD.
  + `3`: Fully automatic page segmentation, but no OSD (default).
  + `4`: Assume a single column of text of variable sizes.
  + `7`: Treat the image as a single text line.
  + `8`: Treat the image as a single word.
  + `9`: Treat the image as a single character.
  + `10`: Treat the image as a single element of a line.
  + `11`: Sparse text. Find as much text as possible in no particular order.
  + `12`: Sparse text with OSD.

### Image Preprocessing

Often, image preprocessing can significantly improve OCR accuracy. Common preprocessing steps include:

* **Grayscaling:** Convert the image to grayscale.
* **Thresholding:** Convert the image to black and white.
* **Denoising:** Remove noise from the image.
* **Deskewing:** Rotate the image to correct for skew.

Here’s an example demonstrating grayscaling and thresholding:

```python
from PIL import Image, ImageOps
import pytesseract

# Define the path to the Tesseract executable (if not in your system's PATH)
# pytesseract.pytesseract.tesseract_cmd = r'<full_path_to_your_tesseract_executable>'

# Load the image
image_path = 'image.png'
img = Image.open(image_path)

# Convert to grayscale
img = ImageOps.grayscale(img)

# Apply thresholding
img = img.point(lambda x: 0 if x < 128 else 255, '1') # Simple threshold

# Perform OCR
try:
    text = pytesseract.image_to_string(img)
    print(text)
except Exception as e:
    print(f"OCR processing failed: {e}")
    exit()
```

The `ImageOps.grayscale()` function converts the image to grayscale, and the `.point()` method performs a simple thresholding operation. The lambda function sets pixels with a value less than 128 to black (0) and pixels with a value greater than or equal to 128 to white (255). Adaptive thresholding techniques are available in Pillow for more robust thresholding.

### Handling Specific Characters and Languages

Tesseract supports a variety of languages and can be configured to recognize specific characters. This is useful when dealing with images containing non-English text or unusual symbols.

```python
from PIL import Image
import pytesseract

# Define the path to the Tesseract executable (if not in your system's PATH)
# pytesseract.pytesseract.tesseract_cmd = r'<full_path_to_your_tesseract_executable>'

# Load the image
image_path = 'image.png'
img = Image.open(image_path)

# Specify language and character whitelist
try:
    text = pytesseract.image_to_string(img, lang='fra', config='--psm 6') # French language
    print(text)
except Exception as e:
    print(f"OCR processing failed: {e}")
    exit()
```

Here, we use the `lang` parameter to specify the language as French (`fra`). The `--psm 6` configuration is also used for consistency. You can find a full list of supported languages in the Tesseract documentation.

Explore the vast potential of OCR by experimenting with different configurations and preprocessing techniques.
