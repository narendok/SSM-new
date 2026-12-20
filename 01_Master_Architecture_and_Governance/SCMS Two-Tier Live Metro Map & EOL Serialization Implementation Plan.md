# SCMS End-to-End Implementation Plan — Full Project Lifecycle (`TG-0` to `TG-9`), 3-Way Manufacturing (`EMF` + `MMF` $\rightarrow$ `EOL`), Shipping & Client Warranty/RMA

## Authority and engineering-flow alignment

This Metro document is a source implementation proposal. Fixed TG-0–TG-9 phase names, canonical department IDs, approval authority and explicit project start come from the current master and multi-track lifecycle, not the source labels or proposed schema below. Numerical risks, mandatory NDA, AEC rules, gate numbering and hardcoded interlocks below require applicable controlled policy and approved configuration; do not implement them as universal defaults. The detailed source table is not an adopted database migration.

Follow the customer-baseline drafting workflow: configurable graphical wizard -> selected PRS and DVP review drafts -> row-by-row client specification-sheet sign-off and required reviews -> authorized baseline lock -> permitted SAR architecture, key-part selection/KPA and tentative BOM -> DFMEA, schematic/PCB and later applicable work. Intake and clarification history are portal records/PRS sections; CRS is the same requirements record, not another required document. Dates, tests, sourcing and releases retain their independent gates.

## 1. Executive Objective & End-to-End Coverage Confirmation

This plan covers **both** operational tracks in a single unified system architecture—from initial **Sales Inquiry (`TG-0`)** through **R&D Engineering (`TG-1`–`TG-6`)**, **Design Freeze (`TG-7`)**, **3-Way Shop-Floor Manufacturing (`EMF` + `MMF` $\rightarrow$ `EOL`)**, **Final Shipping & Delivery (`TG-8` / `DSP`)**, and **Post-Delivery Client Handover, Warranty & Field RMA (`TG-9` / `SIT`)**:

1. **Track A — Full New Product Development (NPD) Lifecycle (`TG-0` to `TG-9`):** Complete engineering, prototyping, homologation, tooling, pilot run, mass production, dispatch, and post-sales warranty/RMA pipeline for new or modified projects.
2. **Track B — Repeat-Order Fast-Track (`SAL` $\rightarrow$ `PUR`/`STR` $\rightarrow$ `EMF` + `MMF` $\rightarrow$ `EOL` $\rightarrow$ `DSP` $\rightarrow$ `CLIENT`):** Proposes reuse of an already released configuration after explicit authorized repeat-order applicability and delta review. A repeat PO alone never bypasses a gate or starts work. Record the configured not-applicable decisions, preserved baseline/revisions and approvals before eligible manufacturing, shipping or warranty actions.
3. **Client-Side Portal & Post-Delivery Lifecycle (`CLIENT` + `SIT` + `SAL`):** Extends beyond factory gate dispatch to cover customer milestone sign-offs, live shipment tracking (AWB / e-Way Bill / POD), serialized warranty registration (`HLPL-[PROJ]-SAL-WAR-01`), and 7-step field RMA service tickets (`HLPL-[PROJ]-SIT-RMA-XXXX`).

---

## 2. Complete End-to-End Lifecycle Node Map (`TG-0` through `TG-9` + Post-Sales)

### 2.1 Tier 1: Pre-Production, Sales Intake & R&D Engineering (`TG-0` to `TG-7`)

