# ai-engineering-lab

Learning in public. Each folder is one tool or technique from the modern AI-engineering stack, worked hands-on against my real domain (field-operations systems) — not toy tutorials.

Rules I hold myself to here:

1. **Nothing goes on my resume until an artifact exists in this repo or a project repo.**
2. Every exercise ends with three things written down: *what it is* (one sentence), *what I built*, and *what I'd say in an interview*.
3. Real domain data shapes every exercise — synthetic versions of jobs, crews, invoices, compliance — because tools learned against your own problems stick.

## Index

| # | Topic | Status | Feeds into |
|---|-------|--------|-----------|
| 01 | Cursor — agentic IDE workflow | in progress | daily workflow |
| 02 | LangGraph vs CrewAI — framework selection | in progress | Project Prep agent |
| 03 | Hugging Face — local embeddings (sentence-transformers / PyTorch) | queued | Scorecard similar-jobs |
| 04 | LangGraph + LangSmith — readiness agent with tracing | queued | Project Prep Command |
| 05 | Model gateway — Bedrock vs Vertex vs Anthropic API | queued | multi-provider eval |
| 06 | RAG with Pinecone — compliance-document retrieval | queued | DOT compliance assistant |

Related production work: [ai-tooling](https://github.com/LonnaEdmond/ai-tooling) — my MCP server (31 typed tool contracts, CI, tests).

Deliberately not here: JAX (research/training framework — my lane is applied LLM systems), SageMaker (training pipelines — Bedrock is my AWS surface), and a second agent framework beyond the comparison in 02 (depth over collection).
