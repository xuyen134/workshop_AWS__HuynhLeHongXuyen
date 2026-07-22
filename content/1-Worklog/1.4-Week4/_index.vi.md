---
title: "Worklog Tuần 4"
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Nghiên cứu dịch vụ Amazon EC2 nâng cao.
- Khám phá Amazon Bedrock và các tính năng AI trên AWS.
- Thực hành xây dựng ứng dụng đơn giản sử dụng Lambda và Bedrock.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                               | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | --------------------------------------------------------------------------------------- | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Nghiên cứu EC2 nâng cao: AMI tùy chỉnh, Auto Scaling Group, Load Balancer.            | 11/05/2026   | 12/05/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Tìm hiểu Amazon Bedrock: khái niệm, các Foundation Models được hỗ trợ.               | 13/05/2026   | 14/05/2026      |                                                                                               |
| 3   | - Khám phá các tính năng AI trên AWS: Text generation, Summarization, Image generation. | 14/05/2026   | 15/05/2026      |                                                                                               |
| 4   | - Thực hành gọi Amazon Bedrock API đơn giản qua AWS Console và SDK.                    | 15/05/2026   | 16/05/2026      |                                                                                               |
| 5   | - Thực hành xây dựng ứng dụng đơn giản sử dụng AWS Lambda kết hợp với Amazon Bedrock.  | 16/05/2026   | 17/05/2026      |                                                                                               |

### Kết quả đạt được tuần 4:

- **Nghiên cứu EC2 nâng cao**:

  - Hiểu cách tạo **Custom AMI** từ một EC2 instance đang chạy để tái sử dụng cấu hình.
  - Nắm được **Auto Scaling Group (ASG)**: tự động thêm/bớt EC2 instance dựa trên Load/Schedule/Predictive policies.
  - Tìm hiểu **Application Load Balancer (ALB)**: phân tải traffic HTTP/HTTPS đến các EC2 instance trong ASG.
  - Hiểu **Launch Template** và cách kết hợp ASG + ALB để xây dựng hệ thống có **High Availability**.

- **Khám phá Amazon Bedrock**:

  - **Amazon Bedrock** là dịch vụ managed AI cho phép truy cập các **Foundation Models (FM)** từ nhiều nhà cung cấp như Anthropic (Claude), Meta (Llama), Amazon (Titan) mà không cần xây dựng hạ tầng AI riêng.
  - Tìm hiểu các tính năng chính:
    - **Text Generation**: sinh văn bản, viết content, tóm tắt tài liệu.
    - **Conversational AI**: xây dựng chatbot, trợ lý ảo.
    - **Image Generation**: tạo hình ảnh từ văn bản (Stable Diffusion, Titan Image).
    - **Embeddings**: tạo vector embedding cho ứng dụng semantic search.
  - Kích hoạt model access trong Bedrock Console và thử nghiệm qua **Playground**.

- **Thực hành Lambda + Bedrock**:

  - Tạo **AWS Lambda function** (Python) với IAM role có quyền `bedrock:InvokeModel`.
  - Gọi Amazon Bedrock API trong Lambda để gửi prompt và nhận response từ **Claude model**.
  - Kiểm tra kết quả trong CloudWatch Logs và xử lý response JSON.
  - Hiểu cách kết hợp Lambda + API Gateway + Bedrock để xây dựng **serverless AI API** đơn giản.
