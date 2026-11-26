# Roadmap

This is the plan. [TRACKER.md](TRACKER.md) breaks each phase into small tasks.

## How we work

- **One task at a time.** Each task in the tracker is small enough for an evening or a weekend, and has a clear "done when".
- **Finish before starting.** A phase closes when its exit criteria are met, not when its tasks are ticked.
- **Detections are built one rule at a time**, discussed and reviewed before the next one starts.
- **Re-verify before publishing.** Versions, prices and free-tier limits change. Each release re-checks them ([versions.yaml](versions.yaml), [docs/components.md](docs/components.md)).
- **Decisions are written down** in [docs/decisions](docs/decisions/README.md) so the reasoning survives.

Timings are indicative. This is a part-time project.

## Phase 0: Foundations

**Goal:** a public home for the project and a reviewed control map.

- GitHub organisation, this repo and the org profile repo live
- `mapping.yaml` covering all 56 CIS v8.1 IG1 safeguards, with Tier 0 components mapped
- Start-here guide and profile decision tree
- Components and versions re-verified
- Launch post on the LinkedIn Page

**Exit criteria:** mapping reviewed by two or three peers; repo public; launch post out.

**Indicative timing:** 4–6 weeks.

## Phase 1: Tier 0, Google Workspace track (Profile A)

**Goal:** a Google Workspace SME can complete Tier 0 from the guides alone.

Built in the evidence order:

1. MFA everywhere, with passkeys or security keys for admins and finance staff
2. Payment-change verification and dual approval (suite-agnostic, shared by all tracks)
3. DMARC to `p=reject`
4. Patching with Action1 and closing exposed services (RDP, VPN, edge devices)
5. Backups with an offline or immutable copy and a quarterly restore drill
6. Device management (Google basic endpoint management; Headwind MDM for company-owned Android), Defender, LAPS, password manager
7. Monthly posture check with CISA ScubaGoggles

Plus routines, the first playbooks (lost phone, Google account takeover, payment fraud) and the first staff micro-module.

**Exit criteria:** full Profile A deployed in the lab and at one friendly SME in under two days.

**Indicative timing:** 2–3 months.

## Phase 2: Tier 0, Microsoft 365 track (Profile B) and no-suite path (Profile C)

**Goal:** the same outcome for Microsoft 365 shops, and a clear route for businesses on consumer Gmail and WhatsApp.

- MFA, Security Defaults or Conditional Access, Intune or the free fallback
- Monthly posture check with CISA ScubaGear and Maester
- M365 account takeover playbook
- Profile C: move-to-a-business-suite guide and interim controls

**Exit criteria:** Profile B deployed in the lab; Profile C guide reviewed by a non-technical owner.

**Indicative timing:** 2 months.

## Phase 3: Tier 0 pilot

**Goal:** evidence that Tier 0 gets implemented and stays implemented.

- 3–5 Nigerian SMEs, including one micro-business with no IT person
- Baseline, then re-measure at 30 and 90 days: MFA coverage, payment call-backs in use, DMARC policy, patch latency, restore test result, IT hours per month, incidents
- Publish anonymised results

**Exit criteria:** at least 90% MFA coverage, patch latency under 14 days, and a successful restore test at each SME; results published.

**Indicative timing:** 3–4 months (runs alongside Phase 4).

## Phase 4: Identity and email detection content

**Goal:** a small, tested set of detections for the attacks that hit SMEs most.

- Sigma as the source of truth, written for Wazuh 5's native Sigma support, with Wazuh 4.x XML as a transitional output
- Google Workspace and Microsoft 365 audit logs first (inbox forwarding rules, MFA changes, OAuth consent, impossible travel)
- ADS write-up and a lab test for every rule
- Agreed backlog first, then one rule at a time

**Exit criteria:** first set of rules validated in the lab, coverage report generated.

## Phase 5: Tier 1, partner-run visibility

**Goal:** a one-box monitoring stack that a named operator can run without silent failures.

- Wazuh 4.14.x one-box with disk alerting and index retention by default
- UPS and graceful shutdown, low-bandwidth profile, MeshCentral for remote support
- Tested recovery after a hard power cut
- Wazuh 5.0 evaluated on a separate branch (fresh install, no in-place upgrade)
- Operator model: who runs it, how often, what they check

**Exit criteria:** fresh install in under 2 hours; documented restore after power loss.

## Phase 6: Tier 2 and sustainability

**Goal:** response capability through partners, and a project that outlives one maintainer.

- Velociraptor as an offline evidence collector; ransomware first-hour playbook
- "Secure SMEs Baseline": an attestation backed by automated reports, for buyers to ask of suppliers
- Partners: CyberSafe Foundation, Microsoft and Google resellers, telcos with SME security offers
- At least one co-maintainer
- Country profiles for Kenya, South Africa and Ghana

**Exit criteria:** first partner delivery; co-maintainer active; contributor guide tested by a new contributor.