| Macro Gate | Metro Node IDs | Primary & Supporting Depts | Granular Micro-Stages & Engineering Execution | Mandatory Gate Interlocks & Auto-Drafted Outputs |
| :--- | :--- | :--- | :--- | :--- |
| **TG-0: Sales Intake & Feasibility** | `TG0-SAL-01` to `TG0-FEAS-03` | `SAL`, `CLIENT`, `LEG`, `PM`, `EHW`, `FW`, `MECH`, `PUR`, `FIN` | • Customer RFQ / SOR Smart Upload (`INT-0001`–`INT-0426`)<br>• Bilateral mNDA execution (`HLPL-SAL-mNDA-01`)<br>• Cross-functional technical feasibility, NRE & preliminary COGS estimation<br>• 12-Point Contract Review & Commercial Quotation | • `ALERT_SAL_01` (blocks proposal without signed mNDA)<br>• `ALERT_OPS_02` (blocks progression if 50-Risk score $\ge 15$)<br>• Auto-drafts **Project Charter (`DOC-01`)**, **8-Tab PMSS**, & **Quotation (`HLPL-SAL-QUO-01`)** |
| **TG-1: Architecture & Specs** | `TG1-ARCH-01` to `TG1-KPA-02` | `EHW`, `RND`, `FW`, `SW`, `MECH`, `PUR` | • Product Requirement Spec (`PRS-00`) & System Architecture (`SAR-01`)<br>• Key Part Analysis (`KPA-003`) & AEC-Q100/200 validation<br>• Preliminary 3D enclosure space envelope & connector constraints<br>• SW/FW Telemetry Contract (`MQTT`/`DBC`) & SDP (`ESW-G0`) | • `ALERT_HWW_01` (blocks non-AEC-Q parts without waiver)<br>• `ALERT_PUR_01` (ASL dual-source check)<br>• Auto-drafts **PRS**, **SAR**, **KPA**, & **SDP** |
| **TG-2: Detailed Design & Freeze** | `TG2-SCH-01` to `TG2-HSI-03` | `EHW`, `FW`, `SW`, `MECH`, `QA` | • Circuit Schematic capture & ERC/DRC audit (`CKL-007`)<br>• Co-signed Hardware–Software Interface (`HSI-01` pin-mux lock)<br>• Hardware DFMEA (`DFMEA-01`) & Preliminary BOM (`BOM-00`)<br>• Software Architecture (`SADD-01`), DB ERD & UI/UX Freeze (`UXF-01`) | • `ALERT_HW_02` (zero ERC/DRC errors)<br>• `ALERT_SW_03` (locks shared `HSI-01` pin map)<br>• Auto-drafts **HSI Pin Map**, **DFMEA**, **BOM-00**, & **SADD** |
| **TG-3: PCB Layout, CAD & Code Dev** | `TG3-PCB-01` to `TG3-CAD-03` | `EHW`, `MECH`, `FW`, `SW`, `PUR` | • Multi-layer PCB layout, SI/Thermal simulation & Gerber release (`GER-01`)<br>• Full 3D CAD enclosure, gasket IP67 sealing & thermal/drop FEA<br>• RTOS driver/application coding, MISRA-C static analysis & unit tests ($\ge 80\%$) | • `ALERT_MECH_01` / `02` (zero STEP clash & thermal margin)<br>• `ALERT_SW_02` ($\ge 80\%$ unit test coverage)<br>• Auto-drafts **Fab Package (`FD-008`)** & **Code Review (`CRC`)** |
| **TG-4: Proto Build & Bring-Up** | `TG4-PRT-01` to `TG4-HIL-04` | `PUR`, `STR`, `EMF`, `EHW`, `FW`, `MECH`, `TST` | • Proto PCB/BOM PO release, kitting & SMT proto assembly<br>• Board power-on bring-up, PPK2 sleep current profiling & HIL testing<br>• Rapid SLA/CNC enclosure proto fitment & independent Smoke Test (`ST-01`) | • `ALERT_ESW_01` (enforces independent reviewer $\neq$ developer)<br>• `ALERT_QA_01` (validates lab instrument NABL calibration)<br>• Auto-drafts **Smoke Test Dossier (`HLPL-ESW-ST-01`)** |
| **TG-5: DVT, Field Trial & Homologation** | `TG5-DVT-01` to `TG5-CERT-04` | `TST`, `QA`, `EHW`, `FW`, `SIT`, `FIN`, `CLIENT` | • Design Verification Testing (`DVP&R`): thermal soak (`+85°C`), vibration, ISO 7637-2 surge/EMI<br>• Vehicle/site Field Trial execution & VIN diagnostic verification (`HW_33`)<br>• External lab testing & certification (`AIS-140`, `ARAI`, `ICAT`, `BIS`, `WPC`, `CE`) | • `ALERT_QA_02` (locks test logs if calibration expired)<br>• Auto-drafts **Consolidated DVR (`QA-DVR-01`)**, **Field Trial Report**, & **Cert Dossier (`C01`–`C15`)** |
| **TG-6: Tooling, PVT & Client Sign-Off** | `TG6-TLD-01` to `TG6-PVT-03` | `MECH`, `MMF`, `EMF`, `QA`, `SAL`, `CLIENT` | • Hard mold tooling trials (`T0`/`T1`/`T2`) & CMM First Article Inspection (`FAI-01`)<br>• Pilot Validation Run (`PVT`) & Production Control Plan (`CP-01`) / PFMEA<br>• **Formal Client Pre-Production Sample Approval & Sign-Off** | • Blocks `TG-7` release without **Client Sample Sign-Off** & **FAI Pass**<br>• Auto-drafts **FAI Report (`MMFG-FAI-01`)**, **Control Plan**, & **PFMEA** |
| **TG-7: Release Freeze & Mfg Transfer** | `TG7-FRZ-01` to `TG7-HND-02` | `EHW`, `FW`, `SW`, `MECH`, `DOC_CTRL`, `PUR` | • Final Production BOM freeze (`BOM-01`) & HSM-signed Golden Firmware (`ESW-G5`)<br>• Master Process Flow (`PFD-01`), Assembly Work Instructions (`WI-01`) & ASL lock<br>• Transition from R&D into Mass Production (`Tier 2`) | • Master Baseline Lock (`CUSTOMER_CONFIRMED`)<br>• Unlocks **Mass Production** & future **Repeat-Order Fast-Track** |

