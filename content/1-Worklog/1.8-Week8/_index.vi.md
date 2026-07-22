---
title: "Worklog Tuần 8"
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Khảo sát các dịch vụ lưu trữ dữ liệu trên AWS như S3 và RDS.
- Tìm hiểu IAM, Policy và Security Group để quản lý quyền truy cập.
- Thực hành kết nối và quản lý dữ liệu trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                                        | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | ------------------------------------------------------------------------------------------------ | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Khảo sát Amazon S3: Bucket, Object, Storage Class, Versioning, Lifecycle.                      | 08/06/2026   | 09/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Tìm hiểu Amazon RDS: tạo DB instance, Multi-AZ, Read Replica, Backup.                         | 10/06/2026   | 11/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 3   | - Tìm hiểu IAM Policy (Identity-based & Resource-based) và Security Group để kiểm soát truy cập. | 11/06/2026   | 12/06/2026      |                                                                                               |
| 4   | - Thực hành: tạo S3 Bucket, upload/download object, cấu hình Bucket Policy.                      | 12/06/2026   | 13/06/2026      |                                                                                               |
| 5   | - Thực hành: tạo RDS MySQL, kết nối từ EC2 qua Security Group, chạy SQL cơ bản.                  | 13/06/2026   | 14/06/2026      |                                                                                               |

### Kết quả đạt được tuần 8:

- **Khảo sát Amazon S3**:

  - **Amazon S3** là dịch vụ lưu trữ đối tượng (object storage) với độ bền 99.999999999% (11 nines).
  - Tìm hiểu các **Storage Class**: S3 Standard, S3 Standard-IA, S3 One Zone-IA, S3 Glacier Instant Retrieval, S3 Glacier Deep Archive, S3 Intelligent-Tiering.
  - Cấu hình **S3 Versioning** để giữ lại các phiên bản cũ của object.
  - Tạo **S3 Lifecycle Rule** để tự động chuyển object từ Standard → Standard-IA sau 30 ngày → Glacier sau 90 ngày.
  - Thực hành: tạo Bucket, upload file, cấu hình **Bucket Policy** để public một số object, dùng **Pre-signed URL** để chia sẻ object có thời hạn.

- **Tìm hiểu Amazon RDS**:

  - **Amazon RDS** là dịch vụ cơ sở dữ liệu quan hệ được quản lý, hỗ trợ MySQL, PostgreSQL, MariaDB, Oracle, MSSQL, Aurora.
  - Hiểu kiến trúc **Multi-AZ**: tự động failover sang Standby khi Primary gặp sự cố.
  - Tìm hiểu **Read Replica**: tạo bản sao chỉ đọc để phân tải truy vấn READ.
  - Cấu hình **Automated Backup** (lưu tối đa 35 ngày) và **Manual Snapshot**.

- **IAM Policy và Security Group**:

  - **IAM Policy**: xác định ai được làm gì với tài nguyên nào. Áp dụng **Least Privilege Principle** — chỉ cấp đúng quyền cần thiết.
  - **Security Group**: tường lửa ảo ở cấp instance, chỉ có rule Allow (không có Deny). Kiểm soát Inbound/Outbound traffic theo Protocol, Port, Source IP.
  - Thực hành: tạo Security Group riêng cho RDS (chỉ cho phép port 3306 từ Security Group của EC2).

- **Thực hành kết nối và quản lý dữ liệu**:

  - Kết nối EC2 → RDS MySQL qua lệnh: `mysql -h <rds-endpoint> -u admin -p`.
  - Tạo database, table, insert và query dữ liệu cơ bản bằng SQL.
  - Kết nối S3 từ EC2 qua AWS CLI: `aws s3 cp`, `aws s3 ls`, `aws s3 sync`.
  - Dọn dẹp tài nguyên sau khi hoàn thành để tránh phát sinh chi phí.
