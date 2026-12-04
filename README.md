# home-cloud — Project Forge

An internal cloud platform built layer by layer on consumer hardware, using the patterns I would want in production: infrastructure as code, GitOps, single sign-on, replicated storage, observability and local AI inference.

Each layer is a tagged milestone with a matching write-up in the **Project Forge** blog series on LinkedIn.

## What this demonstrates

| Area | What is in the repo |
|------|---------------------|
| Infrastructure as code | Proxmox VMs declared in Terraform (`bpg/proxmox`), hosts configured with Ansible |
| Kubernetes | Multi-node k3s with dedicated roles for control plane, storage, DNS and GPU work |
| GitOps | Argo CD with an ApplicationSet: adding an app is a new directory and a commit |
| Identity and secrets | GitHub SSO through Dex and oauth2-proxy, secrets synced from Bitwarden, gitleaks in pre-commit |
| Storage and networking | Longhorn replicated volumes, Tailscale for remote access without port forwarding, encrypted DNS |
| Observability | Prometheus, Grafana, Loki and self-hosted ntfy notifications |
| Local AI | GPU passthrough and llama.cpp inference inside the cluster |
| AI-assisted operations | Read-only MCP bridges to the cluster, alert triage with deterministic playbooks, and a separate, narrowly scoped escalation path to Claude |

## Architecture

```mermaid
flowchart TB
    git[Git repository] --> argo[Argo CD]
    tf[Terraform] --> pve[Proxmox VE cluster]
    ans[Ansible] --> pve
    pve --> k3s[k3s cluster]
    ans --> k3s
    argo --> k3s
    k3s --> plat[Platform: SSO, secrets, storage, monitoring]
    k3s --> ai[AI: GPU inference, MCP bridges, alert triage]
```

## Build log

| Part | Layer | Tag |
|------|-------|-----|
| 1 | Proxmox and Ansible base configuration | [`v0.1.0`](../../tree/v0.1.0-proxmox-setup) |
| 2 | Declarative VMs with Terraform | [`v0.2.0`](../../tree/v0.2.0-terraform-vms) |
| 3 | k3s cluster bootstrap | [`v0.3.0`](../../tree/v0.3.0-k3s-bootstrap) |
| 4 | GitOps with Argo CD | [`v0.4.0`](../../tree/v0.4.0-argocd) |
| 5 | Self-service Terraform with Atlantis (since retired) | [`v0.5.0`](../../tree/v0.5.0-atlantis) |
| 6 | Argo Workflows as an Ansible runner | [`v0.6.0`](../../tree/v0.6.0-ansible-runner) |
| 7 | OIDC with GitHub and Dex | [`v0.7.0`](../../tree/v0.7.0-oidc) |
| 7.5 | Encrypted DNS on a dedicated node | [`v0.7.5`](../../tree/v0.7.5-encrypted-dns) |
| 8 | Second node and real storage | [`v0.8.0`](../../tree/v0.8.0-second-node) |
| 9 | Grafana, Prometheus and Loki | [`v0.9.0`](../../tree/v0.9.0-grafana-observability) |
| 10 | Self-hosted push notifications | [`v0.10.0`](../../tree/v0.10.0-ntfy-notifications) |
| 10.5 | Remote kubectl over the tailnet | [`v0.10.5`](../../tree/v0.10.5-remote-kubectl-tailscale) |
| 11 | GPU passthrough and llama.cpp | [`v0.11.0`](../../tree/v0.11.0-gpu-llamacpp) |
| 12 | MCP: a read-only bridge between Claude and the cluster | [`v0.12.0`](../../tree/v0.12.0-mcp-bridge) |
| 13 | A cluster assistant backed by deterministic playbooks | [`v0.13.0`](../../tree/v0.13.0-cluster-assistant) |
| 14 | Escalating to Claude: two paths, two risk profiles | [`v0.14.0`](../../tree/v0.14.0-escalating-to-claude) |
| 15 | Self-hardening: from static checks to running the code | [`v0.15.0`](../../tree/v0.15.0-self-hardening) |

## Design principles

- **Everything as code.** Manual work is fine for exploring, then it gets codified.
- **Git is the source of truth.** Argo CD reconciles the cluster to what is committed.
- **Least privilege for automation.** AI agents get read-only access by default.
- **Explainable decisions.** Trade-offs are written down, including the ones I reversed.

## The platform today

The live platform is ahead of this mirror, which is published as the series advances.

- Two Proxmox nodes: a Ryzen 3 3100 host with about 55 GB RAM and an Intel Arc Pro B70 (32 GB), and a Xeon E3-1240 v3 host with 32 GB
- Custom Terraform providers written in Go for a home router and IP cameras
- Terraform management of the router, cameras and Tailscale
- A larger set of in-house MCP servers and self-hosted model serving on the Arc GPU

## Repository layout

```
ansible/     roles and playbooks for Proxmox, k3s, storage and GPU passthrough
terraform/   Proxmox VM provisioning
argocd/      ApplicationSet and one chart per application
bridge/      source for in-house services
scripts/     bootstrap helpers
```

## Using this repo

This is a sanitised mirror of a running system, meant as a reference. Addresses and secrets are placeholders, so expect to adapt it before applying anything. Start from `terraform/proxmox/terraform.tfvars.example` and `ansible/inventory/hosts.yml.example`.