---

### 2.2 Tier 2: Mass Production (`EMF` + `MMF` $\rightarrow$ `EOL`), Final Shipping (`TG-8`) & Post-Sales Warranty/RMA (`TG-9`)

| Macro Gate | Metro Node IDs | Primary & Supporting Depts | Granular Micro-Stages & Execution | Mandatory Gate Interlocks & Auto-Drafted Outputs |
| :--- | :--- | :--- | :--- | :--- |
| **TG-8A: Parallel Component & Sub-Assembly** | `EMF-N1`–`N2` & `MMF-N1` | `PUR`, `STR`, `QA`, `EMF`, `MMF` | • **Supply Chain:** 15-day RM buffer check, 3-Quote PO, GRN & IQC ($AQL=0$) FIFO kitting<br>• **`EMF` Track:** Solder paste thaw $\rightarrow$ 3D SPI $\rightarrow$ SMT PnP $\rightarrow$ Reflow $\rightarrow$ THT $\rightarrow$ 3D AOI/X-Ray $\rightarrow$ Coating (`PCBA_READY_FOR_EOL`)<br>• **`MMF` Track:** Molded enclosures, gaskets & Wire Harness crimping + 100% pin-to-pin continuity/pull-force test (`MMF_KIT_READY_FOR_EOL`) | • `ALERT_STR_02` (FIFO enforcement)<br>• `ALERT_MFG_01` / `02` (SMT setup & paste timer)<br>• Auto-drafts **GRN**, **IQC Report (`HLPL/ME/00014`)**, & **IPQC Logs** |
| **TG-8B: End-of-Line (`EOL`) 8-Stage Pipeline** | `EOL-N1` to `EOL-N3` (`EOL-01`..`08`) | `EOL` (`EOL_LEAD`, `EOL_ENG_SR`, `EOL_TECH_ASSOC`), `QA`, `TST` | • `EOL-01`: Incoming PCBA & Harness visual + bare PCB barcode scan<br>• `EOL-02`: Controlled power-up, rail voltages (`3.3V/5V/VBAT`) & quiescent current check<br>• `EOL-03`: Diagnostic test code flashing & peripheral self-tests (GNSS/Modem/CAN/IO)<br>• `EOL-04`: HSM production FW flashing + **6-Tuple Serialization Binding** (`PCB` + `SIM ICCID` + `IMEI` + `MAC`)<br>• `EOL-05`: Automated Bed-of-Nails functional jig test (`8V–48V`) + Golden Sample check<br>• `EOL-06`: Mechanical box-build torqueing & IP67 pressure-decay leak test<br>• `EOL-07`: **Laser QR Etching Machine** engraving + inline optical ISO 15415 scan<br>• `EOL-08`: Mono Carton $\rightarrow$ Master Carton hierarchy + digital scale weight verification (`±1.5g`) | • `ALERT_TST_02` (Shift Golden Sample interlock)<br>• `ALERT_EOL_LASER_VERIFY` (blocks packaging if QR optical read-back fails)<br>• Auto-drafts **EOL Serialization Log (`HLPL-[PROJ]-EOL-SER-01`)** & **PDI/CoC (`TST-PDI-01`)** |
| **TG-8C: Final Packaging, Commercial Release & Shipping** | `DSP-SHP-01` to `DSP-POD-03` | `QA`, `FIN`, `STR`, `DSP`, `SAL`, `CLIENT` | • Pre-Dispatch Inspection (`PDI`) & Certificate of Conformance (`CoC`) sign-off<br>• Commercial release check: GST Tax Invoice (`FIN-INV-01`), e-Way Bill & credit/payment clearance<br>• Carrier dispatch (AWB/LR), transit tracking & **Client Proof of Delivery (`POD`)** capture | • `ALERT_DSP_01` (hard block until 100% `EOL-01`–`08` pass + 6-tuple ledger match + `FIN-INV-01` clearance)<br>• Auto-drafts **Serialized Packing List (`DSP-PKL-XXXX`)**, **IMEI Manifest**, & **Delivery Challan** |
| **TG-9: Client Handover, Warranty & Field RMA** | `TG9-WAR-01` to `TG9-RMA-04` | `SAL`, `CLIENT`, `SIT`, `QA`, `EHW`, `DOC_CTRL` | • **Warranty Activation:** Automated generation of Serialized Warranty Certificate (`HLPL-[PROJ]-SAL-WAR-01`) & User Manual (`SAL-MAN-01`) mapped to shipped IMEI/Serials<br>• **Client Portal View:** Client tracks active warranty dates, device fleet batch manifests, and raises support/RMA tickets<br>• **7-Step Field RMA & CAPA:** Scanning returned IMEI/QR pulls full Birth Certificate (`PCB` + `ICCID` + `EOL` logs) $\rightarrow$ L1 triage ($\le 4\text{h}$) $\rightarrow$ Bench repair/re-test through `EOL` $\rightarrow$ 8D CAPA & Lessons Learned (`LLR-01`) | • `ALERT_SAL_03` (AR aging $>45$ days monitor)<br>• Mandatory `EOL` re-certification before repaired RMA unit ships back to client<br>• Auto-drafts **Warranty Cert**, **RMA Birth Certificate (`SIT-RMA-XXXX`)**, **8D CAPA**, & **Project Closeout (`G9-SIGN-01`)** |

