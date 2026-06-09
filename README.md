# Infrastructure Automation with Terraform & Azure DevOps

[![Case Study](https://img.shields.io/badge/Live%20Case%20Study-sergeksfumey.com-0A66C2?style=flat&logo=google-chrome&logoColor=white)](https://sergeksfumey.com/projects/infrastructure-automation)
[![Architecture](https://img.shields.io/badge/Architecture-GitOps%20IaC%20CI%2FCD-7B2D8B?style=flat)]()
[![Platform](https://img.shields.io/badge/Platform-Terraform%20%2B%20Azure%20DevOps-blue?style=flat)]()
[![Security](https://img.shields.io/badge/Scanning-tfsec%20%2B%20Checkov-green?style=flat)]()

> **Design Study** -- Independent architecture exercise for enterprise Azure environments. Not associated with a production deployment.

GitOps-driven IaC CI/CD platform using Terraform and Azure DevOps YAML pipelines -- multi-environment deployment governance, approval-gated production deployments, Workload Identity Federation, Key Vault secret management, Azure Policy compliance, and tfsec/Checkov security scanning.

Related: [Multi-Tier Cloud Infrastructure Architecture](https://sergeksfumey.com/projects/multi-tier-cloud-infrastructure) covers the infrastructure provisioned through this platform.

---

## Architecture Diagram

```mermaid
flowchart TD
    subgraph Source["Source Control (Azure Repos / GitHub)"]
        FeatureBranch["feature/* branch\nPR validation only"]
        DevelopBranch["develop branch\nDev auto-deploy"]
        StagingBranch["staging branch\nStaging deploy + review"]
        MainBranch["main branch\nProd deploy + approval"]
    end

    subgraph Pipeline["Azure DevOps YAML Pipeline"]
        Validate["Stage: Validate\ntfsec + Checkov\nterraform validate"]
        Plan["Stage: Plan\nterraform plan\nPublish plan artifact"]
        Approve["Stage: Approve\nManual gate\n(prod only)"]
        Apply["Stage: Apply\nDownload artifact\nterraform apply"]
    end

    subgraph StateBackend["State Management"]
        DevState["dev-tfstate\nAzure Blob Storage"]
        StagingState["staging-tfstate\nAzure Blob Storage"]
        ProdState["prod-tfstate\nAzure Blob Storage\nRBAC restricted"]
    end

    subgraph Governance["Security and Governance"]
        KV["Azure Key Vault\nPipeline secrets\nNo credentials in code"]
        WIF["Workload Identity Federation\nOIDC -- no SP secrets"]
        Policy["Azure Policy\nDeny non-compliant\nDeployIfNotExists"]
    end

    subgraph Monitoring["Observability"]
        LA["Log Analytics\nInfrastructure + pipeline events"]
        Grafana["Grafana\nHealth + deployment dashboards"]
    end

    FeatureBranch -->|PR trigger| Validate
    DevelopBranch -->|Auto| Validate
    StagingBranch -->|Auto| Validate
    MainBranch -->|Auto| Validate
    Validate --> Plan
    Plan --> Approve
    Approve -->|Prod approval gate| Apply
    Apply --> DevState
    Apply --> StagingState
    Apply --> ProdState
    KV --> Pipeline
    WIF --> Pipeline
    Policy --> Apply
    Apply --> LA
    LA --> Grafana
```

---

## Branch Strategy and Deployment Tiers

| Branch | Deployment Target | Approval | Service Connection | State Backend |
|---|---|---|---|---|
| feature/* | None (PR validation) | N/A | N/A | N/A |
| develop | Development | None (automatic) | dev-service-connection | dev-tfstate |
| staging | Staging | Optional reviewer | staging-service-connection | staging-tfstate |
| main | Production | Mandatory | prod-service-connection | prod-tfstate |

---

## Pipeline Stage Design

| Stage | Actions | Failure Behaviour |
|---|---|---|
| Validate | terraform validate, tfsec, Checkov | Block -- no plan on security findings |
| Plan | terraform init, terraform plan, publish artifact | Block -- no approval/apply |
| Approve | Manual gate (prod only) | Timeout after 24h -- pipeline expires |
| Apply | Download plan artifact, terraform apply | Alert -- rollback runbook invoked |

Plan artifact passing: plan output published in Plan stage, downloaded in Apply stage. This guarantees the applied plan is identical to the reviewed plan -- eliminates plan-to-apply drift as an approval bypass vulnerability.

---

## Environment Separation

Separate environment directories over Terraform Workspaces:

| Approach | Advantages | Disadvantages |
|---|---|---|
| Terraform Workspaces | Single codebase, simpler structure | Shared backend config, limited isolation, confusion risk |
| Separate directories (this architecture) | Full isolation, independent backends, clear governance | More structure, some duplication |

Each environment has: independent state file, independent backend access controls, independent variable values, independent service connection.

---

## Executive Summary

Architected a fully automated IaC and CI/CD deployment platform using Terraform, Azure DevOps YAML pipelines, and GitOps principles -- standardising infrastructure provisioning across dev/staging/prod while eliminating configuration drift, strengthening deployment governance, and establishing an audit-ready cloud operations model.

---

## Architecture Principles

- Infrastructure as Code as the operational standard -- no manual portal-based resource creation in governed environments
- GitOps-driven governance -- Git PR review and merge as the change approval mechanism
- Immutable and repeatable deployments -- same code + same variables = identical infrastructure
- Modular infrastructure components -- each domain as an independent, testable, versionable module
- Strict environment separation -- isolated state, service connections, and variable groups
- Automated validation before deployment -- syntax, security, compliance before any apply
- Secure-by-default pipeline -- no secrets in code, no hardcoded credentials, no overprivileged connections
- Policy-driven compliance -- Azure Policy enforcement independent of Terraform code quality
- Centralised observability -- infrastructure health and deployment events in unified platform

---

## Security Architecture

Workload Identity Federation (OIDC):
- Azure DevOps service connections authenticate via OIDC -- no long-lived SP secrets
- Each pipeline run obtains a short-lived federated token
- Eliminates credential rotation overhead and secret leak risk

Service connection scoping:
- dev-service-connection: Contributor on dev resource group only
- staging-service-connection: Contributor on staging resource group only
- prod-service-connection: Contributor on prod resource group only (pipeline only -- no human access)

RBAC model:
- Infrastructure engineers: Contributor (dev), Reader (staging, prod)
- Senior engineers: Contributor (staging), Reader (prod)
- Release approvers: no direct Azure access -- pipeline approval only
- Production: pipeline service connection only -- no direct human write access

Azure Policy enforcement:

| Policy | Type | Effect | Purpose |
|---|---|---|---|
| Require TLS 1.2 minimum | Built-in | Deny | Prevent insecure TLS |
| Restrict allowed locations | Custom | Deny | Data residency enforcement |
| Require diagnostic settings | Custom | DeployIfNotExists | All resources forward logs |
| Restrict allowed VM SKUs | Custom | Deny | Prevent non-standard compute |
| Require tags on resources | Built-in | Deny | Cost governance tagging |

---

## Design Decisions

### ADR-001 -- Terraform over ARM/Bicep
**Decision:** Terraform as IaC framework
**Rationale:** Multi-cloud extensibility, ecosystem maturity (module registry, testing frameworks), team familiarity. Bicep is a legitimate Azure-only alternative -- different trade-off profile, not inferior.
**Trade-off:** Provider version lag vs Azure API releases. Mitigated through provider version pinning.

### ADR-002 -- Separate Environment Directories over Workspaces
**Decision:** Independent directory per environment (dev/staging/prod)
**Rationale:** Workspaces share backend config -- limiting per-environment access controls. Directories provide full isolation with independent state files and backend RBAC.
**Trade-off:** Some code duplication. Justified by governance and isolation benefits.

### ADR-003 -- Plan Artifact Passing Between Stages
**Decision:** Publish plan artifact in Plan stage, download in Apply stage
**Rationale:** Regenerating plan in Apply stage risks applying different changes than reviewed. Published artifact guarantees apply = reviewed plan.
**Trade-off:** Artifact storage and download overhead. Acceptable given governance benefit.

### ADR-004 -- Workload Identity Federation over SP Secrets
**Decision:** OIDC-based pipeline authentication
**Rationale:** SP client secrets require rotation and create leak risk. WIF provides short-lived tokens -- no stored secret, no rotation management.
**Trade-off:** OIDC configuration complexity vs traditional SP setup. One-time setup cost justified by ongoing security improvement.

### ADR-005 -- tfsec and Checkov in Validation Stage
**Decision:** Security scanning before plan execution
**Rationale:** Azure Policy catches issues at deployment -- but failed deployments waste execution time and create incomplete resource states. Shifting left catches issues faster.
**Trade-off:** False positive management required. `.tfsec/config.yml` and checkov baseline files must be maintained.

### ADR-006 -- Approval Gates in Azure DevOps Environments
**Decision:** Azure DevOps Environment approval gates for staging and prod
**Rationale:** Structured approval workflow with reviewer assignment, timeout, and audit trail. Approval decisions recorded in pipeline history.
**Trade-off:** Deployment latency waiting for approval. Acceptable for prod; optional for staging.

---

## Technologies

| Category | Technologies |
|---|---|
| Infrastructure as Code | Terraform HCL |
| CI/CD and Source Control | Azure DevOps YAML Pipelines · Azure Repos |
| Security Scanning | tfsec · Checkov |
| Cloud Platform | Microsoft Azure |
| State Management | Azure Blob Storage (remote backend + locking) |
| Security and Governance | Azure Key Vault · Azure RBAC · Azure Policy · WIF (OIDC) |
| Monitoring | Azure Monitor · Log Analytics · Grafana |

---

## Repository Structure
```
terraform-azure-devops/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── backend.tf
│   │   └── terraform.tfvars.example
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── backend.tf
│   │   └── terraform.tfvars.example
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       ├── backend.tf
│       └── terraform.tfvars.example
├── modules/
│   ├── network/
│   ├── compute/
│   ├── database/
│   ├── security/
│   ├── monitoring/
│   └── aks/
├── pipelines/
│   ├── azure-pipelines.yml
│   ├── pipeline-dev.yml
│   ├── pipeline-staging.yml
│   └── pipeline-prod.yml
├── policies/
│   ├── require-tls12.json
│   ├── restrict-locations.json
│   └── require-tags.json
├── scripts/
│   ├── bootstrap-state-backend.sh
│   └── unlock-terraform-state.sh
└── docs/
    ├── architecture.md
    ├── pipeline-guide.md
    └── false-positive-management.md
```
---

## Future Evolution

- OPA/Conftest for Terraform plan validation against custom governance rules before apply
- Automated drift detection through scheduled terraform plan runs
- Infracost integration for cost estimation in PR comments before approval
- Multi-cloud extension to AWS and GCP through Terraform provider expansion
- GitOps integration with AKS through Flux/ArgoCD

---

*Part of the [sergeksfumey](https://github.com/sergeksfumey) infrastructure architecture portfolio · [sergeksfumey.com](https://sergeksfumey.com)*
