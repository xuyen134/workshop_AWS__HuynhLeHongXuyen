---
title: "Worklog Tuần 2"
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Đăng ký và cấu hình tài khoản AWS Free Tier.
- Cài đặt AWS CLI, tạo EC2 và thực hành kết nối SSH.
- Ôn tập kiến thức nền tảng về dịch vụ EC2.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                              | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | -------------------------------------------------------------------------------------- | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Đăng ký tài khoản AWS và kích hoạt AWS Free Tier, làm các nhiệm vụ nhận 200$ credit. | 27/04/2026   | 28/04/2026      |                                                                                               |
| 2   | - Tạo IAM User và IAM Group để bảo mật tài khoản root, cấu hình MFA.                  | 28/04/2026   | 29/04/2026      | <https://www.youtube.com/watch?v=b9pK1oG534Q&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=13> |
| 3   | - Cài đặt AWS CLI trên máy tính, cấu hình credentials để kết nối AWS từ terminal.      | 29/04/2026   | 30/04/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 4   | - Tạo EC2 Instance: chọn AMI, instance type, key pair, security group và launch.        | 30/04/2026   | 01/05/2026      | <https://www.youtube.com/watch?v=AQlsd0nWdZk&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i>        |
| 5   | - Thực hành kết nối SSH vào EC2 từ terminal; ôn tập kiến thức nền tảng về EC2.         | 02/05/2026   | 03/05/2026      | <https://www.youtube.com/watch?v=AQlsd0nWdZk&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i>        |

### Kết quả đạt được tuần 2:

- **Đăng ký và cấu hình tài khoản AWS Free Tier**:

  - Tạo thành công tài khoản AWS, kích hoạt Free Tier và hoàn thành các task nhận **200$ credit**.
  - Hiểu rõ sự khác biệt giữa **root user** (tài khoản gốc có toàn quyền) và **IAM user** (được tạo ra từ root và được phân quyền cụ thể).
  - Tạo **MFA (Multi-Factor Authentication)** cho tài khoản để đảm bảo an toàn bảo mật.
  - Tạo **IAM User** và **IAM User Group** để quản lý quyền truy cập tách biệt với root user.

- **Cài đặt và cấu hình AWS CLI**:

  - Cài đặt AWS CLI trên máy tính local.
  - Chạy lệnh `aws configure` để nhập **Access Key ID**, **Secret Access Key**, **Region** và **Output format**.
  - Kiểm tra kết nối thành công bằng lệnh `aws sts get-caller-identity`.

- **Tạo và kết nối EC2 Instance**:

  - Truy cập **AWS Management Console** → **EC2** → **Launch Instance**.
  - Chọn **AMI** (Amazon Linux 2023), **Instance Type** (t2.micro - Free Tier), cấu hình **Key Pair** (.pem) và **Security Group** (mở port 22 cho SSH).
  - Kết nối thành công vào EC2 qua **SSH** từ terminal: `ssh -i "key.pem" ec2-user@<public-ip>`.
  - Kiểm tra máy chủ đang hoạt động, cài thử **Nginx** và truy cập qua IP public.

- **Ôn tập kiến thức nền tảng EC2**:

  - Hiểu các thành phần cốt lõi của EC2: **AMI**, **Instance Type**, **Key Pair**, **Security Group**, **Elastic IP**.
  - Nắm được quy trình launch → connect → stop/terminate một EC2 instance.
  - Thực hành dọn dẹp tài nguyên sau khi xong để tránh phát sinh chi phí.
