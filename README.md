# EKS CI/CD Pipeline on AWS

[![Build and Deploy to EKS](https://github.com/PosiKakarla/eks-cicd-project/actions/workflows/deploy.yml/badge.svg)](https://github.com/PosiKakarla/eks-cicd-project/actions/workflows/deploy.yml)

A small Flask app that gets built, pushed to Amazon ECR and rolled out to an Amazon EKS cluster every time I push to `main`. The cluster, network, registry and CI permissions are all created with Terraform, and Prometheus and Grafana run in the cluster for monitoring.

I built this to get hands-on with the full path from `git push` to a running pod on Kubernetes, and to understand each piece well enough to explain the trade-offs, not just copy a tutorial. I've been honest about what's missing in [Known limitations](#known-limitations) and what I'm doing about it in the [Roadmap](#roadmap).

---

## What it does

1. I push code to `main`.
2. GitHub Actions logs in to AWS using **OIDC**, so there are no AWS access keys stored in GitHub.
3. The workflow builds the Docker image and pushes it to ECR, tagged with the commit SHA.
4. It then tells the EKS cluster to roll the Deployment over to the new image and waits for the rollout to finish.

---

## Architecture

```mermaid
flowchart LR
    Dev["Developer pushes to main"] --> GH["GitHub Actions"]

    subgraph AWS["AWS (ap-south-1)"]
        IAM["IAM role<br/>trusted via GitHub OIDC"]
        ECR["ECR repository<br/>immutable tags, scan on push"]
        subgraph VPC["VPC: 2 AZs, 1 NAT gateway"]
            subgraph PRIV["Private subnets"]
                NODES["EKS managed node group"]
                APP["Flask app<br/>2 pods"]
                MON["Prometheus and Grafana"]
            end
        end
    end

    GH -->|"1. OIDC token"| IAM
    IAM -.->|"2. temporary credentials"| GH
    GH -->|"3. push image :commit-sha"| ECR
    GH -->|"4. kubectl set image via EKS API"| APP
    ECR -->|"nodes pull the image"| NODES
    NODES --- APP
    NODES --- MON
```

### Pipeline flow

```mermaid
flowchart TD
    A["Push to main"] --> B["Checkout code"]
    B --> C["Assume IAM role via OIDC"]
    C --> D["Log in to ECR"]
    D --> E["docker build, tag with commit SHA"]
    E --> F["docker push to ECR"]
    F --> G["aws eks update-kubeconfig"]
    G --> H["kubectl set image on the Deployment"]
    H --> I["kubectl rollout status"]
    I -->|"rollout completes"| J["Done: new version live"]
    I -->|"rollout stalls or fails"| K["Job fails, old pods keep serving"]
```

---

## Tech stack

| Area | Tools |
|---|---|
| App | Python 3.12, Flask |
| Container | Docker (slim base image, non-root user) |
| CI/CD | GitHub Actions, GitHub OIDC to AWS |
| Registry | Amazon ECR |
| Orchestration | Amazon EKS (managed node group) |
| Infrastructure as code | Terraform, with the `terraform-aws-modules/vpc` module |
| Terraform state | S3 bucket with DynamoDB locking, encrypted |
| Monitoring | kube-prometheus-stack (Prometheus, Alertmanager, Grafana) via Helm |
| Region | ap-south-1 (Mumbai) |

---

## Repository layout

```
.
├── .github/workflows/deploy.yml   # Build, push and deploy pipeline
├── app/
│   ├── app.py                     # Flask app with health and failure-demo endpoints
│   ├── Dockerfile
│   └── requirements.txt
├── k8s/
│   ├── deployment.yaml            # 2 replicas, probes, resource requests and limits
│   └── service.yaml               # ClusterIP service, port 80 to 5000
├── terraform/
│   ├── backend.tf                 # S3 remote state with DynamoDB locking
│   ├── providers.tf
│   ├── variables.tf
│   ├── vpc.tf                     # VPC, public and private subnets, single NAT
│   ├── eks.tf                     # EKS cluster and its IAM role
│   ├── node-group.tf              # Managed node group and its IAM role
│   ├── ecr.tf                     # ECR repository
│   └── oidc.tf                    # GitHub OIDC provider, CI role, EKS access entry
└── monitoring-values.yaml         # Helm values for kube-prometheus-stack
```

---

## The app

A deliberately tiny Flask service. The interesting part is the endpoints, which let me practice how Kubernetes reacts when things go wrong.

| Route | Method | What it does |
|---|---|---|
| `/` | GET | Returns a greeting and the process uptime |
| `/healthz` | GET | Liveness probe endpoint. Returns 500 when the app is flagged unhealthy |
| `/readyz` | GET | Readiness probe endpoint. Returns 503 when the app is flagged unhealthy |
| `/toggle-unhealthy` | POST | Flips the health flag so both probes start failing, without killing the process |
| `/crash` | GET | Exits the process with a non-zero code to simulate a container crash |

---

## Infrastructure details

- **Network:** one VPC (`10.0.0.0/16`) across two availability zones, with public and private subnets. Worker nodes live in the private subnets. I used a single NAT gateway on purpose to keep costs down, which means egress is not highly available.
- **Cluster:** EKS with both private and public API endpoint access. Authentication mode is `API_AND_CONFIG_MAP`, and CI access is granted through an EKS access entry instead of editing the `aws-auth` ConfigMap.
- **Nodes:** a managed node group of `c7i-flex.large` on-demand instances, 2 desired (min 1, max 3), in the private subnets.
- **Registry:** ECR with immutable tags and scan on push, so a tag can never be silently overwritten.
- **State:** remote state in S3 with DynamoDB locking and encryption.

---

## Security decisions

- **No long-lived AWS keys in GitHub.** The workflow gets short-lived credentials by exchanging a GitHub OIDC token for an IAM role.
- **The role is locked to this repo and the `main` branch** through the trust policy's subject condition, so other repos and branches can't assume it.
- **Immutable image tags and scan on push** in ECR.
- **The container runs as a non-root user.**
- **Terraform state is encrypted and kept out of Git.**

---

## Getting started

### Prerequisites

- An AWS account with permissions to create EKS, VPC, IAM and ECR resources
- AWS CLI, Terraform, `kubectl`, Helm and Docker installed
- An S3 bucket and DynamoDB table for Terraform state, created beforehand (the names are in `terraform/backend.tf`)

### If you fork this

Replace these hard-coded values with your own:

- the AWS account ID in `.github/workflows/deploy.yml` and `k8s/deployment.yaml`
- the state bucket and lock table names in `terraform/backend.tf`
- the repository subject condition in `terraform/oidc.tf`

### 1. Provision the infrastructure

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

### 2. Connect `kubectl` to the cluster

```bash
aws eks update-kubeconfig --region ap-south-1 --name eks-cicd
kubectl get nodes
```

### 3. Deploy the app for the first time

The manifest points at a `v1` bootstrap tag, so that image has to exist in ECR before the first apply. After that, the pipeline takes over and deploys commit-SHA tags.

```bash
aws ecr get-login-password --region ap-south-1 \
  | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com

docker build -t <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/eks-cicd-python-app:v1 ./app
docker push <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/eks-cicd-python-app:v1

kubectl apply -f k8s/
kubectl get pods
```

### 4. Install monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace -f monitoring-values.yaml
```

The Grafana admin password in `monitoring-values.yaml` is a demo value. Change it before using this for anything real.

### 5. Look around

The service is `ClusterIP` only, so use port-forwarding:

```bash
# the app
kubectl port-forward svc/eks-cicd-python-app 8080:80

# Grafana and Prometheus
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

### 6. Trigger the pipeline

Push any change to `main` and watch the **Actions** tab. When it finishes, `kubectl describe deployment eks-cicd-python-app` will show the new commit-SHA image.

---

## Failure demos

These are my favorite part, because they show what Kubernetes actually does for you. Run `kubectl get pods -w` in one terminal and hit the endpoints from another.

```mermaid
flowchart TD
    A["POST /toggle-unhealthy"] --> B["/healthz and /readyz start failing"]
    B --> C["Readiness probe fails"]
    C --> D["Pod removed from Service endpoints<br/>no restart, just no traffic"]
    B --> E["Liveness probe fails 3 times, about 15 seconds"]
    E --> F["kubelet restarts the container"]
    G["GET /crash"] --> H["Process exits"]
    H --> F
    F --> I["Fresh container: healthy and ready again"]
```

```bash
kubectl port-forward svc/eks-cicd-python-app 8080:80

# failed probes, process still alive
curl -X POST http://localhost:8080/toggle-unhealthy

# container death
curl http://localhost:8080/crash
```

Things to watch for: the `READY` column dropping to `0/1` (readiness) and the `RESTARTS` count going up (liveness and crash). The other replica keeps serving the whole time.

---

## Cost and teardown

The parts that cost money while the cluster is up are the EKS control plane, the two worker nodes and the NAT gateway. I create the cluster for a work session and destroy it afterwards.

```bash
cd terraform
terraform destroy
```

If the destroy fails on the ECR repository because it still contains images, delete the images first or add `force_delete = true` to the repository resource.

---

## Known limitations

I'd rather list these than pretend they don't exist.

- **Deploys are imperative.** The pipeline runs `kubectl set image`, but `k8s/deployment.yaml` in Git still says `:v1`. Git no longer describes what's actually running, so Git and the cluster can drift.
- **No checks before deploy.** There are no tests, image scan gate or PR checks, and every push to `main` deploys. Terraform is applied by hand with no CI.
- **Broader permissions than needed.** The CI role has full ECR access and cluster-wide edit access on EKS.
- **Kubernetes version is old.** The cluster is pinned to 1.30, which is in extended support. It should move to a version in standard support.
- **Prometheus only sees cluster metrics.** The app has no `/metrics` endpoint and there's no ServiceMonitor, so there are no app-level dashboards or alerts yet.
- **No external access.** The service is `ClusterIP`, with no ingress or load balancer.
- **Dev-grade runtime.** The container runs the Flask development server rather than gunicorn.
- **Demo-grade monitoring.** No persistent storage, short retention (6 hours) and a placeholder Grafana password.
- **Not highly available at the network edge.** One NAT gateway, and the cluster API endpoint is public without CIDR restrictions.
- **No autoscaling or disruption protection.** There's no HPA, PodDisruptionBudget or NetworkPolicy.

---

## Roadmap

1. **GitOps with Argo CD.** Git becomes the source of truth. CI commits the new image tag to a config repo, Argo CD syncs it, and CI no longer needs access to the cluster.
2. **Multiple environments.** dev, staging and prod as separate namespaces, with promotion through pull requests.
3. **Progressive delivery.** Argo Rollouts canary releases that check Prometheus metrics and roll back automatically on a bad version.
4. **App metrics.** A `/metrics` endpoint, a ServiceMonitor and a Grafana dashboard.
5. **CI hardening.** Tests, Trivy scanning, and Terraform `fmt`, `validate`, `tflint` and `checkov` on every pull request, plus tighter IAM permissions.
6. **Upgrade EKS** to a version in standard support.
7. **Self-healing setup.** SLOs, alerting and automated remediation on top of the same cluster.

---

## Things that tripped me up

<!-- TODO: replace these with the real problems you hit and how you fixed them. Two or three honest entries beat a long list. -->

- _Problem:_ …  
  _Fix:_ …
- _Problem:_ …  
  _Fix:_ …
