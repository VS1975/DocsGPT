# DocuIntel AI — portfolio notes

**Problem:** Finding and reviewing claims in private documents manually is slow. **Purpose:** An attributed DocsGPT fork that uses the upstream RAG workflow and offers an evidence-review starter.

## Technology and architecture

React, TypeScript, Vite, Redux Toolkit and Tailwind CSS frontend → Python Flask/flask-restx API (ASGI wrapper) → Redis/Celery ingestion worker → PostgreSQL, configured vector store and files → configured embedding/LLM provider. Architecture and cited chat, document ingestion, workspace and agent features are upstream.

## Actual contributions

- Emerald/charcoal identity, original SVG marks, responsive header and localized branding.
- Evidence-review suggestion for a single ready selected source; uses the existing chat pipeline.
- Localized prompt strings, regression cases and documented verification status.

## Verification and limitations

12 existing/new suggestion and service assertions passed using Node's test runner with imports/runner adapted from Vitest. Eight locale files passed key-order and placeholder checks. Initial SVG/manifest checks passed. Full build, type-check, lint, Vitest, backend runtime and visual smoke test not verified; no CI runs recorded for the original PR head and cloud checkout failed with a certificate error. No live API or deployment used. The starter does not guarantee citation accuracy; provider configuration and retrieval quality determine output.

## Interview questions

1. **What is RAG?** Retrieve relevant chunks and supply them as context to an LLM to produce a grounded answer.
2. **Why use embeddings?** They represent semantic similarity as vectors so related passages can be retrieved even with different wording.
3. **What is the worker for?** It separates asynchronous ingestion and indexing from interactive API requests.
4. **When is the custom prompt offered?** When exactly one ready selected source has an ID and no pending/failed ingestion flag.
5. **How would you evaluate citations?** Build a labeled query set, inspect retrieved passages, measure retrieval recall and supported-claim coverage; do not treat citations as proof.

## Resume-ready bullets

- Customized the MIT-licensed DocsGPT RAG platform with an emerald/charcoal identity and original SVG assets.
- Extended source-aware React/TypeScript suggestions with a localized evidence-review prompt using the upstream chat pipeline.
- Added regression cases and verified 12 isolated logic assertions plus locale consistency; documented remaining integration checks.

Upstream: [arc53/DocsGPT](https://github.com/arc53/DocsGPT). See [LICENSE](LICENSE).
