## 1. AWS IAM & Permissions Setup

- [x] 1.1 Configure IAM OIDC Provider for GitHub Actions (`token.actions.githubusercontent.com`)
- [x] 1.2 Create `GitHubActionsRole` with permissions to push to Amazon ECR
- [x] 1.3 Create `AppRunnerBedrockRole` execution role with `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` permissions

## 2. Model Access & Registry Provisioning

- [x] 2.1 Enable model access for `us.amazon.nova-lite-v1:0` (Amazon Nova Lite) in AWS Bedrock console (`us-east-1`)
- [x] 2.2 Provision Amazon ECR repository `generic-ai-agent-phase3`
- [x] 2.3 Create production `Dockerfile` for containerizing FastAPI backend & static UI (Port 8000)

## 3. GitHub Actions CI/CD Pipeline

- [x] 3.1 Create `.github/workflows/deploy.yml` pipeline file with OIDC authentication, ECR build/push, and App Runner deployment steps
- [ ] 3.2 Configure GitHub repository secrets (`AWS_GITHUB_OIDC_ROLE_ARN`, `APP_RUNNER_SERVICE_ARN`, `APP_RUNNER_ECR_ACCESS_ROLE_ARN`, `LLAMA_CLOUD_API_KEY`, `PHOENIX_COLLECTOR_ENDPOINT`)

## 4. App Runner Service Provisioning & Deployment Verification

- [ ] 4.1 Provision AWS App Runner service configured for port 8000, 1 vCPU, 2 GB RAM, and environment variables
- [ ] 4.2 Execute push to `main` branch to trigger initial automated build and deployment
- [ ] 4.3 Validate public HTTPS endpoint, FastAPI REST API routes, UI static asset delivery, and Bedrock inference responses
