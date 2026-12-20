# Customer Baseline Auto-Drafting Blueprint Across All Departments — Native Upload, Document Control & Vault

## Reading map — two maintained documents

- This document owns customer-baseline/department drafting flow, document control, native upload, audit and Shared Vault behavior.
- [Unified ENGG Deliverables Blueprint](../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) owns detailed engineering document content and handoffs.
- The company master still governs organization, permissions and lifecycle policy; platform plans own implementation/evidence. The retained JSON is a machine-readable family/source registry, not another narrative plan. Reference rows are not mandatory files.


> **Purpose:** Complete architectural breakdown of **how auto-drafting works** from graphical requirement capture and client review through the locked **PRS requirements baseline**, covering **company-wide document workflows and departmental drafts** (`EHW`, `SW`, `FW`, `MECH`, `SAL`, `PUR`, `FIN`, `QA/EMF/EOL`, `HR/OPS`, `SIT`, `ADMIN`) alongside the 17-tab hardware/financial matrix ([HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx](../Reference/Supporting_Files/02_Backend_and_API_Contracts/HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx)).

---

## 1. Requirement capture, client sign-off and engineering drafting

The graphical wizard captures the selected requirements and agreed working values; its steps are configurable rather than permanently fixed at seven. Prepare PRS and DVP planning drafts from those saved values and controlled sources. These drafts support review and are not an approved baseline, executed test result or release.

Show only the selected requirements in the canonical specification sheet, row by row, with values, units, conditions, sources and open items. Discuss them with the client and record sign-off against the exact sheet revision. Apply the existing department-review and authorized baseline-lock controls. If review changes a selected value, refresh the affected PRS/DVP draft and preserve revision traceability before treating it as aligned with the signed baseline.

After sign-off and baseline lock, work on SAR by recording the system architecture or reuse decision, key-part selection/KPA and the resulting tentative BOM. Use those engineering decisions as sources rather than inventing them from intake. Continue to schematic, PCB and later engineering through their existing prerequisites, including the applicable Purchasing costing, sourcing and part checks. A tentative BOM is not a purchase or released production BOM.

```mermaid
flowchart LR
    W["Graphical wizard<br/>Selected requirements and working values"] --> P["PRS + DVP planning drafts"]
    P --> C["Specification sheet<br/>Selected rows discussed with client"]
    C --> L["Client sign-off<br/>Existing reviews and baseline lock"]
    L --> A["SAR work<br/>Architecture and key-part selection"]
    A --> B["Tentative BOM<br/>Linked to selected parts and requirements"]
    B --> E["Schematic, PCB and downstream engineering<br/>Existing prerequisite and Purchasing checks"]
```

### Strict Content-Type Guardrails (Audit-Safe)
1. **`Auto-Draft`:** Review-only PRS/DVP planning drafts may use the saved selected working revision before client sign-off and must be marked Draft / Unissued. Baseline-controlled downstream drafts use the selected, locked PRS revision and controlled project, BOM, role and settings sources appropriate to each document. The 699-entry catalogue supplies candidates. Unselected entries are outside the active review and drafting scope.
2. **`Human Entry`:** Editable engineering judgment, RPN scores, root-cause 5W, or commercial margin decisions — left **explicitly blank/pending** in the initial auto-draft.
3. **`Native Upload`:** Vendor quotes, vendor tax invoices, NABL calibration certificates, signed customer POs, legal/e-waste manifests — **never generated or mocked**.
4. **`Station Telemetry`:** Live `EOL`, `IPQC`, `DSO`/`PPK2` readings — injected only from actual station/instrument logs.
5. **`Blank Until Approved`:** Controlled release number, final approver name, timestamp, and `RELEASED` watermark — locked until workflow approval completes.

---

