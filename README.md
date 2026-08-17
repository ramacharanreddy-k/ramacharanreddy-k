# Ramacharan Reddy Kasireddy

Senior AI Engineer working on retrieval systems and multi-agent orchestration in production.
MS in Computer Science (AI/ML), University at Buffalo (SUNY). Based in Dallas, TX.

I build the infrastructure layer for LLM systems — document ingestion, hybrid retrieval,
and durable state for agent workflows. Most of it is open source under
[@LangModule](https://github.com/LangModule).

**ORCID:** [0009-0002-6324-5235](https://orcid.org/0009-0002-6324-5235) ·
**Web:** [ramacharanreddy-k.dev](https://ramacharanreddy-k.dev/) ·
**LinkedIn:** [ramacharanreddy-k](https://linkedin.com/in/ramacharanreddy-k)

---

## What I work on

**Retrieval.** [ingestlib](https://github.com/LangModule/ingestlib) implements hybrid
dense-plus-sparse retrieval across eight vector stores — Pinecone, Qdrant, SQLite,
Postgres/pgvector, MongoDB, Milvus, OpenSearch, and Weaviate — behind a single
`VectorStore` contract. Because the fusion strategy differs by backend (client-side
merging, server-side RRF with IDF, hosted sparse models), the same retrieval approach
can be held constant while the implementation varies. The
[evaluation harness](https://github.com/LangModule/ingestlib/tree/main/evals) measures
hit@k and MRR across all of them under dense/hybrid × rerank conditions, with
timestamped result snapshots so quality changes stay visible over time.

**Document understanding.** Layout-aware parsing with PaddleOCR-VL, charts converted to
data tables, and chunk boundaries that follow content structure rather than token counts —
every block traceable to a bounding box on the source page.

**Agent state.** [langgraph-postgres-memory](https://github.com/LangModule/langgraph-postgres-memory)
and [checkpoint-cosmos](https://github.com/LangModule/checkpoint-cosmos) provide durable
persistence for LangGraph workflows on Postgres and Azure Cosmos DB. The Cosmos
implementation adapts the SQLite checkpoint saver using a tip-document pattern for
O(1) latest-checkpoint access and transactional batches for consistency —
[design write-up here](https://github.com/LangModule/checkpoint-cosmos/wiki/From-SQLite-to-Cosmos-DB).

**Knowledge systems.** [wikinow](https://github.com/LangModule/wikinow) implements
Karpathy's LLM Wiki pattern — an incrementally compiled knowledge base rather than
query-time re-derivation, exposed to host AI tools over MCP.

**Feature selection.** [feature-selection-playbook](https://github.com/LangModule/feature-selection-playbook)
is a leakage-safe feature-selection screening tool driven by Claude Code: it runs an
eight-stage pipeline over a dataframe and returns a documented notebook with a verdict
and a reason for every column. The cross-validation split is frozen before any per-feature
target statistic runs, a shadow-permutation floor sets each feature's bar by permuting the
column itself, and a corroborated leak register flags label proxies without flooding on
well-separated data — a screening tool that produces a reasoned shortlist, leaving the
final call to a human.

---

## Interests

Hybrid sparse-dense retrieval · rank fusion · approximate nearest neighbor search ·
retrieval evaluation methodology · document layout analysis · retrieval-augmented
generation · multi-agent orchestration

Open to reviewing for journals and workshops in information retrieval and
document understanding, and to research collaboration on retrieval evaluation.

## Stack

Python · PyTorch · LangGraph · FastAPI · AWS Bedrock · Azure OpenAI · Kubernetes ·
Postgres · OpenSearch
