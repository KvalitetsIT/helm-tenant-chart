# Changelog — tenant

All notable changes to the tenant chart are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

### Security
- **Breaking.** The `<project>-project` Applications and the ApplicationSet move from the tenant namespace to `projectApplicationNamespace` (default `tenants`), named `<tenant>-<project>-project`, and `<tenant>-projects` only accepts Applications from there. Before, a tenant could have its `<project>-apps` render an Application in the tenant namespace that used `<tenant>-projects` and write into the ArgoCD namespace. The `<tenant>-projects` roles now grant `get`/`sync` on `<tenant>-projects/<projectApplicationNamespace>/*`, and the new Applications carry the resources finalizer again. Upgrade to 4.5 first; see "Upgrading to 5.0" in the README.

### Changed
- The `<project>-project` Applications (`projects` loop and ApplicationSet) no longer carry `resources-finalizer.argocd.argoproj.io`. This prepares 5.0, which moves them out of the tenant namespace: without the finalizer the old Applications can be pruned without deleting the projects. Apply this release in every environment before 5.0. Until then, removing a project leaves its resources in place unless the finalizer is added back first (see "Removing a project" in the README).
- The `<tenant>-projects` AppProject now allows `<tenant>-*` as destination in the `projects` loop too, as with `applicationSet.enabled`, instead of one entry per project. Removing a project used to revoke its destination in the same sync, so Argo CD refused to delete the `<project>-project` Application and everything under it was left behind. Projects with `namespace.name` outside `<tenant>-*` still get their own entry.

## [4.4.0] - 2026-12-03

### Changed
- `projectDefaults.projectApplication.source.targetRevision` now defaults to `4.3.*` (was `4.2.*`), so project Applications deploy project chart 4.3. Project 4.3 leaves the waypoint out of the quota by default (`waypoint.excludeFromQuota`): projects with a waypoint get `resource-quota` (pod resources, skipping the `istio-waypoint` PriorityClass) and `storage-quota` (`requests.storage` and the rest). Tenant values stay the same, and `resource-quota` is updated in place. The waypoint is only skipped once the istio component gives it the `istio-waypoint` class; until then, every pod counts as before.

## [4.3.0] - 2026-11-27

### Changed
- `projectDefaults.projectApplication.source.targetRevision` now defaults to `4.2.*` (was `4.1.*`), so project Applications deploy project chart 4.2, where `resourceQuota.spec.hard."limits.cpu"` is optional. Existing quotas that set `limits.cpu` render the same.
- `projectDefaults.resourceQuota.spec.hard` no longer sets `limits.cpu: ""` by default, so tenants can leave `limits.cpu` out of the quota. Needs project chart 4.2, the new default above. Tenants that set `limits.cpu` render the same quota as before.

## [4.2.0] - 2026-11-11

### Changed
- `projectDefaults.projectApplication.source.targetRevision` now defaults to `4.1.*` (was `4.0.*`), so project Applications deploy project chart 4.1. Project 4.1 adds `roleBindings` and `extraRoles`, both off by default, so existing projects render the same resources.

## [4.1.0] - 2026-10-22

### Added
- `grafanaOrg.orgMapping` entries can set `roleGroup` (a tenant role, e.g. `developer`) instead of `group`. The entry is repeated for every group in `roleGroups.<roleGroup>`, defaulting to `<tenant>-<roleGroup>`. Setting both `group` and `roleGroup` fails at template time.
- CI: `ci/grafana-org-rolegroups-values.yaml` covers `roleGroups` with several groups per role. The PR workflow now installs the `GrafanaOrg` and `GrafanaOrgDatasource` CRDs and creates the `tenants` namespace, so `ct install` applies the Grafana resources; before, they were never rendered in CI.

