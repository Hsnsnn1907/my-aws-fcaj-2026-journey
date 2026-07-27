+++
title = "Project Proposal"
date = 2026-06-26
weight = 2
chapter = false
+++

# Project Proposal

## Project Overview

VideoPlatform is a semantic video search and sharing platform. During FCAJ, I designed and implemented an AWS-native CI/CD pipeline for two backend services:

- `api_service` (NestJS GraphQL)
- `search_service` (FastAPI + vector search)

## Objectives

- Build a full CI/CD path: GitHub -> CodeBuild -> ECR -> S3 -> SSM -> EC2
- Split backend into two microservices connected by gRPC and RabbitMQ
- Apply security best practices with IAM Role, Secrets Manager, IMDSv2, image scanning
- Add observability via CloudWatch logs, alarms, and dashboard

## Problem Statement

Before this project:

- Monolith backend had high coupling and scaling bottlenecks.
- Deployment was manual (SSH + pull + restart), slow and error-prone.
- Monitoring was weak.
- Secret handling relied on local `.env` files.

## Solution Architecture

![Solution architecture](/images/workshop/architecture-overview.svg)

Core services:

- AWS CodeBuild for build automation
- Amazon ECR for image registry
- Amazon S3 for deployment artifacts
- AWS SSM for remote execution on EC2
- EC2 running Postgres, Redis, Qdrant, RabbitMQ, api_service, search_service

## Timeline

| Phase | Scope | Deliverable |
|---|---|---|
| Week 2-3 | AWS fundamentals and EC2 setup | First stable EC2 host with IAM role |
| Week 4-6 | Codebase study and workflow standardization | Canonical docs and session process |
| Week 7-9 | CI/CD artifacts and refactor plan | Dockerfiles, buildspecs, deploy scripts |
| Week 10 | Live CodeBuild execution and bug fixing | Successful builds for both services |
| Week 11 | End-to-end verification and hardening | Healthy production-like deployment |
| Week 12 | Documentation and handover | Final report and maintainable repo |

## Budget

Estimated monthly cost after Free Tier: ~23 USD/month.

## Risks and Mitigation

- Build/script mistakes -> pre-flight checks + iterative build validation
- Secret leakage -> runtime-only secret injection from Secrets Manager
- Downtime -> smoke test + rollback path + backups
- Branch divergence -> pull-request workflow and regular rebase

