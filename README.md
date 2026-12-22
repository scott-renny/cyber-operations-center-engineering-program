# Cyber Operations Center Engineering Program

**Infrastructure · Security operations · Identity · Recovery**

![Status: retired](https://img.shields.io/badge/Status-Retired-64748b?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-2563eb?style=flat-square)

[Engineering evidence](#engineering-evidence) · [Phase record](#phase-record) · [Technical library](#technical-library) · [Current portfolio](https://scott-renny.github.io/)

> **Retired December 13, 2026.** The COC was my original structured cybersecurity and infrastructure engineering program. As the new DARKSTAR SYSTEMS environment is implemented, I have moved on from the COC as an active program. This repository preserves the original engineering history. Relevant knowledge will inform DARKSTAR-LABS; unfinished phases are not represented as completed.

## Why I built it

I wanted to understand how infrastructure, endpoint security, network visibility, identity and recovery work together, rather than treating them as unrelated exercises. I built and operated a small personal environment, documented configuration decisions, investigated failures and recorded validation results.

This was an enterprise-inspired personal lab, not an enterprise production SOC.

## Engineering evidence

![Historical COC operations overview dashboard](phases/phase-07-telemetry-backbone/evidence/04-coc-operations-overview.png)

*Recorded Phase 7 dashboard — historical implementation evidence, not a live status display.*

| Capability | Documented outcome |
|---|---|
| Linux infrastructure | Ubuntu foundation, host hardening, private HTTPS administration and container service management |
| Network security | Private remote access, firewall controls, DNS filtering and NET-WATCH profile-based enforcement |
| Security monitoring | Wazuh monitoring, Zeek metadata, Prometheus metrics, Grafana dashboards and Graylog aggregation |
| Endpoint engineering | Windows and mobile baseline validation, Windows telemetry and malware remediation |
| Recovery | Encrypted backup retention, representative restores and Nextcloud database recovery |
| Identity | Windows Server 2025 AD DS/DNS, delegated administration, privilege separation and pre-attack snapshots |

### Selected engineering decisions

- **Identity:** Investigated unexpected domain-join permissions, reduced the default machine-account quota to zero and delegated workstation administration explicitly. Verified privileged workstation logon restrictions and corrected multihomed DNS registration. [Identity record](phases/phase-10-identity-services/README.md)
- **Recovery:** Tested backup and restoration rather than assuming successful backup jobs proved recoverability. [Recovery record](phases/phase-05-backup-recovery/README.md) · [Nextcloud record](phases/phase-09-nextcloud/README.md)
- **Observability:** Combined host/container metrics and network/security telemetry, with documented service boundaries. [Telemetry record](phases/phase-07-telemetry-backbone/README.md)
- **Endpoint security:** Recorded baseline controls, exceptions, remediation and validation across four devices. [Endpoint record](phases/phase-08-endpoint-engineering/README.md)

## Phase record

These statuses describe the original COC records at retirement, not current DARKSTAR deployment or assurance.

| Phase | Workstream | Recorded outcome |
|---|---|---|
| 00 | [Program governance](phases/phase-00-program-governance/README.md) | Complete |
| 01 | [Foundation](phases/phase-01-foundation/README.md) | Complete |
| 02 | [Base hardening](phases/phase-02-base-hardening/README.md) | Complete |
| 03 | [Container platform](phases/phase-03-container-platform/README.md) | Complete |
| 04 | [Core network security](phases/phase-04-core-network-security/README.md) | Complete |
| 05 | [Backup and recovery](phases/phase-05-backup-recovery/README.md) | Complete |
| 06 | [NET-WATCH](phases/phase-06-netwatch/README.md) | Complete |
| 07 | [Telemetry backbone](phases/phase-07-telemetry-backbone/README.md) | Complete |
| 08 | [Endpoint engineering](phases/phase-08-endpoint-engineering/README.md) | Complete |
| 8.5 | [Workstation migration](phases/phase-08-5-workstation-migration/README.md) | Open at transition |
| 09 | [Nextcloud](phases/phase-09-nextcloud/README.md) | Complete |
| 10 | [Identity services](phases/phase-10-identity-services/README.md) | Pre-attack baseline validated; phase unfinished |
| 11–25 | [Remaining roadmap](ROADMAP.md) | Planned; not completed under COC |

Ten numbered phases were recorded complete (00–09). Phase 10 ended at the build/harden checkpoint; attack, detection, investigation and remediation exercises were not completed in that phase. A completed capability does not automatically validate every standalone runbook or playbook.

## Technical library

| Resource | Contents |
|---|---|
| [Architecture](ARCHITECTURE.md) and [roadmap](ROADMAP.md) | Original design and sequencing |
| [Architecture decisions](docs/decisions/README.md) | Trade-offs and superseded decisions |
| [Security principles](SECURITY-PRINCIPLES.md), [risk register](RISK-REGISTER.md) | Security and risk decisions |
| [Documentation standards](DOCUMENTATION-STANDARDS.md), [data governance](docs/DATA-GOVERNANCE.md), [evidence handling](docs/EVIDENCE-HANDLING-STANDARD.md) | Documentation and evidence requirements |
| [Device inventory](docs/DEVICE-INVENTORY.md), [secrets management](docs/SECRETS-MANAGEMENT.md), [portfolio policy](docs/PORTFOLIO-POLICY.md) | Asset and publication boundaries |
| [Operational governance](docs/OPERATIONAL-GOVERNANCE-MAPPING.md), [change management](docs/CHANGE-MANAGEMENT-STANDARD.md), [severity](docs/SEVERITY-STANDARD.md) | Operating standards |
| [Runbooks](runbooks/README.md), [playbooks](playbooks/README.md) | Repeatable procedures and incident response drafts |
| [Campaigns](campaigns/README.md), [adversary-emulation standard](docs/ADVERSARY-EMULATION-STANDARD.md), [templates](templates/README.md) | Authorized exercise planning and evidence records |
| [DFIR toolkit](docs/COC-USB2-DFIR-TOOLKIT.md) | Related field toolkit |
| [Changelog](CHANGELOG.md) | Engineering history |

Historical documents retain their original terminology and statuses. Revalidate procedures against the current environment before reuse.

## What came next

The COC helped establish the foundation for a more focused environment. DARKSTAR SYSTEMS separates infrastructure roles, and DARKSTAR-LABS carries forward relevant engineering work without requiring the original COC roadmap to be completed; it is the authoritative home for lab definitions, procedures, validation and sanitized evidence. DARKSTAR-GRC provides governance and recovery planning.

- [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) — successor engineering program and [lab catalogue](https://github.com/scott-renny/darkstar-labs/blob/main/docs/lab-catalogue.md)
- [Governance methodology](https://scott-renny.github.io/governance/) — public GRC showcase
- [DARKSTAR-MEDIA](https://github.com/scott-renny/darkstar-media) — household media service domain
- [DARKSTAR-MAIN-01](https://github.com/scott-renny/darkstar-main-01) — Linux engineering workstation
- [DARKSTAR-CLOUDS](https://github.com/scott-renny/darkstar-clouds) — cloud implementation and operational records; [cloud curriculum and lab procedures](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-CURRICULUM.md) are maintained in DARKSTAR-LABS
- [DARKSTAR-HOST-01 planned scope](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md) — consolidated shared homelab services and centralized SOC/security; not commissioned
- [Engineering journal](https://scott-renny.github.io/journal/) — ongoing project records

Program retirement does not imply that all underlying services were shut down or that every historical control remains operational.

---

Maintained as a historical portfolio by Scott Renny · [MIT License](LICENSE) · [Security policy](SECURITY.md)

## December 13, 2026 repository audit

The 126-file publication was inventoried: 120 text files screened for common credential signatures and relative inline Markdown file targets, and six screenshots visually reviewed. No matching credential signatures or missing relative targets were detected. Runbook/playbook status headers and indexes retain draft/planned boundaries; no standalone validation was performed. Historical risk acceptances do not transfer to DARKSTAR-GRC. External links, anchors, image metadata, full Git history and live systems were not comprehensively tested.

### NET-WATCH successor

The original [NET-WATCH repository](https://github.com/scott-renny/netwatch) and Phase 6 evidence remain historical records. [DARKSTAR-NOSTROMO](https://github.com/scott-renny/darkstar-nostromo) is the separate successor for planned modernization and redeployment; no historical assurance transfers automatically.

## Historical monitoring lifecycle note

This repository preserves COC-era implementation. The active successor program is DARKSTAR-LABS; the Atlas Wazuh 5 clean rebuild and scoped acceptance are documented in [Project Atlas](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wazuh5-2026-12-21.md). Legacy Filebeat, transport and alert-file integrations are not current production instructions. Historical phase records remain intact.

December 22 successor-era reference: [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md) documents the broader Atlas production maintenance, legacy portal retirement, scoped service continuity and governance follow-up. The original COC phases remain unchanged as historical records.
