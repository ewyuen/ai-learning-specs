## Context

Phase 1 and 2 of this repository implement a RAG pipeline utilizing LangChain, Chroma DB, and RecursiveCharacterTextSplitter for plain markdown files. This design introduces Phase 3, implementing a LlamaIndex-based PDF-parsing pipeline with LlamaParse for layout-aware ingestion, structure-preserving chunking, LlamaCloud index persistence, and automated evaluation metrics. It also integrates this new capability directly into the existing `generic-ai-client` user interface and specifies its deployment as a third standalone web service on Render, gated by a manual local verification phase.

## Goals / Non-Goals

**Goals:**
*   Ingest PDF documents from a dedicated `phase-3/ingest_docs/` directory.
*   Integrate LlamaIndex OSS (`llama-index` library) as the core orchestrator.
*   Integrate LlamaParse for high-fidelity, cloud-based PDF layout extraction.
*   Employ `MarkdownNodeParser` to split documents while preserving markdown structure (headers, lists, tables).
*   Store vector embeddings and document mapping remotely in a persistent LlamaCloud Index (`LlamaCloudIndex`).
*   Provide a CLI verification query script (`phase-3/step1.py`) similar to Phase 1.
*   Implement a dedicated RAG evaluation suite (`phase-3/evaluate_rag.py`) measuring retrieval precision alongside LlamaIndex-native response metrics.
*   Add the `LlamaIndex PDF RAG` model option to the `generic-ai-client` dropdown selector and route requests through the Next.js API.
*   Provide a secure client-side settings input field for configuring the LlamaCloud API key (`LLAMA_CLOUD_API_KEY`) to override or supplement server-side credentials.
*   Enforce a manual local verification protocol (verifying CLI step1, FastAPI endpoints, UI client integration, and RAG evaluation) before performing Render cloud deployment.
*   Deploy the Phase 3 backend FastAPI app as a distinct Render Web Service.

**Non-Goals:**
*   Replacing or deleting Phase 1 or Phase 2 code (Phase 3 lives independently under `phase-3/`).
*   Building a complete UI from scratch for Phase 3 (we extend `generic-ai-client`).
*   Handling non-PDF binary files (like image OCR, audio, video).

## Decisions

### Decision 1: LlamaIndex OSS instead of LangChain
*   **Rationale**: LlamaIndex has built-in optimizations for document storage, index trees, and PDF layouts. It integrates natively with LlamaParse.
*   **Alternatives considered**: Sticking with LangChain. However, LangChain requires more boilerplate code to handle LlamaParse and custom node structures, whereas LlamaIndex defines data as native "Nodes" with rich metadata tracking.

### Decision 2: LlamaParse for PDF extraction
*   **Rationale**: Standard open-source libraries like PyPDF or pdfplumber do not preserve complex layouts (tables, multi-column articles). LlamaParse uses advanced document parsing algorithms to output clean markdown tables, preventing text fragments from losing context.
*   **Alternatives considered**: Local PyMuPDF parser. Rejected because it fails to keep table rows/columns contiguous in semantic search.

### Decision 3: MarkdownNodeParser for chunking
*   **Rationale**: Since LlamaParse returns Markdown, chunking based on markdown tags (`#`, `##`, tables) keeps related ideas, sections, and entire tables together inside a single node.
*   **Alternatives considered**: Token-based splitter. A token splitter would cut off table contents in the middle, rendering them incomprehensible to the LLM.

### Decision 4: LlamaCloud Hosted Index Persistence
*   **Rationale**: Because Render's free tier has an ephemeral file system, storing database files locally means the RAG index is lost on every restart or deployment, requiring a costly re-parsing and re-indexing phase on boot. Hosting the index directly on LlamaCloud's remote service ensures data persistence across deployments with zero local storage configuration.
*   **Alternatives considered**: Persistent Chroma DB or SQLite locally. Ephemeral resets make local database storage volatile unless a paid Render Volume is attached.

### Decision 5: LlamaIndex native evaluators for response quality
*   **Rationale**: Vector retrieval precision (matching expected filenames) tells us if the right document was retrieved, but does not measure if the generated answer is accurate or contains hallucinations. Incorporating LlamaIndex's `FaithfulnessEvaluator` (checking if the answer is grounded in retrieved context) and `RelevancyEvaluator` (checking if the answer aligns with the query) provides direct response-quality feedback.
*   **Alternatives considered**: Only evaluating retrieval precision (like Phase 1). This is fast, but blind to LLM response hallucinations or incomplete generation.

### Decision 6: Integration into `generic-ai-client` dropdown selector and settings modal
*   **Rationale**: Reusing the existing React client UI maintains a single unified interface for interacting with all phases of the project. By adding a new model ID `llamaindex-pdf-rag`, we reuse the existing chat rendering, layout-aware source references, and streaming support with minimal modifications to the Next.js API. Additionally, to support self-service testing, we extend the local storage key store with a `llamacloud` property in `ChatContext.tsx` and add a matching password password input field inside `SettingsModal.tsx`.
*   **Alternatives considered**: Relying purely on server-side environment variables. Rejected because it restricts client testing to a single hardcoded credential set and prevents multi-tenant or multi-developer sandboxing.

### Decision 7: Standalone Render Web Service deployment for Phase 3
*   **Rationale**: Separating the Phase 3 backend into its own Render Web Service isolates LlamaIndex/LlamaParse dependencies and prevents port conflicts. It aligns with the existing pattern where Phase 1 and Phase 2 run as independent web services.
*   **Alternatives considered**: Bundling Phase 3 into the Phase 1 backend service. Rejected because Phase 1 utilizes LangChain and Chroma, whereas Phase 3 is a separate framework with distinct environment variables (e.g. `LLAMA_CLOUD_API_KEY`), and keeping them separate reduces deployment complexity.

### Decision 8: Gating cloud deployment with local development verification
*   **Rationale**: Verifying the ingestion pipeline, web server APIs, UI client settings, and automated evaluations locally saves QA iterations and Render build hours. Detailed local development setup and commands must be kept up-to-date in `phase-3/README.md` to guarantee a reproducible environment.
*   **Alternatives considered**: Deploying straight to Render and testing online. Rejected due to slow build cycles and high API cost overhead from debugging in the cloud.

## Risks / Trade-offs

*   **[Risk] LlamaCloud Free-Tier Page and Index Limits** → LlamaCloud indexes have limits on the number of documents or page volumes uploaded.
    *   *Mitigation*: Connect to a single named index and reuse it rather than re-creating new indexes. Ingest only the target policy PDF files to stay well within limits.
*   **[Risk] Internet Dependency** → LlamaCloud managed indexing is fully cloud-based. Querying and retrieval depend entirely on network calls to `llamaindex.ai` APIs.
    *   *Mitigation*: Implement robust exception handling and fallback responses in the FastAPI router to notify the frontend if the LlamaCloud service is unreachable.
*   **[Risk] LLM Evaluator Cost and Speed** → Running LLM-based evaluations (`Faithfulness` / `Relevancy`) for every user query introduces latency and API cost.
    *   *Mitigation*: Restrict LLM evaluations to the offline evaluation script (`phase-3/evaluate_rag.py`) for benchmarking, rather than running them in-line during normal query execution.
*   **[Risk] Render Free Instance Cold Start** → Render web services on the free tier sleep after 15 minutes of inactivity, resulting in a 30-50 second delay on initial load.
    *   *Mitigation*: Display a loading spinner in the UI indicating that the server is starting up or processing, and implement robust fetch timeouts on the Next.js API router.
