# Drafting workbook field binding reference

These tables preserve the workbook field inventory. The [document workflow](../01_Master_Architecture_and_Governance/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) maps each source ID to its maintained output. Apply the approved Engineering Blueprint, Finance rules and configured workflow for content, status, approvals and applicability. The source workbook's owner, mandatory and gate columns are review inputs.

Use the [intake question register](../04_Customer_Intake_and_Drafting/SCMS_Expanded_Customer_Intake_Question_Bank.xlsx) for the 699 question definitions and units. Resolve bindings by question ID. Presets and standards in source rows are candidates for review. Financial aging, alert, margin, cost variance and invoice-match limits come from the approved settings.

## DEL-01 Product Requirement Specification (PRS)

Source tab: 01_PRS_HW02.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Document Header & Metadata | Auto-Draft (Master + Project) | Company, Project Code, Variant, Rev, Date | Yes | Keep Approval/Signature blank until signed off |
| Purpose & Intended Use | Auto-Draft (SOR / Wizard) | application | Yes | Use supplied application/vehicle context only |
| Functional Requirements | Auto-Draft (Approved Inputs) | functional_requirements | Yes | Retain HW_01 Requirement ID numbering |
| Technical & Electrical Parameters | Auto-Draft (Approved Inputs) | 00_Master_Param_to_HW_Docs (699 Params) | Yes | Values + units + tolerance; mandatory items cannot be TBD at release |
| Product Interface Definition | Human Engineering Entry | Connector pin-out, harness, antenna, diag port | Yes | Required by SOP HW_02 Step 3; never guess pinouts |
| EMC / ESD & Compliance Clauses | Auto-Draft + Human Review | ISO 7637-2, CISPR 25 class, ISO 10605 levels | Yes | Required by SOP HW_02 Step 4; applicability pending until verified |
| Assumptions, Exclusions & Open Gaps | Auto-Draft + Human Review | gap_list | Yes | Explicitly record exclusions so they aren't rediscovered as defects |
| Verification Method per Req | Auto-Draft Skeleton | Analysis / Inspection / Bench / Field | Yes | Planned method only; never populate test results |

## DEL-02 Hardware-Software Interface (HSI)

Source tab: 02_HSI_HW28.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Document Identity & PCB Revision | Auto-Draft (Released Schematic) | Board Ref, PCB Rev, MCU Part No | Yes | Must pin exact schematic/assembly revision |
| Pin & Signal Map | Human Engineering Entry | Pin, Net Name, Direction, Active State | Yes | No pinout guessed from another revision |
| Reset & Default Boot Behavior | Human Engineering Entry | Boot straps, pull-up/down, fail-safe state | Yes | Confirmed for exact PCB rev |
| Analog / ADC Scaling & Tolerance | Human Engineering Entry | ADC channel, divider ratio, Vref, tolerance stack | Yes | Required by SOP HW_28 Step 6 (links to HW_22) |
| Bus / Comm Configuration | Auto-Draft + Human Confirm | CAN bitrate/termination, UART, SPI, I2C | Yes | No firmware script or operator sequence here |
| Unresolved Interface Items | Human Engineering Entry | Open items & owners | No | Must close before Gate 2 |

## DEL-03 Combined Bring-Up & Test Spec Workbook

Source tab: 03_Test_Workbook_TCU03.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Tab: Procedure | Human Engineering Entry | Ordered stages, power-off safety, stop/recovery | Yes | Explicit power-off before wiring/jumper changes |
| Tab: EOL Setup | Human Engineering Entry | Station ID, fixture rev, instruments, calibration | Yes | Station ratings do not become DUT limits |
| Tab: Test Parameters | Auto-Draft Limits + Human Source | Test ID, stimulus, expected value, tolerance & source | Yes | Nominal without tolerance = 'reference value only' |
| Tab: Jig Connection Map | Human Engineering Entry | Jig-to-DUT pin, channel, uncovered signals | Yes | No pin assignment inferred |
| Tab: Firmware & Jig Handoff | Human Engineering Entry (FW) | FW build ID, checksum, test-mode commands, log format | Yes | FW owns commands; HW never invents FW behavior |

## DEL-04 Firmware Test-Code Release Package

Source tab: 04_FW_Test_Pkg_HW29.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Loadable Binary / Hex Package | Native File Upload | .hex / .bin / signed image | Yes | Immutable checksummed upload in Vault |
| Build Identity & SHA-256 Checksum | System / Engineer Entry | Git tag, version, SHA-256, compatible PCB rev | Yes | Must match compatible hardware revision |
| Test-Mode Entry/Exit & Commands | Human Engineering Entry (FW) | CLI/UDS commands, response contract, restore steps | Yes | Includes restoring production image |
| Release Notes & Known Limitations | Human Engineering Entry (FW) | Changelog, errata | Yes | Reviewed before Gate 3 |

