# Decision log

Each decision records what was decided, why, and what would make us revisit it. New decisions are added at the bottom with the next number. A decision is changed by adding a new one that supersedes it, not by editing history.

## D-001: One main repo plus the org profile repo

- **Date:** 2026-11-25
- **Decision:** Everything lives in `secure-smes/blueprint`. The `secure-smes/.github` repo holds the org profile and shared community files.
- **Why:** one maintainer, one issue tracker, one release, one CI.
- **Revisit when:** detections or training gain their own regular contributors or consumers.

## D-002: Licensing

- **Date:** 2026-11-25
- **Decision:** Apache-2.0 for code, CC BY-SA 4.0 for documentation, DRL 1.1 for detection rules. Third-party tools are linked, never bundled.
- **Why:** permissive code licence for reuse by MSPs; share-alike keeps improvements to the guides open; DRL matches SigmaHQ conventions. Not bundling AGPL code keeps a future managed service clean.
- **Revisit when:** a partner needs different terms.

## D-003: Tier 0 is ordered by loss data

- **Date:** 2026-11-25
- **Decision:** Tier 0 order is (1) MFA, phishing-resistant for admins and finance, (2) payment verification, (3) DMARC `p=reject`, (4) patching and closing exposed services, (5) offline or immutable backups with restore drills, (6) device management, Defender, LAPS, password manager. A monthly posture check runs across all of it.
- **Why:** BEC and funds transfer fraud lead insurance claims; credentials and unpatched systems lead ransomware root causes; backups often fail on the day. See [evidence](../evidence.md).
- **Revisit when:** pilot data or new Africa-specific loss data shows a different pattern.

## D-004: Tier 0 needs no servers

- **Date:** 2026-11-25
- **Decision:** Tier 0 uses the SME's Google Workspace or Microsoft 365 tenant and free cloud agents. Self-hosted identity, parsedmarc and GoPhish are not part of Tier 0.
- **Why:** power and bandwidth are unreliable, and a part-time IT person cannot also run servers.
- **Revisit when:** never for the default path; individual SMEs can add optional modules.

## D-005: Tier 1 is partner-run, not a DIY default

- **Date:** 2026-11-25
- **Decision:** Tier 1 is recommended only where there is a named operator (partner, MSP, or trained staff) or roughly 50+ endpoints. It ships with disk alerting, index retention and a tested power-loss recovery.
- **Why:** self-hosted SIEMs fail quietly in small organisations, and there is no evidence that part-time staff sustain them.
- **Revisit when:** the pilot shows an SME sustaining Tier 1 without help.

## D-006: Sigma is the source of truth for detections

- **Date:** 2026-11-25
- **Decision:** Rules are written in Sigma, targeting Wazuh 5's native Sigma support. Wazuh 4.x XML is a transitional output. Identity and email detections come first. Rules are built one at a time with an ADS write-up and a lab test. Rule IDs avoid collisions with community rule sets such as SOCFortress.
- **Why:** portable, reviewable rules; Wazuh 5.0 needs a fresh install and changes the rule format; identity and email are where SMEs lose money.
- **Revisit when:** Wazuh 5.0 reaches general availability.

## D-007: Excluded tools

- **Date:** 2026-11-25
- **Decision:** TheHive Community Edition, Tactical RMM, Graylog Open, Security Onion, OpenCTI and HELK are excluded. GoPhish is optional only. See [components](../components.md).
- **Why:** licence conflicts with commercial or managed use, heavy infrastructure, or weak evidence of value.
- **Revisit when:** a licence or footprint changes.

## D-008: Reuse existing posture checkers

- **Date:** 2026-11-25
- **Decision:** Use CISA ScubaGoggles (Google Workspace), CISA ScubaGear and Maester (Microsoft 365) for posture checks, and map their results to `mapping.yaml`. Don't write our own tenant checks.
- **Why:** they are maintained, widely used and aligned to published baselines.
- **Revisit when:** a check the SME needs is missing; then contribute it upstream first.

## D-009: The pilot measures implementation

- **Date:** 2026-11-25
- **Decision:** Pilot SMEs are measured at baseline, 30 and 90 days on implemented controls (MFA coverage, payment call-backs in use, DMARC policy, patch latency, restore test, IT hours, incidents). Attendance and quiz scores are not success measures. One pilot SME is a micro-business with no IT person.
- **Why:** existing programmes report reach, not implementation. Verified outcomes are the gap this project can fill.
- **Revisit when:** pilot design review (TRACKER P3-01).
