# Tracker

Small tasks, worked one at a time. The plan behind them is in [ROADMAP.md](ROADMAP.md).

**Status:** `todo` · `doing` · `done` · `parked`

**Rules**

- Keep only one task in `doing`.
- A task is done when its "Done when" is true, not when the work feels finished.
- Later phases are listed at a coarser level. Break them down when the phase starts.
- Each detection rule gets its own row when it is started, never in batches.
- Once the repo is public, these rows can move to GitHub Issues and a Project board. Until then, this file is the source of truth.

## Phase 0: Foundations

| ID | Task | Status | Depends on | Done when |
|---|---|---|---|---|
| P0-01 | Create the `secure-smes` GitHub organisation | done | | Org exists with logo and description |
| P0-02 | Push this scaffold to `secure-smes/blueprint` | done | P0-01 | Repo visible with README rendering correctly |
| P0-03 | Push the org profile repo (`secure-smes/.github`) | todo | P0-01 | Profile README shows on the org page |
| P0-04 | Set repo description, topics and social preview image | todo | P0-02 | Banner shows when the repo link is shared |
| P0-05 | Enable Issues and Discussions; protect `main` | todo | P0-02 | Direct pushes to `main` blocked; PRs required |
| P0-06 | Add the GitHub org link to the LinkedIn Page website field | todo | P0-01 | Link works from the Page |
| P0-07 | List all 56 CIS v8.1 IG1 safeguards (ID and title) in `mapping/cis-ig1.yaml`, from the official CIS document | todo | | 56 entries, each checked against the source |
| P0-08 | Write `mapping/schema.json` and validate the example entry against it | todo | | Validation passes locally |
| P0-09 | Map every Tier 0 component in `mapping.yaml` to IG1 safeguards | todo | P0-07, P0-08 | Every Tier 0 row in docs/components.md has a mapping entry |
| P0-10 | Add NIST CSF 2.0 subcategories to Tier 0 entries | todo | P0-09 | Every Tier 0 entry has at least one CSF reference |
| P0-11 | Add NDPA 2023 / GAID 2025 references to Tier 0 entries, checked against the official NDPC text | todo | P0-09 | Each reference cites a section of the official text |
| P0-12 | Get the mapping reviewed by 2–3 peers | todo | P0-11 | Review comments resolved |
| P0-13 | Write the owner guide in `docs/start-here/README.md` (v1) | todo | | A non-technical reader can explain the three tiers back |
| P0-14 | Write the profile decision tree (`docs/start-here/choose-your-profile.md`) | todo | | Every SME lands in exactly one of Profiles A, B or C |
| P0-15 | Re-verify every `unverified` licence and version in docs/components.md and versions.yaml | todo | | No `unverified` entries left for Tier 0 components |
| P0-16 | Confirm the current Action1 free-tier terms on the vendor site | todo | | Terms and check date recorded in docs/components.md |
| P0-17 | Draft and publish the launch post on the LinkedIn Page | todo | P0-02 | Post live with repo link |
| P0-18 | Set up the MkDocs Material docs site on GitHub Pages | todo | P0-02 | Site builds from `docs/` on every push to `main` |
| P0-19 | CI: Markdown lint and link check | todo | P0-02 | Workflow runs on PRs and passes |
| P0-20 | CI: validate `mapping.yaml` against the schema | todo | P0-08 | Workflow fails on an invalid entry |
| P0-21 | CI: sanitisation check (flag real-looking IPs, emails, domains, tenant IDs) | todo | P0-02 | A test PR with a planted IP is flagged |

## Phase 1: Tier 0, Google Workspace track

| ID | Task | Status | Depends on | Done when |
|---|---|---|---|---|
| P1-01 | Guide: enforce 2-Step Verification; passkeys or security keys for admins and finance | todo | P0-14 | Followed end to end on a test tenant |
| P1-02 | Guide: payment-change verification and dual approval (shared, suite-agnostic) | todo | | Reviewed by someone who handles payments |
| P1-03 | Playbook: payment fraud, "call your bank within the hour" | todo | P1-02 | Includes Nigerian bank contact routes and NDPC 72-hour check |
| P1-04 | Guide: DMARC from `none` to `quarantine` to `reject`, with a hosted reporting option | todo | | Test domain reaches `p=reject` without lost mail |
| P1-05 | Guide: Action1 setup for patching | todo | P0-16 | Test endpoints patched and reported |
| P1-06 | Guide: external exposure check (RDP, VPN, edge devices) | todo | | Checklist plus free scan method documented |
| P1-07 | Guide: restic backups with an offline or immutable copy | todo | | Backup and restore both demonstrated in the lab |
| P1-08 | Template: quarterly restore drill record | todo | P1-07 | Template used once in the lab |
| P1-09 | Guide: Google basic endpoint management (Profile A) | todo | | Android and iOS test devices enrolled |
| P1-10 | Guide: Headwind MDM Community for company-owned Android | todo | | Test device enrolled by QR and policy applied |
| P1-11 | Guide: Defender with tamper protection, plus Windows LAPS | todo | | Settings verified on a test Windows device |
| P1-12 | Guide: Bitwarden rollout for a small team | todo | | Shared vault and offboarding steps tested |
| P1-13 | Posture check: run CISA ScubaGoggles and map results to `mapping.yaml` | todo | P0-09 | Report generated and mapped for the test tenant |
| P1-14 | Routines: weekly 15-minute and monthly 1-hour checklists (Google) | todo | P1-01 to P1-13 | Run once in full on the test tenant |
| P1-15 | Playbook: lost or stolen phone | todo | P1-09 | Tested with a test device |
| P1-16 | Playbook: Google account takeover | todo | P1-01 | Walked through on the test tenant |
| P1-17 | Staff micro-module: payment-change scams (10 minutes, WhatsApp-friendly) | todo | P1-02 | Reviewed by one non-technical reader |
| P1-18 | Full Profile A run in the lab, timed | todo | P1-01 to P1-16 | Completed in under two days |
| P1-19 | Profile A at one friendly SME | todo | P1-18 | Exit criteria in ROADMAP met |

