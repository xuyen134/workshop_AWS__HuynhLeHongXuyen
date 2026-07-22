---
title: "Week 9 Worklog"
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Study the CI/CD deployment workflow on Amazon ECS.
- Build an automated Pipeline to Build and Deploy applications.
- Explore AWS Monitoring tools.

### Tasks to be carried out this week:

| Day | Task                                                                                             | Start Date | Completion Date | Reference Material                                                                             |
| --- | ------------------------------------------------------------------------------------------------ | ---------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1   | - Studied Amazon ECS: Cluster, Task Definition, Service, Fargate vs EC2 launch type.            | 15/06/2026 | 16/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Studied the CI/CD workflow on ECS: CodePipeline, CodeBuild, and CodeDeploy.                   | 16/06/2026 | 17/06/2026      |                                                                                                |
| 3   | - Built an automated Pipeline: Source (GitHub) → Build (CodeBuild) → Deploy (ECS).              | 18/06/2026 | 19/06/2026      |                                                                                                |
| 4   | - Studied Amazon CloudWatch: Metrics, Logs, Alarms, and Dashboards.                             | 19/06/2026 | 20/06/2026      |                                                                                                |
| 5   | - Configured CloudWatch Alarms and AWS X-Ray to monitor applications running on ECS.            | 20/06/2026 | 21/06/2026      |                                                                                                |

### Week 9 Achievements:

- **Amazon ECS and CI/CD Pipeline**:

  - **Amazon ECS (Elastic Container Service)** is a managed container orchestration service provided by AWS.
  - Two launch types:
    - **EC2**: containers run on EC2 instances managed by you.
    - **Fargate**: serverless — AWS manages all the infrastructure, you only define CPU/Memory.
  - Core ECS components:
    - **Cluster**: a group of compute resources (EC2 or Fargate).
    - **Task Definition**: a blueprint defining the container image, CPU, Memory, IAM Role, and environment variables.
    - **Service**: maintains the desired number of running Tasks and integrates with Load Balancers.

- **Building an Automated CI/CD Pipeline**:

  - **AWS CodePipeline**: orchestrates the full CI/CD workflow.
  - **AWS CodeBuild**: builds the Docker Image from source code and pushes it to ECR.
  - **AWS CodeDeploy** (Blue/Green with ECS): deploys the new version to a new set of containers → shifts traffic when successful → removes the old set.
  - Pipeline flow built:
    1. **Source**: GitHub code push → CodePipeline triggered.
    2. **Build**: CodeBuild reads `buildspec.yml` → `docker build` → `docker push` to ECR.
    3. **Deploy**: CodeDeploy updates the ECS Service with the new Task Definition.
  - Verified the Pipeline ran successfully end-to-end from commit to deployment.

- **AWS Monitoring Tools**:

  - **Amazon CloudWatch**:
    - **Metrics**: monitored CPU Utilization, Memory, and Request Count for ECS Services.
    - **Logs**: collected container logs from ECS via CloudWatch Log Groups.
    - **Alarms**: triggered when CPU > 80% for 5 consecutive minutes → sent SNS notification.
    - **Dashboards**: created an overview dashboard to monitor system health.
  - **AWS X-Ray**: distributed tracing to follow requests across services and identify bottlenecks.
  - Configured **Container Insights** for ECS to get more detailed container metrics.
