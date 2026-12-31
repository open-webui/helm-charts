# Changelog

All notable changes to the Terminals Helm chart will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.2.0]

### Fixed

- Mount an `emptyDir` at `/app/data` when `orchestrator.persistence.enabled` is
  false, so the orchestrator starts on restricted clusters with a read-only
  root filesystem (e.g. OpenShift)
  ([#460](https://github.com/open-webui/helm-charts/issues/460)). Previously no
  volume was mounted and the orchestrator crashed on startup. The mounted
  directory is ephemeral; enable `orchestrator.persistence` to keep data.

## [v1.1.0]

### Added

- `orchestrator.persistence` values (`enabled` by default, `existingClaim`, `size`,
  `storageClass`) to keep the orchestrator's SQLite database on a PVC. Previously
  every orchestrator restart lost all templates
  ([#456](https://github.com/open-webui/helm-charts/issues/456)). The database URL
  is set to the mounted volume and the deployment uses `strategy: Recreate`
  (the PVC is `ReadWriteOnce`). Upgrading from v1.0.0 creates the PVC on the
  next `helm upgrade`.
- `orchestrator.extraVolumes` and `orchestrator.extraVolumeMounts` for mounting
  additional volumes into the orchestrator pod.

## [v1.0.0]

### Breaking Changes

This release aligns the chart with the current Terminals release (`v0.5.2`) and
pins all image versions instead of tracking `:latest`.

- **Pinned image versions.** The operator (`ghcr.io/open-webui/terminals-operator`)
  and orchestrator (`ghcr.io/open-webui/terminals`) now default to `0.5.2` and the
  terminal image (`ghcr.io/open-webui/open-terminal`) to `0.19.4`. Previously all
  three tracked `:latest`. Requires Open WebUI `0.13.4` or later.
- **Terminal CRD updated to the operator's v0.5.2 schema.** `spec.templateId`
  (required) replaces `spec.userId`, and `spec.imagePullPolicy` is new
  ([#442](https://github.com/open-webui/helm-charts/issues/442)). The CRD also now
  declares `contextId`, `env`, `podTemplate`, `restricted`, `podSecurityContext` and
  `containerSecurityContext`, which the API server previously pruned from Terminal
  resources without an error. Existing Terminal resources must be deleted before
  upgrading; terminal workspaces are ephemeral by default and PVCs are retained.
- **`terminalDefaults.persistence.*` no longer patches the CRD.** They are passed
  to the orchestrator as `TERMINALS_KUBERNETES_STORAGE_SIZE` /
  `TERMINALS_KUBERNETES_STORAGE_CLASS` instead. Setting
  `terminalDefaults.persistence.enabled: false` now makes the orchestrator create
  ephemeral terminals by default.
- **`orchestrator.terminalImagePullPolicy` now sets `TERMINALS_IMAGE_PULL_POLICY`.**
  The previous `TERMINALS_KUBERNETES_IMAGE_PULL_POLICY` setting no longer exists
  upstream; the new variable applies to every backend.

### Upgrade notes

Upstream Terminals `0.4.0` changed its database schema, storage paths and terminal
selection model and does not migrate automatically. An in-place chart upgrade is
only safe for fresh installations; existing deployments should create a new
installation (new namespace and database is simplest), migrate templates and
workspaces following [upstream's 0.4.0 migration guide](https://github.com/open-webui/terminals/blob/main/CHANGELOG.md#moving-to-040-manually),
and then switch traffic. Delete any remaining Terminal resources
(`kubectl delete terminals --all -n <namespace>`) before upgrading the chart so the
CRD schema change applies cleanly.

## [v0.7.1]

### Fixed
- Default `networkPolicy.terminalPodSelector` now matches the labels terminal pods
  actually get (`app.kubernetes.io/managed-by: terminals` and
  `app.kubernetes.io/part-of: open-terminal`). The previous default
  (`app.kubernetes.io/component: terminal`) is never set by the operator or the
  orchestrator, so with `networkPolicy.enabled: true` the terminal policy selected
  no pods ([#454](https://github.com/open-webui/helm-charts/issues/454)).

## [v0.7.0]

### Added
- `orchestrator.readinessProbe` and `orchestrator.livenessProbe` values to configure
  (or disable, via `null`) the orchestrator's health probes. Previously these were
  hardcoded and too aggressive for slower nodes such as Raspberry Pi, causing the
  orchestrator to be repeatedly killed ([#415](https://github.com/open-webui/helm-charts/issues/415)).

## [v0.6.0]

### Added
- `operator.extraEnvVars` and `orchestrator.extraEnvVars` values to inject additional
  environment variables into the operator and orchestrator deployments. Both list
  style (`- name:` / `value:`, which also supports `valueFrom`) and map style
  (`KEY: value`) are accepted, and string values are rendered through `tpl`
  ([#423](https://github.com/open-webui/helm-charts/issues/423)).
- `operator.nodeSelector`, `operator.affinity`, `operator.tolerations` and the
  matching `orchestrator.*` values to control scheduling of the operator and
  orchestrator pods ([#425](https://github.com/open-webui/helm-charts/issues/425)).

## [v0.5.0]

### Added
- `operator.podSecurityContext` and `operator.containerSecurityContext` values to
  harden the operator pod ([#404](https://github.com/open-webui/helm-charts/issues/404)).
- `orchestrator.podSecurityContext` and `orchestrator.containerSecurityContext` values
  to harden the orchestrator pod ([#404](https://github.com/open-webui/helm-charts/issues/404)).
- `networkPolicy.enabled` toggle plus per-component ingress/egress configuration.
  When enabled, three NetworkPolicy resources are created:
  - **operator** – deny all ingress; egress to Kubernetes API server and DNS only.
  - **orchestrator** – ingress from same namespace; egress to terminal pods, API server, and DNS.
  - **terminals** – ingress from orchestrator only; egress to orchestrator and DNS only.
  Set `networkPolicy.terminals.egress: [{}]` to permit unrestricted outbound access
  from terminal pods.

## [v0.4.0]

### Fixed
- Terminal CRD no longer hardcodes an empty `storageClass` default, which broke
  PVC provisioning on managed Kubernetes (AWS EKS, GKE, AKS) where the cluster's
  default StorageClass should be used. When `terminalDefaults.persistence.storageClass`
  is unset (the chart default), the field is omitted from the CRD entirely so
  PVCs fall through to the cluster default ([#392](https://github.com/open-webui/helm-charts/issues/392)).

### Added
- `terminalDefaults.persistence.{enabled,size,storageClass}` values to configure
  the persistence defaults baked into the Terminal CRD.

## [v0.3.0]

### Changed
Updated Terminals chart AppVersion to `v0.0.3`, the latest release with bug fixes.

## [v0.2.0]

### Fixed
Updated the Terminals chart AppVersion to `v0.0.1`, which is the first versioned release.

## [v0.1.0]

### Added
- Initial release of the Terminals subchart
- CRD for `Terminal` custom resource (`terminals.openwebui.com`)
- Operator deployment (Kopf controller that watches Terminal CRs)
- Orchestrator deployment (FastAPI service that proxies and provisions terminals)
- RBAC resources for operator and orchestrator
- API key Secret with auto-generation support
- Configurable idle timeout, terminal image, and resource limits
- Support for `kubernetes-operator`, `kubernetes`, `docker`, `local`, and `static` backends
