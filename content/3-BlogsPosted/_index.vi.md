+++
title = "Bài blog đã đăng"
date = 2026-07-01
weight = 3
chapter = false
+++

# Bài blog đã đăng

| STT | Chủ đề | Tóm tắt | Link |
|---|---|---|---|
| 1 | Xây dựng CI/CD với AWS CodeBuild + ECR + S3 + SSM | Triển khai end-to-end cho microservice Node.js và Python trong khoảng 5 phút, kèm các lỗi build thường gặp và cách xử lý. | Placeholder (sẽ cập nhật sau) |
| 2 | Tối ưu Docker bằng multi-stage build và ECR scan-on-push | Giảm dung lượng image từ ~1.2 GB xuống ~280 MB, tăng tốc build/pull và đảm bảo runtime image reproducible. | Placeholder (sẽ cập nhật sau) |
| 3 | Zero-secret deployment với Secrets Manager + IAM Role + IMDSv2 | Loại bỏ secret tĩnh khỏi quy trình deploy `.env`, xử lý an toàn secret nhiều dòng như private key. | Placeholder (sẽ cập nhật sau) |

## Điểm kỹ thuật chính

- Tách project CodeBuild theo path filter cho monorepo
- Mẫu Docker multi-stage cho Node.js và Python
- Parse secret bằng Python JSON để tránh lỗi newline
- Bắt buộc IMDSv2 và dùng IAM role credential tạm thời

