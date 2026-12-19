# songbird-site

The website of the [Songbird](https://github.com/songbird-fw/songbird-fw) project, served at
**songbird-fw.org** (also `.com` and `.net`, with and without `www`).

A single static page, no build step, no framework. The site is `site/`; everything else is how
it gets onto the cluster.

```
site/                 index.html, 404.html, robots.txt, assets/ (logo, icons, self-hosted fonts)
deploy/               Kubernetes manifests: Namespace, Deployment (nginx-unprivileged), Service,
                      Ingress (Traefik + cert-manager), Traefik Middleware (http→https), nginx conf
kustomization.yaml    turns site/ into ConfigMaps and wires the manifests together
cluster/              one-off cluster prerequisites (Let's Encrypt ClusterIssuers, ArgoCD)
design/               COMMIT-SHEET.md (the design decisions) and DESIGN.md (the style contract)
```

## Deploy

Deployment is automatic: ArgoCD watches this repository's `main` branch and syncs the cluster
with the kustomization in the repository root. A merged change is live within about three
minutes, and a manual `kubectl apply` of the site is neither needed nor wanted: ArgoCD
self-heals any drift from the repository.

Cluster prerequisites (done once, in this order):

```bash
# cert-manager, then the Let's Encrypt issuers
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.2/cert-manager.yaml
kubectl apply -f cluster/clusterissuer-letsencrypt.yaml

# ArgoCD (non-HA v3.6.7) in namespace argocd; --server-side is required for the CRDs
kubectl create namespace argocd
kubectl apply --server-side --force-conflicts -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
# TLS ends at tailscale serve on the node, so argocd-server runs insecure behind it
kubectl -n argocd patch cm argocd-cmd-params-cm --type merge -p '{"data":{"server.insecure":"true"}}'
kubectl -n argocd rollout restart deploy/argocd-server

# The Application object for this repository
kubectl apply -k cluster/argocd
```

The ArgoCD web UI is **not exposed on the internet**. It is reachable only from the tailnet via
`tailscale serve` on the VPS node, which terminates TLS with the node's `ts.net` certificate and
proxies to `argocd-server` (plain HTTP; `server.insecure=true`):

```bash
# on the node (persisted by tailscaled across reboots)
IP=$(kubectl -n argocd get svc argocd-server -o jsonpath='{.spec.clusterIP}')
tailscale serve --bg --https 443 http://$IP:80
# -> https://<node>.<tailnet>.ts.net/
```

If the `argocd-server` Service is ever recreated, its ClusterIP changes: re-run the command with
the new IP. The initial `admin` password is in `secret/argocd-initial-admin-secret` in namespace
`argocd`; `kubectl -n argocd port-forward svc/argocd-server 8080:80` works too.

`kustomize` generates the ConfigMaps from `site/` with a content hash in the name, so every
content change rolls the Deployment; nothing is cached in the image. The Ingress carries the six
hostnames and asks cert-manager for one certificate (`songbird-fw-tls`) via HTTP-01 through Traefik.

Local preview, no cluster needed:

```bash
cd site && python3 -m http.server 8787
```

## How the pod is locked down

Non-root (uid 101), read-only root filesystem, all capabilities dropped, `RuntimeDefault` seccomp,
no service-account token, namespace under the `restricted` Pod Security Standard. nginx serves the
ConfigMaps read-only and writes only to a 32 MiB `emptyDir` on `/tmp`. Security headers (CSP,
nosniff, Referrer-Policy, Permissions-Policy, HSTS when the request arrived over TLS) are set in
`deploy/nginx/`.

## Editing the page

Read `design/DESIGN.md` first; it is the style contract (tokens, the two motion families, the
section patterns, and the list of things that were already tried and rejected). After an edit,
run the checks listed in its *Editing protocol*.

## License

AGPL-3.0, like the rest of the project.
