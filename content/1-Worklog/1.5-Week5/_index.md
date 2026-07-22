---
title: "Week 5 Worklog"
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Learn about the AWS Lambda service and the Serverless model on AWS.
- Study the Amazon Bedrock service on AWS.
- Practice calling AI models through Bedrock.
- Consolidate knowledge and complete labs related to Lambda and Bedrock.

### Tasks to be carried out this week:

| Day | Task                                                                                              | Start Date | Completion Date | Reference Material                                                                             |
| --- | ------------------------------------------------------------------------------------------------- | ---------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1   | - Studied the Serverless model and AWS Lambda: triggers, runtime, and execution roles.            | 18/05/2026 | 19/05/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Studied Amazon Bedrock in depth: Foundation Models and Prompt Engineering.                      | 19/05/2026 | 20/05/2026      |                                                                                                |
| 3   | - Practiced calling AI models via Bedrock: InvokeModel API and Converse API with different models. | 20/05/2026 | 21/05/2026      |                                                                                                |
| 4   | - Lab: Built a serverless function with Lambda + Bedrock to process text input.                   | 22/05/2026 | 23/05/2026      |                                                                                                |
| 5   | - Consolidated Lambda & Bedrock knowledge, completed all labs for this week.                      | 23/05/2026 | 24/05/2026      |                                                                                                |

### Week 5 Achievements:

- **AWS Lambda and the Serverless Model**:

  - **AWS Lambda** is a serverless compute service that runs code without managing servers. You only pay for the time your code is actually running.
  - Key components of Lambda:
    - **Trigger**: events that invoke Lambda (API Gateway, S3, EventBridge, SQS, DynamoDB Streams…).
    - **Runtime**: the execution language (Python, Node.js, Java, Go…).
    - **Execution Role**: IAM Role granting Lambda permission to access other AWS services.
    - **Timeout** (up to 15 minutes) and **Memory** (128MB – 10GB).
  - Created a Lambda function from scratch and tested it using a **Test Event** in the Console.

- **In-depth study of Amazon Bedrock**:

  - Understood the popular **Foundation Models** available on Bedrock: `anthropic.claude-3-5-sonnet`, `amazon.titan-text-express-v1`, `meta.llama3-8b-instruct-v1`.
  - Learned basic **Prompt Engineering**: writing clear prompts, providing context and few-shot examples to improve output quality.
  - Explored **Bedrock Knowledge Base**: combining RAG (Retrieval-Augmented Generation) to answer questions based on custom data.

- **Practicing AI model calls via Bedrock**:

  - Used the **InvokeModel API** inside Lambda (Python + boto3) to call the Claude model with a JSON payload.
  - Tested the **Converse API** — a standardized interface to call multiple models with the same syntax.
  - Handled streaming and non-streaming responses from Bedrock.

- **Completed Lambda & Bedrock Labs**:

  - Lab 1: Lambda text processing — receive text from event → call Bedrock Claude → return a summary.
  - Lab 2: Lambda + S3 trigger → read text file from S3 → call Bedrock to analyze content → save results back to S3.
  - Summarized key learnings and wrote a weekly learning report for the team.
