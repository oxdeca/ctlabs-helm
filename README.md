<div align="center">

# CTLABS-HELM ⎈

### Declarative Kubernetes & GitOps Helm Charts for CTLABS Infrastructure

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Helm: v3](https://img.shields.io/badge/Helm-v3-0F1689.svg)](https://helm.sh)
[![Charts: 2](https://img.shields.io/badge/Charts-2-orange.svg)](#chart-catalog)
[![GitOps: ArgoCD](https://img.shields.io/badge/GitOps-ArgoCD-EF7B4D.svg)](https://argo-cd.readthedocs.io)

**ctlabs-helm** provides reusable, GitOps-friendly Helm charts for [**CTLABS**](https://github.com/oxdeca/ctlabs) Kubernetes clusters. Each chart is self-contained with its own `README.md`, `values.yaml`, and templates.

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
| [`cert-vault-sync`](cert-vault-sync/README.md) | `0.3.0` | Provisions `cert-manager` issuers (private PKI & ACME), `Certificate`s, Vault JWT `ClusterSecretStore`s, and `PushSecret` sync edges to Vault KV |
| [`headlamp-gwapi`](headlamp-gwapi/README.md) | `0.1.0` | Wrapper chart for [Headlamp](https://headlamp.dev/) with Kubernetes Gateway API (`HTTPRoute` + `ReferenceGrant`) integration |

---

## 🚀 Quick Start

```bash
# Build/update chart dependencies (if the chart declares any)
helm dependency update ./<chart>

# Install or upgrade a chart
helm upgrade --install <release> ./<chart> -n <namespace> --create-namespace

# Render manifests locally for inspection
helm template <release> ./<chart> -n <namespace>
```

See each chart's `README.md` in the [Chart Catalog](#-chart-catalog) for prerequisites, values documentation, and examples.

---

## 📁 Repository Layout

```text
ctlabs-helm/
├── README.md
├── LICENSE
├── cert-vault-sync/    # cert-manager PKI/ACME + Vault PushSecret sync
└── headlamp-gwapi/     # Headlamp wrapper with Gateway API routing
```

---

## 🧭 Conventions

- **Self-contained charts:** Each chart owns its own documentation, defaults, and examples in `<chart>/README.md`.
- **GitOps-friendly:** Charts are designed to work cleanly with both standard `helm upgrade --install` and ArgoCD `Application` deployments.
- **Out-of-band secrets & CAs:** Sensitive credentials and cluster CAs are referenced by Kubernetes `Secret` / `ConfigMap` name rather than embedded in chart values.

---

## 📄 License

This repository is licensed under the MIT License — see [`LICENSE`](LICENSE) for details.
