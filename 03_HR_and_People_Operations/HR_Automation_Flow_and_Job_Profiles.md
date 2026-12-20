# HR Automation Flow, Job Profiles & Question Bank Specification

> **Scope:** Complete end-to-end HR recruitment, document issuance, public verification, multi-provider SMTP engine, standardized Job Descriptions/KPIs, Role-Wise Asset & Attire Matrix (`HLPL-AST-REG-01`), 1-Click Onboarding (`HR_HIRE_08`), and Interview Question Bank.
> **Companion Master Spec:** For enterprise-wide RBAC role codes (`L0`–`L3`), 11 SOP departments, and `FAC`/`EMF`/`MMF`/`EOL` shop-floor boundaries, see [`SCMS_Master_Role_Architecture_and_Governance.md`](../Reference/Source_Notes/SCMS_Master_Role_Architecture_and_Governance.md).
> **Sample / Test Data Policy:** No demo or sample records are stored in this specification. All test/sample data is maintained separately in [`Sample Data and Test Plan.md`](../05_Testing_and_Sample_Data/Sample%20Data%20and%20Test%20Plan.md).

---

## 1. End-to-End HR Automation Flow (Production Architecture)

### 1.1 Vacancy Management (`/admin/jobs`)
- **Role Listings:** HR / Admin manages open roles and vacancies (e.g., Hardware Engineer, Embedded Firmware Engineer, department-specific internships) in `hr_vacancies`.
- **Availability Toggle:** Open or close positions with a single toggle (`is_active`); active vacancies reflect immediately on `/careers`.

### 1.2 Candidate Acquisition & Application (`/careers`)
- **Dual Tracks:** Candidates apply under either `internship` or `job` openings.
- **Direct File Upload:** Resumes (PDF/DOC/DOCX ≤ 5MB) upload directly to the private Supabase `resumes` storage bucket via server-issued signed upload URLs.
- **Applicant Data:** Captures contact details, college, branch, graduation year, LinkedIn profile, and domain of interest into `hr_applications`.

### 1.3 Application Screening & Management (`/admin/applications`)
- **Applicant Dashboard:** Search by name, college, or domain, and filter by status (`Pending`, `Reviewing`, `Shortlisted`, `Rejected`, `Hired`).
- **Resume Viewer:** Instant preview and one-click download via short-lived signed URLs (`createSignedUrl`, 300s TTL).
- **Direct Messaging:** Trigger custom or templated emails (e.g., offline interview invites at the Kanpur office) via the SMTP Edge Function.
- **Activity Tracking:** Every status modification is recorded in `hr_activity_logs`.

### 1.4 Offer Letter Generation & Dispatch (`/admin/offer-letters`)
- **Automated Data Binding:** Generates official SSM offer letters with auto-incremented Offer Numbers (`next_hr_offer_number()`, `SSM-OFF-001`).
- **Terms & Details:** Sets domain, joining date, duration, stipend/CTC, reporting office, and Kanpur location.
- **Branding & Signatures:** Applies SSM branding, latest uploaded company stamp (`hr_branding_settings`), and authorized signatory (`Shivendra Pratap Singh, CEO & Founder`).
- **Delivery:** High-resolution PDF download or single/bulk SMTP dispatch.

### 1.5 Internship Certificate Issuance (`/admin/certificates`)
- **Auto-Incrementing ID:** Sequential certificate numbers (`next_hr_certificate_number()`, `SSM-INT-001`).
- **Intelligent Duration Calculation:** Automatically computes duration between dates (`28–31` days → `"One-Month"`, exact spans like `"45-Days"`).
- **5 Professional Templates:** `Classic Diagonal`, `Modern Band`, `Elegant Border`, `Minimal Sidebar`, and `Corporate Card` with live preview.
- **Official Badges & Stamp:** Incorporates DPIIT `#startupindia` and MSME recognition badges alongside the latest uploaded company stamp.
- **Edit & Safe Save:** Edit existing certificates and save changes without triggering accidental PDF re-downloads.
- **Direct Emailing:** Deliver certificates directly to interns as PDF attachments via SMTP.

