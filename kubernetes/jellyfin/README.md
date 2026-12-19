# Jellyfin

Jellyfin runs in the existing `homelab` namespace. Its configuration and cache
use the k3s `local-path` StorageClass; movie/TV/music files are mounted
read-only from the Synology NAS over NFS.

Public URL: https://jellyfin.peter-molnar.net

## Before applying

### 1. Check Traefik

This Ingress intentionally uses the `traefik` IngressClass. k3s normally
installs Traefik in `kube-system`. Confirm it is present and exposes HTTPS:

```bash
kubectl get ingressclass
kubectl -n kube-system get svc traefik
```

The IngressClass list must contain `traefik`, and the Traefik service must
accept HTTPS on port 443. Do not apply the Jellyfin Ingress if that class is
missing; inspect the installed controller first.

The repository's existing Ingress uses the `nginx` class. It is not changed by
this addition. The Kubernetes Ingress NGINX project was retired in March 2026,
so this new public service uses the k3s Traefik controller instead.

### 2. Prepare NFS on Synology DSM

1. Create a shared folder, for example `media`.
2. Inside it, create folders such as `movies`, `tv`, and `music`.
3. In **Control Panel → File Services → NFS**, enable NFSv4.1.
4. Open **Control Panel → Shared Folder → media → Edit → NFS Permissions**.
5. Add an NFS rule for the LAN IP of every Kubernetes node that may run this
   pod. Set **Privilege: Read only** and **Security: sys**.
6. Use **Squash: No mapping** (do not map clients to admin). Ensure the media
   files and directories grant read/traverse permission to UID/GID 1000, which
   this Deployment uses.
7. Allow NFS from the Kubernetes node IPs in the Synology firewall.

The NFS export path shown by DSM is commonly `/volume1/media`, but use the
actual path displayed by your NAS.

### 3. Install the NFS client tools on Fedora Atomic

Kubernetes' NFS volume support requires the NFS client utilities on the node:

```bash
sudo rpm-ostree install nfs-utils
sudo systemctl reboot
```

### 4. Set the NAS address and export path

Edit `storage.yaml` and replace both placeholders:

- `REPLACE_WITH_SYNOLOGY_IP`: the Synology's reserved LAN IP.
- `/volume1/REPLACE_WITH_SHARED_FOLDER`: the actual NFS export path.

Do not apply the manifests while either placeholder remains.

The PV capacity `1Ti` is only a Kubernetes matching value. It does not allocate
or limit storage on the NAS.

### 5. Check the existing certificate issuer

This Ingress reuses the repository's existing `letsencrypt-prod` ClusterIssuer.
That ClusterIssuer already refers to the Cloudflare DNS API token Secret; no
new Cloudflare token or cert-manager installation is required.

Check that it is ready:

```bash
kubectl get clusterissuer letsencrypt-prod
```

## Deploy

From the repository root:

```bash
kubectl apply -k kubernetes/jellyfin/
kubectl -n homelab rollout status deployment/jellyfin
kubectl -n homelab get pods,pvc,svc
kubectl get pv jellyfin-media
kubectl -n homelab get ingress jellyfin
kubectl -n homelab get certificate jellyfin-tls
```

If the media PVC remains Pending or the pod reports a mount error, check the
NFS server IP/export path, NFS permissions, Synology firewall, and NFS client
utilities on the k3s node:

```bash
kubectl -n homelab describe pvc jellyfin-media
kubectl -n homelab describe pod -l app.kubernetes.io/name=jellyfin
kubectl -n homelab logs deployment/jellyfin
```

## Cloudflare DNS and Telekom router

This hostname must bypass the public Cloudflare proxy for video streaming:

1. In Cloudflare DNS, create an `A` record named `jellyfin` pointing to the
   Telekom public IPv4 address.
2. Set **Proxy status: DNS only** (grey cloud), not Proxied.
3. Do not publish this hostname as a public Cloudflare Tunnel application.
   The other existing Tunnel hostnames can remain unchanged.
4. Reserve the k3s node's LAN IP in the Telekom router.
5. Forward **TCP 443** from the Internet to the LAN IP/HTTPS listener of the
   Traefik service. Confirm the Traefik Service address first with
   `kubectl -n kube-system get svc traefik -o wide`.
6. Do not forward Jellyfin's port 8096. Port 80 is not needed for certificate
   issuance because the existing ClusterIssuer uses Cloudflare DNS-01.

If the Telekom public IPv4 changes, the DNS A record must be updated (for
example, by a Cloudflare DDNS updater).

## First-run setup

For the initial setup, you can port-forward locally:

```bash
kubectl -n homelab port-forward svc/jellyfin 8096:8096
```

Open http://127.0.0.1:8096 and complete the setup wizard:

- Create a strong administrator account.
- Add libraries with these container paths:
  - Movies: `/media/movies`
  - TV shows: `/media/tv`
  - Music: `/media/music`
- Create separate non-administrator accounts for family members.
- Restrict each account to the libraries and features it should use.

Jellyfin has its own login and user database. Do not share the administrator
account. Keep anonymous access disabled.

After DNS, router forwarding, and the certificate are ready, use
https://jellyfin.peter-molnar.net in the Jellyfin apps on TVs, phones, and PCs.

## Reverse-proxy client IPs

Jellyfin should trust only the actual Traefik proxy address(es). After Traefik
is running, find its pod IP:

```bash
kubectl -n kube-system get pods -o wide | grep traefik
```

In Jellyfin Dashboard → Networking → Known Proxies, add the Traefik pod IP
(or stable proxy address used by your cluster). This lets Jellyfin safely
interpret forwarded client IP and HTTPS headers. Do not trust all proxy sources.

## Storage layout

- `/config`: local-path PVC, 10Gi.
- `/cache`: local-path PVC, 20Gi.
- `/media`: read-only NFS PVC backed by Synology.

Back up `/config`; it contains Jellyfin's database, users, and server settings.
The media remains on the NAS.

## Updating

The Deployment uses the official `jellyfin/jellyfin:12.1` image tag. Review
Jellyfin release notes before moving to a new major version because major
upgrades can include database migrations. Back up `/config` before upgrades.
