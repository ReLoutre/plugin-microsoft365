# Blueprints for the Microsoft Graph `Request` and `Batch` tasks

> **Status: waiting for the plugin to be approved.** These blueprints use `io.kestra.plugin.microsoft365.graph.Request` and `io.kestra.plugin.microsoft365.graph.Batch`, which are proposed in [kestra-io/plugin-microsoft365#148](https://github.com/kestra-io/plugin-microsoft365/pull/148) and not released yet. The [blueprints repository](https://github.com/kestra-io/blueprints) only accepts flows whose plugin classes exist on [kestra.io/plugins](https://kestra.io/plugins). A pull request to `kestra-io/blueprints`, one per blueprint, will be opened once the plugin is merged and released.

They are kept here so that maintainers can review how the tasks are meant to be used.

| Blueprint | What it shows |
|---|---|
| [`microsoft365-ownerless-groups-report`](flows/microsoft365-ownerless-groups-report.yaml) | `Request` pagination over every Microsoft 365 group, then a `Batch` fan-out of one `GET /groups/{id}/owners` per group, and a Microsoft Teams report of the groups without an owner. Weekly schedule. |
| [`entra-id-department-group-enrollment`](flows/entra-id-department-group-enrollment.yaml) | A delta query with `Request`, its `deltaLink` kept in the KV store, and bulk `POST members/$ref` with `Batch`. With the default `retryMode`, a POST is never sent twice. The delta link is only saved when every user was enrolled. Hourly schedule. |
| [`entra-id-user-offboarding-with-approval`](flows/entra-id-user-offboarding-with-approval.yaml) | A `Pause` approval gate, then a `Batch` with `dependsOn` (disable the account, then revoke its sessions) and a `Batch` that removes the user from all its groups. Webhook trigger. |

## Validation

- Every flow parses on Kestra 2.1.0 with the plugin built from #148 (`kestra flow dot`, without the `extend` block, which only the blueprints catalog reads).
- The flows follow Kestra 2.x syntax: credentials are set on each task, since `pluginDefaults` is removed in Kestra 2.0.
- They have not been run against a real tenant yet. That run is required before the pull request to `kestra-io/blueprints`.
