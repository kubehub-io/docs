---
title: Expose Apps
linkTitle: Expose Apps
type: docs
weight: 4
---

Kubehub gives you three ways to make an app reachable from outside the cluster. The first question is whether traffic should pass through Kubehub's cloud proxy; if not, the second is whether Kubehub should provision the gateway for you.

- **[HubHttpRoute](/expose/hubhttproute/)** — the easiest option. Kubehub's public proxy in the cloud forwards traffic to your app and gives you a ready-to-use HTTPS URL.
- **[HubGatewayProfile](/expose/hubgatewayprofile/)** — the direct option. Your app is exposed through a gateway in your own network with no proxy and no traffic through Kubehub. Kubehub provisions the gateway, the domain, and the TLS certificate.
- **[Self-Managed Gateway](/expose/self_managed_gateway/)** — the fully self-managed option. You create the Gateway, certificate, listeners, and DNS records yourself. Kubehub only provides the cluster.

## At a glance

| | HubHttpRoute | HubGatewayProfile | Self-Managed Gateway |
| --- | --- | --- | --- |
| **Setup effort** | Lowest — create one resource and apply it | Medium — choose an endpoint, then create a Gateway API route | Highest — create the gateway, certificate, listener, and DNS |
| **Traffic path** | Visitor → Kubehub cloud proxy → your cluster → app | Visitor → gateway in your network → app | Visitor → your gateway → app |
| **Uses Kubehub proxy** | Yes | No | No |
| **Who creates the gateway** | Kubehub | Kubehub | You |
| **Hostname** | Generated `*.mykube.app` | Generated `*.{xxxxxx}.mykube.app` or `*.{xxxxxx}.localkube.app` | Your own domain |
| **TLS certificate** | Managed by Kubehub | Managed by Kubehub | Managed by you |
| **Custom domain** | Set `spec.customDomainName` | Not supported | Any domain you control |
| **Network setup** | None | Endpoint per profile | Endpoint, DNS records, and port forwarding |
| **Best for** | Quick sharing and demos | Your own network without a proxy | Full control and custom domains |

## HubHttpRoute: the easy approach

Choose `HubHttpRoute` when you want a public HTTPS URL with the least amount of work. You describe the service and path you want to expose, and Kubehub handles public DNS, a trusted TLS certificate, and the proxy that forwards requests to your cluster.

The trade-off is that traffic depends on Kubehub's proxy in the cloud: requests reach your app only while the cluster is connected to Kubehub, and the proxy is part of the data path.

```yaml
apiVersion: gateway.kubehub.io/v1alpha1
kind: HubHttpRoute
metadata:
  name: samplewebapp
  namespace: default
spec:
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: samplewebapp
          port: 80
```

See [Expose an App with HubHttpRoute](/expose/hubhttproute/) for the full walkthrough.

## HubGatewayProfile: direct exposure, no proxy

Choose `HubGatewayProfile` when you want traffic to avoid Kubehub but still want Kubehub to provision the network side. Kubehub creates a Gateway API gateway, assigns a wildcard hostname, and requests a trusted TLS certificate — then traffic goes straight from your network to that gateway. Kubehub is not in the data path.

You pick where the gateway listens:

- `HostPort` or `L2Announcement` for `Local` exposure on your LAN.
- `PublicIP` for `Internet` exposure through your own public address.

Then you attach a standard Gateway API route, such as an `HTTPRoute`, to the gateway:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: samplewebapp
  namespace: default
spec:
  parentRefs:
    # Name of the gateway created for your profile.
    - name: <gateway-name>
  rules:
    - backendRefs:
        - name: samplewebapp
          port: 80
```

The trade-off is that you own the network side: port forwarding for `PublicIP`, reachable nodes for `Local`, and a gateway that only serves Kubehub wildcard hostnames. For your own domain, use a self-managed gateway.

See [Expose Apps with HubGatewayProfile](/expose/hubgatewayprofile/) for endpoint options and setup details.

## Self-managed gateway: full control

Choose a self-managed gateway when you want to control the gateway, certificate, listeners, and DNS yourself. Kubehub provides the cluster and the Cilium Gateway API implementation, but nothing is provisioned or proxied for you.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: self-managed
  namespace: default
spec:
  gatewayClassName: cilium
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: app.example.com
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: app-example-com-tls
```

You attach standard Gateway API routes to this gateway, create the TLS certificate with cert-manager, and publish the DNS record that points your domain at the gateway address.

The trade-off is that you manage every piece: the certificate issuer, the certificate, the listener, the DNS records, and the network path. This option supports custom domains, custom issuers, and custom listeners that the other two options do not.

See [Self-Managed Gateway](/expose/self_managed_gateway/) for the full walkthrough.

## Which one should I use?

- **Just want a public URL with minimal setup?** Use `HubHttpRoute`.
- **App should only be reachable on your LAN?** Use `HubGatewayProfile` with `HostPort` or `L2Announcement`.
- **Have a public IP and want traffic to avoid Kubehub entirely?** Use `HubGatewayProfile` with `PublicIP`.
- **Need your own domain, certificate issuer, or custom listeners?** Use a [Self-Managed Gateway](/expose/self_managed_gateway/).
- **Need your own domain on the simple path?** `HubHttpRoute` handles `spec.customDomainName` for you. See [Bring Your Own Domain](/bring_your_own_domain/).

`HubHttpRoute` and `HubGatewayProfile` are alternatives: a `HubHttpRoute` cannot attach to a gateway created by a `HubGatewayProfile`. Create at most one `HubGatewayProfile` per exposure type in a cluster. A self-managed gateway is independent of both, but its listeners, certificate, and DNS records are yours to manage.