### Changed
- The default `grafanaOrg.orgMapping` maps the tenant roles with `roleGroup: developer` and `roleGroup: viewer` instead of the fixed `<tenant>-developer` and `<tenant>-viewer` groups, so Grafana uses the same groups as the AppProjects and `tenant-group-mapping`. Before, a tenant whose `roleGroups` named other groups (for example AD groups on a cluster without Keycloak) got Argo CD access but no Grafana access. Tenants without `roleGroups` render the same mapping. Overrides of `orgMapping` that only use `group` are unchanged.
- CI: `ci/grafana-org-values.yaml` and `ci/keycloak-group-values.yaml` no longer set `projectDefaults.projectApplication`, which pinned project chart `2.1.*`. Like the other CI values they now use the chart default (`4.0.*` since 4.0.0) and follow it on future releases. Their `projectDefaults` now also match the other CI values (`https://github.com/example/tenant-repo.git`, `requests.storage: "100Gi"`). `ci/pinned-version-values.yaml` keeps its `1.2.0` pin, since it tests pinning. No change to the chart itself.

## [4.0.0] - 2026-10-20

### Changed
- **Breaking:** `projectDefaults.projectApplication.source.targetRevision` now defaults to `4.0.*` (was `3.1.*`), so project Applications deploy project chart 4.0. Project 4.0 renders stricter audit log schemas and type-checks optional fields, see the project chart changelog. Set `targetRevision: "3.1.*"` in `projectDefaults` or per project to stay on 3.1.

