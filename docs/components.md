# Components

Every tool the blueprint uses or considered, with its status. A tool earns a place by being free (or free enough), licensed for the uses this project needs, and tested in the lab.

**Status:** `core` (default path) · `optional` (useful, not required) · `partner` (needs a named operator) · `excluded` (see reason)

**Licence check:** `verified` (date confirmed on the project's own page) · `unverified` (re-check before release; TRACKER P0-15)

## Tier 0: Essentials

| Component | Role | Status | Licence / terms | Check | Notes |
|---|---|---|---|---|---|
| Google Workspace security controls | MFA, context-aware access, basic endpoint management | core (Profile A) | Included in Business plans | unverified | Advanced endpoint management needs Business Plus |
| Microsoft 365 security controls | MFA, Security Defaults, Conditional Access, Intune | core (Profile B) | Intune and Conditional Access need Business Premium | unverified | |
| Payment verification procedure | Stops payment-change fraud | core | Project content | n/a | Highest-value non-technical control |
| DMARC with hosted reporting | Stops exact-domain spoofing | core | Free hosted options vary | unverified | parsedmarc self-hosting is Tier 1 optional |
| Action1 Free | Patching, software inventory, vulnerability reports | core | Free for 200 endpoints; terms can change | unverified | Record vendor-cloud data location for GAID |
| restic | Backups | core | BSD-2-Clause | unverified | Offline or immutable copy required |
| Microsoft Defender Antivirus | Built-in antivirus with tamper protection | core | Included in Windows | n/a | |
| Windows LAPS | Rotating local admin passwords | core | Included in Windows | n/a | Needs Entra ID or AD |
| Bitwarden | Password manager | core | Hosted service; free and paid plans | unverified | Hosted by default; self-hosting is optional |
| CISA ScubaGoggles | Google Workspace posture check | core (Profile A) | cisagov open source | unverified | v1.1.0 checked 2026-11-25 |
| CISA ScubaGear | Microsoft 365 posture check | core (Profile B) | cisagov open source | unverified | v2.0 checked 2026-11-25 |
| Maester | Microsoft 365 continuous checks | optional (Profile B) | MIT | verified 2026-11-25 | 3.0 preview has breaking changes |
| Headwind MDM Community | Company-owned Android | optional | Apache-2.0 | verified 2026-11-25 | Self-hosted; no BYOD work profiles in Community |
| ManageEngine Endpoint Central Free | Cross-platform management, 25 devices | optional | Free edition | unverified | Fallback for M365 tenants without Intune |
| Miradore Free | Small mobile fleets | optional | Free plan, 50 devices | unverified | Free tier has been cut twice; don't depend on it |

## Tier 1: Visibility

| Component | Role | Status | Licence / terms | Check | Notes |
|---|---|---|---|---|---|
| Wazuh 4.14.x | SIEM/XDR, file integrity, vulnerability detection, CIS benchmarks | partner | GPLv2 (manager, agent); Apache-2.0 (indexer, dashboard) | verified 2026-11-25 | Ship with disk alerting and retention |
| MeshCentral | Remote support | optional | Apache-2.0 | unverified | |
| CrowdSec | Blocklists for internet-facing servers | optional | MIT | unverified | |
| parsedmarc | DMARC report analysis | optional | Apache-2.0 | unverified | |
| OPNsense + Suricata | Firewall and IDS appliance | optional | BSD | unverified | Many SMEs use ISP routers or mobile hotspots |
| Greenbone Community Edition | Vulnerability scanning | optional | GPL | verified 2026-11-25 | Heavy feed syncs; monthly at most |
| Fleet | osquery-based device management | optional | MIT core | unverified | For technical admins and MSPs |
| GoPhish | Phishing simulation | optional | MIT | unverified | Weak evidence for simulations; low release activity |

## Tier 2: Respond

| Component | Role | Status | Licence / terms | Check | Notes |
|---|---|---|---|---|---|
| Velociraptor | Offline evidence collection | partner | AGPL-3.0 | unverified | Link to upstream; do not bundle |
| DFIR-IRIS 2.4.x | Case management | partner | LGPL-3.0 | verified 2026-11-25 | Re-assess when Wazuh 5.0 case management is GA |
| Shuffle | Automation | optional | AGPL-3.0 | unverified | Most SMEs need only a few automations |
| MISP | Threat intelligence sharing | optional | AGPL-3.0 | unverified | Partner or MSP level only |

## Excluded

| Component | Reason |
|---|---|
| TheHive Community Edition | Non-commercial use only, two users, one organisation |
| Tactical RMM | Licence restricts paid installation and managed services |
| Graylog Open | SSPL licence and heavier stack |
| Security Onion | Elastic License components and heavy hardware needs |
| OpenCTI | Heavy for SMEs; curated feeds through Wazuh lists are enough |
| HELK | Research platform that never left alpha |
| Self-hosted identity provider as a default | A single point of failure on unreliable power; use the suite's identity instead (Authentik or Keycloak stay optional for SMEs with no suite) |
