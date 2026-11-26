# Contributing

Thanks for helping. This project is small and part-time, so a few rules keep it manageable.

## Before you start

1. Check [TRACKER.md](TRACKER.md) (or the Issues board, once it exists) for the task. If it is not there, open an issue first so we can agree on it.
2. Read the relevant decision in [docs/decisions](docs/decisions/README.md). If you disagree with one, open an issue; don't work around it.
3. One pull request per task. Small PRs get reviewed faster.

## The one hard rule: templates only

Nothing in this repo may describe a real organisation, network or person. That means no:

- real IP addresses, hostnames, domains, tenant IDs or email addresses (use `192.0.2.0/24`, `198.51.100.0/24`, `example.com`, `example.org`)
- client, employer or pilot participant names
- screenshots that show real data
- production validation results, internal findings or tuning history from any real environment

Pilot results are published only in anonymised, aggregated form, with consent.

## Writing style

- British English (organisation, licence, whilst is fine).
- Plain words for the SME owner, precise words for the IT person. Say who a page is for at the top.
- Every guide states its **CIS IG1 safeguard(s)**, **time needed** and **how to check it worked**.
- Link to maintained sources instead of copying them.
- No placeholder text in published pages. If something is not written yet, leave it out and add a tracker row.

## Adding a component

A tool is added only if it is free or has a free tier an SME can realistically use, its licence allows the uses in [docs/decisions](docs/decisions/README.md), and someone has tested it in `lab/`. Add it to [docs/components.md](docs/components.md) with its status, licence and the date you checked them, and to `mapping/mapping.yaml`.

## Adding a detection rule

Rules are built one at a time.

1. Open an issue with the behaviour you want to detect and the log source.
2. Copy [`detections/templates/RULE_TEMPLATE.md`](detections/templates/RULE_TEMPLATE.md) into a new folder under `detections/rules/<area>/<rule-name>/`.
3. Write the Sigma rule as `sigma.yml`. It is the source of truth.
4. Test it in the lab and fill in the Validation table.
5. Open the PR. Review happens before the next rule starts.

## Adding a playbook

Copy [`playbooks/templates/PLAYBOOK_TEMPLATE.md`](playbooks/templates/PLAYBOOK_TEMPLATE.md). Keep steps short, numbered and doable by a non-specialist under pressure.

## Licensing of contributions

By contributing you agree that your contribution is licensed under the licence for that part of the repo: Apache-2.0 for code, CC BY-SA 4.0 for documentation, DRL 1.1 for detection rules.

## Code of conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
