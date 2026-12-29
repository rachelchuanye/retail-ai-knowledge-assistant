# Retail AI Knowledge Assistant

A retrieval-augmented generation (RAG) knowledge assistant
for retail AI products, designed for technical presales,
solution architects, and technical support engineers.

## Project Status

Under development.

## Objectives

- Provide evidence-based answers to product-related questions.
- Support multilingual knowledge retrieval.
- Retrieve product specifications and deployment instructions.
- Provide traceable document citations.
- Enforce document-level access control.
- Evaluate retrieval quality and answer reliability.

## Planned Architecture

- Document ingestion and preprocessing
- Text chunking and metadata extraction
- Embedding generation
- Vector and keyword retrieval
- Hybrid search and reranking
- Context construction and grounded generation
- Retrieval and generation evaluation

## Technology Stack

- Python 3.12
- NumPy
- Pydantic
- PostgreSQL with pgvector (planned)
- FastAPI (planned)
- Docker and Kubernetes (planned)

## Development Setup

Install dependencies:

```bash
uv sync --locked
```

Run code quality checks:

```bash
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy app tests
```

## Data Disclaimer

This project uses synthetic product documentation and
fictional business scenarios for demonstration and evaluation.

No proprietary company documents or customer data are included.
EOF