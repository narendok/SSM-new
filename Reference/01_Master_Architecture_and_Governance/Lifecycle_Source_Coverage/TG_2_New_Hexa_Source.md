# New Hexa source coverage for TG-2

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## HW_06 PoC Breadboard / Eval-Kit Setup

Source row 17. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Engineer). Consulted: FW (Team). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Procure microcontroller evaluation kits, development breakout boards, and transceiver modules
- Wire breadboard wiring harness and connect prototype sensors and communication buses
- Execute benchtop proof-of-concept functional sanity tests across peripheral channels
- Validate basic signal acquisition and command response timings on logic analyzer
- Archive functional PoC bring-up test log and demonstration data

**Source outputs**

- Bench PoC Hardware Setup & Bring-Up Log

## HW_07 Sample Component Requisition

Source row 18. Track: EHW. Preparer: EHW (Engineer). Reviewer: SCM (Lead). Responsible: EHW (Engineer). Consulted: SCM (Sourcing Engg). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Compile prototype engineering sample bill of materials with manufacturer part numbers (MPNs)
- Identify component lead times, stock availability, and authorized franchised distributors
- Submit purchase requisition requests (HLPL/PRD/F-PUR-01) in PartsBench
- Track sample purchase orders, vendor acknowledgments, and shipment ETDs
- Document approved engineering sample part numbers and incoming lot tracking IDs

**Source outputs**

- Prototype Component Purchase Requisition (PartsBench Indent)

## G2_01 Client PoC Demo & Sign-Off

Source row 19. Track: EHW. Preparer: EHW (Lead). Reviewer: CFT (Cross functional Team). Responsible: EHW (Lead). Consulted: FW (Lead), SW (Lead), MMF (Lead), SCM (Lead). Accountable: EHW (Lead). Informed: EXT (Client).

**Source task candidates**

- Prepare benchtop PoC demonstration setup, automated test script, and monitoring dashboard
- Execute live functional validation of sensor data acquisition, bus messaging, and telemetry
- Demonstrate core firmware execution and cloud dashboard real-time integration to OEM client
- Capture client technical feedback, action items, and preliminary architecture approval
- Formally sign and archive Gate 2 Client PoC Demonstration Certificate (G2-SIGN-01)

**Source outputs**

- Live PoC Functional Demo Log
- Signed Client PoC Acceptance Certificate

## HW_08 Sample Procurement & IQC

Source row 20. Track: SCM. Preparer: SCM (Product Delivery). Reviewer: QA (Dept specific). Responsible: SCM (Product Delivery). Consulted: EHW (Engineer), QA (Validation Engg). Accountable: SCM (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Issue sample purchase orders to authorized franchised distributors and direct manufacturers
- Receive prototype component shipments and verify packaging condition and manufacturer labels
- Perform Incoming Quality Check (IQC) inspection per sampling plan (SSM/QC/IQC/01)
- Verify package dimensions, pin counts, pin-1 markings, date codes, and authenticity
- Release IQC-approved components to R&D lab inventory and update stock records

**Source outputs**

- Sample Purchase Orders (POs)
- Incoming Quality Check (IQC) Inspection Reports

## HW_09 Pinout Allocation & Harness/Cable Specifications Lock

Source row 21. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Engineer). Consulted: FW (Team), MMF (Lead). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Assign connector pin numbers, signal return paths, and dedicated shielding lines
- Specify wire gauges, insulation ratings, crimp terminal part numbers, and connector backshells
- Model 3D wiring harness strain reliefs, branch breakouts, and minimum bend radii
- Validate mating connector keying, latching mechanisms, and retention force with enclosure
- Lock harness specification v2.0 and release manufacturing wiring schedule

**Source outputs**

- Pinout Allocation & Connector Assignment Table
- Wiring Harness Specification & Pinout Schedule

## HW_10 Circuit Calculation & Simulation

Source row 22. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Engineer). Consulted: EXT (Component FAE). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Perform analog front-end filter, divider tolerance, and ADC impedance calculations
- Run SPICE simulations on power switching nodes, ripple voltages, and inductor saturation
- Analyze ISO 7637-2 pulse immunity, TVS clamp voltage, and reverse-polarity MOSFET protection
- Model worst-case component parameter tolerances, thermal dissipation, and derating margins
- Author and baseline circuit calculation and simulation verification report (SSM-SIM-EHW-01)

