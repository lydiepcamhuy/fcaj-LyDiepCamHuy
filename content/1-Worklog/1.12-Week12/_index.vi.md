---
title: "Nhật ký Tuần 12"
date: 2026-12-22
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu Tuần 12:

- Hoàn thiện truy vấn RAG theo tài liệu cụ thể ngay trong khung soạn chat.
- Đóng gói kho Hugo cá nhân `fcaj-report`, gộp tài liệu chung của Project V và sửa đường dẫn ảnh cục bộ.
- Kiểm tra bản xem trước Hugo và đẩy bản báo cáo đã đồng bộ cuối cùng lên GitHub.

### Công việc thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra nạp tài liệu lên Amazon S3 <br> - Đối chiếu embedding từng đoạn và kết quả truy xuất với Amazon RDS PostgreSQL 16 (`pgvector`) | 23/12/2026 | 23/12/2026 | Ghi chú tích hợp S3 & RDS |
| 3 | - Thêm bộ chọn tài liệu cụ thể trong khung soạn chat cho truy vấn RAG theo phạm vi <br> - Kiểm chứng độ bám ngữ cảnh và đảm bảo truy vấn chỉ giới hạn trong tài liệu đã chọn | 30/12/2026 | 30/12/2026 | Ghi chú Chat Composer & RAG |
| 4 | - **Thực hành:** <br>&emsp; + Sao chép template sạch vào `fcaj-report` không mang lịch sử `.git` cũ <br>&emsp; + Gộp `project-v-shared-pack` (`2-Proposal`, `5-Workshop`, `static/files`, `static/images`) <br>&emsp; + Chạy xem trước cục bộ với `hugo.exe server -D` | 31/12/2026 | 31/12/2026 | Workspace cục bộ `fcaj-report` |
| 5 | - Sửa đường dẫn ảnh proposal từ `/fcaj-LyDiepCamHuy/images/...` về `/fcaj-LyDiepCamHuy/images/...` để tránh 404 <br> - Rà soát lại `1-Worklog` (`1.5`–`1.12`), `6-Self-evaluation` và `7-Feedback` | 31/12/2026 | 31/12/2026 | `content/2-Proposal/_index.md` |
| 6 | - Gom thay đổi sạch, commit và push lên `https://github.com/lydiepcamhuy/fcaj-LyDiepCamHuy` <br> - Xác nhận toàn bộ ảnh, PDF và mục Markdown hiển thị đúng trên trạng thái repo cuối | 31/12/2026 | 31/12/2026 | Kho lưu trữ GitHub |

### Thành tựu Tuần 12:

- Hoàn thiện tính năng chọn tài liệu cho RAG theo phạm vi dựa trên lưu trữ S3 và truy xuất PostgreSQL `pgvector`.
- Đóng gói gọn kho Hugo `fcaj-report` đã gộp tài liệu chung và sửa đường dẫn ảnh để sơ đồ hiển thị chuẩn.
- Hoàn tất toàn bộ nhật ký từ Tuần 5 đến Tuần 12 và đồng bộ bản cuối lên GitHub cá nhân.