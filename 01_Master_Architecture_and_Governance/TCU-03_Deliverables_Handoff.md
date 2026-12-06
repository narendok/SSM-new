# TCU-03 Deliverables Handoff — Hardware Bring-Up & Production Test Document Flow

> **Document Status:** Working draft — reconciled against `SOP_HLPL_QMSP_HW_001.docx` (`HW_01`–`HW_37`) and the Locked 14-Track Department Structure (`EHW`, `FW`, `EMF`, `EOL`, `QA`).  
> **Applies to:** TCU-03 (Telematics ITL), board bring-up through production end-of-line test.  
> **Intended readers:** `EHW` (Hardware), `FW` (Firmware), `EMF` / `EOL` (Production & Line Assembly), `QA` (Quality & Testing).  
> **Document owner:** Hardware / Systems (`EHW`) | **Revision:** `0.1` | **Approval:** Project Document Control

---

## Purpose and Use

This document puts the TCU-03 test deliverables in one place. It tells each team what to receive, what to produce, and which gate must be complete before the next team proceeds. It is a handoff and content checklist; it does not replace the common Hardware Department SOP (`SOP_HLPL_QMSP_HW_001`), HSI, the detailed bring-up/test workbook, released firmware instructions, or DVP&R.

> **SOP Reconciliation Note:** Reconcile references to `"SOPHW001 Hardware Department v4.1"` with the live Audit SOP [`SOP_HLPL_QMSP_HW_001.docx`](H:\My%20Drive\Workspace_SSM\SSM%20Audit%20Docs%20new\Embedded%20Hardware\SOP_HLPL_QMSP_HW_001.docx) (`HW_01`–`HW_37`) before assigning a controlled document number.

---

## 1. Scope and Working Decisions

- Use **one combined TCU-03 Hardware Bring-Up and Test Specification workbook**. Keep procedure, station setup, test parameters, jig connection map, and firmware/jig handoff in distinct tabs; do not create parallel hardware test-spec sheets for the same scope.
- Use the **HSI** for the hardware-to-firmware interface contract. It defines signals and behaviors; it is not the detailed operator test sequence.
- **Firmware (`FW`)** owns the released production test-code package and its executable instructions. **Hardware (`EHW`)** supplies verified electrical/interface facts and test intent; it must not invent firmware command behavior.
- **Production (`EMF` / `EOL`)** executes the released test package using the approved station/fixture and records unit-level evidence.
- **DVP&R (`QA`)** remains the qualification plan and evidence record. Unit bring-up and routine EOL checks do not replace qualification testing.

---

## 2. Deliverable Ownership and Contents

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

## 3. Handoff Sequence and Release Gates (`Gate 0` – `Gate 6`)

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

## 4. Combined Workbook Tab Structure

| Workbook Tab | Required Content |
| :--- | :--- |
| **Procedure** | Ordered bring-up stages, objective, tools/setup, preconditions, exact operator actions, expected observation, acceptance source, record fields, stop/recovery, troubleshooting, explicit power-off before wiring/jumper changes. |
| **EOL Setup** | Station & fixture identity/revision, wiring & setup reference, supported instruments/loads, calibration & readiness checks, safety, setup limits & source, maintenance/verification points. |
| **Test Parameters** | One row per test ID: signal/test point, board rev, configuration, stimulus, operating condition, expected value/behavior, tolerance & source, actual value/units, evidence, result, operator, timestamp. |
| **Jig Connection Map** | Jig-to-DUT connection names, board-rev applicability, drive/measure direction, connector/pin source, fixture channel; uncovered signals marked clearly (no inferred pin assignments). |
| **Firmware & Jig Handoff** | Firmware build/test package identity, checksum, compatibility, programming instructions, test-mode entry/exit, command/response & logging owned by `FW`, production run order & result handoff. |

---

## 5. Minimum Contents of an Individual Test Step & Result States

- **Required per step:** Test ID & stage; fixture/instrument/calibration preconditions; power state before wiring changes; exact operator actions; stimulus/operating condition & expected value/units; acceptance limit with traceable approved source (nominal without tolerance = *"reference value only"*, not a pass range); actual reading, evidence ref, result, initials, timestamp; stop condition, recovery, troubleshooting, escalation.
- **Result States:** `PASS` (all approved criteria met) | `FAIL` (approved criterion not met) | `BLOCKED` (prerequisite/source/equipment/safety gap) | `NT` (not tested, with reason) | `NA` (only with authorized owner approval & rationale).

---

## 6. Safety, Temporary Configurations & Failure Handling

- Use ESD controls, correct polarity, approved grounding, and approved current limiting (never invent a current limit).
- Do not perform reverse-polarity, short-circuit, overload, or fault-injection tests unless explicitly authorized by a separate fixture & procedure.
- Stop test and power off DUT before changing harnesses, probes, loads, jumpers, straps, or firmware config.
- Record every jumper/debug strap/override with designator/location source, test state, before/after state, and approved shipping state.
- On unsafe condition or failed prerequisite: stop, isolate power, preserve logs/readings, notify owner, open/link NCR, and create a linked retest record without overwriting prior runs.

---

## 7. Open Release Checks & Revision Record

| Source / Item | Release Check | Owner to Close |
| :--- | :--- | :--- |
| `SOP_HLPL_QMSP_HW_001.docx` (`HW_01`–`HW_37`) | Update `"SOPHW001 v4.1"` reference to `SOP_HLPL_QMSP_HW_001`; align `QA` (`QA+TST`) & `EOL` role labels. | `EHW` Process Owner / Doc Control |
| TCU-03 HSI & Schematic/Connector Map | Confirm current revision and signal/pin match for applicable assembly. | `EHW` + `FW` |
| Combined TCU-03 Bring-Up/Test Workbook | Confirm controlled revision, test IDs, acceptance sources, fixture map, and EOL setup. | `EHW` Validation + `EOL` |
| Released Firmware/Test-Code Package | Confirm package identity, checksum, supported board revs, restore instructions, command/log format. | `FW` |
| Fixture, Instruments & Calibration Evidence | Confirm fixture rev, channel coverage, approved limits, and NABL calibration records. | `EOL` + `QA` |
| DVP&R & Qualification Requirements | Confirm qualification owner, plan/report rev, and keep separate from unit EOL disposition. | `QA` |

> **Release Rule:** Any missing or inconsistent limit, pinout, fixture capability, config, firmware behavior, or approval must be marked `CONFIRM BEFORE RELEASE` and kept on `HOLD`.

| Revision | Status | Change Summary |
| :--- | :--- | :--- |
| `0.1` | Draft for SOP reconciliation | Initial TCU-03 deliverables map, `Gate 0–6` sequence, workbook tabs, safety/NCR rules, and `SOP_HLPL_QMSP_HW_001` alignment. |
