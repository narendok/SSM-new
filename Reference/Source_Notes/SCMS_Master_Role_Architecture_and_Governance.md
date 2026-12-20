# SCMS Master Role Architecture & Operational Governance Specification

## Current authority and unresolved source mappings

This reference does not override SSM_ONE_MASTER_PLAN.md or the live canonical department IDs and L1-L4 permissions. L0-L3, separate EOL, merged MECH/MMF, in-house SMT and historical department groupings below are source proposals/aliases, not approved migrations. Do not seed, rename, merge or split departments or grant gate overrides from this reference. Follow the master plan pending explicit mapping and approval. Gate changes retain independent authorization and history.

> **Scope:** Enterprise-wide RBAC role taxonomy, organizational hierarchy (`L0`–`L3`), and granular shop-floor & facility role definitions (`FAC`, `EMF`, `MMF`, `EOL`).
> **Companion HR Document:** For the **Role-Wise Asset & ESD/PPE Matrix (`HLPL-AST-REG-01`)**, **Standardized JDs/KPIs**, **Question Bank**, and **1-Click Onboarding (`HR_HIRE_08`)**, see [`HR_Automation_Flow_and_Job_Profiles.md`](../../03_HR_and_People_Operations/HR_Automation_Flow_and_Job_Profiles.md).
> **Sample / Test Data Policy:** No demo or sample records are stored in this specification. All test/sample data is maintained separately in [`Sample Data and Test Plan.md`](../../05_Testing_and_Sample_Data/Sample%20Data%20and%20Test%20Plan.md).

## Historical source department structure — requires canonical mapping

- **0:** `ADMIN` — Senior / Admin Management (Executive governance, gate overrides, CapEx)
- **1:** `SAL` — Sales & Business Development
- **2:** `EHW` — Embedded Hardware
- **3:** `FW` — Embedded Software (Firmware)
- **4:** `SW` — Software (Backend, Frontend, Mobile, Data)
- **5:** `MECH` — Mechanical (**Design + `MMF` Manufacturing combined**)
- **6:** `EMF` — Electronics Manufacturing (**Separate**: In-House SMT + Outsourced PCBA; bypassable via `PUR`)
- **7:** `EOL` — End-of-Line Assembly (**Separate**: Line Assembly, Flashing, Laser QR, Packaging)
- **8:** `QA` — Quality Assurance & Testing (**Merged `QA + TST`**)
- **9:** `PUR` — Product Delivery / Supply Chain (Purchase, Stores `STR`, Dispatch `DSP`)
- **10:** `FIN` — Finance
- **11:** `HR` — HR & Operations / Facility (**Combined `HR + OPS/FAC/E-Waste`**)
- **12:** `SIT` — IT & Service (**Combined `IT + Service/RMA`**)
- **Ext:** `CLIENT` — External Client / OEM Portal

---

## 1. Executive Summary & Architectural Governance

This specification expands the baseline 25 Standardized Portal Roles across the 11 Fixed Standard Operating Procedure (SOP) Departments within the Smart Company Management System (SCMS) to incorporate granular operational roles across Facility Management (`FAC`), Electronics Manufacturing (`EMF`), Mechanical Manufacturing (`MMF` / `MECH_MFG`), and **End-of-Line Assembly (`EOL`)**.

### Core Governance Rules

1. **11 Fixed SOP Departments + Expanded Granular Role Tracks:** Preserves the 11-department QMS/IATF SOP backbone while splitting shop-floor and facility execution into 34+ granular RBAC role codes for unambiguous separation of duties, asset custody (`HLPL-AST-REG-01`), and workstation locks.
2. **4-Level Organizational Chart Hierarchy (`L0` to `L3`):**
   - `L0_CHIEF_ADMIN`: Executive Management / Chief Product & Operations Officer (Unrestricted cross-department override & CapEx sanction).
   - `L1_LEAD`: Department / Functional Track Lead (Review/Approve authority, Question Bank owner, SLA/tolerance configuration).
   - `L2_MAIN_SENIOR`: Senior Engineer / Specialist (Core execution, technical design, line setup, jig programming, audits).
   - `L3_ASSOC_TECH`: Associate Engineer / Technician / Operator (Bench assembly, line operation, incoming scans, test execution, logs).
