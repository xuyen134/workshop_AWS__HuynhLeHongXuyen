---
title: "Week 11 Worklog"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Explore Cloud Native solutions on AWS.
- Complete hands-on practice for CI/CD and ECS.
- Discuss with the mentor to finalize the deployment workflow.

### Tasks to be carried out this week:

| Day | Task                                                                                                  | Start Date | Completion Date | Reference Material                                                                             |
| --- | ----------------------------------------------------------------------------------------------------- | ---------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1   | - Studied Cloud Native solutions on AWS: microservices, service mesh, and event-driven patterns.      | 29/06/2026 | 30/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Explored AWS App Mesh, Amazon API Gateway, and Amazon EventBridge in cloud-native architectures.    | 30/06/2026 | 01/07/2026      |                                                                                                |
| 3   | - Completed CI/CD practice: reviewed Pipeline, fixed issues, optimized buildspec and task definition. | 01/07/2026 | 02/07/2026      |                                                                                                |
| 4   | - Completed ECS practice: optimized Service, added Auto Scaling, configured Health Checks.            | 03/07/2026 | 04/07/2026      |                                                                                                |
| 5   | - Met with the mentor to review the deployment workflow and receive improvement feedback.              | 04/07/2026 | 05/07/2026      |                                                                                                |

### Week 11 Achievements:

- **Cloud Native Solutions on AWS**:

  - **Cloud Native** is an approach to building and running applications that fully leverages the benefits of the cloud computing environment.
  - Cloud Native principles:
    - **Microservices**: break large applications into small, independent services that can be deployed and scaled individually.
    - **Containers**: package services with Docker to ensure consistency.
    - **CI/CD**: automate build, test, and deploy.
    - **Observability**: logging, metrics, and tracing to understand system state.
  - Studied **AWS App Mesh**: a service mesh to control traffic between microservices running on ECS.
  - Studied **Amazon EventBridge**: an event bus to connect services using an event-driven model, reducing coupling.

- **Completing CI/CD and ECS**:

  - Reviewed and optimized the **buildspec.yml**: added caching layers to reduce build time.
  - Configured **ECS Service Auto Scaling**: scale out when CPU > 70%, scale in when CPU < 30%.
  - Added a **Health Check** for the ECS Task: checks the `/health` endpoint every 30 seconds.
  - Tested the full Pipeline from code push → auto deploy to ECS → monitoring on CloudWatch.
  - Verified **Blue/Green Deployment**: deploy a new version, verify it, then shift 100% traffic.

- **Meeting with the Mentor**:

  - Reported project progress and lab results to the FCJ mentor.
  - Received feedback and suggestions on system architecture, code organization, and IAM permissions.
  - Improved the personal Workshop based on mentor feedback: added architecture diagrams and more detailed step-by-step explanations.
  - Confirmed the final week work plan to ensure timely completion.
