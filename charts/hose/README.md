# HOSE Helm Chart

Deploys [HOSE](../../README.md) (HOPR Session Explorer) on Kubernetes -- an OTLP
telemetry receiver with a web UI for debugging HOPR network sessions.

## Prerequisites

- Kubernetes 1.24+
- Helm 3+

## Installation

```bash
helm install hose charts/hose
```

Override values inline or with a file:

```bash
helm install hose charts/hose \
  --set config.indexerEndpoint="http://blokli:8000/graphql" \
  --set httpRoute.enabled=true
```

## Values

### Image

| Key                | Type   | Default        | Description                                 |
| ------------------ | ------ | -------------- | ------------------------------------------- |
| `replicaCount`     | int    | `1`            | Must be 1 (SQLite single-writer constraint) |
| `image.repository` | string | `hopr/hose`    | Container image repository                  |
| `image.tag`        | string | `""`           | Image tag (defaults to Chart.AppVersion)    |
| `image.pullPolicy` | string | `IfNotPresent` | Image pull policy                           |
| `imagePullSecrets` | list   | `[]`           | Registry pull secrets                       |
| `nameOverride`     | string | `""`           | Override chart name                         |
| `fullnameOverride` | string | `""`           | Override fully qualified name               |

### Service Account

| Key                          | Type   | Default | Description                    |
| ---------------------------- | ------ | ------- | ------------------------------ |
| `serviceAccount.create`      | bool   | `true`  | Create a ServiceAccount        |
| `serviceAccount.annotations` | object | `{}`    | ServiceAccount annotations     |
| `serviceAccount.name`        | string | `""`    | Name (auto-generated if empty) |

### Networking

| Key                             | Type   | Default         | Description                                                                                                |
| ------------------------------- | ------ | --------------- | ---------------------------------------------------------------------------------------------------------- |
| `service.type`                  | string | `ClusterIP`     | Service type for web                                                                                       |
| `service.grpcType`              | string | `LoadBalancer`  | Service type for ingestor                                                                                  |
| `httpRoute.enabled`             | bool   | `false`         | Expose the web UI (HTTPRoute) and the ingestor (GRPCRoute) through the Envoy Gateway                       |
| `httpRoute.hostname`            | string | `""`            | Host of the web UI and REST API (required when enabled)                                                    |
| `httpRoute.additionalHostnames` | list   | `[]`            | Extra hosts of the web route                                                                               |
| `httpRoute.grpcHostname`        | string | `""`            | Host of the OTLP gRPC ingestor (required when enabled)                                                     |
| `httpRoute.gateway.name`        | string | `internal`      | Gateway to attach to (`internal` = VPC only, `external` = public)                                          |
| `httpRoute.gateway.namespace`   | string | `envoy`         | Namespace of the Gateway                                                                                   |
| `httpRoute.wildcardDomain`      | string | `""`            | Domain of the Gateway wildcard certificate; other hosts get their own Certificate and ListenerSet listener |
| `httpRoute.certificate.issuer`  | string | `gcp-issuer`    | Issuer for the certificates of hosts outside the wildcard                                                  |
| `httpRoute.certificate.kind`    | string | `ClusterIssuer` | Issuer kind                                                                                                |

With `httpRoute.enabled` a BackendTrafficPolicy removes the request timeout and sets a 24h idle timeout (long-lived streams),
the gRPC Service port is marked `kubernetes.io/h2c`, and the external-dns annotation of the gRPC Service is dropped (the routes'
hostnames are used). Set `service.grpcType=ClusterIP` if the ingestor is only reached through the Gateway.

### Persistence

| Key                        | Type   | Default           | Description                             |
| -------------------------- | ------ | ----------------- | --------------------------------------- |
| `persistence.enabled`      | bool   | `true`            | Enable PVC for SQLite data              |
| `persistence.size`         | string | `1Gi`             | PVC size                                |
| `persistence.storageClass` | string | `""`              | StorageClass (cluster default if empty) |
| `persistence.accessModes`  | list   | `[ReadWriteOnce]` | PVC access modes                        |

HOSE stores debug session data in an embedded SQLite database. Because SQLite
does not support concurrent writers, `replicaCount` must stay at 1. The PVC is
mounted at `/data` inside the container.

### Application Configuration

These values map directly to HOSE environment variables via a ConfigMap.

