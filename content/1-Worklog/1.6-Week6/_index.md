---
title: "Week 6 Worklog"
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Activate AWS Free Tier and learn how to manage costs on AWS.
- Monitor resource usage and optimize deployment costs.

### Tasks to be carried out this week:

| Day | Task                                                                                           | Start Date | Completion Date | Reference Material                                                                             |
| --- | ---------------------------------------------------------------------------------------------- | ---------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1   | - Studied AWS Free Tier: free services and their monthly usage limits.                         | 25/05/2026 | 26/05/2026      |                                                                                                |
| 2   | - Configured AWS Budgets and Cost Alerts to receive notifications when costs exceed thresholds. | 26/05/2026 | 27/05/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 3   | - Used AWS Cost Explorer and AWS Billing Dashboard to monitor resource usage.                  | 28/05/2026 | 29/05/2026      |                                                                                                |
| 4   | - Studied cost optimization strategies: Reserved Instances, Savings Plans, Spot Instances.     | 29/05/2026 | 30/05/2026      |                                                                                                |
| 5   | - Applied cost-saving best practices to resources currently deployed in the project.           | 30/05/2026 | 31/05/2026      |                                                                                                |

### Week 6 Achievements:

- **AWS Free Tier and Cost Management**:

  - Understood the three types of **AWS Free Tier**:
    - **Always Free**: Lambda (1M requests/month), DynamoDB (25GB), CloudWatch (10 metrics)…
    - **12 Months Free**: EC2 t2.micro (750 hrs/month), S3 (5GB), RDS db.t2.micro (750 hrs)…
    - **Trials**: Short-term free trials for select services.
  - Enabled **AWS Free Tier usage alerts** to be notified before hitting free tier limits.

- **Configured AWS Budgets & Cost Alerts**:

  - Created a **Budget** in AWS Budgets with a $5/month threshold.
  - Set up an **SNS Alert** to send email when actual or forecasted spend exceeds 80% of the budget.
  - Created a **Free Tier Usage Budget** to separately track free-tier eligible services.

- **Monitoring costs with Cost Explorer**:

  - Used **AWS Cost Explorer** to view cost charts by service, by day, and by month.
  - Used the **AWS Billing Dashboard** to view current total costs and end-of-month forecasts.
  - Identified the most cost-intensive services (EC2, Data Transfer) and established control measures.

- **Deployment cost optimization**:

  - Understood and compared the 4 EC2 pricing models:
    - **On-Demand**: Flexible, suitable for short-term workloads.
    - **Reserved Instances**: 1–3 year commitment, 30–70% discount vs On-Demand.
    - **Savings Plans**: More flexible than RIs, also applicable to Lambda and Fargate.
    - **Spot Instances**: Cheapest option (70–90% discount), but can be interrupted at any time.
  - Applied best practices: stopped EC2 when not in use, deleted old Snapshots, applied S3 Lifecycle to move cold data to Glacier.
  - Summarized total costs of all resources used in the project and created a cost optimization plan.
