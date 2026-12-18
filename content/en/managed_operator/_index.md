---
title: Managed Operators
linkTitle: Managed Operators
type: docs
weight: 7
aliases:
  - /managed_controller/
---

Kubehub runs a set of Kubernetes operators for every cluster. A **managed operator** runs on Kubehub's server side, outside your cluster. Kubehub installs, configures, upgrades, and monitors it for you.

## Why use a managed operator?

Operators add capabilities to your cluster, such as PostgreSQL, and they are pluggable: use only what you need.

Running them yourself is work. You either hand-craft a deployment, or install a Postgres operator that manages a single server.

Kubehub runs the operator for you on the platform side. Create a custom resource (for example, a Postgres `Cluster`) and it dispatches and reconciles it.

Because the operator runs on the server side, you will not see an operator Deployment or operator pod in your cluster. What you see is the operator's API and the resources it creates from the custom resources (CRs) you apply.

For example, when you create a PostgreSQL `Cluster`, the managed CNPG operator receives it, creates the database pods and storage in your cluster, and writes status back to the `Cluster`. You never operate the CNPG operator itself.

## Available operators

| Operator | ID | Availability | What it provides | Required for                                                |
|---|---|---|---|----------------------------------------------------------- |
| CloudNativePG | `cnpg` | Opt-in (Beta) | Manages PostgreSQL clusters, databases, and roles from the Kubehub server side. | Running PostgreSQL on Kubehub.                              |
| Agent Sandbox | `agent-sandbox` | Opt-in (Beta) | Creates and manages isolated, stateful sandbox pods for agent workloads. | Cluster Shell function in Portal and agentic chat function. |
| Flux CD | `fluxcd` | Always on | Delivers and reconciles Kubehub first-party addons. | Kubehub's own addon delivery. No user action required.      |

The cluster settings operator (`clustersettings`) is also always on. Kubehub uses it to apply cluster configuration, including the list of enabled managed operators. It cannot be disabled.

**Opt-in** operators are off until you enable them. **Always on** operators need no action and cannot be turned off from the portal.

## How a managed operator works

1. Kubehub enables the operator for your cluster on its server side.
2. Kubehub makes the operator's API available in your cluster so you can create custom resources.
3. The server-side operator watches those custom resources for your cluster.
4. The operator creates the Kubernetes resources the custom resource describes, such as pods, Services, and PVCs.
5. The operator writes status and events back to the custom resource.

The operator itself is not scheduled in your cluster. There is no operator Deployment to scale, patch, restart, or upgrade.

## What Kubehub manages

| Area | Managed by Kubehub | Managed by you |
|---|---|---|
| Operator runtime and compute | Yes, on the server side | No |
| Operator upgrades and configuration | Yes | No |
| Operator health and reconciliation | Yes | No |
| Operator API and CRDs in your cluster | Yes | No |
| Custom resources such as a PostgreSQL `Cluster` or a `Sandbox` | No | Yes |
| Application data, backups, and capacity planning | No | Yes |

Do not install the same upstream operator separately in your cluster. It is unnecessary, and a second operator can compete for the same resources.

## Enable or disable an opt-in operator

Use the portal to change the operators for an existing cluster:

1. In the Kubehub portal, open the cluster.
2. Select **Settings**.
3. Open the **Operators** tab.
4. Select the operators you want, such as **CloudNative PG** or **Agent Sandbox**.
5. Select **Save**.
6. Wait for the cluster to reconcile.

Kubehub enables the operator on its server side during the next reconciliation and makes the API available in your cluster. New custom resources may fail until that completes.

To disable an operator, clear its checkbox and select **Save**. Before you disable an opt-in operator, back up any data that depends on it and remove resources you no longer need. Disabling stops the managed operator from reconciling those resources, so they become unmanaged.

Always-on operators do not appear as checkboxes and cannot be disabled.

## Verify an operator is available

The operator has no pod in your cluster. Check that its API is available instead:

```console
kubectl get crd clusters.postgresql.cnpg.io
kubectl get crd sandboxes.agents.x-k8s.io
```

Expected output lists the CRD and its creation time. If the CRD is missing, confirm the operator is enabled and wait for reconciliation.

You can also inspect the custom resources and their status. For example:

```console
kubectl get cluster -n default
kubectl -n agent-sandbox get sandboxes
```

A resource with a `Ready` or healthy condition means the server-side operator is reconciling it.

## Managed operators in the cluster API

Kubehub records enabled operators in the cluster's `managedControllerProfile`. The API keeps this field name until the next API version, so use it as shown even though the docs and portal call these managed operators:

```yaml
spec:
  managedControllerProfile:
    enabledControllers:
      - cnpg
      - agent-sandbox
```

When you change this list through the API, send the full list and keep `clustersettings` in it.

- `cnpg` and `agent-sandbox` are opt-in. Add them only when you need them.
- `fluxcd` is always on. You do not need to add it to `enabledControllers`.
- Changes take effect when the cluster reconciles.

## Next steps

- [Run PostgreSQL with CloudNativePG](/managed_operator/cnpg/) — enable CNPG and create your first database.
- [Use Agent Sandbox](/managed_operator/agent_sandbox/) — enable the operator used by the portal shell and agentic chat.
- [Flux CD](/managed_operator/fluxcd/) — understand the always-on operator that delivers Kubehub addons.
- [Shell in Portal](/shell_in_portal/) — use the shell that depends on Agent Sandbox.
