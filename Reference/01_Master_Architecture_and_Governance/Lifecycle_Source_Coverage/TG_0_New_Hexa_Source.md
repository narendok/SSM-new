# New Hexa source coverage for TG-0

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## G0_01 Project Kickoff & Charter Lock

Source row 2. Track: PM. Preparer: PM (Project Manager). Reviewer: CFT (Cross functional Team). Responsible: CFT (Cross functional Team). Consulted: EHW (Lead), FW (Lead), SW (Lead), MMF (Lead), QA (Dept specific), OPS/EMF (Lead), Service (Lead), HR (Lead). Accountable: CFT (Cross functional Team). Informed: Admin (Management).

**Source task candidates**

- Define business goals, scope baseline, and key project deliverables
- Identify core cross-track stakeholders and establish communication cadence
- Draft preliminary milestone timeline with lead-time risk buffers
- Lock project charter and obtain sponsor authorization
- Schedule and convene formal cross-functional kickoff meeting

**Source outputs**

- Approved Project Charter
- Preliminary Schedule & Milestone Baseline

## G0_02 Hardware Technical Feasibility & Preliminary Costing

Source row 3. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Lead). Consulted: SCM (Product Delivery), CFT (Cross functional Team). Accountable: EHW (Lead). Informed: Admin (Management).

**Source task candidates**

- Assess global silicon availability, allocation risks, and authorized distributor lead times
- Draft preliminary hardware architecture block diagram and functional partition
- Estimate initial BOM costing and target margin roll-up against project envelope
- Evaluate long-lead active and passive components in PartsBench
- Author, review, and baseline hardware feasibility technical report

**Source outputs**

- Hardware Technical Feasibility Report
- Preliminary BOM Cost Estimate

## G0_03 Mechanical Feasibility & Enclosure Sizing

Source row 4. Track: MMF. Preparer: MMF (Design Engg). Reviewer: MMF (Lead). Responsible: MMF (Lead). Consulted: EHW (Lead), CFT (Cross functional Team), SCM (Product Delivery). Accountable: MMF (Lead). Informed: Admin (Management).

**Source task candidates**

- Define preliminary physical space envelope, mounting geometry, and keep-out zones
- Evaluate environmental sealing, automotive IP67/IP68, and connector mating orientations
- Assess thermal dissipation constraints and preliminary airflow modeling
- Model initial 3D concept housing and validate connector accessibility
- Publish mechanical packaging feasibility assessment and risk log

**Source outputs**

- Mechanical Packaging Feasibility Note
- 3D Concept Space Envelope (.STEP)

## G0_04 Firmware Architecture Feasibility & Resource Sizing

Source row 5. Track: FW. Preparer: FW (Engineer). Reviewer: FW (Lead). Responsible: FW (Lead). Consulted: EHW (Lead), CFT (Cross functional Team). Accountable: FW (Lead). Informed: QA (dept specific).

**Source task candidates**

- Estimate Flash memory and static/dynamic RAM footprints with 30% expansion margin
- Evaluate RTOS multi-tasking versus bare-metal control options
- Analyze microcontroller peripheral interface bandwidth and DMA channel allocations
- Identify automotive cybersecurity, secure boot, and hardware cryptographic requirements
- Author and baseline firmware architectural feasibility technical note

**Source outputs**

- Firmware Architectural Feasibility Note
- MCU Memory & Peripheral Sizing Budget

## G0_05 Cloud & Software Architecture Sizing

Source row 6. Track: SW. Preparer: SW (Backend Engg). Reviewer: SW (Lead). Responsible: SW (Lead). Consulted: FW (Lead), CFT (Cross functional Team). Accountable: SW (Lead). Informed: Admin (Management).

**Source task candidates**

- Estimate telemetry data throughput, ingestion burst TPS, and time-series storage capacity
- Draft scalable backend microservices topology and database partitioning rules
- Select cloud infrastructure, MQTT/HTTPS broker endpoints, and serverless stack
- Assess REST/GraphQL API round-trip latency constraints (&lt;200ms target)
- Document cloud/software architecture feasibility specification

**Source outputs**

- Cloud & Software Feasibility Specification
- Telemetry Throughput & Storage Sizing Model

## G0_06 Joint Feasibility Review & Gate 0 Sign-Off

Source row 7. Track: PM. Preparer: PM (Project Manager). Reviewer: Admin (Management). Responsible: CFT (Cross functional Team). Consulted: EHW (Lead), FW (Lead), SW (Lead), MMF (Lead), SCM (Lead), QA (Dept specific), OPS/EMF (Lead), Service (Lead), HR (Lead). Accountable: CFT (Cross functional Team). Informed: Admin (Management).

**Source task candidates**

- Consolidate cross-functional feasibility reports (HW, FW, SW, MECH, PUR)
- Execute formal Contract Review Record (HLPL/F/MKT/01) with departmental sign-offs
- Benchmark preliminary development budget, CapEx tooling, and resource allocations
- Convene executive cross-track alignment and feasibility tollgate review
- Capture sign-off approvals and formally archive Gate 0 baseline

**Source outputs**

- Contract Review Record (HLPL/F/MKT/01)
- Consolidated Technical Feasibility Report
- Signed Gate 0 Tollgate Sign-Off Certificate