## DEL-05 Production Station / Jig Package

Source tab: 05_Station_Jig_Pkg.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Fixture ID & Wiring Map | Native File Upload + Metadata | Fixture rev, schematic/wiring map | Yes | Verified against Jig Connection Map |
| Instrument IDs & NABL Calibration | Auto-Link (Calibration Register) | CALIBRATION LIST.xlsx / Asset ID, expiry date | Yes | Expired calibration blocks station readiness |
| Safety & Current-Limit Config | Human Engineering Entry | Approved PSU current limit, ESD checks | Yes | Never invent a current limit |

## DEL-06 DVP&R Qualification Plan & Report

Source tab: 06_DVPR_HW14_HW32.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Test Matrix (Plan) | Auto-Draft (from PRS Targets) | Req ID, characteristic, standard/clause, acceptance | Yes | Customer targets populate PLAN only |
| Sample & Revision Identity | Human Engineering Entry | Sample count, PCB rev, FW rev | Yes | Known before test execution |
| Actual Measured Results & Lab Reports | Human Entry / Native Upload Only | Measured values, lab PDF, PASS/FAIL | Yes | Never auto-drafted; EOL unit checks do not replace DVP&R |
| Deviations & QA Sign-Off | Blank Until Approved | Deviation ID, QA disposition | Yes | Requires independent QA approver |

## DEL-07 Unit Test Record & EOL Evidence Bundle

Source tab: 07_Unit_EOL_Record.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Unit Serialization Tuple | System/Station Telemetry | Device Serial, IMEI, ICCID, PCB Rev, FW Checksum | Yes | Canonical ledger binding |
| Measured Test Values & Units | System/Station Telemetry | Actual readings, PASS/FAIL/BLOCKED/NT/NA | Yes | Prior failed runs must never be overwritten |
| Operator, Fixture & Timestamp | System/Station Telemetry | Operator ID, Jig ID, timestamp | Yes | RBAC + Skill Matrix interlock |

## DEL-08 NCR / Failure & Retest Record

Source tab: 08_NCR_Retest.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Failed Test ID & Device Context | Auto-Draft (from Failed Run) | Unit ID, Test ID, observed logs/readings | Yes | Automatically places unit on HOLD |
| Containment & Root Cause | Human Engineering Entry | 5-Why / 8D, containment scope | Yes | Entered by QA + EHW/FW |
| Linked Retest Run | System/Station Telemetry | New retest run ID & passing evidence | Yes | Linked to prior failed run; history preserved |

## DEL-09 Engineering BOM & Cost Tracker

Source tab: 09_BOM_Cost_HW06_19.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Part Lines & Designators | Auto-Draft (Inventory Master) | Part ID, MPN, Designators, Qty, Alternates | Yes | Select from canonical inventory; no stock reservation |
| Target Cost vs Estimated Cost | Auto-Draft (PUR Quotes + Targets) | Unit cost, extended BOM cost, target gap | Yes | Feeds Project Financial Analysis |
| Purchasing Costing Approval | Blank Until Approved | PUR lead review & supplier ASL link | Yes | Required before BOM release |

## DEL-10 PRS review view (legacy CRS alias)

Source tab: 10_CRS_Intake_HW01.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Customer & Enquiry Identity | Auto-Draft (Customer Master) | Customer ID, SPOC, Enquiry Ref | Yes | Canonical customer ID required. CRS opens the same PRS record and revision. |
| Suggested Parameters (Draft) | Auto-Draft (Wizard / SOR) | 699-param intake + source trace | Yes | Selected working values may feed review drafts. Candidate values cannot approve or lock a baseline. |
| Clarifications & Exclusions | Auto-Draft + Human Review | Unassigned SOR labels, exclusions | Yes | Keep clarification as linked row history and exclusions as PRS content. |

## DEL-11 Key Part Selection & Justification (KPS)

