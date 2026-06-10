# Terraform AWS ECS/Fargate guidance

Document id: `provider_terraform_aws_ecs_fargate`

Purpose: provider-oriented guidance for generating Terraform/OpenTofu resources
for containerized web applications on AWS ECS/Fargate.

## chunk_id: ecs_fargate_001_core_resources

An ECS/Fargate service usually requires an ECS cluster, task definition, ECS
service, execution IAM role, application task role, container image reference,
CloudWatch log group, network configuration, and security groups. The task
definition should use `requires_compatibilities = ["FARGATE"]`, `network_mode =
"awsvpc"`, CPU and memory values supported by Fargate, and an execution role
that can pull from ECR and write logs.

## chunk_id: ecs_fargate_002_task_definition

The task definition is the central resource that binds the container image,
container port, CPU, memory, environment variables, log configuration, execution
role, and task role. Container definitions should include a log driver such as
`awslogs`, a log group, region, and stream prefix. The task role should contain
application permissions only; image pull and log write permissions belong to the
execution role.

## chunk_id: ecs_fargate_003_service_networking

An ECS service using Fargate and `awsvpc` networking must be placed in subnets
and associated with security groups. Public services normally run in private
subnets behind an ALB, while the ALB is the public ingress point. The ECS
service should depend on the listener or target group association so that
routing exists before service creation.

## chunk_id: ecs_fargate_004_image_and_registry

The container image should be referenced from a declared ECR repository or from
an approved external registry. When the image is in ECR, the execution role must
allow authorization token retrieval, image layer download, and image metadata
access. The benchmark treats missing image provenance as a semantic requirement
gap.

## chunk_id: ecs_fargate_005_observability

Every ECS/Fargate service should include CloudWatch logging. A log group should
be declared with a retention policy and tags. The task definition should connect
container logs to that group. Missing logs reduce observability and should be
counted as missing semantic intent when the scenario requires operational
visibility.
