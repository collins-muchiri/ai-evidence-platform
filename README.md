# ai-evidence-platform

**Project 3 of the [Data Engineering Portfolio Course](https://github.com/collins-muchiri/data-engineering-portfolio-course)**

Production Cloud Platforms · Analytics Engineering · AI-Powered Evidence Systems

---

## Status

**Week 1 — scaffolding.** This repository is the build home for the AI evidence project. Architecture, source code, tests, demo and measured results land here as the course progresses. Build weeks 17–20, release at Week 20 (Gate D). See the [course plan](https://github.com/collins-muchiri/data-engineering-portfolio-course/blob/main/COURSE_PLAN.md) for the full specification.

## Overview

Build a searchable knowledge system over approved public documents and licensed reference material that answers questions with verifiable citations, preserves document provenance, and abstains when evidence is insufficient.

**Business problem.** In programme and policy work, answers must be evidence-backed: which document says what, from which version, at which page. A fluent answer that cannot be traced to its source is treated as a defect, not a feature.

**Evidence contract.** Every response is either (a) a structured answer with citations validated against retrieved chunk identifiers — document ID, version, URL and page/section location — or (b) an explicit abstention when the evidence is insufficient. Nothing in between.

## Architecture

```
Document registry (ID, version, publisher, title, publication date,
                   licence, URL, checksum, page/section, processing versions)
   v
Parsing (PyMuPDF + format-specific parsers; page/section preservation)
   v
Chunking (structural strategies compared and benchmarked)
   v
Indexing (PostgreSQL full-text search + pgvector vector index)
   v
Retrieval (lexical + vector + hybrid ranking; permission filtering;
           optional reranking)
   v
Answer construction (structured outputs from supplied context only)
   v
Citation validation (chunk IDs, URLs, source locations)
   v
Evaluation harness (golden dataset; measured quality, latency, cost)

Interfaces: FastAPI backend; Streamlit front end first; Pydantic contracts
```

## Technology stack

| Layer | Choice |
|---|---|
| Backend / contracts | Python, FastAPI, Pydantic |
| Front end | Streamlit (first iteration) |
| Storage / index | PostgreSQL, pgvector, PostgreSQL full-text search |
| Parsing | PyMuPDF and format-specific parsers |
| Embeddings | Sentence Transformers or a replaceable embedding provider |
| LLM | Pluggable LLM client |
| Testing / evaluation | pytest, custom evaluation harness on a golden dataset |

## Evaluation framework

- **Golden dataset:** questions with reference answers and relevant passages — fixed before any tuning. Never tune on the evaluation set.
- **Retrieval metrics:** Recall@k, Hit Rate@k, MRR or nDCG, context precision/recall.
- **Answer metrics:** answer correctness, faithfulness, citation validity, abstention quality.
- **Operations:** p50/p95 latency, error rate, cost per query.
- **Comparison:** at least two configurations (e.g. chunking strategies; lexical vs hybrid retrieval) evaluated on the same dataset; **all results published, including the weaker configuration**.

## Security, privacy and reliability

- Permission checks enforced **before** retrieval — no document content leaves the store for users without access.
- Prompt-injection defenses tested against hostile document content.
- Abstention as a first-class behaviour, tested deliberately.
- Known limitations and failure cases documented and published.

## Document provenance and access

The document registry preserves, for every document: ID, version, publisher, title, publication date, licence, URL, checksum, page/section locations and processing versions. Only approved public documents and licensed reference material are indexed; licence and source policy is published with the project.

## Build milestones

- **M1 — Contracts:** user questions and the expected answer/abstention contract; golden dataset with reference answers and relevant passages.
- **M2 — Registry:** approved source and licence policy; document registry with versions and checksums.
- **M3 — Parse and chunk:** parsing preserving page/section locations; structural chunking strategies compared.
- **M4 — Index and retrieve:** full-text + pgvector indexing; retrieval with permission filtering and optional reranking.
- **M5 — Generate and validate:** structured answers from supplied context only; citation ID/URL/location validation.
- **M6 — Evaluate and release:** abstention, prompt-injection and access-control tests; evaluation of at least two configurations; published quality, latency and cost results; demo and known limitations.

## Acceptance criteria

- [ ] Traceable document versions (registry with checksums).
- [ ] Every answer either validly cited or correctly abstained.
- [ ] No permission leakage in retrieval.
- [ ] Measured retrieval and answer quality on the golden dataset.
- [ ] Documented failure cases and limitations.
- [ ] Latency and cost reported alongside quality.

## Deliverables for publication

- [ ] **Architecture** — `docs/ARCHITECTURE.md` with the retrieval/answer pipeline and provenance model.
- [ ] **Source code** — API, retrieval, generation, validation and evaluation code; tagged releases from v0.1.0.
- [ ] **Reproduction instructions** — from a clean machine: registry setup, indexing, evaluation run, app launch.
- [ ] **Automated tests** — pytest suites including citation-validation, abstention, permission and injection tests.
- [ ] **Short demonstration** — screenshots or recording of grounded answers with citations, a correct abstention, and the evaluation report.
- [ ] **Honest performance results** — `docs/RESULTS.md`: full metric tables for compared configurations, latency, cost per query, failure cases.

## Related

- Course hub: [data-engineering-portfolio-course](https://github.com/collins-muchiri/data-engineering-portfolio-course)
- Sister projects: [cloud-data-platform](https://github.com/collins-muchiri/cloud-data-platform), [analytics-engineering-warehouse](https://github.com/collins-muchiri/analytics-engineering-warehouse)
