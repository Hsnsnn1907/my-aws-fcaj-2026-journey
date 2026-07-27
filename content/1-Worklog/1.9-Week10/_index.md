+++
title = "Week 10 Worklog"
date = 2026-07-17
weight = 10
chapter = false
pre = "<b>1.9.</b>"
+++

## Week 10 Objectives

- Run first live CodeBuild pipelines.
- Resolve real build-time failures until both services pass.

## Highlights

- Configured `build-api-service` and `build-search-service`.
- Fixed four critical issues: `.dockerignore`, missing `requirements.txt` copy, commented Prisma schema, and post-build cwd mismatch.
- Achieved successful builds and SSM-triggered deployment flow.

