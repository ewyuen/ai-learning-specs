## 1. Backend Implementation

- [x] 1.1 Import `ChatMemoryBuffer` from `llama_index.core.memory` in `phase-3/app.py`
- [x] 1.2 Update the session creation logic inside the `/query` endpoint to explicitly instantiate `ChatMemoryBuffer` with a token limit of 3,900
- [x] 1.3 Bind the instantiated memory buffer to `index.as_chat_engine`

## 2. Verification

- [x] 2.1 Verify that `phase-3/app.py` compiles successfully using `py_compile`
- [x] 2.2 Verify that the FastAPI server starts and handles query requests locally with session memory [Human Verification]
