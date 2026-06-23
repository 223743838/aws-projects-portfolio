# AWS Cloud Fun Facts Generator

A serverless AWS web application that generates and displays cloud computing fun facts using an HTML frontend and AWS serverless backend services.

## Project Overview

The AWS Cloud Fun Facts Generator is a hands-on cloud project built to demonstrate how multiple AWS services can work together in a serverless web application.

The user accesses a static website hosted on AWS Amplify. When the user clicks the **Generate Fun Fact** button, the frontend sends a request to Amazon API Gateway. API Gateway triggers an AWS Lambda function, which retrieves a cloud fun fact from Amazon DynamoDB. The Lambda function then sends the fact to Amazon Bedrock using a Claude model to improve the response. The final AI-enhanced fun fact is returned to the website and displayed to the user.

This project helped me understand the basics of serverless architecture, API communication, database integration, AI service integration, and cloud deployment on AWS.

---

## Tech Stack

* AWS Amplify
* AWS Lambda
* Amazon API Gateway
* Amazon DynamoDB
* Amazon Bedrock
* Claude model through Amazon Bedrock
* HTML
* Python / Node.js
* GitHub

---

## Architecture Diagram

![Cloud Fun Facts Generator Architecture](docs/architecture.png)

---

## Architecture Explanation

The application follows this flow:

1. The user accesses the website hosted on AWS Amplify.
2. The user clicks the **Generate Fun Fact** button.
3. The HTML frontend sends an API request to Amazon API Gateway.
4. API Gateway invokes the AWS Lambda function.
5. Lambda retrieves a random cloud fun fact from Amazon DynamoDB.
6. Lambda sends the fact to Amazon Bedrock using a Claude model for enhancement.
7. Amazon Bedrock returns an AI-enhanced version of the fact.
8. Lambda sends the final response back through API Gateway.
9. The Amplify-hosted frontend displays the fun fact to the user.

---

## Features

* Static HTML frontend hosted on AWS Amplify
* Serverless backend using AWS Lambda
* API communication using Amazon API Gateway
* DynamoDB used to store cloud fun facts
* Amazon Bedrock used to enhance the fun fact response
* Simple and scalable serverless AWS architecture
* Clear architecture documentation for portfolio presentation

---

## Project Structure

```text
aws-cloud-fun-facts-generator/
│
├── frontend/
│   └── index.html
│
├── backend/
│   └── lambda_function.py
│
├── docs/
│   └── architecture.png
│
├── README.md
└── .gitignore
```

Note: If the Lambda function is written in JavaScript, the backend file can be named `index.js` instead of `lambda_function.py`.

---

## Deployment Steps

### 1. Created the Frontend

A simple HTML page was created with a button that allows the user to generate a cloud fun fact.

The frontend is responsible for:

* Displaying the web page
* Calling the backend API
* Showing the generated fun fact to the user

---

### 2. Created the Lambda Function

An AWS Lambda function was created to handle the backend logic.

The Lambda function is responsible for:

* Receiving the request from API Gateway
* Retrieving a random fun fact from DynamoDB
* Sending the fun fact to Amazon Bedrock for enhancement
* Returning the enhanced response to the frontend

---

### 3. Created the DynamoDB Table

Amazon DynamoDB was used to store cloud computing fun facts.

Example purpose:

```text
Table Name: CloudFunFacts
Purpose: Store cloud computing fun facts used by the application
```

---

### 4. Connected Lambda with DynamoDB

The Lambda function was configured with the required permissions to read data from the DynamoDB table.

This allowed the backend to retrieve stored cloud fun facts whenever the user generated a new fact.

---

### 5. Integrated Amazon Bedrock

Amazon Bedrock was used to improve the fun fact response using a Claude model.

The Lambda function sends the original fun fact to Amazon Bedrock, and Bedrock returns a more engaging AI-enhanced response.

---

### 6. Created API Gateway

Amazon API Gateway was created to expose the Lambda function as an API endpoint.

This allowed the HTML frontend to send requests to the backend using an API URL.

---

### 7. Connected Frontend to API Gateway

The API Gateway endpoint was added to the HTML frontend.

When the user clicks the button, the frontend sends a request to the API Gateway endpoint and displays the returned fun fact.

---

### 8. Hosted the Frontend on AWS Amplify

AWS Amplify Hosting was used to deploy the static HTML frontend.

Amplify provides a public web URL where the application can be accessed.

---

### 9. Uploaded Project to GitHub

The project files were organised and uploaded to GitHub as part of a cloud engineering portfolio.

The repository includes:

* Frontend code
* Backend Lambda code
* Architecture diagram
* README documentation
* `.gitignore` file

---

## What I Learned

Through this project, I learned:

* How to host a website using AWS Amplify
* How to create a serverless backend using AWS Lambda
* How Amazon API Gateway connects frontend applications with backend services
* How to use DynamoDB as a serverless NoSQL database
* How to integrate Amazon Bedrock into an AWS application
* How Lambda functions can communicate with multiple AWS services
* How to structure a cloud project for GitHub
* How to document cloud architecture clearly
* How serverless applications reduce the need to manage servers
* How different AWS services work together in a real-world architecture

---

## Skills Demonstrated

* AWS serverless architecture
* AWS Amplify deployment
* Lambda backend development
* API Gateway integration
* DynamoDB data retrieval
* Amazon Bedrock integration
* Frontend and backend communication
* GitHub project documentation
* Cloud architecture explanation

---

## Future Improvements

* Add separate CSS and JavaScript files for better code organisation
* Improve frontend design
* Add loading and error handling messages
* Add CloudWatch logs and monitoring
* Add authentication using Amazon Cognito
* Convert the project into Infrastructure as Code using Terraform or CloudFormation
* Add CI/CD pipeline using GitHub Actions
* Add a custom domain name for the Amplify website

---

## Repository Purpose

This repository is part of my cloud engineering portfolio. It demonstrates my ability to build, deploy, and document a serverless AWS application using Amplify, Lambda, API Gateway, DynamoDB, and Amazon Bedrock.

---

## Important Note

No AWS credentials, access keys, secret keys, or private configuration files are included in this repository.
