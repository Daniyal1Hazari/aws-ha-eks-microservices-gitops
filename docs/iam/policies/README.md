# AWS IAM Permissions Policies

This directory contains reference documentation for the IAM permissions policies used by the AWS HA EKS Microservices platform.

## Policy Inventory

| File | Policy / Role | Purpose |
|---|---|---|
| `github-actions-ecr-policy.json` | GitHub Actions ECR Role | Authenticate and push container images to Amazon ECR |
| `user-service-dynamodb-policy.json` | User Service IAM Role | Access the `HAUsers` DynamoDB table |
| `product-service-dynamodb-policy.json` | Product Service IAM Role | Access the `HAProducts` DynamoDB table |
| `order-service-dynamodb-policy.json` | Order Service IAM Role | Access the `HAOrders` DynamoDB table |
| `eks-cluster-policy.json` | EKS Cluster IAM Role | Documents the AWS-managed EKS cluster policy |
| `eks-nodegroup-policy.json` | EKS Worker Node IAM Role | Documents AWS-managed worker-node policies |

## Microservice Permissions

Each business microservice has a dedicated IAM role and DynamoDB table.

| Service | DynamoDB Table | Access |
|---|---|---|
| User Service | `HAUsers` | Read and write |
| Product Service | `HAProducts` | Read and write |
| Order Service | `HAOrders` | Read and write |

The intended design follows the principle of least privilege by separating business-service database access.

## AWS Managed Policies

The following AWS-managed policies are documented:

- `AmazonEKSClusterPolicy`
- `AmazonEKSWorkerNodePolicy`
- `AmazonEC2ContainerRegistryPullOnly`

AWS-managed policy documents are maintained by AWS. The corresponding JSON files in this repository identify the policies and their purposes; they are not copies of the complete AWS-managed permission documents.

## Security Principles

- Follow least-privilege IAM permissions.
- Use separate IAM roles for individual microservices.
- Restrict DynamoDB access to the relevant service table.
- Use GitHub Actions OIDC federation instead of long-lived AWS credentials.
- Avoid wildcard resource permissions wherever possible.
- Never commit AWS access keys, passwords, tokens, or other secrets.

## Important Verification Notes

The JSON files are reference documentation, not automatically deployed IAM configurations.

Before using or presenting them as exact copies of the live AWS configuration:

1. Compare each document with the corresponding IAM policy in AWS.
2. Verify the attached managed policies on the EKS cluster and worker-node roles.
3. Confirm the GitHub Actions role and ECR repository ARN.
4. Confirm the DynamoDB table ARNs and allowed actions.
5. Review trust relationships separately under `trust-relationships/`.

## Related Documentation

See `../trust-relationships/` for the IAM role trust policies governing AWS services, GitHub Actions OIDC, and EKS Pod Identity.
