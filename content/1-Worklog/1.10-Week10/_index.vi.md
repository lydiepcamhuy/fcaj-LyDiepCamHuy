---
title: "Nhật ký Tuần 10"
date: 2026-12-08
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu Tuần 10:

- Cứng hóa xác thực, giới hạn tần suất (rate limit) và bộ kiểm soát hạn mức trước đợt rà soát cuối.
- Hỗ trợ ghi đè nhà cung cấp mô hình thủ công và sắp xếp thứ tự ưu tiên trong các module streaming/model.
- Đồng bộ các khóa cấu hình cập nhật lên AWS Systems Manager Parameter Store dưới dạng `SecureString`.

### Công việc thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Triển khai API ghi đè provider thủ công và thứ tự ưu tiên <br> - Cập nhật module streaming và chọn model để áp dụng cấu hình ghi đè ổn định | 08/12/2026 | 08/12/2026 | Ghi chú định tuyến model |
| 3 | - Bổ sung lớp bảo vệ xác thực và rate limit cho production <br> - Hoàn thiện `server/.env.example` với đầy đủ biến môi trường và mô tả | 08/12/2026 | 08/12/2026 | Ghi chú bảo mật & cấu hình |
| 4 | - **Thực hành:** <br>&emsp; + Đồng bộ khóa cấu hình mới từ `server/.env.example` lên AWS SSM Parameter Store (`/project-v/prod/*`) <br>&emsp; + Lưu mục nhạy cảm dạng `SecureString` và kiểm tra phiên bản tham số | 10/12/2026 | 10/12/2026 | Tài liệu AWS Systems Manager |
| 5 | - Kiểm tra giả định cứng hóa reverse proxy cho Caddy HTTPS trên EC2 <br> - Rà soát quy tắc CORS, giới hạn kích thước request và cấu trúc lỗi | 11/12/2026 | 11/12/2026 | Ghi chú Caddy & Express |
| 6 | - Kiểm thử phản hồi rate limit và xử lý vượt hạn mức <br> - Chạy kiểm tra che giấu dữ liệu nhạy cảm để không rò rỉ khóa/token trong log hoặc phản hồi | 12/12/2026 | 12/12/2026 | Danh sách kiểm tra bảo mật |

### Thành tựu Tuần 10:

- Bổ sung tính năng ghi đè nhà cung cấp mô hình thủ công và thứ tự ưu tiên giúp chủ động điều phối khi lỗi hoặc biến động chi phí.
- Cứng hóa xác thực và rate limit cho production đồng thời hoàn thiện `server/.env.example` để tái lập môi trường dễ dàng.
- Đồng bộ tham số cập nhật lên AWS SSM Parameter Store (`SecureString`) có thể truy vết phiên bản.
- Xác nhận xử lý vượt hạn mức và cơ chế lọc dữ liệu nhạy cảm trước khi xuất ra log hoặc API.