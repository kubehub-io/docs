---
title: Expose Apps with HubGatewayProfile
linkTitle: HubGatewayProfile
type: docs
weight: 2
aliases:
  - /use_hubgatewayprofile/
---

[Gateway API](https://gateway-api.sigs.k8s.io/) defines how Kubernetes applications receive network traffic. Kubehub uses Cilium to implement Gateway API and provides a `HubGatewayProfile` to configure the network endpoint, DNS, and TLS for your cluster.

Use a `HubGatewayProfile` when you want to expose apps through your own network instead of Kubehub's public proxy. It is separate from [`HubHttpRoute`](/expose/hubhttproute/), which is the simple public-proxy option; a `HubHttpRoute` cannot attach to a `HubGatewayProfile`. For a profile, configure your apps with the appropriate Gateway API route for the gateway.

If you need your own domain, your own certificate issuer, or custom listeners, use a [Self-Managed Gateway](/expose/self_managed_gateway/) instead.

## Choose an endpoint

Choose the endpoint that matches your network:

| Endpoint | Exposure | Use it when |
| --- | --- | --- |
| `HostPort` | `Local` | You want to expose apps on your home or local network only. |
| `L2Announcement` | `Local` | Your LAN supports a Kubernetes service claiming an additional IP address. |
| `PublicIP` | `Internet` | You have a public IP and can forward port 443 to your nodes. |

The `Local` profiles use a `*.localkube.app` hostname. The `Internet` profile uses a `*.mykube.app` hostname. Kubehub assigns the wildcard DNS record and requests a trusted wildcard certificate with Let's Encrypt.

Create at most one profile for each exposure type in a cluster.

## Expose apps on a local network with HostPort

Use `HostPort` when a node is reachable from your LAN and port 443 on the node is available. If you have multiple nodes, the hostname can resolve to multiple node IPs.

```yaml
apiVersion: gateway.kubehub.io/v1alpha1
kind: HubGatewayProfile
metadata:
  name: local
spec:
  # The hostname resolves to the private IP address of your nodes.
  endpoint:
    type: HostPort
  exposure: Local
  letsEncrypt:
    email: you@example.com
```

## Expose apps on a local network with L2Announcement

Use `L2Announcement` when your network allows a Kubernetes service to claim a second IP address. Cilium announces the address on the LAN and can fail over between nodes.

```yaml
apiVersion: gateway.kubehub.io/v1alpha1
kind: HubGatewayProfile
metadata:
  name: local
spec:
  # Choose an unused, reserved address on your LAN.
  endpoint:
    type: L2Announcement
    address: 192.168.1.168
  exposure: Local
  letsEncrypt:
    email: you@example.com
```

## Expose apps to the internet with PublicIP

Use `PublicIP` when your router or cloud network has a public IP. Set the address to the public IP that receives traffic for the cluster, and forward port 443 to the node or load balancer that serves the gateway.

```yaml
apiVersion: gateway.kubehub.io/v1alpha1
kind: HubGatewayProfile
metadata:
  name: public
spec:
  endpoint:
    type: PublicIP
    address: 203.0.113.10
  exposure: Internet
  letsEncrypt:
    email: you@example.com
```

## Apply and verify the profile

Save a profile as `gateway-profile.yaml`, then apply it:

```console
kubectl apply -f gateway-profile.yaml
```

Check the profile and its events while Kubehub creates the gateway and certificate:

```console
kubectl get hubgatewayprofile
kubectl describe hubgatewayprofile <name>
```

When the profile is ready, its status reports that the endpoint, gateway, and certificate are configured.

After the profile is fully provisioned, your main interaction shifts to the native Kubernetes Gateway that Kubehub created. That gateway is a standard Gateway API resource backed by Cilium, so you manage apps through it rather than through the profile. You can attach as many `HTTPRoute` resources to the gateway as you want.

To attach an app, configure a standard Gateway API HttpRoute, and set the route's `parentRefs` to the gateway created for the profile.

## What Kubehub manages

- A default Gateway API gateway is created for the cluster.
- The profile connects the gateway to the selected endpoint.
- Kubehub assigns a wildcard hostname for the exposure type.
- Let's Encrypt issues a trusted wildcard TLS certificate.
- You can attach multiple application routes to the gateway.

Kubehub does not proxy traffic for this gateway. Requests go from your network directly to the gateway endpoint, so the availability of your apps depends on your own network and nodes, not on a connection to Kubehub's cloud.

Kubehub does not provide application authentication. If an app is reachable through an `Internet` profile, protect the app with its own authentication or authorization.

## Use your own domain

A `HubGatewayProfile` uses a Kubehub wildcard hostname and a Kubehub-managed certificate. It does not configure a custom-domain listener for you. If you need your own domain, your own certificate issuer, or custom listeners, use a [Self-Managed Gateway](/expose/self_managed_gateway/) instead.

## Troubleshoot

- If the profile has no ready status, run `kubectl describe hubgatewayprofile <name>` and inspect its events.
- For a `HostPort` profile, verify that port 443 is reachable on the node from the local network.
- For a `PublicIP` profile, verify that the public address is correct and that the router forwards port 443 to the gateway endpoint.
- For an `L2Announcement` profile, verify that the address is unused and that the LAN permits ARP or neighbor announcements.

## Reference

CRD defined here: https://github.com/kubehub-io/cluster-artifacts/blob/main/crds/hubgatewayprofile.gateway.kubehub.io.yaml
