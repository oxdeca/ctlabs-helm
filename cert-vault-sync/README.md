# cert-vault-sync

Helm chart for issuing TLS certificates with **cert-manager** (internal private PKI or ACME DNS-01) and syncing them to **HashiCorp Vault / OpenBao** KV stores via **External Secrets Operator (`PushSecret` + `ClusterSecretStore`)**.

## Object Model

```text
ClusterIssuer (issuers[])  1 ─── *  Certificate (certificates[])  * ─── 1  ClusterSecretStore (secretStores.<name>)
                                           │                                       ▲
                                           └────────── PushSecret (sync) ──────────┘
```

- **`issuers[]`** — `ClusterIssuer`s (`privateCA` self-signed root chain or `acme` Cloudflare DNS-01).
- **`secretStores`** — Shared `vault` connection config plus named store instances (any sibling key with `mount:`). Each instance renders a `ServiceAccount` (unless `createServiceAccount: false`) and a `ClusterSecretStore` using Vault JWT auth.
- **`certificates[]`** — `Certificate` CRs merged on top of `defaults:`.
- **`sync`** — `PushSecret` resources syncing each certificate's Kubernetes `Secret` (`tls.crt`, `tls.key`, and optionally `ca.crt`) to its target `ClusterSecretStore` at `reverseDomain(cn)` (or `sync.remoteKey`).

---

## Prerequisites

1. **cert-manager** installed in the cluster (with CRDs `ClusterIssuer`, `Certificate`).
2. **External Secrets Operator (ESO)** installed in the cluster (with CRDs `ClusterSecretStore`, `PushSecret`).
3. **Vault / OpenBao JWT auth** enabled (default mount `jwt`) with roles matching each store's ServiceAccount (`bound_subject` + `bound_audiences: ["vault"]`).
4. **Vault TLS CA ConfigMap** created out-of-band (default: `ca-ctlabs-crt`, key `ca.crt`, namespace `security-tools`), referenced by `secretStores.vault.ca`.
5. **Cloudflare API token Secret** (only if using an `acme` issuer): created out-of-band in `cert-manager` namespace:
   ```bash
   kubectl -n cert-manager create secret generic <secret-name> \
     --from-literal=api-token=<token>
   ```

---

## Usage Modes

### 1. Single-Release Helm Install

Put `issuers`, `secretStores`, and `certificates` in one values file (see [`examples/all-in-one.yaml`](examples/all-in-one.yaml)):

```bash
helm upgrade --install cert-vault-sync ./cert-vault-sync \
  -n security-tools --create-namespace \
  -f cert-vault-sync/examples/all-in-one.yaml
```

### 2. Split-Ownership (ArgoCD Multi-App)

When multiple environments share cluster-wide `ClusterIssuer`s without fighting over ArgoCD resource ownership:

- **Base Application** (`values.yaml` + [`examples/issuers.yaml`](examples/issuers.yaml)): owns `ClusterIssuer`s and private CA bootstrap resources only (`secretStores` instances and `certificates` remain empty).
- **Environment Applications** (`values.yaml` + [`examples/certs-dev.yaml`](examples/certs-dev.yaml) / `certs-uat.yaml` / `certs-prod.yaml`): each owns only its environment's `ServiceAccount`, `ClusterSecretStore`, `Certificate`, and `PushSecret` resources.

```bash
# Render base (issuers only)
helm template cert-vault-sync ./cert-vault-sync -n security-tools \
  -f cert-vault-sync/values.yaml -f cert-vault-sync/examples/issuers.yaml

# Render dev environment (stores + certs + pushsecrets)
helm template cert-vault-sync-dev ./cert-vault-sync -n security-tools \
  -f cert-vault-sync/values.yaml -f cert-vault-sync/examples/certs-dev.yaml

# Superset check (validates certificate issuer refs against issuers.yaml)
helm template cert-vault-sync-check ./cert-vault-sync -n security-tools \
  -f cert-vault-sync/values.yaml \
  -f cert-vault-sync/examples/issuers.yaml \
  -f cert-vault-sync/examples/certs-dev.yaml
```

---

## Configuration Reference

### `secretStores`

`secretStores.vault` holds the shared connection; every other key under `secretStores` with a `mount:` defines a store instance.