Use section 1 for the single drafting sequence; platform delivery and acceptance remain in the [current roadmap](https://github.com/narendok/ssm-new-web/blob/main/docs/PROJECT_LIFECYCLE_ROADMAP.md).

## 2. Departmental drafting candidates and required evidence

For audit-backed profiles, use the approved register and applicable record. Prepare software plan/architecture/requirements sections, APQP and hardware checklist metadata, Control Plan skeleton rows and FMEA component/function rows only from controlled inputs. Link supplier corrective action drafts to the NCR, PO and Supplier. Use the configured vacancy and custody records for HR request, asset, offer and certificate drafts. Measurements and inspection outcomes come from actual records or native evidence. Keep calibration certificates, signed invoices, legal register evidence and environmental impact assessment under their authorized original or human-reviewed record flow. Leave test results, risk ratings, prices and approvals pending until supplied by their owners.


Rows are record/profile references, not a requirement to export one file each. SAL-01 is the enquiry view; SAL-02 is the single main PRS and its row-review view; SAL-03 is linked clarification/change history. Scope and assumptions stay inside PRS. Preserve legacy IDs and original customer wording; no duplicate CRS/PRS outputs. Commercial documents and DVP retain their separate applicable workflows.


### A. Sales & Commercial (`1 SAL`)
| Doc ID | Document | Auto-Drafted from Customer Baseline | Blank / Human / Native Upload | Trigger | Approver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SAL-01` | Enquiry summary — portal view (`INTAKE_SUMMARY`) | Customer info, product category, target volume, timeline | Sales notes | `TG-0` | `SAL` |
| `SAL-02` | Main PRS / specification-sheet review (`DEL-10`; legacy CRS alias) | Selected and applicable parameters, agreed values, units and source clauses; flag unresolved conflicts before lock | Customer baseline acceptance | `TG-0` | `SAL Lead + CLIENT` |
| `SAL-03` | PRS-row clarifications — portal history, no separate required file | Auto-extracted `Unknown` / conflicting baseline params | Client clarification answers | `TG-0` | `SAL` |
| `SAL-04` | Contract Review Record | Scope, applicable approved standards and editions, delivery & warranty clauses | Dept feasibility sign-offs | `TG-0` | `SAL Lead + PM` |
| `SAL-05` | Commercial Quote & Costing (`DEL-15`) | Volume tiers, NRE/lab scope, BOM target rollup | Margin %, selling price (`CLIENT`-hidden) | `TG-0` | `SAL Lead + FIN Lead` |
| `SAL-06` | Order Monitoring Tracker | PO ref, milestone dispatch schedule | Signed Client PO (`Native Upload`) | `TG-0` | `SAL Lead` |

### B. Software (`4 SW`) & Firmware (`3 FW`)
| Doc ID | Document | Auto-Drafted from Customer Baseline | Blank / Human / Native Upload | Trigger | Approver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SW-01` | Product Requirements Doc (`PRD`) | User personas, functional scope, SLA, telemetry/cloud specs | UX wireframes, business sign-off | `TG-1` | `SW Lead + PM` |
| `SW-02` | Software Requirements Spec (`SRS`) | API contracts, auth, data retention, alert thresholds from PRS | Edge-case acceptance criteria | `TG-1` | `SW Lead` |
| `SW-03` | Functional & API Design Doc | Endpoint list, payload schemas, DB entity map | Sequence diagrams / UI mocks | `TG-1/3` | `SW Lead` |
| `SW-04` | Software FMEA | Module list & failure-mode skeleton from `SRS` | `S/O/D (RPN)` & mitigation actions | `TG-3` | `SW Lead + QA` |
| `SW-05` | Testing & Verification Plan/Report | Test cases linked to applicable `SRS` requirement IDs; preserve many-to-many traceability where needed | Actual test pass/fail & screenshots | `TG-4/5` | `QA + SW Lead` |
| `FW-01` | `02_ESW_SDP` (Dev Plan) | MCU/modem targets, milestones, RACI from the single PRS baseline | Resource hours & risk notes | `TG-1` | `FW Lead + PM` |
| `FW-02` | `03_ESW_SADD` (Architecture) | Peripheral interfaces, CAN/UART/BLE/GNSS blocks from `HSI` | State-machine & memory map | `TG-1/3` | `FW Lead` |
| `FW-03` | `05_ESW_SWRS` + `04_ESW_DRC` / `06_ESW_CRC` | Firmware requirements & review checklist headers | Code review findings & static analysis | `TG-3/4` | `FW Lead` |

### C. Mechanical (`5 MECH` / `MMF`)
| Doc ID | Document | Auto-Drafted from Customer Baseline | Blank / Human / Native Upload | Trigger | Approver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `MECH-01` | Enclosure & Mounting Spec | `IP67`/IK rating, max dimensions, weight, connector cutouts from PRS | Native 3D CAD (`STEP`/`IGES`) | `TG-1/3` | `MECH Lead` |
| `MECH-02` | Tolerance, Thermal & Leak Test Plan | Environmental temp/vibration/IP targets from PRS | Actual CMM / IP67 chamber readings | `TG-5` | `MECH + QA` |
| `MECH-03` | Tooling & FAI Dossier | Part rev, cavity/material spec from `BOM` | Vendor mold trial & FAI report (`Native Upload`) | `TG-7/8` | `MECH + QA` |

### D. Purchase & Stores (`9 PUR`)
| Doc ID | Document | Auto-Drafted from Customer Baseline | Blank / Human / Native Upload | Trigger | Approver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PUR-01` | Purchase Requisition (`PR`) | Part #, MPN, Qty, Target Cost from `BOM` (`DEL-09`) | Requester justification (if deviation) | `HW_07` / Min-Stock | `PUR + FIN` |
| `PUR-02` | RFQ & Quote Comparison | Technical specs & required delivery dates from `PR` | Vendor Quotes (`Native Upload`) | `PR Approved` | `PUR Lead + FIN` |
| `PUR-03` | Controlled Purchase Order (`PO`) | Approved vendor, line items, locked unit price, T&Cs | `PUR Lead` release signature | `Quote Approved` | `PUR Lead` |
| `PUR-04` | `SCAR` (Supplier Corrective Action) | Supplier, PO #, Part #, defect summary from `NCR` | Vendor 8D root cause (`Native Upload`) | `IQC FAIL` | `QA + PUR Lead` |

### E. Finance (`10 FIN`)
| Doc ID | Document | Auto-Drafted from Customer Baseline | Blank / Human / Native Upload | Trigger | Approver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `FIN-01` | Project Budget & P&L (`DEL-13`) | Quoted Revenue (`DEL-15`), Feasibility Cost, Live `PO`+Expense rollup | Budget revision approval | `TG-0` / Live | `FIN Lead + ADMIN` |
| `FIN-02` | 3-Way Match AP (`DEL-14`) | Locked `PO` + `GRN` (`IQC PASS`) lines & variance check | Vendor Tax Invoice (`Native Upload`), UTR | `GRN + Invoice` | `FIN Lead` |
| `FIN-03` | Advance Pay & Expense Voucher | Employee, project code, approved travel cap and configured aging bands | Original bills/receipts (`Native Upload`) | `Request` | `Manager + FIN` |

### F. Quality Assurance & Manufacturing (`8 QA` / `6 EMF` / `7 EOL`)
| Doc ID | Document | Auto-Drafted from Customer Baseline | Blank / Human / Native Upload | Trigger | Approver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `QA-01` | `APQP` Checklist | Phase gates (`TG-0..9`), owners & baseline deliverable list | Gate completion evidence & remarks | `TG-0..9` | `QA Lead + PM` |
| `QA-02` | `Control Plan_.xlsx` | Characteristics, tolerances & approved sample rules from the single PRS baseline | Actual station inspection records | `TG-7` | `QA + EMF Lead` |
| `QA-03` | `PFMEA` / `DFMEA` Skeleton | BOM parts & Process Flow (`PFD`) steps | `Severity × Occurrence × Detection (RPN)` | `TG-3/7` | `EHW/EMF + QA` |
| `QA-04` | `FQC` & `PDI` Checklists | Customer part #, PO #, serial range, label/packing rules from PRS | Actual measured values & inspector sign-off | `TG-8/9` | `QA Lead` |
| `QA-05` | `PPAP` / `PSW` Index | Manifest of released `BOM`, `DVP&R`, `Control Plan`, `MSA`, `SPC` | External lab certs & customer `PSW` sign-off | `TG-8` | `QA Lead + CLIENT` |

### G. HR, Operations, Service, IT & Senior Management (`11 HR` / `12 SIT` / `0 ADMIN`)
| Doc ID | Document | Auto-Drafted from Customer Baseline / Event | Blank / Human / Native Upload | Trigger | Approver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `HR-01` | `Employee_MRF`, Offer & Asset Sheet | Role, dept, skill matrix & `HR_HIRE_08` Asset/ESD kit | Candidate BGV, signed contract (`Native Upload`) | `Vacancy / Hire` | `HR Lead + ADMIN` |
| `SIT-01` | Warranty & `RMA` Authorization | Serial/IMEI as-built `FW/HW` rev (`DEL-07`) + dispatch warranty | Field diagnosis, replaced parts, repair sign-off | `Service Ticket` | `SIT Lead` |
| `ADM-01` | `4M` Change Request (`4M-01..03`) | Impacted projects, `BOM`s & open builds | CFT risk evaluation & customer approval | `4M Event` | `ADMIN + QA + CLIENT` |
| `ADM-02` | Audit Readiness Dossier | Clause-by-clause status (`Missing/Draft/Released/Expired`) + hashes | External ISO/IATF/AIS certificates (`Native Upload`) | `Audit` | `ADMIN + QA Lead` |

---

[Stage, owner and track reconciliation](../07_Lifecycle_and_Engineering/Lifecycle_Stage_Owner_and_Track_Mapping.md) identifies where the same source code has a different phase, role or output in the checked-in registry.

## 3. Handoff Crosswalk: `New Hexa Format (894 Rows)` ↔ Auto-Draft Deliverables

[New Hexa stage review crosswalk](../Reference/Supporting_Files/01_Master_Architecture_and_Governance/New_Hexa_Stage_Review_Crosswalk.xlsx) lists the 82 source stage rows. Candidate company phases are review aids. Confirm each applicable stage ID, owner and track against the configured lifecycle before adopting a mapping.

This table is a source-reference crosswalk, not a competing execution sequence or an adopted stage registry. Section 1 governs the approved drafting order and the master/lifecycle plan governs actual configured stages. Initial architecture/KPA/tentative BOM precede schematic/PCB; later rows may refine them, not postpone their first creation. Source role numbers and HW/Gate aliases do not seed departments or grant permissions. Resolve outstanding source-stage discrepancies before activation.


> **Linking Convention:** Relying on filenames alone is fragile. Instead, link documents by **Stable IDs** in document metadata (`New Hexa Gate & Stage Code` + `Matrix/Doc ID`, e.g., `Gate 1 / G1 -> DEL-02 HSI`) plus this source crosswalk, pending verification against the configured lifecycle, from [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../Reference/Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx) (`HW+FW+SW` sheet, `Stage Code`, `Gate Exit Deliverable`).

| New Hexa Gate (`HW+FW+SW`) | Active Tracks | New Hexa `Gate Exit Deliverable` Scope | Linked Auto-Draft Deliverable / Workflow |
| :--- | :--- | :--- | :--- |
| **Gate 0: Kickoff, Technical Feasibility & System Sizing** | `PM`, `EHW`, `MMF`, `FW`, `SW`, `SCM`, `QA`, `OPS` | Project Charter, Feasibility & Prelim Costing (`G0_01`–`G0_05+`), PRS, Quote/Contract Review | `DEL-10` (PRS; legacy CRS alias), `DEL-13` (`Fin Budget`), `DEL-15` (`Sales Quote`), `SAL-01..06`, [Sales Workflow](../01_Master_Architecture_and_Governance/Department_Graphical_Automation_Workflows.md) |
| **Gate 1: Concept, Architecture & Interface Freeze** | `EHW`, `FW`, `SW`, `MMF`, `QA` | `PRS`, `SAR`, `HSI`, `PRD`/`SRS`, `02_ESW_SDP`, `03_ESW_SADD`, Enclosure Spec | `DEL-01` (`PRS`), `DEL-02` (`HSI`), `SW-01..03`, `FW-01..02`, `MECH-01` |
| **Gate 2: Proof of Concept & Subsystem Bring-Up** | `EHW`, `FW`, `SW`, `MMF` | PoC Bring-Up Report, Tentative HW Test Checklist (`T-01..T-11`), Basic Test Code | [Hardware Bring-Up & Tentative HSI Checklist](../07_Lifecycle_and_Engineering/Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md), `DEL-03` (`Test Workbook`), `DEL-04` (`FW Pkg`) |
| **Gate 3: Detailed Engineering & Prototype Tooling** | `EHW`, `MMF`, `FW`, `SW`, `SCM` | `KPA`, `DFMEA`, Schematic/Layout, Final `BOM`, `SW FMEA`, `PR`/`PO` for proto | `DEL-09` (`BOM`), `DEL-11` (`Key Part`), `SW-04`, `FW-03`, `PUR-01..03`, [Purchase Workflow](../01_Master_Architecture_and_Governance/Department_Graphical_Automation_Workflows.md) |
| **Gate 4: Prototype Integration & Alpha Validation** | `EHW`, `FW`, `SW`, `QA` | Alpha Integration, `HW-FW` Functionality Test, `SW` Testing & Verification | `DEL-03`, `DEL-04`, `SW-05`, [Final Validation Plan Part 4](../07_Lifecycle_and_Engineering/Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md) |
| **Gate 5: Design Verification (DV) & Environmental Stress** | `EHW`, `MMF`, `QA`, `FW` | `DVP&R`, EMC/ESD/Thermal/IP67 Lab Reports, `MECH` Leak/Tolerance | `DEL-06` (`DVP&R`), `MECH-02`, [Final Validation Plan Part 4](../07_Lifecycle_and_Engineering/Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md) |
| **Gate 6: Field Validation, Homologation & Pilot Sign-Off** | `QA`, `EHW`, `FW`, `PM` | Field Trials, Applicable Certification / Homologation Dossier, Pilot Sign-Off | `DEL-06`, `ADM-02` (`Audit Dossier`) |
| **Gate 7: Pre-Production Pilot & Controlled Launch** | `EMF`, `QA`, `MMF`, `SCM` | `Control Plan`, `PFMEA`, `EOL` Test Jig Specs, Startup Checklist, `FAI` | `DEL-05` (`Jig Pkg`), `QA-02..03`, `MECH-03`, [EOL Jig Specs Part 3](../07_Lifecycle_and_Engineering/Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md) |
| **Gate 8: Industrialization, Part Approval (PPAP) & Ramp-Up** | `QA`, `EMF`, `SCM`, `OPS` | `PPAP`/`PSW`, `MSA`/`SPC`/Calibration, `EOL` Unit Records, `FQC`, `NCR`/`SCAR` | `DEL-07` (`EOL Unit`), `DEL-08` (`NCR/8D`), `QA-04..05`, `PUR-04`, [QA/Mfg Workflow](../01_Master_Architecture_and_Governance/Department_Graphical_Automation_Workflows.md) |
| **Gate 9: Handover, Audit Compliance & Project Closure** | `PM`, `QA`, `OPS`, `SAL`, `FIN` | `PDI`, Install & User Guide, Project P&L Closure, `3-Way Match`, `RMA` Handoff, `LLR` | [`DEL-12` (E6 Installation Manual)](../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md#e6-installation-manual-data-bindings), `DEL-13` (`P&L`), `DEL-14` (`3-Way Match`), `SIT-01`, `ADM-02` |


## Optional example — not a default project requirement

For an automotive tracking project, AIS-140 may be an applicable certification reference when the approved project scope, market and controlled standard edition require it. Another project uses its own applicable standards or an authorized not-applicable decision. This example does not fix the project name, impose certification on every project, supply test limits, or establish compliance.

### Deliverable ID alignment

Source IDs resolve to the maintained output below. Apply the listed owner specification for content and the published workflow for applicability, routing and revision. Source aliases, tabs and mixed bundles do not create additional default documents.

| Source ID | Maintained output or reference |
|---|---|
| DEL-01 | ENGG Domain A, the main PRS |
| DEL-02 | ENGG B2, HSI |
| DEL-03 | ENGG D2, combined bring-up and EOL test workbook |
| DEL-04 | ENGG C2/C5, firmware release and applicable test-mode handoff |
| DEL-05 | ENGG E3, production station and fixture package |
| DEL-06 | ENGG D1, DVP plan and evidence-backed verification results. Drafting fills only the plan. |
| DEL-07 | ENGG E4, unit test record and evidence |
| DEL-08 | ENGG E4, linked NCR and retest history retaining original failure |
| DEL-09 | ENGG B6, controlled BOM and variant data. Costing and Purchasing status use approved linked records. |
| DEL-10 | Review view of DEL-01/PRS. CRS is a legacy alias, linked clarifications are portal history. |
| DEL-11 | ENGG B4, key-part analysis feeding the tentative BOM |
| DEL-12 | ENGG E6, installation and user manual. E5 remains the separate Quick-Start output. |
| DEL-13 | Finance Project P&L. Reuse quote, feasibility estimate and actual spend sources. |
| DEL-14 | Finance/Purchasing invoice match and payment voucher. Use approved quantity and price policies and retain the vendor original. |
| DEL-15 | Sales/Finance quotation and costing input. Use approved commercial terms and restrict internal costing. |

See the [ENGG Blueprint](../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md#3-master-deliverable-templates-catalogue-all-domains), [Finance Expense plan](../06_Finance_and_Expense/Finance_Expense_Portal_Master_Plan.md) and [workbook field binding reference](Drafting_Workbook_Field_Bindings.md). The [master settings section](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) owns configurable limits.

## 4. Document control, native upload, audit and Shared Vault

<a id="source-31"></a>
<a id="source-31-ssm-one-document-catalogue--auto-drafting-audit-and-native-upload-rules"></a>
### Consolidated generation and role Docs Vault plan

This merged workflow owns generation, document control, native upload and Vault rules. The [master plan](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md) owns organization, permissions and lifecycle policy; the [multi-track roadmap](../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) owns stage/dependency definitions. The retained JSON registry and reference appendix preserve D01–D38 family IDs. Add versioned document profiles within those families for distinct formats, roles and deliverables; do not create duplicate plans or one mandatory file per family. This is a planning update; source files do not establish deployed template support.

### Current draft sequence and Vault loading

Use section 1 for selected working requirements, PRS/DVP review drafts, client row sign-off and authorized baseline lock. CRS is an alias of the same main PRS record; intake, clarifications and scope notes do not become duplicate default files. The ENGG blueprint owns engineering contents. The parameter library supplies candidates, not the approved project scope.

Use the approved document-specific editable template, controlled header/footer and supported layout. Drafts remain unissued until their own review/release. Vault lists load summaries; fetch registration details when opening a document and the full snapshot only on Preview. Keep explicit refresh and avoid background bulk loads.

### Source reconciliation and priority

| Supplied reference | Use in this plan |
|---|---|
| [Role and stage drafting specification](../Reference/Exported_Documents/SCMS%20Role-Based%20%26%20Stage-Wise%20Auto-Drafting%20Docs%20Master%20Specification.docx) | Role/document coverage, generation pipeline, variables and audit dossier candidates |
| [Header and footer template](../Reference/Supporting_Files/04_Customer_Intake_and_Drafting/Templates/Autodrafted%20Template%20%28Header%20Footer%20Reference%29.docx) | Visual source for issuer branding, document metadata, page numbering and approval slots; replace its environmental-procedure body |
| [Intake drafting profiles](../04_Customer_Intake_and_Drafting/SCMS_Portal_Intake_Handoff.md#intake-drafting-profiles-and-bindings) and [template bindings](../Implementation_Data/SCMS_Customer_Data_Drafting_Templates.json) | Ten intake-based draft profiles, field provenance, unknown states and limits |
| [Expanded customer intake](../Reference/Supporting_Files/04_Customer_Intake_and_Drafting/SCMS_Expanded_Customer_Intake_Question_Bank.xlsx) and [intake handoff](../04_Customer_Intake_and_Drafting/SCMS_Portal_Intake_Handoff.md) | Stable questions/parameters, units, conditional branches, role routing, clarification and baseline acceptance |
| [Company audit checklist](../Reference/Exported_Documents/Smart%20Company%20document%20management%20system%20audit%20checklist%20.xlsx) | Coverage checklist for Design Development Support, HW, Production & Assembly, OEM audit and AIS140 sheets; individual applicability requires review |

Reconcile references against the latest user decisions and configured lifecycle. The specification's 25 role labels are candidate functions, not 25 departments or a fixed role count. Keep the initial configurable 12-department registry. CFT/PM maps to Operations; DOC_CTRL is a configured document-controller capability, not a required new department. SW_BE/SW_FE/SW_APP are SW role profiles; STR/DSP are Procurement/store/dispatch responsibilities unless explicitly configured otherwise; TST is a testing function shared by QA/execution owners. RND, FAC and LEG map to explicitly configured department scopes. MMF retains the confirmed enclosure/3D stages. One person can hold several authorized department/role assignments.

Do not import source sample addresses, company names, dates, prices, revenue/KPI targets, engineering limits, schedules, signatures or certification banners as facts. Store approved values in versioned company/department settings. In-house SMT/THT remains outside the agreed production scope unless separately adopted; retain supplier evidence and outsourced-PCBA acceptance where applicable. NDA requiredness remains customer/program-configured. Standards, sampling methods, severity, certification and audit clauses require confirmed applicability. This plan inventories possible document coverage without certifying legal or standards completeness.

Source stage bindings need a reviewed crosswalk to stable configured IDs: for example the specification places DFMEA at HW_13 in one section and HW_11 in another, and DVP planning at HW_14 versus HW_12. Legacy G0_00/OTS/ESW aliases must not create or rename stages automatically. Unresolved bindings stay marked for mapping before activation. The intake workbook is the human-review question bank. The companion drafting JSON contains document profiles and field bindings, not a question-bank export. Before implementing generation, map workbook fields to the portal's stable parameter IDs and pin the header/footer template version.

### Settings and coverage contract

Maintain one versioned profile registry keyed by stable profile ID and family ID. Each profile defines title/subtype, owning department and role capability, business context, project track/variant applicability, phase/stage IDs or operational trigger, required/optional rule, prerequisite evidence, source-field bindings, calculations/units, editable fields, output format, template/branding version, review/approval/release route, confidentiality and retention. Keep source aliases and a reviewed mapping status. Every applicable stage must resolve its required deliverables or an authorized recorded not-applicable decision; an unconfigured profile is a visible gap.

Admin configures shared company identity, numbering, department registry and authority limits. Authorized leads maintain their own profile content, stage/default-task bindings, fields and permitted preparer/reviewer assignments. Cross-department changes and approval authority follow configured governance; a lead cannot broaden their own access or bypass independent review. Stage RACI and document review/release roles are linked but distinct. Resolve current assignees through department/role membership, including multiple departments per lead, and retain historical actors and pinned configuration on existing work.

### Customer data profiles and progressive drafting

| Supplied profile ID | Family mapping | Allowed draft |
|---|---|---|
| INTAKE_SUMMARY | D03 | Portal enquiry-summary view; not a separate mandatory document |
| CRS | D04, D08 | Legacy alias/review view of the same main PRS record/revision; no second requirements output |
| CLARIFICATIONS | D04 | Linked PRS/specification-row questions, responses and changes; not a separate mandatory log document |
| SCOPE | D04, D05 | PRS scope/assumptions and acceptance sections; not a separate default file |
| FEASIBILITY_INPUT | D05 | Department review input packets |
| QUOTATION_INPUT | D06 | Scope/estimate input; costs and commitments require Finance/Sales evidence |
| PRS | D08 | Requirements draft awaiting technical/baseline review |
| FUNCTIONAL_REQ | D08, D09 | PRS functional sections; a discipline-specific SRS is separate only when applicable |
| TARGET_SPEC | D08 | Target-value rows within PRS; not a separate default file or a verified product datasheet |
| DVP_PLAN | D13 | Planned verification rows; actual results remain empty |

Reuse authorized customer/profile data and SOR candidates; ask only applicable missing/conflicting questions. Keep stable question/parameter IDs, original text, clause/page, value, unit, comparator, conditions, variant, source revision and answer state. Zero/false, unknown, not applicable and intentional blank are distinct. Reviewed normalization never silently overwrites original values. Intake supports save/resume, clarification and versioned customer/engineering acceptance. Architecture, final pin maps, stress conclusions, FMEA assessments, actual tests, change decisions, PPAP and released claims require later-stage sources.

### One contextual creation flow and generation pipeline

| Entry | Trigger | Result |
|---|---|---|
| Smart Import | Review extracted values and resolve source matches | Reviewed updates to the authorized target record |
| Native Upload | Register an original file with its applicable profile and permissions | Controlled original and revision in the Vault |
| Generated Draft | Select an applicable profile and its available project inputs | Editable, unissued draft linked to the input and template revisions |


1. From a role workspace, task, stage or Docs Vault, open one compact dialog. Prefill project/enquiry, applicable stage, role, profile, owner and available verified fields. Common/operational documents can have no project. Show Draft, Upload original and Reuse where supported; explain missing inputs inline.
2. Resolve bindings using authorized source records and exact revisions. Show the parameters used, their provenance and gaps. AI can suggest editable wording from this context; use validated calculations for numbers and retain deterministic source links. Uploaded files retain original bytes, type, size, checksum and immutable revision metadata.
3. Preview the document with the configured issuer, role/department, title, numbering, revision, classification and page fields. Allocate controlled numbers on save with retry protection. Use A4 portrait DOCX/PDF for narrative reports and genuine XLSX plus A4 landscape PDF for matrices/registers where the profile supports them. Unsupported rendition formats show an explicit capability gap.
4. Save one draft/record and link it immediately to its role vault, project/stage/task and central index. Save/upload retries must not create duplicate records or lose manual edits. File/metadata failures retain a recoverable draft and visible retry status.
5. Submit the exact revision through configured preparation, review, approval and release. Approval metadata comes only from actual receipts; signature images and content hashes do not establish signing authority. External certificates/legal documents retain actual issuer and validity; generate only permitted cover/index or company declaration drafts from evidence.

### Role Docs Vault and audit readiness

The role's **Docs Vault** is a filtered view of canonical controlled documents, with the same four contexts: Common & Standards, Internal Projects, Client Projects, and Department Operations & References. Show owned templates, prepared drafts, assigned reviews, current released revisions, linked evidence and review/expiry status. One person with multiple roles can switch or combine authorized role scopes; one document can be linked into several views without copies. Central document control indexes the same IDs and revisions.

Audit dossiers map each applicable checklist item/clause to its owner, required profile, source record, exact file/revision, review status and validity. Distinguish Missing, Draft, In review, Approved/released, Expired, Superseded and Not applicable with rationale. A blank template is not completed evidence. Audit indexes link project evidence in place; approved bundles capture a manifest of exact revisions and hashes. Share only explicitly authorized content, with HR/Finance/client/security details filtered at list, preview, export and download.

Use the audit workbook as source coverage, including engineering, production, company/factory, software/version/access/backup records, team/competency, equipment/calibration and applicable certifications/licenses. The supplied specification's claimed item counts and numbering must be checked against workbook rows before importing; its overlapping AIS140 ranges are not authoritative item IDs. Store the checklist edition/customer/program and applicability decision. A readiness percentage is document coverage, never a claim that the company passed an audit.

### Company updates and automatic refresh

| Company/source update | Automatic response | Controlled decision |
|---|---|---|
| Company identity, logo, location, numbering or branding | Refresh current settings/index; identify dependent editable drafts | Preview section changes; keep issued documents on their original branding/number |
| Lead/member, role capability or RACI change | Refresh permitted views and future routing; flag pending assignments | Authorized transfer/review of pending work; keep original preparation/signatures attributable |
| Requirements, BOM, design, test or linked evidence revision | Detect affected draft sections and consumers; mark stale sources | Diff and merge with manual edits preserved; new document revision for approved/released output |
| Policy/SOP/template/standard or audit checklist update | Create review work, affected-profile list and acknowledgement tasks as configured | Review, approve, publish and set effectivity; preserve previous versions and prior acknowledgements |
| New inspection, ticket, CAPA, training, stock or Finance event | Update authorized live registers/index; propose related report sections | Actual dispositions, stock/spend and business decisions use their own workflows |
| Scheduled review, expiry or missing source | Deduplicated reminders and draft review task to configured owner/alternate | Owner verifies actual renewal/review; no invented date, certificate or completed check |

Configure event/recurrence rules, source versions, assignees, time zone, quiet hours and escalation. Queue processing uses idempotent event keys, visible errors/retries and permission checks. Editable documents receive proposed diffs; published documents remain immutable and obtain a superseding revision through review. Audit exports are dated snapshots while live indexes can refresh. Record who changed what and which profiles/projects/roles were affected.

### Delivery and acceptance

Deliver through the existing web plan: (1) reconcile profile/family/role/stage/question mappings and source conflicts; (2) save versioned Settings with lead/member permissions; (3) complete customer profiles plus shared header/footer and contextual draft/upload/reuse; (4) extend the same engine across all applicable stages and operational roles; (5) connect role vaults, audit coverage and controlled update events; (6) verify shared TEST persistence and then Android parity. The Android client consumes the same profiles and authorization; it does not create an independent template catalogue.

Acceptance uses fictional records: exercise all ten phases and applicable track variants; every configured role/department and a lead with multiple departments; each supported output format; common and project contexts; source provenance, units, missing/conflicting answers and manual-edit preservation; exact review/alternate approval; upload/download checksum; save/reload and replay; denied cross-department/client/HR/Finance access; company/lead/template/source updates; expired evidence, superseding revisions and audit manifests. Maintain a profile-by-role/stage coverage list with Supported, Planned, Needs source mapping and Not applicable status. Coverage must include every active required stage/profile before declaring completion. Local tests, generated templates and planned profiles do not prove live deployment or audit acceptance.

---


## 5. Department lead-maintained document and audit profiles

The controlled list must not be Admin-only. Each department lead can manage that department's own active profiles, subject to the shared server-side department permission. One versioned registry is the source for both the **manual upload document-type list** and the **auto-draft chooser** so the lists cannot drift apart. Admin has cross-department oversight; Android reads the same active registry and scope instead of carrying a separate mobile catalogue.

### Profile fields and audit coverage

For each profile, preserve a stable profile ID and canonical D01–D38 family mapping, with owning department, clear title/subtype, project or non-project use, audit/checklist source and edition, applicability rule (required / conditional / optional / authorized not-applicable), accepted formats, allowed intake route (manual original, structured draft, or both), supported draft template/revision, source-field/provenance expectations, confidentiality, reviewer/approval path, and active/retired state. Identify unsupported or unmapped source entries as visible gaps; do not silently omit them or create a second family registry. Existing Catalogue and checklist sources define the candidate coverage baseline—"all possible" coverage still requires a row-by-row applicability review against the supplied audit checklist and adopted customer/program requirements, not a claim of universal legal or standards completeness.

### Department lead editing boundary

- A lead may add, rename, revise applicability/format/route, update the department's draft template, and retire or restore only profiles owned by that lead's authorized department. New department subtypes must select an existing canonical family; stable IDs are never renamed or reused.
- Changes publish as a new department-profile revision with actor, timestamp, prior/new values and reason. New uploads/drafts use the current revision. Existing saved drafts, document identity, original binaries, approvals and issued revisions retain the revision under which they were created; changes never rewrite history or silently make a previously required item disappear from an in-progress project.
- Cross-department or Common & Standards profiles, a new D01–D38 family, changes to company-wide audit policy, and approval/release authority require the designated Document Control/governance owner. Routine edits to an existing department-owned profile do not require Admin to perform them.
- Enforce access in the server/database as well as in Settings UI. A lead cannot change another department's list, grant themselves document or approval permissions, bypass reviewer/signature rules, or turn an uploaded/drafted item into Approved, Released, certified or audit-passed.
- Provide a change preview showing affected future projects/tasks and a warning when a new revision affects required coverage. Keep old revisions visible to historical records and audit indexes.

### Acceptance criteria

1. Build the candidate inventory by reconciling all existing upload types, all auto-draft entries, the D01–D38 subtype registry, role/stage profiles, the supplied audit checklist and departmental-special-features specification. Record source, owner, project/non-project scope, applicability and gaps for every row.
2. For each department, verify a lead can add/edit/retire/restore an owned profile; cannot alter another department or a global profile; Admin can review all; and unauthorized member/client calls are rejected by the server.
3. Verify one source registry updates both the manual-upload and auto-draft lists, including after refresh and on another authorized client. Android renders the same eligible profiles with its compact interaction and cannot widen access.
4. Verify published changes create a revision, leave existing documents and issued outputs untouched, keep audit provenance, and preserve human review, approval and release gates.
5. Keep source checklists as applicability evidence. A coverage percentage measures configured records only and never states an audit passed.


## 6. Shared Vault organization and client sharing

Use the existing Documents / Shared Vault, not a parallel document manager. Project and department entry points open the same canonical document/revision. Folders/subfolders and tags organize existing records beneath the catalogue contexts; they do not create duplicate originals or replace lifecycle/document approval states.

Folder restrictions intersect existing organization, document, project, department and client permissions; Common never means public. Validate same-organization parents, grants and tag assignments; prevent hierarchy cycles. Restricted ancestor rules apply consistently, including any permitted child-only access without exposing parent/sibling metadata. Moving or deleting folders must never silently widen access or turn protected records into accessible Unfiled records. Admin manages folder/tag setup, access rules and capability delegation. Operations Lead gets bulk move/tag by default within their assigned scope. Admin can explicitly delegate a scoped capability. Check authorization for every selected record and the destination on the server. Show the affected scope and apply the bulk change atomically. An Operations Lead move cannot widen visibility. A department lead retains separate permission for their own templates and profiles. Retired tags retain history.

Sharing has two routes:
- Existing authorized staff/client: copy a canonical portal link, rechecking access on open. Copying a link grants no new access.
- External client review/approval: a scoped recipient invitation/link for one client-safe document revision, with explicit permitted action (view or review/approve), expiry and revocation. This is a planned guest workflow, not a public Vault/folder. Identity assurance and delegated approver authority must be configured and verified before acceptance; possessing/opening the link alone is not approval. Keep internal costing, private remarks, sources and other revisions outside the shared payload. Record the exact presented revision, decision, verified actor and evidence. Revision changes invalidate pending acceptance or require a new invitation. Guest access never grants organization membership or broad document permissions.

The external route requires a reviewed server contract and authenticated/verified-recipient acceptance tests before activation. No live access, public endpoint or anonymous approval is enabled by this plan. General public search/validation remains a separate decision, not implied by client sharing.

Private file delivery is authorized server-side and short-lived. Log access-link issuance accurately; do not label it a completed download. If required audit persistence fails, do not issue access. Existing signed URLs may remain valid until expiry; do not promise instant revocation without an enforcing delivery path. Preserve document history and immutable issued revisions.
### Sales-led client communication and sharing authority

Sales is the primary coordinator for client-facing document communication and invitations. Technical departments prepare/review their content and hand the approved client-safe revision to Sales; they do not independently contact the client by default. An employee prepares a share request for confirmation by their configured lead/manager. A Sales lead or manager with the explicit client-sharing capability may issue it directly within their authorized customer/project/document scope; a title alone never grants that capability. Other departments communicate directly only under an explicitly configured delegation or exception. Lead/manager confirmation authorizes the sharing action, not technical approval or document release. Label review drafts clearly where sharing for client sign-off is permitted. Record requester, confirming authority, sender, recipient, purpose and exact revision. Preserve existing confidentiality, guest-verification and release rules; do not require a redundant new manager approval from a lead/manager already authorized to share within that scope.
### Retention, access and disposition

Document Control maintains the approved retention and access policy by family/profile and jurisdiction or contractual applicability where required. Store the policy revision, retention start event, disposition status and responsible owner with the register. Show missing policy configuration for review. An issued revision stays immutable. Authorized archive or disposal follows the approved disposition route and retains the allowed audit history. Apply a recorded hold where required. Check access against the exact revision when opening or sharing; use the existing client-sharing rules above.

## Reference appendix — stable families and applicability

The family count remains **38**; historical source coverage remains **89 blocks / 90 source-family links**. The complete family objects, source IDs, overlays and mapping history remain in the [JSON registry](../Implementation_Data/SSM%20One%20Document%20Catalogue%20-%20Auto-Drafting%20Audit%20and%20Native%20Upload%20Rules.json). These are coverage categories, not a unique-template total or required file count.

<details>
<summary>Reference tables: roles, lifecycle coverage and family applicability</summary>

### Role and document coverage

| Configured role/function | Drafts, registers and deliverables | Existing families / required inputs |
|---|---|---|
| Every lead and member | Scoped SOP/WI, responsibility matrix, task/checklist, review minutes, KPI/risk inputs and controlled blank forms | D01, D25, D30, D32, D38; actual assigned work and approved procedures |
| Executive, Operations/CFT/PM and document controller | Quality/manual/policy drafts, charter, eight-tab PMSS summaries, controlled-document/format indexes, gate decision records, management review, risks, improvement and closeout | D01, D08, D25, D30–D33, D38; approved company data and recorded decisions |
| Sales and authorized client | One main PRS with customer requirements/SOR traceability, scope and linked clarification history; enquiry/feasibility portal records; applicable quotation/offer, NDA, order/customer records and acceptance | D02–D08; client sees only explicitly shared project/revision; commercial issuance needs approved terms |
| EHW and assigned R&D | PRS, SAR/block/HSI metadata, KPA, BOM, DFMEA, schematic/layout checklist, PoC/DVP plan and report, ECO/ECN and release index | D08–D16; reviewed design/parts data and actual evidence; native design originals uploaded |
| Firmware | Development plan, SWRS/SRS, architecture/design, HSI, code/static-analysis review, smoke/integration plan/report, configuration/release recipe, maintenance/change | D08–D10, D13–D16; source/build/test versions and verified tool outputs |
| SW backend/frontend/mobile | PRD/SRS, functional/design/API/data/telemetry contracts, UI review, software FMEA, security/performance/compatibility tests, release/deployment and incident summaries | D08–D10, D12–D15, D36; actual contracts, source/build, reviews and test/deployment evidence |
| MECH and MMF | Assigned enclosure/CAD review, tolerance/clearance, mechanical risk, tooling/custody/maintenance, FAI, torque/assembly WI, leak/dimensional plan/report | D09–D10, D12–D14, D17, D20–D24, D34; exact CAD/tool/part revisions and measurements |
| Procurement, stores and dispatch | PR, RFQ/quote comparison, PO, supplier qualification/ASL/scorecard, supplier PPAP, GRN/inspection index, FIFO/kitting, packing/challan/serial manifest | D18–D19, D11, D23 and D01 operational subprofiles; approved suppliers, actual transactions/serials and Finance terms |
| EMF assembly/production | PFD, PFMEA, control plan, station/startup WI, build traveler, traceability, process checks, capacity/5S/yield/scrap, maintenance | D20–D24, D34; applicable released configuration and accepted outsourced PCBA; no invented MES/instrument feeds |
| QA and authorized test/release functions | APQP checklist, DVP plan/report, IQC/IPQC/EOL/FQC/PDI, MSA/calibration indexes, NCR/SCAR/8D/CAPA, PPAP/PSW dossier, certification and audit readiness | D12–D13, D19–D25, D31–D33; evidence-bound disposition; external certificates remain originals |
| Finance | Expense/reimbursement and budget reviews, estimate/costing inputs, invoice/receivable/payable registers, reconciliation, financial closing/MIS | D06, D11, D26, D38; authorized financial data, approved terms and actual settlements |
| HR, Operations and authorized legal function | Competency/skills/TNI/training, onboarding/BGV, controlled letters/contracts, manpower/capacity, policy acknowledgements, grievance and legal/license indexes | D01, D07, D27–D29, D31–D32; personal/confidential scopes and approved templates |
| Service, IT, facilities and EHS | Ticket/visit/RMA/service report, complaint/repair/return, recurring-issue review and improvement proposal, backup/access/security/DR drill reports, equipment/utilities and waste/service records | D25, D30–D38, D01; actual tickets/readings/logs; policy/incident summaries exclude credentials and protected personal data |

These functions are extensible. Adding a department/role requires reviewing its applicable profiles, requiredness, sources and permissions in Settings. Procurement transactions and related operational subprofiles remain linked software records with printable renditions; adding a draft never posts stock, commits spend or dispatches goods.

### Lifecycle coverage from TG-0 through TG-9

| Fixed phase | Applicable drafting coverage | Required source and completion boundary |
|---|---|---|
| TG-0 Kickoff, Technical Feasibility & System Sizing | Enquiry/customer requirements, clarifications, feasibility packets, scope/quotation input, charter/risk/PMSS as authorized | Enquiry can exist without project; dispatch creates Opportunity and feasibility work. Only accepted feasibility permits project start |
| TG-1 Concept, Architecture & Interface Freeze | PRS/SRS, architecture/HSI/API/interface drafts, quality/development plans, preliminary BOM and verification plan | Accepted requirement baseline and reviewed design choices; interface freeze needs actual sign-off |
| TG-2 Proof of Concept & Subsystem Bring-Up | PoC plan/report, research/bring-up log, fit/gap, prototype risk and gate review | Plans use targets; report results require actual samples, revisions and evidence |
| TG-3 Detailed Engineering & Prototype Tooling | Detailed design review, KPA/DFMEA, BOM, native design package covers, tooling/fabrication procurement and firmware/software reviews | Exact engineering revisions, parts, supplier inputs and configured approvals |
| TG-4 Prototype Integration & Alpha Validation | Prototype build/configuration, integration checks, HSI/contract validation, alpha report, issue/CAPA | Actual as-built HW/FW/SW/mechanical identity and observed outcomes |
| TG-5 Design Verification & Environmental Stress | DVP execution/report, environmental/security/performance evidence, risk/change/retest summaries | Measurements and genuine lab/tool reports; missing execution remains pending |
| TG-6 Field Validation, Homologation & Pilot Sign-Off | Field/service trials, homologation dossier/index, external certification evidence and pilot decision | Product/market applicability, actual reports/certificates and authorized decision |
| TG-7 Pre-Production Pilot & Controlled Launch | PFD/PFMEA/control plan, WI/startup, training/readiness, pilot traveler/capacity and supplier readiness | Released inputs, trained assignees, actual process validation and approvals |
| TG-8 Industrialization, PPAP & Ramp-Up | Applicable PPAP/PSW, MSA/calibration, FAI/IQC/IPQC/EOL/FQC, yield/capacity and production handoff | Actual manufacturing/inspection records and customer-specific submission requirements |
| TG-9 Handover, Audit Compliance & Project Closure | PDI/dispatch index, as-built/warranty/manual/service package, final audit, lessons learned and closure | Approved released content, genuine shipment/acceptance records and closure decision |

This table describes coverage, not permission to draft every output immediately. Each profile uses the project's configured stage and dependencies; documents may span phases or reopen through controlled change. Ready-made deployment and reduced tracks use applicable configured stages, not a second phase register. Recurring audit, HR, Finance, Service and IT work runs through operational triggers independently of project phases.


The historical 89 annexure item/note blocks are organized into **38 document/record families** with **90 family-to-source links** because source block B0545 maps to two families; D02 and D04 are clarification-only. A family is a logical group, not one mandatory file. These are coverage counts, not mandatory file counts. Unique subtypes and confidential scopes stay separate; no source requirement is discarded.

Use [the web implementation plan](https://github.com/narendok/ssm-new-web/blob/main/SSM_ONE_WEB_IMPLEMENTATION_PLAN.md) for web delivery order. The full source-block mapping is in [the catalogue JSON](../Implementation_Data/SSM%20One%20Document%20Catalogue%20-%20Auto-Drafting%20Audit%20and%20Native%20Upload%20Rules.json). The original source inventory is not included in this planning library.

<a id="source-31-confirmed-master-plan-alignment--1819-october-2026"></a>
#### Confirmed master-plan alignment — 18–19 October 2026

This section aligns the existing 38-family reference with the confirmed master-plan decisions. It does not create 38 mandatory files, certify implementation, or add another delivery roadmap. The original 89-block coverage and stable family IDs are unchanged. New UI/workflow capabilities are mapped as overlays; not every feature becomes a DOCX template. Document families attach to lifecycle stages through the master plan's versioned responsibility matrix; this merged workflow does not define or replace the stage model. Reusable-asset master, project configuration/reuse assessment, component/project certification evidence, and as-built genealogy are structured subrecords within existing families (D08, D10, D11, D13, D14, D23 and D31), not new family IDs or additional mandatory files. JSON records the same mapping under confirmed_master_plan_alignment and each affected family.

| Confirmed addition | Existing family IDs | Clarification |
|---|---|---|
| Template ownership and approval | D01 | Web-only scoped lead template editing; members fill/verify instances; authenticated Prepared by; lead review/return; configured CPO hardware/product, CTO software and CEO business/money routing; exact revision and separate release. |
| Customer onboarding and requirement intake | D02 D03 D04 D05 D08 | Pending customer registration with Sales/Finance reviews; separate progressive technical intake, assigned feasibility/conflicts and exact baseline acceptance. Customer form submission is not automatic activation or project start. |
| Research, visit testing and MOM | D13 D25 | Assigned R&D/Service mobile observations/readings/evidence generate reviewable report drafts. Service/complaint context remains distinct; not every visit is a nonconformance or DVP. Client-visible MOM is separately accepted/published with a notification; copy email subject/body only, manual sending. |
| People policies, forms and monthly reviews | D01 D27 D28 D29 | Web policy/template administration; mobile applicable policy reads, assigned forms, training and monthly self-review/feedback; leave/calendar, attendance/travel rules and reviewer scope remain contract-dependent. HR case privacy stays separate. |
| Timing matrix and reminders | D01 D27 D32 | Versioned configurable recurrence/event triggers, current assignees/reviewers, quiet hours, dedup and completion cancellation. Suggested defaults are organizational proposals, not IATF-mandated intervals. |
| Newsletter draft and common summaries | D38 D01 | Reviewable period summary rendition from permitted verified milestones, source pins and manual-edit preservation. No automatic external sending or invented achievements; no separate authority or mandatory document per project. |
| Client view, verification and feedback | D04 D13 D23 D25 D26 D38 | Published client project/order/service projection, company/individual isolation, required inputs, immediate eligible milestone feedback and independent support tickets. Scan/manual reference verifies permitted recorded device/document status, not physical authenticity. Keep internal costs/private remarks excluded. |
| Department and project Process Flow | D01 D21 D32 | Main lifecycle overview and lead Process Flow menu. Diagram configuration editing reuses the same protected settings contract; draft/validate/review/activate, history and gate checks. Production PFD is a distinct technical subtype, not the portal workflow editor. |
| Web/Android handoff | D01 | Separate web/backend master and Android build plan; explicit planned contract packet with caller scope, payloads, replay/version pins, receipts/readback and device acceptance. No mobile business backend or inferred installation. |

**Template decision:** authorized department leads maintain controlled web templates/header/footer and revisions; assigned members verify auto-filled source data and complete permitted fields. Preparation, lead review/return, applicable management approval and release remain separate exact-revision receipts. A signature image is not approval. Shared templates require explicit ownership; lead status does not itself grant template or executive-route authority.

**Drive placement:** each department can receive a task or document record through explicit assignment. Place the record by its business context, not by the assignee alone. Use the same four top-level groups in each department workspace:

1. **Common & Standards** — approved company/department standards, policies, SOPs, controlled blank templates, and the cross-department audit/QMS index and evidence records. It is the shared standards and audit area; use a configured standards owner rather than assuming a new “Standards” department exists. Organize records by owning department and audit scope. Keep one canonical record and link to it from reviews; do not make uncontrolled duplicate copies.
2. **Internal Projects** — internal company initiatives and project work, including their assigned tasks, decisions, and project-specific records.
3. **Client Projects** — external/customer project records, with the client and project access boundary applied.
4. **Department Operations & References** — non-project operational records and miscellaneous/reference material, including team knowledge base, approved reference links, recurring reviews, tickets, registers, and operational handoffs.

Project-specific evidence remains with its internal or client project, even when it is later reviewed for audit. The audit index in Common & Standards links to that canonical evidence, while common company/department standards and non-project audit records remain in the common area. Reuse one controlled template revision across instances. A policy, blank form, submitted response and completed review are different records, even within one family. Folder labels and task assignment do not grant access; ownership, explicit authorization, classification and confidentiality rules remain authoritative.

**Selected scope exclusions:** Google Drive/Docs/Sheets API/provider integration remains outside the selected implementation decision. No automatic email sending or mailbox-draft integration; MOM subject/content is copied for manual sending. No automatic publication, test pass, client acceptance, spend decision or project start. New client layout approval is a design baseline only. The supplied reference templates are listed above; runtime template import and generation remain subject to verified mappings and implementation.

**Verification boundary:** this merged workflow describes target behavior. Existing record APIs, template editors, private file persistence, source-calculation authority, ordinary employee/client/lead permissions, reminders, report generation and device flows require their own accepted contracts/evidence. The [web implementation plan](https://github.com/narendok/ssm-new-web/blob/main/SSM_ONE_WEB_IMPLEMENTATION_PLAN.md) governs web sequencing; the separate Android build plan and planned handoff govern mobile implementation.

**Generation boundary and editing experience:** portal templates may prefill structured drafts, indexes and reports from authorized, source-linked project records. Users edit structured portal entries and can preview the populated template and download a DOCX or PDF rendition where listed; a full rich-text/in-app DOCX editor is not required. The downloaded file is a rendition, not a released source of truth; changes that need to be authoritative return through controlled revision and review. The tentative BOM is created in the portal from the controlled parts/inventory catalogue; it does not reserve or move stock. Native schematics, PCB/Gerber packages, firmware/software source and build artifacts, mechanical STEP/CAD/drawing files, actual lab/test reports and certificates are authored or issued by their specialist tools/providers and uploaded or linked as controlled files. The portal can generate their metadata index/cover/checklist, not the files themselves. This merged workflow and its retained JSON registry are the document-family, format, and generation-boundary reference; web and Android delivery steps remain in their existing platform plans.

<a id="source-31-current-usable-flow--prioritize-these-independently"></a>
#### Current usable flow — prioritize these independently

| Family | Needed behavior | Format |
|---|---|---|
| Customer Register | Customer master and contacts refresh one Sales workbook | Existing records → genuine synced XLSX |
| Enquiries & Opportunities | One linked queue, owner, next action and review status | Software records |
| Master Specification / SOR | Customer inputs captured once with immutable source/revision | Versioned fields + downloadable DOCX/PDF rendition |
| Feasibility / contract review | Selected department/person reviews, evidence, conditions and notifications | Review records + DOCX rendition |
| Confirmed PRS / project start | Approved pinned baseline and explicit authorized project creation | Baseline record + DOCX |

NDA is required only when the configured customer/program calls for it. Quotation, sourcing, development, testing and production documents follow their applicable stage. Missing private DOCX/XLSX contracts block those saves; they do not make the entire catalogue a prerequisite for unrelated working features.

<a id="source-31-common-pack-and-the-four-document-groups"></a>
#### Common pack and the four document groups

Each of the **12 departments in the initial registry** maintains its applicable SOPs, authority/roles matrix, KPI definitions and blank templates/work instructions under Common & Standards. Reuse controlled revisions; do not generate a new common pack for every project. The registry remains extensible as the organization changes. Engineering disciplines remain workstreams. The shared common area also supports department-wide audit/QMS indexing and evidence, organized by department and audit scope.

- **Common & Standards:** approved company/department standards, policies, templates and definitions, plus shared audit/QMS indexes and non-project audit evidence. Keep one canonical record; cross-link project evidence rather than copying it here.
- **Internal Projects / Client Projects:** actual applicable internal or customer project records/files, linked to the same source and revision. Explicitly assigned department tasks and records remain in the relevant project context.
- **Department Operations & References:** customer/supplier/personnel registers, recurring reviews, tickets, non-project operational work, and the approved references/knowledge base.

Periodic reviews are record types, not another top-level folder. PPAP is a conditional type; Starred is a shortcut. Existing protected folder mapping is preserved until a reviewed change; this merged workflow defines target placement and does not itself move files.

<a id="source-31-department-catalogue"></a>
#### Department catalogue

All entries below are target/reference families. Actual readiness comes from saved records, file bytes and accepted contracts. Review frequency, owner assignments and requiredness are configured; source headings do not enforce them.

<a id="source-31-each-department"></a>
##### Each department

| Document / record family | Format | Use / applicability |
|---|---|---|
| Common operating pack: SOPs, authority matrix and work instructions | DOCX / approved references | Maintain one controlled pack per department/workstream; reuse its revision across projects. Includes engineering/SDLC/CI standards, FIFO and nonconformance procedures. |

<a id="source-31-sales"></a>
##### Sales

| Document / record family | Format | Use / applicability |
|---|---|---|
| Customer Register and contacts | Software records → synced XLSX | One managed Customer Register.xlsx from Customer master; refresh additions/changes, retain revisions. Not one file per customer and not external Excel import. |
| Enquiries & Opportunities register / pipeline reviews | Software records / review log | One linked queue and stage/owner/review tracking; pipeline review uses the same records rather than duplicate forms. |
| Master Specification / customer inputs / SOR | Versioned fields + DOCX | Capture known requirements once, preserve source/customer/revision, reuse in feasibility and project start. SOR is a rendition, not another source of truth. |
| Feasibility / contract review | Assigned review records + DOCX | Selected departments record scope, owner, due date, evidence, decision and conditions; one consolidated review links the contributions. |
| Quotation / commercial proposal | DOCX / commercial records | When an opportunity requires a commercial offer; scoped Finance input, explicit issuance and version history. |

<a id="source-31-hardware--rd"></a>
##### Hardware / R&D

Engineering document sections, required tables and team handoffs are maintained only in the [Unified ENGG blueprint](../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md). This appendix retains the distinct structured asset records below; these do not add mandatory standalone documents.

| Record | Format | Applicability |
|---|---|---|
| Reusable asset master and release package (D10 subtype) | Controlled asset record + native files/evidence | Maintain one master identity per reusable PCB/assembly, harness, FW/SW component, mechanical part/tool/fixture, or process module. Record owner, revision/status, interfaces, compatibility/limitations, source links/checksums, verification/qualification evidence and effectivity. Attach any component/asset certificate to its exact covered revision and scope, with issuer, standard/edition, tested sample/conditions, limitations, and validity. Native files remain authored in specialist tools and uploaded/linked. |
| Project configuration and reuse assessment (D08/D11/D14 linked subrecord) | Structured project record; DOCX/PDF summary only where useful | Pin exact asset revisions to a project/product variant; map requirements/interfaces; record fit/gap, adaptations/deviations, impact/risk, delta verification, component certificate links and their applicability, project-level certification/test requirements, evidence, decision/approval and any tailored/waived activity rationale. Reuse or component certification alone never proves finished-product compliance or waives a gate/certification. |
| As-built configuration and asset genealogy (D11/D23 linked subrecord) | Build/serial/lot records + evidence links | Record the released asset revisions and applicable component/firmware/software/harness/enclosure/tooling identities actually used by each build/serial/lot; link substitutions, production checks, nonconformance and change effectivity. |

<a id="source-31-procurement"></a>
##### Procurement

| Document / record family | Format | Use / applicability |
|---|---|---|
| Supplier qualification / ASL / ACML / performance and capacity | Supplier registers + review evidence | One supplier history with evaluation, on-site/system reviews, approved lists, scorecards/capacity/lead-time observations. No duplicate workbook per review title. |
| Supplier PPAP / submission warrant | Checklist + supplier evidence | Only applicable customer/product/supplier programs; a document-type/project category, never a fifth department Drive group. |

<a id="source-31-production"></a>
##### Production

Apply these families to the master plan's two manufacturing departments: **EMF** owns accepted outsourced PCBA receiving/traceability, line assembly/box-build, controlled firmware loading and production functional checks; **MMF** owns mechanical fabrication, finishing, subassembly and inspection. QA retains independent quality criteria and disposition. TST/EOL is not a separate current department; tests are assigned to the relevant process and authority. In-house bare-board fabrication and PCBA assembly remain out of scope.

| Document / record family | Format | Use / applicability |
|---|---|---|
| Tooling condition / custody / mold maintenance review | Asset/tool review records | Production maintains process tools; Engineering supplies design evidence; Facility handles custody where authorized. |
| Calibration / MSA / expiration review | Instrument register + evidence | Applicable instruments/gages/processes; Operations quality audit links the same authorized calibration evidence. |
| Line capacity / startup / process flow | Readiness records / PFD | When preparing an actual build/line; use recorded capacity and readiness, retain separate process-flow subtype. |
| PFMEA / control plan | Distinct structured templates / DOCX | Applicable manufacturing process; PFMEA and control plan retain their own fields/decisions and cross-references. |
| EOL / FQC / PDI | Measured unit records + uploaded evidence; DOCX/PDF rendition where useful | For actual build/dispatch units; serial, firmware, test/inspector evidence and explicit disposition, never generated passes. |
| 5S / OEE / yield / scrap / defects / KPI reviews | Operational registers + calculated views | When production observations/reviews exist; use defined formulas/time windows. Standards/templates are Common & Standards; completed non-project reviews are Department Operations & References, while project-specific evidence stays with its project and is linked from audit views. |
| Process-equipment PM / downtime / OEE | Maintenance and performance records | For applicable production equipment and actual maintenance/observations; Facility supports infrastructure separately. |

<a id="source-31-operations"></a>
##### Operations

| Document / record family | Format | Use / applicability |
|---|---|---|
| NCR / 8D / CAPA / lessons learned | Linked case and action records | When nonconformance or learning occurs; originating departments retain evidence and Operations coordinates the case. |
| Linked risk registers / project risk matrix | Scoped risk records | Combine repeated enterprise-risk titles into one index, with separate authorized strategic, financial, infrastructure/security and project scopes. No blanket shared confidential register. |
| Certification / statutory applicability and validity evidence (D31) | Applicability record + authentic external report/certificate | Keep component/asset certification attached to the exact PCB/assembly, enclosure/material, harness, or other covered revision; separately record project/finished-product certification for the exact combined configuration, customer, market, and applicable authority/lab scope. Link standards/editions, issuer, ID, test sample/configuration/conditions, limitations, validity and authentic source file. Component evidence may support, but never substitutes for, finished-product tests/approval. ISO/IATF/licenses/consents/NOC references are not automatically mandatory templates or claimed certificates. |
| APQP / internal audits / governance / management review | Assigned checklist/review records | Applicable program/governance reviews; one schedule/history links scope, customer feedback, risks and decisions across the current departments (12 in the initial registry). |
| DMAIC / improvement charter and tollgate evidence | Improvement project records | Only approved improvement work; real sign-offs/evidence, not a compulsory document for every client project. |
| Cross-department KPI definitions / dashboard | Definitions + authorized aggregate views | Reuse measured records and the reviewed formula from each department, not a second manually copied enterprise tracker. |

<a id="source-31-operations--legal"></a>
##### Operations / Legal

| Document / record family | Format | Use / applicability |
|---|---|---|
| NDA and confidential agreement | DOCX + actual agreement evidence | Only when required by the customer/program. Template belongs to Legal/Common; executed agreement is scoped to its case/project. Sales initiates/links, without Legal access. |

<a id="source-31-finance"></a>
##### Finance

| Document / record family | Format | Use / applicability |
|---|---|---|
| Receivables / MIS / financial KPI / closing / billing | Financial records + XLSX/DOCX renditions | Use Finance-owned records; Sales sees permitted commercial context. Tax invoice is a separate authorized rendition. IT tickets from the combined source note stay outside Finance records. |

<a id="source-31-hr"></a>
##### HR

| Document / record family | Format | Use / applicability |
|---|---|---|
| Skill matrix / TNI / training / manpower and workforce reviews | Restricted HR records + matrix rendition | Recorded competence/training/assignment; corporate scope unless project-linked work is needed. License governance is linked to Operations, not another HR workbook. |
| Onboarding / BGV | Restricted policy and case records | When an authorized onboarding/verification case exists; policy is Common, personnel evidence remains restricted. |
| Grievance / employee query | Restricted case register | Only actual authorized employee cases; not a generally shared project document. |

<a id="source-31-facility--maintenance"></a>
##### Facility / Maintenance

| Document / record family | Format | Use / applicability |
|---|---|---|
| Utilities / DG / electricity and water | Facility records + evidence | Actual utilities/assets/consumption/maintenance, with scoped Finance payment review; unknown source shorthand requires field configuration. |
| IT backup / security review / project IT tickets | Authorized IT records | Infrastructure work only; privileged configuration remains administrator-controlled. Split project IT tickets from financial billing in the source note. |
| Facility/security service / waste disposal / pest control | Contracts, service and disposal evidence | Applicable services/assets/schedules; actual agreements/qualified disposal evidence and private commercial terms. Short reminders are work tasks, not templates. |

<a id="source-31-avoid-duplicate-documents-and-unnecessary-work"></a>
#### Avoid duplicate documents and unnecessary work

Software registers, reviews, tasks, notifications, PR/RFQ/PO/GRN, work orders, releases and change cases remain authoritative software records. Create a file only for a useful controlled output or export. A reminder, dashboard, source note or certification reference is not automatically a new DOCX template.

Merged families preserve their meaningful subtypes: PRS and HSI; schematic/PCB/mechanical files; DFMEA and PFMEA; control plan and PDI; individual review contributions and the consolidated decision. Grouping never merges private Finance/IT/HR/Legal contents or overwrites revisions.

Legacy HLPL/SSM codes are source aliases, not instructions to renumber records. Official IDs come from the server. Certification/standards/license references stay conditional and unverified until real applicable evidence exists.

The web master plan already defines pilot sourcing, release/production/dispatch, change loops, audit and backend handoff. This merged workflow does not repeat delivery packs or create another approval checklist. Current verification status belongs in the platform plans; technical contracts remain separate. Android builds are governed by their own plan.

Source coverage checked: **89 of 89 unique annexure blocks mapped across 90 family-source links**. D02 and D04 reflect later clarifications and are not additional mandatory files. The source-block IDs and family mapping are retained in the JSON; the separate original source inventory is not included in this library. No live records, grants, policies, templates or application storage paths changed by this planning update.



</details>

Dated former-catalogue TEST and reconciliation snapshots are preserved in [Historical Evidence](../99_Archive/Historical%20Evidence.md#former-catalogue-verification-snapshots--consolidated-source). They do not certify runtime availability or an exhaustive unique-template count. The prior 54-family grouping remains historical; stable D01–D38 IDs are unchanged.
