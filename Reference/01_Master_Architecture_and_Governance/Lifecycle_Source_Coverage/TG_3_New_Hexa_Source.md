# New Hexa source coverage for TG-3

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## HW_17 Enclosure 3D CAD, Connector Cutouts & Physical Interface Freeze

Source row 33. Track: MMF. Preparer: MMF (Design Engg). Reviewer: MMF (Lead). Responsible: MMF (Lead). Consulted: EHW (Lead), EMF (Lead). Accountable: MMF (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Model 3D parametric enclosure geometry including mounting bosses, ribs, and snap-fits
- Position connector cutouts, LED light pipe apertures, and external antenna openings
- Detail silicone sealing gasket grooves, tongue-and-groove joints, and IP67 compressions
- Check internal component height clearances against maximum PCBA envelope limits
- Export verified 3D STEP model and freeze mechanical enclosure design (MECH-CAD-01)

**Source outputs**

- 3D Parametric Enclosure CAD Package (HLPL-[PROJ]-MECH-CAD-01 .STEP)
- 2D Mechanical Connector Cutout Drawing (HLPL-[PROJ]-MECH-DRW-01)

## HW_18 Component Placement & Floorplanning

Source row 34. Track: EHW. Preparer: EHW (Layout Engg). Reviewer: EHW (Lead). Responsible: EHW (Layout Engg). Consulted: MMF (Lead), EHW (Lead). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Import DXF/STEP board outline, mounting hole keep-outs, and connector placement constraints
- Place edge connectors, power switches, and TVS protection devices near entry boundaries
- Group functional sub-circuits (power supply, MCU core, RF transceivers, analog sensing)
- Optimize high-speed routing channels, differential pair paths, and decoupling capacitor loops
- Secure formal placement clearance sign-off from hardware and mechanical leads

**Source outputs**

- PCBA Component Placement & Floorplan Drawing
- Hardware-Mechanical Clearance Sign-Off Sheet

## HW_19 Tentative BOM Release

Source row 35. Track: EHW. Preparer: EHW (Engineer). Reviewer: SCM (Lead). Responsible: EHW (Engineer). Consulted: SCM (Product Delivery), OPS (Lead). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Export structured Bill of Materials from schematic capture package
- Verify manufacturer part numbers (MPNs), package footprints, and second-source alternates
- Audit distributor stock levels, minimum order quantities (MOQ), and delivery lead times
- Generate and validate Proto BOM v1.0 against target cost budget in PartsBench
- Release formal procurement indent to purchasing team for prototype build kitting

**Source outputs**

- Preliminary Engineering Bill of Materials (HLPL-[PROJ]-EHW-BOM-00)
- Prototype Sourcing Indent & Distributor Stock Audit

## HW_20 3D Cable Routing, Pinch Point & Thermal Check

Source row 36. Track: MMF. Preparer: MMF (Design Engg). Reviewer: MMF (Lead). Responsible: MMF (Design Engg). Consulted: EHW (Lead). Accountable: MMF (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Route internal wiring harnesses, battery leads, and ribbon cables within 3D CAD assembly
- Execute automated 3D collision check detecting clearance gaps between PCBA and enclosure walls
- Identify cable pinch points near mounting screws, heat sinks, and structural ribs
- Run thermal airflow and heat dissipation simulations on power MOSFETs and voltage regulators
- Verify thermal hotspot temperatures remain within allowable limits and sign off Loop 2 gate

**Source outputs**

- 3D Internal Harness Clearance & Collision Analysis
- Thermal Simulation & Heat Dissipation Report

## HW_21 PCB Stackup, Impedance & Routing

Source row 37. Track: EHW. Preparer: EHW (Layout Engg). Reviewer: EHW (Lead). Responsible: EHW (Layout Engg). Consulted: EXT (PCB Fab Vendor). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Define multi-layer PCB stackup, dielectric materials, and copper weights with fabricator
- Calculate track geometries for 50-ohm single-ended RF lines and 120-ohm differential CAN pairs
- Route critical high-speed communication buses, clock lines, and sensitive analog signals
- Implement solid ground reference planes, power distribution pours, and thermal via arrays
- Complete 100% trace routing with zero unrouted nets, DRC violations, or stub traces

**Source outputs**

- Controlled Impedance & Layer Stackup Specification
- Completed 100% Routed PCB Layout Design File

## HW_22 Silkscreen, Panelization & Fiducials

Source row 38. Track: EHW. Preparer: EHW (Layout Engg). Reviewer: EMF (Lead). Responsible: EHW (Layout Engg). Consulted: EMF (Lead). Accountable: EHW (Lead). Informed: OPS (Lead).

**Source task candidates**

- Clean silkscreen component designators, polarity markers, pin-1 indicators, and barcode tags
- Place global and local optical fiducials on opposite corners of PCBA for SMT pick-and-place
- Design multi-up manufacturing panel array with breakaway v-score grooves or mouse-bite tabs
- Add solder thief pads on wave/reflow edges to prevent bridging on fine-pitch connectors
- Generate formal SMT panel fabrication drawing (HLPL-DWG-001) and assembly panel notes

**Source outputs**

- Production SMT Panel Array Fabrication Drawing
- Silkscreen Artwork & Fiducial Placement Guide

## HW_23 DRC, DFM/DFA & Layout Review Gate

Source row 39. Track: EHW. Preparer: EHW (Lead). Reviewer: EMF (Lead). Responsible: EHW (Lead). Consulted: EXT (PCB Fab Vendor), EMF (Lead). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Run comprehensive Design Rule Check (DRC) verifying clearances, trace widths, and via annular rings
- Submit preliminary layout files to PCB fabricator for automated DFM/DFA engineering analysis
- Review solder mask slivers, minimum solder bridge webbings, and acid trap geometries
- Address assembly plant feedback regarding component spacing and stencil aperture alignment
- Sign off formal PCB layout design review and DFM clearance gate (HW_23 = OK)

**Source outputs**

- Layout Design Rule Check (DRC) Verification Log
- PCB Fabricator DFM/DFA Clearance Sign-Off

## HW_24 Prototype Gerber & Drill Generation

Source row 40. Track: EHW. Preparer: EHW (Layout Engg). Reviewer: EHW (Lead). Responsible: EHW (Layout Engg). Consulted: EXT (PCB Fab Vendor). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Export RS-274X / Gerber X2 copper artwork, solder mask, silkscreen, and paste layers
- Generate NC drill files, drill tool tables, and IPC-D-356 electrical netlist files
- Extract centroid XY pick-and-place component placement coordinates and board rotation angles
- Inspect Gerber layer alignments, polarity markers, and stackup details using CAM verification viewer
- Package and tag production-ready Gerber release ZIP archive with SHA-256 integrity hash

**Source outputs**

- Prototype RS-274X Gerber & NC Drill Package (HLPL-[PROJ]-EHW-PCB-01)
- IPC-D-356 Netlist & SMT Centroid (XY) Pick-and-Place File

## HW_25 Bare PCB & Stencil Fabrication Order

Source row 41. Track: SCM. Preparer: SCM (Product Delivery). Reviewer: SCM (Lead). Responsible: SCM (Product Delivery). Consulted: EHW (Lead). Accountable: SCM (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Solicit quotations and confirm turn-around lead times with qualified bare board fabricators
- Upload verified Gerber ZIP archive and engineering specification sheet to PCB vendor portal
- Order laser-cut electropolished stainless steel solder stencils with fiducial alignment holes
- Confirm PCB fabrication parameters (FR4 TG150, ENIG/HASL finish, solder mask color, impedance)
- Issue formal fabrication Purchase Order (HLPL/PRD/PO-01) and monitor shipment tracking

**Source outputs**

- Bare PCB Fabrication Purchase Order & Stencil Order
- Fabricator Engineering Query (EQ) Sign-Off

## HW_26 Soft-Tooling / 3D Print Enclosure

Source row 42. Track: MMF. Preparer: MMF (Tooling / Fab). Reviewer: MMF (Lead). Responsible: MMF (Tooling / Fab). Consulted: SCM (Product Delivery). Accountable: MMF (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Export high-resolution STL/STEP files for rapid prototyping and soft tooling
- Procure precision SLA/SLS 3D printed or silicone vacuum-cast enclosure prototypes
- Machine prototype threaded brass inserts, mounting brackets, and silicone sealing gaskets
- Inspect physical prototype housing dimensions and connector openings against 3D CAD models
- Deliver assembled prototype enclosure kits to R&D lab for integration and fitment verification

**Source outputs**

- 3D-Printed / Soft-Tooled Prototype Enclosure Inspection Record

## FW_05 HAL/BSP Drivers & Peripheral Stacks

Source row 43. Track: FW. Preparer: FW (Engineer). Reviewer: FW (Lead). Responsible: FW (Engineer). Consulted: EHW (Engineer). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Implement hardware abstraction layer (HAL) and low-level peripheral drivers (UART, SPI, I2C, CAN)
- Configure ADC channels, DMA ring buffers, and continuous sampling timers
- Develop external memory drivers (SPI Flash, EEPROM) and peripheral sensor interface stacks
- Verify bus timing parameters, clock jitter, and signal waveforms using logic analyzer
- Lock low-level HAL/BSP driver codebase and baseline shared library (SSM-FW-LIB-01)

**Source outputs**

- Hardware Abstraction Layer (HAL) & Peripheral Driver Package
- Core Protocol Stack Source Code (CAN, UART, SPI, I2C)

## FW_06 Secure Bootloader, OTA Client & Power

Source row 44. Track: FW. Preparer: FW (Lead). Reviewer: SW (Lead). Responsible: FW (Lead). Consulted: SW (Lead), QA (Dept specific). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Implement secondary bootloader with cryptographic signature verification and rollback capability
- Configure dual-bank internal/external Flash memory layout and firmware image validation headers
- Integrate secure over-the-air (FOTA) download client state machine and block-level verification
- Code low-power sleep modes, wake-up interrupt sources, and peripheral power-down sequences
- Execute benchtop OTA firmware flashing simulations and confirm fail-safe boot recovery

**Source outputs**

- Dual-Bank FOTA Bootloader with Cryptographic Rollback
- Power Management State Machine & Sleep-Mode Implementation

## FW_07 Static Analysis & Unit Tests

Source row 45. Track: FW. Preparer: FW (Engineer). Reviewer: QA (Validation Engg). Responsible: FW (Engineer). Consulted: QA (Validation Engg). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Run automated static code analysis tools (MISRA C:2012, Cppcheck, Clang-Tidy) across codebase
- Remediate all critical and major static analysis violations, dead code, and buffer risks
- Author comprehensive unit test suites covering algorithmic parsers, circular buffers, and state machines
- Execute automated unit test framework and verify achieving target code coverage (&gt;80%)
- Publish formal static analysis and unit test pass certification report (SSM-FW-UT-01)

**Source outputs**

- MISRA-C / Clang-Tidy Static Analysis Audit Report
- Unit Test Suite Coverage Report (&gt;80% Pass)

## SW_05 Core Backend APIs & Web Portal

Source row 46. Track: SW. Preparer: SW (Backend Engg). Reviewer: SW (Lead). Responsible: SW (Backend Engg). Consulted: SW (Frontend Engg). Accountable: SW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Implement high-throughput telemetry ingestion microservices and message routing endpoints
- Develop OEM fleet management web portal dashboards, live asset views, and diagnostic tables
- Establish authentication middleware, JWT token verification, and role-based permission filters
- Connect cloud time-series database instances and optimize ingestion query latency
- Deploy core application build to staging cluster and verify continuous telemetry processing

**Source outputs**

- Deployed Telemetry Ingestion Microservices
- OEM Web Portal Frontend & Fleet Tracking Dashboard

## SW_06 Auth, RBAC & OTA Campaign Manager

Source row 47. Track: SW. Preparer: SW (Lead). Reviewer: Admin (Management). Responsible: SW (Lead). Consulted: FW (Lead), Admin (Management). Accountable: SW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Implement Role-Based Access Control (RBAC) rules for administrators, engineers, and OEM clients
- Build fleet OTA campaign management console supporting device grouping and scheduling
- Configure progressive rollout rings (canary 1%, pilot 10%, fleet 100%) with automated stop triggers
- Integrate device lifecycle state tracking, firmware version inventory, and audit event logs
- Release and validate fleet OTA campaign management user interface on staging environment

**Source outputs**

- RBAC Security & Multi-Tenant Authentication Engine
- OTA Fleet Rollout Campaign Console

## SW_07 Integration Tests & Code PR Approval

Source row 48. Track: SW. Preparer: SW (DevOps Engg). Reviewer: SW (Lead). Responsible: SW (DevOps Engg). Consulted: SW (Lead). Accountable: SW (Lead). Informed: QA (dept specific).

**Source task candidates**

- Execute automated end-to-end integration test suites across cloud services and database pipelines
- Validate mock telemetry ingestion, event alerting, geofencing triggers, and data persistence
- Conduct peer pull-request code reviews across all backend repositories and enforce coding standards
- Validate container staging deployments, resource autoscaling, and error rate monitoring
- Publish integration test report and achieve verified green staging build approval (Gate G6)

**Source outputs**

- Automated End-to-End API Test Suite Pass Report
- Staging Deployment Log & Peer Code Review Approval
