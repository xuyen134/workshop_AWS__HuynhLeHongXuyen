---
title: "Week 8 Worklog"
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

- Survey AWS data storage services such as S3 and RDS.
- Learn about IAM, Policies, and Security Groups for access management.
- Practice connecting to and managing data on AWS.

### Tasks to be carried out this week:

| Day | Task                                                                                             | Start Date | Completion Date | Reference Material                                                                             |
| --- | ------------------------------------------------------------------------------------------------ | ---------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1   | - Surveyed Amazon S3: Bucket, Object, Storage Class, Versioning, Lifecycle.                      | 08/06/2026 | 09/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Studied Amazon RDS: creating DB instances, Multi-AZ, Read Replicas, and Backup.               | 10/06/2026 | 11/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 3   | - Studied IAM Policies (Identity-based & Resource-based) and Security Groups for access control. | 11/06/2026 | 12/06/2026      |                                                                                                |
| 4   | - Practice: Created an S3 Bucket, uploaded/downloaded objects, configured a Bucket Policy.       | 12/06/2026 | 13/06/2026      |                                                                                                |
| 5   | - Practice: Created an RDS MySQL instance, connected from EC2 via Security Group, ran basic SQL. | 13/06/2026 | 14/06/2026      |                                                                                                |

### Week 8 Achievements:

- **Surveying Amazon S3**:

  - **Amazon S3** is an object storage service with 99.999999999% (11 nines) durability.
  - Explored **Storage Classes**: S3 Standard, S3 Standard-IA, S3 One Zone-IA, S3 Glacier Instant Retrieval, S3 Glacier Deep Archive, S3 Intelligent-Tiering.
  - Configured **S3 Versioning** to retain older versions of objects.
  - Created an **S3 Lifecycle Rule** to automatically transition objects: Standard → Standard-IA after 30 days → Glacier after 90 days.
  - Practice: created a Bucket, uploaded files, configured a **Bucket Policy** to make some objects public, and used **Pre-signed URLs** to share objects with time-limited access.

- **Studying Amazon RDS**:

  - **Amazon RDS** is a managed relational database service supporting MySQL, PostgreSQL, MariaDB, Oracle, MSSQL, and Aurora.
  - Understood **Multi-AZ** architecture: automatic failover to the Standby instance when the Primary encounters an issue.
  - Studied **Read Replicas**: create read-only copies to offload READ query traffic.
  - Configured **Automated Backup** (retained up to 35 days) and **Manual Snapshots**.

- **IAM Policies and Security Groups**:

  - **IAM Policy**: defines who can do what with which resources. Applied the **Least Privilege Principle** — grant only the permissions necessary.
  - **Security Group**: a virtual firewall at the instance level, only supports Allow rules (no Deny). Controls Inbound/Outbound traffic by Protocol, Port, and Source IP.
  - Practice: created a dedicated Security Group for RDS (only allowing port 3306 from the EC2 Security Group).

- **Connecting and managing data on AWS**:

  - Connected from EC2 → RDS MySQL: `mysql -h <rds-endpoint> -u admin -p`.
  - Created a database, table, inserted and queried data with basic SQL.
  - Interacted with S3 from EC2 via AWS CLI: `aws s3 cp`, `aws s3 ls`, `aws s3 sync`.
  - Cleaned up all resources after completing tasks to avoid unnecessary charges.
