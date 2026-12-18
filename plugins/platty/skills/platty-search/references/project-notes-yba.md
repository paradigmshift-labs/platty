# Platty project reference: YugabyteDB Anywhere (YBA)

Observed December 18, 2026 (Asia/Seoul). These facts are a starting map; live
MCP results take precedence. This reference describes one deployment, not a
rule for other Platty customers.

## Connection identity

| Field | Delivery setting or observed server value |
| --- | --- |
| Required MCP connection name | `platty-yba` |
| Endpoint | `https://meko-poc.platty-ai.com/yba/mcp` |
| Default project | `YBA PoC` |
| Project ID returned by the server | `U_zZ08ZdrvAkS8DiW9ohL` |
| Source analysis date | December 17, 2026 |
| Analyzed revisions | `yba-backend` `a6c913789527`, `yba-ui` `a8211a50ea33` |

Omit `projectId` initially and verify the returned default. The ID above is an
observation, not a substitute for current authorization. Never use the
`platty` (yugabyted-ui) connection to fill a missing YBA capability.

## Repositories

Two repositories are registered: the `managed/` part of the public
`yugabyte/yugabyte-db` repository. Resolve their current IDs with
`workspace_repo_list`.

| Repository | Role | Language / framework | Root |
| --- | --- | --- | --- |
| `yba-backend` | Server: Play Framework routes in `src/main/resources/v1.routes`, v1 controllers in `src/main/java/com/yugabyte/yw/controllers/`, v2 API from OpenAPI `src/main/resources/openapi/paths/*.yaml` with controllers in `src/main/java/api/v2/controllers/`, Ebean models in `src/main/java/com/yugabyte/yw/models/` | Java / Play + Ebean | `src/` |
| `yba-ui` | Web UI: routes in `src/routes.jsx`, side menu in `src/components/common/nav_bar/SideNavBar.jsx`, API calls in `src/actions/`, `src/components/**/` and `src/redesign/`, labels in `src/translations/en.json` | JavaScript, TypeScript / React | `managed/ui` (paths start at `src/`) |

The `code_search_guide_get` guide is available for this project. Read it once
per session: it explains the request path (screen → client call → route →
controller → handler → Ebean model → table), long-running tasks
(`commissioner.submit(TaskType.X, …)` → `commissioner/tasks/X.java`), and
background jobs started in `common/AppInit.java`.

### Paths and prefixes

Source tools take repository-relative paths, for example
`src/main/resources/v1.routes` in `yba-backend` and
`src/components/backupv2/common/BackupAPI.ts` in `yba-ui`.

The UI's `ROOT_URL` is `/api/v1` (`yba-ui` `src/config.js`, line 16), so UI
`${ROOT_URL}/customers/…` is server `/api/v1/customers/…`. `v1.routes` lists
paths without the `/api/v1` prefix (`/customers/:cUUID/backups/delete`).
The v2 UI client under `src/v2/api/` is generated at build time and is not in
the repository: follow the imported function to `openapi/paths/*.yaml`.

## Capability branches

Follow the live `context_status.toolAvailability` over this section: use a tool
it lists as available and treat one it lists as missing as unavailable.

No generated documents are delivered for this project. On December 18, 2026 the
document, EPIC, domain, spec and memory tools were reported missing
(`authorized_context_missing`, `authorized_spec_missing`), and
`job_dependency_trace` was `scheduler_not_imported`. Answer from source:
`route_resolve`, `route_relations`, `route_code`, `code_routes`,
`route_impact_candidates`, `graph_trace`, `code_search`, `workspace_search`
and `readonly_workspace_shell`. A missing document is a valid `Unavailable`
state; do not retry it.

`term_alias_add` and `term_alias_remove` are write tools. This delivery is
read-only: do not call them.

### Menu (`menu_lookup`)

The `yba-sidebar` set holds the 8 side-menu items (Dashboard, Universes,
Metrics, Tasks, Alerts, Backups, Integrations, Admin) and 12 universe-detail
tabs under Universes > `<universe>` (Overview, Tables, Nodes, Pods, Monitoring,
xCluster Disaster Recovery, xCluster Replication, Tasks, Logs, Backups, CDC,
Health). A label can match more than one path (Backups is both a side-menu
page and a universe tab): show the paths and ask which one when it matters.

### Screen-term glossary (`term_lookup`)

All 39 screens were swept. Use `term_lookup` first when a question names a
screen label (for example Replication Name, Last Status, Retention Period).

- A card links the label to a table column (for example Replication Name is
  `xcluster_config.config_name`) or to a screen value, with file and line
  locations on the screen, the API and the model.
- Many universe settings live in the JSON column
  `universe.universe_details_json`; their cards stop at that column.
- Values computed in the UI or read live from the database cluster or metrics
  (lag, table sizes, task progress) have no column.
- A card is a lead: confirm the value path in source before calling it
  confirmed.

## Things that are easy to misread

- Task params that extend `UniverseTaskParams` are stored as JSON, and their
  getters read the xCluster tables. That is why many backup and universe APIs
  list `xcluster_config`, `dr_config` and `pitr_config` reads.
- Retry and rollback of a task (`CustomerTaskController.retryTask`,
  `rollbackTask`) re-run any stored task type, so they reach most tables.
- Some reads happen only in rare cases (a failed delete, a certificate close to
  expiry). Say a relation is conditional when the code shows the guard.
- Deprecated v1 routes stay next to their replacements; check which one the
  UI calls before naming the API a screen uses.

## Verified starting examples

- Delete a backup from the Backups screen: `yba-ui`
  `src/components/backupv2/common/BackupAPI.ts`, line 116, posts
  `${ROOT_URL}/customers/${cUUID}/backups/delete`. `yba-backend`
  `src/main/resources/v1.routes`, line 447, routes it to
  `BackupsController.deleteYb` (`BackupsController.java`, line 772), which
  calls `BackupHelper.createDeleteBackupTasks`; it submits the `DeleteBackupYb`
  task (`common/backuprestore/BackupHelper.java`, line 489). The older
  `DELETE /customers/:cUUID/backups` route (`BackupsController.delete`) submits
  `DeleteBackup` instead.
- Long-running tasks: `commissioner.submit` is at
  `src/main/java/com/yugabyte/yw/commissioner/Commissioner.java`, line 170.
- Background jobs: `src/main/java/com/yugabyte/yw/common/AppInit.java` starts
  backup garbage collection at line 335 and the xCluster scheduler at line 373.

No production database connector is included. The analyzed source shows which
table a value comes from; it cannot establish today's rows or values.
