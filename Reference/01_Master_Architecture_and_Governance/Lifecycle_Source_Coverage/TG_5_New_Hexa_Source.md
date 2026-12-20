# New Hexa source coverage for TG-5

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## HW_27 EMC/EMI & ESD Pre-Compliance Testing

Source row 55. Track: QA. Preparer: QA (Dept specific). Reviewer: EHW (Lead). Responsible: QA (Dept specific). Consulted: EHW (Lead). Accountable: QA (Dept specific). Informed: CFT (Cross functional Team).

**Source task candidates**

- Perform radiated and conducted emissions baseline scans in pre-compliance anechoic chamber
- Execute electrostatic discharge (ESD) contact (±4kV/±8kV) and air discharge immunity checks
- Test ISO 7637-2 electrical transient conducted pulse immunity (Pulses 1, 2a, 3a, 3b, 5b)
- Identify electromagnetic noise emissions, harmonic spikes, and grounding layout resonances
- Document chamber scan observations and issue formal pre-compliance report (AIS-004 Part 3)

**Source outputs**

- Radiated & Conducted Emissions Laboratory Scan Report
- ESD Immunity & ISO 7637-2 Transient Pulse Test Sheet

## FW_10 Offline Buffering & Reconnection Stress

Source row 56. Track: FW. Preparer: FW (Engineer). Reviewer: QA (Validation Engg). Responsible: FW (Engineer). Consulted: QA (Validation Engg), SW (Lead). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Simulate harsh cellular and wireless dropouts by severing network connectivity
- Verify circular SPI flash memory ring buffering and FIFO record storage without data loss
- Stress-test high-volume burst telemetry packet uploads upon cellular re-connection
- Validate data integrity, packet sequence numbers, and corruption recovery algorithms
- Publish offline storage and network reconnection stress resilience test report

**Source outputs**

- Flash Memory Ring-Buffer Endurance Test Report
- Cellular Drop & Network Reconnection Stress Log

## FW_11 72-Hour Soak & Thermal Chamber Test

Source row 57. Track: QA. Preparer: QA (Validation Engg). Reviewer: QA (Dept specific). Responsible: QA (Validation Engg). Consulted: FW (Lead), MMF (Lead). Accountable: QA (Dept specific). Informed: CFT (Cross functional Team).

**Source task candidates**

- Place prototype hardware units in environmental thermal chamber cycling -40°C to +85°C
- Run continuous full-load operating firmware stress testing across high and low temperature limits
- Monitor internal CPU temperature telemetry, dynamic RAM leakage, and watchdog resets
- Inspect physical units post-exposure for thermal stress, casing warping, or connector fatigue
- Sign off 72-hour environmental soak test log with zero unhandled system resets

**Source outputs**

- 72-Hour Continuous Thermal Soak Test Log (-40°C to +85°C)
- System Stability & Zero-Watchdog Reset Verification Sheet

## SW_09 Staging Security UAT & Pen Testing

Source row 58. Track: SW. Preparer: QA (Compliance Lead). Reviewer: SW (Lead). Responsible: QA (Compliance Lead). Consulted: SW (Lead), EXT (Cert Agency). Accountable: QA (Dept specific). Informed: CFT (Cross functional Team).

**Source task candidates**

- Conduct automated dynamic vulnerability scanning and external network penetration testing
- Audit REST and GraphQL API endpoints against OWASP Top 10 security vulnerabilities
- Validate TLS mutual authentication, SSL certificate pinning, and end-to-end payload encryption
- Test tenant authorization boundaries, role escalation defenses, and SQL injection protections
- Publish security audit report and secure client user acceptance testing (UAT) sign-off

**Source outputs**

- OWASP Top 10 Penetration Testing & Vulnerability Audit
- Client User Acceptance Testing (UAT) Sign-Off

## HW_28 Final HSI Freeze & ECN Check

Source row 59. Track: EHW. Preparer: EHW (Lead). Reviewer: FW (Lead). Responsible: EHW (Lead). Consulted: FW (Lead). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Audit all hardware-software interface signals, interrupt lines, and pin multiplexing mappings
- Cross-verify schematic modifications against PCB layout routing and netlist revisions
- Review open Engineering Change Notices (ECNs) and confirm pin functions and register maps
- Execute joint HW-FW regression check validating all peripheral register configurations
- Freeze final Hardware-Software Interface specification and sign off ECN audit check

**Source outputs**

- Final Frozen Hardware-Software Interface (HLPL-[PROJ]-FW-HSI-01)
- Closed Pre-Compliance ECN Delta Resolution Memo

## HW_32 Design Verification Report (DVR)

Source row 60. Track: QA. Preparer: QA (Dept specific). Reviewer: CFT (Cross functional Team). Responsible: QA (Dept specific). Consulted: EHW (Engineer), FW (Engineer). Accountable: QA (Dept specific). Informed: CFT (Cross functional Team).

**Source task candidates**

- Consolidate empirical test data across all electrical, mechanical, environmental, and EMC test cases
- Verify full compliance against quantitative pass/fail criteria defined in baseline DVP suite
- Document root-cause analysis (RCA) and corrective actions for any prototype non-conformances
- Present comprehensive verification findings to cross-functional engineering leadership
- Secure formal Design Verification Report (DVR) closure sign-off (SSM-DVR-EHW-001)

**Source outputs**

- Consolidated Design Verification Report (HLPL-[PROJ]-QA-DVR-01)
- DVP Closure & Engineering Sign-Off Sheet
