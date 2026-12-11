<div align="center">

# CTLABS-HELM ⎈

### Declarative Kubernetes & GitOps Helm Charts for CTLABS Infrastructure, PKI & Secret Sync

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Helm: v3](https://img.shields.io/badge/Helm-v3-0F1689.svg)](https://helm.sh)
[![Charts: 1](https://img.shields.io/badge/Charts-1-orange.svg)](cert-vault-sync/)
[![GitOps: ArgoCD](https://img.shields.io/badge/GitOps-ArgoCD-EF7B4D.svg)](https://argo-cd.readthedocs.io)

**ctlabs-helm** provides reusable, GitOps-friendly Helm charts for [**CTLABS**](https://github.com/oxdeca/ctlabs) Kubernetes clusters. Charts are designed to work both for **standard single-release `helm install`** workflows and **split-ownership ArgoCD multi-application** deployments.

</div>

---

## 📑 Table of Contents

- [Chart Catalog](#-chart-catalog)
- [Quick Start](#-quick-start)
- [Repository Layout](#-repository-layout)
- [Conventions](#-conventions)
- [License](#-license)

---

## 📦 Chart Catalog

| Chart | Version | Purpose |
|---|---|---|
| [`cert-vault-sync`](cert-vault-sync/) | `0.3.0` | Provisions `cert-manager` issuers (private PKI & ACME), `Certificate`s, Vault JWT `ClusterSecretStore`s, and `PushSecret` sync edges to Vault KV |

---

## 🚀 Quick Start

```bash
# Single-release Helm install (all-in-one values)
helm upgrade --install cert-vault-sync ./cert-vault-sync \
  -n security-tools --create-namespace \
  -f cert-vault-sync/examples/all-in-one.yaml

# Render manifests locally for inspection
helm template cert-vault-sync ./cert-vault-sync \
  -n security-tools \
  -f cert-vault-sync/examples/all-in-one.yaml
```

For multi-environment ArgoCD split-ownership usage and full values documentation, see [`cert-vault-sync/README.md`](cert-vault-sync/README.md).

---

## 📁 Repository Layout

```text
ctlabs-helm/
├── README.md
├── LICENSE
└── cert-vault-sync/
    ├── Chart.yaml
    ├── README.md
    ├── values.yaml
    ├── examples/
    │   ├── all-in-one.yaml
    │   ├── issuers.yaml
    │   ├── certs-dev.yaml
    │   ├── certs-uat.yaml
    │   └── certs-prod.yaml
    └── templates/
        ├── _helpers.tpl
        ├── certificates/
        ├── issuers/
        ├── secretstores/
        └── sync/
```

---

## 🧭 Conventions

- **Inert base `values.yaml`:** Shared connection settings and class defaults live in `values.yaml`; instance lists (`issuers`, `certificates`, and `secretStores` instances) stay empty by default so overlays can be composed cleanly without unintended resources.
- **Explicit reference validation:** Templates fail fast at render time on missing or undeclared `store:` or `issuer:` references.
- **Out-of-band secrets & CAs:** Sensitive credentials (Cloudflare API tokens, Vault CA certificates) are referenced by Kubernetes `Secret` / `ConfigMap` name rather than embedded in chart values.

---

## 📄 License

This repository is licensed under the MIT License — see [`LICENSE`](LICENSE) for details.