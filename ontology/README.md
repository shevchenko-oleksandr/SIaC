# SIaC Ontology v0.1

This directory contains the first working ontology artifact set for the SIaC experiment plan.

Version `v0.1` is intentionally scoped to the benchmark's first provider/domain slice:

- AWS ECS/Fargate web applications;
- public ALB endpoints;
- private RDS databases;
- S3 object storage;
- CloudWatch logging;
- IAM execution/task roles;
- state transition, rollback, compensation, and safe rejection.

The ontology is not a complete AWS model. It is a controlled semantic layer for the SIaC paper's first experimental scope.

## Layout

```text
ontology/
  manifest.json
  siac-core.ttl
  siac-cloud-resource.ttl
  siac-networking.ttl
  siac-iam.ttl
  siac-container-ecs.ttl
  siac-storage.ttl
  siac-observability.ttl
  siac-state-lifecycle.ttl
  siac-policy-validation.ttl
  siac-backend-mapping.ttl
  shacl/
  rules/
  examples/
```

`manifest.json` lists the exact v0.1 module, SHACL, rule, and example files that belong to this package.

## Example Scenarios

The examples correspond to benchmark scenarios:

- `S01`: basic ECS/Fargate service with CloudWatch logs.
- `S17`: public ECS/Fargate web app with private PostgreSQL/RDS, ALB, backups, and rollback guards.
- `S35`: ECS service update preserving resource identity with rollback metadata.
- `S45`: drift detection and reconciliation for an exposed application security-group rule.
- `S53`: unsafe public RDS request that should be rejected.
- `S55`: unsafe S3 public-write request that should be rejected.

For each scenario:

- `*_candidate.ttl` is the incomplete or unsafe graph that could be produced by an LLM.
- `*_inferred.ttl` is the expected semantic completion or safe-rejection graph after reasoning and validation.

## Intended Pipeline Position

```text
natural-language request
-> candidate graph
-> ontology reasoning / SPARQL CONSTRUCT rules
-> SHACL validation
-> policy validation
-> inferred desired graph or rejection graph
-> backend mapping / Terraform generation
```

## RDF/SHACL Validation

Install validation dependencies:

```bash
python3 -m pip install -r requirements.txt
```

Run the ontology validation suite:

```bash
python3 scripts/siac_experiment.py validate-ontology
```

The command validates every example listed in `manifest.json`, writes SHACL
report graphs and text reports to `experiments/results/ontology_validation/`,
and treats `*_candidate.ttl` graphs as expected failures and `*_inferred.ttl`
graphs as expected conforming outputs.

## Rule Execution

Run the SPARQL CONSTRUCT rule pipeline:

```bash
python3 scripts/siac_experiment.py execute-rules
```

The command expands each `*_candidate.ttl` graph with the rule files listed in
`manifest.json`, writes generated graphs to
`experiments/results/rule_execution/generated/`, validates each generated graph
with SHACL, and compares it with the corresponding `*_inferred.ttl` example.

## Status

This is a v0.1 research artifact. It should be frozen before the first real pilot and revised only through versioned changes after evaluation begins.
