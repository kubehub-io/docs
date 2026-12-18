---
title: Shell in Portal
type: docs
weight: 5
---

### What can I do with the shell

The shell is a kubectl/helm-equipped terminal that runs with your own identity, so you can operate the cluster using the full power of the command line. Reach for the shell when:

- The portal UI doesn't cover what you need. The portal is convenient, but the kubectl CLI can do everything the portal does and more.
- You want to run kubectl/helm commands directly, with the same permissions as your own account.
- You need to debug or inspect cluster resources, including cilium, and want to run cilium commands.

### Requirements

- A working node is required for the shell to land on as a pod. Without a node, the shell pod will be stuck in pending and you cannot use this feature.
- The **Agent Sandbox** managed operator must be enabled in Cluster Settings. The shell page shows a message if it is not.

### About temp files

By default, your shell home directory is an `emptyDir` volume. Any file you create is volatile and can be lost when the shell pod is deleted — for example when you close the shell or the session lease expires.

To keep files across shell restarts, enable a persistent workspace with a ConfigMap. The rest of this page shows how.

### Persist your shell workspace

The portal stores per-user shell settings in a ConfigMap in the `agent-sandbox` namespace. Your shell home directory is `/home/<first-name>` — for example, a first name of Alicia gives `/home/alicia`. `HOME` is set there, so `~` points to your home directory. Use `~` in commands and scripts instead of hardcoding the full path, so they keep working regardless of your home directory name.

When persistent storage is enabled, the portal creates a PersistentVolumeClaim (PVC) and mounts it at your home directory. If you already have a persistent workspace from before this layout, files that were under `/workspace` now appear under your home directory with no move needed — switch anything that hardcodes `/workspace` to `~`.

#### How the ConfigMap is found

- **Name:** `shell-config-<subject>`
- **Namespace:** `agent-sandbox`
- **Key:** `config.json`

`<subject>` comes from the `sub` claim of your login token. The portal lowercases it and replaces characters outside `a-z`, `0-9`, `.`, and `-` with `-`. For example, a `sub` of `d01046f2-8233-4991-bb91-9b7e0ccee999` uses:

```text
shell-config-d01046f2-8233-4991-bb91-9b7e0ccee999
```

If you have already opened the shell, you can find your suffix from the sandbox name:

```bash
kubectl -n agent-sandbox get sandboxes
```

Each shell sandbox is named `portal-shell-<subject>`, so the matching ConfigMap is `shell-config-<subject>`.

If the ConfigMap does not exist, or `config.json` is empty, the shell uses the defaults: ephemeral storage, gVisor isolation.

#### Configuration reference

`config.json` supports two top-level sections: `storage` and `security`.

```json
{
  "storage": {
    "size": "1Gi",
    "class": "standard"
  },
  "security": {
    "isolation": "gvisor"
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `storage` | object | not set | **Adding this section enables the persistent workspace.** An empty object (`{}`) enables it with defaults. |
| `storage.size` | string | `"1Gi"` | Kubernetes quantity for the PVC, for example `"500Mi"` or `"10Gi"`. |
| `storage.class` | string | cluster default StorageClass | StorageClass used for the PVC. Set this if the cluster has no default StorageClass or you want a specific one. |
| `security` | object | `{}` | Optional security settings. |
| `security.isolation` | string | `"gvisor"` | `"gvisor"` or `"usernamespace"`. |

The presence of `storage` is what turns persistence on. `storage: {}` is enough.

**Use the exact key names.** `storageEnabled` and `storageSize` are internal portal field names, not valid `config.json` keys. Unknown keys are ignored, so a ConfigMap containing `{"storageEnabled": true, "storageSize": "1Gi"}` silently falls back to ephemeral storage.

#### Examples

**Ephemeral workspace (default)**

Omit the ConfigMap, or use an empty object:

```json
{}
```

**Persistent workspace with defaults (1Gi, default StorageClass)**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shell-config-<subject>
  namespace: agent-sandbox
data:
  config.json: |
    {
      "storage": {}
    }
```

**Persistent workspace with a size and StorageClass**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shell-config-<subject>
  namespace: agent-sandbox
data:
  config.json: |
    {
      "storage": {
        "size": "10Gi",
        "class": "longhorn"
      }
    }
