---
title: "Worklog Tuần 9"
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Nghiên cứu quy trình CI/CD triển khai trên Amazon ECS.
- Xây dựng Pipeline tự động Build và Deploy ứng dụng.
- Tìm hiểu các công cụ Monitoring của AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                                        | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | ------------------------------------------------------------------------------------------------ | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Tìm hiểu Amazon ECS: Cluster, Task Definition, Service, Fargate vs EC2 launch type.           | 15/06/2026   | 16/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Nghiên cứu quy trình CI/CD trên ECS: CodePipeline, CodeBuild, CodeDeploy.                     | 16/06/2026   | 17/06/2026      |                                                                                               |
| 3   | - Xây dựng Pipeline tự động: Source (GitHub) → Build (CodeBuild) → Deploy (ECS).                | 18/06/2026   | 19/06/2026      |                                                                                               |
| 4   | - Tìm hiểu Amazon CloudWatch: Metrics, Logs, Alarms, Dashboards.                                | 19/06/2026   | 20/06/2026      |                                                                                               |
| 5   | - Thực hành cấu hình CloudWatch Alarm và AWS X-Ray để monitoring ứng dụng trên ECS.             | 20/06/2026   | 21/06/2026      |                                                                                               |

### Kết quả đạt được tuần 9:

- **Amazon ECS và CI/CD Pipeline**:

  - **Amazon ECS (Elastic Container Service)** là dịch vụ container orchestration được quản lý bởi AWS.
  - Hai launch type:
    - **EC2**: container chạy trên EC2 instances do mình quản lý.
    - **Fargate**: serverless — AWS quản lý toàn bộ infrastructure, chỉ cần định nghĩa CPU/Memory.
  - Các thành phần chính của ECS:
    - **Cluster**: nhóm tài nguyên compute (EC2 hoặc Fargate).
    - **Task Definition**: blueprint định nghĩa container image, CPU, Memory, IAM Role, environment variables.
    - **Service**: duy trì số lượng Task đang chạy và tích hợp với Load Balancer.

- **Xây dựng CI/CD Pipeline tự động**:

  - **AWS CodePipeline**: điều phối toàn bộ quy trình CI/CD.
  - **AWS CodeBuild**: build Docker Image từ source code và push lên ECR.
  - **AWS CodeDeploy** (Blue/Green với ECS): deploy phiên bản mới sang một set container mới → chuyển traffic khi thành công → xóa set cũ.
  - Luồng Pipeline đã xây dựng:
    1. **Source**: GitHub push code → CodePipeline trigger.
    2. **Build**: CodeBuild đọc `buildspec.yml` → `docker build` → `docker push` lên ECR.
    3. **Deploy**: CodeDeploy cập nhật ECS Service với Task Definition mới.
  - Kiểm tra Pipeline chạy thành công end-to-end từ commit đến deploy.

- **Tìm hiểu AWS Monitoring**:

  - **Amazon CloudWatch**:
    - **Metrics**: giám sát CPU Utilization, Memory, Request Count của ECS Service.
    - **Logs**: thu thập container logs từ ECS qua CloudWatch Log Groups.
    - **Alarms**: cảnh báo khi CPU > 80% trong 5 phút liên tiếp → gửi SNS notification.
    - **Dashboards**: tạo dashboard tổng quan để theo dõi sức khỏe hệ thống.
  - **AWS X-Ray**: distributed tracing để theo dõi request xuyên suốt các service, xác định bottleneck.
  - Cấu hình **Container Insights** cho ECS để có metrics chi tiết hơn về container.
