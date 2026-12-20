# New Hexa stage, owner and track reconciliation

This is a documentation match to the checked-in Web registry and the current Master Plan, Lifecycle Roadmap and ENGG Blueprint. Verify the published Settings revision for a particular organization or project before activation. The checked-in default owner is a department for routing; it grants no approval or access.

Sources: [base stage templates](https://github.com/narendok/ssm-new/blob/cae78537795ef1509a6733ef3b01d4fa00c01792/supabase/migrations/20261028120000_lifecycle_and_sample_pack_sync.sql), [additional stages](https://github.com/narendok/ssm-new/blob/cae78537795ef1509a6733ef3b01d4fa00c01792/supabase/migrations/20261107094957_complete_phase_stage_registry.sql), [company phase normalization](https://github.com/narendok/ssm-new/blob/cae78537795ef1509a6733ef3b01d4fa00c01792/supabase/migrations/20261112181809_normalize_catalogue_phases_to_tg_codes.sql), [Master settings](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates), [Lifecycle roadmap](Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md), [ENGG Blueprint](SSM_Unified_ENGG_Deliverables_Blueprint.md) and [deliverable alignment](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment).

Track key: HW = hardware only; FW = firmware only; SW = software only; HW+FW = new hardware and firmware; FW+SW = firmware and software on existing hardware; Full = hardware, firmware and software; Ready = ready-made deployment. Track membership selects candidates. Published Settings still control optional work, task prerequisites and deliverable applicability.

## Review summary

All 82 source rows have a checked-in registry match, including the identifier allocated to source row 77. Of these, 33 have no discrepancy flagged in this review and 49 carry an applicability, ownership, sequencing or naming note. Phase placement differs for 13 rows. A noted row is a review item, not permission to change the published registry.

- Feasibility and requirements: preserve the separate customer baseline lock and project-start decisions. Confirm whether HR coordinates the seed kickoff and closeout stages. Finance owns cost reconciliation and MECH owns mechanical design.
- Engineering deliverables: select by their content, revision and applicable approval. The shared HW numbering cannot equate fixture readiness with firmware release, bench validation with QA qualification, or fabrication files with dispatch and installation.
- Track dependencies: compare the prerequisite against the selected track and configured lifecycle. If a prerequisite is inapplicable, require an explicit approved resolution before advancing where the server contract requires it. Do not infer that the application already filters all such dependencies.

## Recommended configurable defaults

These are planning defaults for the next reviewed Settings revision. This document preserves the observed registry values in the comparison tables. Configure one accountable owner per stage, separate task owners and reviewers, and an explicit authorized approver where a gate requires one. The defaults reflect the Master Plan and ENGG responsibilities.

| Work | Default routing and approval |
|---|---|
| Kickoff, joint feasibility and closure (G0_01, G0_06, G9_06) | Project coordinator routes the work. Sales coordinates customer inputs, each assigned lead owns their feasibility decision, and the configured gate approver authorizes start or closure. HR/Operations may coordinate when assigned. |
| Mechanical feasibility and enclosure sizing (G0_03) | MECH owns design and fit decisions. MMF owns manufacturing feasibility and reviews process, tooling and capacity where applicable. A lead may assign both departments distinct tasks in the same stage. |
| Budget reconciliation (G9_02) | FIN owns cost and reconciliation. Sales supplies the approved quote baseline, Purchasing supplies commitments/receipt references, and the project coordinator collects context. |
| Production line audit and ramp-up (G8_02, G8_04) | EMF owns electronics line execution and production handoff. MMF owns its manufacturing work. QA reviews applicable evidence and disposition. HR may coordinate training. |
| Lessons learned and archival (G9_04, G9_05) | Project coordinator owns closure coordination. Each applicable artifact owner supplies its controlled revisions and owns its assigned follow-up. |
| Software rollout and monitoring (SW_11) | SW owns the release and rollout decision. SIT owns operational monitoring and incident intake where assigned. |
| Regulatory and qualification outputs (HW_27, HW_32, HW_37, G8_01) | QA owns applicable methods, qualification evidence and disposition. EHW supplies engineering and bench evidence. Certification and PPAP level follow approved project applicability. |

### Track prerequisites and evidence reuse

- Use the registry phase as the portal baseline for source phase differences. Maintain the signed PRS/DVP baseline and explicit project-start gate separately. A later stage can refine an existing controlled output without changing where its first draft belongs.
- Resolve each prerequisite using the project's published track and pinned Settings revision. An applicable predecessor must meet its required decision and evidence. For an inapplicable predecessor, require a documented exclusion or an approved substitute dependency before closing a gate that references it.
- Hardware-only pilot requires hardware and production evidence. Firmware validation is required when firmware is in scope or the approved baseline depends on an identified existing firmware revision. Software-only and ready-made tracks require their applicable release, deployment and acceptance evidence. Physical EOL, PPAP and manufacturing tasks apply only where the approved scope requires them.
- Reuse deliverables by exact controlled record and revision. Record variant, compatibility, applicability, evidence owner and any remaining gap. Route reuse to the responsible lead and required QA or gate approver. Create a revision or new output only for a documented delta. Preserve the original approval and evidence history.
- Resolve colliding hardware references by source namespace and deliverable meaning. Fixture readiness uses E3, test-mode firmware uses C5, bench validation supplies evidence to the applicable test record, and QA qualification uses D1. Dispatch and installation use their own outputs. Use the [deliverable ID alignment](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) to select the maintained record.
- Configure durations, sample sizes, tolerances and limits only from approved policy or project evidence. A workbook example remains a candidate until reviewed.

### Hardware SOP reference rule

The controlled Hardware SOP is the primary source for hardware work meaning, engineering evidence and technical handoff requirements. The ENGG Blueprint carries those requirements into the deliverable definitions. Master Plan and published Settings govern portal phases, routing, access and approvals. Use the SOP revision applicable to the project. The agreed Hardware Department SOP supplied for this planning review is the source for the mappings below. Record its controlled revision in project Settings when publishing the mapping.

| Hardware SOP reference | ENGG output | Same-number portal record |
|---|---|---|
| HW_03, Sales validation of the PRS | Main PRS revision and linked Sales validation evidence. Client sign-off and baseline lock retain their separate decisions. | HW_03 component feasibility and alternatives, ENGG B4. |
| HW_14, baselined DVP | ENGG D1, the controlled verification plan incorporating applicable DFMEA mitigations. Link the initial review draft and later refinements by revision. | HW_14 verification planning evidence. Keep the early review draft available before baseline lock. |
| HW_30, production build and inspection | ENGG E2/E4, traceable build and inspection evidence. The active outsourced PCBA route links supplier evidence and internal receipt and box-build checks. | HW_30 outsourced PCBA receipt and prototype box-build. In-house assembly requires explicit approved scope. |
| HW_05, key-part selection | B4 key-part analysis | HW_05 initial technical feasibility; the key-component work is recorded under portal HW_03. |
| HW_22, worst-case analysis | B10 WCCA | HW_22 board marking/fabrication prep. Attach WCCA evidence to the applicable stage by project configuration. |
| HW_26, stencil/panel package | B7 PCB release package | HW_26 prototype enclosure and kitting. |
| HW_29, test firmware | C5 test-mode firmware with C2 release details as applicable | HW_29 fixture readiness, E3. The fixture record references the compatible approved firmware revision when required. |
| HW_32, qualification report | D1 qualification evidence | HW_32 bench functional validation. QA reviews its applicability before using bench evidence for qualification. |
| HW_35, hardware release and handover | B8 release record and applicable E4/E7 handover evidence; E6 manual separately | HW_35 final fabrication and panel package, B7. |

Manage these mappings through [Portal Settings](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) using a reviewed revision. Store the source document and revision with each SOP clause or stage reference. Use the stable portal stage ID for workflow state and the correct ENGG deliverable ID for the output. This preserves traceability when the same number appears in more than one source.

## Source phase TG-0

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_0_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 2 / G0_01 | G0_01 Project Kickoff & Charter Lock | TG-0 | HR | HW, FW, SW, HW+FW, FW+SW, Full, Ready | HR seed is a coordinator default. Project start remains a separate authorized decision; HR does not inherit sign-off. |
| 3 / G0_02 | G0_02 Hardware Technical Feasibility & Preliminary Costing | TG-0 | EHW | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 4 / G0_03 | G0_03 Mechanical Feasibility & Enclosure Sizing | TG-0 | MMF | HW, HW+FW, Full | Planning default: MECH owns enclosure design and fit. MMF owns assigned manufacturing feasibility, tooling and capacity review. Configure the task split in the same stage. |
| 5 / G0_04 | G0_04 Firmware Architecture Feasibility & Resource Sizing | TG-0 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 6 / G0_05 | G0_05 Cloud & Software Architecture Sizing | TG-0 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 7 / G0_06 | G0_06 Joint Feasibility Review & Gate 0 Sign-Off | TG-0 | HR | HW, FW, SW, HW+FW, FW+SW, Full, Ready | Project coordinator collects feasibility inputs. Each applicable department lead owns its response, and the authorized gate approver records the joint decision. Determine required reviews from the opportunity scope, since the final track is selected at feasibility. Record reviewed exclusions for G0_02 through G0_05 where appropriate. A final track or earlier HR coordination cannot stand in for the gate approval. |

## Source phase TG-1

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_1_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 8 / HW_01 | HW_01 Hardware requirement capture | TG-1 | EHW | HW, HW+FW, Full | Link the canonical enquiry and source SOR to the single PRS; no duplicate intake document. |
| 9 / HW_02 | HW_02 Hardware PRS baseline | TG-1 | EHW | HW, HW+FW, Full | Company phase for stage evidence does not move the signed requirements baseline after project start. PRS is one revision-controlled output. |
| 10 / HW_03 | HW_03 Component feasibility and alternatives | TG-1 | EHW | HW, HW+FW, Full | New Hexa and registry correspond to key-part analysis (ENGG B4); the controlled SOP cites HW_05. Keep both namespaces. |
| 11 / HW_04 | HW_04 System architecture and power tree | TG-1 | EHW | HW, HW+FW, Full | ENGG B1/SAR is recorded after approved baseline and permitted project start. Early feasibility is provisional. |
| 12 / HW_05 | HW_05 Initial technical feasibility response | TG-1 | EHW | HW, HW+FW, Full | Seed is technical feasibility, New Hexa refers to cost/interface feasibility, and SOP cites key-part selection. This stage cannot require the later tentative BOM. |
| 13 / FW_01 | FW_01 Firmware feasibility and target sizing | TG-1 | FW | FW, HW+FW, FW+SW, Full | Technical feasibility and sizing, with EHW consulted on the applicable interface. No binding hardware selection on a reuse track. |
| 14 / FW_02 | FW_02 Firmware requirements and interface proposal | TG-1 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 15 / SW_01 | SW_01 Software feasibility and scope | TG-1 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 16 / SW_02 | SW_02 Software requirements and API contract | TG-1 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |

## Source phase TG-2

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_2_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 17 / HW_06 | HW_06 Evaluation setup or breadboard | TG-2 | EHW | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 18 / HW_07 | HW_07 Prototype component request | TG-4 | EHW | HW, HW+FW, Full | Sequencing conflict: TG-2 bench checks depend on prototype parts through HW_08. Plan the required prototype request in TG-2 when the PoC needs new parts. Keep the stage ID and review the phase change in Settings. |
| 19 / G2_01 | G2_01 Client PoC Demo & Sign-Off | TG-2 | EHW | HW, HW+FW, Full | PoC acceptance is distinct from PRS sign-off, project start and production release. Apply only where needed. |
| 20 / HW_08 | HW_08 Prototype procurement and acceptance references | TG-4 | PUR | HW, HW+FW, Full | Sequencing conflict: HW_12 in TG-2 depends on the accepted prototype parts. PUR should complete this evidence in TG-2 when required for the PoC. Where existing parts are reused, link approved inventory and acceptance evidence or record the reviewed dependency resolution. |
| 21 / HW_09 | HW_09 Pinout and draft hardware-firmware interface | TG-2 | EHW | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 22 / HW_10 | HW_10 Circuit calculations and simulation | TG-3 | EHW | HW, HW+FW, Full | Phase drift: source TG-2, registry TG-3. Use the published phase. |
| 23 / HW_11 | HW_11 Symbols footprints and native models | TG-3 | EHW | HW, HW+FW, Full | Phase drift: source TG-2, registry TG-3. Use the published phase. |
| 24 / HW_12 | HW_12 Concept peripheral and signal checks | TG-2 | EHW | HW, HW+FW, Full | Bench validation requires a ready evaluation setup and the applicable accepted prototype parts. Verify that HW_06 and HW_08 evidence can be completed before this TG-2 gate. Do not leave a required predecessor in a later phase. |
| 25 / HW_13 | HW_13 Design risk review | TG-3 | EHW | HW, HW+FW, Full | ENGG B5 DFMEA starts iteratively during concept work. Stage evidence can refine it. Phase drift: source TG-2, registry TG-3. Use the published phase. |
| 26 / HW_14 | HW_14 Verification planning | TG-3 | QA | HW, HW+FW, Full | DVP review draft precedes baseline lock. Later stage evidence is a review/update of the same plan; D1 test results require actual evidence. Phase drift: source TG-2, registry TG-3. Use the published phase. |
| 27 / HW_15 | HW_15 Schematic preparation | TG-3 | EHW | HW, HW+FW, Full | Phase drift: source TG-2, registry TG-3. Use the published phase. |
| 28 / HW_16 | HW_16 Schematic review | TG-3 | EHW | HW, HW+FW, Full | Phase drift: source TG-2, registry TG-3. Use the published phase. |
| 29 / FW_03 | FW_03 Firmware architecture | TG-2 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 30 / FW_04 | FW_04 Toolchain and evaluation environment | TG-2 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 31 / SW_03 | SW_03 Software architecture and access design | TG-2 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 32 / SW_04 | SW_04 Build environment and simulators | TG-2 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |

## Source phase TG-3

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_3_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 33 / HW_17 | HW_17 Mechanical interface and board outline | TG-3 | MECH | HW, HW+FW, Full | MECH owns design; MMF owns manufacturing work. Preserve the verified design/production split. |
| 34 / HW_18 | HW_18 Placement and floorplan | TG-3 | EHW | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 35 / HW_19 | HW_19 Tentative BOM and sourcing analysis | TG-3 | EHW | HW, HW+FW, Full | Registry has tentative BOM and sourcing; SOP references final BOM. Link ENGG B6 by revision. EHW prepares it and PUR owns the linked costing/sourcing task. No production release. |
| 36 / HW_20 | HW_20 Fit and thermal review | TG-3 | MECH | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 37 / HW_21 | HW_21 PCB stackup and routing | TG-3 | EHW | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 38 / HW_22 | HW_22 Board marking and fabrication preparation | TG-3 | EHW | HW, HW+FW, Full | New Hexa and seed describe board marking/panel work; ENGG cites HW_22 for WCCA. Keep ENGG B10 independent of this same-number alias. |
| 39 / HW_23 | HW_23 Layout and manufacturability review | TG-3 | EHW | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 40 / HW_24 | HW_24 Prototype fabrication package | TG-3 | EHW | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 41 / HW_25 | HW_25 Authorized supplier fabrication request | TG-4 | PUR | HW, HW+FW, Full | PUR owns supplier fabrication request. Fabrication remains supplier scope. Phase drift: source TG-3, registry TG-4. Use the published phase. |
| 42 / HW_26 | HW_26 Prototype enclosure and kitting | TG-4 | MMF | HW, HW+FW, Full | Registry/New Hexa describe prototype enclosure; ENGG B7 cites HW_26 for stencil/panel files. Phase drift: source TG-3, registry TG-4. Use the published phase. |
| 43 / FW_05 | FW_05 Core drivers and protocol implementation | TG-3 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 44 / FW_06 | FW_06 Application security update and power behaviour | TG-3 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 45 / FW_07 | FW_07 Code review and unit verification | TG-3 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 46 / SW_05 | SW_05 Feature implementation | TG-3 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 47 / SW_06 | SW_06 Access security and operations controls | TG-3 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 48 / SW_07 | SW_07 Automated tests and peer review | TG-3 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |

## Source phase TG-4

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_4_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 49 / HW_30 | HW_30 Outsourced PCBA receipt and prototype box-build | TG-4 | EMF | HW, HW+FW, Full | Registry limits this to outsourced PCBA receipt and box-build. New Hexa references prototype SMT/THT; no in-house SMT scope by default. |
| 50 / HW_31 | HW_31 Board bring-up | TG-4 | EHW | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 51 / FW_08 | FW_08 Target integration | TG-4 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 52 / HW_29 | HW_29 Production test fixture readiness | TG-4 | EMF | HW, HW+FW, Full | Registry/New Hexa describe fixture readiness (EMF, ENGG E3). SOP/ENGG uses HW_29 for test firmware (FW, C5). |
| 53 / FW_09 | FW_09 Production diagnostic support | TG-4 | FW | FW, HW+FW, FW+SW, Full | Production diagnostic work is applicable only when the configured firmware scope includes it. C5 controls content; EMF consumes the release. |
| 54 / SW_08 | SW_08 End-to-end integration | TG-4 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |

## Source phase TG-5

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_5_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 55 / HW_27 | HW_27 Applicable pre-compliance evidence | TG-5 | QA | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |
| 56 / FW_10 | FW_10 Recovery and persistence verification | TG-5 | FW | FW, HW+FW, FW+SW, Full | Registry match. Apply project-specific conditions. |
| 57 / FW_11 | FW_11 Firmware validation | TG-5 | FW | FW, HW+FW, FW+SW, Full | Soak duration and chamber conditions come from the approved project DVP, not the source title. |
| 58 / SW_09 | SW_09 Acceptance and security validation | TG-5 | SW | SW, FW+SW, Full | Acceptance and security validation remain scoped to approved criteria and evidence. |
| 59 / HW_28 | HW_28 Verified final hardware-firmware interface | TG-5 | EHW | HW, HW+FW, Full | Final HSI evidence can refine ENGG B2. Draft interface/HSI still precedes dependent firmware and test work. |
| 60 / HW_32 | HW_32 Bench functional validation | TG-5 | EHW | HW, HW+FW, Full | Registry EHW bench validation differs from the QA qualification report named in New Hexa/ENGG D1. EOL or bench results cannot stand in for qualification. |

## Source phase TG-6

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_6_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 61 / HW_33 | HW_33 Pilot or field evaluation | TG-6 | EHW | HW, HW+FW, Full | Registry field evaluation differs from ENGG/SOP firmware release references. Keep field E7 and firmware C2/C5 separate. |
| 62 / HW_37 | HW_37 Production handover readiness | TG-6 | EMF | HW, HW+FW, Full | Registry EMF production readiness differs from New Hexa QA regulatory certification, which uses ENGG D5/QA. The TG-6 registry stage requires the TG-7 production BOM and fabrication package (HW_34/HW_35). Schedule production handover readiness at or after those approvals in the published configuration. Keep QA certification separate. |
| 63 / FW_12 | FW_12 Controlled firmware release | TG-7 | FW | FW, HW+FW, FW+SW, Full | Keep controlled firmware release in TG-7. TG-6 may pin an approved field-trial build to its exact revision and permitted use. Trial acceptance does not authorize production deployment. Promote or supersede the trial build through C2 release controls after required reviews. Use C5 separately for diagnostic firmware. |
| 64 / FW_13 | FW_13 Field support and update monitoring | TG-6 | FW | FW, HW+FW, FW+SW, Full | TG-6 field diagnostics require the exact approved trial build and field evidence. The registry currently requires TG-7 production release (FW_12). Separate trial diagnostics from post-release monitoring in the published profile. Retain FW_12 for work requiring a production release. |
| 65 / SW_10 | SW_10 Controlled deployment | TG-6 | SW | SW, FW+SW, Full | Registry match. Apply project-specific conditions. |

## Source phase TG-7

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_7_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 66 / SW_11 | SW_11 Post-release monitoring | TG-7 | SIT | SW, FW+SW, Full | Seed SIT owns post-release monitoring. SW retains controlled rollout/release responsibility; confirm who owns rollout versus monitoring. |
| 67 / HW_34 | HW_34 Production BOM baseline | TG-7 | EHW | HW, HW+FW, Full | Registry production BOM baseline differs from ENGG/SOP unit test evidence. Keep ENGG B6 and E4 separate. |
| 68 / G7_01 | G7_01 Pre-Production Golden Firmware & FOTA Validation | TG-7 | FW | FW, HW+FW, FW+SW, Full | Pilot firmware validation needs applicable update scope and compatible product revision. |
| 69 / G7_02 | G7_02 Pilot Production Run & Work Instructions (SOP) Freeze | TG-7 | EMF | HW, HW+FW, Full | Confirmed planning rule: on hardware-only pilot, apply G7_01 when the approved baseline requires firmware and link evidence for the exact approved revision, including an existing firmware revision where reused. Otherwise record a reviewed Not Applicable decision for that prerequisite. Other pilot prerequisites and the outsourced PCBA rule still apply. Verify server behavior before activation. |
| 70 / G7_03 | G7_03 Safe Launch Quality Plan (SLQP) & Early Containment | TG-7 | QA | HW, FW, SW, HW+FW, FW+SW, Full, Ready | Apply the confirmed scope rule to safe-launch checks. QA reviews the applicable launch evidence for the track. Require bench and pilot production evidence where in scope. For software-only or ready-made projects without physical EOL scope, record the reviewed Not Applicable prerequisites and use the applicable release, delivery or acceptance evidence. |
| 71 / G7_04 | G7_04 Supplier Volume Readiness & Dual-Sourcing Freeze | TG-7 | PUR | HW, HW+FW, Full | Registry match. Apply project-specific conditions. |

## Source phase TG-8

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_8_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 72 / HW_35 | HW_35 Final fabrication and panel package | TG-7 | EHW | HW, HW+FW, Full | Registry fabrication package differs from ENGG/SOP dispatch and installation handover references. Keep ENGG B7, E4/E7 and E6 separate. Phase drift: source TG-8, registry TG-7. Use the published phase. |
| 73 / HW_36 | HW_36 Relevant design-change closure | TG-7 | EHW | HW, HW+FW, Full | Phase drift: source TG-8, registry TG-7. Use the published phase. |
| 74 / G8_01 | G8_01 PPAP Level 3 & PSW Submission | TG-8 | QA | HW, HW+FW, Full | PPAP level and required evidence come from customer/QA applicability; no universal Level 3 default. |
| 75 / G8_02 | G8_02 OEM Line Audit & Run-at-Rate Verification | TG-8 | HR | HW, HW+FW, Full | Planning default: EMF executes the electronics line audit and run-at-rate work; MMF owns applicable mechanical line work. QA owns evidence review and quality disposition. HR coordinates training when assigned. |
| 76 / G8_03 | G8_03 Golden Sample & Master Calibration Archive | TG-8 | QA | HW, HW+FW, Full | Apply the confirmed scope rule to golden sample and calibration evidence. QA reviews the sample and calibration revision when required by approved scope. Require a compatible approved firmware revision when that evidence depends on firmware. Otherwise record a reviewed Not Applicable decision for FW_12. |
| 77 / — | G8_04 Mass Production Handover & Ramp-Up | TG-8 | HR | HW, HW+FW, Full | Workbook row 77 has no stable ID. Checked-in registry allocates G8_04. HR default may coordinate training; EMF owns manufacturing handoff and QA disposition stays independent. |

## Source phase TG-9

[Source tasks and outputs](../Reference/01_Master_Architecture_and_Governance/Lifecycle_Source_Coverage/TG_9_New_Hexa_Source.md)

| Source row / code | Registry stage | Registry phase | Default owner | Seed tracks | Review note |
|---|---|---|---|---|---|
| 78 / G9_01 | G9_01 Project Wrap-up Checklist & Audit Readiness | TG-9 | QA | HW, FW, SW, HW+FW, FW+SW, Full, Ready | Confirmed planning rule: keep the authorized closure approval on every track and review the evidence required by its approved scope. Software-only uses approved release and acceptance evidence. Ready-made uses delivery and installation acceptance where applicable. For G8_04, SW_11 or FW_13 outside approved scope, record a reviewed Not Applicable decision with its reason. Apply the same rule to other closure evidence. Verify server behavior before activation. |
| 79 / G9_02 | G9_02 Final Budget Reconciliation & Cost Variance Analysis | TG-9 | HR | HW, FW, SW, HW+FW, FW+SW, Full, Ready | Planning default: FIN owns cost reconciliation, variance and approval routing. HR/Operations may coordinate the closure packet. Sales and Purchasing provide approved source records. |
| 80 / G9_03 | G9_03 Post-Launch Risk Scoring & Residual Risk Assessment | TG-9 | QA | HW, FW, SW, HW+FW, FW+SW, Full, Ready | Registry match. Apply project-specific conditions. |
| 81 / G9_04 | G9_04 Cross-Functional Retrospective & Lessons Learned | TG-9 | HR | HW, FW, SW, HW+FW, FW+SW, Full, Ready | HR seed may coordinate. Project lead and applicable department owners own F2 engineering lessons and actions. |
| 82 / G9_05 | G9_05 Design Artifact, Codebase & Test Jig Archival | TG-9 | EHW | HW, FW, SW, HW+FW, FW+SW, Full, Ready | EHW seed cannot cover SW/FW-only or catalog closure by itself. Use applicable artifact owner and released revisions. |
| 83 / G9_06 | G9_06 Executive Tollgate Review & Formal Project Closure | TG-9 | HR | HW, FW, SW, HW+FW, FW+SW, Full, Ready | HR seed may coordinate the dossier. Formal closure stays with authorized gate approver; production ramp-up is track-specific. |
