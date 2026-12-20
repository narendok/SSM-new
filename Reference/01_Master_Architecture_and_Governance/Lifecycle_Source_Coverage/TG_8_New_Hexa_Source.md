# New Hexa source coverage for TG-8

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## HW_35 Final Production Gerber & Panel Release

Source row 72. Track: EHW. Preparer: EHW (Layout Engg). Reviewer: EHW (Lead). Responsible: EHW (Lead). Consulted: EXT (PCB Fab Vendor), EMF (Lead). Accountable: EHW (Lead). Informed: OPS (Lead).

**Source task candidates**

- Incorporate final design-for-manufacturing (DFM) adjustments and silkscreen polarity markers
- Design multi-up manufacturing production panel with breakaway v-score rails and tooling holes
- Re-generate and verify RS-274X Gerber layers, NC drill files, and IPC-D-356 netlists
- Confirm production solder paste stencil aperture ratios and SMT feeder coordinates
- Release formal SHA-256 verified production Gerber artwork package for series manufacturing

**Source outputs**

- Final Production Gerber & Drill Archive (HLPL-[PROJ]-EHW-GER-01)
- SMT Laser Stencil Aperture Specification Drawing

## HW_36 ECN / ECO Closure (HW_36A)

Source row 73. Track: EHW. Preparer: EHW (Lead). Reviewer: QA (Dept specific). Responsible: EHW (Lead). Consulted: QA (Dept specific), MMF (Lead). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Audit implementation status of all historical Engineering Change Notices (ECNs/ECOs)
- Archive superseded schematic drawings, board layouts, and obsolete parts lists
- Reconcile PLM, ERP, and PartsBench databases to reflect active component revisions
- Secure cross-functional closure sign-offs from Hardware, Firmware, and Quality leads
- Formally archive Engineering Change Order dossier and seal engineering revision history

**Source outputs**

- Closed Engineering Change Order (ECO) Register
- Archived Superseded Drawing Package & Revision History Log

## G8_01 PPAP Level 3 & PSW Submission

Source row 74. Track: QA. Preparer: QA (Dept specific). Reviewer: Admin (Management). Responsible: QA (Dept specific). Consulted: EHW (Lead), EMF (Lead), OPS (Lead), SCM (Lead). Accountable: QA (Dept specific). Informed: Admin (Management).

**Source task candidates**

- Compile all 18 mandatory AIAG/IATF PPAP elements including design records, DFMEA, and PFMEA
- Consolidate dimensional inspection reports, material test results (MTR), and certified lab logs
- Execute Measurement Systems Analysis (MSA-SSM-01) and initial Process Capability (Cpk/Ppk per SSM/SPC/01)
- Verify Production Control Plan (HLPL-Project_Code-CP-01) and Process Flow Diagram (PFD-01)
- Execute Part Submission Warrant (PSW) and submit PPAP Level 3 package to OEM for formal approval

**Source outputs**

- Production Part Approval Process (PPAP) Level 3 Dossier (F-PUR-15)
- Part Submission Warrant (PSW) Signed by Quality Head
- Dimensional Inspection Results & Material Test Reports (MTR)
- Production Control Plan (HLPL-[PROJ]-CP-01)

## G8_02 OEM Line Audit & Run-at-Rate Verification

Source row 75. Track: OPS. Preparer: OPS (Lead). Reviewer: CFT (Cross functional Team). Responsible: OPS (Lead). Consulted: EMF (Lead), QA (Dept specific), SCM (Lead). Accountable: OPS (Lead). Informed: Admin (Management).

**Source task candidates**

- Execute continuous multi-hour production Run-at-Rate verification on EMS SMT and assembly lines
- Measure Overall Equipment Effectiveness (OEE), line takt time, scrap rates, and first-pass yield
- Host and facilitate on-site OEM client quality system and manufacturing process line audit
- Close all audit observations, implement line-balancing optimizations, and eliminate bottlenecks
- Issue validated Run-at-Rate capacity report and formal line qualification certificate (HLPL-OPS-RAR-01)

**Source outputs**

- OEM Plant Process Audit Scorecard
- Run-at-Rate Capacity Demonstration Report (Takt Time Verification)

## G8_03 Golden Sample & Master Calibration Archive

Source row 76. Track: QA. Preparer: QA (Dept specific). Reviewer: OPS (Lead). Responsible: QA (Dept specific). Consulted: EHW (Lead), OPS (Test Lead), EMF (Lead). Accountable: QA (Dept specific). Informed: Admin (Management).

**Source task candidates**

- Select and inspect golden boundary sample units representing dimensional and electrical limits
- Perform high-precision master calibration using accredited laboratory reference standards
- Affix tamper-evident serial labels, calibration tags, and security seals to master golden units
- Formulate routine calibration interval schedules and maintenance SOPs for factory test fixtures
- Deposit master golden units and verified calibration logs into secure QA audit archive

**Source outputs**

- Master Golden Sample Inspection Record & Boundary Units
- NABL-Traceable Calibration Certificates & Test Jig Log

## — Mass Production Handover & Ramp-Up

Source row 77. Track: OPS. Preparer: OPS (Lead). Reviewer: EMF (Lead). Responsible: OPS (Lead). Consulted: EMF (Lead), SCM (Lead). Accountable: OPS (Lead). Informed: Admin (Management).

**Source task candidates**

- Train EMS manufacturing supervisors, SMT operators, and QA personnel on frozen SOPs
- Hand over calibrated production fixtures, automated EOL testing jigs, and diagnostic tools
- Establish incoming, in-process, and outgoing quality monitoring dashboards and rejection thresholds
- Monitor initial series production batch yield and track process stability indices (Cp/Cpk)
- Execute formal manufacturing ramp-up sign-off and transfer operational ownership to plant team

**Source outputs**

- Manufacturing Operations Handover Certificate
- Series Production Yield & Process Capability Dashboard (Cp/Cpk)
