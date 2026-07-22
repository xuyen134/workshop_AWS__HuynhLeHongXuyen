---
title: "Worklog Tuần 12"
weight: 2
chapter: false
pre: " <b> 1.12 </b> "
---

### Mục tiêu tuần 12:

- Làm workshop và worklog dựa vào mẫu GitHub.
- Tiếp tục triển khai và hoàn thành dự án AWS.
- Tổng hợp thông tin làm báo cáo thực tập.
- Tổng hợp và làm phiếu nhận xét, đánh giá thực tập.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                                              | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------------------------------------------------------ | ------------ | --------------- | -------------- |
| 1   | - Hoàn thiện Workshop cá nhân dựa trên mẫu GitHub, kiểm tra lại toàn bộ nội dung và hình ảnh.         | 06/07/2026   | 07/07/2026      |                |
| 2   | - Hoàn thiện Worklog 12 tuần, cập nhật đầy đủ mục tiêu, công việc và kết quả đạt được.                | 07/07/2026   | 08/07/2026      |                |
| 3   | - Triển khai và kiểm thử hoàn chỉnh dự án AWS; đảm bảo toàn bộ tính năng hoạt động đúng.              | 08/07/2026   | 09/07/2026      |                |
| 4   | - Tổng hợp thông tin và viết hoàn chỉnh Báo cáo thực tập tốt nghiệp.                                  | 09/07/2026   | 10/07/2026      |                |
| 5   | - Hoàn thành phiếu nhận xét, tự đánh giá thực tập; nộp đầy đủ hồ sơ kết thúc thực tập.               | 11/07/2026   | 12/07/2026      |                |

### Kết quả đạt được tuần 12:

- **Hoàn thiện Workshop cá nhân**:

  - Rà soát và cập nhật toàn bộ nội dung Workshop theo mẫu GitHub chuẩn của AWS First Cloud Journey.
  - Bổ sung hình ảnh, diagram kiến trúc, code snippets và giải thích chi tiết từng bước cho Workshop.
  - Kiểm tra các link nội dung, chính tả và định dạng Markdown để đảm bảo hiển thị đúng.
  - Deploy và test Workshop trên Hugo local server lần cuối trước khi nộp.

- **Hoàn thiện Worklog 12 tuần**:

  - Cập nhật đầy đủ và nhất quán toàn bộ 12 tuần worklog theo đúng chuẩn phiếu tiến độ.
  - Mỗi tuần có đầy đủ: Mục tiêu, Bảng công việc (ngày bắt đầu/hoàn thành), Kết quả đạt được chi tiết.
  - Đảm bảo ngày tháng khớp với thực tế thực tập từ **17/04/2026 đến 12/07/2026**.

- **Hoàn thành và triển khai dự án AWS**:

  - Kiểm thử end-to-end toàn bộ hệ thống **Batch-based Clickstream Analytics Platform**:
    - Frontend SDK gửi events → API Gateway → Lambda ingest → S3 raw storage.
    - EventBridge cron → Lambda ETL → PostgreSQL trên EC2.
    - R Shiny dashboards hiển thị analytics data.
  - Fix các lỗi phát hiện trong quá trình kiểm thử, tối ưu hóa hiệu suất.
  - Đảm bảo tất cả tài nguyên AWS được cấu hình đúng IAM role và Security Group.

- **Báo cáo và phiếu nhận xét**:

  - Tổng hợp toàn bộ kết quả thực tập và viết hoàn chỉnh **Báo cáo thực tập tốt nghiệp**.
  - Nội dung báo cáo gồm: giới thiệu đơn vị thực tập, mô tả công việc từng tuần, kết quả dự án, tự đánh giá và đề xuất.
  - Hoàn thành **Phiếu nhận xét, đánh giá thực tập** theo mẫu của trường HUTECH.
  - Tổng hợp và nộp đầy đủ hồ sơ kết thúc thực tập bao gồm: Báo cáo, Worklog, Workshop link, Phiếu tiến độ và Phiếu nhận xét.
  - Cảm ơn mentor và toàn thể team AWS First Cloud Journey đã hỗ trợ trong suốt kỳ thực tập.
