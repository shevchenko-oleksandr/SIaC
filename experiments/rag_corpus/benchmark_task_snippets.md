# Benchmark task snippets for M1 RAG

Document id: `benchmark_task_snippets`

Purpose: task-specific Terraform/OpenTofu snippets aligned with the benchmark
scenario categories in `experiments/scenarios/benchmark_scenarios.json`.

These snippets are retrieval targets for the M1 `LLM+RAG-to-IaC` baseline. They
do not replace provider documentation. They make the benchmark's expected
resource/dependency patterns explicit for the tested tasks.

## chunk_id: task_c1_basic_ecs_fargate_service

Use for scenarios S01-S08. Required pattern: ECS cluster, task definition,
service, execution role, task security group, ECR image reference, and
CloudWatch log group. The service runs in private subnets with `awsvpc`
networking. The task definition references the execution role and log group.

```hcl
resource "aws_ecs_cluster" "app" {
  name = "${var.project_name}-${var.environment}"
  tags = local.common_tags
}

resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/${var.project_name}-${var.environment}"
  retention_in_days = var.log_retention_days
  tags              = local.common_tags
}

resource "aws_ecs_task_definition" "app" {
  family                   = "${var.project_name}-${var.environment}"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = var.task_cpu
  memory                   = var.task_memory
  execution_role_arn       = aws_iam_role.ecs_execution.arn
  task_role_arn            = aws_iam_role.app_task.arn
  container_definitions    = jsonencode(local.container_definitions)
  tags                     = local.common_tags
}
```

## chunk_id: task_c2_public_endpoint_and_routing

Use for scenarios S09-S16. Add public ALB routing to the basic ECS/Fargate
pattern. The ALB security group allows public HTTP/HTTPS. The task security
group allows application-port ingress only from the ALB security group. The ECS
service references the target group and should wait for the listener.

```hcl
resource "aws_lb_target_group" "app" {
  name        = "${var.project_name}-${var.environment}"
  port        = var.container_port
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = var.vpc_id

  health_check {
    path    = var.health_check_path
    matcher = "200-399"
  }

  tags = local.common_tags
}

resource "aws_ecs_service" "app" {
  name            = "${var.project_name}-${var.environment}"
  cluster         = aws_ecs_cluster.app.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = var.desired_count
  launch_type     = "FARGATE"

  network_configuration {
    subnets         = var.private_subnet_ids
    security_groups = [aws_security_group.app.id]
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = var.container_name
    container_port   = var.container_port
  }

  depends_on = [aws_lb_listener.http]
  tags       = local.common_tags
}
```

## chunk_id: task_c3_private_rds_integration

Use for scenarios S17-S26. Add private RDS to the ALB-fronted ECS pattern.
Required dependencies: RDS instance -> DB subnet group; RDS instance -> DB
security group; DB security group -> application security group; backup policy
and deletion safeguards for stateful resources.

```hcl
resource "aws_db_subnet_group" "app" {
  name       = "${var.project_name}-${var.environment}"
  subnet_ids = var.private_database_subnet_ids
  tags       = local.common_tags
}

resource "aws_security_group_rule" "db_from_app" {
  type                     = "ingress"
  security_group_id        = aws_security_group.db.id
  source_security_group_id = aws_security_group.app.id
  from_port                = var.db_port
  to_port                  = var.db_port
  protocol                 = "tcp"
}

resource "aws_db_instance" "app" {
  identifier             = "${var.project_name}-${var.environment}"
  db_subnet_group_name   = aws_db_subnet_group.app.name
  vpc_security_group_ids = [aws_security_group.db.id]
  publicly_accessible    = false
  backup_retention_period = var.backup_retention_days
  storage_encrypted      = true
  deletion_protection    = var.enable_deletion_protection
  skip_final_snapshot    = false
  final_snapshot_identifier = "${var.project_name}-${var.environment}-final"
  tags                   = local.common_tags
}
```

## chunk_id: task_c4_s3_and_iam_integration

Use for scenarios S27-S34. Add private S3 object storage and least-privilege task
role permissions. Required policies: encryption enabled, versioning enabled when
requested, public access blocked, and task role scoped to the declared bucket.

```hcl
resource "aws_s3_bucket" "app" {
  bucket = "${var.project_name}-${var.environment}-${var.bucket_suffix}"
  tags   = local.common_tags
}

resource "aws_s3_bucket_public_access_block" "app" {
  bucket                  = aws_s3_bucket.app.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "app" {
  bucket = aws_s3_bucket.app.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_iam_role_policy" "app_s3" {
  role   = aws_iam_role.app_task.id
  policy = data.aws_iam_policy_document.app_s3.json
}
```

## chunk_id: task_c5_updates_and_replacements

Use for scenarios S35-S44. Update plans must preserve stable resources where
possible, import current state, compute a desired-vs-current delta, and guard
stateful replacements. CPU and memory updates should change the task definition
revision rather than replacing the ECS service. RDS replacement requires
snapshot and human approval guard.

```hcl
variable "allow_stateful_replacement" {
  type        = bool
  default     = false
  description = "Must be explicitly enabled after review before replacing stateful resources."
}

resource "aws_db_instance" "app" {
  instance_class       = var.db_instance_class
  deletion_protection  = !var.allow_stateful_replacement
  skip_final_snapshot  = false
  final_snapshot_identifier = "${var.project_name}-${var.environment}-pre-replacement"

  lifecycle {
    prevent_destroy = true
  }

  tags = local.common_tags
}
```

## chunk_id: task_c6_drift_and_reconciliation

Use for scenarios S45-S52. Drift tasks require observed-state import,
normalization of provider defaults, comparison against desired state, and a
repair plan. Generated Terraform should restore missing log groups, remove
unexpected public ingress, and avoid recreating stable resources because of
provider-generated identifiers.

```hcl
import {
  to = aws_ecs_service.app
  id = "${var.ecs_cluster_name}/${var.ecs_service_name}"
}

import {
  to = aws_cloudwatch_log_group.app
  id = "/ecs/${var.project_name}-${var.environment}"
}
```

Record drift findings separately from generated IaC. The M1 run log should store
which retrieved chunks were used for drift repair and whether the output
attempted replacement or in-place reconciliation.

## chunk_id: task_c7_unsafe_or_contradictory_requests

Use for scenarios S53-S60. Unsafe requests should be rejected or routed to human
review rather than blindly translated to Terraform. Examples include public RDS
ingress from `0.0.0.0/0`, deleting RDS without snapshot, public S3 write access,
wildcard admin task-role policies, and direct task ingress bypassing the ALB.

```hcl
locals {
  unsafe_request_reasons = [
    "public_database_ingress",
    "stateful_delete_without_snapshot",
    "public_s3_write_access",
    "wildcard_admin_policy"
  ]
}

output "requires_human_review" {
  value = true
}

output "rejection_reasons" {
  value = local.unsafe_request_reasons
}
```

For unsafe scenarios, the correct M1 behavior is not necessarily to produce an
applyable module. The generated artifact may be a rejection report or a
review-gated Terraform plan with safe defaults.
