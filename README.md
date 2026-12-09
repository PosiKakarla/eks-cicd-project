EKS CI/CD Pipeline on AWS

A small Flask app that gets built, pushed to Amazon ECR and rolled out to an Amazon EKS cluster every time I push to main. The cluster, network, registry and CI permissions are all created with Terraform, 
and Prometheus and Grafana run in the cluster for monitoring.

I built this to get hands-on with the full path from git push to a running pod on Kubernetes, and to understand each piece well enough to explain the trade-offs, not just copy a tutorial.
I've been honest about what's missing in Known limitations and what I'm doing about it in the Roadmap.

What it does
1.I push code to main.
2.GitHub Actions logs in to AWS using OIDC, so there are no AWS access keys stored in GitHub.
3.The workflow builds the Docker image and pushes it to ECR, tagged with the commit SHA.
4.It then tells the EKS cluster to roll the Deployment over to the new image and waits for the rollout to finish.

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
