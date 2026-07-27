+++
title = "Worklog Tuần 10"
date = 2026-07-17
weight = 10
chapter = false
pre = "<b>1.9.</b>"
+++

## Mục tiêu tuần 10

- Chạy CodeBuild thực tế lần đầu.
- Fix toàn bộ lỗi build đến khi cả 2 service pass.

## Kết quả nổi bật

- Cấu hình `build-api-service` và `build-search-service`.
- Fix 4 lỗi chính: `.dockerignore`, thiếu `requirements.txt`, Prisma schema bị comment, sai cwd ở post-build.
- Build pass và trigger deploy qua SSM thành công.

