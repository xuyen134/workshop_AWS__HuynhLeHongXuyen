---
title: "Week 2 Worklog"
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Register and configure an AWS Free Tier account.
- Install AWS CLI, create an EC2 instance, and practice SSH connection.
- Review foundational knowledge of the EC2 service.

### Tasks to be carried out this week:

| Day | Task                                                                                        | Start Date | Completion Date | Reference Material                                                                              |
| --- | ------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------------------------------------- |
| 1   | - Registered an AWS account and activated AWS Free Tier, completed tasks to receive $200 credit. | 27/04/2026 | 28/04/2026      |                                                                                                 |
| 2   | - Created IAM User and IAM Group to secure the root account, configured MFA.               | 28/04/2026 | 29/04/2026      | <https://www.youtube.com/watch?v=b9pK1oG534Q&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=13> |
| 3   | - Installed AWS CLI on local machine, configured credentials to connect AWS from terminal.   | 29/04/2026 | 30/04/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 4   | - Created an EC2 Instance: selected AMI, instance type, key pair, security group and launched it. | 30/04/2026 | 01/05/2026      | <https://www.youtube.com/watch?v=AQlsd0nWdZk&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i>          |
| 5   | - Practiced SSH connection into EC2 from terminal; reviewed EC2 foundational knowledge.     | 02/05/2026 | 03/05/2026      | <https://www.youtube.com/watch?v=AQlsd0nWdZk&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i>          |

### Week 2 Achievements:

- **Registered and configured AWS Free Tier**:

  - Successfully created an AWS account, activated Free Tier, and completed tasks to receive **$200 credit**.
  - Understood the difference between **root user** (the master account with full access) and **IAM user** (created by root and granted specific permissions).
  - Enabled **MFA (Multi-Factor Authentication)** for the account to ensure security.
  - Created **IAM User** and **IAM User Group** to manage access separately from the root user.

- **Installed and configured AWS CLI**:

  - Installed AWS CLI on the local machine.
  - Ran `aws configure` to enter **Access Key ID**, **Secret Access Key**, **Region**, and **Output format**.
  - Verified successful connection using `aws sts get-caller-identity`.

- **Created and connected to an EC2 Instance**:

  - Navigated to **AWS Management Console** → **EC2** → **Launch Instance**.
  - Selected **AMI** (Amazon Linux 2023), **Instance Type** (t2.micro - Free Tier), configured **Key Pair** (.pem) and **Security Group** (opened port 22 for SSH).
  - Successfully connected to EC2 via **SSH** from terminal: `ssh -i "key.pem" ec2-user@<public-ip>`.
  - Verified the server was running, installed **Nginx**, and accessed it via the public IP.

- **Reviewed EC2 foundational knowledge**:

  - Understood the core EC2 components: **AMI**, **Instance Type**, **Key Pair**, **Security Group**, **Elastic IP**.
  - Understood the lifecycle: launch → connect → stop/terminate an EC2 instance.
  - Practiced cleaning up resources after completing tasks to avoid unexpected charges.
