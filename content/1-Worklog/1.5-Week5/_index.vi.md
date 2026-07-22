---
title: "Worklog Tuần 5"
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Tìm hiểu dịch vụ AWS Lambda và mô hình Serverless trên AWS.
- Nghiên cứu dịch vụ Amazon Bedrock trên AWS.
- Thực hành gọi model AI thông qua Bedrock.
- Tổng hợp kiến thức và thực hiện các bài lab liên quan đến Lambda và Bedrock.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                                    | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | -------------------------------------------------------------------------------------------- | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Tìm hiểu mô hình Serverless và dịch vụ AWS Lambda: trigger, runtime, execution role.      | 18/05/2026   | 19/05/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Nghiên cứu chuyên sâu về Amazon Bedrock: Foundation Models, Prompt Engineering.            | 19/05/2026   | 20/05/2026      |                                                                                               |
| 3   | - Thực hành gọi model AI qua Bedrock: InvokeModel API, Converse API với các model khác nhau. | 20/05/2026   | 21/05/2026      |                                                                                               |
| 4   | - Thực hiện lab: Xây dựng serverless function với Lambda kết hợp Bedrock để xử lý văn bản.  | 22/05/2026   | 23/05/2026      |                                                                                               |
| 5   | - Tổng hợp kiến thức Lambda & Bedrock, hoàn thành toàn bộ bài lab trong tuần.               | 23/05/2026   | 24/05/2026      |                                                                                               |

### Kết quả đạt được tuần 5:

- **Tìm hiểu AWS Lambda và mô hình Serverless**:

  - **AWS Lambda** là dịch vụ serverless cho phép chạy code mà không cần quản lý server. Chỉ trả tiền cho thời gian code thực sự chạy.
  - Hiểu các thành phần của Lambda:
    - **Trigger**: sự kiện kích hoạt Lambda (API Gateway, S3, EventBridge, SQS, DynamoDB Streams…).
    - **Runtime**: ngôn ngữ thực thi (Python, Node.js, Java, Go…).
    - **Execution Role**: IAM Role cấp quyền cho Lambda truy cập các dịch vụ AWS khác.
    - **Timeout** (tối đa 15 phút) và **Memory** (128MB – 10GB).
  - Tạo Lambda function từ scratch và test bằng **Test Event** trong Console.

- **Nghiên cứu Amazon Bedrock chuyên sâu**:

  - Nắm được các **Foundation Models** phổ biến trên Bedrock: `anthropic.claude-3-5-sonnet`, `amazon.titan-text-express-v1`, `meta.llama3-8b-instruct-v1`.
  - Hiểu **Prompt Engineering** cơ bản: cách viết prompt rõ ràng, cung cấp context và ví dụ (few-shot) để cải thiện chất lượng output.
  - Tìm hiểu **Bedrock Knowledge Base**: kết hợp RAG (Retrieval-Augmented Generation) để trả lời dựa trên dữ liệu riêng.

- **Thực hành gọi model AI qua Bedrock**:

  - Sử dụng **InvokeModel API** trong Lambda (Python + boto3) để gọi Claude model với payload JSON.
  - Thử nghiệm **Converse API** — giao diện chuẩn hóa để gọi nhiều model khác nhau với cùng một cú pháp.
  - Xử lý response streaming và non-streaming từ Bedrock.

- **Hoàn thành các bài lab Lambda & Bedrock**:

  - Lab 1: Lambda xử lý text — Nhận văn bản từ event → gọi Bedrock Claude → trả về bản tóm tắt.
  - Lab 2: Lambda + S3 trigger → đọc file text từ S3 → gọi Bedrock để phân tích nội dung → lưu kết quả vào S3.
  - Tổng hợp kiến thức và viết báo cáo học tuần cho nhóm.
