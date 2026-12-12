# IAM Role Trust Relationships

This directory contains reference JSON documents for the IAM role trust relationships used by the AWS HA EKS Microservices platform.

## Trust Relationship Categories

| Trust relationship | Purpose |
|---|---|
| EKS Cluster | Allows the Amazon EKS service to assume the cluster IAM role |
| EKS Node Group | Allows the required EC2 service to assume the worker-node IAM role |
| GitHub Actions OIDC | Allows the authorized GitHub Actions identity to assume the CI/CD IAM role |
| User Service Pod Identity | Allows the EKS Pod Identity service principal to assume the User Service IAM role |
| Product Service Pod Identity | Allows the EKS Pod Identity service principal to assume the Product Service IAM role |
| Order Service Pod Identity | Allows the EKS Pod Identity service principal to assume the Order Service IAM role |

## Security Guidelines

- Restrict trust to the required AWS service or federated identity.
- For GitHub Actions, restrict OIDC trust conditions to the intended GitHub organization, repository, and branch or environment.
- For EKS Pod Identity, use the appropriate service principal and supported trust conditions.
- Avoid broad or unnecessary trust relationships.
- Never include credentials, tokens, or other secrets.

## Important

These files are reference copies for documentation. Before using a trust policy, verify it against the actual IAM role configuration in AWS.

