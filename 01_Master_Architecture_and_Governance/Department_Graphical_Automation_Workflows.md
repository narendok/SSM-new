# Department-Wise Graphical Automation Workflows & Audit Compliance Map

> **Location:** `SSM-Planning/01_Master_Architecture_and_Governance/Department_Automation_Workflows/`
> **Purpose:** Separates **graphical, step-by-step operational automation workflows** (department by department) from the 17-tab deliverable content matrix ([HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx](../02_Backend_and_API_Contracts/HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx)).
> **Audit Baseline:** Cross-checked against all **13 folders + 8 root files (214 files total)** in `H:\My Drive\Workspace_SSM\SSM Audit Docs new`.

---

## 1. Enterprise End-to-End Automation Architecture

```mermaid
flowchart LR
    SAL["1. Sales (SAL)<br/>Enquiry -> CRS -> Quote -> Order"] --> PM["TG-0 Kickoff<br/>(PM / ADMIN)"]
    PM --> ENG["2-5. Engineering (EHW / FW / SW / MECH)<br/>HW_01..HW_37 & TG-0..TG-9"]
    ENG -->|"HW_07 PR / BOM"| PUR["9. Purchase & Stores (PUR)<br/>PR -> RFQ -> PO -> GRN -> IQC"]
    PUR -->|"GRN + PO"| FIN["10. Finance (FIN)<br/>3-Way Match AP -> P&L -> Burn Alerts"]
    PUR -->|"Kitted Material"| MFG["6-8. EMF / EOL / QA<br/>PFD -> IPQC -> EOL -> FQC -> PDI"]
    MFG -->|"Shipped Unit + As-Built"| SIT["12. Service & IT (SIT)<br/>Warranty -> RMA -> Escalation"]
    HR["11. HR / Ops / EHS (HR)<br/>MRF -> Hiring -> Asset -> Legal/EMS"] -.->|"Trained & Equipped Staff"| ENG
    HR -.-> MFG
    ADMIN["0. Senior Mgmt (ADMIN)<br/>4M Change, Risk RPN, KPIs, Audit"] -.->|"Governance & Gates"| PM
```

---

## 2. Dedicated Department Workflow Documents

