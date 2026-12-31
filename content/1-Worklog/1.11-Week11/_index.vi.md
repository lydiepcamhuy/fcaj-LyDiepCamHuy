---
title: "Nhật ký Tuần 11"
date: 2026-12-15
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu Tuần 11:

- Đồng bộ tài liệu chung của Project V (`2-Proposal`, `5-Workshop`), sơ đồ kiến trúc và ước tính ngân sách.
- Xác thực quy trình triển khai không dùng SSH bằng GitHub Actions OIDC và AWS Systems Manager Run Command.
- Chuẩn bị kịch bản quay video demo gồm đăng nhập, cấu hình BYOK, chạy truy vấn và kiểm tra telemetry.

### Công việc thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Đối chiếu nội dung `project-v-shared-pack` <br> - Kiểm tra sự thống nhất giữa mô tả kiến trúc, danh sách dịch vụ AWS và bảng ngân sách (`project-v-budget`) | 15/12/2026 | 15/12/2026 | `2-Proposal`, `5-Workshop` |
| 3 | - Kiểm tra liên kết GitHub Actions OIDC trên AWS Console và file workflow <br> - Đảm bảo không lưu khóa truy cập AWS tĩnh trong GitHub Secrets | 17/12/2026 | 17/12/2026 | Tài liệu GitHub Actions OIDC |
| 4 | - **Thực hành:** <br>&emsp; + Rà soát các bước cập nhật container qua SSM Run Command <br>&emsp; + Kiểm tra bắt buộc IMDSv2 và độ sẵn sàng của máy chủ EC2 <br>&emsp; + Xác nhận giả định TLS/reverse proxy của Caddy | 18/12/2026 | 18/12/2026 | Tài liệu AWS Systems Manager |
| 5 | - Chuẩn bị kịch bản demo: <br>&emsp; + Đăng nhập và gửi khóa API BYOK <br>&emsp; + Kiểm tra streaming đa tác tử và failover <br>&emsp; + Xem telemetry và log | 19/12/2026 | 19/12/2026 | Danh sách kiểm tra demo |
| 6 | - Cập nhật tệp sơ đồ kiến trúc (`project-v-architecture.png`) <br> - Kiểm tra các file đính kèm và đường dẫn ảnh trong báo cáo | 21/12/2026 | 21/12/2026 | `static/fcaj-LyDiepCamHuy/images/` |

### Thành tựu Tuần 11:

- Thống nhất tài liệu proposal/workshop, thông số dịch vụ AWS và bảng chi phí thành một mạch trình bày nhất quán.
- Xác minh triển khai không khóa tĩnh bằng GitHub Actions OIDC và cập nhật container qua SSM Run Command.
- Chuẩn bị kịch bản walkthrough rõ ràng cho luồng đăng nhập, cấu hình BYOK, truy vấn và kiểm tra telemetry.
- Làm mới sơ đồ kiến trúc và kiểm tra tài nguyên hỗ trợ trước giai đoạn hoàn thiện cuối.