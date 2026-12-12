# AWS EKS Microservices – Infrastructure and Deployment Evidence

This directory contains screenshots demonstrating the AWS infrastructure, CI/CD pipeline, GitOps deployment process, Kubernetes operations, high availability validation, autoscaling, and monitoring for the AWS High Availability EKS Microservices project.

These screenshots provide practical evidence of the deployment and operational workflows implemented in this project.

## Screenshot Index

### 1. AWS Infrastructure and Kubernetes

| No. | Screenshot | Description |
|---|---|---|
| 101 | `101-ha-eks-cluster-overview.png` | Amazon EKS cluster overview. |
| 102 | `102-ha-eks-worker-nodes.png` | EKS worker node status. |
| 103 | `103-ha-eks-argocd-application-healthy.png` | Argo CD application showing Synced and Healthy status. |
| 104 | `104-ha-eks-kubernetes-workloads.png` | Kubernetes application workloads and pods. |
| 105 | `105-ha-eks-frontend-ingress-alb.png` | Frontend ingress and AWS Application Load Balancer. |
| 106 | `106-ha-eks-pod-identity-iam.png` | EKS Pod Identity configuration for business microservices. |

### 2. CI/CD and GitOps Deployment

| No. | Screenshot | Description |
|---|---|---|
| 107 | `107-ha-eks-github-actions-pipeline-success.png` | Successful GitHub Actions pipeline execution. |
| 108 | `108-ha-eks-ecr-container-images-pushed.png` | Container images successfully published to Amazon ECR. |
| 109 | `109-ha-eks-gitops-repository-image-update.png` | GitOps deployment manifest updated with the new image reference. |
| 110 | `110-ha-eks-argocd-manual-sync-success.png` | Successful manual Argo CD synchronization. |

### 3. Data Change and Application Recovery

| No. | Screenshot | Description |
|---|---|---|
| 180 | `180-dynamodb-data-change-github-actions-success.png` | Successful automated data-change workflow. |
| 182 | `182-powershell-dynamodb-user-1003-verified.png` | DynamoDB record verification using AWS CLI. |
| 192 | `192-ha-eks-backend-api-pod-self-healing.png` | Backend API pod replacement after deletion. |
| 194 | `194-ha-eks-api-traffic-45-requests-after-recovery.png` | Successful API requests after recovery. |
| 198 | `198-ha-eks-backend-api-load-balancing-test-success.png` | 50 successful Backend API HTTP 200 requests. |

### 4. Autoscaling

| No. | Screenshot | Description |
|---|---|---|
| 203 | `203-ha-eks-hpa-automatic-scale-out.png` | Horizontal Pod Autoscaler scaling out under CPU load. |
| 204 | `204-ha-eks-hpa-automatic-scale-in.png` | Horizontal Pod Autoscaler scaling in after CPU load decreases. |

### 5. CloudWatch and SNS Monitoring

| No. | Screenshot | Description |
|---|---|---|
| 200 | `200-ha-eks-metrics-server-node-pod-metrics.png` | Kubernetes node and pod metrics. |
| 208 | `208-ha-eks-sns-alert-topic-created.png` | SNS alert topic configuration. |
| 209 | `209-ha-eks-sns-email-subscription-confirmed.png` | SNS email subscription confirmation. |
| 212 | `212-ha-eks-worker1-cpu-alarm-created.png` | Worker 1 CPU alarm configuration. |
| 213 | `213-ha-eks-worker2-cpu-alarm-created.png` | Worker 2 CPU alarm configuration. |
| 214 | `214-ha-eks-cloudwatch-two-worker-cpu-alarms.png` | CloudWatch CPU alarms for both worker nodes. |
| 215 | `215-ha-eks-worker1-cpu-load-generated.png` | CPU load generated for Worker 1 validation. |
| 216 | `216-ha-eks-worker1-cloudwatch-alarm-triggered.png` | Worker 1 CPU alarm triggered. |
| 217 | `217-ha-eks-worker1-sns-email-received.png` | Worker 1 SNS email notification received. |
| 218 | `218-ha-eks-worker1-cloudwatch-alarm-recovered.png` | Worker 1 alarm recovery. |
| 219 | `219-ha-eks-worker2-cpu-alarm-triggered.png` | Worker 2 CPU alarm triggered. |
| 220 | `220-ha-eks-worker2-sns-email-received.png` | Worker 2 SNS email notification received. |
| 221 | `221-ha-eks-worker2-cpu-load-generated.png` | CPU load generated for Worker 2 validation. |
| 222 | `222-ha-eks-worker2-cloudwatch-alarm-triggered.png` | Worker 2 CPU alarm triggered. |
| 223 | `223-ha-eks-worker2-cloudwatch-alarm-recovered.png` | Worker 2 alarm recovery. |

## Architecture and Deployment Flow

```text
Developer
    |
    v
Application GitHub Repository
    |
    v
GitHub Actions
    |
    v
Amazon ECR
    |
    v
GitOps Repository
    |
    v
Argo CD Manual Sync
    |
    v
Amazon EKS
    |
    v
Microservices Application
    |
    v
Amazon DynamoDB
```

## Technologies Demonstrated

- Amazon EKS
- Kubernetes
- Docker
- Amazon ECR
- GitHub Actions
- Argo CD
- Kustomize
- AWS IAM and EKS Pod Identity
- Amazon DynamoDB
- AWS Application Load Balancer
- Horizontal Pod Autoscaler
- Amazon CloudWatch
- Amazon SNS

## Related Repository

**Application Source Code:**  
https://github.com/Daniyal1Hazari/aws-ha-eks-microservices

---

**Note:** This index describes the planned screenshot evidence. Add only screenshots that have actually been captured and verified. Preserve original evidence filenames where applicable. Redact sensitive account details, email addresses, credentials, and other private information before publishing screenshots.
