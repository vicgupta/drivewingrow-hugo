---
title: "How to deploy a serverless Python function using AWS Lambda"
date: 2026-01-24T20:32:47-05:00
author: "Kay"
categories:
  - python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-deploy-a-serverless-Python-function-using-AWS-Lambda-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-deploy-a-serverless-Python-function-using-AWS-Lambda-1024x512.jpg"
slug: "how-to-deploy-a-serverless-python-function-using-aws-lambda"
---
Serverless computing is rapidly transforming how applications are built and deployed, and Python is a popular choice for developing these functions.

Serverless computing allows you to build and run applications without managing servers, and AWS Lambda is a core component of Amazon Web Services that enables you to execute code in response to events. This post will guide you through the process of creating, deploying, and testing a Python function using AWS Lambda.

**Prerequisites**

* An AWS account.
* The AWS Command Line Interface (CLI) configured with appropriate credentials.
* Python 3.x installed on your local machine.
* Basic familiarity with Python programming.

**Step 1: Create Your Python Function**

Let’s start by creating a simple Python function that will be deployed to Lambda. This function will receive a name as input and return a personalized greeting.

```python
# lambda_function.py
import json

def lambda_handler(event, context):
    """
    A Lambda function that greets a person by name.

    Args:
        event (dict): Event data passed to the function.  This can contain
                      query parameters, headers, or a body (if it's a POST request).
        context (object): Lambda context object (provides runtime information).

    Returns:
        dict: A dictionary containing the greeting message.
    """
    name = 'World' # Default name if no name is provided in the event

    try:
        # Attempt to extract name from the query string parameters
        if 'queryStringParameters' in event and 'name' in event['queryStringParameters']:
            name = event['queryStringParameters']['name']
        # Attempt to extract name from the request body (if it's a POST request)
        elif 'body' in event:
            try:
                body = json.loads(event['body'])
                if 'name' in body:
                    name = body['name']
            except (json.JSONDecodeError, TypeError):
                # Handle cases where the body is not valid JSON or doesn't have a 'name' key
                print("Error: Could not parse JSON body or 'name' key missing.")
                pass # Use the default 'World' name

    except Exception as e:
        print(f"Error processing event: {e}")
        return {
            'statusCode': 500,
            'body': json.dumps({'message': 'Internal Server Error'})
        }

    greeting = f"Hello, {name}!"

    return {
        'statusCode': 200,
        'body': json.dumps({'message': greeting})
    }
```

**Explanation:**

* `lambda_handler(event, context)`: This is the entry point for your Lambda function. All Lambda functions must have a handler function. The `event` parameter contains data passed to the function, and `context` provides runtime information.
* The function attempts to extract the `name` from the event data. It checks for the name either in query string parameters (common for GET requests) or in the request body (common for POST requests). Robust error handling is included for invalid JSON or missing ‘name’ keys.
* `json.dumps()`: This function converts the dictionary response into a JSON string, which is required for the Lambda function’s output.
* The function returns a dictionary with a `statusCode` and a `body`. The `statusCode` indicates the HTTP status code, and the `body` contains the response message in JSON format.

**Step 2: Package Your Function**

AWS Lambda functions require a deployment package. This package contains your code and any dependencies.

For this example, since we are only using the standard Python library, we don’t need to explicitly package any dependencies. However, if your function relied on external libraries, you would need to package them using a tool like `pip`.

If dependencies were present, the packaging process would involve:

1. Create a `requirements.txt` file listing the dependencies.

   ```
   requests
   boto3
   ```
2. Create a virtual environment: `python3 -m venv .venv`
3. Activate the virtual environment: `source .venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt -t .`
5. Zip the contents of your project directory including the virtual environment to create your deployment package.

**Step 3: Deploy Your Function to AWS Lambda**

1. **Create the Lambda Function:** Use the AWS CLI to create the Lambda function.

   ```bash
   aws lambda create-function \
   --function-name my-python-function \
   --runtime python3.9 \
   --role arn:aws:iam::YOUR_ACCOUNT_ID:role/YOUR_LAMBDA_ROLE \
   --handler lambda_function.lambda_handler \
   --zip-file fileb://lambda_function.py
   ```

   * Replace `YOUR_ACCOUNT_ID` with your AWS account ID.
   * Replace `YOUR_LAMBDA_ROLE` with the IAM role that grants Lambda execution permissions. This role must have permissions to write logs to CloudWatch.
   * `--runtime`: Specifies the Python runtime.
   * `--role`: Specifies the IAM role to be assumed by the function.
   * `--handler`: Specifies the function to be executed. The format is `filename.handler_function`.
   * `--zip-file`: Specifies the deployment package as a local file. `fileb://` indicates a binary file.
2. **Update the Function Code:** If you have changes to the code, you can update the function using the following command.

   ```bash
   aws lambda update-function-code \
   --function-name my-python-function \
   --zip-file fileb://lambda_function.py
   ```

**Step 4: Test Your Function**

You can test your Lambda function through the AWS console or using the AWS CLI.

1. **Using the AWS Console:** Go to the Lambda service in the AWS console, select your function, and click "Test." You can provide test event data to simulate a trigger.
2. **Using the AWS CLI:**

   ```bash
   aws lambda invoke \
   --function-name my-python-function \
   --payload '{"queryStringParameters": {"name": "Alice"}}' \
   output.json
   ```

   This command invokes the function with a test event containing a query string parameter `name` set to "Alice". The output is saved to `output.json`.

   To test with a POST request including a JSON body:

   ```bash
   aws lambda invoke \
   --function-name my-python-function \
   --payload '{"body": "{\"name\": \"Bob\"}"}' \
   output.json
   ```

**Step 5: Configure Triggers (Optional)**

Lambda functions are typically triggered by events. Common triggers include:

* **API Gateway:** Expose your function as an HTTP endpoint.
* **S3:** Trigger the function when an object is uploaded to an S3 bucket.
* **DynamoDB:** Trigger the function when data is modified in a DynamoDB table.
* **CloudWatch Events:** Schedule the function to run periodically.

To configure a trigger, go to the Lambda function in the AWS console and click "Add trigger." Select the desired trigger type and configure the trigger settings.

This detailed guide provides a foundational understanding of how to deploy a serverless Python function using AWS Lambda, empowering you to build scalable and efficient applications.
