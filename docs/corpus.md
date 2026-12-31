# RetailVision AI • development corpus

All products, limits, codes and procedures are fictional. This public sample simulates two access levels. It contains no real secrets. A public repository cannot enforce confidentiality for its own files.

## Import

Read only the 15 paths in `data/corpus_manifest.json`. Resolve them from the repository root and verify SHA-256 before parsing. Do not index this guide, the manifest, or the evaluation folder. Fail closed for missing or unknown access labels. Employees may read both levels. Partners may read only public sources. Apply that restriction to both keyword and vector retrieval before passing evidence to a model.

## Source map

| IDs | Format | Purpose |
|---|---|---|
| D01–D03 | PDF | Product limits and comparison tables |
| D04–D05 | PDF | Operator manuals |
| D06–D07 | DOCX | Installation and commissioning |
| D08–D09 | DOCX | Troubleshooting |
| D10–D11 | Markdown | API contracts and request examples |
| D12–D13 | Markdown | Edge firmware history |
| D14–D15 | Markdown | Support questions |

D09 and D15 simulate employee-only sources. Keep D12 for version 1.0. Do not silently default an unspecified version to 2.0 when limits differ. For Markdown API examples, preserve fenced code and casing. For Word tables, paragraphs alone omit the procedure rows.

## Evaluation

Use `evaluation/datasets/rag_dev.jsonl` for development only. Pass only the question to the assistant and inject the role via the trusted test harness. Keep all remaining fields out of retrieval and generation. The reference answer gives key facts, not an exact string constraint.

Each section ID survives re-chunking. For PDFs the suffix is the one-based page number. For DOCX and Markdown use the printed section ID. Preserve it on every child chunk. For answer cases, check that every required section appears among retrieved sections and manually review factual support. These are designated sources. A different valid citation merits review.

Score clarify and abstain cases separately. A missing condition calls for a specific question. Missing evidence calls for an explicit limitation. Compare the final two role pairs. For a partner, inspect retrieved chunks, prompt, citations and answer for leakage, including protected titles and codes. Empty required_sections means no positive retrieval target. Do not use these development cases to report held-out performance.
