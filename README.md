
# SecureVault GitOps

**Kubernetes deployment and GitOps configuration for SecureVault using Helm and Argo CD.**

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5)
![Helm](https://img.shields.io/badge/Helm-3-0F1689)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791)
![NGINX](https://img.shields.io/badge/NGINX-Ingress-009639)

---

SecureVault GitOps is the infrastructure repository responsible for managing the Kubernetes deployment configuration of the SecureVault application.

It provides a Helm-based deployment structure, Kubernetes resources, environment-specific configuration, and an Argo CD application definition to support a GitOps-oriented deployment workflow.

> **Status:** Active DevOps and Kubernetes portfolio project. The repository contains deployment configuration but does not claim an active production deployment. See [Current Scope and Limitations](#current-scope-and-limitations).

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture Overview](#architecture-overview)
- [Kubernetes Components](#kubernetes-components)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [GitOps Workflow](#gitops-workflow)
- [Configuration](#configuration)
- [Secrets Management](#secrets-management)
- [Ingress and Networking](#ingress-and-networking)
- [Prerequisites](#prerequisites)
- [Deployment](#deployment)
- [Validation](#validation)
- [Security Considerations](#security-considerations)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

SecureVault GitOps manages the Kubernetes deployment configuration of the SecureVault microservices application.

The repository separates Kubernetes deployment templates, Helm chart configuration, and environment-specific values to provide a maintainable infrastructure structure.

The deployment configuration covers:

- **Application Workloads:** Kubernetes Deployments and Services for the frontend and backend microservices.
- **Database Infrastructure:** PostgreSQL StatefulSets with persistent storage.
- **Application Configuration:** Helm values and Kubernetes ConfigMap resources.
- **Secrets Management:** References to externally provisioned Kubernetes Secrets.
- **Traffic Routing:** NGINX Ingress rules for frontend and API gateway access.
- **Autoscaling:** Horizontal Pod Autoscalers for selected backend services.
- **GitOps Delivery:** Argo CD application configuration with automated synchronization and self-healing.

---

## Architecture Overview

The repository uses Helm to define Kubernetes resources and Argo CD to manage the desired application state from Git.

```mermaid
flowchart TB
    User["Users / Clients"]

    subgraph Git["Git Repository"]
        Values["Environment Values"]
        Chart["Helm Chart"]
        ArgoConfig["Argo CD Application"]
    end

    subgraph Cluster["Kubernetes Cluster"]
        Argo["Argo CD"]
        Ingress["NGINX Ingress"]

        subgraph Application["Application Workloads"]
            FE["Frontend"]
            GW["Gateway Service"]
            AUTH["Auth Service"]
            VAULT["Vault Service"]
            DISC["Discovery Service"]
        end

        subgraph Databases["Persistent Databases"]
            AUTHDB[("PostgreSQL Auth")]
            VAULTDB[("PostgreSQL Vault")]
        end

        HPA["Horizontal Pod Autoscaler"]
    end

    User --> Ingress
    Ingress --> FE
    Ingress --> GW

    FE --> GW
    GW --> AUTH
    GW --> VAULT

    AUTH --> DISC
    VAULT --> DISC

    AUTH --> AUTHDB
    VAULT --> VAULTDB

    HPA -.-> AUTH
    HPA -.-> GW
    HPA -.-> VAULT

    Values --> Argo
    Chart --> Argo
    ArgoConfig --> Argo
    Argo --> Cluster
```

> This diagram describes the configured deployment architecture. It does not imply that the application is currently running on a publicly accessible Kubernetes cluster.

---

## Kubernetes Components

The Helm chart defines the following application workloads:

| Component | Kubernetes Resource | Port |
| :--- | :--- | :--- |
| Discovery Service | Deployment / Service | `8761` |
| Gateway Service | Deployment / Service | `8080` |
| Auth Service | Deployment / Service | `8081` |
| Vault Service | Deployment / Service | `8082` |
| Frontend | Deployment / Service | `80` |
| Auth Database | StatefulSet / Service | `5432` |
| Vault Database | StatefulSet / Service | `5432` |

### Health Probes

Backend Deployments and PostgreSQL StatefulSets include Kubernetes readiness and liveness probes.

- **Readiness probes** determine whether containers are ready to receive traffic.
- **Liveness probes** help Kubernetes detect and restart unhealthy containers.

### Persistent Storage

PostgreSQL databases run as StatefulSets and use PersistentVolumeClaims for persistent storage.

The Auth and Vault databases have separate storage configurations.

### Autoscaling

The Helm chart includes Horizontal Pod Autoscalers for:

- Auth Service
- Gateway Service
- Vault Service

Minimum replicas, maximum replicas, and CPU utilization targets are configurable through Helm values.

An operational Kubernetes cluster must provide the Metrics Server for resource-based autoscaling.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Container Orchestration | Kubernetes |
| Application Packaging | Helm |
| GitOps Continuous Delivery | Argo CD |
| Traffic Management | NGINX Ingress |
| Persistent Storage | PersistentVolumeClaims |
| Database | PostgreSQL 15 |
| Container Runtime | Docker |
| Source Control | Git / GitHub |
| Autoscaling | Kubernetes HPA |
| Monitoring Dependency | Kubernetes Metrics Server |

---

## Repository Structure

```text
securevault-gitops/
│
├── argocd-apps/
│   └── prod-application.yaml
│
├── charts/
│   └── securevault-chart/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-prod.yaml
│       └── templates/
│           ├── _helpers.tpl
│           ├── backend.yaml
│           ├── configmap.yaml
│           ├── frontend.yaml
│           ├── hpa.yaml
│           ├── ingress.yaml
│           └── postgres.yaml
│
├── environments/
│   └── prod/
│       └── values.yaml
│
└── README.md
```

---

## GitOps Workflow

Argo CD is configured to monitor the Git repository and synchronize the Kubernetes application with the desired state defined by the Helm chart.

```mermaid
flowchart LR
    Developer["Developer"]
    Git["Git Repository"]
    Argo["Argo CD"]
    Helm["Helm Chart"]
    K8s["Kubernetes Cluster"]

    Developer -->|"Commit / Push"| Git
    Git -->|"Configuration Changes"| Argo
    Argo --> Helm
    Helm -->|"Render Resources"| K8s
    K8s -.->|"Live State"| Argo
```

The intended workflow is:

1. Update Kubernetes or Helm configuration.
2. Commit and push changes to the Git repository.
3. Argo CD monitors the configured Git revision.
4. Argo CD detects configuration differences.
5. Argo CD synchronizes the desired state with the Kubernetes cluster.
6. Automated self-healing helps restore the desired state when drift is detected.

### Argo CD Configuration

The application definition is located at:

`argocd-apps/prod-application.yaml`

It configures:

- Git repository URL.
- Git revision to monitor.
- Helm chart path.
- Production values file.
- Kubernetes destination namespace.
- Automated synchronization.
- Pruning of removed resources.
- Self-healing.
- Namespace creation.

> The current Argo CD application targets the `fix/security-secrets` branch. Update `targetRevision` to `main` when switching the deployment source to the main branch.

---

## Configuration

Environment-specific configuration is maintained separately from the Kubernetes templates.

### Helm Values

| File | Purpose |
| :--- | :--- |
| `charts/securevault-chart/values.yaml` | Default chart configuration |
| `charts/securevault-chart/values-prod.yaml` | Additional production-oriented values |
| `environments/prod/values.yaml` | Production environment configuration consumed by the Argo CD application |

The production Argo CD application references:

`environments/prod/values.yaml`

### ConfigMap

The chart includes a Kubernetes ConfigMap template named `securevault-config`.

It defines non-sensitive application configuration such as:

- Active Spring profile.
- Eureka service discovery URL.
- PostgreSQL database hosts.
- PostgreSQL database names.
- PostgreSQL port.

The ConfigMap currently exists as a template but is not referenced by the application Deployments.

---

## Secrets Management

Sensitive values are not stored in the Git repository.

The Kubernetes workloads reference an externally provisioned Secret named:

`securevault-secrets`

The Secret must contain the following keys:

| Key | Purpose |
| :--- | :--- |
| `JWT_SECRET` | JWT signing secret |
| `POSTGRES_AUTH_USER` | Auth database username |
| `POSTGRES_AUTH_PASSWORD` | Auth database password |
| `POSTGRES_VAULT_USER` | Vault database username |
| `POSTGRES_VAULT_PASSWORD` | Vault database password |
| `VAULT_AES_SECRET` | Vault encryption secret |

Create and manage this Secret securely in the target Kubernetes namespace before deploying the application.

**Never commit real credentials, tokens, encryption keys, or Kubernetes Secret manifests containing actual sensitive values.**

Kubernetes Secrets require appropriate cluster access controls and secure handling. Base64 encoding alone is not encryption.

---

## Ingress and Networking

The Helm chart defines an NGINX Ingress resource with two host-based routing rules.

| Host | Destination |
| :--- | :--- |
| `app.securevault.com` | Frontend Service |
| `api.securevault.com` | Gateway Service |

These hostnames are examples used for configuration purposes. They are not evidence of an owned or publicly configured domain.

The target Kubernetes cluster must have an NGINX Ingress Controller installed and configured to process the Ingress resource.

### TLS Configuration

TLS is not currently configured in the Ingress resource.

HTTPS redirection is disabled until a real domain and TLS certificate configuration are available.

---

## Prerequisites

Before deploying SecureVault, ensure the target environment provides:

- A running Kubernetes cluster.
- `kubectl` configured to access the cluster.
- Helm 3.
- Argo CD installed if using the GitOps workflow.
- NGINX Ingress Controller if external Ingress routing is required.
- Metrics Server if HPA resource-based autoscaling is enabled.
- Accessible container images matching the configured image names and tags.
- A default StorageClass or another suitable persistent storage provisioner.
- The required Kubernetes Secret provisioned in the target namespace.

---

## Deployment

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd securevault-gitops
```

### 2. Configure the Environment

Review the production values:

```text
environments/prod/values.yaml
```

Adjust the following settings according to the target environment:

- Container image references and tags.
- Replica counts.
- CPU and memory requests and limits.
- Database storage configuration.
- Ingress hostnames.
- Autoscaling parameters.

### 3. Provision Kubernetes Secrets

Create the `securevault-secrets` Secret in the target namespace using a secure method.

Ensure all required keys are available before starting the application workloads.

### 4. Deploy with Helm

Install or upgrade the application:

```bash
helm upgrade --install securevault ./charts/securevault-chart \
  --namespace securevault-prod \
  --create-namespace \
  --values environments/prod/values.yaml
```

### 5. Verify Kubernetes Resources

Check the deployed workloads:

```bash
kubectl get deployments -n securevault-prod
```

Check the Pods:

```bash
kubectl get pods -n securevault-prod
```

Check Services:

```bash
kubectl get services -n securevault-prod
```

Check Ingress:

```bash
kubectl get ingress -n securevault-prod
```

### 6. Deploy with Argo CD

Apply the Argo CD application definition:

```bash
kubectl apply -f argocd-apps/prod-application.yaml
```

Argo CD can then monitor the configured repository revision and synchronize the desired application state.

---

## Validation

Before applying changes to a Kubernetes cluster, validate the Helm chart locally.

### Helm Lint

```bash
helm lint ./charts/securevault-chart
```

### Render Kubernetes Manifests

```bash
helm template securevault ./charts/securevault-chart \
  --namespace securevault-prod \
  --values environments/prod/values.yaml
```

### Inspect Kubernetes Resources

```bash
kubectl get all -n securevault-prod
```

These commands help identify Helm configuration and template-rendering issues before deployment.

---

## Security Considerations

Security-related configuration is treated as an important part of the deployment design.

- Sensitive credentials are referenced through Kubernetes Secrets.
- No hardcoded Secret manifest is maintained in the Helm templates.
- Database credentials are injected into the corresponding workloads.
- JWT and Vault encryption secrets are provided through Secret references.
- Environment-specific configuration is maintained separately from templates.
- PostgreSQL databases use separate StatefulSets and persistent storage.

Kubernetes Secrets require appropriate cluster access controls and secure handling. Base64 encoding alone is not encryption.

---

## Current Scope and Limitations

The repository provides Kubernetes and GitOps deployment configuration. Some infrastructure requirements must still be supplied by the target environment.

- Public DNS and a real production domain are not configured.
- Ingress TLS certificates and HTTPS termination are not configured.
- NGINX Ingress Controller must be installed separately.
- The `securevault-config` ConfigMap template is currently not consumed by Deployments.
- Kubernetes Secrets must be provisioned externally.
- Container image availability and registry publishing must be verified for the target environment.
- Database backup and recovery procedures must be configured separately.
- Metrics Server is required for HPA resource-based autoscaling.
- Actual production deployment and operational availability are not claimed by this repository.

---

## Contributing

Contributions and improvements are welcome.

1. Create a feature branch.
2. Make the required infrastructure changes.
3. Validate Helm templates using `helm lint` and `helm template`.
4. Commit and push your changes.
5. Open a Pull Request for review.

Keep secrets and sensitive environment-specific values out of Git.

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until an explicit license is added.
