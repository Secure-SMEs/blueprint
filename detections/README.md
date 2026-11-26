# Detections

Detection rules for the attacks that hit SMEs most, starting with identity and email.

**Status:** no rules yet. The backlog is agreed first (TRACKER P4-01), then rules are built and reviewed one at a time.

## Layout

```
detections/
├── templates/RULE_TEMPLATE.md   # copy this for every rule
├── rules/
│   ├── identity/                # Google Workspace and Microsoft 365 sign-in and admin activity
│   ├── email/                   # mailbox rules, forwarding, OAuth consent
│   └── endpoint/                # Windows and Linux, via the Wazuh agent
├── decoders/wazuh/              # decoders for log sources Wazuh does not parse out of the box
├── coverage.md                  # generated: rule → ATT&CK → CIS → test
└── LICENSE.Detection.Rules.md   # DRL 1.1
```

Each rule is a folder:

```
rules/<area>/<rule-name>/
├── rule.md      # ADS write-up (RULE_TEMPLATE.md)
├── sigma.yml    # the rule; source of truth
├── wazuh.xml    # Wazuh 4.x output, transitional (see decision D-006)
└── test.md      # Atomic Red Team test or manual test steps, and the expected alert
```

## Principles

- **Sigma is the source of truth**, written for Wazuh 5's native Sigma support. Wazuh 4.x XML is produced only while 4.x is the pinned version.
- **Every rule is tested in the lab** before it is merged, and the Validation table records it.
- **Rule IDs avoid collisions** with community rule sets such as SOCFortress, which can stop the Wazuh manager from starting.
- **Templates only.** Rules are starting points for others to tune. No production results or tuning history from real environments.
- **Identity and email first**, because that is where SMEs lose money.

## Licence

Rules are licensed under the [Detection Rule License 1.1](LICENSE.Detection.Rules.md).
