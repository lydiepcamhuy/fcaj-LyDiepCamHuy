---
title: "Nhật ký Tuần 5"
date: 2026-11-03
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu Tuần 5:

- Làm quen với AWS Management Console, AWS CLI và các rào chắn chi phí/bảo mật của kỳ thực tập.
- Chốt phạm vi dịch vụ AWS cho Project V và ánh xạ máy trạng thái thực thi LangGraph.
- Thiết lập quy ước quản lý biến môi trường và secret trước khi xây dựng các endpoint cốt lõi.

### Công việc thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Đăng nhập AWS Management Console <br> - Kiểm tra region mặc định (`ap-southeast-1`) và rà soát cảnh báo Free Tier/chi phí <br> - **Thực hành:** <br>&emsp; + Cấu hình `aws configure` trên máy cục bộ <br>&emsp; + Xác minh danh tính CLI và region đang hoạt động | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Rà soát ràng buộc tích hợp dịch vụ AWS cho Project V: <br>&emsp; + Compute (`t3.micro` EC2) <br>&emsp; + Database (`db.t4g.micro` RDS PostgreSQL 16 + `pgvector`) <br>&emsp; + Storage (EBS `gp3`, bucket S3 riêng tư) <br>&emsp; + Networking (quy tắc cô lập VPC) | 04/11/2026 | 04/11/2026 | Tài liệu Proposal Project V |
| 4 | - Ánh xạ máy trạng thái LangGraph: <br>&emsp; + Các trạng thái điều phối <br>&emsp; + Nhánh rẽ điều kiện <br>&emsp; + Điều kiện dừng <br>&emsp; + Chuyển giao giữa các tác tử | 04/11/2026 | 04/11/2026 | Ghi chú thiết kế Project V |
| 5 | - Chuẩn hóa quản lý secret và biến môi trường: <br>&emsp; + Giữ file `.env` cục bộ ngoài Git <br>&emsp; + Phác thảo quy ước đặt tên trong SSM Parameter Store (`/project-v/prod/*`) <br> - Rà soát yêu cầu mã hóa cho khóa BYOK | 04/11/2026 | 05/11/2026 | Tài liệu AWS Systems Manager |
| 6 | - Kiểm tra IAM role/user nền tảng <br> - Chốt danh sách dịch vụ mục tiêu (EC2, RDS, S3, SSM, CloudWatch Logs) <br> - Tóm tắt quyết định kiến trúc vào nhật ký tuần | 06/11/2026 | 06/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Thành tựu Tuần 5:

- Phân định rõ vai trò giữa kiểm tra trên web Console (quota, chi phí, log) và quy trình CLI/IaC (dựng lại hạ tầng đồng nhất).
- Chốt kiến trúc dịch vụ AWS cốt lõi cho Project V:
  - Amazon EC2 (`t3.micro`, Ubuntu 24.04 LTS)
  - Amazon RDS (PostgreSQL 16, `db.t4g.micro` kèm `pgvector`)
  - Amazon S3 (bucket Knowledge Vault riêng tư)
  - AWS Systems Manager (Parameter Store)
  - Amazon CloudWatch Logs
- Cấu hình AWS CLI cục bộ với region `ap-southeast-1` và kiểm thử các lệnh đọc cơ bản.
- Hoàn tất bản đồ máy trạng thái LangGraph làm nền tảng cho định tuyến và điều phối tác tử.
- Giảm sớm nguy cơ lộ thông tin xác thực bằng cách tách `.env` khỏi commit Git và chuẩn hóa tên tham số SSM.