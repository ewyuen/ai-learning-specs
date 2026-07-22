# Capability Specification: AWS Deployment

## ADDED Requirements

### Requirement: AWS App Runner Container Hosting
The application SHALL host the containerized FastAPI backend and static UI frontend on AWS App Runner listening on port 8000.

#### Scenario: Service provisions and serves traffic
- **WHEN** a container image is deployed to AWS App Runner
- **THEN** App Runner SHALL expose public HTTPS endpoints and route incoming HTTP requests to container port 8000

### Requirement: Keyless OIDC CI/CD Pipeline
The CI/CD deployment pipeline SHALL authenticate to AWS using OpenID Connect (OIDC) without long-lived access keys.

#### Scenario: GitHub Actions deploys via OIDC
- **WHEN** code is pushed to the `main` branch
- **THEN** GitHub Actions SHALL request temporary AWS credentials via OIDC, build the Docker container, push to Amazon ECR, and trigger an App Runner deployment

### Requirement: Amazon Bedrock Foundation Model Access
The application backend SHALL invoke Amazon Bedrock models (`us.amazon.nova-lite-v1:0`) using the App Runner IAM Instance Role credentials.

#### Scenario: Foundation model invocation
- **WHEN** the agent backend receives an inference request
- **THEN** it SHALL call Amazon Bedrock Nova Lite using IAM execution role authorization without hardcoded API keys
