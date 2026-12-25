# DocuIntel AI — portfolio notes

**Problem:** Finding and reviewing claims in private documents manually is slow. **Purpose:** An attributed DocsGPT fork that uses the upstream RAG workflow and offers an evidence-review starter.

## Technology and architecture

React, TypeScript, Vite, Redux Toolkit and Tailwind CSS frontend → Python Flask/flask-restx API (ASGI wrapper) → Redis/Celery ingestion worker → PostgreSQL, configured vector store and files → configured embedding/LLM provider. Architecture and cited chat, document ingestion, workspace and agent features are upstream.

## Actual contributions

- Emerald/charcoal identity, original SVG marks, responsive header and localized branding.
- Evidence-review suggestion for a single ready selected source; uses the existing chat pipeline.
- Localized prompt strings, regression cases and documented verification status.

## Verification and limitations

Cloud production build and 25 focused frontend tests passed before the final regression fixes. Full lint passed (0 errors, 283 warnings). Full CI recorded 9,944 passed and 5 failed; the pending follow-up fixes those two suites and preserves PWA install invariants. All 43 tests across the four affected suites passed. Original install screenshots remain upstream DocsGPT assets, not customized app captures. Backend runtime, browser smoke tests and live APIs remain unverified; no deployment or paid API use is claimed.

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
