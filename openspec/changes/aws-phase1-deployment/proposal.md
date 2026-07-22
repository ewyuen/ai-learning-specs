# Proposal: AWS Phase 1 Deployment Plan (`generic-ai-agent` & `phase3`)

## Why

Transition `generic-ai-agent` and `phase3` from local/staging host environments to production AWS infrastructure. Currently, inference and hosting costs can escalate without cost-effective foundation models and serverless hosting. Deploying to AWS App Runner using Amazon Nova Lite foundation models reduces token inference costs down to ~$0.06 / $0.24 per 1M tokens while maintaining serverless pay-as-you-go operations (~$10–$35/mo).

## What Changes

* **Compute & Hosting**: Containerize FastAPI backend & static UI frontend into a single Docker image and host on **AWS App Runner** (1 vCPU, 2 GB RAM, exposed port 8000).
* **Foundation Models**: Integrate **Amazon Bedrock** with `us.amazon.nova-lite-v1:0` (Amazon Nova Lite) as primary LLM and `us.deepseek.r1-v1:0` (DeepSeek-R1) as optional fallback reasoning LLM.
* **Keyless Security**: Configure **GitHub Actions OIDC Identity Provider** for secretless ECR pushes and App Runner IAM Execution Roles for Bedrock model invocation.
* **CI/CD Pipeline**: Create `.github/workflows/deploy.yml` to automate build, ECR image push, and zero-downtime deployment to App Runner on push to `main`.
* **Observability & RAG**: Retain **LlamaCloud (Free Tier)** for vector retrieval and **Arize Phoenix** for OpenTelemetry trace streaming.

## Capabilities

### New Capabilities
- `aws-deployment`: Defines the AWS App Runner container hosting, ECR repository, IAM execution roles, and Amazon Bedrock integration.

### Modified Capabilities
- `render-deployment`: Shifts primary production cloud hosting guidelines from Render to AWS App Runner while maintaining existing environment configuration variables.

## Impact

* **Infrastructure**: Adds Amazon ECR repository `generic-ai-agent-phase3`, AWS App Runner service, IAM OIDC Role, and App Runner Bedrock invocation execution role.
* **Repository**: Adds `.github/workflows/deploy.yml` automated build and deployment workflow.
* **Dependencies & Secrets**: Requires GitHub repository secrets `AWS_GITHUB_OIDC_ROLE_ARN`, `APP_RUNNER_SERVICE_ARN`, `APP_RUNNER_ECR_ACCESS_ROLE_ARN`, `LLAMA_CLOUD_API_KEY`, and `PHOENIX_COLLECTOR_ENDPOINT`.
