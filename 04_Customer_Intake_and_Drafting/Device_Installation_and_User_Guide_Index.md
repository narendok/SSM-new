# On-Premise / Device Installation & User Guide Manual — Auto-Draft Index (`DEL-12`)

> **Source Alignment:** `SOP_HLPL_QMSP_HW_001.docx` (`HW_02`, `HW_28`, `HW_35`), `Standard Operating Procedure - Service & Support.docx` (Device Installation & On-Field Diagnosis), `Escalation Matrix - Service & Support.docx`, and `HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx` (`12_Install_User_Guide`).

---

## Complete Manual Outline & Auto-Draft Data Bindings

| Section | Title | Content / Sub-Sections | Auto-Draft Data Source |
| :---: | :--- | :--- | :--- |
| **1** | **Document Control & Safety Precautions** | Device Model, HW/FW Rev, ESD/Power-Off warnings, Fuse & Reverse-Polarity limits, Exclusions | `PRS (HW_02)` + `supply_protection` + `gap_list` |
| **2** | **Package Contents & Pre-Installation Check** | Device unit, wiring harness, antenna(s), mounting kit, SIM/eSIM check, IMEI/ICCID label check | `EOL-08` Packaging + `sim` + `EOL Serialization` |
| **3** | **Technical Specifications Summary** | Nominal voltage (`system_voltage`), operating/crank range, sleep current, IP rating, dimensions, weight, temp, backup battery | `00_Master_Param_to_HW_Docs` (Approved Baseline) |
| **4** | **Pinout & Electrical Wiring Procedure** | Connector pin-out table, wire color map, BATT+, GND, IGN, CAN_H/L (120 Ω termination), RS-485/232, DI/DO, current/fuse limits | `HSI (HW_28)` + `PRS Interface Definition` |
| **5** | **Mechanical Mounting & Sealing (IP67)** | Mounting surface, M4 torque spec, IP67 gasket/gland check, skyward GNSS & cellular antenna clearance (away from metal shielding) | `dimensions` + `ip` + `MECH` Work Instruction |
| **6** | **Power-On & Field Commissioning Sequence** | 1. Verify wiring & fuse → 2. Power ON → 3. Read Power/GNSS/Cellular LED blink states → 4. Verify IMEI-ICCID & live telemetry ping in **Hexa / Cloud** → 5. Diagnostic port / AT check | `firmware` + `service` + `cellular` + `gnss` |
| **7** | **LED Indicators & Troubleshooting Table** | Power, GNSS Fix, Cellular Attach, CAN Activity LED patterns + First-level fault isolation | `HSI (HW_28)` + `service` |
| **8** | **Maintenance, Warranty & Service Escalation** | Periodic harness/seal check, Warranty policy, 7-step RMA, & 3-Level Support Escalation (`L1` 7d / `L2` 3d / `L3` 1d) | `Service Warranty Policy` + `Escalation Matrix` |
