## Why

BDD (Behavior-Driven Development) testing has been successfully added to `phase-3`. To ensure consistency, automated testability, and high-quality functional verification for all future features, we want to establish BDD testing as a repository-wide standard based on OpenSpec conventions. This ensures that capabilities are defined by clean Gherkin feature files and verified with pytest-bdd step definitions, making behavior-driven design a first-class citizen of our workflow.

## What Changes

- Establish BDD (pytest-bdd) testing as the standard approach for functional verification of capabilities.
- Define a standard layout for BDD tests: feature files in `tests/features/` and step definitions in `tests/step_defs/`.
- Align OpenSpec Requirement Scenarios (WHEN/THEN) with Gherkin feature scenarios (Given/When/Then).
- Add BDD enforcement rules and context to `openspec/config.yaml` so that subsequent LLM sessions automatically adhere to the standard.

## Capabilities

### New Capabilities
- `bdd-testing-standard`: Standardized BDD testing practices across project capabilities.

### Modified Capabilities

## Impact

- All new features/phases will require associated BDD tests.
- Testing guidelines will now enforce `pytest` with `pytest-bdd` for functional integration tests.
- Global LLM agent development instructions (via `openspec/config.yaml`) will mandate BDD test creation.