---

## 3. Phase 1 — Supabase / PostgreSQL Database Schema & RLS Migrations

### 3.1 Full Lifecycle Workflow & Node State Tables

* **`workflow_pipeline_nodes`**
  * `node_id` (PK, e.g., `TG0-SAL-01`..`TG7-HND-02`, `EMF-N1`..`N2`, `MMF-N1`, `EOL-N1`..`N3`, `DSP-SHP-01`, `TG9-WAR-01`..`RMA-04`)
  * `tier` (`TIER_1_RND` | `TIER_2_MFG` | `TIER_3_POST_SALES` | `REPEAT_FAST_TRACK`)
  * `tollgate_phase` (`TG-0` through `TG-9`)
  * `department_code` (`SAL`, `CLIENT`, `EHW`, `RND`, `FW`, `SW`, `MECH`, `EMF`, `MMF`, `EOL`, `QA`, `TST`, `PUR`, `STR`, `DSP`, `FIN`, `HR`, `SIT`, `LEG`, `DOC_CTRL`)
  * `owner_role_l1`, `executor_role_l2`, `support_role_l3`
  * `upstream_node_ids` (`JSONB` array), `downstream_node_ids` (`JSONB` array)
  * `interlock_rules` (`JSONB` — e.g., `["ALERT_SAL_01", "ALERT_HWW_01", "ALERT_ESW_01", "ALERT_QA_01", "ALERT_TST_02", "ALERT_EOL_LASER_VERIFY", "ALERT_DSP_01"]`)
