# Cyber Operations Center Engineering Program Roadmap

> **Transition notice (2026-12-13):** This is inherited COC material. Historical implementation and validation statuses are preserved; current applicability must be reconciled under the [DARKSTAR-LABS transition register](docs/DARKSTAR-LABS-TRANSITION.md). No new deployment or validation is implied.


> **Status:** Active Development  
> **Version:** 1.9  
> **Repository:** Cyber Operations Center Engineering Program

---

# Purpose

This roadmap defines the engineering lifecycle for the Cyber Operations Center Engineering Program.

Rather than deploying technologies at random, every phase is designed to build upon previous work, ensuring the environment remains secure, scalable, maintainable, and fully documented.

Each completed phase represents a measurable engineering milestone.

---

# Engineering Philosophy

This project follows several core principles:

- Security by Design
- Zero Trust
- Defense in Depth
- Least Privilege
- Documentation First
- Automation First
- Observability
- Continuous Validation
- Scalability
- Resilience
- Continuous Improvement

Every engineering decision should support one or more of these principles.

---

# Phase Completion Criteria

A phase is considered complete only when all of the following have been finished:

- Planning completed
- Architecture documented
- Installation completed
- Configuration documented
- Validation performed
- Security considerations documented
- Lessons learned recorded
- Screenshots captured or an approved sanitized evidence substitute recorded
- Repository documentation updated

If one of these items is incomplete, the phase remains in progress.

---

# Engineering Roadmap

| Phase | Status | Description |
|--------|--------|-------------|
| Phase 0 | 🟩 Complete | [Program Governance](phases/phase-00-program-governance/README.md) |
| Phase 1 | 🟩 Complete | [Foundation: Full Wipe & Clean-Slate Rebuild](phases/phase-01-foundation/README.md) |
| Phase 2 | 🟩 Complete | [Base Hardening and Operations Portal](phases/phase-02-base-hardening/README.md) |
| Phase 3 | 🟩 Complete | [Container Platform and Service Management](phases/phase-03-container-platform/README.md) |
| Phase 4 | 🟩 Complete | [Core Network & Security Services](phases/phase-04-core-network-security/README.md) |
| Phase 5 | 🟩 Complete | [Backup & Recovery](phases/phase-05-backup-recovery/README.md) |
| Phase 6 | 🟩 Complete | [NET-WATCH](phases/phase-06-netwatch/README.md) |
| Phase 7 | 🟩 Complete | [Telemetry Backbone](phases/phase-07-telemetry-backbone/README.md) |
| Phase 8 | 🟩 Complete | [Endpoint Engineering](phases/phase-08-endpoint-engineering/README.md) — laptop, workstation, phone, and tablet baselines complete |
| Phase 8.5 | ⏸ Blocked | [Linux Mint Cinnamon Workstation Migration](phases/phase-08-5-workstation-migration/README.md) — awaiting Cerberus hardware/funding; tracked in parallel and not a gate on independent later phases |
| Phase 9 | 🟩 Complete | [File Access & Sync — Nextcloud](phases/phase-09-nextcloud/README.md) |
| Phase 10 | 🟨 In Progress | [Identity Services](phases/phase-10-identity-services/README.md) — Windows Server 2025 + Windows 11 pre-attack identity baseline validated; Kali, detection exercises and vulnerability-management work remain |
| Phase 11 | ⬜ Planned | Detection Engineering |
| Phase 12 | ⬜ Planned | Attack Map |
| Phase 13 | ⬜ Planned | Threat Intelligence |
| Phase 14 | ⬜ Planned | Incident Response |
| Phase 15 | ⬜ Planned | SOAR Platform |
| Phase 16 | ⬜ Planned | Endpoint Management |
| Phase 17 | ⬜ Planned | Digital Forensics |
| Phase 18 | ⬜ Planned | Velociraptor Deployment |
| Phase 19 | ⬜ Planned | Purple Team Operations |
| Phase 20 | ⬜ Planned | Security Operations |
| Phase 21 | ⬜ Planned | Integration Validation |
| Phase 22 | ⬜ Planned | Omada Network Upgrade |
| Phase 23 | ⬜ Planned | Cloud Laboratory |
| Phase 24 | ⬜ Planned | VPS VPN Infrastructure |
| Phase 25 | ⬜ Planned | Media Services Platform |