### Fixed
- `KeycloakGroup` resources now match the keycloak-operator CRD (v0.11.0 or newer); before, the API server rejected all three groups:
  - `spec.name` is set to the Keycloak group name. It is required since keycloak-operator [v0.10.0](https://github.com/Hostzero-GmbH/keycloak-operator/releases/tag/v0.10.0); existing groups without it report `InvalidIdentifier` and stop syncing. The names are unchanged, so existing Keycloak groups are kept.
  - Each group names exactly one parent, as required since [v0.11.0](https://github.com/Hostzero-GmbH/keycloak-operator/releases/tag/v0.11.0). The `<tenant>-viewer` and `<tenant>-developer` groups only set `parentGroupRef`, and the tenant group sets `parentGroupRef` when `keycloakGroup.parentGroupRef` is set (default `tenants`), otherwise `realmRef`. `keycloakGroup.realmRef` is therefore only used when `parentGroupRef` is empty.

## [3.2.0] - 2026-09-04

### Changed
- **Breaking:** renamed the `loki-group-mapping` ConfigMap to `tenant-group-mapping` and split its `groups` key into one key per role (`viewer`, `developer`). Requires `loki-scope-proxy` 0.3.0 or newer.

### Fixed
- `tenant-group-mapping` ConfigMap (then named `loki-group-mapping`) was always created in a namespace named after the tenant, ignoring the `tenantNamespace.name` override. It now uses the `tenant.tenantNamespace` helper, consistent with other tenant resources.

## [3.1.0] - 2026-08-12

### Fixed
- Changed sync-wave of ApplicationSet to run before the project Application to make the ApplicationSet take over the Application instead of recreating.

### Added
- `global.*` injection: the tenant chart now injects a flat Helm `global` block into every project Application it creates, so a project's `templates` subchart resources can reference tenant/project identity and namespaces via `tpl`: `{{ .Values.global.tenantName }}`, `{{ .Values.global.tenantNamespace }}`, `{{ .Values.global.projectName }}`, `{{ .Values.global.projectNamespace }}`. Works for both the static `projects` loop and the self-service ApplicationSet (project-level keys are filled per item at sync time; under an ApplicationSet the project namespace is always `<tenant>-<project>`). `projectNamespace` follows any `projects.<name>.namespace.name` override. Existing values files are unaffected.
- `tenantNamespace.name` — optional override for the tenant admin namespace name. Defaults to the tenant name when unset, preserving existing behaviour. Use this to decouple the physical namespace from the tenant identity, e.g. set to `acme-admin` while keeping the tenant name `acme`. All AppProject `sourceNamespaces`, `destinations`, and admin Application `namespace` fields follow this value via the new `tenant.tenantNamespace` helper.
- `projects.<name>.namespace.name` — optional override for a project's namespace name. Defaults to `<tenant>-<project>` when unset. Use this to give a project a namespace that does not follow the default convention, e.g. `acme` instead of `acme-acme`. The resolved name is used for the AppProject destination and the Application destination, and is forwarded to the project chart.
- Validation guard: `helm template` now fails with a clear error if any project's resolved namespace equals the tenant admin namespace, preventing admin Application objects and workloads from sharing a namespace. Note: this guard only applies to the static `projects` loop — the ApplicationSet path cannot be validated at template time since projects are resolved from git at runtime.

## [3.0.2] - 2026-06-23

### Changed
- Removed title case transformation for Grafana Org


## [3.0.1] - 2026-06-23

### Changed
- Fixed wrong parentGroupRef for `<tenant>-developer` and `<tenant>-viewer` Keycloak groups.

## [3.0.0] - 2026-06-22

### Added
- Added `loki-group-mapping` configmap to the tenant chart, which can be consumed by `loki-scope-proxy` to map tenant namespaces to Loki groups for tenant-isolated log access. The configmap is rendered with a `groups` key containing a YAML mapping of tenant namespaces to Loki group names, derived from the `tenants` map in the chart values. This allows dynamic group mapping based on the defined tenants without hardcoding namespace-to-group mappings in the proxy configuration.

### Changed
- Changed `grafanaOrg.datasources.prometheus.url` default from `http://kube-prometheus-stack-prometheus.monitoring.svc.cluster.local:9090` to `http://prom-label-proxy.monitoring.svc.cluster.local:8080` to reflect the new recommended cluster-local endpoint for tenant-isolated Prometheus access via the prom-label-proxy. Tenants using the old default must update their datasource URL to continue accessing Prometheus after upgrading.
- `projectDefaults.projectApplication.syncPolicy` - added `syncOptions: [Prune=confirm, Delete=confirm]` and declared `automated.enabled: true` explicitly. The `<project>-project` Applications still auto-sync and self-heal, but pruning a project resource or cascade-deleting the Application now requires manual confirmation in the ArgoCD UI, so tenant/project structure is never destroyed by accident. Declaring `automated.enabled` means turning auto-sync off in the UI shows as drift instead of being silently ignored. Requires ArgoCD 3.1+ for `automated.enabled`; `Prune=confirm` / `Delete=confirm` require 2.14+.

## [2.2.0] - 2026-06-18

### Added
- `kyvernoPolicyExceptions` — opt-in Kyverno `PolicyException` (`policies.kyverno.io/v1alpha1`) support. Configure exceptions per project under `projects.<name>.kyvernoPolicyExceptions` or share a base set via `projectDefaults.kyvernoPolicyExceptions`. Each exception specifies `policyRefs` (referencing `ValidatingPolicy` or `ClusterPolicy` by name) and CEL `matchConditions`. Resource names are automatically prefixed with the project namespace to prevent collisions in the `kyverno` namespace. Individual exceptions can be temporarily disabled with `enabled: false` without removing them from the map. Exceptions are rendered directly by the tenant chart (not the project chart) so they can be created in the `kyverno` namespace, which is outside the scope of the per-project AppProject.
- Opt-in `applicationSet` self-service projects. When `applicationSet.enabled: true`, projects are discovered from a tenant-owned git repo (a `projects` map in a single file) via an ArgoCD ApplicationSet instead of the in-chart `projects` loop. The rendered project set is the **union** of the tenant repo's `projects` map and the admin `projects` map in this chart's values, so admins can both define their own projects and override tenant-created ones (matched by name, admin wins) — while tenants may only set the per-project `application` block. `projectDefaults` supplies the rest, and an unauthorized `application.source.repoURL` is rejected by the `<tenant>-apps` AppProject. The `<tenant>-projects` AppProject uses a `<tenant>-*` destination wildcard in this mode. The ApplicationSet is created in the tenant namespace, so the applicationset-controller must run with `--applicationset-namespaces=*` (and `--enable-scm-providers=false`, required alongside it).
- ApplicationSet sync-safety defaults (`applicationSet.syncPolicy`): `applicationsSync: create-update` and `preserveResourcesOnDeletion: true`. These prevent a broken or empty tenant `projects.yaml` (generator returning zero results) from deleting existing projects and cascade-destroying their namespaces. With `create-update`, removing a project becomes a deliberate admin action rather than an automatic effect of editing the tenant file.
- `grafanaOrg` — opt-in Grafana organisation provisioning. When `grafanaOrg.enabled: true` and the `grafana-org-operator` CRD (`grafana-org-operator.kubitus-project.gitlab.io/v1beta1`) is present, renders a `GrafanaOrg` and one `GrafanaOrgDatasource` per entry in `grafanaOrg.datasources` in the `tenants` namespace. Loki and Prometheus datasources are pre-configured with standard cluster-local endpoints; `secureJsonData.httpHeaderValue1` auto-defaults to the release namespace for tenant-isolation headers. `orgName` defaults to the title-cased tenant name. `grafanaInstanceRef` defaults to `monitoring/grafana`.
- `keycloakGroup` — opt-in Keycloak group provisioning. When `keycloakGroup.enabled: true` and the `keycloak-operator` CRD (`keycloak.hostzero.com/v1beta1`) is present, renders a `KeycloakGroup` in the `auth` namespace nested under the configured `parentGroupRef` (default: `tenants`) in the configured realm (default: `infrastructure`). Group name is always the tenant name.

### Changed
- Bumped `project` chart dependency from `2.1.*` to `2.2.*` to track the latest project chart minor release.
- Remove waypoint dns network policy as this is globally, in the namespace, controlled by the `allow-kube-dns`policy

## [2.1.0] - 2026-05-29

### Changed
- Bumped `project` chart dependency from `2.0.*` to `2.1.*` to track the latest project chart minor release. No tenant-specific changes.

## [2.0.0] - 2026-05-28

### Breaking Changes
- Bumped `project` chart dependency from `1.3.*` to `2.0.*`. See [project chart 2.0.0 release notes](../project/CHANGELOG.md) for the full list. Summary of action required on upgrade:
  - Istio Waypoint resources are now deployed in all project namespaces by default. Requires Istio ambient mesh. Disable globally via `projectDefaults.waypoint.enabled: false`.
  - Default network policies have moved from `templates.networkPolicies` / `templates.ciliumNetworkPolicies` to `defaultNetworkPolicies.*`. Migrate any per-project or global overrides of `templates.networkPolicies.default-deny`, `templates.networkPolicies.allow-within-namespace`, or `templates.ciliumNetworkPolicies.allow-kube-dns` to the new keys.

### Changed
- Bumped `templates` chart dependency from `2.1.1` to `2.2.0`.
- `projectDefaults.projectApplication.source.targetRevision` updated from `1.3.*` to `2.0.*`.

## [1.2.0] - 2026-05-21

### Changed
- Bumped `project` chart dependency from `1.1.*` to `1.2.*`.
- Bumped `templates` chart dependency from `1.1.2` to `2.1.1`.

## [1.1.3] - 2026-03-06

### Changed
- Bumped `templates` chart dependency from `1.1.1` to `1.1.2`.

## [1.1.2] - 2026-03-06

### Changed
- Default `projectDefaults.projectApplication.source.targetRevision` bumped from `1.0.*` to `1.1.*` to track the latest project chart minor release.

## [1.1.1] - 2026-03-06

### Fixed
- Release workflow now includes only the current version's changelog section in the GitHub release notes instead of the full file. No chart changes.

## [1.1.0] - 2026-03-06

### Added
- `argoNamespace` value (default: `argocd`) to allow overriding the namespace where ArgoCD is installed. AppProject resources must live in the ArgoCD root namespace, which is not always `argocd`.
