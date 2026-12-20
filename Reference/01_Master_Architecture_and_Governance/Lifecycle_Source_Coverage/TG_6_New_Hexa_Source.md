# New Hexa source coverage for TG-6

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## HW_33 Client Field Trial & Fitment Support

Source row 61. Track: QA. Preparer: QA (Field QA / FAE). Reviewer: CFT (Cross functional Team). Responsible: QA (Field QA / FAE). Consulted: EHW (Lead), MMF (Lead). Accountable: CFT (Cross functional Team). Informed: EXT (Client).

**Source task candidates**

- Install prototype units into customer pilot vehicles/machinery and assemble mating harnesses
- Provide on-site engineering fitment, vibration damping, and electrical grounding verification
- Monitor daily operational vehicle telemetry logs, bus error counts, and live GPS tracking
- Gather client field driver feedback, operational logs, and field anomaly reports
- Obtain formal OEM customer pilot field trial evaluation and sign-off certificate

**Source outputs**

- Client Vehicle Fitment & Harness Installation Report
- Pilot Fleet Real-World Operating Log

## HW_37 Regulatory TAC Certification (ARAI/CE)

Source row 62. Track: QA. Preparer: QA (Compliance Lead). Reviewer: Admin (Management). Responsible: QA (Compliance Lead). Consulted: EHW (Lead), EXT (Cert Agency). Accountable: CFT (Cross functional Team). Informed: Admin (Management).

**Source task candidates**

- Submit formal Technical Construction File and test samples to accredited testing agency (ARAI/ICAT)
- Coordinate and witness formal homologation testing across environmental, electrical, and RF suites
- Provide real-time engineering diagnostics and firmware support during formal compliance scans
- Address test laboratory compliance observations and verify technical parameter reports
- Obtain official signed Type Approval Certificate (TAC / AIS-140 / CE / WPC) from certifying body

**Source outputs**

- Official AIS-140 / ARAI / ICAT Type Approval Certificate (TAC)
- Homologation Test Reports & Regulatory Compliance Dossier

## FW_12 Production Firmware Binary Freeze

Source row 63. Track: FW. Preparer: FW (Lead). Reviewer: QA (Dept specific). Responsible: FW (Lead). Consulted: QA (Dept specific), OPS (Lead). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Tag and lock release commit branch in version control repository with immutable commit hash
- Compile golden production firmware binary (.hex/.bin) with optimization flags enabled
- Calculate cryptographic SHA-256 checksum hash and verify binary integrity against build server
- Archive signed production binary in secure software artifact repository and cloud drive
- Distribute frozen binary checksum to manufacturing EOL testing jigs and OTA campaign manager

**Source outputs**

- Signed Production Firmware Binary (.bin / .hex)
- SHA-256 Checksum Certificate & Release Notes

## FW_13 Field Telemetry Diagnostics & Crash Logs

Source row 64. Track: FW. Preparer: FW (Lead). Reviewer: SW (Lead). Responsible: FW (Lead). Consulted: SW (Lead), OPS (Lead). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Configure device-side crash dump logger and non-volatile fault trace recording algorithms
- Establish cloud ingestion pipelines for automated vehicle diagnostic and exception telemetry
- Set up automated real-time alert triggers for critical voltage drops, reboot loops, and bus failures
- Validate incoming field fleet telemetry data integrity and signal decoding on live dashboard
- Maintain 99.9% telemetry platform uptime and confirm active field health monitoring

**Source outputs**

- Production Telemetry Diagnostic Dashboard
- Automated Crash Dump & Exception Monitoring Log

## SW_10 Production Cloud Deploy & IMEI Setup

Source row 65. Track: SW. Preparer: SW (DevOps Engg). Reviewer: SW (Lead). Responsible: SW (DevOps Engg). Consulted: OPS (Lead), Admin (Management). Accountable: SW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Provision scalable multi-region production cloud infrastructure, load balancers, and brokers
- Configure high-availability database clusters, read-replicas, and automated backup routines
- Whitelist manufactured device identifiers and cryptographic security key registries
- Deploy SSL/TLS security certificates, domain routing, and CDN caching layers
- Bring production cloud servers live and synchronize with automated EOL factory jig database

**Source outputs**

- Multi-Region Production Cloud Deployment Record
- Factory EOL Serialized IMEI/MAC Registry Ingestion Setup