---

# Current milestone

Phase 6 completed the production NET-WATCH deployment with device discovery, profile controls, Pi-hole enforcement, Wazuh visibility, private HTTPS access, and systemd-managed operation.

Phase 7 completed the telemetry backbone. Zeek now provides rich network metadata; Prometheus, node_exporter, and cAdvisor provide host and container metrics; Grafana consolidates operational dashboards; and Graylog provides searchable aggregation for non-Wazuh logs.

Phase 8 completed the endpoint-engineering baseline across the laptop, legacy workstation, phone, and tablet. The work includes host hardening, secure connectivity, Wazuh and Sysmon validation, mobile security revalidation, malware remediation, and a clean restore-tested migration source.

Phase 8.5 remains open but blocked until Project Cerberus can be funded and physically built. It will install Linux Mint Cinnamon from verified media, validate Secure Boot and full-disk encryption, preserve AppArmor and UFW protections, selectively restore approved data, re-establish Wazuh and backups, validate application compatibility, and retire the legacy Windows system. Because this is a hardware-dependent parallel workstream, it does not block independent later phases.

Phase 9 — File Access & Sync (Nextcloud Platform) is COMPLETE as of September 10, 2026 EDT / September 11 UTC. S25 and A11 onboarding are intentionally deferred and do not block completion.

Phase 10 — Identity Services is the active primary build. The Windows Server 2025 `DC01` domain controller and Windows 11 Enterprise client now form a validated pre-attack baseline for `corp.lab.test`. The environment includes repaired and hardened AD DS/DNS, protected OU/group design, AGDLP-based workstation administration, separate everyday/admin/Tier-0 identities, Tier-0 workstation logon restrictions, a strengthened password/lockout baseline, `ms-DS-MachineAccountQuota` hardened from 10 to 0 with explicit workstation-admin delegation, a validated gMSA foundation, a deliberately isolated Kerberoastable service account, and advanced Windows audit policy. A multihomed-DC DNS issue was remediated and both Windows VMs were patched, validated, cleanly powered down and snapshotted as the pre-attack restore point. Next is the isolated Kali attacker, Wazuh/Sysmon telemetry validation, controlled identity attacks, incident-response records and Greenbone/OpenVAS vulnerability management.

Phase 11 and later phases remain planned. Follow the [zero-assumed-knowledge workstation roadmap](docs/WORKSTATION-SETUP.md) and [ADR-012](docs/decisions/ADR-012-linux-mint-cinnamon-primary-workstation.md) when Phase 8.5 resumes.

---

# Status Indicators

| Icon | Meaning |
|------|---------|
| ⬜ | Planned |
| 🟨 | In Progress |
| 🟦 | Testing |
| 🟩 | Complete |
| ⏸ | Blocked / dependency wait |
| 🟥 | Requires Rework |

---

# Continuous Improvement

The roadmap is a living document.

As the project evolves, additional engineering improvements may be introduced where they strengthen the architecture, security posture, or operational capabilities. Any changes should preserve the overall architectural vision and be documented through the repository's decision records.

---

# Long-Term Vision

The Cyber Operations Center Engineering Program is intended to demonstrate a complete engineering lifecycle—from planning and architecture through deployment, validation, operations, and continuous improvement.

The completed environment will serve as a platform for expanding knowledge in:

- Security Operations
- Detection Engineering
- Threat Hunting
- Digital Forensics
- Incident Response
- Automation
- Infrastructure Engineering
- Network Security
- Cloud Security
- Purple Team Operations

This repository documents not only what was built, but why it was built, how it was implemented, and what was learned throughout the process.