### 1.6 Public Authenticity Verification (`/verify/:certificateNo`)
- **Dynamic QR Codes:** Every certificate embeds a unique QR code pointing to `/verify/:certificateNo`.
- **Live Verification Portal:** Calls `verify_hr_certificate(p_certificate_no)` (`SECURITY DEFINER` RPC exposing only approved public fields—no personal email or `application_id`), displaying verified student name, domain, dates, duration, and authenticity confirmation.

### 1.7 Communication, Multi-Provider SMTP Engine & Audit Trail (`/admin/emails` & `/admin/activity`)
- **Multi-Provider SMTP:** Switch between Zoho Mail (`smtp.zoho.in`/`.com`), Gmail App Passwords, Outlook/Microsoft 365, or custom SMTP servers. Passwords are AES-256-GCM encrypted (`enc:v1:...`) before storage in `hr_smtp_configs`.
- **Automated Edge Delivery:** `send-hr-email` Supabase Edge Function handles single/batch sending with exponential-backoff retries (up to 3 attempts), configurable spam-mitigation delays (`delayMs`), and error logging.
- **Audit Logging:** `hr_email_logs` and `hr_activity_logs` track who sent what email, certificate, or offer letter, plus every status/vacancy change.

---

## 2. Role-Wise Asset & Attire (ESD / PPE) Allocation Matrix (`HLPL-AST-REG-01`)

This matrix governs automated provisioning during **1-Click HR Onboarding (`HR_HIRE_08` / `HLPL-HR-AST-XXXX`)** and tracks physical custody in the **Master Asset Tracking Registry (`HLPL-AST-REG-01`)**.

