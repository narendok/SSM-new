# SSM-Planning — Master Documentation & Portal Rebuild Index

This repository contains the SSM One portal plans, backend contracts, build references, and acceptance evidence.

---

## Active plans

- [Web Portal Rebuild Blueprint](01_Master_Architecture_and_Governance/WEB_PORTAL_REBUILD_BLUEPRINT.md) is the starting point for a fresh Web portal.

- [Master plan](01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md) owns shared product and governance decisions.
- [Project lifecycle roadmap](https://github.com/narendok/ssm-new-web/blob/main/docs/PROJECT_LIFECYCLE_ROADMAP.md) summarizes the agreed workflow, draft dependencies and current TEST acceptance gates.
- [Web implementation plan](https://github.com/narendok/ssm-new-web/blob/main/SSM_ONE_WEB_IMPLEMENTATION_PLAN.md) records detailed implementation and dated verification evidence.

- Android references: [project context](https://github.com/narendok/SSM-new-app/blob/main/docs/SSM_ONE_PROJECT_CONTEXT.md), [Web–Android parity evidence](https://github.com/narendok/SSM-new-app/blob/main/docs/evidence/SCMS_MOBILE_WEB_FEATURE_PARITY_REPORT.md) and [planning backend contract snapshot](02_Backend_and_API_Contracts/Mobile%20Backend%20Contract.json).

## Folder Structure

### [`01_Master_Architecture_and_Governance/`](./01_Master_Architecture_and_Governance/)
Core system architecture, RBAC, department boundaries, and product lifecycle roadmaps:
- `SSM_ONE_MASTER_PLAN.md` — Master blueprint for the entire SCMS portal.
- `SCMS_Master_Role_Architecture_and_Governance.md` — SOP and responsibility reference. The master plan governs the configurable 12 internal departments and L1–L4 role model.
- `Electronics Multi-Track Lifecycle and APQP Roadmap.md` — Multi-track engineering & APQP lifecycle.
- `SCMS Two-Tier Live Metro Map & EOL Serialization Implementation Plan.md` — Two-tier Metro Map & 8-stage EOL serialization plan.
- [Unified Deliverables Blueprint](01_Master_Architecture_and_Governance/SSM_Unified_ENGG_Deliverables_Blueprint.md) — Active engineering content and cross-team handoff reference, including firmware, ownership and release checks. Standalone TCU-03 handoff consolidated and removed.
- `Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md` — Detailed Board Bring-Up Procedure, Tentative HSI Hardware Criticality Checklist (`T-01`–`T-11` before test code), EOL Jig Specs & Automated Flow, and Final Validation Plan Checklist.
- `Department_Graphical_Automation_Workflows.md` — Consolidated department-wise graphical Mermaid workflows & 214-file Audit Compliance Map (`PUR`, `SAL`, `FIN`, `QA/EMF/EOL`, `SIT`).
- `Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md` — Requirements to departmental drafts, native upload, audit, and Shared Vault.
- [Android implementation plan](https://github.com/narendok/SSM-new-app/blob/main/docs/planning/SSM_ONE_ANDROID_BUILD_PLAN.md) and [Android backend contract](https://github.com/narendok/SSM-new-app/blob/main/docs/backend-handoff/mobile_backend_contract.json).

### [`02_Backend_and_API_Contracts/`](./02_Backend_and_API_Contracts/)
Database, RPC, mobile API contracts, and controlled document rules:
- `Backend Contracts.md` — Backend API & database contracts.
- `Mobile Backend Contract.json` — Mobile app JSON API contract.
- [Customer-baseline workflow](01_Master_Architecture_and_Governance/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#4-document-control-native-upload-audit-and-shared-vault) — merged auto-drafting, audit, native-upload and Vault rules; [family/source JSON registry](02_Backend_and_API_Contracts/SSM%20One%20Document%20Catalogue%20-%20Auto-Drafting%20Audit%20and%20Native%20Upload%20Rules.json) remains companion data.
- `Audit_Folder_Record_Formats_and_SOP_Catalogue.md` — Complete catalogue of official HLPL SOPs, matrices, KPI sheets, and record-making formats from `H:\My Drive\Workspace_SSM\SSM Audit Docs new`.
- `HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx` — maintained 17-tab Excel matrix covering content type (`Auto-Draft`, `Human Entry`, `Native Upload`, `Station Telemetry`, `Blank Until Approved`), 699-parameter mappings, and boundaries for each deliverable (`PRS`, `HSI`, `Test Workbook`, `FW Pkg`, `Jig Pkg`, `DVP&R`, `EOL Unit`, `NCR`, `BOM`, `CRS`, `Key Part Selection`, `Installation & User Guide`, `13_Fin_Budget_PnL`, `14_Fin_3Way_Match_AP`, and `15_Sales_Quote_Costing`).

### [`03_HR_and_People_Operations/`](./03_HR_and_People_Operations/)
End-to-end HR automation, onboarding, job profiles, and interview question bank:
- `HR_Automation_Flow_and_Job_Profiles.md` — Recruitment (`/careers`, `/admin/jobs`, `/admin/applications`), Offer Letters (`/admin/offer-letters`), Certificates & QR Verification (`/admin/certificates`, `/verify/:certificateNo`), Multi-Provider SMTP (`/admin/emails`), Audit Trail (`/admin/activity`), Asset & ESD/PPE Matrix (`HLPL-AST-REG-01`), Standardized JDs/KPIs (`FAC`/`EMF`/`MMF`/`EOL`), and `HR_HIRE_08` 1-Click Onboarding.
- `Job Profiles _ Requirement Level 1.md` — Level 1 engineering/software job profiles (`JP-01`–`JP-07`).
- `HLPL_SSM_Question_Bank_Level1.xlsx` — 280-question Excel bank (35 per role + `Roles & Responsibilities` + `=RAND()` Shuffle Key).

### [`04_Customer_Intake_and_Drafting/`](./04_Customer_Intake_and_Drafting/)
Sales intake, guided requirement wizard, customer master sync, and document drafting templates:
- `Auto_guided_requirement_SSM.html` — 7-step guided requirement wizard.
- `SCMS_Portal_Intake_Handoff.md` & `SCMS_Customer_Data_Drafting_Pack.md` — Intake handoff & drafting specs.
- [E6 Installation Manual bindings](01_Master_Architecture_and_Governance/SSM_Unified_ENGG_Deliverables_Blueprint.md#e6-installation-manual-data-bindings).
- `SCMS_Expanded_Customer_Intake_Question_Bank.xlsx` — Customer intake question bank.
- `CUSTOMER_MASTER_DATA_EXTENDED_SYNC.json` & `SCMS_Customer_Data_Drafting_Templates.json`
- `Templates/Autodrafted Template (Header Footer Reference).docx`

### [`05_Testing_and_Sample_Data/`](./05_Testing_and_Sample_Data/)
Strictly isolated demo/sample data and test plans (kept separate from production specs):
- `Sample Data and Test Plan.md` — Canonical `DEMO_ONLY` fixture rules & test plan.
- `SCMS_Full_Lifecycle_Demo_Seed_Pack.json` — Non-redundant seed JSON covering Master Intake (Customers, Suppliers, Parts), Sales Enquiries/Opportunities, Multi-Track Lifecycle Projects (`TG-0`–`TG-9` aligned with `New Hexa Format`), and HR Automation samples.

### [Reference exports](Reference/Exported_Documents)
Exported `.docx` and `.xlsx` reference documents and audit checklists:
- `Automotive Product Lifecycle & IATF 16949 QMS Master Framework.docx`
- `Smart Company Management System & Automated Lifecycle Documentation.docx`
- `Smart Company document management system audit checklist .xlsx`
- `New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx` — source export. Use the [stage review crosswalk](01_Master_Architecture_and_Governance/New_Hexa_Stage_Review_Crosswalk.xlsx) to reconcile its 82 stage entries against the configured lifecycle.
- Exported `.docx` copies of the 4 core SCMS specifications.

### [Reference gap analyses and prototypes](Reference/Post_Plan_Gap_Analysis)
Post-plan gap analysis comparing portal specs against `SSM Audit Docs new`:
- `Financial_Project_Analysis_and_Audit_Gap_Plan.md` — Gaps & phased plan for **Financial Analysis / Budget Planning** (Advance Pay aging, 3-Way Match AP, Project P&L), **Project Analysis** (Schedule slippage, Risk RPN/5W, Quality FPY/PPM), and **Auto-Drafting** coverage.
### [Finance and Expense](06_Finance_and_Expense/)

- [Finance and Expense implementation plan](06_Finance_and_Expense/Finance_Expense_Portal_Master_Plan.md) and [screen prototype](06_Finance_and_Expense/Finance_Expense_Portal_Prototype.html).

### [Client and Service](08_Client_and_Service/Client_Portal_and_Service_Handoff.md)

Customer registration, project visibility, Scan / Verify, visits, feedback and support.

### [Source authority and audit coverage](Reference/README.md)

Use this index to locate controlling plan sections, review remaining source differences and find the local Google shortcuts.

### [`99_Archive/`](./99_Archive/)
Historical logs, superseded implementation plans, and workspace restore scripts preserved for auditability:
- `Implementation Plan (Legacy - Superseded by SSM_ONE_MASTER_PLAN).md`
- `SSM_ONE_PLANNING_ARCHIVE_2026-10-28.md`
- `Historical Evidence.md`
- `Restore-SSMWorkspace.ps1`
- `Portal_Asset_favicon.ico`

---

## Portal build order

Use the [Portal Settings Implementation Plan](01_Master_Architecture_and_Governance/PORTAL_SETTINGS_IMPLEMENTATION_PLAN.md) to find each setting and its owning feature plan.

1. Start with the [Web Portal Rebuild Blueprint](01_Master_Architecture_and_Governance/WEB_PORTAL_REBUILD_BLUEPRINT.md). Use the [master plan](01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#document-map--one-owner-per-topic) for shared product decisions.
2. Implement records, permissions and integration against the [backend contracts](02_Backend_and_API_Contracts/Backend%20Contracts.md). Use the Web and Android implementation plans above for platform work.
3. Follow the [drafting, native upload and Vault workflow](01_Master_Architecture_and_Governance/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md) for document behavior. Use the [ENGG blueprint](01_Master_Architecture_and_Governance/SSM_Unified_ENGG_Deliverables_Blueprint.md) for engineering content.
4. Verify in isolated TEST with the [sample and acceptance plan](05_Testing_and_Sample_Data/Sample%20Data%20and%20Test%20Plan.md). Use the platform implementation plans for current acceptance evidence. The source workbooks, exports, and dated reconciliation are reference material.

For implementation coverage, use the [lifecycle source inventory](01_Master_Architecture_and_Governance/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md#stage-task-and-output-source-inventory), [deliverable alignment table](01_Master_Architecture_and_Governance/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [configurable settings](01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates).

## Document authority — read each rule once

| Subject | Maintained authority |
|---|---|
| Company, permissions, lifecycle decisions | [Master plan](01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md) |
| Selected requirements, drafts, family IDs, native upload, review/release and Vault | [Drafting and document-control workflow](01_Master_Architecture_and_Governance/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md) |
| Engineering content and handoffs | [Unified ENGG blueprint](01_Master_Architecture_and_Governance/SSM_Unified_ENGG_Deliverables_Blueprint.md) |
| AI drafting format for hardware team | Separate Google SSM Auto-Drafting Guide and approved editable template |

Other workflow/source documents reference these authorities. They do not add default documents, automatic approvals or a competing department registry. Historical L0–L3/14-track labels, source numerical interlocks and HW-stage aliases remain mapping inputs, not adopted live rules. Current cleanup is a planning reconciliation; original audit binaries, actual standards applicability, renderer fidelity and runtime migration/role-save-readback acceptance remain separate checks.