# Terraform AWS ALB routing guidance

Document id: `provider_terraform_aws_alb_routing`

Purpose: provider-oriented guidance for public HTTP/HTTPS endpoints, Application
Load Balancers, listeners, target groups, health checks, and security-group
relations.

## chunk_id: alb_routing_001_public_endpoint

For a public web application, the Application Load Balancer is the public
endpoint. The ALB should be placed in public subnets and use a security group
that allows only the requested public ports, commonly 80 and/or 443. The ECS
tasks should not expose their service port directly to the internet.

## chunk_id: alb_routing_002_target_group

An ECS/Fargate service behind an ALB needs a target group with `target_type =
"ip"` because Fargate tasks receive elastic network interfaces rather than
instance targets. The target group port and protocol must match the container
listener expectations, and the ECS service `load_balancer` block must reference
the target group ARN, container name, and container port.

## chunk_id: alb_routing_003_listener_and_rules

An ALB listener receives traffic on the public port and forwards it to the
target group. For the basic benchmark scenarios, a single listener with a
default forward action is sufficient. More specific routing rules should be
used only when the scenario asks for path-based or host-based routing.

## chunk_id: alb_routing_004_health_check

A target group should define a health check path, matcher, interval, timeout,
and threshold values. The path must correspond to an endpoint served by the
application. Missing health checks increase plan/apply and post-check risk
because unhealthy services can be created without a clear readiness signal.

## chunk_id: alb_routing_005_security_group_edges

The ALB security group should allow public ingress only on the public endpoint
ports. The application task security group should allow ingress only from the
ALB security group on the container port. This relation is a required semantic
dependency in SIaC scenarios with public load-balanced ingress.