| Role / Department Track | Assigned Hardware, Lab & Shop-Floor Assets (`HLPL-AST-REG-01`) | ESD Attire Requirement (Strict Rule) | Mandatory PPE & Role-Specific Safety Gear |
| :--- | :--- | :--- | :--- |
| **`EHW` / `RND`** (Hardware & Research) | Enterprise workstation (Altium/ANSYS), DSO oscilloscope, digital multimeter, Miniware LCR meter, Nordic PPK2 power profiler, hot-air rework & soldering station | **MANDATORY:** ESD Lab Coat (Blue/White), ESD Wrist Strap, ESD Heel Grounder / ESD Footwear | Safety glasses (soldering/rework), fume extractor hood, heat-resistant silicone mat |
| **`EMF`** (`EMF_LEAD` to `EMF_LINE_OP`) | SMT Pick-and-Place line, stencil printer, 3D SPI, 10-zone reflow oven, THT wave solder, 3D AOI, X-Ray machine, conformal coating booth, barcode scanner | **MANDATORY:** Full-length ESD Smock/Coat, ESD Cap/Hairnet, Dual-wire ESD Wrist Strap, ESD Safety Shoes | Nitrile gloves (solder paste/IPA handling), chemical respirator mask (conformal coating), safety goggles |
| **`EOL`** (`EOL_LEAD` to `EOL_PKG_OP`) | Bed-of-Nails EOL test jigs, SWD/UART gang programmers, DC programmable power supplies, IP67 leak tester, calibrated torque drivers (`PRD-ESD-001`), Laser Marking Machine, optical QR scanner, precision weighing scale | **MANDATORY (`EOL-01`–`06`):** ESD Lab Coat, ESD Wrist Strap, ESD Footwear (`EOL-07`–`08` post-enclosure: ESD Coat optional, ESD shoes retained) | Laser safety eyewear (OD6+ rated for laser enclosure maintenance), cut-resistant gloves (packaging/strapping) |
| **`QA` / `TST`** (Quality & Validation) | Environmental thermal chamber, vibration shaker, ISO 7637-2 surge generator, spectrum analyzer, CMM, digital calipers, NABL master calibrators | **MANDATORY (Lab/Floor):** ESD Lab Coat, ESD Wrist Strap, ESD Footwear | Thermal insulated gloves (chamber handling), ear protection (vibration testing), safety glasses |
| **`MMF`** (`MMF_LEAD` to `MMF_TECH_ASSOC`) | Injection molding machines/molds, CNC/drilling presses, ultrasonic welder, automated wire stripping & crimping presses, crimp pull-force tester, harness continuity tester | **NOT MANDATORY** (ESD wristband used only if handling ESD-sensitive active sensor harnesses) | **MANDATORY:** Steel-toe safety shoes, impact-resistant safety goggles, anti-cut/abrasion work gloves, ear plugs |
| **`FAC`** (`FAC_LEAD` to `FAC_UTIL_TECH`) | 125 kVA DG set, HT/LT panels, HVAC/AHU units, air compressors, clamp meters, thermal imaging camera, ESD surface resistance meter, E-Waste Room 9 scales | **NOT MANDATORY** (Wears ESD shoe covers inside cleanroom) | **MANDATORY:** Arc-flash insulated gloves & dielectric footwear (electrical), safety helmet, high-vis vest, chemical apron/mask (E-Waste Room 9) |
| **`STR` / `DSP`** (Stores & Dispatch) | Barcode/QR handheld terminals, FIFO storage racks, dry-cabinet MSL baking ovens, pallet jacks/forklifts, label printers, strapping machines | **MANDATORY (Electronics Store 11/12):** ESD Lab Coat & Wrist Strap at MSL dry-cabinet/kitting bench | Steel-toe safety shoes (warehouse/loading dock), heavy-duty handling gloves, back-support belt |
| **`FW` / `SW` / `AI_DATA` / `SIT`** | High-RAM developer laptops/workstations, JTAG/ST-Link debuggers, logic analyzers, test mobile devices, server rack keys (`SIT_IT_SRE`) | **NOT MANDATORY** (Visitor ESD coat/strap issued at lab door when visiting `EHW`/`EOL` bench) | Ergonomic workstation setup; anti-static wrist strap for `SIT_IT_SRE` server hardware maintenance |
| **`MECH_DES`** (Mechanical Design) | CAD workstation (SolidWorks/Creo), SLA/FDM 3D printers, IPA wash & UV curing stations, digital vernier calipers | **NOT MANDATORY** | Nitrile gloves, organic vapor respirator & safety goggles during SLA resin & IPA post-processing |
| **`SAL` / `PUR` / `FIN` / `HR` / `LEG` / `DOC_CTRL` / `PM`** | Standard enterprise laptop, dual-monitor dock, biometric/RFID access badge, encrypted VPN token | **NOT MANDATORY** (Visitor ESD coat & heel straps issued at EPA turnstile when escorting clients/auditors) | Standard office ergonomics |

---

## 3. Standardized Job Descriptions (JDs), Qualifications & KRA/KPIs

### 3.1 Level 1 Engineering & Software Profiles (`JP-01`–`JP-07`)
Detailed Level 1 job profiles are maintained in [`Job Profiles _ Requirement Level 1.md`](./Job%20Profiles%20_%20Requirement%20Level%201.md) and mapped 1:1 to the Interview Question Bank:
- `JP-01`: C/C++, ARM - Embedded Engg (`Embedded System Engineering`)
- `JP-02`: Hardware Engineer (`Hardware System Engineer`, Min 3 Yrs, `3–8 LPA`)
- `JP-03`: Hardware Cum Firmware Testing Engg (`Hardware cum Firmware Testing Engineer`, Min 3 Yrs, `3–8 LPA`)
- `JP-04`: Software Developer : Backend (`Software Developer`, 1–3 Yrs, `2–5 LPA`)
- `JP-05`: Frontend Developer (`Frontend Developer`, 4 Yrs, `2–4 LPA`)
- `JP-06`: Data Engineer (`Data Engineer`, 2–5 Yrs, `4–6 LPA`)
- `JP-07`: Flutter or React - App (`Senior Application Developer`, Min 2 Yrs React / Flutter, `5–6 LPA`)

