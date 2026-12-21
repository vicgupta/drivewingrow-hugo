---
title: "How to create a generative AI chat interface using LangChain and OpenAI with Python"
date: 2026-01-24T20:32:36-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-generative-AI-chat-interface-using-LangChain-and-OpenAI-with-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-create-a-generative-AI-chat-interface-using-LangChain-and-OpenAI-with-Python-1024x512.jpg"
slug: "how-to-create-a-generative-ai-chat-interface-using-langchain-and-openai-with-python"
---
The fusion of natural language processing and generative AI is rapidly reshaping how we interact with technology, and building custom chat interfaces is at the forefront of this revolution. Generative AI chat interfaces leverage large language models (LLMs) to understand and respond to user input in a conversational manner, offering personalized and dynamic experiences. These interfaces are constructed by chaining together different components – prompts, models, memory, and tools – to orchestrate a complete conversational flow.

To build such an interface, LangChain, a framework designed to simplify the development of applications using LLMs, is invaluable, particularly when paired with OpenAI’s powerful language models. This post will guide you through creating a generative AI chat interface using LangChain and OpenAI with Python.

Table of Contents

[Toggle](#)

* [Installation](#Installation)
* [Code Implementation](#Code_Implementation)

### Installation

Before we begin, ensure you have Python 3.7 or higher installed. Then, install the necessary libraries:

```bash
pip install langchain openai
```

Additionally, you’ll need an OpenAI API key. You can obtain one by creating an account at <https://platform.openai.com/>. Set your OpenAI API key as an environment variable:

```bash
export OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
```

### Code Implementation

Let’s craft a basic generative AI chat interface. We will cover setting up the environment, creating the LLM, and then designing a simple conversational loop.

**1. Importing Libraries and Setting up the LLM**

```python
import os
from langchain.llms import OpenAI
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

# Retrieve the OpenAI API key from the environment variable
os.environ["OPENAI_API_KEY"] = "YOUR_OPENAI_API_KEY" # Replace with your actual key or retrieve from environment variable.

# Initialize the OpenAI language model
llm = OpenAI(temperature=0.7, model_name="gpt-3.5-turbo") # Adjust temperature for creativity; consider model selection
```

This initial setup imports the necessary LangChain modules and initializes the OpenAI language model. The `temperature` parameter controls the randomness of the output; lower values result in more deterministic responses. The `model_name` specifies which OpenAI model to use.

**2. Defining a Prompt Template**

A prompt template structures the input given to the language model. This ensures the model receives clear instructions and context.

```python
# Define a prompt template
prompt_template = """You are a helpful assistant.  Answer the following question: {question}"""

# Create a prompt object
prompt = PromptTemplate(template=prompt_template, input_variables=["question"])
```

This code defines a simple prompt instructing the LLM to act as a helpful assistant and then creates a `PromptTemplate` object that allows us to insert user questions dynamically.

**3. Creating the LLMChain**

The `LLMChain` connects the LLM and the prompt template.

```python
# Create an LLMChain
llm_chain = LLMChain(prompt=prompt, llm=llm)
```

Here, an `LLMChain` is instantiated, linking the prompt template to the OpenAI LLM. This chain will be responsible for taking user input, formatting it into a prompt, sending it to the LLM, and returning the LLM’s response.

**4. Building the Conversational Loop**

Now, let’s construct a simple conversational loop that takes user input and generates responses.

```python
# Create a conversational loop
while True:
    user_question = input("You: ")

    if user_question.lower() == "exit":
        break

    # Generate a response
    response = llm_chain.run(user_question)

    print(f"Assistant: {response}")
```

This code creates an infinite loop that continuously prompts the user for input. If the user types "exit," the loop breaks. Otherwise, the user’s question is passed to the `llm_chain`, which generates a response, and the response is printed to the console.

**5. Adding Memory (Simple Example)**

To make the conversation more contextual, let’s introduce a rudimentary form of memory. LangChain provides various memory implementations, but for simplicity, we’ll append the user’s question and assistant’s response to a list.

```python
from langchain.memory import ConversationBufferMemory

# Initialize conversation memory
memory = ConversationBufferMemory(return_messages=True)

# Modify the prompt template to include conversation history
prompt_template = """You are a helpful assistant.  You will have a conversation with a user.
Here's the conversation history:
{history}
Now answer the user's most recent question: {question}"""

prompt = PromptTemplate(
    template=prompt_template, input_variables=["history", "question"],
    partial_prompt_formatting="fill" # This allows the history to be formatted correctly even when it's empty.
)

# Create the LLMChain with memory
llm_chain = LLMChain(prompt=prompt, llm=llm, memory=memory)

# Create a conversational loop
while True:
    user_question = input("You: ")

    if user_question.lower() == "exit":
        break

    # Generate a response
    response = llm_chain.run(user_question)

    print(f"Assistant: {response}")
```

This improved example utilizes `ConversationBufferMemory` to store the conversation history. The prompt template is modified to include the conversation history, allowing the LLM to maintain context across multiple turns. Note the `partial_prompt_formatting="fill"` argument which is crucial for proper formatting when the history is empty at the start of the conversation.

**6. Adding Tools (Example)**

LangChain allows you to integrate "tools" – functions or APIs – into your chatbot. Let’s create a dummy tool and demonstrate its usage.

```python
from langchain.tools import BaseTool

class SimpleCalculator(BaseTool):
    name = "Calculator"
    description = "Useful for performing simple arithmetic calculations."

    def _run(self, query: str) -> str:
        try:
            result = eval(query)  # WARNING: eval() can be dangerous.  Use with extreme caution and sanitize inputs.
            return str(result)
        except Exception as e:
            return str(e)

    async def _arun(self, query: str) -> str:
        raise NotImplementedError("This tool does not support asynchronous execution.")

# Add the tool to the LLMChain
llm_chain = LLMChain(prompt=prompt, llm=llm, tools=[SimpleCalculator()]) # Pass the list of tools

# Example usage within the conversational loop
while True:
    user_question = input("You: ")

    if user_question.lower() == "exit":
        break

    # Run the chain, which might use a tool if applicable
    response = llm_chain.run(user_question)

    print(f"Assistant: {response}")
```

This demonstrates a rudimentary calculator tool. The `SimpleCalculator` class inherits from `BaseTool` and provides a `_run` method to perform calculations. **Important Security Note:** The `eval()` function is inherently dangerous because it executes arbitrary code. In a production environment, *never* use `eval()` without extremely careful input sanitization and validation. A safer approach would involve parsing the query and implementing calculation logic explicitly. The LLMChain can then decide when to invoke the tool based on the user’s query.

This detailed walkthrough provides a foundation for creating generative AI chat interfaces using LangChain and OpenAI. Explore advanced features like different memory types, more sophisticated prompt engineering, and custom tool development to expand your chatbot’s capabilities.
