# Jellyfin

Jellyfin runs in the existing `homelab` namespace. Its configuration and cache
use the k3s `local-path` StorageClass; movie/TV/music files are mounted
read-only from the Synology NAS over NFS.

Public URL: https://jellyfin.peter-molnar.net

Jellyfin's Ingress is deliberately defined in the shared
`kubernetes/ingress/ingress.yaml` alongside Grafana, Excalidraw, and Homarr.
The shared Ingress uses the Traefik controller bundled with k3s.

## Before applying

### 1. Confirm Traefik

The existing k3s Traefik controller should be running in `kube-system`:

```bash
kubectl get ingressclass
kubectl -n kube-system get pods -l app.kubernetes.io/name=traefik
kubectl -n kube-system get svc traefik
```

The IngressClass named `traefik` must exist and the Traefik Service must
expose ports 80 and 443.

### 2. Prepare NFS on Synology DSM

1. Create a shared folder, for example `media`.
2. Inside it, create folders such as `movies`, `tv`, and `music`.
3. In **Control Panel → File Services → NFS**, enable NFSv4.1.
4. Open **Control Panel → Shared Folder → media → Edit → NFS Permissions**.
5. Add an NFS rule for the LAN IP of every Kubernetes node that may run this
   pod. Set **Privilege: Read only** and **Security: sys**.
6. Ensure the media files and directories grant read/traverse permission to
   UID/GID 1000, which this Deployment uses. Do not map all users to admin.
7. Allow NFS from the Kubernetes node IPs in the Synology firewall.

The NFS export path shown by DSM is commonly `/volume1/media`, but use the
actual path displayed by your NAS.

### 3. Install NFS client tools on Fedora Atomic

Kubernetes' NFS volume support requires NFS client utilities on the node:

```bash
sudo rpm-ostree install nfs-utils
sudo systemctl reboot
```

### 4. Set the NAS address and export path

Edit `kubernetes/jellyfin/storage.yaml` and replace:

- `REPLACE_WITH_SYNOLOGY_IP`: the Synology's reserved LAN IP.
- `/volume1/REPLACE_WITH_SHARED_FOLDER`: the actual NFS export path.

Do not apply the manifests while either placeholder remains.

The PV capacity `1Ti` is only a Kubernetes matching value. It does not allocate
or limit storage on the NAS.

### 5. Check the existing certificate issuer

Jellyfin reuses the repository's existing `letsencrypt-prod` ClusterIssuer,
which uses Cloudflare DNS-01 validation:

```bash
kubectl get clusterissuer letsencrypt-prod
```

It should report `Ready=True`.

## Deploy

From the repository root:

```bash
kubectl apply -k kubernetes/jellyfin/
kubectl apply -f kubernetes/ingress/ingress.yaml

kubectl -n homelab rollout status deployment/jellyfin
kubectl -n homelab get pods,pvc,svc,ingress
kubectl get pv jellyfin-media
kubectl -n homelab get certificate jellyfin-tls
```

The central Ingress routes all homelab hostnames through Traefik. Do not create
a second Jellyfin Ingress.

If the media PVC remains Pending or the pod reports a mount error, check the
NFS server IP/export path, NFS permissions, Synology firewall, and NFS client
utilities:

```bash
kubectl -n homelab describe pvc jellyfin-media
kubectl -n homelab describe pod -l app.kubernetes.io/name=jellyfin
kubectl -n homelab logs deployment/jellyfin
```

## Cloudflare DNS and Telekom router

For video streaming, Jellyfin must bypass Cloudflare's public proxy:

1. Create a Cloudflare DNS `A` record named `jellyfin` pointing to the
   Telekom public IPv4 address.
2. Set **Proxy status: DNS only** (grey cloud), not Proxied.
3. Do not publish Jellyfin as a public Cloudflare Tunnel hostname.
4. Reserve the k3s node's LAN IP in the Telekom router.
5. Forward TCP 443 to the Traefik HTTPS listener. The Traefik Service currently
   has port 443; verify its external address before configuring the router.
6. Do not forward Jellyfin port 8096. Port 80 is not needed for certificate
   issuance because cert-manager uses Cloudflare DNS-01.

If Telekom changes your public IPv4, update the Cloudflare A record using a
DDNS updater.

Your existing three Cloudflare Tunnel applications can continue using their
current tunnel. Their origins must point at Traefik if they currently point
at the old NGINX controller. Check and update those origins in Cloudflare Zero
Trust before uninstalling NGINX.

## First-run setup

For initial setup, use a local port-forward:

```bash
kubectl -n homelab port-forward svc/jellyfin 8096:8096
```

Open http://127.0.0.1:8096 and complete the setup wizard:

- Create a strong administrator account.
- Add libraries:
  - Movies: `/media/movies`
  - TV shows: `/media/tv`
  - Music: `/media/music`
- Create separate non-administrator accounts for family members.
- Restrict each account to the libraries and features it should use.

Jellyfin has its own login and user database. Do not share the administrator
account. Keep anonymous access disabled.

After DNS, router forwarding, and the certificate are ready, connect using
https://jellyfin.peter-molnar.net in the Jellyfin apps on TVs, phones, and PCs.

## Reverse-proxy client IPs

Jellyfin should trust only the actual Traefik proxy address(es). Find Traefik
pod IPs with:

```bash
kubectl -n kube-system get pods -o wide | grep traefik
```

In Jellyfin Dashboard → Networking → Known Proxies, add the actual Traefik
proxy address(es). Do not trust all proxy sources.

## Storage layout

- `/config`: local-path PVC, 10Gi.
- `/cache`: local-path PVC, 20Gi.
- `/media`: read-only NFS PVC backed by Synology.

Back up `/config`; it contains Jellyfin's database, users, and server settings.
The media remains on the NAS.

## Updating

The Deployment uses the official `jellyfin/jellyfin:12.4` image tag. Review
release notes before moving to a new major version and back up `/config`
before upgrades.
