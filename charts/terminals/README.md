# terminals

![Version: 1.2.0](https://img.shields.io/badge/Version-1.2.0-informational?style=flat-square) ![AppVersion: 0.19.4](https://img.shields.io/badge/AppVersion-0.19.4-informational?style=flat-square)

Terminals: Kubernetes operator and orchestrator for per-user Open Terminal instances

**Homepage:** <https://github.com/open-webui/open-terminal>

## Source Code

* <https://github.com/open-webui/helm-charts>
* <https://github.com/open-webui/open-terminal>
* <https://github.com/open-webui/terminals>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| apiKey | string | `""` | API key shared between orchestrator and spawned terminals |
| crd | object | `{"install":true}` | ------------------------------------------------------------------------ |
| crd.install | bool | `true` | Install the Terminal CRD (set false if already installed cluster-wide) |
| enabled | bool | `false` | Enable or disable the terminals subchart |
| existingSecret | string | `""` | Use an existing secret for the API key (key: api-key) |
| fullnameOverride | string | `""` | Override the full name of the chart |
| nameOverride | string | `""` | Override the name of the chart |
| networkPolicy | object | `{"enabled":false,"operator":{"egress":[]},"orchestrator":{"egress":[],"ingress":[]},"terminalPodSelector":{"app.kubernetes.io/managed-by":"terminals","app.kubernetes.io/part-of":"open-terminal"},"terminals":{"egress":[],"ingress":[]}}` | ------------------------------------------------------------------------ |
| networkPolicy.enabled | bool | `false` | Enable NetworkPolicy resources to restrict inter-pod traffic. When enabled, the orchestrator is reachable only from pods in the same namespace and terminal pods can communicate only with the orchestrator. |
| networkPolicy.operator.egress | list | `[]` | Custom egress rules for the operator pod |
| networkPolicy.orchestrator.egress | list | `[]` | Custom egress rules for the orchestrator pod |
| networkPolicy.orchestrator.ingress | list | `[]` | Custom ingress rules for the orchestrator pod |
| networkPolicy.terminalPodSelector | object | `{"app.kubernetes.io/managed-by":"terminals","app.kubernetes.io/part-of":"open-terminal"}` | Label selector matching terminal pods spawned by the operator. Must align with the labels the terminals-operator actually applies. |
| networkPolicy.terminals.egress | list | `[]` | Custom egress rules for terminal pods |
| networkPolicy.terminals.ingress | list | `[]` | Custom ingress rules for terminal pods |
| operator | object | `{"affinity":{},"containerSecurityContext":{},"extraEnvVars":[],"image":{"pullPolicy":"IfNotPresent","repository":"ghcr.io/open-webui/terminals-operator","tag":"0.5.2"},"nodeSelector":{},"podSecurityContext":{},"replicaCount":1,"resources":{"limits":{"cpu":"200m","memory":"256Mi"},"requests":{"cpu":"50m","memory":"64Mi"}},"tolerations":[]}` | ------------------------------------------------------------------------ |
| operator.affinity | object | `{}` | Affinity rules for operator pod assignment |
| operator.containerSecurityContext | object | `{}` | Configure container security context for the operator container |
| operator.extraEnvVars | list | `[]` | Env vars added to the operator deployment. Can be defined as list or map style. |
| operator.nodeSelector | object | `{}` | Node labels for operator pod assignment |
| operator.podSecurityContext | object | `{}` | Configure pod security context for the operator pod ref: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/ |
| operator.tolerations | list | `[]` | Tolerations for operator pod assignment |
| orchestrator | object | `{"affinity":{},"backend":"kubernetes-operator","containerSecurityContext":{},"extraEnvVars":[],"extraVolumeMounts":[],"extraVolumes":[],"idleTimeoutMinutes":30,"image":{"pullPolicy":"IfNotPresent","repository":"ghcr.io/open-webui/terminals","tag":"0.5.2"},"livenessProbe":{"httpGet":{"path":"/health","port":8080},"initialDelaySeconds":5,"periodSeconds":15},"nodeSelector":{},"persistence":{"enabled":true,"existingClaim":"","size":"1Gi","storageClass":""},"podSecurityContext":{},"readinessProbe":{"httpGet":{"path":"/health","port":8080},"initialDelaySeconds":3,"periodSeconds":10},"replicaCount":1,"resources":{"limits":{"cpu":"200m","memory":"256Mi"},"requests":{"cpu":"50m","memory":"128Mi"}},"service":{"containerPort":8080,"port":8080,"type":"ClusterIP"},"terminalImage":"ghcr.io/open-webui/open-terminal:0.19.4","terminalImagePullPolicy":"IfNotPresent","tolerations":[]}` | ------------------------------------------------------------------------ |
| orchestrator.affinity | object | `{}` | Affinity rules for orchestrator pod assignment |
| orchestrator.backend | string | `"kubernetes-operator"` | Backend type: kubernetes-operator, kubernetes, docker, local, static |
| orchestrator.containerSecurityContext | object | `{}` | Configure container security context for the orchestrator container |
| orchestrator.extraEnvVars | list | `[]` | Env vars added to the orchestrator deployment. Can be defined as list or map style. |
| orchestrator.extraVolumeMounts | list | `[]` | Extra volume mounts for the orchestrator container |
| orchestrator.extraVolumes | list | `[]` | Extra volumes for the orchestrator pod |
| orchestrator.idleTimeoutMinutes | int | `30` | Idle timeout in minutes for spawned terminal pods (0 = disabled) |
| orchestrator.livenessProbe | object | `{"httpGet":{"path":"/health","port":8080},"initialDelaySeconds":5,"periodSeconds":15}` | Liveness probe for the orchestrator container. Set to null to disable. |
| orchestrator.nodeSelector | object | `{}` | Node labels for orchestrator pod assignment |
| orchestrator.persistence | object | `{"enabled":true,"existingClaim":"","size":"1Gi","storageClass":""}` | Persist the orchestrator database (SQLite) on a PVC. When disabled, an emptyDir is mounted instead and templates are lost on every orchestrator restart. To use an external database instead, set TERMINALS_DATABASE_URL via extraEnvVars. |
| orchestrator.persistence.existingClaim | string | `""` | Use an existing PVC instead of creating a new one |
| orchestrator.persistence.size | string | `"1Gi"` | PVC size |
| orchestrator.persistence.storageClass | string | `""` | StorageClass for the PVC. Leave empty to use the cluster's default. |
| orchestrator.podSecurityContext | object | `{}` | Configure pod security context for the orchestrator pod ref: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/ |
| orchestrator.readinessProbe | object | `{"httpGet":{"path":"/health","port":8080},"initialDelaySeconds":3,"periodSeconds":10}` | Readiness probe for the orchestrator container. Set to null to disable. |
| orchestrator.resources | object | `{"limits":{"cpu":"200m","memory":"256Mi"},"requests":{"cpu":"50m","memory":"128Mi"}}` | Resource requests/limits for the orchestrator pod itself |
| orchestrator.terminalImage | string | `"ghcr.io/open-webui/open-terminal:0.19.4"` | Default image for spawned terminal pods |
| orchestrator.terminalImagePullPolicy | string | `"IfNotPresent"` | Pull policy for terminal images inside spawned pods |
| orchestrator.tolerations | list | `[]` | Tolerations for orchestrator pod assignment |
| terminalDefaults | object | `{"persistence":{"enabled":true,"size":"1Gi","storageClass":""}}` | ------------------------------------------------------------------------ Applied by the orchestrator when creating Terminals (TERMINALS_KUBERNETES_STORAGE_SIZE / _STORAGE_CLASS). |
| terminalDefaults.persistence.enabled | bool | `true` | Enable a PVC for each terminal by default (false = ephemeral) |
| terminalDefaults.persistence.size | string | `"1Gi"` | Default PVC size for each terminal |
| terminalDefaults.persistence.storageClass | string | `""` | StorageClass for the terminal PVC. Leave empty to use the cluster's default StorageClass. Set to a name (e.g. "gp3") to pin a class. |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
