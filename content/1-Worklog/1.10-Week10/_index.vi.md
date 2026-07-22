---
title: "Worklog Tuần 10"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Ôn tập kiến thức về Docker, ECS, Lambda và CI/CD.
- Tham gia hoạt động học thuật, seminar hoặc workshop về AWS.
- Củng cố kỹ năng triển khai ứng dụng trên Cloud.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                                         | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | ------------------------------------------------------------------------------------------------- | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Ôn tập toàn bộ kiến thức Docker: Dockerfile, Image, Container, ECR.                             | 22/06/2026   | 23/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Ôn tập Amazon ECS (Fargate), CI/CD Pipeline, CloudWatch Monitoring.                             | 23/06/2026   | 24/06/2026      |                                                                                               |
| 3   | - Ôn tập Lambda, Serverless và Amazon Bedrock.                                                    | 24/06/2026   | 25/06/2026      |                                                                                               |
| 4   | - Tham gia seminar hoặc workshop về AWS do FCJ hoặc AWS tổ chức; ghi chép kiến thức.             | 26/06/2026   | 26/06/2026      |                                                                                               |
| 5   | - Củng cố kỹ năng triển khai: thực hành lại end-to-end deployment lên ECS qua CI/CD Pipeline.    | 27/06/2026   | 28/06/2026      |                                                                                               |

### Kết quả đạt được tuần 10:

- **Ôn tập Docker, ECS, Lambda, CI/CD**:

  - Hệ thống hóa lại toàn bộ kiến thức đã học từ tuần 7–9:
    - **Docker**: viết Dockerfile tốt hơn, tối ưu Image size bằng multi-stage build.
    - **Amazon ECS (Fargate)**: hiểu rõ hơn cách cấu hình Task Definition với multiple containers, IAM Task Role, environment variables từ Secrets Manager.
    - **CI/CD Pipeline**: ôn lại luồng Source → Build → Deploy, cách rollback khi deployment thất bại.
    - **Lambda**: ôn tập trigger types, cold start optimization, concurrency settings.
    - **Amazon Bedrock**: ôn tập các API gọi model, cách xử lý streaming response.

- **Tham gia Seminar/Workshop AWS**:

  - Tham dự buổi workshop/seminar do AWS First Cloud Journey tổ chức về chủ đề **Cloud-Native Architecture** trên AWS.
  - Nội dung được chia sẻ:
    - Xu hướng container hóa và microservices trong doanh nghiệp.
    - Cách kết hợp ECS, Lambda và API Gateway để xây dựng hệ thống cloud-native.
    - Best practices về bảo mật và cost optimization trong triển khai production.
  - Ghi chép kiến thức, đặt câu hỏi và thảo luận với speaker và các thực tập sinh khác.

- **Củng cố kỹ năng triển khai**:

  - Thực hành lại toàn bộ luồng triển khai từ đầu:
    - Viết Dockerfile → build và push Image lên ECR.
    - Tạo ECS Cluster, Task Definition, Service với Fargate.
    - Thiết lập CI/CD Pipeline với CodePipeline + CodeBuild + CodeDeploy.
    - Cấu hình CloudWatch Alarm để monitor ECS Service.
  - Phát hiện và fix lỗi gặp phải trong quá trình triển khai, rút kinh nghiệm.
  - Họp team offline để cập nhật tiến độ dự án và phân công công việc giai đoạn cuối.
