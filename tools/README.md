# Tools

Helper scripts for maintaining the repo.

**Status:** planned.

| Tool | Purpose | Tracker |
|---|---|---|
| Mapping validator | Checks `mapping.yaml` against `schema.json` | P0-20 |
| Control map generator | Builds `docs/control-map/` from `mapping.yaml` | after P0-12 |
| Sanitisation check | Flags real-looking IPs, emails, domains and tenant IDs in PRs | P0-21 |
| Coverage generator | Builds `detections/coverage.md` (rule → ATT&CK → CIS → test) | P4-03 |
| Sigma lint and conversion | Validates Sigma rules and produces Wazuh output | P4-04 |
