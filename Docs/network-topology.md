# Network Topology

```mermaid
flowchart TB
    INTERNET["Internet / Users"]

    subgraph VPC["AWS VPC 10.0.0.0/16"]
        IGW["Internet Gateway"]

        subgraph PUBLIC["Public subnets (2 availability zones)"]
            ALB["Application Load Balancer (HTTPS 443)"]
            NAT["NAT Gateway"]
        end

        subgraph PRIVATE["Private subnets: application"]
            subgraph EKS["EKS / k3s worker nodes"]
                DEVPODS["Namespace infraflow-dev"]
                PRODPODS["Namespace infraflow-prod"]
            end
        end

        subgraph DATA["Private subnets: data (no internet access)"]
            RDS[("RDS database")]
        end
    end

    S3[("S3 bucket")]

    INTERNET -->|"HTTPS 443"| IGW
    IGW --> ALB
    ALB -->|"HTTP 8080"| PRODPODS
    ALB -->|"HTTP 8080"| DEVPODS
    PRODPODS -->|"PostgreSQL 5432"| RDS
    DEVPODS -->|"PostgreSQL 5432"| RDS
    PRODPODS -->|"S3 VPC endpoint"| S3
    EKS -->|"outbound only"| NAT
    NAT --> IGW
```

**How to read this diagram**
- Only the load balancer in the public subnets is reachable from the internet, over HTTPS.
- The application pods run in private subnets and have no public IP address.
- Pods reach the internet (for example to pull images) only through the NAT Gateway, and only outbound.
- The database sits in the most protected subnets and accepts connections only from the application on port 5432.
- Dev and prod run in separate Kubernetes namespaces, each with its own resource quota.
- S3 is reached privately through a VPC endpoint, so that traffic does not cross the public internet.