3. **Mandatory vs. Role-Scoped PPE & ESD Attire Rule:** Electrostatic Discharge (ESD) attire (ESD lab coats, wrist straps, heel grounders/ESD footwear) is **strictly mandatory only** for personnel working directly with exposed electronic assemblies (`EHW`, `RND`, `EMF`, `EOL`, `QA`/`TST` electronics lab, and `STR` electronics bins)—and **not mandatory** for software, commercial, finance, HR, or pure mechanical fabrication roles, which receive role-calibrated PPE/safety gear instead.
4. **Workstation & Jig Login Interlock (`ALERT_HR_01`):** Shop-floor terminals (`EMF` SMT/AOI stations, `MMF` crimp presses, `EOL` flashing/jig/laser stations, and `FAC` HT/LT permit logs) enforce RBAC + Skill Matrix (`HLPL/F/HR/03`) verification. Uncertified operators or personnel without active shift ESD turnstile check-in (`HLPL/ME/00018`) are automatically blocked from logging production batches.

---

## 2. Master Expanded Role Taxonomy Across All 11 SOP Departments

| Dept Code | SOP Department Name | Expanded Portal Role Codes | Seniority Tiers | Primary Functional Domain |
| :--- | :--- | :--- | :--- | :--- |
| **EXEC / GOV** | Executive Management & Document Control | `L0_CHIEF_ADMIN`, `PM`, `DOC_CTRL` | L0, L1–L2 | Enterprise governance, gate approvals, PMSS tracking, controlled numbering (`DDMMYY-HSL-ID`), QMS vault |
| **SAL** | Sales & Business Development | `SAL_LEAD`, `SAL_EXEC_SR`, `SAL_COORD` (`SAL`), `CLIENT` | L1, L2, L3, Ext | Lead/RFQ intake (`INT-0001`–`0426`), mNDA, commercial quotes, repeat orders, customer portal |
| **EHW / RND** | Embedded Hardware & Applied Research | `EHW_LEAD`, `EHW_ENG_SR`, `EHW_TECH_ASSOC`, `RND` | L1, L2, L3 | Schematic, PCB layout, SI/thermal simulation, BOM-00/01, HSI pin maps, TRL 1–4 spikes |
| **FW** | Embedded Firmware Engineering | `FW_LEAD`, `FW_ENG_SR`, `FW_ENG_ASSOC` (`FW`) | L1, L2, L3 | RTOS drivers, CAN/J1939, cellular/GNSS stacks, MISRA-C, bootloader, HSM-signed `.hex/.bin` |
| **SW** | Cloud, Web, Mobile & AI Software | `SW_LEAD`, `SW_BE`, `SW_FE`, `SW_APP`, `AI_DATA` | L1, L2, L3 | Microservices, MQTT/APIs, React Web portal, Android APK, ML/Smart Upload models |
| **MECH** | Mechanical Design & Mechanical Mfg (`MMF`) | `MECH_LEAD`, `MECH_DES`, `MMF_LEAD` (`MECH_MFG`), `MMF_ENG_SR`, `MMF_TECH_ASSOC` | L1, L2, L3 | 3D CAD/FEA, injection mold trials (`T0`–`T2`), CNC/die-casting, wire harness crimping & continuity |
| **EMF** | Electronics Manufacturing (SMT & THT PCBA) | `EMF_LEAD`, `EMF_SMT_ENG`, `EMF_THT_ENG`, `EMF_AOI_TECH`, `EMF_LINE_OP` | L1, L2, L3 | Stencil/solder paste, 3D SPI, SMT Pick-and-Place, reflow oven, THT wave/manual, 3D AOI/X-Ray, coating |
| **EOL** | End-of-Line Assembly, Serialization & Packaging | `EOL_LEAD`, `EOL_ENG_SR`, `EOL_JIG_TECH`, `EOL_LASER_OP`, `EOL_PKG_OP` | L1, L2, L3 | 8-stage EOL (`EOL-01`–`08`): visual, rail power-up, test/prod FW, SIM/IMEI binding, jig test, IP67, laser QR, box-build |
| **QA / TST** | Quality Assurance, Metrology & Validation | `QA_LEAD`, `TST_LEAD`, `QA_IQC_INSP`, `QA_IPQC_INSP`, `TST_VAL_ENG` | L1, L2, L3 | APQP/PPAP, IQC (`AQL=0`), IPQC 2-hr patrol, Golden Sample, NABL calibration (`HLPL-QA-CAL-01`), AIS-140/BIS |
| **PUR / STR / DSP** | Supply Chain, Stores & Dispatch Logistics | `PUR_LEAD`, `PUR_BUYER`, `STR_LEAD`, `STR_KITTING_OP`, `DSP_LEAD`, `DSP_LOG_OP` | L1, L2, L3 | ASL/ACML sourcing, 3-quote POs, GRN inwarding, 15-day buffer, barcode FIFO kitting, e-Way bill & dispatch |
| **FAC / OPS** | Facility Management, Utilities & EHS | `FAC_LEAD`, `FAC_ELEC_ENG`, `FAC_HVAC_ESD_TECH`, `FAC_EHS_EWM_OFF`, `FAC_UTIL_TECH`, `OPS` | L1, L2, L3 | 125 kVA DG/HT-LT electrical, cleanroom HVAC/AHU, ESD grounding audits, E-Waste Room 9, statutory NOCs, OEE |
| **FIN / HR / LEG / SIT** | Corporate Support, Service RMA & SRE | `FIN_LEAD`, `FIN_EXEC`, `HR_LEAD`, `HR_EXEC`, `LEG`, `SIT_LEAD`, `SIT_RMA_ENG`, `SIT_IT_SRE` | L1, L2, L3 | 3-way match AP, budgets, GST/MIS, automated hiring & 1-click onboarding, contracts, 7-step RMA, IT/SRE |