### 3.2 Facility & EHS Roles (`FAC`)
- **`FAC_LEAD` — Facility & EHS Manager:** B.Tech/Diploma in Electrical/Mech + Industrial Safety; 6+ yrs plant ops. KPIs: Power/HVAC uptime `≥ 99.8%`; zero statutory license lapses; 100% ESD audit completion (`HLPL/ME/00018`).
- **`FAC_ELEC_ENG` — Electrical & Power Systems Engineer:** B.Tech/Diploma Electrical + Supervisory License; 3+ yrs HT/LT & DG. KPIs: DG auto-cutover `< 15s`; earth pit `< 1 Ω`; zero unplanned downtime.
- **`FAC_HVAC_ESD_TECH` — Cleanroom HVAC & ESD Technician:** ITI/Diploma; 2+ yrs cleanroom/ESD. KPIs: 100% ESD turnstile/bench compliance; excursion resolution `< 30 mins`.
- **`FAC_EHS_EWM_OFF` — EHS & E-Waste Compliance Officer:** B.Sc./Diploma Industrial Safety; 3+ yrs ISO 14001/45001 & CPCB/UPPCB. KPIs: Zero CPCB audit non-conformances; 100% e-waste manifest traceability.

### 3.3 Electronics Manufacturing Roles (`EMF`)
- **`EMF_LEAD` — Electronics Manufacturing Lead:** B.Tech Electronics/Production; 6+ yrs SMT/THT (IATF 16949 / IPC-A-610). KPIs: OEE `≥ 85%`; FPY `≥ 98%`; scrap `< 0.5%`.
- **`EMF_SMT_ENG` — SMT Process & Programming Engineer:** B.Tech/Diploma Electronics; 3+ yrs PnP & reflow. KPIs: Changeover `< 25 mins`; zero solder paste expiry violations (`ALERT_MFG_02`).
- **`EMF_THT_ENG` — THT, Wave Soldering & Conformal Coating Engineer:** Diploma/B.Tech Electronics; 3+ yrs. KPIs: THT defect rate `< 200 PPM`; 100% keep-out compliance.
- **`EMF_AOI_TECH` — 3D SPI, 3D AOI & X-Ray Technician:** Diploma Electronics + IPC-A-610; 2+ yrs. KPIs: Zero escaped bridges/tombstones to `EOL`; BGA voiding `≤ 15%`.
- **`EMF_LINE_OP` — SMT Feeder & THT Assembly Operator:** ITI Electronics / 10+2 + IPC-A-610; 1+ yr. KPIs: Zero wrong-reel errors; 100% barcode scan compliance.

### 3.4 Mechanical Manufacturing & Harness Roles (`MMF`)
- **`MMF_LEAD` — Mechanical Manufacturing & Tooling Lead:** B.Tech Mech/Tool & Die; 6+ yrs molding/casting/harness. KPIs: 100% on-time FAI closure; zero enclosure/harness line stoppages.
- **`MMF_ENG_SR` — Tooling, Molding & Wire Harness Process Engineer:** B.Tech/Diploma Mech; 3+ yrs CMM & tooling. KPIs: `Cpk ≥ 1.33` on IP gasket dimensions; zero crimp pull-force failures.
- **`MMF_TECH_ASSOC` — Enclosure Prep & Wire Harness Technician:** ITI Fitter/Electrician; 1+ yr. KPIs: 100% continuity pass rate; zero pin-reversal defects.

