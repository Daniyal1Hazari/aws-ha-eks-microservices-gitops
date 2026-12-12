# IAM Security Documentation

This directory documents the AWS Identity and Access Management (IAM) configuration used by the AWS HA EKS Microservices platform.

## Directory Structure

- `policies/` – IAM permissions policies assigned to AWS roles.
- `trust-relationships/` – IAM role trust policies defining which AWS services or identities can assume each role.

## Security Principles

- Apply least-privilege permissions.
- Use dedicated IAM roles for individual workloads.
- Use Amazon EKS Pod Identity for microservice AWS access.
- Use GitHub Actions OIDC federation instead of long-lived AWS credentials.
- Do not commit access keys, secret keys, passwords, or tokens.

## Policy Documentation

The JSON files in this directory are reference copies of the policies used by the project. They are maintained for review, traceability, and portfolio documentation.