---

## 3. Granular Role Definitions: `FAC`, `EMF`, `MMF` & `EOL`

### 3.1 Facility Management & EHS Granular Roles (`FAC`)

1. **`FAC_LEAD` — Facility & EHS Manager (`L1`):** Owns 5-floor plant infrastructure (Basement to Terrace), Preventive Maintenance (`WF-FAC-02`), 90-day statutory license watchdogs (Factory License, Fire NOC, UPPCB CTO, CPCB E-Waste Authorization), annual contingency drills (`HLPL/MR/0005`), and departmental CapEx/OpEx budgets.
2. **`FAC_ELEC_ENG` — Electrical & Power Systems Engineer (`L2`):** Manages 125 kVA CPCB4+ Diesel Generator, VCB, HT/LT distribution panels, online industrial UPS banks, power factor correction, earth-pit resistance testing, and emergency power cutover drills.
3. **`FAC_HVAC_ESD_TECH` — Cleanroom HVAC & ESD Infrastructure Technician (`L2/L3`):** Maintains cleanroom AHU/HVAC units, differential pressure gauges, Air Showers, and executes daily/weekly ESD grounding & surface resistance checks (`HLPL/ME/00018`, `10^4–10^10 Ω`, wrist-strap `< 5 Ω`) feeding `ALERT_MFG_01`.
4. **`FAC_EHS_EWM_OFF` — EHS & E-Waste Compliance Officer (`L2`):** Manages E-Waste Room 9 segregation, CPCB Form-3 logbooks, Form-4 annual returns (`HLPL-SOP-EWMP-01`), hazardous chemical/IPA/solder dross manifests, fire suppression readiness, and ISO 14001 / ISO 45001 compliance.
5. **`FAC_UTIL_TECH` — General Utilities, Compressed Air & Building Maintenance Technician (`L3`):** Operates central air compressors, nitrogen generators for reflow ovens, RO/DI water systems, access control turnstiles, and daily facility hygiene/visitor logs.

### 3.2 Electronics Manufacturing Granular Roles (`EMF` — Bare PCB to Assembled PCBA)

