# New Hexa source coverage for TG-4

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## HW_30 Prototype SMT & THT Assembly

Source row 49. Track: EMF. Preparer: EMF (Production Team). Reviewer: OPS (Lead). Responsible: EMF (Production Team). Consulted: EHW (Engineer). Accountable: OPS (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Verify stencil solder paste printing, thickness, and alignment on automatic SMT line
- Execute high-speed pick-and-place surface-mount component placement and multi-zone reflow
- Hand-solder through-hole connectors and terminals per IPC-A-610 Class 3 workmanship
- Perform 100% 3D Automated Optical Inspection (AOI) and x-ray solder joint verification
- Deliver serialized prototype PCBAs with formal visual/AOI inspection report (SSM/QA/07)

**Source outputs**

- SMT Reflow Thermal Profiling & Inspection Sheet
- Assembled Prototype PCBA Lots (A-Samples)

## HW_31 Initial Hardware Bring-Up & Smoke Test

Source row 50. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Engineer). Consulted: FW (Engineer). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Perform cold digital multimeter impedance checks across all power rails to detect shorts
- Power on board with current-limited DC bench power supply and verify nominal rail voltages (3.3V, 5V)
- Measure quiescent and standby power supply currents against design budget targets
- Probe primary and secondary crystal oscillators for stable oscillation frequency and amplitude
- Verify JTAG/SWD debugger connectivity and sign off initial bring-up smoke test (HW_31)

**Source outputs**

- Power-On Smoke Test & Rail Voltage Measurement Log
- Hardware Clock & Reset Validation Report

## FW_08 Target PCB Firmware Bring-Up

Source row 51. Track: FW. Preparer: FW (Engineer). Reviewer: FW (Lead). Responsible: FW (Engineer). Consulted: EHW (Engineer). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Connect hardware debugger to target PCBA and flash primary bootloader image
- Program diagnostic firmware to validate MCU internal clocks, PLL, and GPIO operations
- Verify peripheral communication over I2C, SPI, UART, and CAN transceivers with sensors
- Benchmark ADC acquisition accuracy, voltage scaling factors, and noise floors
- Confirm stable target board operation and baseline peripheral bring-up log

**Source outputs**

- Target Board Diagnostic Firmware Validation Log
- ADC Sensor Calibration & Bus Timing Verification Sheet

## HW_29 Automated EOL Test Jig & Fixture

Source row 52. Track: OPS. Preparer: OPS (Test Engg). Reviewer: OPS (Test Lead). Responsible: OPS (Test Engg). Consulted: EHW (Lead), FW (Lead). Accountable: OPS (Test Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Design bed-of-nails pogo-pin test fixture PCB and mechanical clamping mechanism
- Wire programmable DC supplies, load relays, CAN transceivers, and digital measuring meters
- Calibrate voltage and frequency measurement probes against certified laboratory standards
- Develop automated test sequencing scripts executing functional parametric checks
- Validate test jig repeatability and release calibrated EOL test fixture (HLPL-JIG-01)

**Source outputs**

- Automated Bed-of-Nails Test Fixture PCB & Wiring Drawing
- EOL Calibration Log & IMTE Traceability Certificate
- Test Executive Software Suite & UI Setup

## FW_09 Diagnostic Test Firmware for EOL Jig

Source row 53. Track: FW. Preparer: FW (Engineer). Reviewer: FW (Lead). Responsible: FW (Engineer). Consulted: OPS (Test Engg). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Develop high-speed self-test diagnostic firmware image for automated manufacturing jig
- Implement automated serial command-response interface and parametric test routines
- Integrate loopback tests for CAN FD, UART, external SPI flash, and digital I/O channels
- Optimize test execution timing to achieve target cycle time (&lt;180 seconds per unit)
- Freeze and release verified diagnostic self-test firmware binary to manufacturing team

**Source outputs**

- Automated Diagnostic Test Firmware Binary (.hex/.bin)

## SW_08 End-to-End Loopback Validation

Source row 54. Track: SW. Preparer: SW (Lead). Reviewer: QA (Validation Engg). Responsible: SW (Lead). Consulted: FW (Lead), QA (Validation Engg). Accountable: QA (Dept specific). Informed: CFT (Cross functional Team).

**Source task candidates**

- Transmit live encrypted binary/JSON telemetry packets from target prototype board to cloud
- Verify packet ingestion, schema parsing, and database persistence on backend microservices
- Validate OEM web portal live telemetry rendering, alert triggers, and map geofencing
- Execute bidirectional remote cloud commands (e.g., config update, relay toggle) to device
- Confirm round-trip latency meets SLA (&lt;200ms) and sign off E2E loopback integration

**Source outputs**

- Hardware-to-Cloud Live Telemetry Ingestion Log
- Remote Actuator Command Execution Latency Report (&lt;200ms)
