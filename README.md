# AWS High Availability EKS Microservices – GitOps Repository

This repository contains the Kubernetes deployment manifests and GitOps configuration for an AWS-based, highly available microservices application running on Amazon Elastic Kubernetes Service (Amazon EKS).

It is the GitOps repository for the application source repository:

**Application Repository:** [aws-ha-eks-microservices](https://github.com/Daniyal1Hazari/aws-ha-eks-microservices)

The project demonstrates containerized microservices deployment, Kubernetes orchestration, automated CI/CD integration, AWS IAM security, DynamoDB connectivity, application load balancing, autoscaling, and monitoring.

---

## Project Overview

The application is deployed on Amazon EKS using Kubernetes manifests organized with Kustomize.

The system consists of:

- Frontend application
- Backend API
- User Service
- Product Service
- Order Service
- Amazon DynamoDB tables
- AWS Application Load Balancer
- Amazon EKS worker nodes
- Argo CD for GitOps-based deployment management
- GitHub Actions for CI/CD automation

Each business microservice communicates with its dedicated DynamoDB table using an individual IAM role through EKS Pod Identity.

## Architecture

```text
                 Developer
                     |
                     v
          Application GitHub Repository
                     |
                     v
             GitHub Actions CI/CD
                     |
          Build and Push Container Images
                     |
                     v
                Amazon ECR
                     |
                     v
          Update GitOps Repository
                     |
                     v
                  Argo CD
              Manual Sync
                     |
                     v
              Amazon EKS Cluster
                     |
        +------------+-------------+
        |            |             |
        v            v             v
     Frontend    Backend API    Microservices
        |            |          /     |     \
        |            |         v      v      v
        |            |       User  Product  Order
        |            |       Service Service Service
        |            |         |      |      |
        |            |         v      v      v
        |            |       DynamoDB Tables
        |            |
        +------------+
              |
              v
       AWS Application
        Load Balancer
              |
              v
           End Users
```

## AWS Infrastructure

| Component | Configuration |
|---|---|
| Cloud Provider | Amazon Web Services |
| Region | ap-south-1 |
| Kubernetes Platform | Amazon EKS |
| EKS Cluster | `ha-eks-microservices-cluster` |
| Kubernetes Namespace | `microservices` |
| Container Registry | Amazon ECR |
| Load Balancing | AWS Application Load Balancer |
| Database | Amazon DynamoDB |
| Workload Identity | EKS Pod Identity |
| Monitoring | Amazon CloudWatch |
| Notifications | Amazon SNS |
| GitOps | Argo CD |
| CI/CD | GitHub Actions |
| Manifest Management | Kubernetes YAML and Kustomize |

## Microservices

| Service | Responsibility |
|---|---|
| Frontend | User-facing web application |
| Backend API | Handles frontend requests and communicates with backend services |
| User Service | User-related operations using DynamoDB |
| Product Service | Product-related operations using DynamoDB |
| Order Service | Order-related operations using DynamoDB |

### DynamoDB Tables

Each business service accesses its dedicated DynamoDB table.

| Microservice | DynamoDB Table |
|---|---|
| User Service | `HAUsers` |
| Product Service | `HAProducts` |
| Order Service | `HAOrders` |

IAM permissions are separated by service to follow the principle of least privilege.

## CI/CD and GitOps Workflow

The deployment workflow connects the application repository, GitHub Actions, Amazon ECR, this GitOps repository, and Argo CD.

1. Developer pushes application code to the application GitHub repository.
2. GitHub Actions executes the configured CI/CD workflow.
3. Application container images are built.
4. Container images are pushed to Amazon ECR.
5. The workflow updates the corresponding deployment image reference in this GitOps repository.
6. Argo CD detects the repository change.
7. The updated application is deployed to Amazon EKS after a manual Argo CD sync.

**Deployment note:** Argo CD synchronization is manually triggered in this project. Repository changes are not automatically applied to the cluster without that sync operation.

## Kubernetes Repository Structure

```text
kubernetes/
│
├── backend-api/
│
├── data-change/
│
├── frontend/
│
├── ingress/
│
├── namespace/
│
├── order-service/
│
├── product-service/
│
├── service-accounts/
│
├── user-service/
│
└── kustomization.yaml
```

The Kubernetes directory contains the deployment manifests and Kustomize configuration used to organize the application resources.

## IAM and Security

IAM documentation is maintained under `docs/iam/`.

It includes:

- GitHub Actions ECR permissions
- DynamoDB permissions for individual microservices
- EKS cluster and worker node policy references
- GitHub Actions OIDC trust relationship
- EKS cluster and node group trust relationships
- EKS Pod Identity trust relationships for the three business services

### Security Design

- GitHub Actions uses OIDC-based AWS authentication.
- Microservices use dedicated IAM roles through EKS Pod Identity.
- DynamoDB access is separated by service.
- Application workloads run inside a dedicated Kubernetes namespace.
- AWS permissions are documented separately for easier review and maintenance.

**Documentation note:** IAM JSON files are reference and configuration documentation. Managed policy inventory files are not standalone deployable IAM permission policies. Verify documented role names, ARNs, and permissions against the deployed AWS environment before using these files to recreate infrastructure.

## High Availability and Resilience Validation

The project includes practical validation of Kubernetes application availability and recovery.

| Test | Validation |
|---|---|
| Backend API Pod Self-Healing | Deleted pod was automatically replaced by Kubernetes |
| Pod Readiness | Replacement replicas reached Ready state |
| Worker Node Distribution | Backend API replicas verified on separate worker nodes |
| API Recovery | Successful HTTP 200 requests after recovery |
| Backend API Load Test | 50 successful HTTP 200 requests |
| HPA Scale-Out | Verified automatic scaling under CPU load |
| HPA Scale-In | Verified replica reduction after load decreased |

These tests demonstrate Kubernetes workload recovery and horizontal scaling behavior.

## Monitoring and Alerting

Amazon CloudWatch and Amazon SNS are used for infrastructure monitoring and notifications.

Implemented monitoring includes:

- Worker node CPU utilization monitoring
- CloudWatch CPU alarms for both worker nodes
- SNS email subscription
- Alarm-triggered email notifications
- Alarm recovery notifications
- Kubernetes node and pod metrics validation

Both worker node CPU alarm workflows were tested, including alarm triggering and recovery.

## Data Change Validation

The project also validates an automated data-change workflow.

A backend code change is pushed to GitHub, processed through GitHub Actions, published to Amazon ECR, and deployed through the GitOps workflow.

The updated application behavior is then verified through DynamoDB, the Backend API, and the frontend.

One verified test record:

- User ID: `user-1003`
- Email: `pipeline-test-1003@example.com`

## Documentation

Additional project documentation is available under `docs/`.

```text
docs/
│
├── README.md
│
└── iam/
    ├── README.md
    │
    ├── policies/
    │
    └── trust-relatioship/
```

The IAM documentation contains policy references, permission documentation, and trust relationship examples.

## Repository Purpose

This repository serves as the deployment configuration source of truth for the Kubernetes application.

It demonstrates practical experience with:

- AWS cloud infrastructure
- Amazon EKS and Kubernetes
- Docker and Amazon ECR
- GitHub Actions CI/CD
- GitOps deployment practices
- Argo CD
- Kubernetes services and ingress
- Kustomize
- AWS IAM and EKS Pod Identity
- Amazon DynamoDB
- Horizontal Pod Autoscaling
- Amazon CloudWatch and SNS
- High availability and application recovery testing

## Related Repository

**Application Source Code:**  
https://github.com/Daniyal1Hazari/aws-ha-eks-microservices

**GitOps Configuration:**  
https://github.com/Daniyal1Hazari/aws-ha-eks-microservices-gitops

---

**Project:** AWS High Availability EKS Microservices

**Cloud Provider:** Amazon Web Services

**Kubernetes Platform:** Amazon EKS

**Deployment Management:** Argo CD and Kustomize
