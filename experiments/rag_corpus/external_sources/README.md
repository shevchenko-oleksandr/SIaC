# External RAG sources

This directory contains downloaded upstream documentation used as source
material for the M1 `LLM+RAG-to-IaC` baseline.

The current external source set is downloaded from the official
`hashicorp/terraform-provider-aws` repository, branch `main`, observed at commit
`89eac2c3639d774f643a141ff3a8126de12f13f1` on 2026-06-09.

Machine-readable provenance and SHA-256 hashes are stored in
`source_manifest.json`.

These upstream files are kept separate from the curated benchmark chunks so that
the corpus can support two modes:

- curated BM25 over stable benchmark chunks in `experiments/rag_corpus/*.md`;
- extended BM25 over downloaded upstream provider docs when a larger context
  corpus is needed.
