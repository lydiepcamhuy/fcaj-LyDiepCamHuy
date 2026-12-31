---
title: "Nhật ký Tuần 9"
date: 2026-12-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu Tuần 9:

- Tổng hợp số liệu telemetry trực tiếp và gắn trace xuyên suốt các bước thực thi.
- Cấu hình thời gian lưu log và mẫu truy vấn trên Amazon CloudWatch Logs Insights.
- Thu hẹp quyền IAM theo nguyên tắc tối thiểu cho EC2 instance profile.

### Công việc thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Tích hợp tổng hợp telemetry trực tiếp và lan truyền trace xuyên suốt luồng <br> - Đối chiếu số token, độ trễ và chuyển bước giữa giao diện và API <br> - Xử lý lại các ca biên của trace rollup | 02/12/2026 | 02/12/2026 | Ghi chú quan sát & tracing |
| 3 | - **Thực hành:** <br>&emsp; + Truy vấn sự kiện mẫu trên Amazon CloudWatch Logs Insights (`/project-v/prod`) <br>&emsp; + Cấu hình chính sách lưu log 7 ngày để kiểm soát chi phí <br>&emsp; + Kiểm tra phân tích log JSON có cấu trúc | 03/12/2026 | 03/12/2026 | Tài liệu Amazon CloudWatch Console |
| 4 | - Rà soát IAM policy của EC2 instance profile: <br>&emsp; + Giới hạn quyền đọc đúng các tham số SSM cần thiết <br>&emsp; + Khoanh vùng quyền gửi log CloudWatch <br>&emsp; + Giới hạn thao tác S3 trong bucket Knowledge Vault | 05/12/2026 | 05/12/2026 | Khuyến nghị bảo mật AWS IAM |
| 5 | - Chụp ảnh màn hình telemetry, trace và Console làm minh chứng kỹ thuật <br> - Cập nhật trạng thái công việc và ghi chú trên bảng theo dõi của nhóm | 07/12/2026 | 07/12/2026 | Bảng dự án & tài nguyên báo cáo |

### Thành tựu Tuần 9:

- Hoàn thiện tổng hợp telemetry trực tiếp và workflow trace giúp quan sát rõ từng lượt chạy tác tử.
- Thiết lập chính sách lưu CloudWatch Logs 7 ngày và kiểm chứng truy vấn Logs Insights để giữ chi phí hợp lý.
- Thu hẹp quyền IAM của EC2 instance profile theo hướng tối thiểu trên SSM Parameter Store, CloudWatch Logs và S3.
- Rút ngắn thời gian chẩn đoán độ trễ và lỗi định tuyến mà không cần mở phiên SSH trực tiếp lên máy chủ.