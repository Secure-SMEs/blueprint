# Rule Title

<!--
Sections marked (ADS) follow Palantir's Alerting and Detection Strategy framework:
they record why the rule exists, where it is blind, and how it was proven to work.
The other sections record how to deploy it with Wazuh.
Templates only: no real IPs, hosts, users, tenants or organisations anywhere in this file.
-->

## Title

## Goal (ADS)
<!-- One sentence: the attacker behaviour this rule exists to catch. -->

## Description

## Control Mapping
<!-- CIS v8.1 safeguard(s) this rule supports. Must match an entry in mapping/mapping.yaml. -->
- CIS v8.1 safeguard(s):
- Blueprint tier: 0 | 1 | 2
- Profiles: A (Google Workspace) | B (Microsoft 365) | C (no suite)

## MITRE Mapping
<!-- Use the current ATT&CK release. Detection Strategy and Analytic IDs come from the technique's page (Detection section). Telemetry lists the log sources the rule uses and the MITRE analytic's log sources. -->
- ATT&CK version: v20 (Enterprise)
- Tactic: (TA00xx)
- Technique:
- Technique ID:
- Detection Strategy: DETxxxx
- Analytic: ANxxxx
- Telemetry:

## Strategy Abstract (ADS)
<!-- How the logic works, in plain words: which log source, which conditions, which exclusions. -->

## Technical Context (ADS)
<!-- What the telemetry looks like and what a real attack leaves behind in it. -->

## Blind Spots and Assumptions (ADS)
<!-- What this rule will miss, and what must be true for it to work (log source enabled, licence tier, ingestion delay). -->
-

## False Positives (ADS)
<!-- Known benign causes and how to recognise them. -->
-

## Severity
- Informational | Low | Medium | High
- Why:

## Sigma Rule
<!-- The full rule lives in sigma.yml in this folder. Paste the detection block here for readability. -->
```yaml
# Add detection block here
```

## Wazuh Deployment
- Wazuh version tested:
- Rule ID:
- Rule level:
- Groups:
- Decoder needed: yes | no (if yes, file in detections/decoders/wazuh/)

## Alert Fields
<!-- The fields an analyst needs on the alert, and where they come from. -->
- Account:
- Source IP:
- Device:
- Application / object:

## Validation (ADS)
<!-- One row per test. A rule is only "validated" once it has fired on a known-bad test in the lab. Lab results only; never production results. -->
| Date | Method | Environment | Result |
|------|--------|-------------|--------|
| YYYY-MM-DD | e.g. Atomic Red Team test, manual replay | Lab | Fired / Did not fire / Partial |

## Recommended Actions
- Playbook: (link to the relevant file in playbooks/)
- Triage: [Triage Trees](https://oluwatosinogunjimi.github.io/soc-triage-trees/)
-

## Tuning Notes
<!-- Generic tuning guidance for adopters, not a record of any real environment. -->
| Date | Change | Reason |
|------|--------|--------|
| YYYY-MM-DD | Initial version | Baseline |
