# Evidence

Why the blueprint is ordered the way it is. Figures are summarised from the sources linked; check them there before quoting. Most outcome data comes from insurers and vendors in the US, UK and Europe. Africa-specific outcome data is scarce, which is one reason the pilot measures implementation.

Last reviewed: 25 November 2026.

## What causes losses at small businesses

| Finding | Source | Strength |
|---|---|---|
| Business email compromise and funds transfer fraud were the largest share of cyber insurance claims in 2025, ahead of ransomware. Quick reporting of fraudulent transfers improved the chance of recovering funds. | [Coalition 2026 claims data, via Business Insurance](https://www.businessinsurance.com/business-email-compromise-tops-cyber-claims-coalition/) | Strong for insured firms (mostly US, UK, Australia) |
| Ransomware appeared in the large majority of SMB breaches, far more often than in large organisations. | [Verizon DBIR 2025 summary](https://cinchops.com/2025-verizon-data-breach-investigation-report/) | Strong, but "SMB" means under 1,000 staff |
| Exploited vulnerabilities were the most common ransomware root cause for the third year running, followed by compromised credentials and malicious email. Only about half of victims restored from backups. | [Sophos State of Ransomware 2025](https://www.sophos.com/en-us/blog/the-state-of-ransomware-2025) | Moderate (self-reported survey) |

## What works

| Control | Finding | Source | Strength |
|---|---|---|---|
| MFA | Cut account compromise risk by more than 99% in Microsoft's study of Entra ID accounts. MFA-bypass phishing kits are now common, so admins and finance staff need phishing-resistant MFA. | [Microsoft Research](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/MFA-Microsoft-Research-Paper-update.pdf) | Strong |
| Payment verification | Fraudulent transfers often follow a spoofed or compromised email with no technical exploit, so a call-back on a known number and dual approval stop what technology misses. | [Coalition claims reports](https://www.coalitioninc.com/announcements/2025-cyber-claims-report) | Strong (mechanism and claims data) |
| DMARC `p=reject` | Few domains enforce it. It blocks exact-domain spoofing only, not lookalike domains or compromised supplier mailboxes. | [Global Cyber Alliance](https://globalcyberalliance.org/dmarc-adoption-global-postal-operators/) | Moderate |
| Phishing simulations | In a randomised trial with 19,500 staff, annual training showed no measurable effect and embedded simulation training reduced clicks by about 2%. The researchers recommend technical controls first. | [UC San Diego](https://today.ucsd.edu/story/cybersecurity-training-programs-dont-prevent-employees-from-falling-for-phishing-scams) | Strong (RCT, one organisation) |
| Baseline schemes | UK Cyber Essentials holders make far fewer claims on the bundled insurance, but voluntary uptake stays low. Supply-chain requirements drive adoption. | [IASME](https://iasme.co.uk/articles/how-does-cyber-essentials-address-risk/) | Moderate (selection bias) |

## Nigeria and Africa

| Finding | Source |
|---|---|
| Nigerian organisations face more than twice the global average of weekly attack attempts, driven by BEC, cloud exploitation and identity theft. | [Check Point African Perspectives 2025](https://www.engineerit.co.za/article/check-point-launches-2025-african-perspectives-on-cyber-security-report) |
| Phishing-driven scams are the most reported cybercrime in Africa; BEC, ransomware and SIM-swap fraud are widespread. | [INTERPOL Africa Cyberthreat Assessment 2025](https://www.infosecurity-magazine.com/news/interpol-warns-rapid-rise/) |
| Android runs about 84% of smartphones in Nigeria. | [StatCounter](https://gs.statcounter.com/os-market-share/mobile/nigeria) |
| Free toolkits and workshops in Nigeria reached thousands of SMEs, but the programme owners report that implementation remains low. Outcomes elsewhere are self-reported. | [Global Cyber Alliance](https://globalcyberalliance.org/towards-gc3b-models-of-cyber-capacity-building-in-west-africa/) |

## Running a SIEM in a small business

| Finding | Source |
|---|---|
| Wazuh was the strongest open-source SIEM for SMEs in a lab evaluation. | [PLOS ONE, 2024](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0301183) |
| Its most common small-deployment failure is the indexer filling the disk without warning. | [Wazuh discussion #33799](https://github.com/wazuh/wazuh/discussions/33799) |
| Wazuh 5.0 needs a fresh install rather than an in-place upgrade from 4.x. | [initMAX](https://www.initmax.com/wazuh-5-0/) |

## What this means for the blueprint

1. Tier 0 leads with identity and payment fraud, then DMARC, patching and backups.
2. Phishing simulations are optional. Training focuses on short scenarios and a habit of reporting.
3. A SIEM is not a default. Tier 1 needs a named operator.
4. The pilot measures whether controls were implemented and kept, not how many people attended.
