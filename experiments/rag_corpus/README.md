# M1 RAG baseline corpus

This directory defines the minimal static retrieval corpus for the M1
`LLM+RAG-to-IaC` baseline.

The corpus is intentionally simple and reproducible. It is designed for a
baseline in which a natural-language deployment scenario is used as the query,
BM25 keyword search retrieves the top-k Markdown sections, and those sections
are injected into the LLM prompt before Terraform/OpenTofu generation.

## Corpus version

`siac-rag-corpus-v0.1.0`

## Retrieval setup

- Retriever: BM25 keyword search.
- Query: the scenario natural-language request.
- Chunk unit: one Markdown section with a stable `chunk_id`.
- `top_k`: 5 chunks per scenario.
- Reranking: none.
- Vector database: none.
- Embeddings: none.

The corresponding machine-readable configuration is stored in
`experiments/config/rag_baseline_m1.json`.

## Documents

| Document | Role |
| --- | --- |
| `provider_terraform_aws_ecs_fargate.md` | Provider-oriented ECS/Fargate deployment guidance. |
| `provider_terraform_aws_alb_routing.md` | Public endpoint, ALB, listener, target group, and health-check guidance. |
| `provider_terraform_aws_rds_private.md` | Private RDS placement, DB subnet groups, backup, and deletion safeguards. |
| `provider_terraform_aws_s3_iam.md` | S3 storage, public-access blocking, encryption, versioning, and IAM least privilege. |
| `internal_module_snippets.md` | Internal Terraform/OpenTofu module patterns expected by the benchmark. |
| `benchmark_task_snippets.md` | Task-specific snippets for benchmark categories C1-C7. |
| `external_sources/` | Downloaded upstream Terraform AWS Provider documentation with provenance hashes. |

## Required logging for M1 runs

Each real M1 run should record:

- `retrieval_corpus_version`;
- `retriever`;
- `top_k`;
- `query`;
- `retrieved_chunk_ids`;
- `retrieved_sources`;
- `prompt_hash`;
- `model_name`;
- `model_version`;
- `generated_artifact_path`.

The existing controlled-emulation logs do not contain these fields because they
were generated before real LLM/RAG execution was wired.

## Copyright and provenance note

These files are benchmark-oriented summaries and original Terraform/OpenTofu
snippets. They are not copied provider documentation. When empirical runs are
performed, any external documentation excerpts added to the corpus should be
tracked with source URL, retrieval date, license/usage note, and chunk hash.