**Source outputs**

- Analog & Filter Calculation Sheets
- SPICE Simulation & Transient Protection Report (ISO 7637-2)

## HW_11 Footprint & Symbol Library Creation

Source row 23. Track: EHW. Preparer: EHW (CAD Engg). Reviewer: EHW (Lead). Responsible: EHW (CAD Engg). Consulted: EHW (Engineer), EXT (PCB Fab Vendor). Accountable: EHW (Lead). Informed: —.

**Source task candidates**

- Create schematic symbols following company standards and functional pin groupings
- Generate PCB land patterns/footprints per component datasheets and IPC-7351 nominal rules
- Attach and align exact 3D STEP solid models to every ECAD component footprint
- Perform rigorous two-person peer library audit checking pin assignments and thermal pads
- Check in and release verified ECAD symbol and footprint library to design vault

**Source outputs**

- Verified ECAD Schematic Symbols & IPC-7351 Land Patterns

## HW_12 PoC Bench Signal Validation

Source row 24. Track: EHW. Preparer: EHW (Engineer). Reviewer: QA (Validation Engg). Responsible: EHW (Engineer). Consulted: FW (Team), QA (Validation Engg). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Probe critical system clocks, crystal oscillators, and high-speed communication buses
- Capture I2C, SPI, and CAN transceiver rise/fall times, bus voltages, and signal reflections
- Measure power-on rail sequencing, slew rates, and voltage overshoot/undershoot margins
- Validate ADC analog signal integrity, noise floors, and ground bounce under dynamic load
- Archive digital storage oscilloscope (DSO) waveforms and signal integrity test log

**Source outputs**

- Bench Signal Integrity & Bus Timing Oscilloscope Plots
- Power Rail Turn-On Sequencing Measurement Report

## HW_13 Hardware DFMEA

Source row 25. Track: EHW. Preparer: EHW (Lead). Reviewer: QA (Dept specific). Responsible: EHW (Lead). Consulted: QA (Dept specific), FW (Team), QA (Validation Engg). Accountable: QA (Dept specific). Informed: CFT (Cross functional Team).

**Source task candidates**

- Identify potential hardware failure modes across all functional circuit blocks
- Assign Severity (S), Occurrence (O), and Detection (D) ranking scores per standard criteria
- Calculate Risk Priority Numbers (RPN) and isolate high-risk component/circuit vulnerabilities
- Formulate design mitigation actions (over-voltage protection, thermal copper, derating)
- Secure cross-functional approvals and finalize Hardware DFMEA sign-off matrix

**Source outputs**

- Hardware DFMEA Register with RPN Scoring (HLPL-[PROJ]-EHW-DFMEA-01)

## HW_14 Design Verification Plan (DVP)

Source row 26. Track: QA. Preparer: QA (Dept specific). Reviewer: EHW (Lead). Responsible: QA (Dept specific). Consulted: EHW (Lead), FW (Lead). Accountable: QA (Dept specific). Informed: CFT (Cross functional Team).

**Source task candidates**

- Map system and customer requirements to specific DVP verification test cases
- Specify environmental (thermal/humidity), mechanical (vibration/shock), and electrical setups
- Define quantitative pass/fail acceptance criteria, measurement tools, and sample lot sizes
- Review test coverage and profiles with HW, FW, QA, and validation engineering leads
- Lock baseline Design Verification Plan (DVP&R) test suite (HLPL-[PROJ]-QA-DVP-01)

**Source outputs**

- Design Verification Plan (HLPL-[PROJ]-QA-DVP-01)

## HW_15 Full Schematic Capture

Source row 27. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Engineer). Consulted: FW (Team). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Capture hierarchical multi-sheet schematics covering power, MCU, comms, and I/O blocks
- Assign logical net names, reference designators, and component tolerance attributes
- Place decoupling capacitors close to IC power pins and configure ESD protection networks
- Link verified ECAD library footprints, manufacturer part numbers, and supplier metadata
- Generate formal schematic package Rev 1.0 and export review PDF documentation

