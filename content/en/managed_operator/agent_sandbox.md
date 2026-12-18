---
title: Use Agent Sandbox
linkTitle: Agent Sandbox
type: docs
weight: 2
aliases:
  - /managed_controller/agent_sandbox/
---

Agent Sandbox provides isolated, stateful environments for agent workloads. Kubehub's Agent Sandbox managed operator runs on the Kubehub server side. It watches `Sandbox` resources in your cluster and creates the backing pods for them.

You will not see the Agent Sandbox operator pod in your cluster. You will see the sandbox pods that the operator creates.

Agent Sandbox is required for two portal features:

- **Shell in Portal** — the shell runs in a sandbox.
- **Agentic chat** — the agent runs its workload in a sandbox.

## Upstream version

Kubehub runs agent-sandbox (kubernetes-sigs) **v1.0.13**.

## Enable Agent Sandbox

1. In the Kubehub portal, open the cluster.
2. Select **Settings**.
3. Open the **Operators** tab.
4. Select **Agent Sandbox**.
5. Select **Save**.

Kubehub enables the operator on its server side and makes the Agent Sandbox API available in your cluster.

Confirm that the API is available:

```console
kubectl get crd sandboxes.agents.x-k8s.io
```

Expected output lists the CRD:

```text
NAME                       CREATED AT
sandboxes.agents.x-k8s.io  2026-12-04T10:00:00Z
```

## Use the shell in the portal

The portal creates a `Sandbox` named `portal-shell-<subject>` in the `agent-sandbox` namespace. The server-side operator starts the pod that the shell connects to.

If the operator is disabled, the shell page shows a message and cannot start a sandbox. Enable **Agent Sandbox**, wait for reconciliation, then retry.

The shell uses gVisor isolation by default. You can change the isolation mode and enable a persistent workspace per user. See [Shell in Portal](/shell_in_portal/).

## Use agentic chat

Agentic chat runs its agent workload in a sandbox. If Agent Sandbox is disabled, the portal cannot start the sandbox and agentic chat cannot run.

The portal creates the `agent-sandbox` namespace when it first needs it. You do not need to create the namespace yourself unless you want to prepare it in advance.

## Create your own sandbox

You can also create `Sandbox` resources for your own agent workloads. The managed operator reconciles them just like the portal's sandboxes.

This example uses the `agents.x-k8s.io/v1beta1` API. Check the served version if your cluster was created with an older Kubehub release.

```yaml
apiVersion: agents.x-k8s.io/v1beta1
kind: Sandbox
metadata:
  name: example
  namespace: default
spec:
  podTemplate:
    spec:
      containers:
        - name: shell
          image: busybox:1.36
          command: ["sh", "-c", "sleep infinity"]
```

```console
kubectl apply -f sandbox.yaml
```

Wait for the sandbox to become ready:

```console
kubectl wait --for=condition=Ready sandbox/example -n default --timeout=120s
```

Expected output:

```text
sandbox.agents.x-k8s.io/example condition met
```

Check the pod created by the server-side operator:

```console
kubectl get pods -n default
```

Expected output includes a running pod for the sandbox.

You manage the sandbox and its contents. Kubehub manages the operator that creates it.

## Isolation

Agent Sandbox delegates container isolation to Kubernetes RuntimeClasses. The portal shell uses gVisor by default. For your own sandbox, set `spec.podTemplate.spec.runtimeClassName` to a RuntimeClass available in your cluster.

Check which RuntimeClasses are installed:

```console
kubectl get runtimeclass
```

If you do not set a RuntimeClass, the sandbox uses the cluster's default container runtime.

## What Kubehub manages

Kubehub manages the Agent Sandbox operator on its server side, including its runtime, upgrades, and health. Kubehub also manages the Agent Sandbox API and CRDs in your cluster.

You manage:

- The `Sandbox` resources you create and their pod specifications.
- The files and data inside your sandboxes.
- Storage used by sandboxes, if you add volume claim templates.
- Cleanup of sandboxes you no longer need.

## Disable Agent Sandbox

Disabling Agent Sandbox stops the server-side operator from reconciling sandboxes. The portal shell and agentic chat cannot start new sandboxes while the operator is disabled.

Before you disable it:

1. Finish or save any work in the portal shell.
2. Delete sandboxes you no longer need:

   ```console
   kubectl -n agent-sandbox get sandboxes
   kubectl -n agent-sandbox delete sandbox <name>
   ```

3. In **Settings > Operators**, clear **Agent Sandbox** and select **Save**.

Existing sandboxes are no longer reconciled after you disable the operator. Treat them as unmanaged and clean them up yourself.

## Troubleshooting

**The shell page says Agent Sandbox is not enabled**

Enable **Agent Sandbox** in **Settings > Operators**, wait for reconciliation, then retry.

**`error: the server doesn't have a resource type "sandboxes"`**

The Agent Sandbox API is not available in the cluster. Confirm that **Agent Sandbox** is enabled and wait for reconciliation.

**A sandbox never becomes Ready**

Inspect the sandbox and the pod events:

```console
kubectl describe sandbox example -n default
kubectl get events -n default --sort-by=.lastTimestamp
```

Common causes are insufficient node capacity, a missing StorageClass, or a RuntimeClass that is not installed.

**The `agent-sandbox` namespace does not exist**

The portal creates it on first use. To prepare it in advance:

```console
kubectl create namespace agent-sandbox
```

**There is no Agent Sandbox operator pod**

That is expected. The operator runs on the Kubehub server side. Do not install the upstream controller in your cluster.

## Learn more

- [Agent Sandbox documentation](https://agent-sandbox.sigs.k8s.io/)
- [Shell in Portal](/shell_in_portal/)
- [Managed Operators](/managed_operator/)