| Dept Track | Workflow Document | Core Automated Flow | Existing Companion Spec |
| :--- | :--- | :--- | :--- |
| **9. Purchase (`PUR`)** | [01_Purchase_and_Supplier_Automation_Workflow.md](#top) | `PR -> Supplier Selection -> RFQ -> PO -> GRN -> IQC -> SCAR -> Scorecard` | `Product Delivery/` (11 audit files) |
| **1. Sales (`SAL`)** | [02_Sales_to_Project_Kickoff_Automation_Workflow.md](#top) | `Enquiry -> CRS -> Contract Review -> Feasibility -> Quote -> Order Monitor -> TG-0` | `Sales/` (8 audit files) |
| **10. Finance (`FIN`)** | [03_Finance_Budget_and_3Way_Match_Workflow.md](#top) | `Dept Budget -> Burn Alerts -> Advance Pay Aging -> 3-Way Match AP -> Project P&L` | `Finance/` (2 audit files) |
| **6-8. QA & Mfg (`QA`/`EMF`/`EOL`)** | [04_QA_Manufacturing_and_Audit_Compliance_Workflow.md](#top) | `IQC/IPQC/EOL/FQC/PDI -> Calibration/MSA/SPC -> PM/MTBF -> NCR/8D -> 4M Change` | `Quality/` (16) + `Mfg/` (8) |
| **12. Service & IT (`SIT`)** | [05_Service_RMA_and_IT_Operations_Workflow.md](#top) | `Ticket -> Warranty -> RMA -> Escalation -> Lessons Learned + IT/Cyber` | `Service/` (4) + `IT/` (3) |
| **11. HR & Ops (`HR`)** | [HR_Automation_Flow_and_Job_Profiles.md](.#top) | `MRF -> Hiring Tracker -> Onboarding -> Asset/ESD Matrix -> EHS/Legal Trackers` | `HR/` (32) + `Ops/` (30) |
| **2-5. Engineering (`EHW`/`FW`/`SW`/`MECH`)** | [Electronics Multi-Track Lifecycle and APQP Roadmap.md](./Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) | `TG-0..TG-9` & `HW_01..HW_37` multi-track gates + Auto-Draft Matrix `DEL-01..12` | `EHW/` (9) + `FW/` (20) + `SW/` (25) |

---

## 3. Audit Folder Compliance & Gap Verification (`214` Files Checked)

Cross-checking `H:\My Drive\Workspace_SSM\SSM Audit Docs new` against the **17-tab Deliverables Matrix** and these **Department Workflows**:

| Audit Folder | File Count | Coverage Status | What Was Verified / Closed |
| :--- | :---: | :--- | :--- |
| `0.Senior Management` | 38 | **Covered** | `Quality Policy`, `4M-01..03` Change Management, `Risk_Register_Rated.xlsx`, `Risk Mitigation_Action Plan.xlsx`, `Management SOPs/`, `E-waste` mapped to `ADMIN` Governance & `04_QA_Manufacturing`. |
| `Sales` | 8 | **Covered** | `Contract Review Record`, `Order Monitoring Tracker`, `Sales Risk Register`, `Sales SOP` mapped to `DEL-10`, `DEL-15`, and `02_Sales_to_Project_Kickoff`. |
| `Embedded Hardware` | 9 | **Covered** | `SOP_HLPL_QMSP_HW_001` (`HW_01..HW_37`), `APQP Checklist`, `Hardware Checklist`, `HW-RIS-001 (5W)`, `HW_Project_Tracker` mapped to `DEL-01..12` and `Roadmap`. |
| `Embedded Software` | 20 | **Covered** | `01_ESW_SOP` through `09_ESW_LL` mapped to `DEL-04`, `DEL-05`, `DEL-08`, and FW track. |
| `Software` | 25 | **Covered** | `PRD`, `SRS`, `Testing & Verification`, `Software FMEA`, `Incident Mgmt`, `Infra Change Control` mapped to `SW` track & `05_Service_RMA_and_IT_Operations`. |
| `Electronics & Mechanical Common (Quality)` | 16 | **Covered (Workflow)** | `Control Plan`, `FMEA`, `MSA`, `SPC`, `CALIBRATION LIST`, `FIFO`, `FQC`, `PDI`, `Process Rej PPM` mapped to `DEL-06..08` + `04_QA_Manufacturing` recurring workflow. |
| `Electronics Manufacturing` | 8 | **Covered (Workflow)** | `5S`, `Assembly_Line_Capacity`, `Non-conforming`, `Preventive Maintenance`, `Pre_Production_StartUp`, `MTBF`, `MTTR`, `ManPower Skill Matrix` mapped to `04_QA_Manufacturing`. |
| `Product Delivery` | 11 | **Covered (Workflow)** | `Supplier Selection`, `Evaluation`, `Audit`, `Capacity`, `PPAP`, `Scorecard`, `SCAR`, `purchaseformats.zip` (`PR`) mapped to `01_Purchase_and_Supplier_Automation_Workflow`. |
| `Finance` | 2 | **Covered** | `Finance SOP`, `Expenses Claim & Advance Pay` mapped to `DEL-13`, `DEL-14`, `DEL-15`, and `03_Finance_Budget_and_3Way_Match`. |
| `Human Resource` + `Operations, facility e-waste` | 62 | **Covered** | `Employee_MRF`, `Master Hiring Tracker`, `HR Skill Matrix`, `Legal Record Tracker`, `Licence Tracker`, `Aspect Impact Analysis 2026` mapped to `HR_Automation_Flow` + `Ops/EHS`. |
| `IT` + `Service` | 7 | **Covered (Workflow)** | `Cyber Security Policy`, `Zero Trust`, `Service Warranty Policy`, `Escalation Matrix`, `Service KPI` mapped to `05_Service_RMA_and_IT_Operations`. |
| **Root Files** | 8 | **Covered** | `HLPL_Company_KPIs` / `Process KPIs - HLPL`, `Risk Register`, `Smart Company DMS Audit Checklist`, `Floor Plans`, `Employee_MRF`, `BCU Lesson Learn`, `FarmSmart Checklist`. |

> **Audit Rule:** Every recurring/operational record (Calibration, MSA, SPC, PM, 5S, Scar, GRN, 3-Way Match, RMA) lives in its **department operational workflow** rather than cluttering the project-deliverable matrix, and **never** auto-fabricates test readings, supplier prices, or sign-off timestamps.


---

# 01 â€” Purchase, Stores & Supplier Automation Workflow (`PUR`)

> **Department:** `9 PUR` (Product Delivery / Purchase / Stores / Dispatch)
> **Audit Baseline:** `H:\My Drive\Workspace_SSM\SSM Audit Docs new\Product Delivery\` (`Supplier Selection.docx`, `Supplier Evaluation Electronics Semiconductors.xlsx`, `Supplier Audit Plan Checklist.xlsx`, `Supplier Audit Procedure.docx`, `Supplier Capacity Assessment Procedure.docx`, `Supplier PPAP Procedure.docx`, `Supplier Performance & Rating Scorecard.xlsx`, `Supplier Claim Corrective Action SCAR.docx`, `purchaseformats.zip` / `Purchase-Requisition-Form.docx.pdf`).

---

## 1. Graphical End-to-End Automation Flowchart

```mermaid
flowchart TD
    A["Trigger: EHW/MECH/EMF raises PR<br/>(HW_07 / BOM / Min-Stock Alert)"] --> B["Portal Auto-Drafts PR Form<br/>(Part #, Qty, Target Cost, Need-By Date)"]
    B --> C{"Budget & Spec Check<br/>(FIN Cap + Approved BOM)"}
    C -->|"Over Budget / Unapproved Part"| C1["Auto-Route to PM + FIN Lead<br/>for Deviation Approval"]
    C1 -->|"Rejected"| X1["PR Closed / Returned to Requester"]
    C1 -->|"Approved"| D
    C -->|"Within Budget & Approved"| D{"Vendor in Approved<br/>Supplier List (ASL)?"}
    D -->|"No (New Vendor)"| D1["Trigger Supplier Onboarding:<br/>Evaluation + Capacity + Audit Checklist"]
    D1 -->|"Score >= Threshold & QA Pass"| D2["Add to ASL + Trigger Supplier PPAP<br/>(if production part)"]
    D1 -->|"Fail"| X2["Vendor Rejected (Blocked in Portal)"]
    D2 --> E
    D -->|"Yes (Approved Vendor)"| E["Auto-Generate RFQ Packet<br/>(to >= 2-3 ASL Vendors)"]
    E --> F["Vendors / PUR upload Quotes<br/>(Native PDF/XLSX - Never Fabricated)"]
    F --> G["Portal Auto-Builds Quote Comparison Matrix<br/>(Unit Price, MOQ, Lead Time, Payment Terms)"]
    G --> H{"Approval Gate:<br/>PUR Lead + FIN Lead"}
    H -->|"Approved"| I["Auto-Issue Controlled PO<br/>(HLPL-PO-YYYY-XXXX) + Email/Track"]
    I --> J["Goods Arrive at Stores:<br/>Create GRN + FIFO Bin Tag"]
    J --> K["Auto-Trigger IQC Inspection Task<br/>(QA Queue)"]
    K -->|"IQC PASS"| L["Stock Posted to Approved Inventory<br/>+ Notify Requester / Kitting"]
    K -->|"IQC FAIL"| M["Auto-Create NCR + Auto-Draft SCAR<br/>(Supplier Claim Corrective Action)"]
    M --> N["Vendor 8D / Root Cause + Re-Inspection"]
    L --> O["Auto-Send PO + GRN to FIN<br/>for 3-Way Match AP (DEL-14)"]
    N --> P["Auto-Update Supplier Performance Scorecard<br/>(Quality PPM, On-Time Delivery %, SCAR Count)"]
    L --> P
```

---

## 2. Detailed Step-by-Step Automation Specification

| Step | Stage | Trigger | Automated Portal Action | Human Gate / Role | Record & Content Rule | Audit Doc Reference |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Purchase Requisition (PR)** | `HW_07` BOM release, Tooling request, or Min-Stock alert | Auto-fills Part No., MPN, Qty, Target Cost (`DEL-09`), and Project Code into PR | Requester (`EHW`/`MECH`/`EMF`) submits; `PUR` validates | **Auto-Draft** (`PR-YYYY-XXXX`); no spend committed yet | `Purchase-Requisition-Form.docx.pdf` |
| **2** | **Budget & Deviation Gate** | PR submitted | Checks PR total against `DEL-13` project budget & BOM target cost | `FIN Lead` + `PM` (only if overrun > tolerance) | **System Gate**; logs deviation if >10% | `Standard Operating Procedure - Fianance.docx` |
| **3** | **Supplier Qualification (ASL)** | Vendor not in ASL | Opens qualification checklist; blocks PO creation until ASL status = `ACTIVE` | `PUR` + `QA` review Audit & Capacity scores | **Human Entry + Native Upload** (Audit report, ISO cert) | `Supplier Selection.docx`, `Supplier Evaluation Electronics Semiconductors.xlsx`, `Supplier Audit Plan Checklist.xlsx`, `Supplier Capacity Assessment Procedure.docx` |
| **4** | **Supplier PPAP (Production)** | New production/custom part | Creates PPAP submission checklist linked to part revision | `QA` approves Supplier PSW | **Native Upload** (Supplier lab reports, certs) | `Supplier PPAP Procedure.docx` |
| **5** | **RFQ & Quote Comparison** | ASL vendor(s) selected | Generates RFQ packet from PR specs; builds side-by-side price/lead-time table once quotes uploaded | `PUR` selects recommended vendor; `PUR Lead` + `FIN Lead` approve | **Native Upload** for vendor quotes (**never fabricated**); **Auto-Draft** comparison | `Supplier Management.docx` |
| **6** | **PO Issuance** | Quote Comparison approved | Allocates controlled `HLPL-PO-YYYY-XXXX`, locks line items/prices, sets delivery SLA reminder | `PUR Lead` releases PO | **Auto-Draft PDF** with locked revision & approval metadata | `purchaseformats.zip` |
| **7** | **GRN & FIFO Stores** | Physical shipment received | Scans PO/packing list, generates GRN, assigns FIFO batch/bin ID (`FIFO Matrix`) | `PUR` (Stores) enters received Qty & uploads delivery challan | **Human Entry + Native Upload** (Challan/Packing List) | `FIFO Matrix_.xlsx`, `FIFO Work Instruction.xlsx` |
| **8** | **IQC & SCAR Loop** | GRN saved | Auto-routes lot to `QA` IQC queue; if `FAIL`, auto-creates `NCR` + pre-fills `SCAR` with PO, Part, Defect & Supplier | `QA` enters measured values & disposition (`PASS`/`HOLD`/`REJECT`) | **Station/Human Entry** for measurements; **Auto-Draft** `SCAR` cover | `Supplier Claim Corrective Action SCAR.docx` |
| **9** | **3-Way Match Handoff** | `IQC = PASS` | Pushes `PO + GRN` payload to `FIN` (`DEL-14`) to match against Vendor Invoice | `FIN` executes 3-Way Match & payment | Linked immutable `PO` + `GRN` IDs | `DEL-14` (`14_Fin_3Way_Match_AP`) |
| **10** | **Supplier Scorecard** | Monthly / On GRN & SCAR close | Auto-calculates On-Time Delivery %, Lot Acceptance Rate (PPM), SCAR response SLA | `PUR Lead` + `QA Lead` review quarterly | **Auto-Calculated** from real GRN/IQC/SCAR events | `Supplier Performance & Rating Scorecard.xlsx`, `Supplier Performance Monitoring Rating.docx` |

---

## 3. Automated Escalation & Alert Rules
- **PO Delivery Overdue:** Auto-alert to `PUR` owner at `T-2 days` before promised date; escalate to `PUR Lead` + `PM` at `T+1 day`.
- **IQC Quarantine (> 48 hrs):** Auto-alert to `QA Lead` if received lot sits in IQC queue > 48 hours.
- **SCAR Overdue (> 7 days):** Escalate to `PUR Lead` + `QA Lead` if vendor 8D/containment is missing after 7 days; auto-flag vendor in ASL if repeated.


---

# 02 â€” Sales to Project Kickoff Automation Workflow (`SAL`)

> **Department:** `1 SAL` (Sales & Business Development)
> **Audit Baseline:** `H:\My Drive\Workspace_SSM\SSM Audit Docs new\Sales\` (`Standard Operating Procedure - Sales.docx`, `HLPL Contract Review Record_Sales.xlsx`, `HLPL Order Monitoring Tracker.xlsx`, `HLPL Sales_Risk Register & Review Evidence.xlsx`, `HLPL Role Responsibilities Template_Sales.docx`, `HLPL- Process KPIs.xlsx`).
> **Matrix Deliverables:** `DEL-10` (`10_CRS_Customer_Req`), `DEL-15` (`15_Sales_Quote_Costing`).

---

## 1. Graphical End-to-End Automation Flowchart

```mermaid
flowchart TD
    A["Trigger: New Client Enquiry / RFQ<br/>(Portal Intake or Uploaded SOR/Email)"] --> B["Portal Auto-Drafts Intake Summary<br/>& Opportunity ID (OPP-YYYY-XXXX)"]
    B --> C["Customer Completes / SAL Imports<br/>Configurable Graphical Wizard<br/>Selected Applicable Parameters"]
    C --> D["Selected Scope + PRS/DVP Review Drafts<br/>Canonical Spec Sheet; Flag Gaps"]
    D -->|"Gaps Found"| D1["Auto-Draft Clarification List<br/>-> Route to CLIENT / SAL"]
    D1 --> C
    D -->|"Selected Rows Ready"| CR["Row-by-Row Client Review and Sign-Off<br/>Exact Specification Sheet Revision"]
    CR --> E["Required Department Feasibility Reviews<br/>(Applicable EHW, FW, SW, MECH, QA, PUR, FIN)"]
    E --> BL["Authorized Baseline Lock<br/>Refresh PRS/DVP if Selected Values Changed"]
    L --> EN["SAR Architecture + Key-Part Selection<br/>Linked Tentative BOM; Existing Engineering Gates"]
    BL --> F["Auto-Draft Contract Review Record<br/>(Technical + Delivery + Regulatory Check)"]
    F --> G{"Feasibility & Risk Gate<br/>(SAL Lead + Tech Leads)"}
    G -->|"No-Go"| X1["Opportunity Archived with Rationale"]
    G -->|"Go"| H["Auto-Draft Commercial Costing (DEL-15)<br/>(BOM + NRE + Lab + Margin - Hidden from CLIENT)"]
    H --> I["FIN Lead + SAL Lead Approve Quote"]
    I --> J["Auto-Draft Commercial Offer / NDA<br/>(Client-Safe View Only)"]
    J --> K["Client Uploads Signed PO / Acceptance<br/>(Native Upload - Never Fabricated)"]
    K --> L["Authorized Explicit Project Start<br/>Then Eligible Kickoff Tasks + Order Monitoring"]
```

---

## 2. Customer-Baseline Auto-Drafting Scope (`SAL`)

Intake/clarification records and review-only PRS/DVP drafts can precede sign-off. Baseline-controlled outputs use the client-signed, reviewed and locked revision; a draft never locks a baseline. Departmental candidates below use their applicable controlled sources:

| Doc ID | Document Name | Content Source from Baseline | Strictly Human / Native Upload |
| :--- | :--- | :--- | :--- |
| `SAL-01` | **Enquiry Summary** (`INTAKE_SUMMARY`) | Customer profile, product family, target volume, timeline | â€” |
| `SAL-02` | **Normalized CRS (`DEL-10`)** | Selected applicable parameters, values, units, comparators and source clauses | Customer baseline sign-off |
| `SAL-03` | **Clarification List** (`CLARIFICATIONS`) | Auto-flagged `Unknown` / conflicting intake answers | Customer responses |
| `SAL-04` | **Contract Review Record** | Scope, standards (`AIS-140`, `IP67`, `IATF`), delivery & warranty terms | Dept feasibility sign-offs |
| `SAL-05` | **Commercial Quote & Costing (`DEL-15`)** | Volume tiers, NRE, BOM estimate, lab/cert fees | Margin %, final selling price (`FIN + SAL`) |
| `SAL-06` | **Order Monitoring Tracker** | PO #, scheduled dispatch dates, milestone billing triggers | Client PO PDF (`Native Upload`) |

---

## 3. Automated Escalation & Alert Rules
- **Clarification Pending (> 3 days):** Auto-reminder to `SAL` owner to follow up with `CLIENT`.
- **Feasibility SLA (> 5 days):** Escalate to `PM` / `ADMIN` if any engineering department hasn't submitted its feasibility packet.
- **Order Delivery Risk (`T-7 days`):** Alert `SAL` + `PM` + `PUR` if scheduled order dispatch date is at risk due to `TG` gate slippage.


---

# 03 â€” Finance, Budget Burn-Down & 3-Way Match AP Workflow (`FIN`)

> **Department:** `10 FIN` (Finance & Accounts)
> **Audit Baseline:** `H:\My Drive\Workspace_SSM\SSM Audit Docs new\Finance\` (`Standard Operating Procedure - Fianance.docx`, `Expenses Claim and advance pay request format template.xlsx`) + `HLPL_Company_KPIs_2026.xlsx`.
> **Matrix Deliverables:** `DEL-13` (`13_Fin_Budget_PnL`), `DEL-14` (`14_Fin_3Way_Match_AP`), `DEL-15` (`15_Sales_Quote_Costing`).

---

## 1. Graphical End-to-End Automation Flowchart

```mermaid
flowchart TD
    subgraph BUDGET ["A. Project & Department Budget Control (DEL-13)"]
        B1["TG-0 Kickoff / FY Start:<br/>Lock Approved Budget & Feasibility Cost"] --> B2["Live Spend Aggregation:<br/>POs + Approved Expenses + Lab/Tooling"]
        B2 --> B3{"Burn Rate Check"}
        B3 -->|"< 80%"| B4["Status: GREEN (Normal Tracking)"]
        B3 -->|"80% - 99%"| B5["Auto-Alert: PM + Dept Lead + FIN<br/>(80% Budget Threshold Warning)"]
        B3 -->|">= 100% or BOM > +10%"| B6["HARD GATE: Block New Spend<br/>until FIN Lead + ADMIN Approve Revision"]
    end

    subgraph ADVANCE ["B. Advance Pay & Expense Settlement"]
        A1["Employee Submits Advance Pay Request"] --> A2{"Unadjusted Advance<br/>Aging Check"}
        A2 -->|"Open Advance > 15 Days"| A3["Block Duplicate Advance +<br/>Auto-Reminder to Employee & HR"]
        A2 -->|"Clear"| A4["Manager + FIN Approve -> Disbursed"]
        A4 --> A5["Employee Uploads Receipts<br/>(Native Upload) -> Settlement Voucher"]
        A5 -->|"Open > 30 Days"| A6["Escalate to FIN Lead + HR Payroll"]
    end

    subgraph AP ["C. 3-Way Match AP & Payment (DEL-14)"]
        P1["PUR Sends Locked PO + GRN<br/>(with IQC = PASS)"] --> P2["FIN / Vendor Uploads Tax Invoice<br/>(Native PDF + GST/Tax Fields)"]
        P2 --> P3["Portal Auto-Compares:<br/>PO Qty/Price == GRN Qty == Invoice"]
        P3 -->|"Mismatch > Tolerance"| P4["Auto-Status: HOLD (Variance Flag)<br/>-> Route to PUR + FIN Lead"]
        P3 -->|"Exact Match"| P5["Auto-Draft Payment Voucher<br/>-> FIN Lead Releases Payment"]
        P5 --> P6["Auto-Update Project P&L & Gross Margin %<br/>(DEL-13)"]
    end
```

---

## 2. Detailed Automation & Audit Rules (`FIN`)

| Workflow | Trigger | Automated Calculation / Draft | Strictly Human / Native Upload | Audit Control |
| :--- | :--- | :--- | :--- | :--- |
| **Project P&L (`DEL-13`)** | `TG-0` / `PO` / `Invoice` | Quoted Revenue (`DEL-15`) minus Actual Spend (`PO` + `Expense` + `Tooling`) = Live Gross Margin % | Budget revision approval (`ADMIN` + `FIN Lead`) | Never exposes cost/margin to `CLIENT` |
| **Advance Aging** | Daily cron / New request | Computes `Today - Disbursed Date`; flags `15d` warning & `30d` escalation | Original bills/receipts (`Native Upload`) | Blocks duplicate advances |
| **3-Way Match (`DEL-14`)** | `IQC PASS` + Invoice upload | Line-by-line Qty, Unit Price, GST/Tax tolerance comparison (`PO â†” GRN â†” Invoice`) | Vendor Tax Invoice PDF, UTR/Payment Ref | Prevents paying for short/rejected lots |


---

# 04 â€” QA, Manufacturing & Audit Compliance Automation Workflow (`QA` / `EMF` / `EOL` / `ADMIN`)

> **Departments:** `6 EMF`, `7 EOL`, `8 QA`, `0 ADMIN` (4M Change & Risk)
> **Audit Baseline:** `Electronics & Mechanical Common (Quality)/` (16 files), `Electronics Manufacturing/` (8 files), `0.Senior Management/Business record/Change Management/` (`4M-01..03`).
> **Matrix Deliverables:** `DEL-06` (`06_DVPR_HW28_32`), `DEL-07` (`07_EOL_Unit_Record`), `DEL-08` (`08_NCR_8D_CAPA`).

---

## 1. Graphical End-to-End Automation Flowchart

```mermaid
flowchart TD
    subgraph LINE ["A. Pre-Production & Line Readiness (EMF / QA)"]
        L1["TG-7 Pilot / Batch Start"] --> L2["Auto-Draft Control Plan & PFMEA Skeleton<br/>(from CRS + BOM + Process Flow)"]
        L2 --> L3["Pre-Production Startup Checklist +<br/>5S + ManPower Skill Matrix Check"]
        L3 -->|"Calibration Expired or<br/>Operator Uncertified"| L4["BLOCK Line Release -> Alert QA + HR"]
        L3 -->|"All Checks Green"| L5["Release Build Traveler + FIFO Kitting"]
    end

    subgraph TEST ["B. Station Telemetry, SPC & Quality Gates (EOL / QA)"]
        L5 --> T1["IPQC / EOL Station Runs Test<br/>(Telemetry: IMEI, FW Hash, Voltage, Pass/Fail)"]
        T1 -->|"PASS"| T2["Auto-Update FPY %, Process Rej PPM,<br/>SPC Charts -> FQC & PDI Release"]
        T1 -->|"FAIL"| T3["Auto-Create NCR (DEL-08) +<br/>Quarantine Serialized Unit"]
        T3 --> T4["Auto-Draft 8D / CAPA +<br/>Link 5W Root Cause & Risk RPN"]
    end

    subgraph MAINT ["C. Calibration, MSA & Preventive Maintenance"]
        M1["Scheduled Cron:<br/>CALIBRATION LIST / PM Plan / MSA Plan"] -->|"30 Days Before Expiry"| M2["Auto-Reminder to QA / EMF Owner"]
        M2 -->|"Expired"| M3["Mark Instrument/Machine LOCKED<br/>-> Upload NABL Cert / PM Log to Unlock"]
        M3 --> M4["Auto-Compute Machine MTBF & MTTR"]
    end

    subgraph CHANGE ["D. 4M Change Management (ADMIN / EHW / EMF)"]
        C1["Trigger: Man / Machine / Material / Method Change"] --> C2["Auto-Draft 4M Change Request (4M-01/02)<br/>+ Impacted Projects & BOMs"]
        C2 --> C3["CFT + QA + Customer Approval (if PPAP)"]
        C3 --> C4["Auto-Log in 4M Tracker (4M-03) +<br/>Mark Affected Drafts Stale"]
    end
```

---

## 2. Customer-Baseline Auto-Drafting & Operational Rules (`QA` / `EMF`)

| Record / Template | Auto-Drafted from Customer Baseline & BOM | Strictly Human / Station / Native Upload |
| :--- | :--- | :--- |
| **Control Plan (`Control Plan_.xlsx`)** | Characteristic list, tolerances, and sample-size placeholders from `CRS` (`DEL-10`) & `PRS` (`DEL-01`) | Actual inspection readings, reaction log sign-offs |
| **PFMEA / DFMEA (`FMEA.xlsx`)** | Component/process step rows from `BOM` (`DEL-09`) & `PFD` | `Severity Ã— Occurrence Ã— Detection` (`RPN`) scores & actions |
| **Pre-Dispatch Inspection (`PDI` / `FQC`)** | Customer part #, PO #, serial range, required packing/label checklist from `CRS` | Actual measured dimensions, visual pass/fail, inspector sign-off |
| **Calibration / MSA / SPC** | Instrument ID, due date schedule, control limit formulas | **Native Upload** NABL calibration certificates, raw `MSA`/`SPC` readings |
| **4M Change (`4M-01..03`)** | Affected assemblies, open builds, and linked `ECO`/`ECN` IDs | CFT impact evaluation & customer approval letter |


---

# 05 â€” Service/RMA, IT Cybersecurity & EHS Operations Workflow (`SIT` / `OPS`)

> **Departments:** `12 SIT` (IT & Service/RMA) + `11 HR/OPS` (Facility, Legal & EHS)
> **Audit Baseline:** `Service/` (4 files), `IT/` (3 files), `Operations, facility e-waste/` (30 files).

---

## 1. Graphical End-to-End Automation Flowchart

```mermaid
flowchart TD
    subgraph RMA ["A. Field Service, Warranty & RMA Loop (Service)"]
        S1["Trigger: Client / Field Ticket<br/>(Device Serial / IMEI Scanned)"] --> S2["Portal Auto-Lookup:<br/>EOL As-Built Record + Ship Date + Warranty Policy"]
        S2 --> S3{"Under Warranty?"}
        S3 -->|"Yes"| S4["Auto-Draft RMA Authorization<br/>(Zero-Cost Warranty Track)"]
        S3 -->|"No / Physical Damage"| S5["Auto-Draft Paid Repair Quote -> FIN/SAL"]
        S4 --> S6["Tech Logs Diagnosis & Replaced Parts"]
        S5 --> S6
        S6 -->|"Unresolved > SLA"| S7["Auto-Trigger Escalation Matrix<br/>(L1 -> L2 -> L3 Engineering)"]
        S6 -->|"Resolved"| S8["Auto-Update Service Annual KPI +<br/>Feed Lessons Learned (BCU / ESW / Sales)"]
    end

    subgraph IT ["B. IT, Cybersecurity & Infra Change (IT)"]
        I1["New Hire / Role Change (HR)"] --> I2["Auto-Provision Zero-Trust RBAC +<br/>Security Awareness Ack"]
        I3["Infra Change / Security Incident"] --> I4["Incident / Change Log -> Backup & DR Drill Evidence"]
    end

    subgraph EHS ["C. Legal, Licenses & EHS Compliance (OPS / HR)"]
        E1["Scheduled Cron:<br/>Licence & Legal Record Tracker"] -->|"30 Days Before Expiry"| E2["Auto-Alert OPS + ADMIN"]
        E3["E-Waste / Aspect Impact 2026"] --> E4["Monthly Disposal & Cleaning Checklist<br/>(Native Upload Manifests)"]
    end
```

---

## 2. Key Audit & Auto-Drafting Rules (`SIT` / `OPS`)
- **Service & Warranty:** Serial/IMEI lookup pulls **exact as-built FW/HW revision** from `DEL-07` (`07_EOL_Unit_Record`); warranty expiry is computed deterministically from dispatch date + `Service Warranty Policy.docx`.
- **IT & Cybersecurity:** Incident/DR drill reports never include plaintext credentials, tokens, or personal data.
- **Legal & EHS:** `Legal Record Tracker.xlsx`, `Licence _ certification tracker.xlsx`, and `Aspect Impact Analysis 2026.xlsx` require **Native Upload** of genuine statutory/e-waste manifests â€” never auto-generated.


---


## Shared requirement-to-engineering flow

Use the [customer-baseline drafting flow](Customer_Baseline_Auto_Drafting_All_Departments.md#1-requirement-capture-client-sign-off-and-engineering-drafting) for this sequence: configurable graphical wizard -> selected working requirements -> PRS and DVP planning drafts -> row-by-row client discussion/sign-off in the canonical specification sheet -> required department reviews and authorized baseline lock -> recorded SAR architecture/reuse decision and key-part selection/KPA -> linked tentative BOM -> schematic/PCB and downstream engineering under existing prerequisites. A changed selected value updates the affected draft and requires revision-aligned review. Drafts are not client acceptance, test results or release. Purchasing costing, sourcing and part checks retain their existing authority; tentative BOM does not authorize buying, stock movement or production release. Tracks without new hardware skip inapplicable hardware work only through the configured applicability decision. Wizard steps are configurable; TG-0–TG-9 company phases and explicit project-start/approval gates are unchanged.
