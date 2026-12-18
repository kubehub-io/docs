---
title: Namespace deletion is stuck
linkTitle: Stuck Namespace Deletion
type: docs
weight: 4
draft: true
---

## Symptom

You delete a namespace and it stays in `Terminating` instead of disappearing. For example:

```console
kubectl delete namespace kube-monitoring
kubectl get namespace kube-monitoring
```

Expected output:

```text
NAME              STATUS        AGE
kube-monitoring   Terminating   42m
```

## Why it happens

The `kube-monitoring` namespace hosts metrics-server. When metrics-server starts, it registers the APIService `v1beta1.metrics.k8s.io`. That APIService is not tracked as part of the namespace deletion, so it keeps the namespace from finishing.

## Fix

Delete the APIService:

```console
kubectl delete apiservice/v1beta1.metrics.k8s.io
```

The namespace deletion then completes. Confirm with:

```console
kubectl get namespace kube-monitoring
```

Expected output: the namespace no longer appears (`Error from server (NotFound)`).
