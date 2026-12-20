# SSM Unified Engineering Deliverables Blueprint — ENGG (HW, FW, SW)

**Document ID:** `SSM_DLV_PLAN_R1_20261211` | **Revision:** 1.1 (Consolidation draft; pending authorized review)
**Scope:** BCU, TCU-03, TCU-04, and all future Automotive / Embedded Hardware & Telematics Projects
**Sources Merged:**
1. SSM Auto-Drafting Deliverables Guide (Google Drive) — Full-lifecycle deliverable catalogue, shared fields, and TCU-04 add-ons
2. TCU-03 Deliverables Handoff (`TCU03_HND_RA_20261123`) — Deep hardware/test engineering specs, 5-tab workbook, safety/retest rules
3. Hardware Department SOP (`HW/SOP/001/17.08.2026/REV(A)`) — DFMEA fail-safes, mode current budgets, non-destructive retesting

---

## Authority and consolidation boundary

This is the active universal engineering-deliverables entry point, including hardware, firmware/software, verification, production and service handoff. The former TCU-03 handoff is consolidated here; both separate local copies were removed as requested. Consolidation does not constitute release approval or verification of source approvals.

The company master plan governs departments, permissions and approval authority. The retained JSON family registry preserves D01–D38 IDs; A1–F4 here are blueprint profile identifiers, not replacement families. Map them explicitly. Source-derived numeric limits and standards require the applicable controlled edition, product scope and authorized owner review; they are not universal default pass criteria.

PRS review drafts may start from saved selected working requirements; the accepted PRS is aligned to the client-signed and authorized locked baseline. DVP planning links applicable requirements to sourced verification methods and acceptance criteria, separately from actual results. SAR/architecture, key-part selection and tentative BOM use recorded engineering decisions and controlled sources. Intake alone must not fabricate later-stage pinouts, design decisions, part selections, results or release evidence.

The [deliverable ID alignment](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) resolves workbook IDs to the outputs defined here. Source aliases and example technical limits, including qualification or margin examples, require the approved project requirement, method and revision before use.

