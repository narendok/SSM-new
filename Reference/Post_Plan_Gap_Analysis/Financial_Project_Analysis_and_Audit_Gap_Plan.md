# Post-Plan Gap Analysis — Financial, Budget, Project Analysis & Auto-Drafting

> **Location:** `SSM-Planning/08_Post_Plan_and_Gap_Analysis/`  
> **Scope:** Compares existing `SSM-Planning` specs and `ssm-new-web` modules against official HLPL Audit records (`H:\My Drive\Workspace_SSM\SSM Audit Docs new`) to close remaining gaps in **Financial Analysis**, **Budget Planning**, **Project Analysis**, and **Auto-Drafting**.

---

## 1. Financial Analysis & Budget Planning Gaps

| Area | Current State (`ssm-new-web` & Plans) | Audit Folder Reference | Remaining Gap & Solution Plan |
| :--- | :--- | :--- | :--- |
| **Department Budgets & Travel Caps** | `DepartmentBudgetsWorkspace.tsx` tracks allocations, expense requests, travel caps & settlements. | `Standard Operating Procedure - Fianance.docx` | Add **budget burn-rate alerts** with approved configurable thresholds and **FY/Quarterly rollover** rules. |
| **Advance Pay & Expense Claims** | Direct expense reimbursement & settlement flow exists. | `Expenses Claim and advance pay request format template.xlsx` | Add **Advance Pay Request → Settlement Reconciliation** (track unadjusted advance aging by approved configurable bands and block duplicate advances). |
| **Project Financial Roll-Up (P&L)** | `DepartmentFeasibilityEstimate` captures preliminary BOM, tooling CapEx, consumables, and lab fees; `DualLifecycleSmartBOMWorkspace` tracks BOM cost. | `HLPL_Company_KPIs_2026.xlsx`, `Process KPIs - HLPL.xlsx` | Build a **Project Financial Analysis** panel: **Quoted Value (`SAL`) vs. Estimated Cost (Feasibility) vs. Actual Cost (`PO`s + Approved Expenses + Lab/Tooling)** → Gross Margin % & Cost Variance alerts. |
| **3-Way Match AP (`PO ↔ GRN ↔ Invoice`)** | Specified in Master Role Architecture, partial procurement flows exist. | `Purchase-Requisition-Form.docx.pdf`, `Supplier Performance & Rating Scorecard.xlsx` | Enforce **3-Way Match Variance Gate** (`FIN` cannot settle invoice if Qty/Price deviates from `PO` + `GRN` beyond the approved configurable invoice-match tolerance). |

---

## 2. Project Analysis Gaps (`ProjectAnalysisOverview.tsx`)

| Analysis Dimension | Current State | Audit Folder Reference | Remaining Gap & Solution Plan |
| :--- | :--- | :--- | :--- |
| **Schedule & Slippage Analysis** | `ProjectPhaseTimeline` & `stageDurationDays` show planned phases (`TG-0`–`TG-9`). | `HW_Project_Tracker.xlsx`, `Assembly_Line_Capacity.xlsx` | Compute **Planned vs. Actual Stage Duration** from `canonical_stage_reviews` timestamps; highlight critical-path delays and bottleneck departments. |
| **Risk & FMEA Integration** | `DecisionDeviationLog` & `SharedDecisionLog` exist, but not linked to rated risk matrices. | `Risk_Register_Rated.xlsx`, `Risk Mitigation_Action Plan.xlsx`, `HW-RIS-001 (5W)`, `FMEA.xlsx`, `Software FMEA` | Add a **Project Risk & FMEA Tab** inside Project Analysis: `Severity × Occurrence × Detection (RPN)` scoring, 5W root-cause fields, and overdue mitigation alerts. |
| **Quality & Yield Scorecard** | QA gates (`IQC`, `IPQC`, `FQC`, `PDI`) exist as records. | `Process Rej PPM.xlsx`, `MSA.xlsx`, `SPC.xlsx`, `CALIBRATION LIST.xlsx` | Aggregate **First-Pass Yield (FPY%)**, **Rejection PPM**, and **NABL Calibration Expiry** into a live Project Health Scorecard. |

---

## 3. Auto-Drafting vs. Human-Entered Matrix (Audit Formats)

Per `../01_Master_Architecture_and_Governance/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md`, **generated drafts must never fabricate test results, measurements, commercial prices, or approvals**:

