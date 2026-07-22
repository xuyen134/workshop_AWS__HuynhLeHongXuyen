---
title: "Week 10 Worklog"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Review knowledge of Docker, ECS, Lambda, and CI/CD.
- Participate in academic activities, seminars, or workshops about AWS.
- Reinforce cloud application deployment skills.

### Tasks to be carried out this week:

| Day | Task                                                                                             | Start Date | Completion Date | Reference Material                                                                             |
| --- | ------------------------------------------------------------------------------------------------ | ---------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1   | - Reviewed all Docker knowledge: Dockerfile, Image, Container, ECR.                              | 22/06/2026 | 23/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Reviewed Amazon ECS (Fargate), CI/CD Pipeline, and CloudWatch Monitoring.                      | 23/06/2026 | 24/06/2026      |                                                                                                |
| 3   | - Reviewed Lambda, Serverless, and Amazon Bedrock.                                               | 24/06/2026 | 25/06/2026      |                                                                                                |
| 4   | - Attended a seminar or workshop on AWS organized by FCJ or AWS; took notes.                     | 26/06/2026 | 26/06/2026      |                                                                                                |
| 5   | - Reinforced deployment skills: practiced end-to-end deployment to ECS via CI/CD Pipeline.       | 27/06/2026 | 28/06/2026      |                                                                                                |

### Week 10 Achievements:

- **Reviewing Docker, ECS, Lambda, and CI/CD**:

  - Systematically reviewed all knowledge learned from weeks 7–9:
    - **Docker**: improved Dockerfile writing, optimized Image size using multi-stage builds.
    - **Amazon ECS (Fargate)**: better understood configuring Task Definitions with multiple containers, IAM Task Roles, and environment variables from Secrets Manager.
    - **CI/CD Pipeline**: reviewed the Source → Build → Deploy flow and how to rollback on deployment failure.
    - **Lambda**: reviewed trigger types, cold start optimization, and concurrency settings.
    - **Amazon Bedrock**: reviewed model call APIs and handling streaming responses.

- **Attended AWS Seminar/Workshop**:

  - Attended a workshop/seminar hosted by AWS First Cloud Journey on the topic of **Cloud-Native Architecture** on AWS.
  - Topics shared:
    - The trend of containerization and microservices in enterprises.
    - How to combine ECS, Lambda, and API Gateway to build cloud-native systems.
    - Best practices for security and cost optimization in production deployments.
  - Took notes, asked questions, and discussed with speakers and fellow interns.

- **Reinforced Deployment Skills**:

  - Re-practiced the full deployment flow from scratch:
    - Write Dockerfile → build and push Image to ECR.
    - Create ECS Cluster, Task Definition, Service with Fargate.
    - Set up CI/CD Pipeline with CodePipeline + CodeBuild + CodeDeploy.
    - Configure CloudWatch Alarms to monitor the ECS Service.
  - Identified and fixed issues encountered during deployment, drawing lessons learned.
  - Held an offline team meeting to update project progress and assign final-phase tasks.