* **`project_node_instances`**
  * `instance_id` (UUID PK), `project_id` (FK), `order_type` (`NEW_NPD` | `VARIANT_ECO` | `REPEAT_ORDER`)
  * `node_id` (FK), `status` (`EMERALD_ACTIVE` | `AMBER_SLA_WARN` | `CRIMSON_BLOCKED` | `GRAY_LOCKED` | `BYPASSED_FROZEN_BASELINE` | `COMPLETED`)
  * `blocker_code` (nullable), `blocker_reason` (human-readable tooltip string)
  * `sla_deadline_at` (TIMESTAMPTZ), `updated_by`, `updated_at`
  * **RLS Policy:** Internal project members have global read visibility; `INSERT`/`UPDATE` restricted to users matching `department_code` or `L0_CHIEF_ADMIN`. External `CLIENT` users only see sanitized milestone nodes (`TG-0`, `TG-5` Field Trial, `TG-6` Sample Sign-Off, `TG-8` Shipping/POD, and `TG-9` Warranty/RMA).

### 3.2 Canonical 6-Tuple Serialization, Shipping & Warranty Ledger

* **`device_serialization_ledger` (Immutable Canonical Birth-to-Warranty Table)**
  * `unit_serial_id` (PK, e.g., `HLPL-VCU-2611-000142`)
  * `project_id`, `work_order_id`, `build_batch_id`, `customer_id`
  * `bare_pcb_barcode` (UNIQUE, scanned at `EOL-01` from `PCBA_READY_FOR_EOL`)
  * `harness_lot_id` (scanned at `EOL-01` from `MMF_KIT_READY_FOR_EOL`)
  * `fw_binary_sha256` (verified at `EOL-04`)
  * `modem_imei` (UNIQUE, captured via AT-command at `EOL-04`)
  * `sim_iccid` (UNIQUE, captured via AT-command at `EOL-04`)
  * `ble_mac_address` (captured at `EOL-04`)
  * `enclosure_laser_qr` (UNIQUE, etched & optically verified at `EOL-07`)
  * `mono_carton_barcode` (paired at `EOL-08`)
  * `master_carton_barcode` (paired at `EOL-08`)
  * `dispatch_manifest_id` (linked at `DSP-SHP-01`), `awb_tracking_no`, `pod_signed_at`
  * `warranty_cert_id` (`HLPL-[PROJ]-SAL-WAR-01`), `warranty_start_date`, `warranty_end_date`
  * `lifecycle_state` (`EOL-01`..`EOL-08` | `DISPATCH_READY` | `IN_TRANSIT` | `DELIVERED_ACTIVE_WARRANTY` | `RMA_RETURNED` | `QUARANTINE_NCR`)
