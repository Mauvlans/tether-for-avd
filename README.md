# Tether for AVD — install kit

**Tether for AVD** is an on-premises control plane for Azure Virtual Desktop session hosts on Proxmox VE, Hyper-V and vSphere. This repository holds the install kit and documentation. The product source is private.

**Status: beta.** The container image is private during the beta, so you need access from Mauvtek to pull it.

## Install

Follow **[Getting started](docs/release/GETTING-STARTED.md)**. It takes about 15 minutes and runs three containers:

| Container | Image | Purpose |
|---|---|---|
| `tether` | `ghcr.io/mauvlans/tether-for-avd` | Portal, workers and scheduler |
| `db` | `postgres:17` | Configuration and history |
| `cache` | `valkey/valkey:8` | Job queue and live logs |

Current version: `1.0.0-beta.6` ([release notes](docs/release/RELEASE-NOTES.md))

## License

Copyright © 2026 Mauvtek. All rights reserved. Tether for AVD is proprietary software. Its use will be governed by the Community License Agreement, currently a [draft](docs/release/EULA-COMMUNITY-DRAFT.md).

## Trademarks

Tether for AVD is not affiliated with, endorsed by or supported by Microsoft. Microsoft, Azure, Azure Virtual Desktop, Microsoft Entra and Hyper-V are trademarks of the Microsoft group of companies. Other product names belong to their owners and are used only to describe compatibility.
