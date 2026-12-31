---
title: "Nhật ký Tuần 7"
date: 2026-11-17
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu Tuần 7:

- Bảo vệ khóa BYOK do người dùng cung cấp bằng mã hóa mạnh khi lưu trữ.
- Triển khai ghi log telemetry theo từng model, kiểm soát hạn mức ngày, streaming SSE đa tác tử có thể hủy và chuyển đổi dự phòng (`failover`).
- Đồng bộ định dạng log JSON có cấu trúc với Amazon CloudWatch Logs (`/project-v/prod`) và driver `awslogs` của Docker.

### Công việc thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Triển khai vòng khóa mã hóa cục bộ bằng AES-256-GCM <br> - Xây dựng bộ ghi telemetry theo model và bộ kiểm soát hạn mức ngày `O(1)` <br> - **Thực hành:** <br>&emsp; + Kiểm tra mã hóa/giải mã hai chiều <br>&emsp; + Kiểm thử chặn khi chạm ngưỡng hạn mức | 17/11/2026 | 17/11/2026 | Ghi chú mã hóa & telemetry |
| 3 | - Triển khai streaming SSE đa tác tử hỗ trợ hủy qua `AbortController` <br> - Đảm bảo khi client ngắt kết nối thì yêu cầu phía trên được hủy và giải phóng tài nguyên kịp thời | 17/11/2026 | 17/11/2026 | Tài liệu SSE Streaming |
| 4 | - Biên dịch máy trạng thái LangGraph <br> - Triển khai bộ điều phối ý định (`supervisor router`) để phân luồng và rẽ nhánh đa tác tử | 19/11/2026 | 19/11/2026 | Ghi chú điều phối tác tử |
| 5 | - Mở endpoint streaming SSE đa tác tử <br> - Bổ sung định dạng failover khi nhà cung cấp LLM lỗi hoặc quá thời gian chờ | 19/11/2026 | 19/11/2026 | Ghi chú tích hợp API |
| 6 | - Đồng bộ cấu trúc JSON của `telemetry_logs` với Amazon CloudWatch Logs (`/project-v/prod`) và driver `awslogs` <br> - Rà soát giả định xoay vòng khóa trước khi tích hợp SSM Parameter Store | 21/11/2026 | 21/11/2026 | Tài liệu Amazon CloudWatch Logs |

### Thành tựu Tuần 7:

- Bảo vệ khóa API BYOK bằng mã hóa AES-256-GCM thay vì lưu khóa dạng văn bản thuần.
- Bổ sung theo dõi telemetry theo model và bộ kiểm soát hạn mức ngày `O(1)` giúp kiểm soát chi phí.
- Hoàn tất biên dịch máy trạng thái LangGraph và bộ điều phối ý định cho luồng đa tác tử.
- Cung cấp streaming SSE có thể hủy bằng `AbortController` cùng định dạng failover gọn khi gặp sự cố nhà cung cấp.
- Chuẩn hóa log JSON để gửi trực tiếp lên Amazon CloudWatch Logs (`/project-v/prod`) qua `awslogs`.