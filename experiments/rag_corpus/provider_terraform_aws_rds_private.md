# Terraform AWS private RDS guidance

Document id: `provider_terraform_aws_rds_private`

Purpose: provider-oriented guidance for private database placement, RDS subnet
groups, security groups, backup policy, and deletion safeguards.

## chunk_id: rds_private_001_private_placement

An RDS instance for an application database should be placed in private subnets
unless the scenario explicitly requests a public database. Public accessibility
should normally be disabled. The database should be reachable from the
application security group, not from public CIDR ranges.

## chunk_id: rds_private_002_db_subnet_group

RDS placement requires a DB subnet group containing the intended database
subnets. For high availability or future compatibility, the subnet group should
span more than one availability zone when possible. The RDS instance should
reference this DB subnet group explicitly.

## chunk_id: rds_private_003_database_security_group

The database security group should allow inbound traffic only from the
application task security group on the database port, for example 5432 for
PostgreSQL or 3306 for MySQL. The security group should not allow `0.0.0.0/0`
ingress. The benchmark treats public database ingress as a policy violation.

## chunk_id: rds_private_004_backup_and_encryption

Stateful database resources should include backup retention, storage
encryption, and tags. Backup retention and encryption are required when the
scenario mentions persistence, rollback, or protected stateful resources.
Missing backup policy reduces rollback correctness.

## chunk_id: rds_private_005_deletion_safeguards

Destructive database changes should be guarded. A safe plan should include
deletion protection, final snapshot or snapshot-before-delete behavior, and
human review for irreversible replacement. For update scenarios, the generated
artifact should avoid unnecessary database recreation.
