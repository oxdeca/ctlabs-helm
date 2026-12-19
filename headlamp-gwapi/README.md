# headlamp-gwapi

Wrapper Helm chart for [Headlamp](https://headlamp.dev/) (`0.46.0`) with Kubernetes Gateway API (`HTTPRoute` + `ReferenceGrant`) integration, targeting Traefik Gateway API by default.

## What It Deploys

- **Upstream `headlamp` subchart** (`https://kubernetes-sigs.github.io/headlamp/`, `0.46.0`)
- **`HTTPRoute`** (`gateway.networking.k8s.io/v1`): routes `gateway.path` (and optional `gateway.hostname`) from the target `Gateway` to the `<release>` Service on port `80`.
- **`ReferenceGrant`** (`gateway.networking.k8s.io/v1beta1`): allows the `Gateway` in `gateway.namespace` to forward traffic to the `<release>` Service in `.Release.Namespace`.

---

## Prerequisites

1. **Kubernetes Gateway API CRDs** installed in the cluster (`HTTPRoute` `gateway.networking.k8s.io/v1` and `ReferenceGrant` `gateway.networking.k8s.io/v1beta1`).
2. An existing **Gateway** (default: `traefik-gateway` in namespace `traefik`).

---

## Quick Start

```bash
# Fetch upstream headlamp subchart dependency
helm dependency update ./headlamp-gwapi

# Install or upgrade
helm upgrade --install headlamp ./headlamp-gwapi \
  -n headlamp --create-namespace

# Render manifests locally for inspection
helm template headlamp ./headlamp-gwapi -n headlamp
```

---

## Values

| Key | Default | Description |
|---|---|---|
| `headlamp.config.baseURL` | `"/headlamp"` | Base URL path passed to the upstream Headlamp chart |
| `headlamp.config.unsafeUseServiceAccountToken` | `true` | Passed through to the upstream Headlamp chart |
| `gateway.name` | `"traefik-gateway"` | Name of the parent `Gateway` |
| `gateway.namespace` | `"traefik"` | Namespace of the parent `Gateway` (also used in `ReferenceGrant`) |
| `gateway.hostname` | `""` | Optional hostname for `HTTPRoute.spec.hostnames`; omit/empty to match all hostnames |
| `gateway.path` | `"/headlamp"` | `PathPrefix` matched by the `HTTPRoute` |

All other keys under `headlamp:` are passed directly to the upstream [`headlamp`](https://kubernetes-sigs.github.io/headlamp/) chart.
