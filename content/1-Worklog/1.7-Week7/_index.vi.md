---
title: "Worklog Tuần 7"
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Tìm hiểu Docker và quy trình đóng gói ứng dụng bằng Container.
- Thực hành xây dựng Docker Image và triển khai thông qua Dockerfile.
- Nghiên cứu quy trình CI/CD cơ bản.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                              | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | -------------------------------------------------------------------------------------- | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Tìm hiểu Docker: container là gì, sự khác biệt giữa Container và Virtual Machine.   | 01/06/2026   | 02/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Cài đặt Docker, viết Dockerfile và build Docker Image cho ứng dụng web đơn giản.   | 02/06/2026   | 03/06/2026      |                                                                                               |
| 3   | - Thực hành chạy Container từ Image, quản lý Container với Docker CLI.                | 03/06/2026   | 04/06/2026      |                                                                                               |
| 4   | - Tìm hiểu CI/CD cơ bản: khái niệm, lợi ích và các công cụ phổ biến (GitHub Actions). | 05/06/2026   | 06/06/2026      |                                                                                               |
| 5   | - Tìm hiểu Amazon ECR (Elastic Container Registry) và cách đẩy Image lên ECR.         | 06/06/2026   | 07/06/2026      |                                                                                               |

### Kết quả đạt được tuần 7:

- **Tìm hiểu Docker và Container**:

  - **Container** là đơn vị đóng gói phần mềm kèm theo toàn bộ dependencies (code, runtime, libraries, config) để đảm bảo ứng dụng chạy nhất quán trên mọi môi trường.
  - So sánh **Container vs Virtual Machine**:
    - VM: chạy toàn bộ OS, nặng, khởi động chậm (~phút).
    - Container: chia sẻ OS kernel của host, nhẹ, khởi động nhanh (~giây).
  - **Docker** là nền tảng phổ biến nhất để build, ship và run containers.
  - Các thành phần chính của Docker:
    - **Dockerfile**: script định nghĩa cách build Image.
    - **Docker Image**: template để tạo Container.
    - **Docker Container**: instance chạy từ Image.
    - **Docker Hub / ECR**: registry để lưu trữ và chia sẻ Image.

- **Thực hành xây dựng và chạy Docker**:

  - Viết **Dockerfile** cho một ứng dụng Python Flask:
    ```dockerfile
    FROM python:3.11-slim
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install -r requirements.txt
    COPY . .
    EXPOSE 5000
    CMD ["python", "app.py"]
    ```
  - Build Image: `docker build -t my-flask-app:latest .`
  - Chạy Container: `docker run -d -p 5000:5000 my-flask-app:latest`
  - Kiểm tra Container đang chạy: `docker ps`, xem log: `docker logs <container_id>`.

- **Nghiên cứu CI/CD cơ bản**:

  - **CI (Continuous Integration)**: tự động hóa quá trình build và test code khi push lên repository.
  - **CD (Continuous Delivery/Deployment)**: tự động hóa quá trình deploy lên môi trường staging/production.
  - Tìm hiểu **GitHub Actions**: cách viết workflow file (`.github/workflows/`) để tự động build và push Docker Image.
  - Làm quen với **Amazon ECR**: tạo repository, đăng nhập bằng `aws ecr get-login-password`, đẩy Image lên ECR.
