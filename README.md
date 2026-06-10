# SIaC Supplementary Artifacts

This repository branch contains the supplementary artifacts for the SIaC publication.

The branch is intentionally limited to:

- benchmark scenario definitions;
- ontology artifacts;
- SHACL validation shapes;
- SPARQL/CONSTRUCT rules;
- RAG baseline corpus and configuration.

It does not include execution-result claims, generated result tables, deployment logs, or runtime-evaluation outputs.

## Repository structure

```text
ontology/                 SIaC ontology, SHACL shapes, and SPARQL rules
experiments/scenarios/    Benchmark scenario definitions
experiments/rag_corpus/   RAG baseline corpus and chunk manifests
experiments/config/       RAG baseline configuration
```

## RAG baseline

The RAG materials are provided only for the `LLM+RAG-to-IaC` baseline. They are not part of the Full SIaC semantic-control pipeline.

## Artifact scope

This branch is intended as a clean artifact package for benchmark, ontology, and RAG reproducibility.