**Source outputs**

- Multi-Sheet Hierarchical Schematic Package (HLPL-[PROJ]-EHW-SCH-01)
- Schematic Netlist & BOM Attribute Export

## HW_16 Schematic Design Review & ERC Gate

Source row 28. Track: EHW. Preparer: EHW (Lead). Reviewer: QA (Dept specific). Responsible: EHW (Lead). Consulted: EXT (External Reviewer), FW (Team). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Run Electrical Rules Check (ERC) in CAD tool and resolve all open warning/error flags
- Conduct formal cross-functional schematic peer review with HW, FW, QA, and manufacturing
- Verify power rail current capacities, capacitor voltage deratings, and resistor wattages
- Audit test point accessibility for prototype bring-up and automated test fixtures
- Verify resolution of all review action items and grant ERC tollgate sign-off (HW_16 = OK)

**Source outputs**

- Electrical Rules Check (ERC) Verification Log
- Signed Schematic Peer Review Checklist

## FW_03 RTOS Tasking & Watchdog Architecture

Source row 29. Track: FW. Preparer: FW (Engineer). Reviewer: FW (Lead). Responsible: FW (Lead). Consulted: EHW (Lead). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Configure RTOS task prioritization, stack depths, and execution time slices
- Design inter-task communication pipelines using thread-safe queues, mutexes, and semaphores
- Implement hardware watchdog window servicing and brown-out detection strategies
- Define system fault-handling handlers, panic logging, and fail-safe safe-state recovery
- Finalize and baseline RTOS tasking and software design architecture specification

**Source outputs**

- RTOS Task Priority & Inter-Task Queue Architecture Note
- Hardware Watchdog & Fault Recovery Specification

## FW_04 Toolchain Setup & DevKit Bring-Up

Source row 30. Track: FW. Preparer: FW (Engineer). Reviewer: FW (Lead). Responsible: FW (Engineer). Consulted: EHW (Engineer). Accountable: FW (Lead). Informed: QA (Dept specific).

**Source task candidates**

- Set up IDE, toolchain, cross-compilers, and hardware debug probes (JTAG/SWD)
- Initialize microcontroller clock trees, PLL settings, and basic GPIO configuration registers
- Flash initial diagnostic blinky and peripheral test firmware onto hardware evaluation kits
- Validate debug console communication, SWO tracing, and flash programming algorithms
- Check in clean baseline firmware repository with automated build configurations

**Source outputs**

- Firmware Build Environment & Toolchain Guide
- DevKit Baseline Firmware Codebase & Flash Verification Log

## SW_03 Database Schema & Microservices Design

Source row 31. Track: SW. Preparer: SW (Backend Engg). Reviewer: SW (Lead). Responsible: SW (Backend Engg). Consulted: SW (Lead). Accountable: SW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Design relational and time-series database schemas with index optimization
- Define telemetry partitioning strategies, retention periods, and automated pruning rules
- Architect event-driven microservices topology, message queues, and REST/GraphQL schemas
- Establish Row Level Security (RLS) policies, tenant isolation, and API authentication guards
- Freeze database entity relational model and publish microservices architecture spec

**Source outputs**

- Relational & Time-Series Database Schema Design (DDL)
- Microservices API Architecture & RLS Security Specification

## SW_04 CI/CD Pipeline & Packet Simulator

Source row 32. Track: SW. Preparer: SW (DevOps Engg). Reviewer: SW (Lead). Responsible: SW (DevOps Engg). Consulted: FW (Team), SW (Backend Engg). Accountable: SW (Lead). Informed: QA (Dept specific).

**Source task candidates**

- Configure automated CI/CD build runners, branch protection, and static code linters
- Author automated unit test suites and integration verification test scripts
- Build standalone Python/Node telemetry mock packet simulator matching DBC/MQTT contracts
- Validate decoupled cloud ingestion throughput and UI event rendering under synthetic loads
- Deploy automated simulator and achieve green baseline build on staging environment

**Source outputs**

- Automated CI/CD Pipeline Configuration
- Telemetry Packet Simulator Engine & Test Scripts
