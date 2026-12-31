---
title: "Nhật ký Tuần 8"
date: 2026-11-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu Tuần 8:

- Kiểm chứng việc dựng và thu hồi hạ tầng AWS theo nhu cầu bằng IaC (`terraform apply` / `terraform destroy`).
- Xác minh kết nối mạng riêng tư giữa EC2 và Amazon RDS PostgreSQL 16 (`pgvector`).
- Kiểm tra cấu hình bảo mật lưu trữ đối tượng riêng tư cho bucket S3 Knowledge Vault.

### Công việc thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát cấu hình Terraform cho VPC, IAM instance profile của EC2 và bucket S3 Knowledge Vault riêng tư <br> - Kiểm tra bảo vệ S3: mã hóa AES-256, Block Public Access và `BucketOwnerEnforced` | 24/11/2026 | 24/11/2026 | Tài liệu Terraform & Amazon S3 |
| 3 | - Kiểm tra cấu hình Amazon RDS PostgreSQL 16 (`db.t4g.micro`): <br>&emsp; + Lưu trữ `gp3` được mã hóa <br>&emsp; + `publicly_accessible = false` <br>&emsp; + Cổng `5432` chỉ mở cho security group của EC2 | 25/11/2026 | 25/11/2026 | Tài liệu Amazon RDS |
| 4 | - **Thực hành:** <br>&emsp; + Chạy `terraform plan` và `terraform apply` trên môi trường thử nghiệm <br>&emsp; + Xác minh kết nối riêng tư API ↔ RDS trong VPC <br>&emsp; + Kiểm thử tải lên và đọc tài liệu mẫu trên S3 | 27/11/2026 | 27/11/2026 | AWS CLI & Management Console |
| 5 | - Kiểm thử đầu-cuối luồng streaming đa tác tử và failover trên cụm thử nghiệm <br> - Kiểm tra log container và healthcheck lúc khởi động | 28/11/2026 | 28/11/2026 | Ghi chú tích hợp Project V |
| 6 | - Chạy `terraform destroy` sau kiểm thử để đưa chi phí nhàn rỗi về gần `$0.00` <br> - Ghi nhận thời gian dựng/hủy (~5–8 phút) phục vụ tài liệu tối ưu chi phí | 29/11/2026 | 29/11/2026 | Nhật ký kiểm soát chi phí |

### Thành tựu Tuần 8:

- Xác nhận bản thiết kế Terraform có thể dựng và thu hồi toàn bộ stack AWS của Project V trong khoảng 5–8 phút.
- Đảm bảo cô lập VPC riêng tư giữa máy chủ EC2 và RDS PostgreSQL 16 (`pgvector`), không mở cổng `5432` ra internet.
- Kiểm chứng bucket S3 Knowledge Vault bật mã hóa AES-256, `BucketOwnerEnforced` và chặn toàn bộ truy cập công khai.
- Hoàn tất kiểm thử tích hợp streaming, cơ sở dữ liệu và S3 trong khi giữ chi phí thử nghiệm thấp nhờ `terraform destroy`.