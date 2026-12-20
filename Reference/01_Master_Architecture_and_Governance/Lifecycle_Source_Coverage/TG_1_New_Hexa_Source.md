# New Hexa source coverage for TG-1

Source task and output inventory for applicability review. Apply the [Lifecycle Roadmap](../../../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) and [Portal Settings](../../../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for the actual workflow. Stage codes and roles below are source identifiers. Confirm the configured stage, owner, track and approved limits before activating any task template.

Source workbook: [New Hexa Format - Master Lifecycle Stages & RACI Matrix (894 Rows).xlsx](../../Exported_Documents/New%20Hexa%20Format%20-%20Master%20Lifecycle%20Stages%20%26%20RACI%20Matrix%20%28894%20Rows%29.xlsx). Sheet: HW+FW+SW.

Output names below identify source evidence. Use the [deliverable mapping](../../../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#deliverable-id-alignment) and [ENGG Blueprint](../../../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) to determine the applicable record and content.

## HW_01 Requirement Capture & SOR Analysis

Source row 8. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Team). Consulted: FW (Team), SW (Team), MMF (Lead), CFT (Cross functional Team). Accountable: CFT (Cross functional Team). Informed: QA (Dept specific).

**Source task candidates**

- Parse customer Statement of Requirements (SOR), vehicle platform, and operating conditions
- Deconstruct technical specifications into electrical, functional, and environmental criteria
- Map automotive regulatory mandates (AIS-140, ISO 7637-2, ISO 16750, CISPR 25)
- Allocate decomposed functional requirements across HW, FW, SW, and MECH tracks
- Secure cross-track alignment and lock baseline System SOR

**Source outputs**

- Baseline System Statement of Requirements (SOR)
- Technical Requirements Allocation Matrix

## HW_02 Product Requirement Spec (PRS) Freeze

Source row 9. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Team). Consulted: CFT (Cross functional Team), QA (Dept specific), MMF (Lead). Accountable: CFT (Cross functional Team). Informed: FW (Team), SW (Team).

**Source task candidates**

- Draft comprehensive PRS detailing electrical parameters, voltage limits, and transient tolerances
- Specify system power budget, sleep-mode current targets, and wake-up triggers
- Review electrical, mechanical, and HSI interface limits with FW, SW, and MECH leads
- Address cross-functional review feedback and align client acceptance criteria
- Secure digital HOD and OEM client sign-offs and lock PRS baseline

**Source outputs**

- Product Requirement Specification (HLPL-[PROJ]-EHW-PRS-00)
- System Power Budget & Sleep-Mode Analysis

## HW_03 Key Component Evaluation & Trade-off

Source row 10. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Lead). Consulted: SCM (Product Delivery), FW (Team), MMF (Lead). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Benchmark candidate microcontrollers, transceivers, and PMICs against technical targets
- Execute multi-vendor parametric and cost trade-off studies in PartsBench
- Audit component lifecycle, obsolescence status, and minimum 5-year availability
- Verify AEC-Q automotive qualification grades and multi-source pin compatibility
- Freeze key component shortlist and update preliminary component selection register

**Source outputs**

- Key Part Analysis & Component Trade-off Matrix
- Component Selection Register (PartsBench)

## HW_04 System Block Diagram & Power Tree

Source row 11. Track: EHW. Preparer: EHW (Engineer). Reviewer: EHW (Lead). Responsible: EHW (Lead). Consulted: FW (Team), MMF (Lead). Accountable: EHW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Establish comprehensive system block diagram mapping core buses and transceivers
- Calculate rail currents, power conversion efficiencies, and worst-case thermal dissipation
- Select LDO and DC-DC buck/boost converter topologies with transient headroom
- Model battery backup run-time and load profiles under active/sleep operational states
- Lock system architecture power tree and publish technical architecture document

**Source outputs**

- System Functional Block Diagram (HLPL-[PROJ]-EHW-BLK-01)
- Power Distribution Tree & Thermal Dissipation Map

## HW_05 Target BOM Costing & Interface Feasibility Lock

