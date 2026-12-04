# InfraFlow Architecture

## System Architecture

```mermaid
flowchart LR
    subgraph USERS["Users (roles)"]
        OPS["Ops Engineer"]
        DEV["Developer"]
        MGR["Manager"]
    end

    GHAUTH["GitHub OAuth (SSO)"]
    REPO["GitHub Repository"]
    ACTIONS["GitHub Actions CI"]
    GHCR["GHCR Container Registry"]
    TF["Terraform"]

    subgraph AWS["AWS (provisioned by Terraform)"]
        ALB["Application Load Balancer + HTTPS"]
        subgraph K8S["Kubernetes cluster (EKS / k3s)"]
            API["InfraFlow API (RBAC + audit logs)"]
            ARGO["ArgoCD (GitOps sync)"]
        end
        RDS[("RDS database")]
        S3[("S3 storage")]
        SECRETS["Vault / Secrets Manager"]
    end

    GRAFANA["Grafana Cloud dashboards"]
    PAGER["PagerDuty alerts"]
    SLACK["Slack notifications"]

    USERS -->|"HTTPS"| ALB
    USERS -.->|"login"| GHAUTH
    GHAUTH -.->|"token and role"| API
    ALB --> API
    API --> RDS
    API --> S3
    API -->|"reads secrets"| SECRETS

    DEV -->|"git push"| REPO
    REPO --> ACTIONS
    ACTIONS -->|"push image"| GHCR
    ACTIONS -->|"pipeline status"| SLACK
    ARGO -->|"watches manifests"| REPO
    ARGO -->|"deploys"| API
    GHCR -->|"image pulled"| API

    OPS -->|"terraform apply"| TF
    TF -->|"provisions"| AWS

    API -->|"metrics"| GRAFANA
    GRAFANA -->|"alerts"| PAGER
    MGR -->|"views cost, uptime, incidents"| GRAFANA
```

**How to read this diagram**
- **Users:** Ops, Developers and Managers log in through GitHub OAuth and reach the API via the load balancer.
- **Delivery:** Developers push to GitHub; Actions builds and pushes images to GHCR; ArgoCD deploys them to Kubernetes.
- **Infrastructure:** Terraform provisions AWS (VPC, EKS, RDS, S3, ALB).
- **Observability:** The API sends metrics to Grafana Cloud, which alerts through PagerDuty. Pipeline results go to Slack.
- **Security:** RBAC on the API, secrets in Vault or Secrets Manager, and audit logs.