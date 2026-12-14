# aap-gateway Helm Chart

[![Helm Lint](https://github.com/Chanoian/aap-gateway-helm/actions/workflows/helm-lint.yml/badge.svg?branch=main)](https://github.com/Chanoian/aap-gateway-helm/actions/workflows/helm-lint.yml)
[![Helm Publish](https://github.com/Chanoian/aap-gateway-helm/actions/workflows/helm-publish.yml/badge.svg?branch=main)](https://github.com/Chanoian/aap-gateway-helm/actions/workflows/helm-publish.yml)

A community Helm chart for deploying [Ansible Automation Platform](https://www.redhat.com/en/technologies/management/ansible) on Red Hat OpenShift. Targets **AAP 2.5, 2.6, and 2.7**; see the validation status below for 2.7.

The chart renders a single `AnsibleAutomationPlatform` CR. The AAP Operator reconciles it and manages all child resources (AutomationController, EDA, Hub, database, Redis). You bring the values — the operator does the rest.

## Prerequisites

- Red Hat OpenShift 4.x
- AAP Operator installed in the target namespace
- Helm 3.x

## Installation

### From Quay (recommended)

The chart is published to [quay.io/achanoia/aap-gateway](https://quay.io/achanoia/aap-gateway) on every version bump.

```bash
# Install a specific version
helm install aap-gateway oci://quay.io/achanoia/aap-gateway \
  --version 1.3.4 \
  -f my-values.yaml \
  --set namespace=aap \
  -n aap --create-namespace

# Upgrade
helm upgrade aap-gateway oci://quay.io/achanoia/aap-gateway \
  --version 1.3.4 \
  -f my-values.yaml \
  --set namespace=aap \
  -n aap
```

> **Note:** `--set namespace=aap` sets the chart value `.Values.namespace`, which the chart requires to render the CR. The `-n aap` flag is the Helm release namespace and is independent — omitting `namespace` from your values will cause the install to fail with `namespace is required and must not be empty`. Set it in your values file to avoid passing `--set` every time:
> ```yaml
> namespace: aap
> ```

Available tags on Quay:

| Tag | Description |
|-----|-------------|
| `1.3.4` | Exact patch version — use this for pinned, reproducible installs |
| `1.0` | Minor alias — always points to the latest `1.0.x` patch |

### From Source

Clone the repo and install directly — useful for development or customization:

```bash
git clone https://github.com/Chanoian/aap-gateway-helm.git
cd aap-gateway-helm

helm install aap-gateway . -f my-values.yaml -n aap --create-namespace
helm upgrade aap-gateway . -f my-values.yaml -n aap
```

`namespace` is required and must be set in your values file (or via `--set namespace=aap`). `hostname` is optional — if omitted, the AAP operator auto-generates a route hostname from the CR name.

## Examples

Ready-to-use values files are in [`examples/`](./examples/):

| File | Description |
|------|-------------|
| [`minimal.yaml`](./examples/minimal.yaml) | Namespace only — operator auto-generates hostname |
| [`controller-only.yaml`](./examples/controller-only.yaml) | Hub and EDA disabled |
| [`full-stack.yaml`](./examples/full-stack.yaml) | All components, internal DB/Redis |
| [`external-db.yaml`](./examples/external-db.yaml) | External database Secret pattern |
| [`full-stack-external-db-resources.yaml`](./examples/full-stack-external-db-resources.yaml) | Full stack with resource limits and external DB |
| [`hub-advanced.yaml`](./examples/hub-advanced.yaml) | Hub nested fields (`content.*`, `worker.*`) |
| [`hub-s3-odf.yaml`](./examples/hub-s3-odf.yaml) | Hub content in S3 on ODF (MCG/NooBaa OBC, S3 Secret, CA bundle) |
| [`explicit-zero-replicas.yaml`](./examples/explicit-zero-replicas.yaml) | Verifies `replicas: 0` passes through correctly |
| [`complex-crd-coverage.yaml`](./examples/complex-crd-coverage.yaml) | Exhaustive CRD field coverage across all components |
| [`testing-full-stack.yaml`](./examples/testing-full-stack.yaml) | All components, labels/annotations, resource limits, internal DB |
| [`vso.yaml`](./examples/vso.yaml) | Vault Secrets Operator integration (pulls AAP secrets from Vault) |
| [`vso-hub-disabled.yaml`](./examples/vso-hub-disabled.yaml) | VSO with Hub disabled — Hub secrets skipped even when opted in |
| [`controller-gateway-local-db.yaml`](./examples/controller-gateway-local-db.yaml) | Controller + Gateway only, hub/EDA disabled, internal DB |
| [`ltm-route.yaml`](./examples/ltm-route.yaml) | Site-local LTM Route for active-passive designs |
| [`controller-projects-pvc.yaml`](./examples/controller-projects-pvc.yaml) | Persistent `/var/lib/projects` via operator-managed RWX PVC |
| [`controller-projects-existing-claim.yaml`](./examples/controller-projects-existing-claim.yaml) | Persistent `/var/lib/projects` via a pre-created PVC |

## Components

The chart supports four components. All are **enabled by default**, matching the AAP Gateway operator behavior. Set `disabled: true` to skip a component.

| Component | Key | Default |
|-----------|-----|---------|
| Gateway API | always on | — |
| AutomationController | `controller.disabled` | `false` (enabled) |
| Event-Driven Ansible | `eda.disabled` | `false` (enabled) |
| Automation Hub | `hub.disabled` | `false` (enabled) |

```yaml
controller:
  disabled: false

eda:
  disabled: false

hub:
  disabled: false
  file_storage_storage_class: my-storage-class
```

### Component pass-through

Any field from the component's own CRD spec can be set directly under the component key:

```yaml
controller:
  web_resource_requirements:
    requests:
      cpu: "500m"
      memory: "1Gi"
    limits:
      cpu: "2"
      memory: "2Gi"
  task_resource_requirements:
    requests:
      cpu: "250m"
      memory: "512Mi"
  task_privileged: true

hub:
  web:
    resource_requirements:
      requests:
        cpu: "250m"
        memory: "512Mi"
```

Refer to the CRD definitions in [`crds/`](./crds/) for all available fields per AAP version (reference only — CRDs are installed by the AAP Operator, not this chart). The `crds/2.4/` directory contains controller, hub, and EDA CRDs for migration reference; 2.4 has no gateway/platform CRD.

> **Note — string-typed complex fields:** Some fields in the child CRDs (`AutomationController`, `EDA`, `AutomationHub`) look like objects or arrays but are declared as `type: string` (JSON-encoded). Passing these as native YAML will cause the child CR admission webhook to reject them. Before setting any structured-looking field on a component, check its type in `crds/<version>/`. If it says `type: string`, pass it as a pre-serialized JSON string via `extraSpec`:
>
> ```yaml
> extraSpec:
>   controller:
>     node_selector: '{"node-role.kubernetes.io/worker":""}'
>     service_annotations: '{"app.kubernetes.io/managed-by":"helm"}'
>   hub:
>     node_selector: '{"node-role.kubernetes.io/worker":""}'
> ```

## AAP 2.7 validation

The current `values.schema.json` is generated from the checked-in AAP 2.7 CRDs, fetched from operator build `2.7.0-0.1794269743`. All 17 example values files pass strict lint and template rendering, and six of them (`minimal`, `pod-placement`, `gateway-proxy-resources`, `full-stack`, `testing-full-stack`, `complex-crd-coverage`) pass server-side admission on a live 2.7 cluster.

`examples/pod-placement.yaml` combined with `examples/gateway-proxy-resources.yaml` (hub disabled) was deployed on operator `2.7.0-0.1794269743` and fully reconciled: gateway, controller web/task, EDA, and metrics service pods all reached Ready. Verified on the running Deployments:

- `proxy.resource_requirements` and `proxy.concurrency` are applied to the gateway `proxy` container, independently of `api.resource_requirements`.
- `api.topology_spread_constraints` is applied to the gateway Deployment.
- `controller.web_affinity` / `controller.task_affinity` propagate through the AutomationController CR to the web and task Deployments.

Pod labels to use in affinity/topology selectors: gateway pods carry `app.kubernetes.io/name: <CR name>` and `app.kubernetes.io/component: aap-gateway`; controller pods carry `app.kubernetes.io/name: <CR name>-controller-web` / `<CR name>-controller-task`.

Hub was not runtime-tested on 2.7 (its default file storage requires ReadWriteMany).

Important differences when targeting AAP 2.7:

- EDA uses dispatcherd backed by PostgreSQL instead of Redis. `eda.redis`, EDA Redis image overrides, and `redis.eda_redis_secret` are deprecated and ignored. Gateway and Hub Redis configuration remains available.
- `eda.scheduler` is removed from the EDA CRD. Remove that block from `examples/testing-full-stack.yaml` when using it with 2.7.
- Image overrides must be paired with their corresponding version fields where required by the CRDs, for example `image` with `image_version`.
- Controller, Hub, and EDA no longer declare `Route` as the CRD default for `ingress_type`.
- Platform `gateway_timeouts`, `metrics`, `gateway_tls_enabled`, `gateway_tls_secret_name`, and `nodeport_port` can be supplied through `extraSpec`; new EDA and Hub fields can be supplied through component pass-through.
- The gateway Envoy container can be sized independently through `proxy:` (also available on 2.6 builds from `2.6.0-0.1793870311`).
- EDA components (`api`, `ui`, `worker`, `default_worker`, `activation_worker`, `event_stream`) accept a native `affinity` object. The gateway (`api`) still has no affinity field; use `api.topology_spread_constraints`.
- Hub accepts `secret_key_secret`.
- 2.7 deploys an AutomationMetricsService by default; configure it through `extraSpec.metrics`.

The schema currently allows unknown fields in most sections and does not enforce Kubernetes CEL rules. Removed fields and incomplete image/version pairs can therefore pass Helm validation. Validate rendered manifests against the target cluster and check reconciliation before relying on a deployment.

The chart does not yet select validation rules by operator version. The 2.6 snapshots were refreshed from operator build `2.6.0-0.1793870311` and the 2.7 snapshots from `2.7.0-0.1794269743` (both on 2026-11-18). Compared with earlier 2.6 builds they include Platform `metrics`, `proxy`, `gateway_tls_enabled`, `gateway_tls_secret_name`, and `nodeport_port` fields, Hub PostgreSQL/Redis image-version fields, and image/version pairing validations for Platform, Hub, EDA, and Lightspeed. Lightspeed also removes the default for the deprecated `postgres_keep_pvc_after_upgrade` field. These snapshots are reference definitions; the operator manages the cluster CRDs. The 2.5 snapshot provenance remains unverified.

## Database

### Internal (default)

The operator deploys and manages a PostgreSQL pod automatically. Tune it with:

```yaml
database:
  postgres_storage_class: my-storage-class
  postgres_keep_pvc_after_upgrade: true
  resource_requirements:
    requests:
      cpu: "500m"
      memory: "1Gi"
  storage_requirements:
    requests:
      storage: "20Gi"
```

### External

Point to a pre-existing PostgreSQL instance:

```yaml
database:
  database_secret: my-postgres-secret
```

The Secret must contain: `host`, `port`, `database`, `username`, `password`.

## Redis

AAP 2.7 removes Redis usage from EDA only; Gateway and Hub retain Redis configuration.

By default the operator deploys a standalone Redis pod. Override with an external instance:

```yaml
redis:
  redis_secret: my-redis-secret
```

For cluster mode:

```yaml
redis_mode: cluster
redis:
  replicas: 3
```

## Networking

The chart defaults to an OpenShift Route with Edge TLS termination. The hostname drives both the Route and the Gateway's public URL.

```yaml
hostname: aap.apps.cluster.example.com
route_tls_termination_mechanism: Edge  # Edge | Passthrough
route_tls_secret: my-tls-secret        # optional — operator generates a cert if omitted
```

For standard Kubernetes Ingress:

```yaml
ingress_type: ingress
ingress_class_name: nginx
ingress_path: /
ingress_path_type: Prefix
ingress_tls_secret: my-tls-secret
```

For LoadBalancer:

```yaml
service_type: LoadBalancer
loadbalancer_port: 443
loadbalancer_protocol: https  # http | https
```

## Resource Requirements

Set CPU and memory on gateway-managed pods directly in values:

```yaml
api:
  replicas: 2
  resource_requirements:
    requests:
      cpu: "500m"
      memory: "512Mi"
    limits:
      cpu: "1"
      memory: "1Gi"

database:
  resource_requirements:
    requests:
      cpu: "500m"
      memory: "1Gi"

redis:
  resource_requirements:
    requests:
      cpu: "100m"
      memory: "256Mi"
```

For component pods (controller, eda, hub), use the component pass-through as shown above.

## Secrets

| Value | Description |
|-------|-------------|
| `admin_password_secret` | Existing Secret with `password` key — operator sets admin password from it |
| `bundle_cacert_secret` | Secret with a custom CA bundle for TLS verification |
| `db_fields_encryption_secret` | Secret for database field-level encryption key |

These Secrets must exist in the cluster before AAP reconciles. You can create them manually, or use the chart's built-in secret provider integration below.

## Secret Provider (optional)

The chart has a pluggable secret provider system that creates the Kubernetes Secrets AAP needs by syncing them from an external secrets backend. Set `secretProvider.type` to activate a provider; leave it empty (the default) to manage secrets yourself.

### Vault Secrets Operator (VSO)

Requires [VSO](https://developer.hashicorp.com/vault/docs/platform/k8s/vso) installed in the cluster (`secrets.hashicorp.com` CRDs present).

The chart renders one `VaultConnection`, one `VaultAuth`, and one `VaultStaticSecret` per secret you opt in to. The destination Kubernetes Secret name is derived from the corresponding AAP field — no duplicate config.

```yaml
# AAP side — the K8s Secret names AAP will read
admin_password_secret: aap-admin-password
database:
  database_secret: aap-db-credentials

# VSO side — where to pull them from Vault
secretProvider:
  type: vso
  vso:
    connection:
      address: https://vault.example.com:8200
    auth:
      appRole:
        roleId: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        secretRef: aap-approle-secret   # K8s Secret with key `id` containing the secret_id
        mount: approle
    kvVersion: v2
    refreshAfter: 1h
    secrets:
      admin_password_secret:
        mount: secret
        path: aap/admin       # path within the mount, no "data/" prefix
      database_secret:
        mount: secret
        path: aap/db
```

See [`examples/vso.yaml`](./examples/vso.yaml) for a complete annotated example.

**Adding other providers (ESO, CSI):** The `secretProvider.type` discriminator is the only switch. Each provider is a separate template file — adding ESO means adding `secretProvider.eso` config and a new template, with no changes to existing files.

## Active-Passive Failover

```yaml
idle_aap: true
database:
  idle_disabled: true
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| admin_password_secret | string | `""` | Name of an existing Secret containing the `password` key — operator sets the admin password from it. |
| api.log_level | string | `"INFO"` | Python logging level. One of `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`. |
| api.node_selector | object | `{}` | Node selector for Gateway API pods. |
| api.replicas | int | `1` | Number of Gateway API pod replicas. |
| api.resource_requirements | object | `{"limits":{"cpu":"","memory":""},"requests":{"cpu":"","memory":""}}` | CPU/memory requests and limits for the Gateway `api` container. On operator builds before 2.6.0-0.1793870311 (and on 2.5) this value is ALSO applied to the `proxy` container, so the pod total is ~2x this value; on newer builds set `proxy.resource_requirements` to size the proxy separately. |
| api.strategy | object | `{}` | Deployment update strategy. |
| api.tolerations | list | `[]` | Tolerations for Gateway API pods. |
| api.topology_spread_constraints | list | `[]` | Topology spread constraints for Gateway API pods. The gateway CRD has no `affinity` field; use this to place gateway pods on unique nodes (`topologyKey: kubernetes.io/hostname`, `maxSkew: 1`). See `examples/pod-placement.yaml`. |
| bundle_cacert_secret | string | `""` | Name of a Secret containing a custom CA bundle for TLS verification. |
| controller.disabled | bool | `false` | Set `true` to disable AutomationController. |
| controller.extra_settings | list | `[]` | Extra settings injected into controller config. Each item: `{setting: "name", value: "value"}`. |
| controller.postgres_configuration_secret | string | `""` | Name of an existing Secret with PostgreSQL connection info for the controller database. |
| controller.secret_key_secret | string | `""` | Name of an existing Secret with key `secret_key` holding the controller's Django SECRET_KEY. Operator generates one if omitted. |
| database.database_secret | string | `""` | Name of an existing Secret with external DB connection info (`host`, `port`, `database`, `username`, `password`). If set, the operator skips deploying PostgreSQL. |
| database.idle_disabled | bool | `false` | Disable the database when `idle_aap=true` (active-passive). |
| database.node_selector | object | `{}` | Node selector for the database pod. |
| database.postgres_data_volume_init | bool | `false` | Run an initContainer to set correct PVC permissions. |
| database.postgres_extra_settings | list | `[]` | Extra PostgreSQL configuration settings. Each item: `{setting: "name", value: "value"}`. |
| database.postgres_init_container_commands | string | `""` | Additional shell commands to run in the database init container. |
| database.postgres_keep_pvc_after_upgrade | bool | `false` | Retain the database PVC across operator upgrades. |
| database.postgres_ssl_mode | string | `""` | PostgreSQL SSL mode. One of `disable`, `require`, `verify-ca`, `verify-full`. |
| database.postgres_storage_class | string | `""` | StorageClass for the database PVC (internal DB only). |
| database.priority_class | string | `""` | PriorityClass name for the database pod. |
| database.resource_requirements | object | `{"limits":{"cpu":"","memory":""},"requests":{"cpu":"","memory":""}}` | CPU/memory requests and limits for the database pod. |
| database.storage_requirements | object | `{"limits":{"storage":""},"requests":{"storage":""}}` | Storage size for the database PVC. |
| database.tolerations | list | `[]` | Tolerations for the database pod. |
| db_fields_encryption_secret | string | `""` | Name of a Secret for database field-level encryption key. |
| eda.automation_server_url | string | `""` | URL of the AutomationController. Operator auto-discovers if left empty. |
| eda.database.database_secret | string | `""` | Name of an existing Secret with external DB connection info for EDA. If set, the operator skips deploying PostgreSQL for EDA. |
| eda.db_fields_encryption_secret | string | `""` | Name of a Secret for EDA database field-level encryption key. |
| eda.disabled | bool | `false` | Set `true` to disable Event-Driven Ansible. |
| eda.extra_settings | list | `[]` | Extra settings injected into EDA config. Each item: `{setting: "name", value: "value"}`. |
| extraSpec | object | `{}` | Arbitrary fields deep-merged last into the `AnsibleAutomationPlatform` spec. Nested keys are merged recursively. |
| extra_settings | list | `[]` | Global list of `{setting, value}` pairs for the Gateway. |
| feature_flags | object | `{}` | Feature flags passed to the AAP Gateway. Keys **must** start with `FEATURE_` (enforced by `helm lint --strict`); values must be booleans. Example:   feature_flags:     FEATURE_SOME_FLAG: true     FEATURE_OTHER_FLAG: false |
| hostname | string | `""` | Public hostname for the AAP Gateway UI (e.g. `aap.apps.cluster.example.com`). Optional — operator auto-generates a route hostname if omitted. |
| hub.db_fields_encryption_secret | string | `""` | Name of a Secret for Hub database field-level encryption key. Reuse the original key when migrating an existing Hub. |
| hub.disabled | bool | `false` | Set `true` to disable Automation Hub. |
| hub.file_storage_access_mode | string | `""` | PVC access mode. Use `ReadWriteMany` for multi-replica deployments. |
| hub.file_storage_size | string | `""` | Size of the Hub file storage PVC (e.g. `100Gi`). |
| hub.file_storage_storage_class | string | `""` | StorageClass for the Hub file storage PVC. |
| hub.postgres_configuration_secret | string | `""` | Name of an existing Secret with PostgreSQL connection info for the Hub database (keys: host, port, database, username, password, sslmode, type: unmanaged). If set, the operator skips deploying PostgreSQL for Hub. |
| idle_aap | bool | `false` | Set `true` to mark this instance as passive (active-passive failover). `false` is the operator default and is intentionally omitted from the rendered CR — setting this to `false` explicitly has no effect. |
| image | string | `""` | Override the operator-default Gateway image. Leave empty to use the operator default. |
| image_pull_policy | string | `"IfNotPresent"` | Image pull policy applied to all AAP component images. One of `Always`, `Never`, `IfNotPresent`. |
| image_pull_secrets | list | `[]` | List of Secret names for pulling images from private registries. |
| image_version | string | `""` | Override the operator-default Gateway image tag. |
| ingress_annotations | object | `{}` | Annotations to add to the Ingress object. |
| ingress_class_name | string | `""` | Ingress class name (e.g. `nginx`). |
| ingress_path | string | `""` | Ingress path (e.g. `/`). |
| ingress_path_type | string | `""` | Ingress path type. One of `Prefix`, `Exact`, `ImplementationSpecific`. |
| ingress_tls_secret | string | `""` | Name of the TLS Secret for Ingress. |
| ingress_type | string | `""` | Set to `ingress` to use Kubernetes Ingress instead of an OpenShift Route. |
| loadbalancer_port | int | `443` | LoadBalancer port. Only used when `service_type=LoadBalancer`. |
| loadbalancer_protocol | string | `"https"` | LoadBalancer protocol. One of `http`, `https`. Only used when `service_type=LoadBalancer`. |
| ltm_route_annotations | object | `{}` | Annotations to add to the LTM Route object. |
| ltm_route_enabled | bool | `false` | Set true to deploy a site-local (LTM) OpenShift Route pointing to the AAP service. In an active-passive site design, the operator-managed route acts as GTM (moves between sites) while this route is a fixed, site-local entry point. |
| ltm_route_hostname | string | `""` | Hostname for the LTM route. Optional — OpenShift auto-generates one if omitted. |
| ltm_route_labels | object | `{}` | Additional labels to add to the LTM Route object. |
| name | string | `"aap"` | Name of the `AnsibleAutomationPlatform` CR. Must be unique per namespace. |
| namespace | string | `""` | Target namespace for the CR. **Required.** |
| no_log | bool | `true` | Suppress sensitive output in operator logs. |
| postgres_image | string | `""` | Override the operator-default PostgreSQL image. |
| postgres_image_version | string | `""` | Override the operator-default PostgreSQL image tag. |
| proxy.concurrency | int | `0` | Number of Envoy worker threads. `0` = one per CPU core (Envoy default) and is not emitted. Set a positive value to cap threads on high-core-count nodes. |
| proxy.resource_requirements | object | `{"limits":{"cpu":"","memory":""},"requests":{"cpu":"","memory":""}}` | CPU/memory requests and limits for the gateway `proxy` (Envoy) container. When empty, older operator builds reuse `api.resource_requirements` for this container. |
| proxy.security_context | object | `{}` | securityContext applied to the proxy container. |
| public_base_url | string | `""` | Override the public base URL if different from hostname. |
| redhat_registry | string | `""` | Override the default Red Hat registry (`registry.redhat.io`). |
| redhat_registry_ns | string | `""` | Override the default registry namespace. |
| redis.eda_redis_secret | string | `""` | Separate external Redis Secret for EDA (if different from the Gateway Redis). |
| redis.node_selector | object | `{}` | Node selector for the Redis pod. |
| redis.redis_secret | string | `""` | Name of an existing Secret for external Redis. If set, the operator skips deploying Redis. |
| redis.replicas | int | `1` | Number of Redis pod replicas. Only used in cluster mode. |
| redis.resource_requirements | object | `{"limits":{"cpu":"","memory":""},"requests":{"cpu":"","memory":""}}` | CPU/memory requests and limits for the Redis pod. |
| redis.tolerations | list | `[]` | Tolerations for the Redis pod. |
| redis_image | string | `""` | Override the operator-default Redis image. |
| redis_image_version | string | `""` | Override the operator-default Redis image tag. |
| redis_mode | string | `""` | Redis deployment mode. One of `standalone`, `cluster`. |
| route_annotations | object | `{}` | Annotations to add to the Route object. |
| route_host | string | `""` | Explicit route hostname (alternative to `hostname`). |
| route_tls_secret | string | `""` | Name of the TLS Secret for the Route. Operator generates a cert if omitted. |
| route_tls_termination_mechanism | string | `""` | Route TLS termination mechanism. One of `Edge`, `Passthrough`. |
| secretProvider | object | `{"type":"","vso":{"auth":{"appRole":{"mount":"approle","roleId":"","secretRef":""}},"connection":{"address":"","caCertSecretRef":"","skipTLSVerify":false,"vaultNamespace":""},"kvVersion":"v2","refreshAfter":"1h","secrets":{"admin_password_secret":{"mount":"","path":"","refreshAfter":""},"controller_postgres_configuration_secret":{"mount":"","path":"","refreshAfter":""},"controller_secret_key_secret":{"mount":"","path":"","refreshAfter":""},"database_secret":{"mount":"","path":"","refreshAfter":""},"db_fields_encryption_secret":{"mount":"","path":"","refreshAfter":""},"eda_database_secret":{"mount":"","path":"","refreshAfter":""},"eda_db_fields_encryption_secret":{"mount":"","path":"","refreshAfter":""},"hub_db_fields_encryption_secret":{"mount":"","path":"","refreshAfter":""},"hub_postgres_configuration_secret":{"mount":"","path":"","refreshAfter":""}},"vaultProject":""}}` | Secret provider plugin. Set `type` to activate a provider; leave empty to disable. Supported types: `vso` (Vault Secrets Operator). Each provider renders its own CRs — existing AAP config is untouched. |
| secretProvider.type | string | `""` | Active provider. One of `vso`, or empty string to disable. |
| secretProvider.vso.auth.appRole.mount | string | `"approle"` | Vault mount path for the AppRole auth method. |
| secretProvider.vso.auth.appRole.roleId | string | `""` | AppRole Role ID. |
| secretProvider.vso.auth.appRole.secretRef | string | `""` | Name of a K8s Secret containing the AppRole secret_id under key `id`. |
| secretProvider.vso.connection.address | string | `""` | Vault server address. Required when type=vso. |
| secretProvider.vso.connection.caCertSecretRef | string | `""` | Name of a K8s Secret containing the CA cert (`ca.crt` key) for Vault TLS verification. |
| secretProvider.vso.connection.skipTLSVerify | bool | `false` | Skip TLS verification. Not recommended for production. |
| secretProvider.vso.connection.vaultNamespace | string | `""` | Vault namespace (HCP Vault / Vault Enterprise only). Leave empty for OSS Vault. |
| secretProvider.vso.kvVersion | string | `"v2"` | KV engine version used for all VaultStaticSecrets. One of `v1`, `v2`. |
| secretProvider.vso.refreshAfter | string | `"1h"` | Default sync interval applied to all VaultStaticSecrets. Can be overridden per secret. |
| secretProvider.vso.vaultProject | string | `""` | Vault project name prepended to every secret's path (e.g. "aap" → "aap/admin"). |
| service_account_annotations | object | `{}` | Annotations to add to the ServiceAccount. |
| service_annotations | object | `{}` | Annotations to add to the Service. |
| service_type | string | `""` | Service type. One of `ClusterIP`, `NodePort`, `LoadBalancer`. |

## Contributing

After cloning, install the local git hooks:

```bash
bash hack/setup-hooks.sh
```

This installs a pre-commit hook that runs `helm-docs` (keeps README in sync with `values.yaml`) and `helm lint --strict` before every commit. Requires `helm` and `helm-docs` (`brew install helm-docs`).

After updating CRDs, regenerate the schema before committing:

```bash
python3 hack/gen-schema.py --version 2.7
```

Omitting `--version` selects the highest numeric CRD directory. CI regenerates the schema with that default and rejects stale output.

## Versioning

Chart versioning is independent of the AAP operator version. The chart targets AAP 2.5, 2.6, and 2.7. Validation currently follows the 2.7 CRD snapshot; version-specific validation is not implemented.

| Chart version | AAP compatibility |
|---------------|-------------------|
| `1.3.x` | AAP 2.5, 2.6; current source includes 2.7 schema updates, runtime-validated on operator `2.7.0-0.1794269743` (hub not runtime-tested). Adds VSO secret provider. |
| `1.2.x` | AAP 2.5, 2.6 |
| `1.0.x` | AAP 2.5, 2.6 |

The chart is published automatically to Quay whenever `Chart.yaml` is updated on `main`.
