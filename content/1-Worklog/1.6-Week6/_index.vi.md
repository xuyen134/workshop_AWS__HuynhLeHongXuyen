---
title: "Worklog Tuần 6"
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Kích hoạt AWS Free Tier và làm quen với quản lý chi phí trên AWS.
- Theo dõi mức sử dụng tài nguyên và tối ưu hóa chi phí triển khai.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                                     | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | --------------------------------------------------------------------------------------------- | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Tìm hiểu AWS Free Tier: các dịch vụ miễn phí và giới hạn sử dụng hàng tháng.              | 25/05/2026   | 26/05/2026      |                                                                                               |
| 2   | - Cấu hình AWS Budgets và Cost Alerts để nhận thông báo khi chi phí vượt ngưỡng.             | 26/05/2026   | 27/05/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 3   | - Sử dụng AWS Cost Explorer và AWS Billing Dashboard để theo dõi mức sử dụng tài nguyên.     | 28/05/2026   | 29/05/2026      |                                                                                               |
| 4   | - Tìm hiểu các chiến lược tối ưu hóa chi phí: Reserved Instances, Savings Plans, Spot.       | 29/05/2026   | 30/05/2026      |                                                                                               |
| 5   | - Áp dụng các best practices tiết kiệm chi phí cho tài nguyên đang triển khai trong dự án.   | 30/05/2026   | 31/05/2026      |                                                                                               |

### Kết quả đạt được tuần 6:

- **AWS Free Tier và quản lý chi phí**:

  - Nắm rõ **AWS Free Tier** gồm 3 loại:
    - **Always Free**: Lambda (1 triệu requests/tháng), DynamoDB (25GB), CloudWatch (10 metrics)…
    - **12 Months Free**: EC2 t2.micro (750 giờ/tháng), S3 (5GB), RDS db.t2.micro (750 giờ)…
    - **Trials**: một số dịch vụ dùng thử trong thời gian ngắn.
  - Kích hoạt **AWS Free Tier alerts** để nhận cảnh báo khi sắp hết hạn mức miễn phí.

- **Cấu hình AWS Budgets & Cost Alerts**:

  - Tạo **Budget** trong AWS Budgets với ngưỡng $5/tháng.
  - Thiết lập **SNS Alert** gửi email khi chi phí thực tế hoặc dự báo vượt 80% ngưỡng.
  - Tạo **Free Tier Usage Budget** để theo dõi riêng các dịch vụ miễn phí.

- **Theo dõi chi phí với Cost Explorer**:

  - Sử dụng **AWS Cost Explorer** để xem biểu đồ chi phí theo dịch vụ, theo ngày, theo tháng.
  - Sử dụng **AWS Billing Dashboard** để xem tổng chi phí hiện tại và dự báo cuối tháng.
  - Nhận biết các dịch vụ đang tốn chi phí nhiều nhất (EC2, Data Transfer) và đưa ra biện pháp kiểm soát.

- **Tối ưu hóa chi phí triển khai**:

  - Hiểu và so sánh 4 mô hình pricing của EC2:
    - **On-Demand**: Linh hoạt, phù hợp workload ngắn hạn.
    - **Reserved Instances**: Cam kết 1–3 năm, giảm 30–70% so với On-Demand.
    - **Savings Plans**: Linh hoạt hơn RI, áp dụng cho Lambda và Fargate.
    - **Spot Instances**: Giá rẻ nhất (giảm 70–90%), nhưng có thể bị thu hồi bất cứ lúc nào.
  - Áp dụng: dừng EC2 khi không dùng, xóa Snapshots cũ, sử dụng S3 Lifecycle để chuyển dữ liệu lạnh sang Glacier.
  - Tổng kết chi phí của toàn bộ tài nguyên đã sử dụng trong dự án và lên kế hoạch tối ưu.
