# Customer Baseline Auto-Drafting Blueprint Across All Departments — Company-Wide Workflow & Department Handoffs

> **Purpose:** Complete architectural breakdown of **how auto-drafting works** from graphical requirement capture and client review through the locked **PRS requirements baseline**, covering **all non-hardware and remaining departmental documents** (`SW`, `FW`, `MECH`, `SAL`, `PUR`, `FIN`, `QA/EMF/EOL`, `HR/OPS`, `SIT`, `ADMIN`) alongside the 17-tab hardware/financial matrix ([HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx](../02_Backend_and_API_Contracts/HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx)).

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
2. **`Human Entry`:** Editable engineering judgment, RPN scores, root-cause 5W, or commercial margin decisions â€” left **explicitly blank/pending** in the initial auto-draft.
3. **`Native Upload`:** Vendor quotes, vendor tax invoices, NABL calibration certificates, signed customer POs, legal/e-waste manifests â€” **never generated or mocked**.
4. **`Station Telemetry`:** Live `EOL`, `IPQC`, `DSO`/`PPK2` readings â€” injected only from actual station/instrument logs.
5. **`Blank Until Approved`:** Controlled release number, final approver name, timestamp, and `RELEASED` watermark â€” locked until workflow approval completes.

---

For each applicable project, prepare PRS and DVP planning drafts from the selected working scope, then align them to the client-signed, locked revision. Record architecture and KPA decisions and the tentative BOM for SAR after the existing baseline controls complete. Map schematic, layout and downstream drafts to controlled inputs. Use the [current roadmap](https://github.com/narendok/ssm-new-web/blob/main/docs/PROJECT_LIFECYCLE_ROADMAP.md) for implementation order and acceptance.

## 2. Departmental drafting candidates and required evidence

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
| `SW-05` | Testing & Verification Plan/Report | Test case matrix mapped 1:1 to `SRS` requirements | Actual test pass/fail & screenshots | `TG-4/5` | `QA + SW Lead` |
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
| `FIN-03` | Advance Pay & Expense Voucher | Employee, project code, travel cap & 15/30-day aging status | Original bills/receipts (`Native Upload`) | `Request` | `Manager + FIN` |

### F. Quality Assurance & Manufacturing (`8 QA` / `6 EMF` / `7 EOL`)
| Doc ID | Document | Auto-Drafted from Customer Baseline | Blank / Human / Native Upload | Trigger | Approver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `QA-01` | `APQP` Checklist | Phase gates (`TG-0..9`), owners & baseline deliverable list | Gate completion evidence & remarks | `TG-0..9` | `QA Lead + PM` |
| `QA-02` | `Control Plan_.xlsx` | Characteristics, tolerances & sample rules from PRS/`PRS` | Actual station inspection records | `TG-7` | `QA + EMF Lead` |
| `QA-03` | `PFMEA` / `DFMEA` Skeleton | BOM parts & Process Flow (`PFD`) steps | `Severity Ã— Occurrence Ã— Detection (RPN)` | `TG-3/7` | `EHW/EMF + QA` |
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

## 3. Handoff Crosswalk: `New Hexa Format (894 Rows)` ↔ Auto-Draft Deliverables

> **Linking Convention:** Relying on filenames alone is fragile. Instead, link documents by **Stable IDs** in document metadata (`New Hexa Gate & Stage Code` + `Matrix/Doc ID`, e.g., `Gate 1 / G1 -> DEL-02 HSI`) plus this canonical crosswalk against [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../07_Exported_Docs_and_References/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20(894%20Rows).xlsx) (`HW+FW+SW` sheet, `Stage Code`, `Gate Exit Deliverable`).

| New Hexa Gate (`HW+FW+SW`) | Active Tracks | New Hexa `Gate Exit Deliverable` Scope | Linked Auto-Draft Deliverable / Workflow |
| :--- | :--- | :--- | :--- |
| **Gate 0: Kickoff, Technical Feasibility & System Sizing** | `PM`, `EHW`, `MMF`, `FW`, `SW`, `SCM`, `QA`, `OPS` | Project Charter, Feasibility & Prelim Costing (`G0_01`–`G0_05+`), PRS, Quote/Contract Review | `DEL-10` (PRS; legacy CRS alias), `DEL-13` (`Fin Budget`), `DEL-15` (`Sales Quote`), `SAL-01..06`, [Sales Workflow](./Department_Graphical_Automation_Workflows.md) |
| **Gate 1: Concept, Architecture & Interface Freeze** | `EHW`, `FW`, `SW`, `MMF`, `QA` | `PRS`, `SAR`, `HSI`, `PRD`/`SRS`, `02_ESW_SDP`, `03_ESW_SADD`, Enclosure Spec | `DEL-01` (`PRS`), `DEL-02` (`HSI`), `SW-01..03`, `FW-01..02`, `MECH-01` |
| **Gate 2: Proof of Concept & Subsystem Bring-Up** | `EHW`, `FW`, `SW`, `MMF` | PoC Bring-Up Report, Tentative HW Test Checklist (`T-01..T-11`), Basic Test Code | [Hardware Bring-Up & Tentative HSI Checklist](./Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md), `DEL-03` (`Test Workbook`), `DEL-04` (`FW Pkg`) |
| **Gate 3: Detailed Engineering & Prototype Tooling** | `EHW`, `MMF`, `FW`, `SW`, `SCM` | `KPA`, `DFMEA`, Schematic/Layout, Final `BOM`, `SW FMEA`, `PR`/`PO` for proto | `DEL-09` (`BOM`), `DEL-11` (`Key Part`), `SW-04`, `FW-03`, `PUR-01..03`, [Purchase Workflow](./Department_Graphical_Automation_Workflows.md) |
| **Gate 4: Prototype Integration & Alpha Validation** | `EHW`, `FW`, `SW`, `QA` | Alpha Integration, `HW-FW` Functionality Test, `SW` Testing & Verification | `DEL-03`, `DEL-04`, `SW-05`, [Final Validation Plan Part 4](./Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md) |
| **Gate 5: Design Verification (DV) & Environmental Stress** | `EHW`, `MMF`, `QA`, `FW` | `DVP&R`, EMC/ESD/Thermal/IP67 Lab Reports, `MECH` Leak/Tolerance | `DEL-06` (`DVP&R`), `MECH-02`, [Final Validation Plan Part 4](./Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md) |
| **Gate 6: Field Validation, Homologation & Pilot Sign-Off** | `QA`, `EHW`, `FW`, `PM` | Field Trials, Applicable Certification / Homologation Dossier, Pilot Sign-Off | `DEL-06`, `ADM-02` (`Audit Dossier`) |
| **Gate 7: Pre-Production Pilot & Controlled Launch** | `EMF`, `QA`, `MMF`, `SCM` | `Control Plan`, `PFMEA`, `EOL` Test Jig Specs, Startup Checklist, `FAI` | `DEL-05` (`Jig Pkg`), `QA-02..03`, `MECH-03`, [EOL Jig Specs Part 3](./Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md) |
| **Gate 8: Industrialization, Part Approval (PPAP) & Ramp-Up** | `QA`, `EMF`, `SCM`, `OPS` | `PPAP`/`PSW`, `MSA`/`SPC`/Calibration, `EOL` Unit Records, `FQC`, `NCR`/`SCAR` | `DEL-07` (`EOL Unit`), `DEL-08` (`NCR/8D`), `QA-04..05`, `PUR-04`, [QA/Mfg Workflow](./Department_Graphical_Automation_Workflows.md) |
| **Gate 9: Handover, Audit Compliance & Project Closure** | `PM`, `QA`, `OPS`, `SAL`, `FIN` | `PDI`, Install & User Guide, Project P&L Closure, `3-Way Match`, `RMA` Handoff, `LLR` | `DEL-12` (`User Guide`), `DEL-13` (`P&L`), `DEL-14` (`3-Way Match`), `SIT-01`, `ADM-02` |


## Optional example — not a default project requirement

For an automotive tracking project, AIS-140 may be an applicable certification reference when the approved project scope, market and controlled standard edition require it. Another project uses its own applicable standards or an authorized not-applicable decision. This example does not fix the project name, impose certification on every project, supply test limits, or establish compliance.