```

**Persistent workspace with user-namespace isolation**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shell-config-<subject>
  namespace: agent-sandbox
data:
  config.json: |
    {
      "storage": {
        "size": "5Gi"
      },
      "security": {
        "isolation": "usernamespace"
      }
    }
```

#### Apply and verify

1. Create the namespace if it does not exist yet. The portal normally creates it on first shell use.

   ```bash
   kubectl create namespace agent-sandbox --dry-run=client -o yaml | kubectl apply -f -
   ```

2. Apply your ConfigMap. Replace `<subject>` with your own suffix.

   ```bash
   kubectl apply -f shell-config.yaml
   ```

3. Reopen the shell, or use the retry action on the shell page. Changing the storage setting makes the portal recreate the sandbox so the new volume is mounted.

4. Check that the PVC exists and is bound:

   ```bash
   kubectl -n agent-sandbox get pvc portal-shell-<subject>
   ```

   Expected output includes `STATUS` of `Bound`.

5. Inside the shell, confirm your home directory is the persistent volume:

   ```bash
   df -h ~
   ```

   The reported size should match `storage.size`.

The PVC is named `portal-shell-<subject>` and is created and owned by the portal, not by the sandbox. Closing the shell deletes the sandbox but leaves the PVC and its data intact.

#### What persists in your shell

What survives a shell restart or sandbox recreate depends on where the files are:

- **With storage enabled**, everything under your home directory persists, bounded by the PVC size (1Gi by default, or `storage.size`). That includes dotfiles and `~/bin`.
- **Without storage**, your home directory is an `emptyDir`, so nothing persists beyond that sandbox.
- **Outside your home directory does not persist either way.** Package installs, downloads into `/usr/local/bin`, files in `/tmp`, and edits under `/etc` are gone when the sandbox is recreated. Keep anything you want to keep under `~`.

#### Persist a tool in `~/bin`

The portal creates `~/bin` when the shell starts, and it is first on your `PATH`. Copy a tool there to make it persist (with storage enabled) and run it by name from anywhere:

```bash
curl -fsSL -o ~/bin/mytool <download-url>
chmod +x ~/bin/mytool
mytool --version
```

Expected output prints the tool's version. The bare name works because `~/bin` is first on `PATH` — you do not need the full path.

Copy the file into `~/bin`, for example with `install -m 0755 ./mytool ~/bin/` or `cp ./mytool ~/bin/`. Do not only symlink it from `/tmp` or `/usr/local/bin`: a symlink in `~/bin` that points outside your home directory dangles after the sandbox is recreated, while a copied file persists. Scripts also need their interpreter present in the shell image and a shebang line.

#### Configuration errors

Malformed or invalid configuration fails shell startup with an error such as:

```text
Invalid config.json in ConfigMap agent-sandbox/shell-config-<subject>: storage.size must be a string containing a Kubernetes quantity, e.g. "1Gi"
```

The portal rejects:

- a top level that is not a JSON object
- `storage` that is not an object
- `storage.size` that is not a string
- `storage.class` that is not a string
- `security` that is not an object
- `security.isolation` that is not `gvisor` or `usernamespace`

Comments and trailing commas are tolerated in `config.json`, which helps when editing the YAML block by hand.

#### Limitations

- **Size and class are applied only when the PVC is created.** The sandbox is recreated when storage is turned on or off, but changing `storage.size` or `storage.class` later does not resize or replace an existing PVC. To change either, delete the PVC and reopen the shell. This deletes the data in the workspace.

  ```bash
  kubectl -n agent-sandbox delete pvc portal-shell-<subject>
  ```

- **Only one shell can mount the workspace at a time.** The PVC uses `ReadWriteOnce`. If another pod still has it mounted, shell startup waits up to 60 seconds and then reports that the workspace is still mounted.

- **Enabling storage does not migrate existing files.** Files created while the shell was ephemeral live in the old `emptyDir` and are not copied to the new PVC.

- **Data retention follows the StorageClass.** When you delete the PVC, the StorageClass's reclaim policy decides whether the underlying volume is deleted or retained.

- **The sandbox image is not configurable here.** It comes from the portal's own configuration, not from `shell-config-<subject>`.

### What's different between shell and "Exec" on pod tab.

- shell pass your identity, and have kubectl/helm in it, so you can operate cluster with all kubectl command.
- pod exec is just a terminal to the pod, no special treat, you use it to trouble that pod.
