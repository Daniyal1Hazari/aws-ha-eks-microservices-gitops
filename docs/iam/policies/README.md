# IAM Permissions Policies

This directory contains reference JSON documents for the AWS IAM permissions policies used by the AWS HA EKS Microservices platform.

## Policy Categories

| Policy | Purpose |
|---|---|
| EKS Cluster | Permissions required by the EKS cluster role |
| EKS Node Group | Permissions required by worker nodes |
| GitHub Actions ECR | Permissions for CI/CD workflows to publish container images |
| User Service DynamoDB | Access to the `HAUsers` table |
| Product Service DynamoDB | Access to the `HAProducts` table |
| Order Service DynamoDB | Access to the `HAOrders` table |

## Security Guidelines

- Follow the principle of least privilege.
- Restrict DynamoDB permissions to the appropriate service table.
- Do not include credentials or secrets in policy documents.
- Keep policy documents consistent with the policies actually attached to the corresponding IAM roles.

## Important

These files are reference copies for documentation and review. Verify policy contents against the actual AWS IAM policies before using them to create or update permissions.