* **`eol_station_telemetry_logs`**
  * `log_id` (UUID PK), `unit_serial_id` (FK), `station_code` (`EOL-01`..`EOL-08`)
  * `operator_id`, `jig_asset_id` (verified against `HLPL-QA-CAL-01`), `golden_sample_ref` (`HLPL/ME/00017`)
  * `measured_metrics` (`JSONB` — rail voltages `3.3V/5V/VBAT`, quiescent current `mA`, IP67 `Pa/s` leak rate, ISO 15415 QR grade `A/B/C`, carton weight `g`)
  * `pass_fail` (`PASS` | `FAIL`), `recorded_at`

---

## 4. Phase 2 — Backend APIs, Machine Bridges & Client Lifecycle Automation

### 4.1 Lifecycle Track Router (`POST /api/projects/initialize-pipeline`)

* **If `order_type = 'NEW_NPD'` or `'VARIANT_ECO'`:** Instantiates all nodes across `TG-0` through `TG-9`, starting at `TG0-SAL-01` (RFQ/SOR Smart Upload) and enforcing sequential R&D, DVT, Homologation, and Pilot gates before unlocking `Tier 2` mass production.
* **If `order_type = 'REPEAT_ORDER'`:** Validates that the target SKU has an approved `TG-7` frozen baseline (`BOM-01` + signed Golden Firmware), marks `TG-0` through `TG-6` as `BYPASSED_FROZEN_BASELINE`, runs an automated `STR` stock delta-check to spawn `PUR` Requisitions (`PR`), and immediately activates `EMF-N1` and `MMF-N1`.

### 4.2 Shop-Floor Machine Integration Bridges (Local LAN Agent $\rightarrow$ Cloud API)

* **Laser Marking Machine Bridge (`POST /api/eol/laser-etch`):** Dispatches QR + Serial + AIS-140/BIS/CE compliance payload after `EOL-06` IP67 pass; ingests inline optical verification grade and trips `ALERT_EOL_LASER_VERIFY` if grade `< B` (ISO/IEC 15415).
* **Automated Bed-of-Nails Jig & Scale Bridge (`POST /api/eol/station-telemetry`):** Validates `jig_asset_id` calibration (`ALERT_QA_01`) and shift Golden Sample pass (`ALERT_TST_02`); validates `EOL-08` carton scale weight (`±1.5g`) before unlocking `ALERT_DSP_01`.

### 4.3 Shipping, POD & Post-Delivery Warranty/RMA Triggers

* **Dispatch & POD Webhook (`POST /api/dispatch/confirm-delivery`):** Upon `ALERT_DSP_01` clearance (`100% EOL Pass` + `6-Tuple Match` + `FIN-INV-01` tax invoice), generates `DSP-PKL-XXXX` and `IMEI Manifest`. Once carrier POD is uploaded/confirmed, automatically activates `warranty_start_date` and drafts `HLPL-[PROJ]-SAL-WAR-01` for the Client Portal.
* **Field RMA Intake (`POST /api/service/rma-intake`):** Scanning any device QR/IMEI in `SIT` retrieves the unit's full `device_serialization_ledger` + `eol_station_telemetry_logs` Birth Certificate, logs L1 triage ($\le 4\text{h}$), and routes repaired units back through `EOL-01`–`EOL-08` prior to return shipment.

---

## 5. Phase 3 — Frontend React Web Portal (`SSM_ONE_WEB`) & Client Workspace

### 5.1 `LiveMetroMapCanvas.tsx` (End-to-End 3-Zone Interactive Pipeline)

