# bdd-testing-standard Specification

## Purpose
Establishes Behavior-Driven Development (BDD) testing as the standard for specifying and verifying new features and capabilities in the codebase.

## ADDED Requirements

### Requirement: Gherkin feature definition
Every new capability or feature SHALL have its functional requirements documented as Gherkin scenarios in a `.feature` file located in `tests/features/`.

#### Scenario: Verify feature file exists
- **WHEN** a new capability is introduced in a phase module
- **THEN** the module SHALL include a `tests/features/*.feature` file detailing its key user scenarios

### Requirement: Pytest-bdd step definitions
Every scenario in a `.feature` file SHALL be bound to step definitions using `pytest-bdd` under `tests/step_defs/` and run as part of the test suite.

#### Scenario: Running the BDD test suite
- **WHEN** pytest is run on a phase module's test directory
- **THEN** the BDD tests SHALL execute and verify the application behavior against the step definitions

### Requirement: OpenSpec configuration rules
The repository's global `openspec/config.yaml` SHALL contain rules that instruct LLM agents to follow BDD testing conventions for new features.

#### Scenario: Verify config.yaml rules
- **WHEN** openspec configuration is validated
- **THEN** the config.yaml SHALL contain rules for enforcing pytest-bdd test creation and verification.

