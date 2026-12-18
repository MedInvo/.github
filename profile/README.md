# MedInvo

A pharma inventory application built end to end as a DevOps exercise: from `docker compose` on a laptop to AWS EKS.

## What's here

| Repo | What it holds |
|---|---|
| [infra](https://github.com/MedInvo/infra) | Terraform modules for VPC, ECR, IAM, EKS, RDS and the AWS Load Balancer Controller |
| [gitops](https://github.com/MedInvo/gitops) | Argo CD Applications and Helm charts that define the deployed state |
| [backend](https://github.com/MedInvo/backend) | Two FastAPI microservices, product and order, backed by PostgreSQL |
| [frontend](https://github.com/MedInvo/frontend) | React 19 + Vite interface, built and served from nginx |

## How it ships

GitHub Actions runs the tests and Trivy image scans, builds and pushes images to Amazon ECR, then commits the new tag to the GitOps repo. Argo CD reconciles the cluster from that repo, and the External Secrets Operator pulls credentials from AWS Secrets Manager.

It runs as a development environment with operator-triggered Argo CD sync. The point of the project is to understand each stage and how it fails, not to claim production scale.

Built and maintained by [Upendra Eemani](https://github.com/Upendra2024).
