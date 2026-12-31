---
title: "Nhật ký Tuần 6"
date: 2026-11-10
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu Tuần 6:

- Xây dựng khung API Express cốt lõi kèm xác thực và xử lý lỗi tập trung.
- Chuẩn bị ranh giới mạng VPC, security group và giả định proxy cho lưu lượng HTTPS sau Caddy trên EC2.

### Công việc thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Xây dựng khung API Express và lớp xác thực: <br>&emsp; + Cấu trúc router theo module <br>&emsp; + Middleware xác thực và kiểm tra token <br>&emsp; + Vùng bắt lỗi tập trung <br>&emsp; + Endpoint kiểm tra sức khỏe (`healthcheck`) | 10/11/2026 | 10/11/2026 | Ghi chú API Backend |
| 3 | - Thực hành mạng VPC trên AWS Management Console: <br>&emsp; + Kiểm tra subnet công khai/riêng tư và route table <br>&emsp; + Rà soát security group (mở 80/443 công khai, đóng SSH cổng 22 mặc định) | 11/11/2026 | 11/11/2026 | Tài liệu AWS VPC & EC2 |
| 4 | - Kiểm thử luồng đăng nhập/phiên cục bộ <br> - Kiểm tra CORS và header bảo mật <br> - Xác minh hành vi `trust proxy` trước khi đi qua reverse proxy Caddy | 13/11/2026 | 13/11/2026 | Ghi chú Express & Caddy |
| 5 | - Đồng bộ nhánh tính năng với kho lưu trữ chung <br> - Viết commit rõ ràng cho khung API <br> - Chia sẻ hướng dẫn chạy cục bộ cho nhóm | 15/11/2026 | 15/11/2026 | Lịch sử PR GitHub |

### Thành tựu Tuần 6:

- Hoàn thiện khung API Express gọn gàng với middleware xác thực, xử lý lỗi tập trung và endpoint healthcheck.
- Xác nhận tư duy mạng VPC và nguyên tắc giới hạn cổng vào trước khi chạy sau Caddy HTTPS trên EC2.
- Kiểm chứng hành vi xác thực và header proxy cục bộ trước khi ghép luồng streaming và điều phối đa tác tử.
- Giữ các nhánh Git đồng bộ và ghi nhận tài liệu thiết lập để cả nhóm dễ phối hợp.