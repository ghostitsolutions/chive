# CHIVE — container images

**C**ompliance, **H**ealth, **I**nventory, **V**ulnerability & **E**xposure — infrastructure monitoring by
[Ghost IT Solutions](https://ghost.cx). Product site: **https://chive.cc**

CHIVE watches the health of your infrastructure and keeps an inventory of it, with a web interface for everything:
servers and their management controllers (HPE iLO, Dell iDRAC), Windows and Linux hosts, network and storage devices
(SNMP, HPE MSA, Alletra, StoreOnce, Synology), hypervisors (Proxmox, VMware), backups (Veeam, Proxmox Backup Server),
databases, UPSs, PLCs (read-only), certificates, URLs and DNS. It reports the vulnerabilities that apply to the
software it finds, alerts by e-mail and webhooks, and keeps trends for preventive maintenance.

This repository holds what you need to run CHIVE in a container: example compose files and the key that verifies our
images. The source code is not published here. The images are free to download; using CHIVE needs a license after the
first 24 hours — see https://chive.cc.

## Images

`ghcr.io/ghostitsolutions/chive` — two variants with the same features:

| Tag | Image |
|---|---|
| `stable`, `vX.Y.Z` | **Standard** (recommended) — Ubuntu 26.04 base with a shell for troubleshooting (`docker exec -it chive sh`) |
| `stable-chiseled`, `vX.Y.Z-chiseled` | **Chiseled** — no shell, no package manager: the smallest attack surface |
| `latest`, `latest-chiseled` | The newest build, including pre-releases — for testing, not for production |

Both run as user `healthcheck` (UID 1000) and use the same data folder, so you can switch between them without changes.

## Quick start

```bash
mkdir chive && cd chive
curl -fsSLo docker-compose.yml https://raw.githubusercontent.com/ghostitsolutions/chive/main/examples/compose.default.yml
mkdir -p data logs && sudo chown 1000:1000 data logs
docker compose up -d
```

Open `http://<host>:5000`: the setup page creates the first administrator. For the chiseled image use
[`examples/compose.chiseled.yml`](examples/compose.chiseled.yml) instead.

Keep the `data` folder: it holds the configuration, history, keys and the license binding. Without it every recreated
container is a new installation. Run one container per data folder.

## Updating

```bash
docker compose pull
docker compose up -d
```

CHIVE tells you on its About page when a new version is available; in a container it does not install updates itself.
Copy the `data` folder before an update if you want a way back.

## Verifying the images

Every published image is signed with [cosign](https://github.com/sigstore/cosign) and carries a signed SBOM (SPDX).
Verify with [`cosign.pub`](cosign.pub) from this repository (also at https://chive.cc/cosign.pub):

```bash
cosign verify --key cosign.pub ghcr.io/ghostitsolutions/chive:stable
cosign verify-attestation --key cosign.pub --type spdxjson ghcr.io/ghostitsolutions/chive:stable \
  | jq -r '.payload' | base64 -d | jq '.predicate.packages | length'
```

`cosign verify` prints the signed digest; pin it in production (`image: ghcr.io/ghostitsolutions/chive@sha256:…`) so a
moved tag cannot change what runs. An image whose signature does not verify against this key did not come from us.

Each build installs the current Ubuntu security updates, and we watch the packages of the published images for new
vulnerabilities and publish a fixed image when one needs it.

## Security and support

Report a vulnerability to **security@chive.cc** — the disclosure policy and the support period are at
https://hcm.chive.cc/.well-known/security-policy.md (contact details and PGP key:
https://hcm.chive.cc/.well-known/security.txt). Questions and support: support@ghost.cx.

---

*This repository is published from our internal source; pull requests here are not merged. Please contact us
instead.*
