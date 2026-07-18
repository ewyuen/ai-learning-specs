# RAG Evaluation and Cloud Deployment Architecture

This document summarizes the exploration of RAG evaluation paradigms (BDD vs. industry standards) and production cloud deployment architectures on AWS and GCP. It serves as a reference for future specifications.

---

## 1. RAG Evaluation Paradigms

When verifying and measuring RAG quality (retrieval precision, answer relevancy, and speed), there are two main approaches:

### BDD (Behavior-Driven Development)
* **Goal:** Functional regression testing and CI/CD quality gates.
* **Mechanism:** Assertions wrapped in Gherkin scenarios (`Given/When/Then`) executed via test runners like `pytest-bdd`.
* **Pros:** Automated, cost-free (when running mocks), easily readable by product owners.
* **Cons:** Hard to model fuzzy LLM evaluations (like groundedness or semantic similarity) without creating flaky builds.

### Industry Standard (LLM-as-a-Judge)
* **Goal:** Continuous benchmarking and qualitative evaluation.
* **Mechanism:** Sending queries against a **Golden Test Set** and using a powerful evaluator LLM (e.g. GPT-4) to score responses.
* **Pros:** Highly accurate at detecting hallucinations, out-of-context answers, and retrieval gaps.
* **Cons:** Can be slow and incurs API usage costs during test runs.

```
            ┌─────────────────────────────────────────┐
            │               Answer                    │
            └──────────────┬────────────┬─────────────┘
                           │            │
             Faithfulness  │            │ Answer Relevance
            (No Hallucination)          │
                           ▼            ▼
      ┌────────────────────────┐    ┌────────────────────────┐
      │        Context         │◄───│         Query          │
      └────────────────────────┘    └────────────────────────┘
                          Context Relevance
```

---

## 2. Telemetry and Observability (Production)

For live monitoring of RAG performance, the industry standard relies on **OpenTelemetry (OTel)** tracing.

### Arize Phoenix / OpenLLMetry
* **Tracing Spans:** Every query, retrieval step, and LLM call is recorded as a trace with specific spans.
* **Latency Audits:** Visual timelines pinpoint bottlenecks (e.g., slow vector database queries vs. slow LLM completions).
* **Feedback Loops:** Thumbs-up/down UI clicks are tagged with trace IDs to find and fix failure cases.

---

## 3. Cloud Deployment Architectures

When moving from local or simple Render environments to AWS or GCP, the RAG stack maps to native managed services:

### AWS Architecture
* **Compute:** **AWS ECS (Fargate)** or **AWS EKS** (Kubernetes) for containerized FastAPI hosting.
* **Vector Database:** **Amazon RDS PostgreSQL** (with `pgvector`) or **Amazon OpenSearch Service**.
* **LLM & Embeddings:** **Amazon Bedrock** (secure access to Anthropic Claude and Llama 3 models).
* **Observability:** Self-hosted Arize Phoenix container on ECS or exporting traces to **AWS X-Ray** / **Datadog**.

```
                     ┌──────────────────┐
                     │    User / API    │
                     └────────┬─────────┘
                              │ HTTPS
                              ▼
           ┌─────────────────────────────────────┐
           │      Application Load Balancer      │
           └──────────────────┬──────────────────┘
                              │
                              ▼
           ┌─────────────────────────────────────┐
           │     AWS ECS / Fargate Container     │
           │  (FastAPI App + LlamaIndex Agent)   │
           └────┬───────────────┬──────────────┬─┘
                │               │              │
                │ OTel Traces   │ queries      │ fetch / sync
                ▼               ▼              ▼
     ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
     │ Arize Phoenix │ │   Amazon      │ │  Confluence   │
     │  (hosted ECS) │ │   Bedrock     │ │   Cloud API   │
     └───────────────┘ │(Claude/Llama3)│ └───────────────┘
                       └───────────────┘
```

### GCP Architecture
* **Compute:** **Google Cloud Run** (Serverless container hosting with scale-to-zero autoscaling).
* **Vector Database:** **Vertex AI Vector Search** or **Google Cloud SQL PostgreSQL** (with `pgvector`).
* **LLM & Embeddings:** **Vertex AI Gemini API** (high speed, long context window).
* **Observability:** Native integration with **Google Cloud Trace** via OpenTelemetry.

```
                     ┌──────────────────┐
                     │    User / API    │
                     └────────┬─────────┘
                              │ HTTPS
                              ▼
           ┌─────────────────────────────────────┐
           │          GCP Cloud Load             │
           │            Balancing                │
           └──────────────────┬──────────────────┘
                              │
                              ▼
           ┌─────────────────────────────────────┐
           │          GCP Cloud Run              │
           │  (FastAPI App + LlamaIndex Agent)   │
           └────┬───────────────┬──────────────┬─┘
                │               │              │
                │ OTel Traces   │ queries      │ fetch / sync
                ▼               ▼              ▼
     ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
     │  Google Cloud │ │   Vertex AI   │ │  Confluence   │
     │     Trace     │ │  Gemini API   │ │   Cloud API   │
     └───────────────┘ └───────────────┘ └───────────────┘
```

---

## 4. Stack Summary Comparison

| Metric / Service | Local Setup (Current) | AWS Stack | GCP Stack (Recommended) |
| :--- | :--- | :--- | :--- |
| **FastAPI Web Host** | Uvicorn / Localhost | ECS Fargate | **Cloud Run (scales to zero)** |
| **LLM Provider** | OpenAI (GPT-4o-mini) | Amazon Bedrock (Claude) | Vertex AI (Gemini 1.5) |
| **Vector DB** | Chroma DB / LlamaCloud | RDS Postgres + `pgvector` | Vertex Vector Search |
| **Trace Collector** | Arize Phoenix (Local) | ECS Phoenix / AWS X-Ray | Google Cloud Trace (Native) |
