+++
title = "Đề xuất dự án"
date = 2026-06-26
weight = 2
chapter = false
+++

# Đề xuất dự án

## Tổng quan

VideoPlatform là nền tảng chia sẻ và tìm kiếm video theo ngữ nghĩa. Trong FCAJ, tôi thiết kế và triển khai pipeline CI/CD theo hướng AWS-native cho 2 service backend:

- `api_service` (NestJS GraphQL)
- `search_service` (FastAPI + vector search)

## Mục tiêu

- Xây dựng luồng CI/CD đầy đủ: GitHub -> CodeBuild -> ECR -> S3 -> SSM -> EC2
- Tách backend thành 2 microservice giao tiếp qua gRPC và RabbitMQ
- Áp dụng best practice bảo mật: IAM Role, Secrets Manager, IMDSv2, image scan
- Hoàn thiện giám sát bằng CloudWatch logs, alarms, dashboard

## Bài toán cần giải quyết

Trước dự án:

- Backend monolith coupling cao, khó scale.
- Deploy thủ công (SSH + pull + restart), chậm và dễ lỗi.
- Monitoring còn yếu.
- Secret xử lý qua `.env` local.

## Kiến trúc giải pháp

![Sơ đồ kiến trúc](/images/workshop/architecture-overview.svg)

Các thành phần chính:

- AWS CodeBuild cho tự động build
- Amazon ECR cho registry image
- Amazon S3 cho deployment artifact
- AWS SSM để trigger lệnh từ xa trên EC2
- EC2 chạy Postgres, Redis, Qdrant, RabbitMQ, api_service, search_service

## Timeline

| Giai đoạn | Nội dung | Deliverable |
|---|---|---|
| Tuần 2-3 | Nền tảng AWS và setup EC2 | EC2 ổn định với IAM role |
| Tuần 4-6 | Khảo sát codebase và chuẩn hóa workflow | Bộ tài liệu chuẩn và quy trình session |
| Tuần 7-9 | Tạo artifact CI/CD và kế hoạch refactor | Dockerfile, buildspec, deploy script |
| Tuần 10 | Chạy CodeBuild thực tế và fix bug | Build pass cho cả 2 service |
| Tuần 11 | Verify end-to-end và hardening | Hệ thống production-like hoạt động ổn định |
| Tuần 12 | Hoàn thiện tài liệu và bàn giao | Báo cáo cuối kỳ và repo sẵn sàng kế thừa |

## Ngân sách

Ước tính sau Free Tier: khoảng 23 USD/tháng.

## Rủi ro và giảm thiểu

- Lỗi build/script -> pre-flight check + chạy build lặp sớm
- Lộ secret -> chỉ inject secret runtime từ Secrets Manager
- Downtime -> smoke test + rollback + backup
- Lệch nhánh -> quy trình pull request và rebase định kỳ

