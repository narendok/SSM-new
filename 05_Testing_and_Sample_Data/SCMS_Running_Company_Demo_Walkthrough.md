# SCMS Running Company Demo Walkthrough (`DEMO_ONLY`)

This guide pairs with [`SCMS_Full_Lifecycle_Demo_Seed_Pack.json`](./SCMS_Full_Lifecycle_Demo_Seed_Pack.json) and [`Sample Data and Test Plan.md`](./Sample%20Data%20and%20Test%20Plan.md) to demonstrate a complete running company across **Sales → Engineering → Supply Chain → Manufacturing/EOL → QA → HR** without polluting production specifications.

1. **Master Intake (`masterIntake`):**
   - 2 Customers (`DEMO-CUS-001` Active, `DEMO-CUS-002` Prospect), 2 ASL Suppliers (`DEMO-SUP-001` PCBA, `DEMO-SUP-002` Enclosure/Harness), and 3 Inventory Parts with opening balances.
2. **Sales & Guided Requirements (`salesIntake`):**
   - `DEMO-ENQ-01` shows a Guided 7-Step Wizard + SOR draft attached to a real Enquiry (`Draft` status, no `finalValue`).
   - `DEMO-OPP-01` shows an Opportunity dispatched to all 8 feasibility departments.
3. **Full Multi-Track Lifecycle (`lifecycleProjects` — aligned with `New Hexa Format`):**
   - Covers `hardware_only` (`TG_4`), `hardware_firmware` (`TG_5`), `hardware_firmware_software` (`TG_7` EOL Serialization `EOL-01..08`), `software_only` (`TG_6`), and `ready_made` (`TG_8`).
4. **HR Automation (`hrAutomationSamples`):**
   - Sample active Job & Internship vacancies linked to Question Bank refs (`JP-01`, `JP-02`), plus a shortlisted intern flow (`HLPL-OFF-DEMO-001` → `HLPL-INT-DEMO-001`).