Source row 12. Track: EHW. Preparer: EHW (Lead). Reviewer: SCM (Lead). Responsible: EHW (Lead). Consulted: SCM (Product Delivery), CFT (Cross functional Team), MMF (Lead). Accountable: CFT (Cross functional Team). Informed: Admin (Management).

**Source task candidates**

- Aggregate component cost roll-up against commercial target price in PartsBench
- Negotiate tier-1 pricing and volume supply terms with authorized distributors
- Validate physical connector and harness interface feasibility with mechanical team
- Confirm gross margin feasibility and target tooling CapEx allocation
- Lock target BOM cost baseline (Rev 0.1) and present to management

**Source outputs**

- Target Cost Engineering BOM (Rev 0.1)
- Physical Connector & Pin Feasibility Memo

## FW_01 MCU Core Selection & Peripheral Interface Mapping

Source row 13. Track: FW. Preparer: FW (Engineer). Reviewer: FW (Lead). Responsible: FW (Lead). Consulted: EHW (Lead). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Benchmark compute load, clock frequency domains, and nested interrupt latency
- Map pin multiplexing for SPI, I2C, UART, CAN FD, ADC, and PWM interfaces
- Verify dedicated DMA channel allocations and buffer alignment constraints
- Validate GPIO electrical drive strength, pull-up/down resistors, and reset circuitry
- Freeze MCU pinout allocation and issue joint HW-FW pin lock memo

**Source outputs**

- MCU Core Selection & Benchmark Report
- Peripheral Pin Multiplexing & Interface Mapping Table

## FW_02 Firmware SRS & HSI Pinout Draft Lock

Source row 14. Track: FW. Preparer: FW (Lead). Reviewer: EHW (Lead). Responsible: FW (Lead). Consulted: EHW (Engineer), SW (Team). Accountable: FW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Draft comprehensive Firmware Software Requirements Specification (SRS)
- Define Hardware-Software Interface (HSI) contracts, memory maps, and register dictionaries
- Coordinate interrupt priorities, ADC scaling equations, and active pin logic with HW team
- Convene joint HW-FW peer review and resolve interface ambiguities
- Sign off and lock baseline HSI Specification v1.0 (HW-FW Sync 1)

**Source outputs**

- Firmware Software Requirements Specification (SRS)
- Draft Hardware-Software Interface (HLPL-[PROJ]-FW-HSI-01)

## SW_01 Cloud & Mobile App Architecture Interface Sizing

Source row 15. Track: SW. Preparer: SW (Backend Engg). Reviewer: SW (Lead). Responsible: SW (Lead). Consulted: FW (Lead), CFT (Cross functional Team). Accountable: SW (Lead). Informed: Admin (Management).

**Source task candidates**

- Design cloud microservice topology, ingestion workers, and message routing queues
- Size compute, relational database, and time-series data storage capacity
- Define responsive OEM web portal and mobile app UX/UI operational workflows
- Specify third-party cloud integrations, API gateways, and TLS security mechanisms
- Freeze cloud architecture specification and publish Software PRD baseline

**Source outputs**

- Software Product Requirement Document (PRD)
- Cloud Microservices Topology & Database Architecture Diagram

## SW_02 Telemetry Protocol & API Interface Contract

Source row 16. Track: SW. Preparer: SW (Lead). Reviewer: FW (Lead). Responsible: SW (Lead). Consulted: FW (Lead), QA (Dept specific). Accountable: SW (Lead). Informed: CFT (Cross functional Team).

**Source task candidates**

- Define MQTT/HTTPS topic structure, QoS levels, and JSON/Protobuf payload structures
- Standardize CAN J1939 DBC signal dictionary, PGNs, SPNs, bit scaling, and offsets
- Establish RESTful/GraphQL API endpoints with Swagger/OpenAPI documentation
- Define binary serialization/deserialization schemas and edge data compression rules
- Freeze telemetry data contract and protocol specification (FW-SW Sync 1)

**Source outputs**

- Telemetry Packet Protocol Specification (MQTT/HTTPS)
- CAN J1939 DBC Signal Matrix
- OpenAPI / Swagger API Interface Contract
