## 1. Implement URL Prefix Fix

- [x] 1.1 Update URL concatenation logic in `phase-3/ingest_confluence.py` to preserve `/wiki` prefix
- [x] 1.2 Add safeguard to prevent duplicate `/wiki` prefix in generated URLs

## 2. Verification

- [x] 2.1 Run automated test suite with `uv run --project phase-1/ pytest phase-3/tests/` to verify no regressions
- [x] 2.2 [Human Verification] Start FastAPI application, run query from client UI, and manually inspect Confluence links to ensure they include `/wiki` and are clickable
- [x] 2.3 Verify `README.md` requires no changes or updates for execution
