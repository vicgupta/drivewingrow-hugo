---
title: "How to create a simple text-to-speech converter using Python"
date: 2026-01-24T20:33:00-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-simple-text-to-speech-converter-using-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-simple-text-to-speech-converter-using-Python-1024x512.jpg"
slug: "how-to-create-a-simple-text-to-speech-converter-using-python"
---
Ever wondered how to transform written words into audible speech using just a few lines of code? Text-to-speech (TTS) technology converts text into synthetic speech, making digital content accessible to a wider audience and offering convenience in various applications. This process involves analyzing the text, breaking it down into phonemes, and then generating audio waveforms that mimic human speech.

To embark on this journey, we’ll leverage the `gTTS` (Google Text-to-Speech) library in Python, known for its ease of use and reliance on Google’s robust TTS engine. Before we begin, ensure you have Python installed on your system (version 3.6 or higher is recommended).

**Installation**

You can easily install the `gTTS` library using pip, the Python package installer. Open your terminal or command prompt and execute the following command:

```bash
pip install gTTS
```

**Code Implementation**

Let’s now delve into the code. The following script demonstrates how to convert a simple text string into speech and save it as an audio file.

```python
from gtts import gTTS
import os

def text_to_speech(text, output_filename="output.mp3", lang="en"):
    """
    Converts the given text into speech and saves it as an MP3 file.

    Args:
        text (str): The text to be converted to speech.
        output_filename (str, optional): The name of the output MP3 file. Defaults to "output.mp3".
        lang (str, optional): The language code for the speech synthesis. Defaults to "en" (English).
                              Refer to gTTS documentation for supported language codes.
    """
    try:
        # Create a gTTS object
        tts = gTTS(text=text, lang=lang, slow=False) # slow=False for normal speed

        # Save the speech as an MP3 file
        tts.save(output_filename)

        print(f"Successfully converted text to speech and saved as {output_filename}")

        # Play the audio file (optional - platform dependent)
        os.system(f"start {output_filename}") # Windows
        # os.system(f"mpg321 {output_filename}") # Linux - requires mpg321
        # os.system(f"afplay {output_filename}") # macOS - requires afplay

    except Exception as e:
        print(f"An error occurred: {e}")

def main():
    """
    Main function to demonstrate the text-to-speech conversion.
    """
    sample_text = "Hello, world! This is a demonstration of text-to-speech conversion using Python and gTTS."
    output_file = "sample_speech.mp3"
    language = "en"  # You can change this to other supported languages like 'es' for Spanish, 'fr' for French, etc.

    text_to_speech(sample_text, output_file, language)

if __name__ == "__main__":
    main()
```

**Explanation**

1. **Import necessary libraries:**

   * `gtts`: This is the core library for interacting with the Google Text-to-Speech API.
   * `os`: This library provides functions for interacting with the operating system, specifically used here to play the generated audio file.
2. **`text_to_speech` Function:**

   * Takes the text to be converted (`text`), the desired output filename (`output_filename`), and the language code (`lang`) as input.
   * Creates a `gTTS` object using the provided text, language, and speed settings. `slow=False` indicates a normal reading speed. `slow=True` will produce a slower speech.
   * Saves the generated speech as an MP3 file using the `save()` method.
   * Includes error handling using a `try...except` block to gracefully catch and report any exceptions that may occur during the process.
   * Attempts to play the audio file using an operating system-specific command. This part is optional and might require additional software (like `mpg321` on Linux or `afplay` on macOS) to be installed.
3. **`main` Function:**

   * Defines a sample text string.
   * Sets the desired output filename and language.
   * Calls the `text_to_speech` function to perform the conversion.
4. **`if __name__ == "__main__":` Block:**

   * This ensures that the `main` function is executed only when the script is run directly (not when it’s imported as a module).

**Customization and Further Exploration**

* **Language Support:** The `lang` parameter allows you to specify the language for speech synthesis. Refer to the `gTTS` documentation for a complete list of supported language codes.
* **Speech Speed:** The `slow` parameter controls the speaking speed. Setting it to `True` results in a slower, more deliberate reading speed.
* **Text Input:** Instead of a hardcoded string, you can read text from a file, get it from user input, or retrieve it from a web source.
* **Error Handling:** Implement more robust error handling to catch specific exceptions and provide more informative error messages.
* **Advanced Features:** Explore more advanced TTS features offered by other libraries or cloud-based services for greater control over voice customization, pronunciation, and intonation.

Experiment with different text inputs and language settings to discover the versatility of this simple text-to-speech converter.