## Phase 2: Tier 0, Microsoft 365 track and no-suite path

| ID | Task | Status | Depends on | Done when |
|---|---|---|---|---|
| P2-01 | Guide: MFA, Security Defaults and Conditional Access | todo | P0-14 | Followed end to end on a test tenant |
| P2-02 | Guide: Intune basics, and the free fallback for tenants without it | todo | | Test devices enrolled |
| P2-03 | Posture check: CISA ScubaGear and Maester | todo | P0-09 | Reports generated and mapped |
| P2-04 | Playbook: Microsoft 365 account takeover | todo | P2-01 | Walked through on the test tenant |
| P2-05 | Routines (Microsoft 365) | todo | P2-01 to P2-03 | Run once in full |
| P2-06 | Profile C: move-to-a-business-suite guide and interim controls | todo | | Reviewed by a non-technical owner |
| P2-07 | Staff micro-modules: SIM swap; WhatsApp Business takeover | todo | | Reviewed by one non-technical reader |
| P2-08 | Full Profile B run in the lab, timed | todo | P2-01 to P2-05 | Completed in under two days |

## Phase 3: Pilot (break down when the phase starts)

| ID | Task | Status | Depends on | Done when |
|---|---|---|---|---|
| P3-01 | Pilot design: consent, data handling, metrics, measurement method | todo | P1-19 | Reviewed by a peer |
| P3-02 | Recruit 3–5 SMEs, including one micro-business with no IT person | todo | P3-01 | Signed consent from each |
| P3-03 | Baseline, deploy Tier 0, re-measure at 30 and 90 days | todo | P3-02 | All three measurements recorded per SME |
| P3-04 | Publish anonymised results and write-up | todo | P3-03 | Results in the repo; post on LinkedIn and Medium |

## Phase 4: Detection content (break down when the phase starts)

| ID | Task | Status | Depends on | Done when |
|---|---|---|---|---|
| P4-01 | Agree the detection backlog (identity and email first) | todo | | Backlog discussed and ordered |
| P4-02 | Lab: Google Workspace and Microsoft 365 audit logs flowing into Wazuh | todo | | Events visible for a test sign-in |
| P4-03 | Coverage report generator (rule → ATT&CK → CIS → test) | todo | | `detections/coverage.md` generated |
| P4-04 | CI: Sigma lint | todo | | Workflow fails on an invalid rule |

## Phase 5: Tier 1 (break down when the phase starts)

| ID | Task | Status | Depends on | Done when |
|---|---|---|---|---|
| P5-01 | Wazuh 4.14.x one-box with disk alerting and index retention | todo | | Disk-pressure alert fires in the lab |
| P5-02 | UPS and graceful shutdown, plus recovery after a hard power cut | todo | P5-01 | Recovery documented and tested |
| P5-03 | Low-bandwidth profile | todo | P5-01 | Monthly data use measured |
| P5-04 | Operator model for Tier 1 | todo | | Reviewed by a prospective operator |
| P5-05 | Wazuh 5.0 evaluation branch | todo | | Fresh install and agent move tested |

## Phase 6: Tier 2 and sustainability (break down when the phase starts)

| ID | Task | Status | Depends on | Done when |
|---|---|---|---|---|
| P6-01 | Velociraptor offline collector guide; ransomware first-hour playbook | todo | | Collection tested in the lab |
| P6-02 | Secure SMEs Baseline attestation spec | todo | P3-04 | Spec reviewed by one prospective buyer |
| P6-03 | Partner outreach | todo | P3-04 | First partner conversation held |
| P6-04 | Recruit a co-maintainer | todo | | Co-maintainer has merged a PR |
| P6-05 | Country profiles: Kenya, South Africa, Ghana | todo | | Each reviewed by someone in-country |
| P6-06 | Check Ghana Cyber Security Authority licensing before offering services in Ghana | todo | | Requirement confirmed from the official source |
