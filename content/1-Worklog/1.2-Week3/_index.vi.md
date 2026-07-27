+++
title = "Worklog Tuần 3"
date = 2026-05-29
weight = 3
chapter = false
pre = "<b>1.2.</b>"
+++

## Mục tiêu tuần 3

- Học kiến thức cốt lõi EC2 và mô hình IAM.
- Triển khai EC2 backend đầu tiên.
- Chuẩn bị IAM role cho tự động hóa deploy.

## Kết quả nổi bật

- Launch Ubuntu `t3.small` với security group (22/80/443).
- Tạo `EC2-Backend-Role` với quyền S3/ECR/SSM.
- Làm rõ khác biệt IAM User (key dài hạn) và IAM Role (credential tạm thời).