* **Unified Horizontal Metro Line:** Renders **Zone 1: R&D & Homologation (`TG-0`–`TG-7`)** $\rightarrow$ **Zone 2: 3-Way Shop-Floor Manufacturing (`EMF` + `MMF` $\rightarrow$ `EOL`)** $\rightarrow$ **Zone 3: Shipping, Delivery & Client Warranty/RMA (`TG-8`–`TG-9`)**, with a 1-click filter toggle (`Full NPD View` vs. `Repeat-Order Fast-Track View` vs. `My Department Focus`).
* **Node Visual States & Hover Card (`NodeHoverSummaryCard.tsx`):** Emerald Green (Active), Amber Pulse (SLA Warning / Pending Sign-Off), Crimson Red (Blocked with hover root-cause tooltip), Muted Gray (Locked), and Dashed Cyan (Bypassed on Repeat Orders).
* **Click-to-Expand Drawer (`NodeInspectionDrawer.tsx`):** Displays upstream/downstream dependency arrows, department-editable vs. read-only permissions (plus `L0_CHIEF_ADMIN` global override), Active Queue, RACI tasks, Digital Sign-Offs, and Bottleneck Watchdog.

### 5.2 Dedicated Client Portal View (`ClientProjectAndFleetPortal.tsx`)

* Provides external `CLIENT` accounts a clean, non-technical view of their project's approved milestones (`TG-0` Scope, `TG-5` Field Trial, `TG-6` Sample Sign-Off), live shipment tracking & downloadable Serialized IMEI/Packing Manifests (`TG-8`), active Warranty Certificates (`TG-9`), and 1-click RMA ticket submission.

---

## 6. Phase 4 — Android Companion App (`SSM-new-app`) & Real-Time Sync

### 6.1 Cross-Device Realtime Channel (`MetroSyncManager.kt`)

* Subscribes to Supabase Realtime channels (`<1s` latency) so any state change—whether a Sales RFQ approval in `TG-0`, an `EHW` schematic sign-off in `TG-2`, an `EOL-07` laser QR scan on the shop floor, a `DSP` POD delivery confirmation, or a `SIT` field RMA scan—updates simultaneously across Web and Android.

### 6.2 Role-Targeted Mobile Workflows & Deep-Linked Push Alerts

* **Field & Shop-Floor Scanning:** `EolStationScannerScreen.kt` handles `EOL-01`–`EOL-08` barcode/QR pairing, `DspPodScannerScreen.kt` captures dispatch/POD handoffs, and `SitRmaScannerScreen.kt` scans returned field devices for instant Birth Certificate lookup.
* **FCM Deep-Link Routing:** Tapping any alert (`ALERT_QA_01`, `ALERT_EOL_LASER_VERIFY`, `ALERT_DSP_01`, `ALERT_SAL_03`) opens `ssm://metro/node/{nodeId}` directly inside the mobile Node Inspection Drawer.

---

## 7. Execution Milestones & Verification Checklist

1. **Sprint 1 (Full Lifecycle Schema & RLS):** Deploy PostgreSQL tables for `workflow_pipeline_nodes` (`TG-0`–`TG-9`), `project_node_instances`, `device_serialization_ledger` (including shipping, POD & warranty columns), and `eol_station_telemetry_logs`.
2. **Sprint 2 (Web Metro Map, Drawer & Client Portal):** Build `LiveMetroMapCanvas.tsx` across all 3 lifecycle zones (`R&D` $\rightarrow$ `Manufacturing` $\rightarrow$ `Shipping & Warranty`), `NodeInspectionDrawer.tsx`, and `ClientProjectAndFleetPortal.tsx`.
3. **Sprint 3 (Machine Bridges, Repeat-Order Router & Shipping/Warranty Triggers):** Implement `initialize-pipeline` (NPD vs. Repeat-Order bypass), Laser Marking & Bed-of-Nails bridges, `ALERT_DSP_01` shipping release, POD warranty activation, and 7-step RMA Birth Certificate lookup.
4. **Sprint 4 (Android `SSM-new-app` Sync & E2E Dry Run):** Wire `MetroSyncManager.kt`, shop-floor/dispatch/RMA QR scanners, and FCM deep-linking; run full end-to-end verification from `TG-0` Sales Inquiry through `TG-9` Warranty & RMA closure.