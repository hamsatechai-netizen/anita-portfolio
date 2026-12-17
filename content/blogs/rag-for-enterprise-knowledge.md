---
title: Designing RAG for Enterprise Knowledge
description: A practical architecture for permission-aware retrieval, governed enterprise knowledge, reliable evaluation, and choosing when RAG is not enough.
date: 2026-12-17
category: AI Architecture
tags:
  - RAG
  - Enterprise AI
  - Knowledge Governance
  - Responsible AI
image: /images/project-rag.svg
---

## Why enterprise RAG is harder than the demo

A RAG demo works on 20 clean PDFs; an enterprise deployment fails on permissions, stale data, tables and trust. Most failures are retrieval failures, not model failures, so the design effort belongs in the pipeline around the LLM.

Enterprise knowledge adds four pressures that demos never face:

- **Scale and variety:** wikis, tickets, contracts, slides, databases and chat, each with its own format.
- **Security:** every user may see a different subset of the corpus.
- **Change:** policies and products are revised weekly; old versions linger.
- **Accountability:** answers must be traceable to a source for audit and compliance.

## Reference architecture

Most RAG quality is decided at retrieval, not generation. A reliable enterprise architecture separates two connected flows.

### Ingestion: offline and continuous

1. **Sources:** wikis, tickets, databases and other enterprise repositories.
2. **Parse and clean:** extract tables, run OCR and remove duplicates.
3. **Chunk and tag:** divide content while retaining metadata and access-control lists.
4. **Index:** support both vector and keyword retrieval.

### Query time: online

1. **Query:** combine the user's question with their identity and permissions.
2. **Rewrite:** expand the query and apply access controls.
3. **Retrieve and rerank:** use hybrid search and rank the best evidence.
4. **Generate:** produce a grounded answer with citations.

Access control, freshness checks, evaluation and audit logs must operate across both flows. Ingestion runs continuously and writes tagged chunks to an index; each query is rewritten, filtered by the user's permissions, retrieved, reranked and only then sent to the model.

## Core design decisions

Four choices in the pipeline determine most of the quality.

| Decision | Weak default | Better practice |
| --- | --- | --- |
| Chunking | Fixed 500-token splits | Split by headings and sections, add overlap, retrieve small chunks but send the larger parent section. |
| Context | Bare chunk text | Prepend a short document and section summary to each chunk before embedding. |
| Search | Vector similarity only | Combine keyword search such as BM25 with vectors so IDs, acronyms and codes still match. |
| Ranking | Send top-k results straight to the LLM | Rerank with a cross-encoder, then pass only the best few chunks. |

Metadata deserves its own mention. Store owner, source system, document type, version, effective date and access group on every chunk. Filters on these fields remove most irrelevant matches before ranking begins.

## Enterprise challenges and how to overcome them

| Challenge | What goes wrong | Better response |
| --- | --- | --- |
| Access control | Users see chunks they should not. | Store ACLs on each chunk and filter at retrieval time, never after generation. |
| Stale and conflicting content | Old policy versions are retrieved. | Use incremental re-indexing, version and effective-date metadata, and deduplication. |
| Tables and numbers | Figures are mangled by chunking. | Route numeric questions to text-to-SQL or a semantic layer. |
| Multi-hop questions | The answer spans several documents. | Use query decomposition, iterative or agentic retrieval, or a knowledge graph for relationships such as lineage. |
| Acronyms and jargon | Embeddings miss internal terms. | Combine hybrid search, a curated glossary and query expansion. |
| Hallucination despite retrieval | The model blends or ignores sources. | Use grounding prompts, mandatory citations, an explicit "not found" answer and faithfulness checks. |
| Scanned and messy files | OCR errors poison the index. | Use layout-aware parsing, quality scoring at ingestion and human review of low-confidence documents. |
| Cost and latency | Large contexts and repeated calls become expensive and slow. | Cache frequent queries, limit top-k after reranking and use smaller models for rewriting. |

## Governance and evaluation

Treat the knowledge base as a governed data product, not a folder of files. Every source needs an owner, a classification, a refresh schedule and a retirement date, and every answer needs a traceable citation.

Evaluate retrieval and generation separately because they fail for different reasons:

- **Retrieval:** measure recall@k and mean reciprocal rank against a golden set of real questions with known source documents.
- **Generation:** measure faithfulness - whether every claim is supported by retrieved text - and answer relevance, using tools such as RAGAS or TruLens.
- **Operations:** log queries, retrieved chunks, permissions applied and user feedback; review "no answer" and negative-feedback cases every week.

Re-run the golden set whenever chunking, embeddings, prompts or models change. Without this regression check, an improvement in one area can quietly break another.

## When RAG alone is not enough

RAG suits large, changing, unstructured knowledge that needs citations and permissions. Other patterns work better for specific knowledge types, and mature systems combine them.

| Knowledge type | Better fit |
| --- | --- |
| Small, stable, high-value definitions, metrics and policies | Curated knowledge bundles such as Google's Open Knowledge Format, or simply long context. |
| Codebases and structured repositories | Agentic search, where the model searches and reads files iteratively. |
| Numbers in tables | Text-to-SQL over a semantic layer. |
| Relationships and lineage | A knowledge graph or GraphRAG. |
| Style and behaviour rather than facts | Fine-tuning. |

A common hybrid combines a curated core for critical definitions, RAG for the long tail of documents and SQL for figures, with one router deciding which path each question takes.

## Conclusion and rollout checklist

Enterprise RAG succeeds when it is engineered as a data and governance system: clean ingestion, rich metadata, hybrid retrieval with reranking, permission-aware search and continuous evaluation. The language model is the last and usually the easiest step.

- [ ] Pick one high-value use case and 50 to 100 real questions with known source documents.
- [ ] Inventory sources; assign an owner, classification and refresh schedule to each.
- [ ] Parse with layout awareness; chunk by structure; attach metadata and ACLs.
- [ ] Build hybrid search with a reranker; enforce permissions at retrieval.
- [ ] Require citations and an explicit "not found" answer.
- [ ] Measure retrieval and generation separately on the golden set.
- [ ] Route numeric and relationship questions to SQL or graph paths.
- [ ] Log, review and re-run evaluation after every change.
