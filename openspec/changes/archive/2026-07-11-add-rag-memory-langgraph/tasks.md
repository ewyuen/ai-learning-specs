## 1. Backend: Implement LangChain Conversational RAG

- [x] 1.1 Update `QueryRequest` in `phase-1/app.py` to accept an optional `session_id: str | None = None`.
- [x] 1.2 Implement `InMemoryChatMessageHistory` session dictionary and `get_session_history` helper in `phase-1/app.py`.
- [x] 1.3 Refactor the RAG generation pipeline inside `phase-1/app.py` using LangChain's `create_history_aware_retriever`, `create_stuff_documents_chain`, and `RunnableWithMessageHistory`.
- [x] 1.4 Integrate the new conversational retrieval chain into the `POST /query` endpoint.

## 2. Backend: Implement LangGraph ReAct Agent with Checkpointer

- [x] 2.1 Implement `DynamicMcpTool` and `create_mcp_langchain_tool` helper inside `phase-1/step5.py` to convert dynamic JSON schema MCP tools into LangChain tools.
- [x] 2.2 Re-implement the agent query executor using `langgraph.prebuilt.create_react_agent` compiled with `MemorySaver` in `phase-1/step5.py`.
- [x] 2.3 Update `AgentQueryRequest` in `phase-1/app.py` to accept `session_id: str | None = None`.
- [x] 2.4 Update the `POST /agent-query` endpoint in `phase-1/app.py` to call the LangGraph-based agent with `thread_id` set to `session_id`.

## 3. Frontend: Next.js Client Route Integration

- [x] 3.1 Update `generic-ai-client/src/app/api/chat/route.ts` to extract the `chatId` (UUID) from the request body as `session_id`.
- [x] 3.2 Modify the backend payload inside the `local-rag` interceptor to forward `session_id`.
- [x] 3.3 Modify the backend payload inside the `local-react-agent` interceptor to forward `session_id`.

## 4. Verification & Validation

- [x] 4.1 Run unit tests/scripts to verify follow-up queries carry conversation history for RAG.
- [x] 4.2 Run unit tests/scripts to verify follow-up queries carry conversation history for LangGraph ReAct agent.
- [x ] 4.3 [Human Verification] Start both frontend and backend, configure OpenAI keys, select "Local RAG", and test a conversation thread (e.g., "How many vacation days do I get?" followed by "What about John Doe?").
- [x] 4.4 [Human Verification] Select "Local ReAct Agent (MCP)" and test a cross-domain conversation thread requiring context (e.g., "Find John Doe" followed by "Who is his manager?").