| Key | Default | Description |
|---|---|---|
| `secretStores.vault.server` | `"https://vdb1.ctlabs.internal:8200"` | Vault server URL |
| `secretStores.vault.namespace` | `"security-tools"` | Default namespace for store ServiceAccounts and CA ConfigMap |
| `secretStores.vault.jwtAuth.path` | `"jwt"` | Vault JWT auth mount path |
| `secretStores.vault.ca.configMapName` | `"ca-ctlabs-crt"` | ConfigMap containing Vault's serving CA |
| `secretStores.vault.ca.key` | `"ca.crt"` | Key inside the CA ConfigMap |
| `secretStores.vault.ca.namespace` | `secretStores.vault.namespace` | Namespace of the CA ConfigMap |
| `secretStores.<id>.mount` | *(required)* | Vault KV mount path (e.g. `secrets/dev`) |
| `secretStores.<id>.name` | `vault-backend-<mount-slug>` | Override `ClusterSecretStore` resource name |
| `secretStores.<id>.serviceAccountName` | `cert-vault-sync-<id>` | Override `ServiceAccount` name |
| `secretStores.<id>.role` | `<serviceAccountName>` | Override Vault JWT role name |
| `secretStores.<id>.namespace` | `secretStores.vault.namespace` | Override `ServiceAccount` namespace |
| `secretStores.<id>.version` | `"v2"` | Vault KV engine version |
| `secretStores.<id>.createServiceAccount` | `true` | Set `false` to reference a pre-existing `ServiceAccount` |

### `issuers[]`

Each entry defines either `privateCA:` or `acme:` (with optional `enabled: true|false`, default `true`).

| Key | Default | Description |
|---|---|---|
| `name` | *(required)* | `ClusterIssuer` name |
| `enabled` | `true` | Toggle rendering of this issuer |
| `privateCA.secretName` | *(required)* | CA Secret name in `cert-manager` namespace |
| `privateCA.duration` | *(required)* | Root CA lifetime (Go duration, e.g. `8760h`) |
| `privateCA.selfSignedIssuerName` | `<name>-selfsigned` | Bootstrap self-signed `ClusterIssuer` name |
| `privateCA.caCertName` | `<name>-ca` | Intermediate/root CA `Certificate` resource name |
| `privateCA.commonName` | `<caCertName>` | Common name on the generated CA certificate |
| `privateCA.namespace` | `"cert-manager"` | Namespace for the CA `Certificate` |
| `acme.server` | *(required)* | ACME directory URL |
| `acme.email` | *(required)* | ACME account contact email |
| `acme.cloudflare.secretRef.name` | *(required)* | Cloudflare API token Secret name (in `cert-manager` ns) |
| `acme.cloudflare.secretRef.key` | `"api-token"` | Key inside the Cloudflare Secret |

### `defaults` & `certificates[]`

`defaults` provides shared `Certificate` settings; each `certificates[]` entry deep-merges over `defaults`.

| Key | Default | Description |
|---|---|---|
| `cn` | *(required)* | Certificate Common Name (automatically added to `dnsNames`) |
| `store` | *(required)* | Logical key under `secretStores` (e.g. `dev`) |
| `san` | `[]` | Extra SANs (`dns:...`, `ip:...`, or bare DNS name) |
| `issuer.name` | `ctlabs-k8s-ca` | Target issuer name |
| `issuer.kind` | `ClusterIssuer` | Target issuer kind |
| `privateKey.algorithm` | `RSA` | `RSA`, `ECDSA`, or `Ed25519` |
| `privateKey.size` | `4096` | Key size (omitted for `Ed25519`) |
| `privateKey.rotationPolicy` | `Always` | `Always` or `Never` |
| `duration` | `1h` | Requested certificate lifetime (Go duration) |
| `renewBeforePercentage` | `10` | Base renewal threshold (% of actual lifetime remaining) |
| `renewBeforePercentageSpread` | `5` | Positional 0..N% spread across `certificates[]` to de-cluster renewals (`0` disables) |
| `renewBefore` | *(unset)* | Absolute renewal duration (mutually exclusive with `renewBeforePercentage`) |

### `sync` (and `certificates[].sync`)

| Key | Default | Description |
|---|---|---|
| `refreshInterval` | `1m` | `PushSecret` sync interval |
| `includeCaCert` | `true` | Push `ca.crt` alongside `tls.crt` and `tls.key` (set `false` for ACME certs) |
| `remoteKey` | `reverseDomain(cn)` | Per-cert Vault path override under the store's `mount` |

---

## Verification

```bash
helm lint ./cert-vault-sync -f cert-vault-sync/examples/all-in-one.yaml
helm lint ./cert-vault-sync -f cert-vault-sync/values.yaml -f cert-vault-sync/examples/issuers.yaml
helm lint ./cert-vault-sync -f cert-vault-sync/values.yaml -f cert-vault-sync/examples/certs-dev.yaml
```