### A. Auto-Draftable (Pre-filled from Project Inputs, BOM, Stage & RACI)
- **Engineering & Software (`EHW` / `FW` / `SW`):** `PRD`, `SRS`, `02_ESW_SDP`, `03_ESW_SADD`, `05_ESW_SWRS`, `APQP Checklist.xlsx`, `Hardware Checklist.xlsx` (metadata + requirement parameters + RACI owners).
- **Quality & Manufacturing (`QA` / `EMF` / `EOL`):** `Control Plan_.xlsx` (skeleton rows from `PROJECT_INPUT_PARAMETERS`), `FMEA.xlsx` (initial component/function rows from BOM, leaving RPN/results blank for review), `Supplier Claim SCAR.docx` (auto-populated from `NCR` + `PO` + `Supplier`).
- **HR & Operations (`HR`):** `Employee_MRF.xlsx` (from `/admin/jobs` vacancy), `HLPL-HR-AST-XXXX` (from `HR_HIRE_08` Asset/ESD Matrix), `Offer Letter` & `Internship Certificate` PDFs.

### B. Strictly Human-Entered / Native Upload Only
- Actual `DSO`/`RF`/`PPK2` lab measurements, `SPC`/`MSA` readings, `CALIBRATION LIST.xlsx` NABL certificates, `IQC`/`FQC`/`PDI` inspection results, signed Vendor Invoices, `Legal Record Tracker`, and `Aspect Impact Analysis 2026.xlsx`.

---

## 4. Phased Execution Plan (Post-Plan)
1. **Phase 1 — Financial & Budget Analysis:** Add Advance Pay aging, 3-Way Match AP check, and Project P&L (Quote vs. Feasibility Estimate vs. Actual Spend) to `DepartmentBudgetsWorkspace` & `ProjectAnalysisOverview`.
2. **Phase 2 — Project Schedule, Risk & KPI Analysis:** Add Planned-vs-Actual stage slippage, `Risk_Register_Rated` (RPN + 5W), and Quality FPY/PPM summary to `ProjectAnalysisOverview`.
3. **Phase 3 — Auto-Drafting Expansion:** Wire `Control Plan`, `FMEA`, `APQP`, `ESW SDP/SADD/SWRS`, and `SCAR` templates into the controlled auto-drafting pipeline with strict `Draft / Unissued` markers.

---

## 5. `SOP_HLPL_QMSP_HW_001.docx` (`HW_01`–`HW_37`) Alignment

`H:\My Drive\Workspace_SSM\SSM Audit Docs new\Embedded Hardware\SOP_HLPL_QMSP_HW_001.docx` defines the authoritative **10-phase, 37-stage (`HW_01`–`HW_37`)** Hardware QMS Procedure (IATF 16949 / ISO 9001 / AIS-004 / AIS-140 / ISO 7637-2 / CISPR 25 / IPC-2221 / IPC-A-610 / PPAP):
- **Phase 1 (`HW_01`–`HW_04`):** Requirement Analysis → PRS (`HLPL/QMSP/HW/001/F01`) → Sales Validation → Design Architecture & Preliminary Cost Estimate.
- **Phase 2 (`HW_05`–`HW_12`):** Key Part Selection → Tentative BOM & Cost-Target Gap Check → Procurement Request → Final Samples → Arrangement → Assembly → Basic Testing (power budget verification) → Firmware Approval.
- **Phase 3 (`HW_13`–`HW_14`):** DFMEA Drafting → Baselined DVP.
- **Phase 4 (`HW_15`–`HW_16`):** Schematic → Validation.
- **Phase 5 (`HW_17`–`HW_18`):** Casing & STEP Validation → Placement & 3D Assembly.
- **Phase 6 (`HW_19`–`HW_23`):** Final BOM → Placement/BOM Validation → Layout → Worst-Case/Tolerance Analysis → Layout Validation.
- **Phase 7 (`HW_24`–`HW_27`):** Gerber/Deliverables → Fab & Test Report → Stencil/Panel Gerber → EMC/EMI & ESD Pre-compliance.
- **Phase 8 (`HW_28`–`HW_29`):** HSI Document (ADC scaling/tolerance) → Basic Testing Code to Firmware.
- **Phase 9 (`HW_30`–`HW_35`):** Received & SMT Mounting → HW Basic Test → DVR (against `HW_14` DVP) → HW Functionality Test → Pilot-Run Validation → Hardware Delivery.
- **Phase 10 (`HW_36`–`HW_37`):** Ongoing ECO (`HW_36`) → Compliance (`HW_37`).

**Key Integration:** `HW_04` (Architecture Cost Estimate) and `HW_06` (Tentative BOM vs. Target Cost) directly feed the **Project Financial Analysis** & **BOM Cost Variance** panel in Section 1.
