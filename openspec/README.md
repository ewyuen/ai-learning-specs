# OpenSpec Store: AI Learning Specs

This repository serves as an **OpenSpec store** – a centralized catalog of architectural specifications, design documents, and development roadmaps for AI agent systems and related projects.

## What is OpenSpec?

OpenSpec is a specification-driven development framework that enables:
- **Spec-first development**: Define architecture and design before implementation
- **Centralized knowledge**: Maintain a single source of truth for all project specifications
- **Versioned specifications**: Track changes to specs alongside code changes
- **Structured workflows**: Follow consistent proposal → design → implementation → verification cycles

## Repository Structure

```
openspec/
├── config.yaml           # OpenSpec configuration and context
├── specs/               # Specification documents
│   ├── [feature-name]/
│   │   └── spec.md
│   └── ...
├── changes/             # Change proposals and designs
│   ├── [date-feature-name]/
│   │   ├── proposal.md
│   │   ├── design.md
│   │   ├── tasks.md
│   │   └── .openspec.yaml
│   └── archive/         # Completed changes
└── rag-eval-and-cloud-architecture.md
```

## Key Specifications

### AI Agent & Orchestration
- **multi-agent-orchestrator/**: Framework for coordinating multiple AI agents
- **react-agent-ui/**: React-based UI components for agent interfaces
- **mcp-subordinates/**: Model Context Protocol integration for subordinate agents
- **org-chart-hierarchy/**: Organizational structure modeling for agent teams

### Development & Tooling
- **refactor-tools/**: Code refactoring and maintenance tools
- **bdd-testing-standard/**: Behavior-Driven Development testing framework
- **vanilla-css-skill-enforcement/**: CSS styling standards for skills
- **project-templates/**: Project scaffolding templates

### RAG & Data Processing
- **rag-backend/**: Retrieval-Augmented Generation backend architecture
- **pdf-rag-pipeline/**: PDF document processing and RAG pipeline
- **memory-context/**: Agent memory and context management
- **confluence-chat-sync/**: Confluence integration for knowledge sync

### Infrastructure & Deployment
- **render-deployment/**: Deployment configuration for Render platform
- **opentelemetry-tracing/**: Distributed tracing and observability
- **zip-export/**: Data export and packaging utilities

## Workflow

### 1. Proposal Phase
Create a new directory under `changes/[date-feature-name]/` with:
- `proposal.md`: Problem statement and solution overview
- `.openspec.yaml`: Scope and validation rules

### 2. Design Phase
Add to the change directory:
- `design.md`: Technical design and implementation details
- `specs/[feature-name]/spec.md`: Complete specification

### 3. Implementation Phase
- `tasks.md`: Concrete, verifiable implementation steps
- Follow BDD testing requirements
- Update relevant README files with execution instructions

### 4. Archive Phase
Move completed changes to `changes/archive/` after verification

## Development Principles

1. **Spec-first**: Always define specifications before implementation
2. **BDD Testing**: Every feature must include Behavior-Driven Development tests
3. **Documentation**: Keep README files up-to-date with execution commands
4. **Human Verification**: Tasks marked `[Human Verification]` require manual validation
5. **Tool Organization**: New tools go in `tools/` subfolders, MCP components in `mcps/`

## Usage

### Creating a New Specification
```bash
# Create new spec directory
mkdir -p openspec/specs/new-feature-name

# Create spec document
cat > openspec/specs/new-feature-name/spec.md << EOF
# New Feature Specification

## Problem Statement
...

## Solution Overview
...

## Requirements
...
EOF
```

### Proposing Changes
```bash
# Create change proposal
mkdir -p openspec/changes/$(date +%Y-%m-%d)-feature-name
touch openspec/changes/$(date +%Y-%m-%d)-feature-name/{proposal.md,design.md,tasks.md,.openspec.yaml}
```

### Viewing Specifications
Browse the `openspec/specs/` directory or use:
```bash
# List all specifications
find openspec/specs -name "spec.md" -exec dirname {} \;
```

## Related Repositories

This OpenSpec store drives development across multiple implementation repositories. The specifications here serve as the architectural blueprint for:

- **Phase 1**: RAG prototype backend
- **Phase 2**: Multi-agent orchestration system  
- **Phase 3**: Full-stack agent platform

## Contributing

1. Follow the spec-first workflow
2. Create proposals in the `changes/` directory
3. Include BDD tests for all new capabilities
4. Update README files with execution instructions
5. Keep specifications and designs synchronized

## License

This OpenSpec store follows the same license terms as the associated implementation repositories. See individual project repositories for specific licensing information.