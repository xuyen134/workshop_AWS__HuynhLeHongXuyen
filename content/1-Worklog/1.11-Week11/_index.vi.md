---
title: "Worklog Tuần 11"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Tìm hiểu các giải pháp Cloud Native trên AWS.
- Hoàn thiện bài thực hành về CI/CD và ECS.
- Trao đổi với người hướng dẫn để hoàn thiện quy trình triển khai.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc                                                                                           | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                                |
| --- | --------------------------------------------------------------------------------------------------- | ------------ | --------------- | --------------------------------------------------------------------------------------------- |
| 1   | - Tìm hiểu các giải pháp Cloud Native trên AWS: microservices, service mesh, event-driven.          | 29/06/2026   | 30/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Tìm hiểu AWS App Mesh, Amazon API Gateway và Amazon EventBridge trong kiến trúc cloud-native.     | 30/06/2026   | 01/07/2026      |                                                                                               |
| 3   | - Hoàn thiện bài thực hành CI/CD: review Pipeline, fix lỗi, tối ưu buildspec và task definition.   | 01/07/2026   | 02/07/2026      |                                                                                               |
| 4   | - Hoàn thiện bài thực hành ECS: tối ưu Service, thêm Auto Scaling, cấu hình Health Check.          | 03/07/2026   | 04/07/2026      |                                                                                               |
| 5   | - Trao đổi với người hướng dẫn (mentor) để review quy trình triển khai và nhận phản hồi cải thiện. | 04/07/2026   | 05/07/2026      |                                                                                               |

### Kết quả đạt được tuần 11:

- **Tìm hiểu giải pháp Cloud Native trên AWS**:

  - **Cloud Native** là cách tiếp cận xây dựng và chạy ứng dụng tận dụng tối đa lợi thế của môi trường điện toán đám mây.
  - Các nguyên tắc Cloud Native:
    - **Microservices**: chia ứng dụng lớn thành các service nhỏ độc lập, mỗi service có thể deploy và scale riêng.
    - **Containers**: đóng gói service bằng Docker để đảm bảo tính nhất quán.
    - **CI/CD**: tự động hóa build, test, deploy.
    - **Observability**: logging, metrics, tracing để hiểu trạng thái hệ thống.
  - Tìm hiểu **AWS App Mesh**: service mesh giúp kiểm soát traffic giữa các microservice trên ECS.
  - Tìm hiểu **Amazon EventBridge**: event bus để kết nối các service theo mô hình event-driven, giảm coupling.

- **Hoàn thiện CI/CD và ECS**:

  - Review và tối ưu hóa **buildspec.yml**: thêm caching layer để giảm thời gian build.
  - Cấu hình **ECS Service Auto Scaling**: scale out khi CPU > 70%, scale in khi CPU < 30%.
  - Thêm **Health Check** cho ECS Task: kiểm tra endpoint `/health` mỗi 30 giây.
  - Test toàn bộ Pipeline từ code push → auto deploy lên ECS → monitoring trên CloudWatch.
  - Kiểm tra **Blue/Green Deployment**: deploy phiên bản mới, kiểm tra, chuyển 100% traffic.

- **Trao đổi với người hướng dẫn**:

  - Báo cáo tiến độ dự án và kết quả các bài thực hành với mentor tại FCJ.
  - Nhận phản hồi và góp ý về kiến trúc hệ thống, cách tổ chức code và IAM permissions.
  - Cải thiện Workshop cá nhân dựa trên góp ý của mentor: bổ sung phần diagram kiến trúc và giải thích chi tiết hơn từng bước.
  - Xác nhận kế hoạch công việc tuần cuối để đảm bảo hoàn thành đúng tiến độ.