See the [Hardware SOP reference rule](Lifecycle_Stage_Owner_and_Track_Mapping.md#hardware-sop-reference-rule) when SOP and portal stage numbers overlap. Read HW codes cited from the SOP in this blueprint as references to that controlled source.

## 1. How to Use This Unified Plan

1. **Identify Project & Scope:** Specify `Product`, `Customer`, `Variant`, `Hardware/PCB/FW Revision`, and `Target Deliverables` (full suite or selected subset).
2. **Build Source Map:** Link the Customer Master Data Table (~699 master parameters / 426-key profile bindings—reconcile IDs explicitly, never assume 1:1 mapping), schematics, BOM, and controlled records.
3. **Apply Shared Rules:** Every populated field traces to a source file/location. Missing tolerances or parameters are flagged `[CONFIRM BEFORE RELEASE - <Item>]` (or `"Reference Only"` for nominal values without tolerances). Never guess values or overwrite failed test history.
4. **Run the Master Generator Prompt (Section 4):** Generate all required deliverable templates at once with consistent cross-document IDs and traceability.

---

## 2. Shared Data Schema & Engineering Rules

### 2.1 Shared Metadata Fields (Common Across All Deliverables)
| Field Group | Required Fields |
| :--- | :--- |
| **Project** | Project ID/name, customer, product, product code, platform, market, stage, owner, milestone, source baseline & date |
| **Configuration** | Variant name/ID, hardware revision, PCB revision, firmware/software version, BOM revision, voltage/application, connector/harness, applicability |
| **Requirement** | Stable parameter/requirement ID, customer wording, normalized statement, value, unit, min/max/tolerance, operating condition, priority, answer state, source file/tab/cell/page, clarification & approval |
| **Evidence** | Test/analysis/inspection method, sample, equipment/fixture ID, calibration status, planned criteria, actual result, evidence link, disposition, reviewer & date |
| **Document Control** | Document ID (`<ProjectCode>_<DocType>_<Rev>_<YYYYMMDD>`), title, revision, status, owner, author, reviewer, approver, effective date, change history, classification |

### 2.2 Allowed Data & Result States
* **Requirement / Data States:** `Provided` | `Not provided` | `Under clarification` | `Conflicting` | `Not applicable (reason required)` | `Planned` | `Verified` | `Approved` | `Released`
* **Test Execution States:** `PASS` | `FAIL` | `BLOCKED` | `NT` (Not Tested, with reason) | `NA` (Authorized owner approval required)

### 2.3 Non-Negotiable Engineering & Safety Rules
1. **Power-Off Before Changes:** Power DUT OFF before mating harnesses, attaching probes, moving jumpers, or altering loads.
2. **Current-Limited Power-Up:** Set bench supply current limits strictly to approved values before energizing.
3. **Debug Jumper Control:** Record jumper designator, initial state, test state, and mandatory restoration to shipping state. Never ship a unit with a temporary debug jumper fitted.
4. **Non-Destructive Retesting:** Never overwrite or delete failed test runs. Link every retest to the original failure, Root Cause Analysis (RCA), and NCR reference.
5. **Tolerance Traceability:** Nominal values without approved tolerances are `"Reference Only - Not a Pass/Fail Limit"`.

---

## 3. Master Deliverable Templates Catalogue (All Domains)

### Domain A: One main PRS, with supporting portal records

**Output rule:** PRS is the single main requirements document in this flow. CRS / Customer Requirement Sheet are legacy labels or review views of the same canonical requirements record and revision, not a second mandatory document. The row-by-row specification sheet is its client discussion/sign-off view. Preserve original customer wording, normalized values, sources and history distinctly within that record. Sign-off applies to the exact reviewed revision; subsequent changes require review.

The table below inventories content and record types, not eight mandatory files or process steps:

| Existing ID | Output classification | Destination |
|---|---|---|
| A1 | Portal enquiry/intake summary | Enquiry record; PRS context where needed. No separate required document. |
| A2 | CRS alias of A5 | Same PRS requirements and revision; no duplicate CRS output. |
| A3 | Portal clarification/discussion/change log | Linked to specification-sheet rows, with relevant open items/history included in PRS. No separate required log document. |
| A4 | PRS scope/assumptions sections | Notes within PRS, not a separate default file. |
| A5 | Main signed requirements document: PRS | Includes selected requirements, scope, assumptions, clarifications, source traceability and revision-linked acceptance. |
| A6 | PRS functional/target sections | Functions, modes, timing and target rows inside PRS unless a separately adopted customer requirement needs another output. |
| A7 | Internal feasibility review record | Linked portal evidence and decisions; existing review gates remain, without an extra mandatory document. |
| A8 | Commercial inputs/review record | Existing authorized quotation/contract workflow remains separate; not another requirements document. |

DVP remains the separate linked verification-planning document in Domain D. Flow: graphical intake -> PRS and DVP review drafts -> selected PRS/specification rows discussed and signed off -> required reviews and baseline lock of PRS requirements and DVP planning revision -> SAR architecture and key-part selection -> tentative BOM -> schematic/PCB and later engineering under existing gates. Preserve old IDs as aliases and existing issued records; do not delete history or generate duplicate default files.

### Domain B: Hardware Engineering

**Engineering sequence:** Domain B starts after the selected PRS requirements and DVP planning revision have completed client sign-off, required reviews and authorized baseline lock, and the existing explicit project-start gate permits engineering. This locks the reviewed requirements and verification plan, not future test results or a production release.

1. Start **SAR / system architecture** with the recorded design or reuse decision.
2. Perform **key-part selection / KPA** and build the linked **tentative BOM** for that architecture; keep unconfirmed selections and sourcing/costing items visible.
3. Develop **DFMEA** alongside these design decisions, feeding identified risks and actions back into architecture, parts and verification planning.
4. Continue **schematic and PCB design**, then their checks and controlled release packages, using those reviewed inputs and existing stage prerequisites. HSI is refined with controlled interface/schematic evidence. Purchasing costing, sourcing and part approvals retain their existing gates; a tentative BOM is not released for purchasing or production.

The B identifiers below are stable profile references, not a mandatory execution order or one mandatory file per row. DFMEA is maintained as design matures; changes to the signed requirements or accepted DVP follow controlled revision/review rather than silently changing the baseline.
| ID | Deliverable | Purpose | Required TOC / Sections | Key Source Parameters |
| :--- | :--- | :--- | :--- | :--- |
| **B1** | **System Architecture / Block Diagram** | Show subsystems & boundaries | System context; blocks; power/data/control paths; interfaces; variant differences; assumptions & references | Functions, power rails, MCU/SoC, sensors/actuators, comm buses, connectors, variant, source revision |
| **B2** | **Hardware-Software Interface (HSI)** *(Upgraded)* | Contractual HW-FW interface | Scope/config; MCU pinout matrix; comm bus matrix; power sequencing & supervisory timing; **operating mode current budgets** (Active/Standby/Sleep/Deep-Sleep); **analog scaling equations & tolerance stack**; **DFMEA fail-safe defaults**; programming/debug headers & straps; variant deltas | Pin #, net name, direction, active state, pull-up/down, reset state, peripheral, bus speed/address/CS, T_pg/T_reset/WDG, Vref/divider/formula, safe state (High-Z/Low/Isolated) |

| **B4** | **Key Part Analysis (KPA)** | Justify critical parts & alternates | Selection criteria; key parts; electrical/thermal/env fit; lifecycle/sourcing; alternatives; risks; approval | Ref des, part #, rating, tolerance, temp, derating, lifecycle, supplier, alternate, evidence |
| **B5** | **Design FMEA (DFMEA)** | Identify design failure risks & mitigations | Scope/config; functions; failure modes/effects/causes; current controls; risk rating (S/O/D); actions; residual risk; approvals | Function, failure mode, effect, cause, S/O/D scores, action owner/date/status, evidence, variant |
| **B6** | **BOM & Variant Comparison** | Controlled materials & variant deltas | Config/revision; BOM table; approved alternates; variant delta; critical parts; source & change record | Item/part #, description, qty, manufacturer, supplier, revision, lifecycle, alternate, variant, effective date, approval |
| **B7** | **Schematic / PCB Release Package** | Identify design & fab files for build | Package index; schematic; PCB layout; Gerber/fab outputs + **stencil/panel Gerber (`HW_26`), IPC-D-356 netlist, Centroid `.CSV`**; stackup; drill; assembly files; zero-error ERC/DRC checks; revision; release approval | Board/revision, files/links, CAD version, stackup, material, finish, impedance, critical nets, fab notes, release status |
| **B8** | **HW Dev Checklist, Prototype Build & Release Note** | Record design readiness, proto results & formal release | Scope; configuration; checklist; build record; deviations; measurements; issues; disposition; **Hardware Release Note & `DRIVE` release tag (`HW_35`)** | Part/serial, board rev, BOM, FW, operator/date, fixture, check/result, evidence, open issue, release tag |
| **B9** | **Engineering Change Notice (ECN / 4M)** | Assess & authorize product/process change | Change reason; before/after; affected items/variants; risk/impact; verification (mandatory for RF/power/safety); customer/supplier impact; approvals; effective lot/date; closure | Change ID, item/rev, description, reason, affected req/BOM/process, risk, test evidence, approvals, implementation |
| **B10** | **Worst-Case Circuit & Tolerance Analysis (`WCCA` — `HW_22`)** *(Synced)* | Verify rail, ADC & thermal margins mathematically | Rail accuracy & ripple stack-up; ADC divider tolerance stack; thermal dissipation margin ($T_{j,max} \ge 15^\circ\text{C}$); component stress/derating calculations | Nominal/min/max component tolerances, temp drift, $V_{ref}$ error, $T_j$ margin, derating % |
| **B11** | **Mechanical 3D Enclosure, Harness & FAI/IP67 Pack** *(Synced)* | Verify 3D fitment, harness & sealing | Clash-free 3D `.STEP`/`.IGES`; 2D enclosure & wire harness `.DWG`/`.PDF`; mechanical DFMEA; CMM First Article Inspection (`FAI`); calibrated torque WI & IP67 pressure-decay leak limits | Clearance, gasket compression, connector/harness dims, torque spec, leak rate (Pa/s), CMM report |

### Domain C: Firmware & Software
| ID | Deliverable | Purpose | Required TOC / Sections | Key Source Parameters |
| :--- | :--- | :--- | :--- | :--- |
| **C1** | **SW/FW Requirements & Architecture** | Define FW/SW behavior & interfaces | Scope; functions; states; interfaces/protocols; boot/OTA update; diagnostics; security; performance; variant/config; verification | Req IDs, interface, messages, timing, memory/resource limits, security needs, version, HW compatibility, acceptance |
| **C2** | **SDK / Build, Programming & Release Record** | Reproduce, flash & verify binary/config | Supported HW/variant; SDK & toolchain versions; source/commit/tag; build steps; config; output binaries & **SHA-256 checksum**; flash/programming steps; smoke test; rollback; known limitations; approvals | Chipset/module, SDK release, FW version, build ID/hash, MCU/board rev, bootloader, calibration/config, programmer/fixture, OTA flow, test result, release status |
| **C3** | **Firmware Test Plan / Report** | Plan & record SW verification | Scope/version; environment; test cases; expected criteria; actual results; logs; defects; retest; summary & approval | Req/test ID, build, HW/variant, input, expected/actual, pass/fail, log link, tester/date, defect |
| **C4** | **API / Integration Collection & Security** | Define cloud/mobile/platform API & security | Architecture; environments; auth placeholder; endpoints/MQTT topics; request/response schema & units; error cases; versioning; privacy/security; test cases; deployment/rollback | API name/version, endpoint/topic, method, payload/schema, units, auth method (no secrets), error behavior, timeout, owner, evidence |
| **C5** | **Test-Mode Firmware & Jig Command Contract** *(Synced)* | Define bring-up/EOL test firmware & restore | Test-mode binary ID & SHA-256; supported PCB revisions; test-mode entry/exit triggers; UART/CAN command-response syntax; serial log schema; **mandatory restore-to-production-image verification** | Test FW version/hash, command list, expected response strings, log format, prod restore check |

### Domain D: Verification, Quality & Compliance
| ID | Deliverable | Purpose | Required TOC / Sections | Key Source Parameters |
| :--- | :--- | :--- | :--- | :--- |
| **D1** | **DVP&R / Verification Matrix** | Map every requirement to verification & outcome | Scope/config; req coverage; method; samples/conditions; criteria; equipment; results; deviations; status & approvals | Req/test ID, method, sample size, condition, limit/unit, fixture, calibration, owner, planned/actual status, evidence, disposition |
| **D2** | **Combined 5-Tab Bring-Up / Bench / EOL Test Workbook** *(Upgraded)* | Single operational test spec for bench & EOL | **Tab 1 (`Procedure`):** Ordered stages (Visual/ESD -> Unpowered continuity -> Current-limited power-up -> Rails -> Flash -> Logic/Comm -> Restore), power-off warnings, stop/troubleshooting.<br>**Tab 2 (`EOL Setup`):** Station/fixture, supply limits, DMM/scope/CAN/loads, calibration, ESD.<br>**Tab 3 (`Test Parameters`):** `Test ID \| Stage \| Net/TP \| Stimulus \| Nominal \| Min/Max Tol \| Source/Rev \| Actual \| Units \| Result \| Tech \| Timestamp` ("Reference Only" if no tolerance).<br>**Tab 4 (`Jig Connection Map`):** DUT pin-to-fixture channel, wire color/gauge, direction, NC/DNP flags.<br>**Tab 5 (`Firmware & Jig Handoff`):** Test binary ID, SHA-256, PCB rev, test-mode enter/exit commands, serial log format. | Board/FW rev, supply/current limits, pin/channel map, fixture capability, signal/load, freq/timing, tolerances, serial/IMEI/SIM, cycle time, verdict, evidence |
| **D3** | **Test Report, EMC Pre-Compliance & Homologation Matrix** *(Synced)* | Record evidence vs. standards & pre-compliance | Sample/config; **EMC/EMI & ESD pre-compliance plots (`HW_27`)**; homologation matrix (`AIS-140`, `ISO 7637-2`, `ISO 16750`, `CISPR 25`, `BIS`, `WPC`, `CE`, `IP67`, `RoHS/REACH/IMDS`); equipment/calibration; results; deviations; approvals | Req, standard clause, sample, condition, measured value/unit, limit, result, evidence, lab/date, sign-off |
| **D4** | **APQP / PPAP Package** | Product & process approval evidence | Submission level; design records; approved changes; customer approval; DFMEA/PFMEA; process flow; control plan; measurement results; material/perf evidence; PSW; submission index | Customer, part/rev, variant, submission level, process, drawing/BOM, measurement evidence, deviations, warrant, approvals, status |
| **D5** | **Certification / Customer Audit Pack** | Answer regulation or customer audit | Requirement checklist; applicability; requested evidence; owner; doc/rev; status; gap/action; submission record | Standard/clause, product/variant/market, cert/report #, issuer, validity, facility, evidence owner, status, link |
| **D6** | **Control Plan / PFMEA / Inspection Record** | Control manufacturing risks & prove inspection | Process step; characteristic (CTQ); specification; method/frequency/sample; reaction plan; record; approval | Process step, CTQ, limit/unit, gauge/fixture, frequency, sample, owner, reaction, calibration, result, lot/serial |
| **D7** | **ESD Workstation & NABL Calibration Prerequisites** *(Synced)* | Verify EPA & instrument readiness before test | Surface resistance ($10^4$–$10^{10}\ \Omega$), wrist-strap ($< 5\ \Omega$), EPA temp/RH ($20$–$30^\circ\text{C}$, $30$–$60\%$) (`sopesd.xlsx`); active NABL calibration due-date register | Meter reading, ground resistance, temp/RH, instrument ID, cal due date, status |

### Domain E: Production, Fixture & Service Handoff
| ID | Deliverable | Purpose | Required TOC / Sections | Key Source Parameters |
| :--- | :--- | :--- | :--- | :--- |
| **E1** | **Manufacturing Process Flow & Station Work Instruction (Internal SOP)** | Step-by-step factory station operation & defect detection | Scope/config; safety/ESD; tools/materials; step-by-step operation; critical points; accept/reject criteria; traceability; rework/escalation; training & rev | Station, operation, tool/fixture, material, torque/setting, recipe, visual criterion, test, serial/lot capture, reaction owner |
| **E2** | **Production Handoff Package** | Transfer released config & evidence to Production | Transmittal; configuration; package index; BOM/drawings; FW/programming; work instructions; fixtures; test/quality criteria; open deviations; training; approvals | Customer/project, product/variant, HW/BOM/FW revs, effective lot, receiving team, controlled links, status, deviations, sender/receiver, date |
| **E3** | **Production Station & Fixture Wiring Package** *(Upgraded)* | Define test station wiring, loads & safety | Station/fixture ID & rev; wiring interconnect & pogo-pin/harness map; relay matrix; simulated loads (motor/potentiometer/switches); capability limits; calibration; **E-stop, reverse-polarity & current-foldback safety**; daily checks | Line/station, fixture ID/rev, supported channels/V/I, wiring map, recipe/build, cal due date, ESD/network, capacity |
| **E4** | **Unit Test Evidence Bundle, NCR & Retest Tracker** *(Upgraded)* | Traceable unit record, non-destructive retest & dispatch | Unit/PCB serial, FW hash, fixture/cal ID, operator/timestamp; raw serial/terminal logs & waveforms; **Non-Destructive Retest Tracker** (preserve original fail, link RCA & NCR); **Dispatch Checklist** (debug jumpers removed, production FW restored) | Serial/IMEI, HW/FW rev, raw log links, NCR #, RCA, affected tests repeated, final disposition, approver sign-off |
| **E5** | **Quick-Start SOP & Basic Operation Guide** *(DocType: `QSOP`)* | Concise quick-start guide for normal users & plant operators (turn-on, basic wiring, LED check) | Product ID & safety warnings; what's in the box; **shared simplified block diagram & device photos**; power-on & basic connection steps; LED/indicator quick-reference; basic troubleshooting (3–5 common checks) | Product/variant, supply voltage, power-on sequence, basic connector callout, LED blink codes, basic safety limits |
| **E6** | **OEM & Industrial Installation and User Manual** *(DocType: `IUM`)* | Detailed combined installation & user manual for OEMs and industrial integrators | Product overview & architecture; **shared device photos & full system block diagram**; mechanical mounting & IP/env ratings; full connector/harness pinout & electrical limits; detailed installation & wiring; configuration, protocols & diagnostics; troubleshooting; maintenance/service intervals; compliance & support/rev | Product/variant, supply & surge limits, full pinout/harness, mounting/torque, env/IP limits, FW/protocol config, fault codes, diagnostics, service interval, compliance, contacts |
| **E7** | **Dispatch / Field Trial / RMA** | Deployment & field service traceability | Serial/IMEI/lot; config; packing/dispatch; acceptance; site install; issue/return; triage; repair/retest; closure | Customer/site, unit IDs, HW/FW/BOM, shipment/date, test status, issue code, evidence, disposition, replacement, approver |

#### E6 Installation Manual data bindings

Source deliverable `DEL-12` maps to E6 (`IUM`) for applicable projects. E5 remains the Quick-Start Guide. Use the released variant and applicable approved sources for wiring limits, torque, ingress rating, commissioning and service policy. Flag missing values for review.

| Section | Content | Source binding |
|---|---|---|
| 1. Document control and safety | Model, HW/FW revision, safe power-off, ESD, fuse and reverse-polarity limits, exclusions | Approved PRS; supply protection and gap list |
| 2. Package contents | Unit, harness, antennas, kit, SIM/eSIM and identifier checks | Packaging and EOL records; approved BOM and serialization |
| 3. Technical specifications | Supply ranges, sleep current, dimensions, mass, environment, ingress and backup battery | Approved baseline and verified variant specifications |
| 4. Wiring and pinout | Connector, wire colors, power, vehicle bus, serial interfaces, I/O and applicable termination/fuse limits | Released HSI and PRS interfaces |
| 5. Mounting and sealing | Surface, hardware, torque, seals and antenna clearance | Mechanical work instruction, dimensions and ingress evidence |
| 6. Field commissioning | Wiring and fuse checks, power-on, LEDs, unit/SIM identity, telemetry and applicable diagnostic checks | Approved firmware and service instructions; cellular and GNSS configuration |
| 7. Troubleshooting | Indicator meanings and first-level fault isolation | Released HSI and approved service instructions |
| 8. Maintenance and support | Inspection intervals, warranty, RMA and escalation | Approved service warranty and escalation policies |

Source references: hardware SOP entries HW_02, HW_28 and HW_35; Service & Support SOP and escalation matrix; [deliverables workbook](../Reference/Supporting_Files/02_Backend_and_API_Contracts/HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx) tab 12_Install_User_Guide.

### Domain F: Project Control & Learning
| ID | Deliverable | Purpose | Required TOC / Sections | Key Source Parameters |
| :--- | :--- | :--- | :--- | :--- |
| **F1** | **Project Charter / Gate Review / Risk Register** | Coordinate scope, milestones, owners & risks | Objective/scope; milestones; RACI; deliverables; risks/issues; decisions; gate evidence; actions & sign-off | Project/stage, owner, due date, risk/impact, mitigation, decision, status, evidence |
| **F2** | **Lessons Learned / Change History** | Capture events, root cause & preventive actions | Lesson summary; project/config; event/evidence; impact; confirmed vs. unconfirmed cause; recommendation/action; owner/due/status; effectiveness; approval | Issue/change ID, date, rev, variant, evidence, impact, cause confidence, action owner, due date, status, closure proof |
| **F3** | **Supplier / Procurement / Material Records** | Control external supply & material status | Supplier/item; technical reqs; evaluation; quote/PO; approved alternate; receipt/inspection; storage/traceability; supplier issue | Supplier, item/part, rev, qty, lead time, cost source, quality status, lot, inspection, MSL/FIFO, approval |
| **F4** | **HR / Finance / Legal Records** | Training, cost/accounting & contractual governance | HR competence/training/auth; finance cost/3-way match/tax/dispatch; legal NDA/contract/forms & rev | Role/skill/training date; cost center/invoice/PO/receipt; contract version/party/approval/status |

---

## 4. Universal "All-Deliverables-At-Once" Generator Prompt

Use this single prompt with any project source pack (Customer Master Data Table, schematics, BOM, pinouts, PRS) to generate either the complete deliverables plan/templates or a targeted subset in one pass:

```markdown
### MASTER PROMPT: Unified Hardware & Project Deliverables Generator

**Role:** Act as a Principal Automotive Electronics Systems, Validation, and Manufacturing Test Engineer.
**Task:** Using ONLY the supplied approved project inputs (Customer Master Data Table, schematics, BOM, pinouts, PRS, and controlled records), generate the requested deliverables plan and filled templates for `[PROJECT / PRODUCT / CUSTOMER / VARIANT / REVISION / STAGE]`.

**Target Scope:** `[APPLICABLE DOCUMENT OUTPUTS | OR LIST SPECIFIC IDs, e.g., A5, B2, C2, D1, D2, E3, E4]`. Domain A supporting records are inputs or PRS sections, not separate default outputs. A2 resolves to A5; selecting both produces one PRS, not duplicate files.

#### Mandatory Rules:
1. **Strict Source Traceability:** For every populated technical, electrical, or commercial value, preserve the parameter/requirement ID, original wording, normalized value and unit, operating condition, variant, and exact source file/tab/cell/page.
2. **Zero Guessing:** Do not invent limits, tolerances, pinouts, checksums, test results, approvals, prices, or compliance claims. Flag any missing, conflicting, or unapproved item visibly as:
   `[CONFIRM BEFORE RELEASE - <Specific Missing Parameter / Owner Needed>]`
3. **Nominal vs. Tolerance Rule:** Any nominal or observed reading without an approved engineering tolerance must be labeled `"Reference Only - Not a Pass/Fail Limit"`.
4. **Master Parameter Reconciliation:** If using a Customer Master Data Table (~699 parameters / 426-key bindings), map parameter IDs explicitly; never assume 1:1 field mapping. Keep common and variant-specific data separate.
5. **Engineering & Safety Standards (for B2, D2, E3, E4):**
   - **B2 (HSI):** Include full MCU pinout, comm matrix, power sequencing/watchdog timing, operating mode current budgets (Active/Standby/Sleep/Deep-Sleep), analog scaling equations with tolerance stacks, and DFMEA fail-safe default states.
   - **D2 (5-Tab Test Workbook):** Generate all 5 tabs (`Procedure`, `EOL Setup`, `Test Parameters`, `Jig Connection Map`, `Firmware & Jig Handoff`). Enforce DUT power-off before any harness/probe/jumper change, current-limited power-up, NC/DNP flagging, and SHA-256/command protocol fields.
   - **E3 (Station & Fixture):** Include wiring/harness/pogo map, simulated loads, calibration checks, and E-stop/reverse-polarity safety.
   - **E4 (Unit Test & Retest):** Use states `PASS`, `FAIL`, `BLOCKED`, `NT`, `NA`. Enforce non-destructive retesting (preserve original failure, link RCA & NCR) and shipping restoration checklist (debug jumpers removed, production FW flashed).
   - **E5 & E6 (Quick-Start SOP vs. OEM/Industrial Manual):** Keep `E5` (`Quick-Start SOP & Basic Operation Guide`, `<ProjectCode>_QSOP_<Rev>_<YYYYMMDD>`) and `E6` (`OEM & Industrial Installation and User Manual`, `<ProjectCode>_IUM_<Rev>_<YYYYMMDD>`) as two separate deliverables. Draft `E5` as a concise, user-friendly subset of `E6` focused on safe power-on, basic connection, and LED verification for normal users/plant operators; draft `E6` with full mechanical, electrical, pinout, protocol, diagnostic, and compliance detail for OEMs/industrial integrators. Reference the same shared device photos and simplified block diagram across both so visuals and labels stay 100% consistent.
6. **Traceability Matrix:** End the output with a master traceability table mapping each deliverable section/field back to its source parameter IDs and open `[CONFIRM BEFORE RELEASE]` items.

**Supplied Project Source Pack:**
[Attach/Paste Customer Master Data Table, Schematics, BOM, Pinouts, PRS, Firmware Release Notes]
```

## 5. Consolidated cross-team handoff and release checks

The following seven sections retain the detailed ownership, recipients, contents, gate exits, workbook tabs, per-step records, safety/failure handling and open release checks from the TCU-03 handoff. Apply them to the selected project scope. Legacy Gate 0–6, HW and EOL labels are source crosswalks, not automatically created portal stages. Resolve configured lifecycle/department IDs before activation; unresolved mappings stay visible. Current role membership and approved SOP revisions govern, not historical department counts or aliases. Qualification and unit EOL evidence remain distinct.
### 5.1. Scope and Working Decisions

- Use **one combined project Hardware Bring-Up and Test Specification workbook**. Keep procedure, station setup, test parameters, jig connection map, and firmware/jig handoff in distinct tabs; do not create parallel hardware test-spec sheets for the same scope.
- Use the **HSI** for the hardware-to-firmware interface contract. It defines signals and behaviors; it is not the detailed operator test sequence.
- **Firmware (`FW`)** owns the released production test-code package and its executable instructions. **Hardware (`EHW`)** supplies verified electrical/interface facts and test intent; it must not invent firmware command behavior.
- **Production (`EMF` / `EOL`)** executes the released test package using the approved station/fixture and records unit-level evidence.
- **DVP&R (`QA`)** remains the qualification plan and evidence record. Unit bring-up and routine EOL checks do not replace qualification testing.

---

### 5.2. Deliverable Ownership and Contents

| Deliverable | Owner | Recipients | Minimum Content | Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **Common Hardware Department SOP (`SOP_HLPL_QMSP_HW_001`)** | Hardware process owner / doc control | `EHW`, `FW`, `EMF`, `EOL`, `QA` | Department-wide workflow (`HW_01`–`HW_37`), approvals, safety, and record-control rules. | Do not duplicate or contradict department-wide controlled rules. |
| **Product Requirements / Approved Work Order (`PRS`, `HW_02`)** | Project owner / Systems | All teams | Product variant, configuration, intended use, release scope, and approved requirements (`HLPL/QMSP/HW/001/F01`). | No test limits or behaviors inferred from an outdated draft. |
| **Released Schematic, PCB/Assembly Rev, BOM, Connector Map** | `EHW` design owner | `FW`, `EOL`, `QA` | Applicable board revision, assembly identity, connector definitions, test points, and approved component/configuration facts. | No pinout, jumper location, or measurement point guessed from another revision. |
| **HSI — Hardware Software Interface (`HW_28`)** | `EHW` + `FW` owners | `FW`, `EOL`, `QA` | Pin & signal map; direction/type; polarity & active state; reset/default behavior; electrical limits/source; comm config; variant applicability; unresolved items. | No test script, production sequence, or unsupported limits. |
| **Combined Hardware Bring-Up & Test Spec Workbook** | `EHW` / `QA` validation | `EHW`, `FW`, `EMF`, `EOL`, `QA` | Procedure; EOL setup; test parameters; jig connection map; firmware & jig handoff. Each test needs ID, setup/stimulus, expected behavior, acceptance source, evidence, and stop condition. | No made-up tolerance, test point, fixture capability, or pass criterion. |
| **Firmware Test-Code Release Package (`HW_29` / `HW_33`)** | `FW` owner | `EOL`, `QA` | Test firmware/binary or approved loadable package; source/build identity; checksum; compatible HW rev; programming instructions; command/response contract; log format; release notes. | `FW` defines commands & behavior; hardware test intent is not a substitute for a released package. |
| **Production Station / Jig Package** | `EOL` / Production Test Engg | `EOL` technicians, `EHW`, `FW` | Fixture wiring & revision, station setup, supported measurements/stimuli, instrument IDs/calibration status, software/config version, safety conditions, maintenance/verification checks. | Station ratings do not automatically become DUT limits. |
| **DVP&R / Qualification Plan & Report (`HW_14` / `HW_32`)** | `QA` validation owner | Project, `QA`, Engineering approvers | Qualification tests, applicable standards/conditions, sample definition, acceptance criteria, results, deviations, and approval status. | Do not use unit EOL results as qualification evidence. |
| **Unit Test Record & Evidence Bundle** | `EOL` technician; reviewed by `EOL`/`QA` | `EOL`, `QA`, Project owner | Serial/ID, HW/assembly rev, FW release/checksum, fixture & instrument IDs, operator/time/environment, test values/units, logs/photos, disposition, NCR/retest links, sign-off. | Never overwrite a prior failed run; retain traceable retest history. |
| **NCR / Failure & Retest Record** | `QA` with responsible eng team | `EOL`, `QA`, `EHW`/`FW` | Failed test ID, observed data/logs, device/configuration, containment, NCR reference, corrective action/reviewer, affected tests, and linked retest run. | Unresolved critical failure or missing release criterion means `HOLD`. |

---

### 5.3. Handoff Sequence and Release Gates (`Gate 0` – `Gate 6`)

| Gate | Accountable Roles | Actions & Handoff | Exit Condition | SOP `HW_01`–`HW_37` Alignment |
| :--- | :--- | :--- | :--- | :--- |
| **Gate 0 — Configuration & Source Readiness** | Project/System owner + `EHW` | Identify product variant, board/assembly rev, applicable requirements, and controlled source revisions. | Configuration unambiguous; missing/conflicting criterion logged as `CONFIRM BEFORE RELEASE`. | `HW_01`–`HW_04` (`PRS` Rev A) |
| **Gate 1 — Hardware Handoff** | `EHW` design / validation | Release/identify schematic, PCB/BOM, connector map, HSI, and combined bring-up/test workbook with approved sources. | `FW` & `EOL` acknowledge revisions & open questions. Jumper/debug behavior confirmed for that PCB rev. | `HW_15`, `HW_19`, `HW_24`, `HW_28` (HSI) |
| **Gate 2 — Firmware Test Implementation** | `FW` | Use HSI & workbook to implement test firmware, test-mode entry/exit, commands, result format, and production image restore. | Firmware test package versioned & reviewed; unsupported HW assumptions returned to `EHW`. | `HW_29` (Basic Testing Code) |
| **Gate 3 — Joint Bench Verification & Release** | `EHW` + `FW` + `QA`/`EOL` | Run agreed checks on controlled unit/fixture; capture FW identity, config, actual readings, and logs. | Release package identifies compatible PCB rev, checksum, station setup, and test limits. | `HW_31` & `HW_33` |
| **Gate 4 — Production Station Readiness** | `EOL` Engineering | Install released test package on approved station; verify fixture rev, wiring map, calibration status, and safety. | Station readiness documented; fixture capacity & DUT limits traced separately. | `HW_30` / `EOL-01..05` |
| **Gate 5 — Unit Execution & Disposition** | `EOL` technician; `EOL`/`QA` reviewer | Run approved sequence on each serialized unit; record readings with units, `PASS/FAIL/BLOCKED/NT/approved NA`, and evidence. | No skipped prerequisites; `HOLD` any unit with unresolved critical failure or missing evidence. | `HW_34` / `EOL-01..08` |
| **Gate 6 — Closure & Dispatch** | `EOL` + `QA` approver | Restore approved shipping/production image, complete final inspection, link NCRs/retests, archive evidence, sign final run. | Dispatch approval references final passing run, approved config, closed NCRs, and approvals. | `HW_35` (`EOL-08` → `DSP`) |

---

### 5.4. Combined Workbook Tab Structure

| Workbook Tab | Required Content |
| :--- | :--- |
| **Procedure** | Ordered bring-up stages, objective, tools/setup, preconditions, exact operator actions, expected observation, acceptance source, record fields, stop/recovery, troubleshooting, explicit power-off before wiring/jumper changes. |
| **EOL Setup** | Station & fixture identity/revision, wiring & setup reference, supported instruments/loads, calibration & readiness checks, safety, setup limits & source, maintenance/verification points. |
| **Test Parameters** | One row per test ID: signal/test point, board rev, configuration, stimulus, operating condition, expected value/behavior, tolerance & source, actual value/units, evidence, result, operator, timestamp. |
| **Jig Connection Map** | Jig-to-DUT connection names, board-rev applicability, drive/measure direction, connector/pin source, fixture channel; uncovered signals marked clearly (no inferred pin assignments). |
| **Firmware & Jig Handoff** | Firmware build/test package identity, checksum, compatibility, programming instructions, test-mode entry/exit, command/response & logging owned by `FW`, production run order & result handoff. |

---

### 5.5. Minimum Contents of an Individual Test Step & Result States

- **Required per step:** Test ID & stage; fixture/instrument/calibration preconditions; power state before wiring changes; exact operator actions; stimulus/operating condition & expected value/units; acceptance limit with traceable approved source (nominal without tolerance = *"reference value only"*, not a pass range); actual reading, evidence ref, result, initials, timestamp; stop condition, recovery, troubleshooting, escalation.
- **Result States:** `PASS` (all approved criteria met) | `FAIL` (approved criterion not met) | `BLOCKED` (prerequisite/source/equipment/safety gap) | `NT` (not tested, with reason) | `NA` (only with authorized owner approval & rationale).

---

### 5.6. Safety, Temporary Configurations & Failure Handling

- Use ESD controls, correct polarity, approved grounding, and approved current limiting (never invent a current limit).
- Do not perform reverse-polarity, short-circuit, overload, or fault-injection tests unless explicitly authorized by a separate fixture & procedure.
- Stop test and power off DUT before changing harnesses, probes, loads, jumpers, straps, or firmware config.
- Record every jumper/debug strap/override with designator/location source, test state, before/after state, and approved shipping state.
- On unsafe condition or failed prerequisite: stop, isolate power, preserve logs/readings, notify owner, open/link NCR, and create a linked retest record without overwriting prior runs.

---

### 5.7. Open Release Checks & Revision Record

| Source / Item | Release Check | Owner to Close |
| :--- | :--- | :--- |
| `SOP_HLPL_QMSP_HW_001.docx` (`HW_01`–`HW_37`) | Update `"SOPHW001 v4.1"` reference to `SOP_HLPL_QMSP_HW_001`; align `QA` (`QA+TST`) & `EOL` role labels. | `EHW` Process Owner / Doc Control |
| Project HSI & Schematic/Connector Map | Confirm current revision and signal/pin match for applicable assembly. | `EHW` + `FW` |
| Combined project Bring-Up/Test Workbook | Confirm controlled revision, test IDs, acceptance sources, fixture map, and EOL setup. | `EHW` Validation + `EOL` |
| Released Firmware/Test-Code Package | Confirm package identity, checksum, supported board revs, restore instructions, command/log format. | `FW` |
| Fixture, Instruments & Calibration Evidence | Confirm fixture rev, channel coverage, approved limits, and NABL calibration records. | `EOL` + `QA` |
| DVP&R & Qualification Requirements | Confirm qualification owner, plan/report rev, and keep separate from unit EOL disposition. | `QA` |

> **Release Rule:** Any missing or inconsistent limit, pinout, fixture capability, config, firmware behavior, or approval must be marked `CONFIRM BEFORE RELEASE` and kept on `HOLD`.


## 6. Consolidation coverage record

Former-source SHA-256 (provenance; separate file removed): `77E96678B2DAE7061009EE3A065C5F6EB72B466E4A5409326FC7F080A5233DC8`.

| Former TCU-03 section | Active destination |
|---|---|
| Purpose / SOP reconciliation | Authority boundary; section 5 introduction and 5.7 |
| 1 Scope and working decisions | 5.1 |
| 2 Ownership and contents | 5.2 |
| 3 Handoff gates and exit conditions | 5.3 |
| 4 Workbook tabs | 5.4 and D2 |
| 5 Per-step evidence and result states | 5.5 |
| 6 Safety and failure handling | 5.6 |
| 7 Open release checks | 5.7 |
| Source revision history | Former-source identity retained; separate file removed |

This records content reconciliation, not live engineering acceptance or certification. The standalone handoff and its archive copy were removed as requested after consolidation.

## Shared requirement-to-engineering flow

Follow the [canonical customer-baseline drafting flow](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#1-requirement-capture-client-sign-off-and-engineering-drafting): selected requirements and PRS/DVP review drafts -> row-by-row client sign-off and authorized baseline lock -> permitted engineering. Preserve explicit project start, applicability, Purchasing and release gates.

## Final customer-facing product output

| Retained profile ID | Deliverable | Timing and content source |
|---|---|---|
| **B3** | **Product Datasheet** (formerly Product Feature & Spec Sheet) | Final customer-facing output, after applicable engineering and verification and authorized review of the published product information. Summarize approved features, supported variants, supply/interface limits, dimensions, compatibility and evidenced compliance status. Use the exact released product/configuration references; do not turn PRS targets, tentative parts or planned tests into proven specifications. Generate only where applicable; not an initial mandatory document. |

B3 is retained for traceability only; its number does not put it before engineering. The datasheet is maintained under controlled revision when approved product specifications change.