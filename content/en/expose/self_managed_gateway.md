---
title: Self-Managed Gateway
linkTitle: Self-Managed Gateway
type: docs
weight: 3
---

A self-managed gateway gives you full control over how apps are exposed. Kubehub provides the cluster and the Gateway API implementation, but you create the Gateway, the TLS certificate, the listeners, and the DNS records yourself. Nothing is provisioned or proxied by Kubehub.

Use this option when:

- You need your own domain.
- You need a DNS provider secret to dispatch DNS01 challenge (HTTP01 also possible but not recommended)
- You have public IP and knows how to route traffic to your node (mostly port-forward from your router to your node)

If this is too much technical to you, evaluate easier options at [Expose Apps](/expose/).

## What you manage

| Task | HubGatewayProfile | Self-Managed Gateway |
| --- | --- | --- |
| Gateway and listeners | Created by Kubehub | Created by you |
| DNS | Kubehub wildcard (`*.{xxxxxx}.mykube.app` or `*.{xxxxxx}.localkube.app`) | Your own domain |
| TLS certificate | Managed by Kubehub | Managed by you |

Kubehub still provides the cluster, the Cilium Gateway API implementation, and the optional `kubehub-letsencrypt-prod` `ClusterIssuer`.

## Before you begin

Make sure you have:

- A Kubernetes cluster on Kubehub with at least 1 node.
- `kubectl` access to the cluster.
- A domain you control, for example `example.com`.
- DNS provider credentials if you want to use DNS-01 validation.
- A network address that clients can reach, such as a LAN IP, a public IP, or an existing load balancer.

Check which GatewayClass is available:

```console
kubectl get gatewayclass
```

Expected output includes a Cilium GatewayClass:

```text
NAME     CONTROLLER                      ACCEPTED   AGE
cilium   io.cilium/gateway-controller    True       5d
```

## Make the gateway reachable

A Gateway needs an address that clients can reach. What you configure depends on your network:

- **LAN:** configure a Cilium load balancer IP pool and L2 announcement so the gateway Service receives an address on your LAN.
- **Public IP:** forward port 443 from your router or cloud network to the gateway's node port, then use that public address.
- **Existing load balancer:** point it at the gateway Service.

The [endpoint options](/expose/hubgatewayprofile/#choose-an-endpoint) for a `HubGatewayProfile` describe the same network choices. With a self-managed gateway, you configure the underlying Cilium resources instead of using a profile.

Cilium creates a `LoadBalancer` Service named `cilium-gateway-<gateway-name>` in the Gateway's namespace. Check its address after you create the Gateway:

```console
kubectl get service cilium-gateway-self-managed
```

## Configure a certificate issuer

Create a cert-manager `ClusterIssuer` that can solve DNS-01 challenges. DNS-01 is recommended because HTTP-01 requires port 80 to be reachable from the internet.

If you already use Kubehub's `kubehub-letsencrypt-prod` issuer, skip this step and reference it in the certificate instead.

Follow the [cert-manager DNS-01 provider documentation](https://cert-manager.io/docs/configuration/acme/dns01/) to choose a provider and create a secret with its credentials. Secrets referenced by a `ClusterIssuer` must be in the cert-manager namespace. For example, for Cloudflare:

```console
kubectl create secret generic cloudflare-api-token-secret \
  --namespace cert-manager \
  --from-literal=api-token=<your-api-token>
```

Then create the issuer:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-dns
spec:
  acme:
    email: you@example.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-dns-account
    solvers:
      - dns01:
          cloudflare:
            apiTokenSecretRef:
              name: cloudflare-api-token-secret
              key: api-token
        selector:
          dnsZones:
            - example.com
```

To support several zones, add one solver per provider and zone. For example, a Route 53 solver uses `accessKeyIDSecretRef` and `secretAccessKeySecretRef` instead of an API token.

## Request a certificate

Create a `Certificate` for the hostname the gateway will serve. cert-manager writes the key pair to a secret that the Gateway listener references.

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: app-example-com
  namespace: default
spec:
  secretName: app-example-com-tls
  dnsNames:
    - app.example.com
  issuerRef:
    name: letsencrypt-dns
    kind: ClusterIssuer
```

Apply the manifests, then check that the certificate is ready:

```console
kubectl get certificate app-example-com
```

Expected output:

```text
NAME              READY   SECRET                AGE
app-example-com   True    app-example-com-tls   2m
```

## Create the gateway

Create a Gateway with an HTTPS listener for your domain. The listener terminates TLS with the certificate secret from the previous step.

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
      allowedRoutes:
        namespaces:
          from: Same
```

Apply the manifest:

```console
kubectl apply -f gateway.yaml
```

Then verify that the gateway is programmed and has an address:

```console
kubectl get gateway self-managed
```

Expected output:

```text
NAME           CLASS    ADDRESS        PROGRAMMED   AGE
self-managed   cilium   192.168.1.50   True         1m
```

## Attach an app route

Create a standard Gateway API route that points at your service, and set its `parentRefs` to the gateway. For HTTP traffic, use an `HTTPRoute`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: samplewebapp
  namespace: default
spec:
  parentRefs:
    - name: self-managed
  hostnames:
    - app.example.com
  rules:
    - backendRefs:
        - name: samplewebapp
          port: 80
```

Set `hostnames` to the same name as the listener so requests are matched to this route. Apply it and check that it is accepted:

```console
kubectl get httproute samplewebapp
```

Expected output:

```text
NAME           HOSTNAMES            AGE
samplewebapp   ["app.example.com"]  30s
```

For other protocols, use `TLSRoute` or `TCPRoute` and configure the matching listener on the Gateway.

## Point DNS at the gateway

Create a DNS record for `app.example.com` that resolves to the gateway address:

- Use an `A` record (and `AAAA` if you use IPv6) for an IP address.
- Use a `CNAME` record if your provider gives you a hostname instead.

cert-manager only creates the DNS records needed for ACME challenges. It does not create the record for your app, so add it in your DNS provider or with your usual DNS tooling.

## Verify

Open `https://app.example.com` in a browser. You should see your app with a valid certificate and no warnings.

From a terminal, you can confirm the certificate chain and the response:

```console
curl -I https://app.example.com
```

Expected output starts with a successful HTTPS response:

```text
HTTP/2 200
```

## Troubleshoot

- **Gateway has no address:** check the `cilium-gateway-self-managed` Service and your Cilium load balancer or port forwarding configuration.
- **Certificate is not ready:** run `kubectl describe certificate app-example-com` and check the challenge and `Order` resources. A failing DNS-01 solver is the most common cause.
- **Route is not accepted:** run `kubectl describe httproute samplewebapp` and verify that `parentRefs`, the listener `hostname`, and the route `hostnames` all match.
- **TLS handshake fails:** confirm that the listener `certificateRefs` points to the secret created by the `Certificate` and that the secret is in the Gateway's namespace.
- **DNS does not resolve:** confirm the record points to the gateway address and that it has propagated.

## What Kubehub does not do

Kubehub does not create your Gateway, issue your certificate, publish your DNS records, or proxy traffic for this gateway. Availability depends on your own network, nodes, and DNS configuration.
