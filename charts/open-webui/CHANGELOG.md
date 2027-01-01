
# Changelog

All notable changes to the Open WebUI Helm chart will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v20.2.1]

### Fixed

- Skip the default `TERMINALS_API_KEY` and `TERMINAL_SERVER_CONNECTIONS` env vars
  when the user defines their own with the same name via `extraEnvVars` or
  `commonEnvVars`. Previously both were injected, producing duplicate env var
  names that failed `kubectl`/server-side apply with
  `duplicate entries for key [name="TERMINAL_SERVER_CONNECTIONS"]`
  ([#427](https://github.com/open-webui/helm-charts/issues/427)).
- Skip the default `WEBUI_URL` env var when the user defines their own via
  `commonEnvVars` (only `extraEnvVars` was checked before), avoiding the same
  duplicate env var name failure.

## [v20.2.0]

### Added

- Default `livenessProbe` (`/health`), `readinessProbe` and `startupProbe` (both `/ready`) for the Open WebUI container; previously no probes were defined (all `{}`). `/health` is a bare status check ([code](https://github.com/open-webui/open-webui/blob/v0.14.3/backend/open_webui/main.py#L3233-L3236)), while `/ready` ([code](https://github.com/open-webui/open-webui/blob/v0.14.3/backend/open_webui/main.py#L3238-L3277)) additionally gates on startup completion and live database/Redis pings. Set a probe to `null` (e.g. `--set readinessProbe=null`) to disable it.

## [v20.1.0]

### Added
- Allow `extraInitContainers` to be defined as a string
- Allow templating in `extraInitContainers` and `podAnnotations`
- Allow not setting `replicas`

## [v20.0.0]

### Removed
- Removed the Pipelines subchart from the chart. A default install no longer
  deploys Pipelines. If you still need Pipelines, install the
  [`pipelines` chart](https://github.com/open-webui/helm-charts/tree/main/charts/pipelines)
  separately and point Open WebUI at it via `openaiBaseApiUrl` / `openaiBaseApiUrls`.

### ⚠ BREAKING CHANGES
- The `pipelines.*` values and the bundled Pipelines subchart are gone. Remove
  `pipelines.*` keys from your values and uninstall the released Pipelines
  subchart resources if you had `pipelines.enabled: true`.

## [v19.3.0]

### Changed
- Updated chart appVersion to v0.14.3.

## [v19.2.0]

### Changed
- Updated chart appVersion to v0.14.2.

## [v19.1.0]

### Changed
- Updated chart appVersion to v0.14.1.

## [v19.0.0]

### Changed
- Updated chart appVersion to v0.14.0.

### ⚠ BREAKING CHANGES
- Open WebUI v0.14.0 is a major (0.x) release and may include breaking
  migrations. Review the upstream release notes before upgrading:
  https://github.com/open-webui/open-webui/releases/tag/v0.14.0

## [v18.5.0]

### Changed
- Updated chart appVersion to v0.13.5.

## [v18.4.0]

### Changed
- Updated chart appVersion to v0.13.4.

## [v18.3.0]

### Changed
- Updated chart appVersion to v0.13.3.

## [v18.2.0]

### Changed
- Updated chart appVersion to v0.13.2.

## [v18.1.0]

### Changed
- Updated chart appVersion to v0.13.1.

## [v18.0.0]

### Changed
- Updated chart appVersion to v0.13.0.

### ⚠ BREAKING CHANGES
- Open WebUI v0.13.0 is a major (0.x) release and may include breaking
  migrations. Review the upstream release notes before upgrading:
  https://github.com/open-webui/open-webui/releases/tag/v0.13.0

## [v17.5.0]

### Changed
- Updated chart appVersion to v0.12.5.

## [v17.4.0]

### Changed
- Updated chart appVersion to v0.12.4.

## [v17.3.0]

### Changed
- Updated chart appVersion to v0.12.3.

## [v17.2.0]

### Changed
- Updated chart appVersion to v0.12.2.

## [v17.1.0]

### Changed
- Updated chart appVersion to v0.12.1.

## [v17.0.0]

### Changed
- Updated chart appVersion to v0.12.0.

### ⚠ BREAKING CHANGES
- Open WebUI v0.12.0 is a major (0.x) release and may include breaking
  migrations. Review the upstream release notes before upgrading:
  https://github.com/open-webui/open-webui/releases/tag/v0.12.0

## [v16.6.0]

### Changed
- Updated chart appVersion to v0.11.4.

## [v16.5.0]

### Changed
- Bumped subchart dependency versions: `ollama` 1.70.0 → 1.79.0, `pipelines` 0.12.0 → 0.12.2, `terminals` 0.5.0 → 0.7.0.

## [v16.4.0]

### Added
- `route.timeouts` exposes the HTTPRoute `timeouts` field (`request`/`backendRequest`). (#421)

## [v16.3.4]

### Fixed
- `extraResources` entries are now rendered without trimming the leading newline after the `---` document separator, which caused `helm lint -f values.yaml` to fail with `unable to parse YAML: invalid Yaml document separator` for both structured (YAML object) and raw-string entries. `helm template` was unaffected.

## [v16.3.3]

### Added
- `WEBUI_URL` is now automatically derived from `route.hostnames` when using a Gateway API route (`route.enabled: true`), the same way it already is from `ingress.host`. It no longer needs to be set manually via `extraEnvVars` in this case.

## [v16.3.2]

### Added
- Documented `pipelines.resources` in `values.yaml`/README — this field is already passed through to the Pipelines subchart but was previously undocumented, so it was easy to miss when right-sizing the Pipelines container.

## [v16.3.1]

### Fixed
- The `PersistentVolumeClaim` created when `persistence.enabled` is `true` now carries the full set of common chart labels (`helm.sh/chart`, `app.kubernetes.io/version`, `app.kubernetes.io/managed-by`, `app.kubernetes.io/name`) instead of only the selector labels, making it consistent with every other resource in the chart.

## [v16.3.0]

### Changed
- Updated chart appVersion to v0.11.3.

## [v16.2.0]

### Changed
- Updated chart appVersion to v0.11.2.

## [v16.1.0]

### Changed
- Updated chart appVersion to v0.11.1.

## [v16.0.0]

### Changed
- Updated chart appVersion to v0.11.0.
- Updated Ollama subchart version to v1.70.0.

## [v15.2.0]

### Changed
- Updated chart appVersion to v0.10.2.
- Updated Ollama subchart version to v1.65.0.

## [v15.1.0]

### Changed
Updated chart appVersion to v0.10.1.

## [v15.0.0]

### Changed
Updated chart appVersion to v0.10.0.

## [v14.11.0]

### Added

- Add `service.appProtocol` value to set the [`appProtocol`](https://kubernetes.io/docs/concepts/services-networking/service/#application-protocol) on the Service's `http` port (e.g. `kubernetes.io/ws` for WebSocket), so load balancers and ingress controllers that key off `appProtocol` can route Open WebUI's WebSocket traffic correctly. Defaults to `""` (unset), preserving existing behavior.

## [v14.10.0]

### Changed

- `extraResources` entries are now rendered through Helm's `tpl`, so you can reference release metadata and values inside them (e.g. `namespace: "{{ .Release.Namespace }}"`) and pass raw-string entries in addition to structured objects. This aligns `extraResources` with the rest of the chart, where user-supplied blocks are already templated. Existing entries that contain literal `{{`/`}}` (e.g. Prometheus alert rules, Grafana dashboards) must now be escaped, for example `{{ "{{" }}`.

## [v14.9.0]

### Fixed

- Allow enabling websockets without Redis. Previously, setting `websocket.enabled: true` always injected `WEBSOCKET_MANAGER` (defaulting an empty value to `redis`) along with `REDIS_URL` and `WEBSOCKET_REDIS_URL`, even when `websocket.redis.enabled: false`, so the in-memory websocket manager could not be used. Now `WEBSOCKET_MANAGER` is only set when `websocket.manager` is non-empty, and `REDIS_URL`/`WEBSOCKET_REDIS_URL` are only set when `websocket.manager` is `redis`. Set `websocket.manager: ""` (and `websocket.redis.enabled: false`) to run Open WebUI's built-in in-memory manager with no Redis. The default behaviour is unchanged.

## [v14.8.0]

### Changed
Updated chart appVersion to v0.9.6.

### Fixed
Updated `terminals` subchart dependency to `>=0.4.0` after a failed release on the last attempt. The Open WebUI chart was mistakenly updated to use the `v0.4.0` sub-chart version before it had released, which led to release failures for both charts.

## [v14.7.0]

### Changed

- Bump `terminals` subchart dependency to `>=0.4.0`, which fixes Terminal PVC provisioning on managed Kubernetes (AWS EKS, GKE, AKS) and exposes new `terminalDefaults.persistence.{enabled,size,storageClass}` values ([#392](https://github.com/open-webui/helm-charts/issues/392))

## [v14.6.0]

### Added

- Add `route.backendRef.group`, `route.backendRef.kind`, and `route.backendRef.weight` values to configure the Route's default backend reference (e.g. set `kind: ServiceImport` with `group: multicluster.x-k8s.io` for Multi-Cluster Services routing, or adjust `weight` for weighted traffic distribution alongside `route.additionalRules`)

### Fixed

- Render `group`, `kind`, and `weight` on Route `backendRefs` so the templated manifest matches the in-cluster resource after the Kubernetes API server applies defaults

## [v14.5.0]

### Changed
Updated chart appVersion to v0.9.5.

## [v14.4.0]

### Changed
Updated chart appVersion to v0.9.4.

## [v14.3.0]

### Changed
- Updated chart appVersion to v0.9.3.
- Updated Ollama subchart to v1.56.0.
- Updated minimum Terminals chart version to v0.3.0.

## [v14.2.0]

### Changed
Updated chart appVersion to v0.9.2, updated Ollama subchart version.

## [v14.1.0]

### Changed
Updated chart appVersion to v0.9.1.

## [v14.0.0]

### Changed
Updated chart appVersion to v0.9.0.

## [v13.3.1]

### Fixed

- Explicitly set `ENABLE_WEBSOCKET_SUPPORT` to `False` when `websocket.enabled: false`, fixing websocket errors caused by the app defaulting to `True` when the env var was absent

## [v13.3.0]

### Added

- Add `openaiApiKeyExistingSecret`/`openaiApiKeyExistingSecretKey` and `openaiApiKeysExistingSecret`/`openaiApiKeysExistingSecretKey` values to allow sourcing `OPENAI_API_KEY` and `OPENAI_API_KEYS` from a Kubernetes Secret instead of plaintext values

## [v13.2.1]

### Fixed

- Fix `openaiBaseApiUrls` and `openaiApiKeys` being ignored when `pipelines.enabled: false`, causing missing `OPENAI_API_BASE_URLS` and `OPENAI_API_KEYS` environment variables

## [v13.2.0]

### Added

- Add `websocket.existingSecret` and `websocket.existingSecretKey` values to allow sourcing `REDIS_URL` and `WEBSOCKET_REDIS_URL` from a Kubernetes Secret instead of a plaintext value

## [v13.1.2]

### Fixed

- Fix Route parentRefs forcing `sectionName: http` when no sectionName is specified, preventing routes from binding to all listeners
- Fix Route httpsRedirect hardcoding `sectionName: https` on the main route, ignoring user-specified sectionName

### Added

- Add `route.redirect.parentRefs` option to independently configure parentRefs on the HTTP-to-HTTPS redirect route

## [v13.1.1]

### Fixed

- Fix Tika service URL ignoring nameOverride/fullnameOverride (use release-based naming)
- Fix Ollama service URL incorrectly using parent chart name instead of release-based naming

### Note
- `TIKA_SERVER_URL` and `OLLAMA_BASE_URLS` are PersistentConfig variables in Open WebUI. If your existing deployment had the wrong URL persisted in the database, upgrading the chart alone will not fix it. You must also update the URL via the Admin Panel, or set `RESET_CONFIG_ON_START=true` for one restart, or temporarily set `ENABLE_PERSISTENT_CONFIG=False`.

## [v13.1.0]

### Added

- Add persistence.labels
- Allow PVC values to be templated
- Support tpl usage for Ingress labels and host and additionalHosts

## [v13.0.1]

### Changed
- Updated minimal Terminals chart version to v0.2.0, which includes an AppVersion fix

## [v13.0.0]

### Added
- **Terminals subchart integration** — Add `terminals` as a conditional dependency (`terminals.enabled: true` to activate)
- `terminals.serviceEndpoint` and `open-webui.terminals.secretName` template helpers for service discovery and secret resolution
- `TERMINAL_SERVER_CONNECTIONS` env var injection when terminals are enabled, with API key sourced from Kubernetes Secret via `secretKeyRef`

### Changed
- Ingress `host` field is now conditional, allowing ALB/NLB usage without a custom domain

### Fixed
- Terminals subchart image names corrected (`terminals-operator`, `terminals`)

## [v12.13.0]

### Changed
Updated chart appVersion to v0.8.12.

## [v12.12.0]

### Changed
Update many values to support templated values.
Allow using existing secret for OAuth ClientID and existing configmap for OAuth Provider URL

## [v12.11.0]

### Changed
Updated chart appVersion to v0.8.11. Updated Ollama and Pipelines dependencies to latest versions.

## [v12.10.0]

### Changed
Updated chart appVersion to v0.8.10.

## [v12.9.0]

### Changed
Updated chart appVersion to v0.8.9.

## [v12.8.1]

### Changed
Updated helm dependencies (ollama 1.42.0 → 1.48.0).

## [v12.8.0]

### Changed
Updated chart appVersion to v0.8.8.

## [v12.7.0]

### Changed
Updated chart appVersion to v0.8.7.

## [v12.6.0]

### Changed
Updated chart appVersion to v0.8.6.

## [v12.5.0]

### Changed
Updated chart appVersion to v0.8.5.

## [v12.4.0]

### Changed
Updated chart appVersion to v0.8.4.

## [v12.3.0]

### Changed
Updated chart appVersion to v0.8.3.

## [v12.2.0]

### Changed
Updated chart appVersion to v0.8.2.

## [v12.1.1]

### Fixed
Fixed service account name handling to prevent unwanted suffix appending when using custom service account names. The `-sa` suffix is now only applied to auto-generated names, not user-provided names.

## [v12.1.0]

### Changed
Updated chart appVersion to v0.8.1.

## [v12.0.1]

### Fixed

#### Pipelines Subchart Resource Name Collision

Fixed a critical bug where the Pipelines subchart would create resources with names that collided with the parent Open WebUI chart when the release name was "open-webui".

**What was fixed:**
- Pipelines subchart now includes proper `pipelines.fullname` helper that generates unique resource names
- Pipelines subchart now supports `fullnameOverride` and `nameOverride` values
- Parent chart's `pipelines.serviceEndpoint` helper now correctly generates Pipelines service URLs using the subchart's naming logic

**Impact:**
- **New installations**: No action required. Pipelines resources will be named correctly (e.g., "open-webui-pipelines").
- **Existing deployments**: If you have Pipelines enabled, upgrade may cause Pipelines resources to be recreated with new names.

## [v12.0.0]

### Changed - BREAKING CHANGES

#### Standard Helm Naming Conventions

**⚠️ This is a breaking change that requires action when upgrading from chart version < 12.0.0**

The chart now follows standard Helm naming conventions to align with best practices used in major open-source Helm charts.

**What changed:**
- `fullnameOverride` now defaults to `""` (empty string) instead of `"open-webui"`
- `ollama.fullnameOverride` now defaults to `""` (empty string) instead of `"open-webui-ollama"`
- `pipelines.fullnameOverride` added and defaults to `""` (empty string)
- `websocket.url` now defaults to `""` (empty string, auto-generated) instead of `"redis://open-webui-redis:6379/0"`
- Resource names are now dynamically generated based on release name and chart name
- Removed redundant `websocket.redis.name` configuration value
- `serviceAccount.name` now defaults to `""` (empty string)

**Impact:**
- **New installations**: No action required. Resources will be named using standard Helm patterns.
- **Existing deployments upgrading**: You **MUST** set `fullnameOverride: "open-webui"` to maintain existing resource names.

**Migration guide for existing deployments:**

To upgrade safely without recreating resources:

```yaml
# In your values.yaml or via --set flags
fullnameOverride: "open-webui"
ollama:
  fullnameOverride: "open-webui-ollama"
pipelines:
  fullnameOverride: "open-webui-pipelines"
websocket:
  url: "redis://open-webui-redis:6379/0"
```

Or via command line:
```bash
helm upgrade open-webui open-webui/open-webui \
  --set fullnameOverride="open-webui" \
  --set ollama.fullnameOverride="open-webui-ollama" \
  --set pipelines.fullnameOverride="open-webui-pipelines" \
  --set websocket.url="redis://open-webui-redis:6379/0"
```

Without this override, Helm will create new resources with different names, leaving your existing StatefulSet, PVC, and Services orphaned.

**Benefits of this change:**
- Aligns with Helm community standards
- Enables easier multi-instance deployments in the same namespace
- Provides more predictable and flexible resource naming
- Simplifies chart maintenance and understanding for users familiar with Helm conventions

**Examples of new naming behavior:**

| Release Name     | Chart Name   | Result (with empty fullnameOverride)    |
| ---------------- | ------------ | --------------------------------------- |
| `open-webui`     | `open-webui` | Resources named `open-webui`            |
| `open-webui-dev` | `open-webui` | Resources named `open-webui-dev`        |
| `production`     | `open-webui` | Resources named `production-open-webui` |
| `my-chat`        | `open-webui` | Resources named `my-chat-open-webui`    |

### Changed

- **`ollama.fullnameOverride`** default value changed from `"open-webui-ollama"` to `""` for dynamic naming
- **`websocket.url`** default value changed from `"redis://open-webui-redis:6379/0"` to `""` for auto-generation

### Added

- **`pipelines.fullnameOverride`** configuration value for customizing Pipelines subchart naming (defaults to `""`)
- **`websocket.redis.url`** helper template for dynamically generating Redis URLs
- **`ollamaLocalUrl`** and **`pipelines.serviceEndpoint`** helpers now support dynamic naming

### Removed

- **`websocket.redis.name`** configuration value (was unused and redundant with fullname helper)

### Documentation

- Added comprehensive "Resource Naming" section to README explaining naming behavior
- Added detailed upgrade instructions for users on older chart versions
- Improved inline documentation in values.yaml for naming-related parameters

---

Previous releases did not maintain a changelog. This changelog starts from version 12.0.0.
