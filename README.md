# GraphRAG PD Finder

A graph based Retrieval-Augmented Generation Platform for engineering documents, technical specifications and SCPI commands.

# Project Status

Under Active Development.

Current milestone: Architecture baseline and repository initialization.

## Problem Statement

Engineering knowledge is distributed across large technical documents, tables, product specifications and multiple revisions.

Finding accurate information manually requires significant human effort, particularly when answering questions involving relationships between products, commands, parameters and document revisions.

This project aims to provide permission-aware engineering knowledge retrieval with traceable supporting evidence.

## Project Objectives

 - Retrieve information from engineering documents.
 - Support exact SCPI command searches.
 - Construct a version-aware knowledge graph.
 - Discover relationships between engineering entities.
 - Support incremental document ingestion.
 - Generate grounded answers with citations.
 - Maintain isolated knowledge domains.
 - Evaluate retrieval accuracy and answer quality.

 ## Planned Knowledge Domains

 | Domain | Local directory | Purpose |
|---|---|---|
| X-Series | data/Analyzer | Analyzer documents |
| Sources | data/Sources | Signal source documents |
| Personal | data/Personal | User-specific documents |

The data/Explainer Files directory contains architectural reference material and is excluded from searchable content.

## Planned Technology Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | Next.js, TypeScript |
| Data validation | Pydantic |
| Local relational storage | SQLite |
| Lexical search | SQLite FTS5, BM25 |
| Graph storage | Repository abstraction |
| Optional vector search | Qdrant |
| Rank fusion | Reciprocal Rank Fusion |
| Reranking | FlashRank |
| Testing | Pytest |
| Version control | Git, GitHub |

## Architecture Overview

```mermaid
flowchart TD
    A[Frontend] --> B[FastAPI Backend]
    B --> C[Authorization]
    C --> D[Ingestion Engine]
    C --> E[Retrieval Engine]

    D --> F[Document Processing]
    F --> G[Knowledge Graph]
    F --> H[Search Indexes]

    E --> G
    E --> H

    E --> I[Rank Fusion]
    I --> J[Graph Context Expansion]
    J --> K[Reranking]
    K --> L[Grounded Generation]
    L --> M[Answer and Citations]
```

## Architectural Principles

### Structure-Aware Ingestion

Preserve document structure, heading hierarchy, tables and source metadata during extraction.

### Graph-Aware Retrieval

Represent Engineering entities and their relationships explicitly to support multi-hop retrieval.

### Hybrid-Retrieval

Combine graph traversal, exact SCPI matching, lexical search and optional vector retrieval.

### Incremental Updates

Process changed document content and affected graph relationships while preserving revision history.

### Permission-aware Retrieval

Enforce authorization across documents, chunks, graph nodes, relationships and citations.

### Provider Independence

Keep model-provider implementations separate from core application logic.

## Repository Strategy

This project follows a monorepo architecture.

The backend, frontend, infrastructure and documentation will share a single version controlled repository.

## Data privacy

Local datasets, credentials, authentication cookies, generated indexes and databases must remain outside version control.

Public demonstrations will use approved public or synthetic datasets.

## Development approach

Each component follows an incremental engineering process.

1. Requirements
2. Architecture design
3. Implementation
4. Testing
5. Verification
6. Documentation
7. Version control