1. **`EMF_LEAD` — Electronics Manufacturing Lead (`L1`):** Owns in-house SMT + THT production lines (or EMS vendor technical oversight), line OEE (`≥ 85%`), First-Pass Yield (`≥ 98%`), DFM sign-offs (`TG-5`/`TG-6`), 4M change requests (`HLPL-QA-4M-01`), and `PCBA_READY_FOR_EOL` batch release.
2. **`EMF_SMT_ENG` — SMT Process & Programming Engineer (`L2`):** Creates Pick-and-Place XY centroid programs, configures stencil printer parameters, tunes 10-zone reflow oven thermal profiles, enforces solder paste thaw/exposure timers (`ALERT_MFG_02`), and resolves tombstoning/bridging defects.
3. **`EMF_THT_ENG` — Through-Hole (THT), Wave Soldering & Conformal Coating Engineer (`L2`):** Manages selective/wave soldering fixtures, power connector/relay THT assembly, automated conformal coating masking/spraying, and UV curing thickness verification.
4. **`EMF_AOI_TECH` — 3D SPI, 3D AOI & X-Ray Inspection Technician (`L2/L3`):** Operates 3D Solder Paste Inspection (SPI), post-reflow Automated Optical Inspection (AOI), and X-Ray BGA voiding inspection (`≤ 15%` void threshold), logging defect Pareto charts.
5. **`EMF_LINE_OP` — SMT Feeder & THT Assembly Line Operator (`L3`):** Executes barcode-verified reel splicing (`ALERT_STR_02` FIFO enforcement), feeder loading, manual THT component insertion, and pre-startup line clearance checks (`HLPL-EMF-CHK-START`).

### 3.3 Mechanical Manufacturing & Harness Granular Roles (`MMF` / `MECH_MFG`)

1. **`MMF_LEAD` — Mechanical Manufacturing & Tooling Lead (`L1`):** Owns injection mold trials (`T0`/`T1`/`T2`), CNC/die-casting vendor execution, wire harness production quality, bi-annual die shot-count audits (`HLPL-MECH-AUD-01`), and `MMF_KIT_READY_FOR_EOL` release.
2. **`MMF_ENG_SR` — Tooling, Molding & Wire Harness Process Engineer (`L2`):** Establishes injection molding parameters, ultrasonic welding/heat-stake brass insert fixtures, automated wire stripping/crimping press tooling, and CMM First Article Inspection (`HLPL-[PROJ]-MMFG-FAI-01`).
3. **`MMF_TECH_ASSOC` — Enclosure Prep & Wire Harness Crimping/Continuity Technician (`L3`):** Performs terminal crimping, crimp height/pull-force verification, 100% pin-to-pin automated harness continuity/hipot testing, silicone gasket placement, and enclosure sub-assembly kitting.

### 3.4 End-of-Line Assembly, Serialization & Packaging Granular Roles (`EOL`)

1. **`EOL_LEAD` — End-of-Line Production & Serialization Lead (`L1`):** Owns the 8-stage EOL assembly line (`EOL-01` to `EOL-08`), shift Golden Sample clearance (`HLPL/ME/00017` / `ALERT_TST_02`), canonical serialization integrity (`HLPL-[PROJ]-EOL-SER-01`), and dispatch handover clearance (`ALERT_DSP_01`).
2. **`EOL_ENG_SR` — EOL Test Jig, Flashing & Laser Automation Engineer (`L2`):** Develops Bed-of-Nails functional test sequences, maintains SWD/JTAG/UART gang programmers, configures LAN/API integration with the shop-floor Laser Marking Machine, and calibrates IP67 differential pressure-decay leak testers.
3. **`EOL_JIG_TECH` — PCBA Bring-Up, Firmware Flashing & Functional Jig Technician (`L2/L3`):** Executes `EOL-01` to `EOL-05` (incoming PCBA/harness visual scan, rail voltage/quiescent current verification, diagnostic test code flashing, HSM-signed production binary flashing, AT-command SIM ICCID + Modem IMEI ledger binding, and Bed-of-Nails full-load testing).
4. **`EOL_LASER_OP` — Mechanical Box-Build, IP67 Leak Test & Laser QR Etching Operator (`L3`):** Executes `EOL-06` and `EOL-07` (calibrated electric torque screwdriving `PRD-ESD-001`, IP67 leak test cycle, triggering Laser QR/compliance etching, and verifying ISO/IEC 15415 optical scanner read-back under `ALERT_EOL_LASER_VERIFY`).
5. **`EOL_PKG_OP` — Final Packaging, Scale Weight Verification & Carton Aggregation Operator (`L3`):** Executes `EOL-08` (scanning Device Serial/IMEI → Mono Carton → Master Outer Carton hierarchy, verifying precision scale weight within `± 1.5g` tolerance, applying tamper-evident seals, and handing over to `DSP`).