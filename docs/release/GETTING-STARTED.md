# Getting started with Tether for AVD (beta)

Tether for AVD runs Azure Virtual Desktop session hosts on your own hypervisors — Proxmox VE, Hyper-V or vSphere. It builds golden images, clones and domain-joins hosts, hybrid-joins them to Entra, onboards them to Azure Arc, and registers them in your AVD host pools.

This guide gets a single Tether server running. Allow 15 minutes.

## What you need

**A Docker host**
- Linux with Docker Engine 24+ and the Compose plugin
- 4 vCPU, 8 GB RAM, 40 GB disk (plus space for golden images, typically 20–60 GB each)
- Network access to your hypervisor, a domain controller, and the internet (Azure, Microsoft downloads)

**Access to configure during setup** (none needed to install)
- A hypervisor account (Proxmox API token, Hyper-V host admin, or vCenter account)
- An Active Directory account that can join computers to an OU
- An Azure subscription where you can create resources, and an Entra admin to grant consent

## 1. Get the install files

```bash
mkdir tether-for-avd && cd tether-for-avd
curl -fsSLO https://raw.githubusercontent.com/Mauvlans/tether-for-avd/main/deploy/compose.yml
curl -fsSL  https://raw.githubusercontent.com/Mauvlans/tether-for-avd/main/deploy/.env.example -o .env
```

## 2. Configure

Edit `.env` and set the three required values:

```bash
POSTGRES_PASSWORD=<output of: openssl rand -base64 24>
TETHER_TLS_HOSTNAMES=tether.contoso.local,192.0.2.10
TETHER_GUEST_URL=https://192.0.2.10:9443
```

- `TETHER_TLS_HOSTNAMES` — every name and IP people and build VMs use to reach this server. Tether issues its own certificate for exactly these.
- `TETHER_GUEST_URL` — the HTTPS address build VMs use to reach Tether. Use an address your build network can route to.

Ports default to **9080** (HTTP) and **9443** (HTTPS). Change `TETHER_HTTP_PORT` / `TETHER_HTTPS_PORT` if those are taken.

## 3. Start

> The beta image is private, so your GitHub account needs access to it. Create a
> [classic personal access token](https://github.com/settings/tokens/new?scopes=read:packages&description=tether-for-avd-pull)
> with only the `read:packages` scope, then sign in once on this host and paste it as the password:
> `docker login ghcr.io -u <your-github-username>`

```bash
docker compose up -d
docker compose ps
```

Three containers start: `tether` (portal, workers and scheduler), `db` and `cache`. All should report `healthy` within about a minute.

## 4. First sign-in

Open `https://<your-host>:9443`. Your browser will warn about the certificate. That is expected: Tether issued it from its own CA. Proceed, or import Tether's CA into your trust store later.

The setup wizard creates the owner account. Its email must use a regular domain; `.local` addresses are rejected.

- **Evaluation** installs reached from a private network don't need a token.
- **Pilot** and **production** installs ask for the one-time bootstrap token, printed on first boot:

```bash
docker compose logs tether | grep -A3 "FIRST BOOT"
# or, any time before it is used:
docker compose exec tether cat /var/lib/tether/bootstrap-token.txt
```

First run also creates a **break-glass account** and shows its password **once**. Store it somewhere safe; it's how you recover if sign-in breaks.

## 5. Connect your environment

The wizard walks through, in order (only the first is required to finish setup):

1. **Azure** — sign in with Microsoft; Tether creates its app registration and grants it the permissions it needs.
2. **Hypervisor** — Proxmox, Hyper-V or vSphere connection details.
3. **Active Directory** — domain, join account, target OU.

Then follow **Getting started** on the dashboard: build an image, create a host pool, and deploy session hosts.

**Building on Proxmox:** upload a Windows 11 or Server 2025 ISO when you create the image. Tether adds the drivers and sends it to your cluster, so it needs about three times the ISO's size in free disk. The first build downloads the VirtIO drivers from fedorapeople.org. If this server can't reach it, upload `virtio-win-0.1.285.iso` under **Images → Media** first.

**Who can sign in:** session hosts are joined to your domain, so assign users or groups that exist in Active Directory and sync to Entra ID. An Entra-only account can be assigned, but its connection fails with "We couldn't connect to the gateway because of an error."

**Removing hosts:** open **Deployments** and choose **Remove** on a host, or on the deployment to remove all of its hosts. This deletes the VMs and can't be undone.

## License

Tether for AVD ships with a free **Community** license: no end date, no limits, no support. See **Settings → License**. Support keys are available from Mauvtek.

Use is governed by the [Community License Agreement (draft)](EULA-COMMUNITY-DRAFT.md).

## Upgrading

```bash
# set TETHER_VERSION in .env to the new version, then:
docker compose pull && docker compose up -d
```

Check the [release notes](RELEASE-NOTES.md) first. Database migrations run automatically on start. Back up the `db` and `state` volumes first.

## Backing up

Everything Tether keeps is in three volumes: `db` (configuration and history), `state` (encryption key, certificates), `forge` (golden images). **The `state` volume holds the master key: without it, the database's stored credentials cannot be decrypted.** Back up both together.

## Uninstalling

```bash
docker compose down        # stops; keeps your data
docker compose down -v     # ALSO DELETES all data volumes
```

Tether doesn't delete anything in Azure or on your hypervisors when you uninstall. Remove your deployments in the portal first if you want their session hosts gone.
