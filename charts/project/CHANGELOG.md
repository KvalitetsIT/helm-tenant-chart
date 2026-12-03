# Changelog — project

All notable changes to the project chart are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

## [4.3.0] - 2026-12-03

### Added
- `waypoint.excludeFromQuota` (default `true`) - leaves the waypoint out of the project's quota, so it holds only the tenant's own pods. Skips pods with the `istio-waypoint` PriorityClass, which the istio component gives every waypoint. `resourceQuota.spec.hard` is split into `resource-quota` (pod resources, scoped to skip the class) and `storage-quota` (`requests.storage` and other non-pod resources), since a quota with a PriorityClass scope only accepts pod resources. Tenant values stay the same, and existing quotas are updated in place. Only for projects with `waypoint.enabled`. On a cluster without the class, every pod counts as before.
- CI: `ci/waypoint-in-quota-values.yaml` covers the single quota when it is turned off.

## [4.2.0] - 2026-11-27

### Changed
- `resourceQuota.spec.hard."limits.cpu"` is now optional. Leave it out so pods can run without a CPU limit and use spare CPU on the node. If it is set, Kubernetes rejects containers without a CPU limit, so they must set one or get it from `limitRange`. `limits.memory` and `requests.storage` are still required.
- CI: `ci/no-cpu-limit-values.yaml` covers a quota without `limits.cpu`.

## [4.1.0] - 2026-11-11

### Added
- `roleBindings` - binds ClusterRoles to the `appProject.roles` groups in the project namespace, so developers can use kubectl and k9s. One RoleBinding per ClusterRole, named after the ClusterRole. Off by default.
- `extraRoles` - extra Role and RoleBinding for a single project on top of `roleBindings`, bound to the groups of an `appProject.roles` entry. Off by default.

## [4.0.0] - 2026-10-20

### Added
- `auditlog.schema` - nested fields via `properties` on `type: object`, with the same options as top-level fields, to any depth.
- `auditlog.schema` - `pattern` (regex), `minLength` and `maxLength` for strings.
- `auditlog.schema` - `type: number`, `type: integer` (with `enum`, `minimum`, `maximum`) and `type: boolean`.

### Deprecated
- `auditlog.schema.<field>.requiredKeys` - still works, but use `properties` with `required: true` instead.

