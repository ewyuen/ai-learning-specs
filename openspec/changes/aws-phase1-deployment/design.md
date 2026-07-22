# Technical Design: AWS Phase 1 Deployment Plan

## Context

The `generic-ai-agent` and `phase3` application comprises a FastAPI backend with static UI asset hosting, LlamaCloud vector search, and OpenTelemetry instrumentation via Arize Phoenix. Currently targeted for local/staging execution or Render deployment, the Phase 1 target transitions hosting to AWS App Runner and Amazon Bedrock to achieve low operational overhead and low token inference costs.

## Goals / Non-Goals

**Goals:**
* Serverless container execution on **AWS App Runner** (1 vCPU, 2 GB RAM) with auto-scaling and managed SSL/HTTPS.
* Primary LLM inference using **Amazon Bedrock** (`us.amazon.nova-lite-v1:0` Nova Lite model).
* Automated CI/CD deployment pipeline via **GitHub Actions** using AWS IAM OIDC federated authentication and ECR image registry.
* Secretless security for Bedrock access via App Runner Execution IAM Role.
* Maintain existing LlamaCloud vector database connection and Arize Phoenix trace collector integration.

**Non-Goals:**
* Multi-region active-active deployment (Phase 1 is single-region `us-east-1`).
* Provisioning custom VPC / ECS cluster / Load Balancer infrastructure (App Runner handles network infrastructure).

## Architecture & System Flow

```
                        ┌────────────────────────┐
                        │   GitHub Actions CI    │
                        └───────────┬────────────┘
                                    │ Push Docker Image (OIDC Auth)
                                    ▼
                        ┌────────────────────────┐
                        │       Amazon ECR       │
                        └───────────┬────────────┘
                                    │ Auto Deploy
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        AWS App Runner Service                          │
│                                                                        │
│   ┌────────────────────────────────────────────────────────────────┐   │
│   │                 FastAPI Container (Port 8000)                  │   │
│   │                                                                │   │
│   │  • /api/v1/*        ──────► Agent Execution & RAG Logic       │   │
│   │  • /                ──────► Static Vue/HTML UI Frontend        │   │
│   └────────┬──────────────────────┬──────────────────────┬─────────┘   │
└────────────┼──────────────────────┼──────────────────────┼─────────────┘
             │ IAM Role             │ HTTPS                │ OTel Spans
             ▼                      ▼                      ▼
   ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐
   │  Amazon Bedrock   │  │ LlamaCloud (Free) │  │   Arize Phoenix   │
   │ (Amazon Nova Lite)│  │ (Vector Database) │  │(Trace Dashboard)  │
   └───────────────────┘  └───────────────────┘  └───────────────────┘
```

## Decisions

1. **Compute Service: AWS App Runner over ECS Fargate or Lambda**
   * *Rationale:* App Runner provides fully managed container deployment, built-in HTTPS termination, auto-scaling, and simple ECR integration without requiring custom ALB, VPC, or complex ECS task definitions.
   * *Alternatives Considered:* AWS ECS Fargate (higher operational overhead for networking/ALB) and AWS Lambda with Function URLs (cold start constraints for heavy Python dependencies).

2. **Primary Foundation Model: Amazon Nova Lite (`us.amazon.nova-lite-v1:0`)**
   * *Rationale:* Nova Lite provides 300k context window at extremely low costs (~$0.06 / $0.24 per 1M tokens), drastically cutting inference fees while maintaining high response quality for agent tasks.
   * *Alternatives Considered:* Direct Anthropic Claude 3.5 Sonnet (higher cost profile). DeepSeek-R1 (`us.deepseek.r1-v1:0`) is retained as an optional fallback for complex reasoning.

3. **Authentication & Secret Management: IAM OIDC Provider & Execution Roles**
   * *Rationale:* Eliminates long-lived AWS IAM access keys in GitHub Secrets or environment variables. GitHub Actions assumes an IAM role via OIDC short-lived tokens; App Runner calls Bedrock via attached IAM instance role (`bedrock:InvokeModel`).

## Risks / Trade-offs

* **Cold Starts on Scale to Zero** → *Mitigation:* Configure App Runner minimum provisioned instances to 1 warm instance if zero latency on initial requests is required.
* **Bedrock Region Availability** → *Mitigation:* Target `us-east-1` where Nova Lite model endpoints are enabled and available.

## Migration & Deployment Plan

1. **AWS Setup**: Create IAM OIDC Identity Provider and App Runner Instance Execution Role with Bedrock policies.
2. **ECR Repository**: Create ECR repository `generic-ai-agent-phase3`.
3. **App Runner Service**: Provision App Runner service tied to ECR `latest` image tag.
4. **GitHub Workflow**: Commit `.github/workflows/deploy.yml` with secrets configured.
