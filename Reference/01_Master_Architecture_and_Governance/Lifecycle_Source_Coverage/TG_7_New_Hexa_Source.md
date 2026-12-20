# New Hexa source coverage for TG-7

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## SW_11 Staged Canary OTA Rollout & SLA Mon.

Source row 66. Track: SW. Preparer: SW (Lead). Reviewer: Admin (Management). Responsible: SW (Lead). Consulted: OPS (Lead), Admin (Management). Accountable: SW (Lead). Informed: Admin (Management).

**Source task candidates**

- Create canary device group and deploy production firmware to 5% pilot vehicle fleet
- Monitor cloud ingestion error rates, device reboot telemetry, and packet latency for 48 hours
- Progressively expand rollout stages to 25%, 50%, and 100% of the active fleet
- Verify automated rollback triggers if telemetry failure rates exceed established SLA thresholds
- Confirm successful fleet-wide firmware update completion with zero system downtime

**Source outputs**

- Staged Canary OTA Rollout Schedule (1% -&gt; 10% -&gt; 100%)
- Server SLA & 99.9% Cloud Uptime Monitoring Dashboard

## HW_34 Production BOM Freeze

Source row 67. Track: EHW. Preparer: EHW (Lead). Reviewer: SCM (Lead). Responsible: EHW (Lead). Consulted: SCM (Product Delivery), OPS (Lead). Accountable: CFT (Cross functional Team). Informed: Admin (Management).

**Source task candidates**

- Finalize manufacturer part numbers (MPNs), packaging reels, and qualified alternate sources
- Incorporate negotiated tier-1 component cost reductions and verify supplier payment terms
- Audit bill of materials against Approved Supplier List (ASL) and component lifecycle databases
- Confirm volume lead times, minimum order quantities (MOQ), and factory buffer inventory
- Lock and publish formal Production BOM Rev 1.0 (HLPL-[PROJ]-EHW-BOM-01) for ERP MRP release

**Source outputs**

- Final Production Bill of Materials (HLPL-[PROJ]-EHW-BOM-01)
- SCM Approved Supplier List (ASL) 100% Compliance Audit

## G7_01 Pre-Production Golden Firmware & FOTA Validation

Source row 68. Track: FW. Preparer: FW (Engineer). Reviewer: FW (Lead). Responsible: FW (Lead). Consulted: SW (Lead), OPS (Test Lead), QA (Dept specific). Accountable: FW (Lead). Informed: Admin (Management).

**Source task candidates**

- Verify secondary bootloader cryptographic lock, key revocation, and dual-bank partition integrity
- Execute automated FOTA delta update cycles across pre-production pilot test units
- Validate fail-safe automatic fallback to previous firmware upon simulated power disruption during OTA
- Benchmark device sleep current, active processing draw, and cellular wake-up profiles
- Formally approve and archive pre-production golden firmware verification dossier (SSM-FW-REL-01)

**Source outputs**

- Golden Sample Firmware Flashing Verification Certificate
- Over-The-Air (FOTA) Automated Rollback Stress Log

## G7_02 Pilot Production Run & Work Instructions (SOP) Freeze

Source row 69. Track: EMF. Preparer: EMF (Production Team). Reviewer: OPS (Lead). Responsible: EMF (Production Team). Consulted: EHW (Lead), MMF (Lead), QA (Dept specific). Accountable: OPS (Lead). Informed: Admin (Management).

**Source task candidates**

- Execute pre-production pilot manufacturing run (50–100 units) on automated SMT and assembly line
- Validate line assembly cycle times, tooling ergonomic clearance, and fixture repeatability
- Finalize and freeze Standard Operating Procedures (SOPs), Work Instructions, and Visual Aids
- Conduct preliminary line yield analysis, First Pass Yield (FPY), and solder defect categorization
- Release frozen manufacturing work instructions (HLPL-SOP-01 / SSM/BCU/WI/04) to production floor

**Source outputs**

- Pilot Production Run Yield & Scrap Report
- Standard Operating Procedures & Station Work Instructions (BCU WI)
- SMT Reflow Profile & Process Control Sheet

## G7_03 Safe Launch Quality Plan (SLQP) & Early Containment

Source row 70. Track: QA. Preparer: QA (Dept specific). Reviewer: Admin (Management). Responsible: QA (Dept specific). Consulted: EMF (Lead), OPS (Lead), EHW (Lead). Accountable: QA (Dept specific). Informed: Admin (Management).

**Source task candidates**

- Establish 100% redundant quality firewall inspection stations at end-of-line before packaging
- Define tightened sampling plans, visual inspection criteria, and defect containment thresholds
- Set up pre-production out-of-box audit (OBA) checklists and daily audit registers
- Implement daily scrap and defect review meetings with immediate fast-response containment
- Baseline Safe Launch Quality Plan (HLPL-QA-SLP-01) and issue firewall inspection protocol

**Source outputs**

- Safe Launch Quality Plan (SLQP) & Containment Firewall
- 100% Redundant Gate Inspection Log

## G7_04 Supplier Volume Readiness & Dual-Sourcing Freeze

Source row 71. Track: SCM. Preparer: SCM (Product Delivery). Reviewer: SCM (Lead). Responsible: SCM (Product Delivery). Consulted: EHW (Lead), OPS (Lead), QA (Dept specific). Accountable: SCM (Lead). Informed: Admin (Management).

**Source task candidates**

- Audit Approved Vendor List (AVL) component production capacity against OEM annual forecast
- Establish qualified secondary sources for all single-sourced active ICs and critical passives
- Execute supplier buffer stock, consignment inventory, and min-max replenishment agreements
- Verify manufacturer part number (MPN) revision consistency between engineering BOM and ERP
- Release formal supplier volume readiness and dual-sourcing sign-off dossier (HLPL-SCM-REL-01)

**Source outputs**

- Supplier Capacity Gap Assessment Report (F-PUR-16)
- Dual-Source Qualified Component Register (PartsBench)
