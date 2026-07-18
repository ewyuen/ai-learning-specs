## Context

To support spec-driven development, we need a robust way to verify that implemented code matches specifications. BDD (Behavior-Driven Development) bridges specifications and testing by executing Gherkin feature files directly against code. Having introduced `pytest-bdd` to `phase-3` tests successfully, we want to establish a standard layout and set of conventions to apply this to all future features/phases.

## Goals / Non-Goals

**Goals:**
- Define a standard folder structure for BDD tests in any backend phase.
- Use `pytest-bdd` to bind Gherkin scenarios to execution logic.
- Ensure tests run cleanly within our standard `uv` workspace environment.

**Non-Goals:**
- Retrofitting older phases (e.g. `phase-1`, `phase-2`) with BDD tests unless explicitly requested.

## Decisions

### 1. Framework Choice: `pytest-bdd`
We choose `pytest-bdd` over alternative Python BDD frameworks like `behave` because:
- It integrates seamlessly with standard `pytest` fixtures, plugins, and runners.
- It allows utilizing standard `FastAPI` `TestClient` and `monkeypatch`/mocking mechanisms without custom harness boilerplate.

### 2. Test File Layout Standard
For any given module/phase, the test directory structure SHALL be organized as:
```
<phase_directory>/
└── tests/
    ├── features/
    │   └── <feature_name>.feature      # Gherkin scenario files
    └── step_defs/
        ├── conftest.py                 # Global fixtures and mock setups
        └── test_<feature_name>.py      # Scenario bindings and step implementations
```

### 3. Mocking Strategy
To ensure test suites run fast and do not make external network requests:
- LLM client responses and third-party sync operations (e.g., LlamaCloud, Confluence) SHALL be patched or mocked using pytest fixtures in `conftest.py`.

### 4. Global LLM Agent Prompts Enforcement via `openspec/config.yaml`
To ensure that all future LLM sessions automatically adhere to and implement BDD testing standards, we will update `openspec/config.yaml` to include explicit BDD testing rules under the project's development workflow context and design/task rules.

## Risks / Trade-offs

- **Mock Drifting** [Risk] → If the main APIs or backend client behaviors change, the mocks in `conftest.py` might pass while real integrations fail.
- **Mitigation** → Periodically run automated integration verification script checkpoints or manual staging check routines.

