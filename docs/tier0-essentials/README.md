# Tier 0: Essentials

**For:** every SME. **Infrastructure:** none.

**Status:** planned. Built in Phase 1 (Google Workspace) and Phase 2 (Microsoft 365, no suite).

## The order, and why

The order follows where small businesses lose money ([evidence](../evidence.md), [decision D-003](../decisions/README.md)).

| # | Control | Stops | CIS IG1 (indicative) |
|---|---|---|---|
| 1 | MFA for everyone; passkeys or security keys for admins and finance | Account takeover | 6.3, 6.5 |
| 2 | Payment-change verification and dual approval | Invoice and payment fraud | 14.x (process) |
| 3 | DMARC at `p=reject` | Spoofed email from your domain | 9.5 (an IG2 safeguard, brought forward) |
| 4 | Patching and closing exposed services | Exploited vulnerabilities | 7.3, 7.4 |
| 5 | Backups with an offline or immutable copy, restore-tested quarterly | Ransomware, accidental loss | 11.2, 11.4 |
| 6 | Device management, Defender, LAPS, password manager | Lost devices, malware, reused passwords | 4.x, 5.2, 10.1 |
| ✓ | Monthly posture check (ScubaGoggles, ScubaGear, Maester) | Settings drifting back | 4.1 |

CIS references here are indicative until the mapping is reviewed (TRACKER P0-09 to P0-12).

## Tracks

- [Google Workspace (Profile A)](google-workspace/README.md)
- [Microsoft 365 (Profile B)](microsoft-365/README.md)
- [No business suite yet (Profile C)](no-suite/README.md)
- [Shared, suite-agnostic guides](shared/README.md): payment verification, DMARC, patching, backups, Windows baseline, password manager