### Changed
- **Breaking:** `auditlog.schema` - unknown types, formats and options, field names outside `[A-Za-z0-9_-]` and invalid regex patterns now fail the render. Previously they were ignored or produced a config Vector rejected.
- **Breaking:** `auditlog.schema` - optional fields that are present are now type-checked, so events that passed before can now be rejected. An optional field set to `null` is treated as absent. Previously an optional object or enum field set to `null` was rejected.
- `vector-audit-rules` ConfigMap - pod metadata is now read with VRL `get_env_var("VAR") ?? "unknown"` instead of `${VAR:-unknown}` config interpolation. Vector 0.57+ disables `${VAR}` interpolation by default, and the kitapp audit sidecar does not re-enable it. Works on Vector 0.55 too, so roll this out before upgrading the kitapp sidecar. Tenants overriding the ConfigMap with their own `${VAR}` references must switch to `get_env_var` before upgrading kitapp, otherwise the literal `${VAR}` text ends up in events.
- `auditlog.config.aggregatorAddress` now defaults to `http://vector-audit-aggregator.logging.svc.cluster.local:6000`. Vector 0.59 warns that a scheme-less `vector` sink address will default to `https` instead of `http` in a future release ([vectordotdev/vector#26224](https://github.com/vectordotdev/vector/pull/26224)). Overrides without a scheme should add `http://`.
- Notes for tenants overriding the `vector-audit-rules` ConfigMap ahead of the kitapp Vector 0.59 upgrade:
  - Sink templates using `{{ field }}` (object keys, file paths, HTTP headers, topics, table names) need a static prefix, e.g. `logs-{{ field }}`. Fully dynamic templates are rejected at startup ([0.57 upgrade guide](https://vector.dev/highlights/2026-07-14-0-57-0-upgrade-guide/#template-confinement)).
  - Removed syntax: source `type: http` (use `http_server`), `encoding` on `http_server` (use `decoding` and `framing`), and boolean `compression` on the `vector` sink (use `"gzip"` or `"none"`). See the [0.58](https://vector.dev/highlights/2026-08-26-0-58-0-upgrade-guide/) and [0.59](https://vector.dev/highlights/2026-10-05-0-59-0-upgrade-guide/) upgrade guides.

### Fixed
- `auditlog.schema` - enum values containing `<`, `>`, `&`, `"` or `{{` no longer produce invalid VRL.
- `auditlog.schema` - a required string field sent as another type is now rejected with `invalid: <field> must be a string` instead of a VRL runtime error.

## [3.1.0] - 2026-08-12

### Added
- `global.*` values (`tenantName`, `tenantNamespace`, `projectName`, `projectNamespace`): documented Helm globals injected by the tenant chart per project and shared with the `templates` subchart, so `templates.*` resources can reference tenant/project identity and namespaces via `tpl` (e.g. `{{ .Values.global.tenantNamespace }}`). No effect on the project chart's own resources; set manually only for a standalone install.
- `namespace.name` — optional override for the project namespace name. Defaults to `<tenantName>-<projectName>` when unset, preserving existing behaviour. Use this to decouple the physical namespace from the default naming convention, e.g. set to `acme` instead of `acme-acme`. The value is validated against DNS-1123 label rules.
- `namespace.name` is now validated against the injected admin namespace at render time, preventing a project namespace from colliding with the tenant admin namespace. This catches conflicts for ApplicationSet-managed projects at ArgoCD sync time.

## [3.0.2] - 2026-07-16

### Added
- `appProject.clusterResourceWhitelist` — opt-in cluster-scoped resource access for per-project AppProjects. Empty by default (no cluster-scoped resources allowed). Configure via `projectDefaults.appProject.clusterResourceWhitelist` or per project via `projects.<name>.appProject.clusterResourceWhitelist`. Not controllable by tenants via the self-service ApplicationSet flow.

## [3.0.1] - 2026-06-23

### Changed
- `application.syncPolicy` (the `<project>-apps` app-of-apps) - auto-sync now defaults to off (`automated.enabled: false`). The app-of-apps is a durable break-glass: an operator can override or pause a child app in the UI and a later commit to the apps repo will not auto-revert it. The trade-off is that adding, removing or changing child apps requires a manual sync of the app-of-apps. `automated.enabled` is still declared (not omitted) so toggling auto-sync in the UI shows as drift on the parent. Removed the now-inert `automated.prune` and `automated.selfHeal` fields (they only apply to automated syncs, which are off); `syncOptions: [PruneLast=true]` is kept and still orders prunes last on a manual sync. On ArgoCD < 3.1 remove the whole `automated` block instead, since omitting only `enabled` would leave auto-sync on.

## [3.0.0] - 2026-06-22

### Changed
- `application.syncPolicy` (the `<project>-apps` app-of-apps) - now defaults to `selfHeal: false` with `syncOptions: [PruneLast=true]`, and declares `automated.enabled: true` explicitly. `selfHeal: false` is a deliberate break-glass: an operator can pause or override a child app in the UI without the app-of-apps reverting it. `PruneLast` removes leaf apps only after the rest of the sync succeeds. Declaring `automated.enabled` means turning auto-sync off in the UI shows as drift instead of being silently ignored. Requires ArgoCD 3.1+ for `automated.enabled`.
- Project `Namespace` - added `argocd.argoproj.io/sync-options: Prune=false` so ArgoCD never prunes the namespace (its deletion would cascade to every workload and PVC inside), even when the `<project>-project` Application otherwise allows pruning. The existing `helm.sh/resource-policy: keep` only governs `helm uninstall`, not ArgoCD pruning.

## [2.2.0] - 2026-06-18

### Added
- `kyvernoPolicyExceptions` values schema — documents the per-project `PolicyException` configuration consumed by the tenant chart. The project chart itself does not render PolicyException resources; they are rendered by the tenant chart so they can be created in the `kyverno` namespace.

### Changed
- `appProject.namespaceResourceBlacklist` — `policies.kyverno.io/PolicyException` and `kyverno.io/PolicyException` are now blacklisted by default, preventing tenants from creating or managing Kyverno policy exceptions directly in their project namespaces.
- `appProject.namespaceResourceBlacklist` — `GrafanaInstance`, `GrafanaOrg`, and `GrafanaOrgDatasource` from `grafana-org-operator.kubitus-project.gitlab.io` are now blacklisted by default. Tenants can only deploy `GrafanaOrgDashboard` resources from the Grafana org operator into their project namespaces.
- `appProject.namespaceResourceBlacklist` — all `keycloak.hostzero.com` resource kinds except `KeycloakClient` are now blacklisted by default. Tenants can only deploy `KeycloakClient` resources from the Keycloak operator into their project namespaces.
- `auditlog.tenantName` value added — allows the tenant chart to inject the tenant name via `projectDefaults.auditlog.tenantName`, falling back to the top-level `tenantName` if not set.
- Removed `pod_ip` from the Vector sidecar VRL — it was never used as a Loki label and is not forwarded to the aggregator.

## [2.1.2] - 2026-06-01

### Fixed
- Audit egress `NetworkPolicy` selector updated from `name: vector` to `name: vector-audit` to match the renamed Vector aggregator.

## [2.1.1] - 2026-05-29

### Added
- `NetworkPolicy` `allow-audit-egress-to-aggregator` — rendered when `auditlog.enabled: true`. Allows egress from pods with `audit.kitkube.dk/vector-sidecar: "true"` to the Vector aggregator (`component: Aggregator`) in the `logging` namespace on the configured aggregator port.

## [2.1.0] - 2026-05-29

### Added
- `auditlog` — optional audit log ConfigMap support. When `auditlog.enabled: true`, renders a `vector-audit-rules` ConfigMap in the project namespace containing a complete Vector pipeline config (HTTP source, validation VRL, kubernetes enrichment, aggregator sink). Consumed by the `kitapp` chart's Vector sidecar via `--watch-config`. Schema is fully declarative — supports `required`, `enum`, `format` (email/uuid), and `requiredKeys` constraints per field. Override entirely per project; no merging.

## [2.0.0] - 2026-05-28

### Breaking Changes
- `waypoint.enabled` defaults to `true`. Upgrading from 1.x will deploy Istio Waypoint resources into **all** project namespaces automatically. Requires Istio ambient mesh to be installed in the cluster. Disable globally via `projectDefaults.waypoint.enabled: false` in the tenant chart, or per project via `projects.<name>.waypoint.enabled: false`.
- Default network policies have moved from `templates.networkPolicies` / `templates.ciliumNetworkPolicies` to the new `defaultNetworkPolicies` bundle. Existing overrides under `templates.networkPolicies.default-deny`, `templates.networkPolicies.allow-within-namespace`, and `templates.ciliumNetworkPolicies.allow-kube-dns` must be migrated to `defaultNetworkPolicies.networkPolicies.*` and `defaultNetworkPolicies.ciliumNetworkPolicies.*`. The `templates` subchart is now for user-defined extra resources only.

### Added
- `waypoint.enabled` (default: `true`) — deploys Istio Waypoint ambient-mesh resources into each project namespace:
  - `ConfigMap` `waypoint-options` — topology spread constraints, HPA (min 2 / max 5), and PDB (minAvailable 1) for the waypoint pods
  - `Gateway` `waypoint` — Istio waypoint gateway (`gatewayClassName: istio-waypoint`, `istio.io/waypoint-for: service`)
  - `NetworkPolicy` `waypoint` — restricts waypoint pod ingress/egress to ingressgateway (HBONE), Prometheus scraping, istiod xDS, same-namespace pods, and kube-dns
  - `NetworkPolicy` `ingressgateway-acme-solver` — allows cert-manager ACME HTTP-01 solver pods to receive traffic from the ingressgateway
- `defaultNetworkPolicies` bundle (default: `enabled: true`) — replaces the previous `templates.*` defaults with first-class project chart values:
  - `NetworkPolicy` `default-deny` — deny-all ingress and egress
  - `NetworkPolicy` `allow-within-namespace` — allow pod-to-pod traffic within the namespace
  - `CiliumNetworkPolicy` / `NetworkPolicy` `allow-kube-dns` — DNS egress to kube-dns; rendered as a `CiliumNetworkPolicy` when `cilium.io/v2` is available, otherwise falls back to a plain `NetworkPolicy` with ipBlock rules. Each entry supports `enabled: false` for individual opt-out.
- `templates.networkPolicies` and `templates.ciliumNetworkPolicies` remain available for user-defined extra policies.

## [1.2.1] - 2026-05-22

### Changed
- `appProject.sourceRepos` now always includes `https://raw.githubusercontent.com/KvalitetsIT/helm-repo/master/` by default, and entries with an `oci://` prefix are automatically duplicated without the prefix to work around ArgoCD's inconsistent OCI URL matching against `sourceRepos`.

## [1.2.0] - 2026-05-21

### Added
- `appProject.sourceRepos` — optional list of additional source repositories for the per-project AppProject. `application.source.repoURL` is always included automatically.

### Changed
- Bumped `templates` chart dependency from `1.1.2` to `2.1.1`.

## [1.1.2] - 2026-03-06

### Changed
- Bumped `templates` chart dependency from `1.1.1` to `1.1.2`.

## [1.1.1] - 2026-03-06

### Fixed
- Release workflow now includes only the current version's changelog section in the GitHub release notes instead of the full file. No chart changes.

## [1.1.0] - 2026-03-06

### Added
- `argoNamespace` value (default: `argocd`) — injected by the tenant chart; controls the namespace of the per-project AppProject resource.
