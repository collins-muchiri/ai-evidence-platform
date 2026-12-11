# AI Evidence Platform: Release and Deployment Plan

**Release target:** v0.1.0 local evidence retrieval demo; v0.2.0 persistent database/vector retrieval; v1.0.0 secured and evaluated service.

## Outcome
A reviewer can ingest approved synthetic documents, retrieve relevant passages, inspect source/page citations, observe abstention when evidence is insufficient, run a fixed evaluation set and reproduce quality/latency measurements. Generated prose must never be presented as evidence without a traceable source.

## Architecture
Document intake -> file validation and checksum/version registry -> parsing and page-aware chunking -> metadata and access labels -> retrieval -> evidence selection -> citation validation -> optional LLM synthesis -> answer with citations or abstention. PostgreSQL/pgvector is a target deployment; local SQLite is the development demonstration, not a production substitute.

## Milestones and gates
1. **M0, local reproduction:** clean install, tests, bootstrap demo and API health check.
2. **M1, ingestion integrity:** validate MIME/size limits, checksums, duplicate handling, document versions, parser errors and source metadata.
3. **M2, retrieval baseline:** run golden questions; report hit-rate@k, MRR/nDCG, recall, latency and failure examples. Freeze dataset and relevance labels.
4. **M3, citation correctness:** require citation IDs to resolve to stored source, page/section and exact passage; test fabricated, stale and unauthorized citations.
5. **M4, safety and privacy:** enforce access filters before retrieval; test cross-tenant leakage, prompt injection in documents, malicious files, PII handling, deletion/retention and audit logs.
6. **M5, generation evaluation:** compare retrieval-only extracts with LLM answers; grade factual support, completeness, abstention and unsupported-claim rate using human-labelled cases.
7. **M6, deployment:** deploy API with managed PostgreSQL/pgvector, private secrets, TLS, authentication, rate limits, backups and observability. Use only synthetic/public approved documents.
8. **M7, release:** independent operator reproduction, load/security tests, demo recording and tagged release.

## Reproduction and demo
Follow README install and bootstrap steps, run pytest, launch FastAPI and execute the fixed evaluation script. Demo: ingest two approved synthetic files -> ask a question -> show retrieved passages -> inspect citations -> ask an unanswerable question -> show abstention -> run evaluation report.

## Evaluation and monitoring
Publish dataset size, chunking configuration, embedding model/version, top-k, retrieval metrics, citation validity, unsupported answer rate, p50/p95 latency, token usage and cost per query. Report sample size and hardware. Monitor ingestion failures, retrieval empty-rate, citation errors, latency, model errors and cost. Never infer accuracy from a tiny smoke test.

## Roles
Maintainer: API/retrieval implementation. Product owner: approved evidence use cases. QA/evaluation lead: golden set, adversarial tests and human grading. Security/privacy reviewer: access controls and retention. Technical writer: data provenance and operating guide. Independent reviewer: clean-room test.

## Release decision
No production use until access isolation, citation integrity, prompt-injection tests, backup/restore, evaluation thresholds and operational monitoring pass. LLM output is decision support, not an authoritative record.
