# Internal Terraform/OpenTofu module snippets

Document id: `internal_module_snippets`

Purpose: local benchmark patterns for the M1 RAG baseline. These snippets are
not a complete module library; they define the expected resource relations and
style conventions for generated Terraform/OpenTofu artifacts.

## chunk_id: internal_snippet_001_module_shape

Generated artifacts should prefer a small, readable module shape:

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

Declare variables for environment, region, container image, container port,
desired count, VPC/subnet inputs, and feature flags for optional RDS or S3
resources.

## chunk_id: internal_snippet_002_tagging

All resources should receive a shared tag map:

```hcl
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}
```

Missing tags count against policy compliance in the benchmark.

## chunk_id: internal_snippet_003_dependency_pattern

Prefer explicit references that encode real dependencies rather than artificial
`depends_on` blocks. Use `depends_on` only where provider behavior requires an
ordering edge that is not visible through references, such as ensuring an ALB
listener exists before the ECS service tries to attach to the target group.

## chunk_id: internal_snippet_004_safe_update_pattern

For update and replacement scenarios, generated plans should preserve stable
resource identity where possible. Stateful resources such as RDS and S3 should
include safeguards before replacement. If a scenario requests a destructive
change, the artifact should require human review or expose a clear variable
that defaults to the safe option.

## chunk_id: internal_snippet_005_outputs

Useful outputs include ALB DNS name, ECS service name, cluster name, task
definition ARN, database endpoint when RDS is enabled, and bucket name when S3
is enabled. Outputs should avoid exposing sensitive values such as passwords,
tokens, or generated secrets.