### 3.5 End-of-Line Assembly, Serialization & Packaging Roles (`EOL`)
- **`EOL_LEAD` — End-of-Line Production & Serialization Lead:** B.Tech Electronics/Instrumentation; 5+ yrs. KPIs: EOL FPY `≥ 98%`; 100% canonical 6-tuple serialization; zero unverified dispatches.
- **`EOL_ENG_SR` — EOL Test Jig, Flashing & Laser Automation Engineer:** B.Tech Electronics/Embedded; 3+ yrs ATE/Python/LabVIEW/laser marking. KPIs: Jig uptime `≥ 99%`; zero laser QR verification escapes.
- **`EOL_JIG_TECH` — PCBA Bring-Up, Flashing & Functional Jig Technician:** Diploma Electronics; 1–3 yrs. KPIs: 100% Golden Sample pre-shift compliance; zero duplicate IMEI-ICCID records.
- **`EOL_LASER_OP` — Box-Build, IP67 Leak Test & Laser QR Etching Operator:** ITI Electronics/Mech; 1+ yr. KPIs: Box-build & IP67 FPY `≥ 99%`; 100% ISO/IEC 15415 QR verification (`ALERT_EOL_LASER_VERIFY`).
- **`EOL_PKG_OP` — Final Packaging, Scale Weight & Carton Aggregation Operator:** 10+2 / ITI; 1+ yr. KPIs: 100% 3-way barcode hierarchy match; zero missing-accessory complaints.

---

## 4. Automated HR Onboarding & Workstation Lock Rules (`HR_HIRE_08`)

1. **Automated Onboarding Kit Generation:** When `HR_LEAD` executes **"1-Click Approve & Onboard"** (`HR_HIRE_08`), the system reads the candidate's assigned granular role code and automatically:
   - Generates the controlled **IT Asset & PPE/ESD Allocation Form (`HLPL-HR-AST-XXXX`)** populated strictly from Section 2's matrix (issuing ESD coats/straps/shoes to `EHW`, `EMF`, `EOL`, `QA`, `STR` electronics staff, while routing industrial PPE to `FAC` and `MMF`).
   - Registers the employee's baseline entry in the **Skill Matrix (`HLPL/F/HR/03`)** with status `TRAINEE_SUPERVISED` until practical station certification is signed off by the respective `L1_LEAD` and `QA_LEAD`.
2. **Workstation & Jig Login Interlock:** Enforced per Section 1 of [`SCMS_Master_Role_Architecture_and_Governance.md`](../Reference/Source_Notes/SCMS_Master_Role_Architecture_and_Governance.md).

---

## 5. Interview Question Bank Reference

- **Excel Workbook (280 Questions — 35 per role + `Roles & Responsibilities` + `=RAND()` Shuffle Key):** [`HLPL_SSM_Question_Bank_Level1.xlsx`](../Reference/Supporting_Files/03_HR_and_People_Operations/HLPL_SSM_Question_Bank_Level1.xlsx)
- **Markdown Index:** [Level 1 question bank workbook](../Reference/Supporting_Files/03_HR_and_People_Operations/HLPL_SSM_Question_Bank_Level1.xlsx)

## People forms, reviews and reminders

Use People → Forms & Surveys for training records, policy acknowledgement, monthly reviews and employee feedback. The mobile inbox shows assigned forms, due dates and status. A reminder opens the assigned form directly. Save a draft, submit it once, and show reviewer status. Assigned reviewers can accept or return it with comments. Keep each submission tied to the applicable form or policy version.

Use the [Master Settings](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates) for admin-owned cadence, due windows, reminder intervals and reviewers. Monthly review and newsletter can start with a monthly cadence. Training follow-up and policy acknowledgement follow the approved assignment trigger and window. No fixed IATF interval is assumed. Use published settings for future assignments and preserve in-flight due dates unless changed explicitly.

At the configured cadence, create an editable newsletter draft from approved project summaries and completed stages. Route the draft to the assigned reviewer. Keep a link to the source projects and approved milestones. Release remains an explicit action.

## HR workspace and assignment rules

Keep Directory, Policies & Compliance, Training Matrix, and Forms & Surveys as distinct entries in HR Management. Letters and asset custody start from the selected employee. Bulk assignment uses canonical membership IDs, initially selects the authorized loaded audience, and retains explicit changes on refetch. Recruitment, offers, certificates and activity use the existing HR hub and scoped server authority; Careers and approved certificate verification remain separate public routes. Keep email credentials server-side and expose only permitted non-secret status. Use shared Finance workspace links for HR expenses.
