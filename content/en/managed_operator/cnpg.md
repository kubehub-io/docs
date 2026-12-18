---
title: Run PostgreSQL with CloudNativePG
linkTitle: CloudNativePG
type: docs
weight: 1
aliases:
  - /managed_controller/cnpg/
---

CloudNativePG (CNPG) manages PostgreSQL clusters on Kubernetes. Kubehub's CNPG managed operator runs on the Kubehub server side. It watches the CNPG custom resources in your cluster and creates the database pods, Services, secrets, and PersistentVolumeClaims for you.

You will not see a CNPG operator pod in your cluster. You create a PostgreSQL `Cluster` resource, and the server-side operator does the rest.

Use CNPG when you want a PostgreSQL API managed by Kubehub without installing or running the operator yourself.

## Upstream version

Kubehub runs CloudNativePG **1.30.1**.

## Before you begin

Make sure you have:

- A Kubehub cluster with at least one node.
- The **CloudNative PG** managed operator enabled. See [Managed Operators](/managed_operator/#enable-or-disable-an-opt-in-operator).
- A storage provider. Database pods use PersistentVolumeClaims, so you need a default StorageClass or a named StorageClass in the `Cluster` resource.
- `kubectl` access to the cluster.

## Enable CloudNativePG

1. In the Kubehub portal, open the cluster.
2. Select **Settings**.
3. Open the **Operators** tab.
4. Select **CloudNative PG**.
5. Select **Save**.

Kubehub enables the operator on its server side and makes the CNPG API available in your cluster. No operator pod is created in your cluster.

Confirm that the API is available:

```console
kubectl get crd clusters.postgresql.cnpg.io
```

Expected output lists the CRD:

```text
NAME                          CREATED AT
clusters.postgresql.cnpg.io   2026-12-04T10:00:00Z
```

## Create a PostgreSQL cluster

Apply a `Cluster` resource. This example creates one PostgreSQL instance with a 5Gi volume, a database named `app`, and an owner named `app`.

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: pg
  namespace: default
spec:
  instances: 1
  storage:
    size: 5Gi
    # Set this if the cluster has no default StorageClass.
    # storageClass: longhorn
  bootstrap:
    initdb:
      database: app
      owner: app
```

```console
kubectl apply -f postgres.yaml
```

Expected output:

```text
cluster.postgresql.cnpg.io/pg created
```

Wait for PostgreSQL to become ready:

```console
kubectl wait --for=condition=Ready cluster/pg -n default --timeout=300s
```

Expected output:

```text
cluster.postgresql.cnpg.io/pg condition met
```

The server-side operator creates the database pod in your cluster. Check it:

```console
kubectl get pods -n default -l cnpg.io/cluster=pg
```

Expected output shows a running instance:

```text
NAME   READY   STATUS    RESTARTS   AGE
pg-1   1/1     Running   0          2m
```

## Connect to the database

CNPG creates a secret named `<cluster>-app` with the application user's password. Retrieve it:

```console
kubectl get secret pg-app -n default -o jsonpath='{.data.password}' | base64 -d
```

Forward the read-write Service to your machine:

```console
kubectl port-forward -n default svc/pg-rw 5432:5432
```

In another terminal, connect with `psql`. Replace `<password>` with the value from the secret:

```console
PGPASSWORD='<password>' psql -h 127.0.0.1 -p 5432 -U app -d app
```

CNPG creates three Services for each cluster:

| Service | Purpose |
|---|---|
| `pg-rw` | Read-write connections to the primary. |
| `pg-ro` | Read-only connections to replicas. |
| `pg-r` | Any available instance. |

## What Kubehub manages

Kubehub manages the CNPG operator on its server side, including its runtime, upgrades, and health. Kubehub also manages the CNPG API and CRDs in your cluster.

You manage:

- The `Cluster` resource and its PostgreSQL settings, such as instance count, storage, and PostgreSQL parameters.
- Database contents, users, backups, and restores.
- Capacity planning for storage and compute.

A managed operator does not automatically back up your data. Configure CNPG backups as part of your database plan, and test a restore before you depend on it.

## Disable CloudNativePG

Before you disable the operator, take a backup and copy it outside the cluster. When you disable CNPG, the server-side operator stops reconciling your database resources. Existing database pods may keep running, but the database becomes unmanaged: failover, healing, and status updates are no longer handled by Kubehub.

1. Back up the database and verify the backup.
2. Remove `Cluster` resources you no longer need.
3. In **Settings > Operators**, clear **CloudNative PG** and select **Save**.

## Troubleshooting

**`error: the server doesn't have a resource type "clusters"`**

The CNPG API is not available in the cluster. Confirm that **CloudNative PG** is enabled and wait for reconciliation.

**The database pod stays Pending**

Check storage and node capacity:

```console
kubectl get pvc -n default
kubectl describe pod -n default -l cnpg.io/cluster=pg
```

If the PVC is Pending, the cluster may have no default StorageClass. Set `spec.storage.storageClass` in the `Cluster` resource.

**The cluster is not Ready**

Inspect the resource and its events:

```console
kubectl describe cluster pg -n default
kubectl get events -n default --sort-by=.lastTimestamp
```

**There is no CNPG operator pod**

That is expected. The operator runs on the Kubehub server side. Do not install the CNPG operator in your cluster.

## Learn more

- [CloudNativePG documentation](https://cloudnative-pg.io/documentation/)
- [Managed Operators](/managed_operator/)