| Key                           | Env Var                        | Default         | Description                              |
| ----------------------------- | ------------------------------ | --------------- | ---------------------------------------- |
| `config.grpcListen`           | `HOSE_GRPC_LISTEN`             | `0.0.0.0:4317`  | gRPC OTLP receiver bind address          |
| `config.httpListen`           | `HOSE_HTTP_LISTEN`             | `0.0.0.0:8080`  | HTTP web server bind address             |
| `config.databasePath`         | `HOSE_DATABASE_PATH`           | `/data/hose.db` | SQLite database file path                |
| `config.retentionHours`       | `HOSE_RETENTION_HOURS`         | `24`            | Hours to retain completed debug sessions |
| `config.writeBufferSize`      | `HOSE_WRITE_BUFFER_SIZE`       | `1000`          | Max telemetry records before batch flush |
| `config.writeBufferFlushSecs` | `HOSE_WRITE_BUFFER_FLUSH_SECS` | `5`             | Max seconds between batch flushes        |
| `config.indexerEndpoint`      | `HOSE_INDEXER_ENDPOINT`        | `""`            | Blokli GraphQL endpoint (optional)       |
| `config.rustLog`              | `RUST_LOG`                     | `info`          | Rust log level filter                    |

### Extra Environment

| Key            | Type | Default | Description                               |
| -------------- | ---- | ------- | ----------------------------------------- |
| `extraEnv`     | list | `[]`    | Additional env vars for the container     |
| `extraEnvFrom` | list | `[]`    | Additional envFrom sources (e.g. Secrets) |

### Security

| Key                  | Type   | Default | Description                      |
| -------------------- | ------ | ------- | -------------------------------- |
| `podSecurityContext` | object | `{}`    | Pod-level security context       |
| `securityContext`    | object | `{}`    | Container-level security context |

### Probes

| Key              | Type   | Default                     | Description                   |
| ---------------- | ------ | --------------------------- | ----------------------------- |
| `readinessProbe` | object | HTTP GET `/` on port `http` | Readiness probe configuration |
| `livenessProbe`  | object | TCP socket on port `http`   | Liveness probe configuration  |

### Resources and Scheduling

| Key                     | Type   | Default | Description                                                              |
| ----------------------- | ------ | ------- | ------------------------------------------------------------------------ |
| `resources`             | object | `{}`    | CPU/memory requests and limits                                           |
| `nodeSelector`          | object | `{}`    | Node selector constraints                                                |
| `tolerations`           | list   | `[]`    | Tolerations                                                              |
| `affinity`              | object | `{}`    | Affinity rules                                                           |
| `deploymentAnnotations` | object | `{}`    | Additional Deployment annotations                                        |
| `deploymentLabels`      | object | `{}`    | Additional labels on the Deployment object itself (not the pod template) |
| `podAnnotations`        | object | `{}`    | Additional pod annotations                                               |
| `podLabels`             | object | `{}`    | Additional pod labels                                                    |

### Network Policy

| Key                                              | Type   | Default               | Description                                                                       |
| ------------------------------------------------ | ------ | --------------------- | --------------------------------------------------------------------------------- |
| `networkPolicy.enabled`                          | bool   | `false`               | Create a NetworkPolicy allowing ingress from the opentelemetry collector          |
| (with `httpRoute.enabled`)                       |        |                       | Also allows the Envoy proxy pods of `httpRoute.gateway` on the web and gRPC ports |
| `networkPolicy.ingressOpentelemetry.namespace`   | string | `opentelemetry`       | Namespace the opentelemetry collector runs in                                     |
| `networkPolicy.ingressOpentelemetry.podSelector` | object | see values.yaml       | Pod selector matching the opentelemetry collector                                 |
| `networkPolicy.ingressLoadBalancer.ipBlocks`     | list   | `[{cidr: 0.0.0.0/0}]` | ipBlocks allowed on the gRPC port when `service.grpcType` is `LoadBalancer`       |

When `service.grpcType` is `LoadBalancer` (the default), the NetworkPolicy also allows
ingress on the gRPC port from `networkPolicy.ingressLoadBalancer.ipBlocks` - the ingestor
is meant to receive telemetry from sources outside the cluster
(e.g. `hose-ingrestor.<env>.hoprnet.link`), not just the in-cluster opentelemetry collector.

Each entry is a standard NetworkPolicy [ipBlock](https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-ipblock-selectors):
a `cidr` plus an optional `except` list. The default is fully open; narrow it per
environment, or set `ipBlocks: []` to drop the rule and keep only the collector rule:

```yaml
networkPolicy:
  ingressLoadBalancer:
    ipBlocks:
      - cidr: 203.0.113.0/24
      - cidr: 10.0.0.0/8
        except:
          - 10.10.0.0/16
```

A no-op unless the `hose` namespace has already opted into a NetworkPolicy
deny-all baseline - otherwise ingress is unrestricted regardless of this setting.

## Sending Telemetry

Configure your OTLP collector to forward telemetry to the gRPC endpoint:

```yaml
# In your OpenTelemetry Collector config
exporters:
  otlp/hose:
    endpoint: "hose.default.svc.cluster.local:4317"
    tls:
      insecure: true
```

Replace `hose.default` with your release name and namespace.
