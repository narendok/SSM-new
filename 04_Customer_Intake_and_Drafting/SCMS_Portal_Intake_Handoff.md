# SCMS generic customer intake handoff

Status: intake source and mapping reference. The current Web flow and live verification status are tracked in the [Project Lifecycle Roadmap](https://github.com/narendok/ssm-new-web/blob/main/docs/PROJECT_LIFECYCLE_ROADMAP.md).

## Use these latest files

- SCMS_Expanded_Customer_Intake_Question_Bank.xlsx: reference workbook for human review of intake questions and units. The portal's versioned catalogue and stable ID mappings govern the live selection.
- SCMS_Customer_Data_Drafting_Templates.json: document draft profiles and field-to-document bindings; this is not a question-bank export.
- Templates/Autodrafted Template (Header Footer Reference).docx: header/footer and branding reference only; the sample procedure body is excluded.

## Workbook ownership

The intake question bank is the maintained review register for question wording, choices, units and applicability. The [deliverables workbook](../02_Backend_and_API_Contracts/HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx) binds the same 699 question IDs to document fields. Its copied question values, automotive presets and source department tags provide traceability. Update intake wording in the question register and use the portal's published catalogue and routing for runtime. Treat qualification limits and compliance applicability as project decisions.

## Intended client flow

Sales shares a scoped enquiry/client link. Reuse the authenticated customer's company/contact profile and ask for missing details. Allow the customer to create a new device/project enquiry, upload SOR/reference documents, fill applicable fields, and save/resume. A submitted enquiry is not automatic project activation.

Ask application and capability questions first. Activate only relevant branches. Do not display the entire library to every customer. Existing SOR answers prefill candidates with source clause/page; review uncertain/conflicting mappings. Ask only relevant missing or unclear questions, retain the clarification answer, and obtain requirement-baseline acceptance before locking a version.

## Active portal handoff

The documented customer workbook is a source for mapping and review. Sales' portal entry is Enquiries & Opportunities, with the SOR linked to the same source record. Use one configurable in-portal graphical wizard (currently seven steps), one portal theme, and contextual help for full questions. The shortlist shows concise parameter names and stable catalogue IDs.

Send the final selected list to the canonical Requirements sheet. Keep original SOR references, draft suggestions, normalized values, reviewer comments and signed evidence tied to that record. Active scope comes from selected catalogue rows and explicitly retained project-specific requirements. Review and sign off in the shared sheet. Carry project context into reuse comparison, Project Analysis and Vault; require documented reusable revision values and show missing evidence where applicable.

## Field and unit behavior

Each question has its own stable question ID and parameter key. Numeric values, chosen units, comparison operator, conditions, repeat-instance and source remain separate data. Do not store a range as one unvalidated string. Preserve original input as well as any reviewed normalized value. Zero and false remain valid values; unknown, not applicable and intentionally blank are different states.

Units are visible in the question workbook. Some quantities have fixed units; others require selection of signal type/metric first. For example an analog range might be volts, milliamps, resistance or a physical measurement. A reliability value may mean hours of MTBF, percentage availability, or years of service life; these must not be treated as equivalent.

Use a date picker for dates and explicit currency codes for money. Current limits must identify supply voltage, operating mode, enabled functions and temperature. GNSS timing choices are proposed customer targets, not measured capability; cold/warm/hot definitions and test conditions stay separate.

Use compatible unit conversion only. Do not convert battery mAh to Wh without required voltage/chemistry assumptions, or percentage uptime into MTBF. Validate minimum <= nominal <= maximum where applicable, ranges, integer counts and incompatible dimensions. A selected standard does not establish severity, acceptance or certification.

## Connector behavior

Ask customer preference, sealing/IP target, mating constraint, mounting, cable and space requirements. Preferred cavity count is optional. Engineering recommends the connector family and final cavity count based on accepted I/O counts, electrical loads and installation constraints. Historical DRG/international pin allocations are excluded from the intake. Design/HSI pin allocation follows later.

## Ownership and configuration

Sales coordinates customer communication; the assigned department member prepares details and lead reviews. Resolve people from the portal's configured role/department membership. The local plan confirms twelve departments with lead/member responsibilities; do not replace the actual registry with a hardcoded count of 25. Administration is configuration responsibility and does not grant automatic approval authority.

Use the existing smart-input and SOR importer structures as references. The existing portal parameter IDs and new draft keys differ; define an explicit reviewed mapping before implementation. Do not overwrite historic values, project baselines or signed records, and do not silently migrate old question IDs by row position. Version the question-bank schema and template bindings.

## DVP planning and documents

The requirement baseline provides expected values, conditions and acceptance requirements. QA/engineering reviews standard/edition/clause, stimulus, test setup/mode, duration, cycles, sample count, permitted degradation/recovery, lab and report needs. Actual results, signatures, test pass and release state require evidence later.

Use the supplied Autodrafted template's header/footer only, with versioned company name/logo/number/date/revision settings. The environmental procedure body is not generic engineering content. A generated document records its exact requirement baseline, template/branding version and linked evidence.

## Remaining review before customers rely on the form

- Complete semantic coverage review of compound source values against individual fields. The source audit accounts for the extracted records; it is not a claim every conceivable device parameter is included.
- Review overlapping scope questions and conditional triggers. Keep a general capability selector while showing detailed fields only when needed.
- Review unit/type/option rules in the actual form; conditional units require an explicit quantity/metric.
- Verify actual role registry, customer access isolation, SOR prefill/clarification behavior, save/resume and versioned acceptance in the portal.
- Verify the supplied Word header/footer's rendered output after binding. This workbook preparation did not validate or deploy the portal or Word generation engine.

## Checks completed here

Question/parameter IDs are unique; no historical numbered-pin or DRG/customer-specific prompts remain in Questions; answer/default values start blank; fixed/conditional/unitless states are explicit. The workbook is the human-review question bank. The template profile JSON is a separate mapping file and does not serve as a question-bank export. Rendered workbook views were inspected. Source audit is retained in JSON, outside the customer-facing question sheets.

## Shared requirement-to-engineering flow

Follow the [canonical customer-baseline drafting flow](../01_Master_Architecture_and_Governance/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#1-requirement-capture-client-sign-off-and-engineering-drafting): selected requirements and PRS/DVP review drafts -> row-by-row client sign-off and authorized baseline lock -> permitted engineering. Preserve explicit project start, applicability, Purchasing and release gates.
