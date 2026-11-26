<p align="center">
  <img src="assets/brand/logo-300.png" alt="Secure SMEs logo" width="140">
</p>

# Secure SMEs Blueprint

**Open-source security for SMEs: practical blueprints, detection content and playbooks small teams can actually run.**

[![Code: Apache-2.0](https://img.shields.io/badge/code-Apache--2.0-blue.svg)](LICENSE)
[![Docs: CC BY-SA 4.0](https://img.shields.io/badge/docs-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE-docs)
[![Rules: DRL 1.1](https://img.shields.io/badge/rules-DRL%201.1-orange.svg)](detections/LICENSE.Detection.Rules.md)
![Status: Phase 0](https://img.shields.io/badge/status-phase%200%20(foundations)-yellow.svg)

> **Status:** early. The structure, plan and decisions are in place. Guides, deployments and detections arrive one task at a time; see [ROADMAP.md](ROADMAP.md) and [TRACKER.md](TRACKER.md). Nothing here is ready for production yet.

## Why this exists

Small businesses face the same attacks as large enterprises, without a security team, a large budget or the time to work out where to start. Free security tools already exist. The hard part is knowing which ones to use, how to set them up, and what to do when something goes wrong. That is where most guides stop, and that is where this project starts.

The project is built for SMEs everywhere, with a particular focus on Nigeria and the rest of Africa: Android-first workforces, shared devices, unreliable power and bandwidth, card payment limits, and local data protection law.

## What the evidence says to do first

Losses at small businesses come mostly from email and payment fraud, stolen accounts, unpatched systems and backups that fail when needed. The blueprint is ordered by that evidence, not by which tools are most interesting. See [docs/evidence.md](docs/evidence.md).

## How it is organised

| Tier | What it is | Who it is for | Infrastructure |
|---|---|---|---|
| **Tier 0: Essentials** | MFA, payment verification, DMARC, patching, tested backups, device management, built-in antivirus, monthly posture checks | Every SME | None. Uses the Google Workspace or Microsoft 365 tenant you already pay for, plus free cloud agents |
| **Tier 1: Visibility** | One monitoring box (Wazuh), remote support, email report analysis | SMEs with a named operator (partner, MSP or trained staff) or roughly 50+ endpoints | One mini-PC on a UPS |
| **Tier 2: Respond** | Evidence collection, case management, response runbooks | Partner-led response | Same box or a small VM |

Tier 0 has three tracks: **Google Workspace**, **Microsoft 365**, and **no business suite yet**. Start at [docs/start-here](docs/start-here/README.md).

## Principles

1. **Serverless first.** Nothing in Tier 0 needs a server.
2. **Verify, don't assume.** Every control has a way to prove it is working, using existing checkers where they exist.
3. **Link, don't rebuild.** Reuse maintained projects (CISA ScubaGear and ScubaGoggles, Maester, the GCA toolkit) instead of copying them.
4. **Android counts.** Most staff devices in Nigeria are Android phones, so phones are in scope from day one.
5. **Built for real conditions.** Power cuts, costly bandwidth and a part-time IT person are design inputs, not edge cases.
6. **Every control maps to something.** CIS Controls v8.1 IG1 is the spine, with NIST CSF 2.0 and local law (Nigeria's NDPA 2023 and GAID 2025 first) alongside.
7. **Templates only.** Nothing in this repo describes a real organisation, network or person.

## What is in the repo

| Folder | Contents |
|---|---|
| [`docs/`](docs/README.md) | The blueprint itself: start-here guides, tiers, device management, routines, country profiles, decisions, evidence |
| [`mapping/`](mapping/README.md) | `mapping.yaml`, the single source of truth linking each component to CIS IG1, NIST CSF 2.0 and local law |
| [`deploy/`](deploy/README.md) | Docker Compose stacks, Ansible roles and scripts (Tier 1 and 2) |
| [`detections/`](detections/README.md) | Sigma rules with ADS write-ups, Wazuh conversions and test notes |
| [`playbooks/`](playbooks/README.md) | Step-by-step response guides for the incidents SMEs actually face |
| [`training/`](training/README.md) | Short modules for staff, owners and the IT person |
| [`lab/`](lab/README.md) | A test environment for checking everything before it is published |
| [`tools/`](tools/README.md) | Helper scripts (mapping generator, validation, sanitisation checks) |
| [`assets/brand/`](assets/brand/README.md) | Logo and banner |

## What this is not

- Not a product, and not a replacement for professional incident response.
- Not a compliance certificate. Mapping a control to a law shows where it helps; it is not legal advice.
- Not a list of every free tool. Each component earns its place or stays out ([docs/components.md](docs/components.md)).

## Getting involved

Read [CONTRIBUTING.md](CONTRIBUTING.md), then pick an open task from [TRACKER.md](TRACKER.md) or open an issue. Feedback from SME owners and IT staff in Africa is especially welcome.

To report a security problem in this repo, see [SECURITY.md](SECURITY.md).

## Licensing

| Content | Licence |
|---|---|
| Code, scripts, deployment files | [Apache-2.0](LICENSE) |
| Documentation, playbooks, training | [CC BY-SA 4.0](LICENSE-docs) |
| Detection rules in `detections/` | [Detection Rule License 1.1](detections/LICENSE.Detection.Rules.md) |

Third-party tools referenced here keep their own licences. The project links to them and does not redistribute them.

## Maintainer

Oluwatosin Ogunjimi ([GitHub](https://github.com/oluwatosinogunjimi) · [LinkedIn](https://www.linkedin.com/in/oluwatosin-ogunjimi/)). Follow the Secure SMEs LinkedIn Page for updates.
