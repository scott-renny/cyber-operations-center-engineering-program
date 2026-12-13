# DARKSTAR-LABS transition register

Date: 2026-12-13. Owner approved program transition. Existing repository is the intended successor; rename pending owner action. No service changes, deletion or archival authorized by this document.

## Disposition by source family

| Source | Disposition | Destination / gate |
|---|---|---|
| Phase 00, governance standards, risk register | Transfer/reconcile | DARKSTAR-GRC; compare existing controls and risks before adoption |
| Phases 01–03, example configs and portal | Preserve/modernize | Atlas history; system-specific procedures only after current validation |
| Phase 04, network ADRs | Modernize | DARKSTAR-NET; reassess DNS, segmentation and remote access; Tailscale interim, NetBird planned |
| Phase 05, RB-011–014, PB-004 | Transfer/reconcile | GRC DRP; historical restore evidence is not current site-wide recovery proof |
| Phase 06, RB-015 | Preserve | NET-WATCH inactive; no redeployment without need |
| Phase 07 and screenshots, RB-006/009/010 | Preserve/modernize | Security telemetry; verify actual active services before selecting a stack |
| Phase 08 and device inventory | Transfer/reconcile | Individual endpoint records and GRC inventory; retain original device evidence |
| Phase 8.5 and workstation setup | Transfer/reconcile | [MAIN-01](https://github.com/scott-renny/darkstar-main-01); legacy migration closure requires evidence |
| Phase 09 | Preserve/transfer | Atlas v1 and planned HOST-01; revalidate restore and antivirus integration |
| Phase 10, campaigns, adversary standard | Preserve/modernize | ARES; prior identity baseline retained; future isolated lab deferred until training and Network+ |
| Runbooks, playbooks, templates | Retain as reference | Shared library; draft status remains draft; reconcile with GRC and system procedures |
| Phases 11–25 roadmap proposals | Retire as mandatory sequence | Reassess individually by need, cost, license and capacity |
| ADRs 001–012 | Preserve | Historical decisions; do not silently reactivate superseded architecture |
| Cloud integration | Transfer | [Cloud portfolio](https://github.com/scott-renny/cloud-engineering-portfolio); Floci scoped validation |
| Repository workflows, contribution and security rules | Retain/review | Check naming, link integrity and secret guardrails |

## Migration gates

Inventory completed at path level; selected indexes and phase 10 reviewed. Individual standards, configs, evidence images and procedures still require content review. Compare with destination before copying; prefer links to authoritative records. Keep historical evidence and original timestamps. No automatic promotion of validation or risk closure. Free/open-source infrastructure, KISS, near-zero recurring costs, authorized isolated testing. No Kubernetes or mandatory new services.

Track each transfer with source, destination, review result and verification. No archival or destructive cleanup until reconciliation is complete.
