# Tier 1: Visibility

**For:** SMEs with a named operator (a partner, an MSP or trained staff), or roughly 50+ endpoints. See [decision D-005](../decisions/README.md).

**Infrastructure:** one mini-PC (4–8 cores, 16 GB RAM, 500 GB SSD) on a UPS with graceful shutdown.

**Status:** planned. Phase 5.

## What it adds

- **Wazuh 4.14.x** in a one-box install: log collection, file integrity monitoring, vulnerability detection and CIS benchmark checks, with Google Workspace and Microsoft 365 audit logs
- **MeshCentral** for remote support
- Optional: parsedmarc, CrowdSec, OPNsense with Suricata, Greenbone monthly scans

## What it must ship with

Small Wazuh installs most often fail by quietly filling their disk. Tier 1 is not published until it includes, by default:

- disk-usage alerting and index retention
- a low-bandwidth profile for feed updates
- a tested recovery after a hard power cut
- an operator checklist: who looks at it, how often, and what they check

Wazuh 5.0 is evaluated separately because it needs a fresh install rather than an upgrade.
