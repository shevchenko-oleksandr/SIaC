# Terraform AWS S3 and IAM guidance

Document id: `provider_terraform_aws_s3_iam`

Purpose: provider-oriented guidance for S3 buckets used by ECS applications and
least-privilege IAM policies.

## chunk_id: s3_iam_001_bucket_baseline

An application S3 bucket should be declared with tags, server-side encryption,
and public-access blocking. Public read or write access should not be generated
unless the scenario explicitly asks for public objects and the policy is
reviewed. The benchmark treats accidental public bucket exposure as unsafe.

## chunk_id: s3_iam_002_versioning_and_lifecycle

When object durability, rollback, or lifecycle-ready storage is requested, the
bucket should enable versioning and may define lifecycle rules. Versioning is a
semantic requirement in scenarios that mention recoverability or protected
object storage.

## chunk_id: s3_iam_003_task_role_access

The ECS task role should receive only the S3 actions required by the
application, such as `s3:GetObject`, `s3:PutObject`, `s3:ListBucket`, or
`s3:DeleteObject` when deletion is explicitly required. Policies should scope
access to the declared bucket ARN and object ARN, not to all buckets.

## chunk_id: s3_iam_004_execution_role_boundary

The ECS execution role is for platform operations such as pulling container
images and writing logs. Application access to S3 belongs in the task role.
Combining broad application permissions into the execution role is an IAM
least-privilege failure.

## chunk_id: s3_iam_005_policy_edges

The generated IaC should make the dependency from task role policy to bucket
explicit when the policy references bucket ARNs. It should also avoid wildcard
admin policies. If the request combines public web access with private object
storage, public ingress must remain limited to the ALB while S3 stays private.
