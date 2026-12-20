# SSM-Planning — Master Documentation & Portal Rebuild Index

This repository contains the SSM One portal plans, backend contracts, build references, and acceptance evidence.

---

## Active plans

- [Web Portal Rebuild Blueprint](01_Master_Architecture_and_Governance/WEB_PORTAL_REBUILD_BLUEPRINT.md) is the starting point for a fresh Web portal.

- [Master plan](01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md) owns shared product and governance decisions.
- [Project lifecycle roadmap](https://github.com/narendok/ssm-new-web/blob/main/docs/PROJECT_LIFECYCLE_ROADMAP.md) summarizes the agreed workflow, draft dependencies and current TEST acceptance gates.
- [Web implementation plan](https://github.com/narendok/ssm-new-web/blob/main/SSM_ONE_WEB_IMPLEMENTATION_PLAN.md) records detailed implementation and dated verification evidence.

- Android references: [project context](https://github.com/narendok/SSM-new-app/blob/main/docs/SSM_ONE_PROJECT_CONTEXT.md), [Web–Android parity evidence](https://github.com/narendok/SSM-new-app/blob/main/docs/evidence/SCMS_MOBILE_WEB_FEATURE_PARITY_REPORT.md) and [planning backend contract snapshot](Implementation_Data/Mobile%20Backend%20Contract.json).

## Folder structure

| Folder | Content |
|---|---|
| [Governance](01_Master_Architecture_and_Governance/) | Master Plan, rebuild, Settings and department workflows |
| [Backend contracts](02_Backend_and_API_Contracts/) | Shared server and platform handoff |
| [People](03_HR_and_People_Operations/) | HR operations and role profiles |
| [Customer intake](04_Customer_Intake_and_Drafting/) | Guided requirements and drafting handoff |
| [TEST and acceptance](05_Testing_and_Sample_Data/) | Sample plan and expected verification |
| [Finance and Expense](06_Finance_and_Expense/) | Finance workflows and configuration |
| [Lifecycle and Engineering](07_Lifecycle_and_Engineering/) | Stages, track mapping, ENGG deliverables and validation procedures |
| [Client and Service](08_Client_and_Service/) | Client workspace, visit reports and support |
| [Documents and Vault](09_Documents_and_Vault/) | Controlled drafting, upload, approvals and sharing |
| [Implementation data](Implementation_Data/) | Stable JSON contracts, profile bindings and fixtures |
| [Reference](Reference/) | Word/Excel, prototypes, source inventories and audit material |
| [Archive](99_Archive/) | Historical evidence and superseded work |

## Portal build order

Start the full rebuild with the [company management coverage map](01_Master_Architecture_and_Governance/WEB_PORTAL_REBUILD_BLUEPRINT.md#company-management-coverage). It links each department to the plan governing its work, requests, approvals, timing and dashboard evidence.

Use the [Portal Settings Implementation Plan](01_Master_Architecture_and_Governance/PORTAL_SETTINGS_IMPLEMENTATION_PLAN.md) to find each setting and its owning feature plan.

1. Start with the [Web Portal Rebuild Blueprint](01_Master_Architecture_and_Governance/WEB_PORTAL_REBUILD_BLUEPRINT.md). Use the [master plan](01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#document-map--one-owner-per-topic) for shared product decisions.
2. Implement records, permissions and integration against the [backend contracts](02_Backend_and_API_Contracts/Backend%20Contracts.md). Use the Web and Android implementation plans above for platform work.
3. Follow the [drafting, native upload and Vault workflow](09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md) for document behavior. Use the [ENGG blueprint](07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) for engineering content.
4. Verify in isolated TEST with the [sample and acceptance plan](05_Testing_and_Sample_Data/Sample%20Data%20and%20Test%20Plan.md). Use the platform implementation plans for current acceptance evidence. The source workbooks, exports, and dated reconciliation are reference material.

For implementation coverage, use the [lifecycle source inventory](07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md#stage-task-and-output-source-inventory), [deliverable alignment table](09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [configurable settings](01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates).

## Document authority — read each rule once

| Subject | Maintained authority |
|---|---|
| Company, permissions, lifecycle decisions | [Master plan](01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md) |
| Selected requirements, drafts, family IDs, native upload, review/release and Vault | [Drafting and document-control workflow](09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md) |
| Engineering content and handoffs | [Unified ENGG blueprint](07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) |
| AI drafting format for hardware team | Separate Google SSM Auto-Drafting Guide and approved editable template |

Other workflow/source documents reference these authorities. They do not add default documents, automatic approvals or a competing department registry. Historical L0–L3/14-track labels, source numerical interlocks and HW-stage aliases remain mapping inputs, not adopted live rules. Current cleanup is a planning reconciliation; original audit binaries, actual standards applicability, renderer fidelity and runtime migration/role-save-readback acceptance remain separate checks.