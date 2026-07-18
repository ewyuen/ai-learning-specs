## Context

The current Local RAG and ReAct Agent implementations in `phase-1/` do not support multi-turn conversational context. Each request to `/query` or `/agent-query` resets the conversation, meaning the assistant cannot reference previous messages. 

We will introduce session-based memory by integrating standard, built-in features of the LangChain and LangGraph libraries which are already installed in the virtual environment.

## Goals / Non-Goals

**Goals:**
- Implement stateful, conversational RAG at `POST /query` using LangChain `RunnableWithMessageHistory`.
- Rebuild the manual ReAct agent loop in `POST /agent-query` using LangGraph and persist conversation checkpoints using `MemorySaver`.
- Maintain conversation threads using a `session_id` passed from the frontend.
- Dynamically wrap stdio-based MCP tools into LangChain tool specifications.

**Non-Goals:**
- Building database-backed persistent storage (SQL/NoSQL) for messages. In-memory dictionary storage is sufficient for the current local prototyping phase.
- Modifying Phase 2 orchestrator/multi-agent endpoints.

## Decisions

### Decision 1: LangChain RunnableWithMessageHistory for Local RAG
- **Approach**: Wrap the RAG retrieval chain using `RunnableWithMessageHistory` and an in-memory dictionary.
- **Alternatives Considered**: Custom history array manipulation in `app.py`.
- **Rationale**: Using LangChain's built-in history abstraction integrates seamlessly with the existing `Chroma` and `OpenAIEmbeddings` objects, and allows us to use standard history-aware query condensation logic.

### Decision 2: LangGraph with MemorySaver for Local Agentic RAG
- **Approach**: Re-implement the custom ReAct agent loop in `phase-1/step5.py` and `app.py` using `langgraph.prebuilt.create_react_agent` and checkpointer `MemorySaver`.
- **Alternatives Considered**: Storing raw OpenAI message thread arrays in a dictionary manually.
- **Rationale**: LangGraph provides native support for checkpointers (`MemorySaver`) that handle multi-turn agent state and tool invocation outputs automatically, preventing fragile manual state-sync bugs.

### Decision 3: Dynamic MCP Tool Wrapping
- **Approach**: Automatically convert MCP dynamic JSON schemas into Pydantic models to feed LangChain's `StructuredTool` / `BaseTool` requirements.
- **Rationale**: Allows the backend to dynamically register any tools exposed by the MCP Org Chart Server without manual code duplication.

### Decision 4: Next.js Router Forwarding
- **Approach**: Update the API route (`generic-ai-client/src/app/api/chat/route.ts`) to forward `chatId` as the `session_id` payload to the backend.
- **Rationale**: Connects frontend UI chat sessions directly to backend memory stores.

## Risks / Trade-offs

- **[Risk] State Loss on Restart** → The memory stores are strictly in-memory dictionaries. If the backend FastAPI server restarts, all session histories are lost.
  - *Mitigation*: This is acceptable for local development. In production, we can easily swap `InMemoryChatMessageHistory` with a persistent database store (e.g. `SQLChatMessageHistory`) and swap `MemorySaver` with a database checkpointer like `SqliteSaver` or `PostgresSaver`.
- **[Risk] Context Window Inflation** → As conversations lengthen, the history size will increase API token usage.
  - *Mitigation*: We can implement a message-trimming step or restrict retrieval context length.
