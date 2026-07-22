---
title: "Week 4 Worklog"
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Study Amazon EC2 advanced features.
- Explore Amazon Bedrock and AI capabilities on AWS.
- Practice building a simple application using Lambda and Bedrock.

### Tasks to be carried out this week:

| Day | Task                                                                                          | Start Date | Completion Date | Reference Material                                                                             |
| --- | --------------------------------------------------------------------------------------------- | ---------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1   | - Studied advanced EC2 features: Custom AMI, Auto Scaling Group, Load Balancer.               | 11/05/2026 | 12/05/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Explored Amazon Bedrock: concepts, and supported Foundation Models.                         | 13/05/2026 | 14/05/2026      |                                                                                                |
| 3   | - Explored AI capabilities on AWS: Text generation, Summarization, Image generation.         | 14/05/2026 | 15/05/2026      |                                                                                                |
| 4   | - Practiced calling the Amazon Bedrock API via the AWS Console and SDK.                       | 15/05/2026 | 16/05/2026      |                                                                                                |
| 5   | - Built a simple application using AWS Lambda integrated with Amazon Bedrock.                 | 16/05/2026 | 17/05/2026      |                                                                                                |

### Week 4 Achievements:

- **Advanced EC2 Research**:

  - Understood how to create a **Custom AMI** from a running EC2 instance for configuration reuse.
  - Learned about **Auto Scaling Group (ASG)**: automatically adds/removes EC2 instances based on Load/Schedule/Predictive policies.
  - Studied **Application Load Balancer (ALB)**: distributes HTTP/HTTPS traffic to EC2 instances within an ASG.
  - Understood **Launch Templates** and how to combine ASG + ALB to build a **High Availability** system.

- **Exploring Amazon Bedrock**:

  - **Amazon Bedrock** is a managed AI service providing access to **Foundation Models (FMs)** from providers like Anthropic (Claude), Meta (Llama), and Amazon (Titan) without building AI infrastructure from scratch.
  - Key features explored:
    - **Text Generation**: generate content, summarize documents.
    - **Conversational AI**: build chatbots and virtual assistants.
    - **Image Generation**: create images from text (Stable Diffusion, Titan Image).
    - **Embeddings**: create vector embeddings for semantic search applications.
  - Activated model access in the Bedrock Console and tested in the **Playground**.

- **Lambda + Bedrock Practice**:

  - Created an **AWS Lambda function** (Python) with an IAM role granting `bedrock:InvokeModel` permission.
  - Called the Amazon Bedrock API inside Lambda to send a prompt and receive a response from the **Claude model**.
  - Verified results in CloudWatch Logs and processed the JSON response.
  - Understood how to combine Lambda + API Gateway + Bedrock to build a simple **serverless AI API**.
