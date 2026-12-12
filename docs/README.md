# Project Documentation

This directory contains technical documentation for the AWS High Availability EKS Microservices project.

## Documentation Structure

```text
docs/
├── README.md
└── iam/
    ├── README.md
    ├── policies/
    │   └── README.md
    └── trust-relatioship/
        └── README.md
```

## Documentation Sections

### IAM Documentation

The `iam/` directory contains reference documentation for AWS Identity and Access Management configurations used by the project.

It includes:

- IAM permission policies for GitHub Actions and EKS microservices.
- IAM trust relationships for GitHub Actions OIDC, EKS cluster, EKS node group, and EKS Pod Identity roles.
- Reference JSON documents for reviewing IAM configurations.

**Important:** These files are documentation references. Actual IAM roles, permission policies, and trust relationships are configured and managed in AWS IAM.
