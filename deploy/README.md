# Deploy

Deployment files for Tier 1 and Tier 2. Tier 0 needs no deployment files; its guides are in [`docs/tier0-essentials`](../docs/tier0-essentials/README.md).

**Status:** planned. Phase 5 and Phase 6.

| Folder | Will contain |
|---|---|
| `compose/` | Docker Compose stacks: Wazuh one-box, MeshCentral, DFIR-IRIS, Velociraptor, parsedmarc |
| `ansible/` | Roles: base hardening, UPS and graceful shutdown (NUT), Wazuh agent, restic backups, low-bandwidth profile |
| `scripts/windows/` | PowerShell for the Windows baseline: Defender settings, LAPS, winget updates |

Rules for everything in this folder:

- Versions are pinned to [versions.yaml](../versions.yaml).
- Every stack has an `.env.example`, never real secrets.
- Third-party images are pulled from upstream, never rebuilt or bundled.
- Every stack documents its disk, RAM and bandwidth needs, and how to recover after a power cut.
