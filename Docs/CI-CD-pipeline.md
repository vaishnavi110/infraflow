# CI/CD Pipeline Flow

```mermaid
flowchart LR
    A["Developer pushes code"] --> B["GitHub Actions triggered"]
    B --> C["Lint"]
    C -->|"pass"| D["Unit tests"]
    D -->|"pass"| E["Docker build"]
    E --> F["Push image to GHCR"]
    F --> G["Update image tag in Git (Helm values)"]
    G --> H["ArgoCD detects change"]
    H --> I{"Target environment"}
    I -->|"dev branch"| J["Sync to namespace infraflow-dev"]
    I -->|"main branch"| K["Sync to namespace infraflow-prod (rolling update, zero downtime)"]
    J --> L["Slack: deploy succeeded"]
    K --> L

    C -->|"fail"| X["Slack: pipeline failed"]
    D -->|"fail"| X
    E -->|"fail"| X
```

**How to read this diagram**
- Every push to GitHub triggers the same pipeline: lint, then tests, then docker build.
- If any step fails, the team is alerted in Slack and nothing is deployed.
- If all steps pass, the image is pushed to GHCR and its tag is updated in Git.
- ArgoCD detects the Git change and syncs it to the right namespace: `dev` branch to `infraflow-dev`, `main` branch to `infraflow-prod`.
- Production uses a rolling update, so users see no downtime.
- Slack is notified of the final result.