Source tab: 11_Key_Part_Selection_HW05.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Key Part Identity & Specs | Auto-Draft (Inventory + Mouser API) | Part ID, MPN, Manufacturer, Package, Temp/Voltage Rating, Datasheet URL | Yes | Pulled from canonical Inventory & Mouser API metadata |
| Functional Purpose / Role | Human Entry on BOM Line | e.g. Primary MCU, Cellular Modem, CAN Transceiver, Load-Dump TVS | Yes | Entered once when adding part to Tentative BOM |
| Linked Requirement / Parameter ID | Auto-Link (699-Param Baseline) | INT-0001..INT-0699 / Parameter Key | Yes | Proves which customer requirement drove part selection |
| Selection Justification / Remark | Auto-Draft (Purpose + Spec Match) + Human Confirm | Why part meets voltage/temp/protocol/AEC-Q target | Yes | Auto-drafted from BOM purpose + spec; engineer confirms |
| Cost & Alternate Availability | Auto-Draft (BOM + PUR Quotes) | Unit cost vs target, Lead time, Approved Alternate MPNs | Yes | Feeds HW_06 Cost Gap Check & HW_12 FW Approval |

## DEL-12 E6 / IUM Installation and User Manual

Source tab: 12_Install_User_Guide.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Device Overview & Approved Specs | Auto-Draft (PRS + 699-Param Baseline) | Voltage, operating range, IP rating, dimensions, temp, battery | Yes | Uses approved baseline values only; no unverified claims |
| Wiring & Pinout Connection Table | Auto-Draft (HSI HW_28 + PRS Interface) | Power, GND, IGN, CAN_H/L, RS-485, DI/DO pin map & wire colors | Yes | Must match released PCB/harness revision |
| Mechanical Mounting & IP67 Sealing | Auto-Draft (Dimensions/IP) + Human MECH Notes | Bracket orientation, M4 torque, IP67 gland/gasket checks | Yes | Explicit orientation for GNSS/cellular antenna clearance |
| On-Premise / Field Commissioning | Auto-Draft (FW/Service Params) + Human Steps | SIM/eSIM check, power-up LED states, diagnostic port/API check | Yes | Includes expected LED blink & serial/cloud heartbeat verification |
| Safety, Exclusions & RMA Support | Auto-Draft (Protection + Service + Exclusions) | Fuse rating, reverse-polarity note, warranty, 7-step RMA contact | Yes | Lists explicit product exclusions and safety warnings |

## DEL-13 Project Financial Budget & P&L Analysis

Source tab: 13_Fin_Budget_PnL.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Quoted Commercial Revenue | Auto-Link (SAL Quote) | Unit price, NRE, Tooling revenue, currency | Yes | Restricted to FIN / SAL / ADMIN |
| Feasibility & Architecture Cost Estimate | Auto-Draft (HW_04 + Dept Estimates) | Engineering hours, Lab/Cert fees, Tooling CapEx, Consumables | Yes | Pinned baseline before project start |
| Actual Spend & Burn-Down | System Roll-Up (POs + Approved Expenses) | PO commitments, Vendor Invoices, Travel/Advance claims | Yes | Source example: 80% / 100%. Apply approved configured budget alerts. |
| Advance Pay Aging & Reconciliation | System Roll-Up (Finance Expense Log) | Unadjusted advance age and settlement ref. 15/30+ days is a source example. | Yes | Per Expenses Claim & Advance Pay template |
| Gross Margin % & Cost Variance | System Computed (Read-Only) | Quoted - Actuals, Variance vs Feasibility Estimate | Yes | Source examples: negative margin and &gt;10% BOM overrun. Apply approved configured limits. |

## DEL-14 3-Way Match AP & Payment Voucher

Source tab: 14_Fin_3Way_Match_AP.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| PO & GRN Reference Match | Auto-Link (PUR PO + STR GRN) | PO No, GRN No, Received Qty, Unit Price | Yes | Blocks settlement if GRN missing |
| Vendor Invoice & Tax Details | Native Upload + Human Verification | Invoice PDF, GSTIN, Invoice Qty/Total | Yes | Never fabricated; requires actual vendor invoice |
| Tolerance & Variance Check | System Computed | Use approved configured quantity and price tolerances. Source example: zero quantity variance. | Yes | Discrepancy puts invoice on HOLD |

## DEL-15 Commercial Quotation & Costing Input

Source tab: 15_Sales_Quote_Costing.

| Section / Field Name | Content Type | Data Source / Binding | Source requiredness | Source rule or note |
|---|---|---|---|---|
| Customer & Volume Tiers | Auto-Draft (CRS / 699-Param) | PoC / Pilot / SOP quantities, delivery schedule | Yes | Targets only until quote issued |
| BOM + NRE + Lab Cost Input | Auto-Draft (HW_06 BOM + Dept Estimates) | Unit BOM cost, tooling NRE, AIS-140/EMC lab fees | Yes | Internal cost sheet stays hidden from CLIENT |
| Commercial Terms & Margin | Human Entry (SAL / FIN) | Selling price, payment terms, validity, tax | Yes | No invented commercial offer or commitment |
