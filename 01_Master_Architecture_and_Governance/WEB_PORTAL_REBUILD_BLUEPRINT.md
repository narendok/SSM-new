# SSM One Web Portal Rebuild Blueprint

Start here when recreating the portal in a fresh repository or environment. This blueprint describes what to build, which records own each workflow, and what to verify before calling the rebuild ready.

## Foundation

- Use authenticated organization membership, department and project scope, and explicit capabilities for server-side access. Configure the initial 12 internal departments and L1–L4 roles. One person can hold multiple assignments. Client is a separate audience. RACI identifies responsibility and never grants access or signer authority.
- One shared backend owns Customer, Supplier, Part, Product, Enquiry, Opportunity, Project, Task, Approval, document and revision IDs. Link records by canonical ID. Keep lifecycle, task templates, RACI and document profiles versioned. Existing projects retain their pinned configuration until a reviewed change.
- Keep development, Shared TEST and production isolated. Keep TEST credentials private and server-side where the approved local shortcut is used. A fresh portal starts with an empty operational dataset. Use small, explicitly fictional fixtures only in isolated TEST. Preserve private originals, exact revisions and audit history. Issue short-lived file links after server authorization.
- Use a compact responsive shell with role-aware navigation, search, project selection and one light/dark control. Put lengthy guidance behind accessible help. Keep project context through tabs, dialogs, reload and deep links.

## Roles and workspaces

| Role | Default work and access |
| --- | --- |
| Admin | Configure organization, members, department mappings, capability grants, shared templates and default stage durations. Review impact and audit changes. Approval still requires the configured authority and independence. |
| Sales Lead / Operations | Sales opens Enquiries & Opportunities and can coordinate project intake and feasibility. Operations may coordinate where configured. A dedicated Project Manager account is optional. |
| Department Lead | Open the scoped department dashboard and Department Work. See department analytics, near-term tasks and pending approvals; authorize or assign only within scope. Own permitted stage/default-task and document-profile settings. |
| Member | See assigned work, checklist and timer, permitted profile and self-service. The full Tasks page shares the same data in Checklist, Kanban and Table views, with completed work collapsed by default. |
| Client | Use scoped enquiry and PRS-row clarification views and explicitly shared revisions (client-review drafts only with their matching grant; otherwise released records). No internal tasks, drafts, confidential summaries or private originals without a matching grant. |

Start with SAL, EHW, FW, SW, MECH, PUR, QA, EMF, MMF, FIN, SIT and HR/OPS. MECH owns mechanical design; MMF owns mechanical manufacturing and enclosure/3D manufacturing; EMF owns electronics box-build and EOL work from accepted outsourced PCBAs. Keep QA disposition independent. One person can lead multiple departments; grouping workspaces grants no access. Default task assignment resolves exactly one eligible active holder for the template's L1 lead, L2 senior/specialist, L3 associate/technician or L4 operator/trainee profile. Otherwise leave it unassigned for lead resolution. Audit reassignment of pending work and preserve historical signatures.

Keep Overview, Tasks, Projects, Team, Registers, Documents, Approvals, Smart Upload and Decision Log focused. Team capacity belongs in Overview. Approval quick views and the full Approvals queue read the same items, permissions and approve/return/reject actions. Use on-demand help and keep training walkthroughs outside operational views.

## Technical starting point

- For an implementation compatible with the current Web repo, use React, TanStack Start, Vite and Supabase. The app routes and UI live in `src/`, and versioned database changes live in `supabase/migrations/`.
- Install from the dependency lockfile. Use the checked-in [staging environment example](https://github.com/narendok/ssm-new-web/blob/main/.env.staging.example) to configure an ignored local TEST environment. Apply the reviewed schema migrations to the new isolated database before loading fictional fixtures or signing in.
- Use `npm run dev:staging` to run the TEST-connected portal locally. Check the deployed target and database contract separately before promoting a build.

## Company flow and record handoffs

| Handoff | Record and decision |
|---|---|
| Customer → Sales → Finance | Enquiry and customer registration. Sales coordinates clarification and Finance reviews the customer registration under the configured approval route. |
| Sales → Client and feasibility reviewers | Selected wizard inputs feed PRS and DVP review drafts. Client signs the exact PRS revision after row review. Required internal reviews and authorized baseline lock precede the separate project start decision. |
| Project → Engineering → Purchasing | The locked baseline supplies SAR, key parts and tentative BOM. Purchasing validates part and quote records. Engineering advances schematic and PCB work against applicable dependencies. |
| Engineering → Production → QA → Dispatch | Released design and firmware revision, BOM and test plan feed production. Record unit/lot identity and QA disposition before controlled dispatch. |
| Dispatch → Service → Client | Service receives shipment and as-built identity. Client workspace shows authorized project and delivery updates and opens released Vault documents, applicable visit reports or support tickets. |

See the [lifecycle roadmap](../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) for track applicability and [intake handoff](../04_Customer_Intake_and_Drafting/SCMS_Portal_Intake_Handoff.md) for field mappings.

## The project path

| Destination | Required behavior |
| --- | --- |
| Sales · Enquiries & Opportunities | Sales starts the enquiry, links the canonical customer and SOR where applicable, and creates or opens the opportunity. Authorized Operations can coordinate where configured. Project start remains a separate accountable decision after feasibility. |
| Requirements & Feasibility | Use one configurable graphical wizard inside the portal (currently seven steps). Use stable IDs from the 699-entry catalogue, concise parameter labels, and full questions in help. Send the selected scope and draft values to the canonical sheet. Keep original source references, review comments, controlled revisions and approval history. Require authorized sign-off and applicable customer evidence before freezing a baseline. |
| Project Analysis | With no project selected, show portfolio analytics and a quick project list. With one selected, highlight its current stage, handoffs, blockers, deliverables and saved progress. Show the shared Gantt with compact and expanded Day/Week views. Analysis and Requirements & Feasibility are separate tabs with the same project selected. |
| Department Work and Tasks | Department Work focuses on the selected project's authorized work. The Tasks page gives the same saved tasks across projects. Open Stage Work in place with tasks, assignee, due date, status, deliverables and reference files. Allow edits and decisions only for authorized roles. |
| Documents & Vault | Open a project-scoped preview first. Load the list as summaries, then registration details when opening a document and the full draft on Preview. Keep versioned originals available to authorized users. Provide explicit refresh and editable export. Vault stores actual document outputs: one PRS (CRS alias) plus separate applicable deliverables; intake and clarifications remain portal records, not duplicate default files. |

**Lifecycle and schedule.** Choose the track at the feasibility decision: hardware only, firmware only, software only, hardware + firmware, firmware + software on existing hardware, full stack, or ready-made deployment. Keep pilot intent separate. Use exact reused revisions and evidence. Generate eligible default tasks exactly once from the project's pinned TG-0–TG-9 configuration. Record stage decisions independently of task completion. Leads save task dates and effort within stage windows and dependencies. Surface conflicts, keep timer actuals separate, and use approved rates for effort costs.

**Requirements and handoffs.** Link customers and all other masters by exact authorized ID; ambiguous aliases remain unresolved. A Client baseline needs agreed values, confirmed department reviews and a customer evidence reference before an independent authorized Admin locks it. A controlled change request records impacts and affected revisions; reopening requirements creates a Draft revision and invalidates prior confirmations. For each project handoff, reference the exact donor fields and revisions, and record receiver acknowledgments, clarifications and due dates. Count only applicable mandatory fields; affected source revisions stale the corresponding acknowledgments.

See the [Client Portal and Service Handoff](../08_Client_and_Service/Client_Portal_and_Service_Handoff.md) for client screens, feedback triggers, Scan / Verify, visits and support.

### Project Analysis metrics and evidence

Project Analysis reads the existing project and stage register. Show planned versus actual stage duration using approved schedule windows and recorded stage events; use the dependency data to highlight blocking and critical-path delays where data is sufficient. Missing baselines or timestamps show as unavailable.

Link the existing Decision Log to applicable risk/FMEA rows. Record reviewed severity, occurrence and detection where the configured method uses RPN, plus 5W, mitigation owner, due date and closure evidence. Surface overdue mitigation without pre-populating a score.

For authorized QA views, show first-pass yield, rejection PPM and calibration expiry from applicable inspection, unit/lot and asset evidence. Define the denominator and reporting window and preserve retest history. Link Finance's scoped [project P&L](../06_Finance_and_Expense/Finance_Expense_Portal_Master_Plan.md#budget-rollover-advance-reconciliation-and-project-pl) for quote, estimates and actuals.

Source references include HW Project Tracker, Assembly Line Capacity, reviewed risk and FMEA registers, Process Rej PPM, MSA/SPC and Calibration List. Validate KPI inputs and permission scopes in TEST before claiming live acceptance.

## Operational workflows

| Area | Required workflow and controls |
| --- | --- |
| Purchasing, inventory and assets | Goods/services requests go to Procurement; approved quotations feed PO drafts with exact supplier, project and quotation revision revalidated at creation and release. Keep receiving, GRN, invoice matching, holds, issues, returns, transfers and asset custody traceable. Start a tentative BOM after baseline lock from explicit requirement-linked Parts; new Parts need Purchasing approval. Release only after Purchasing/part checks and the project gate. Consume stock once at authorized kit issue against the released BOM and allocations. |
| Finance and reporting | Travel/Reimbursement go to Finance; Purchase goes to Procurement first. Use one Finance category. Control budgets and transfers by period and independent approval; require receipts and posting/payment references for settlement. Separate forecast, commitment, actual and booked revenue, and avoid double-counting. Show conversion and margin only from traceable inputs. Admin owns company policy; Operations leads manage their scope within it. |
| Quality and manufacturing | Include quality criteria, supplier/receiving evidence, assembly, test and EOL genealogy, dispositions, NCR/CAPA, retest and controlled release/dispatch. Keep test evidence and certification project-specific. |
| Service/IT and recurring operations | Keep scoped ticket types and cross-department help within the canonical workspace. Share only permitted request details. Flag recurring candidates for human review. Version service catalogues and procedures; run configured recurring jobs once per interval on the backend. |
| HR/Operations and employee self-service | Include recruitment and onboarding, role/team and manager assignments, skills, training, policies, forms, personal requests, asset custody and released letters. Restrict confidential records and survey responses; bind acknowledgments to the published version and generate letters from approved templates and verified employee fields. |
| Registers and Smart Upload | Use one contextual create/upload/reuse flow. Common records and pre-project Enquiry/People records work without a project; lifecycle outputs require it. Global and role upload use the same parse → match → review → save flow with source provenance, ambiguity checks, private originals and retry-safe writes. Support SOR, BOM/datasheet, quotation/PO, and invoice/GRN handoffs with no automatic business approval. |

Use Settings for template, department, authorization and approved service/expense configuration. Verify the normal and restricted paths when retiring or changing features. Web and Android use the same authorized backend and versioned records; verify the clients separately.

## Draft order and source rules

1. Prepare **PRS** and **DVP** planning review drafts from the saved selected working requirements and available controlled evidence before client sign-off. Review selected rows with the client in the canonical specification sheet, record sign-off and required department reviews, then apply the existing authorized baseline lock. Align the drafts to that exact signed/frozen revision; any changed selected value requires corresponding draft refresh and review. Write readable parameter statements and retain stable source IDs. DVP is the test plan. Record execution results and retests separately.
2. Record **Key Part Analysis (KPA)**, the decided architecture or reuse path, and the linked tentative **BOM**. Use those records and the locked baseline for **SAR**. Label tentative items and missing inputs.
3. Generate applicable HSI, bring-up and test workbooks, wiring, unit evidence and downstream records only with the controlled schematic, layout, firmware, tooling and test evidence required by each template. Mark generated drafts **Draft / Unissued** until their own reviews and release are recorded.
4. Use the document-specific AIS140 reference layout with editable content, consistent fonts, margins and tables, and configurable header/footer metadata. Populate ID, author, revision, dates and approval from actual records.
5. Keep the canonical D01–D38 families and one versioned profile registry for role Vaults, manual uploads and draft choosers. Leads manage their permitted department profiles; new common or cross-department types need governance review. Preserve issued revisions and exact reuse lineage. Flag impacted drafts for reviewed regeneration when their sources change.

## Company management coverage

Provide the shared work, request and approval records below in the appropriate department workspace. Link detailed rules to their owning plan. A dashboard is a scoped view of those records and uses the same permissions as the underlying action.

| Department or audience | Work and handoff | Owning plan |
|---|---|---|
| Admin and management | Organization, roles, configurable policies and the company-wide FY view. Show intake, active projects, budget, billed, collected, committed and actual amounts with links to the underlying records. | [Master governance](SSM_ONE_MASTER_PLAN.md), [Settings](PORTAL_SETTINGS_IMPLEMENTATION_PLAN.md), [Finance](../06_Finance_and_Expense/Finance_Expense_Portal_Master_Plan.md) |
| Sales and client | Customer registration and approvals, enquiry, requirement intake and review, client sign-off, order/delivery updates and support. | [Intake](../04_Customer_Intake_and_Drafting/SCMS_Portal_Intake_Handoff.md), [Client and Service](../08_Client_and_Service/Client_Portal_and_Service_Handoff.md) |
| EHW, FW, SW and MECH | Applicable stage work, peer/lead review, cross-team handoffs, controlled engineering deliverables and evidence. Create purchase or expense requests from the relevant project or task. | [Lifecycle](../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md), [Engineering](../07_Lifecycle_and_Engineering/SSM_Unified_ENGG_Deliverables_Blueprint.md) |
| PUR | Request, quotation/source comparison, approvals, PO, receiving and invoice-match handoff. Link project and budget context where applicable. | [Department workflows](Department_Graphical_Automation_Workflows.md), [Finance](../06_Finance_and_Expense/Finance_Expense_Portal_Master_Plan.md) |
| EMF, MMF and QA | Work from the released design, BOM and firmware. Record applicable material/lot, production and test evidence, independent QA disposition and dispatch handoff. EOL is in EMF. | [Lifecycle](../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md), [Validation](../07_Lifecycle_and_Engineering/Hardware_Bringup_HSI_EOL_Jig_and_Validation_Specs.md) |
| HR/Operations | Employee directory, recruitment through onboarding, policy/training/forms, reviews and custody. Department expense requests enter the same Finance workflow as other departments. | [People](../03_HR_and_People_Operations/HR_Automation_Flow_and_Job_Profiles.md) |
| SIT/Service | Installation, visits, tickets, return/service history and applicable warranty. Link shipment, unit and approved visit evidence. | [Client and Service](../08_Client_and_Service/Client_Portal_and_Service_Handoff.md) |
| Finance | Review budget, requests, advances, approved actuals, supplier match and customer billing. Keep invoice issuance, payment, settlement and receipt collection distinct. | [Finance and Expense](../06_Finance_and_Expense/Finance_Expense_Portal_Master_Plan.md) |

### Task defaults and timing

Use the published track and department task templates to assign applicable stages, dependencies, owner role, reviewer, due-window basis and required evidence. Feasibility establishes approved project estimates. Apply configured working-day calendars and retain the pinned schedule revision. Each assignee sees today's work, overdue items and blockers; leads also see department queues, pending reviews and bottlenecks. Unassigned work stays visible for lead resolution. Policy timing, project estimates and actual elapsed time are separate fields. Use agreed defaults and review sourced proposals under [Settings](PORTAL_SETTINGS_IMPLEMENTATION_PLAN.md). Unknown timing stays open until an authorized owner sets it.

### Requests, expenses, review and audit

Keep one traceable chain from request to approval, fulfillment and financial posting. Start a request from its owning task, department or project where applicable. Route purchase requests to Procurement and direct expenses or advances through Finance. Calculate budget and project totals from authorized commitments, verified actuals and settlement events; link a PO and its invoice so they do not count twice. A task or draft does not itself create an accounting actual.

Review work and deliverables using the source record and exact revision. Generate editable drafts only from available evidence and route them for review. Keep approved outputs, originals and audit references discoverable in the [Shared Vault](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#6-shared-vault-organization-and-client-sharing). An audit export lists the applicable records, gaps and revisions. Preserve normal visibility restrictions in search, download and export.

### Dashboard readback

Employee home shows assigned work, timers and the status of submitted requests. Lead home adds department workload, exceptions and pending reviews. Finance and authorized Admin see company FY totals, with project/department filters and drill-through. Reconcile quoted, billed, collected, committed and posted amounts to their own sources. A dashboard must show missing inputs as unavailable and enforce the same scope as the register.

## Build and accept in order

Follow the [Portal Settings Implementation Plan](PORTAL_SETTINGS_IMPLEMENTATION_PLAN.md) for configuration scope, publishing, and platform acceptance.

| Build slice | Confirm before proceeding |
| --- | --- |
| Shared foundation and portal shell | Verify Admin, Sales/Operations, multi-department Lead, Member and Client boundaries, including independent approval and denied cross-scope file access. Check project context, save/reload, loading and empty states. |
| Project intake through work | Run one fictional enquiry through graphical selection and feasibility. Reopen the shared sheet, verify the selected scope, record only authorized approvals, and check the same project state across Analysis, Department Work and Gantt. |
| Controlled documents | Preview editable PRS, DVP and SAR from verifiable sources. Check baseline/version trace, missing inputs, authorized file access and reload persistence. Measure initial Vault requests and bytes separately from Preview and verify idle/focus does not trigger bulk loads. |
| Operational modules | Verify role-scoped workflows above, stale and duplicate retries, opening private originals where authorized, and audit read-back. Record environment, actor, stable IDs, saved state and visible result. Keep local, Shared TEST, Android and deployment acceptance separate. |

## Where the detail lives

- [Cross-platform master plan](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md) governs shared product, data and role policy.
- [Multi-track lifecycle and APQP roadmap](../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md) defines phase/stage mappings, dependencies and schedules.
- [Sample Data and Test Plan](../05_Testing_and_Sample_Data/Sample%20Data%20and%20Test%20Plan.md) owns the fictional fixture and cross-role coverage matrix. Keep protected AIS140 records and restrict cleanup to verified disposable TEST samples.
- [Project lifecycle roadmap](https://github.com/narendok/ssm-new-web/blob/main/docs/PROJECT_LIFECYCLE_ROADMAP.md) lists current project workflow decisions and open Shared TEST acceptance.
- [Drafting and document-control workflow](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md) owns document families, revision and release rules.
- [Web implementation plan](https://github.com/narendok/ssm-new-web/blob/main/SSM_ONE_WEB_IMPLEMENTATION_PLAN.md) contains implementation detail, regression checkpoints and historical evidence.

## Shared requirement-to-engineering flow

Follow the [canonical customer-baseline drafting flow](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#1-requirement-capture-client-sign-off-and-engineering-drafting): selected requirements and PRS/DVP review drafts -> row-by-row client sign-off and authorized baseline lock -> permitted engineering. Preserve explicit project start, applicability, Purchasing and release gates.

## Documents / Shared Vault UI placement

Extend the existing workspace. Desktop: collapsible/resizable folder tree (All, Unfiled, Shared with me, authorized folders), compact search/filter bar, multi-tag filters and summary list. Phone/Android: compact folder picker, list and filter chips rather than a split pane. Do not remove folder access on phones merely because the desktop tree is hidden.

Open a record to inspect its preview, revision/status, source and approval history. Show edit/download/share only when authorized; fetch the full draft only for the opened preview. Share offers a portal link for existing authorized recipients or the scoped client invitation defined by the catalogue. Clearly show recipient, exact revision, permitted action and expiry before an authorized user issues an invitation. Client review pages show only the shared payload and revision-specific decision flow. Copy-link is not a permission grant or approval.

Folder/tag settings and bulk move/tag actions remain capability-controlled, with visibility-impact review and recorded changes. Use the same document IDs from project/department screens. Keep explicit refresh, private originals and existing review/release gates. See the catalogue for control rules and Backend Contracts for Web/Android behavior. Planned UI only; no implementation acceptance is claimed.
Client sharing defaults to Sales coordination. Members see Prepare share request and the configured lead/manager confirmation state; authorized Sales leads/managers see Send invitation within their scope. Technical owners hand the client-safe revision to Sales unless explicitly delegated. Show actual sender, recipient and exact revision; the button never bypasses content approval or access checks.

## Project navigation, approvals and handoffs

Project Work lists authorized projects. Use the same stable project ID for Analysis, Inputs and department-specific quick actions. Analysis opens Readiness & Dependencies; Inputs opens Requirements & Feasibility. Dashboard shows the compact role-aware preview. Full Tasks owns the complete history and management. Dashboard approval details and the full Approvals page share the authorized queue and decision actions. Client sign-off stays in its scoped workflow. Record creation shows the configured record type, and only project-linked types require project/stage context.

Show recorded lifecycle progress by phase and use only saved task due dates for the dated timeline. Show unscheduled tasks and unavailable track/baseline explicitly. Keep the working-day Gantt as the lifecycle sequencing view. Project and own-department lenses use permitted data, and progress animation respects reduced motion.

Keep donor/receiver handoffs inside the Project Workspace. The compact summary uses saved dependency links and shows outstanding clarifications and stale acknowledgments. A focused project action opens the full packet. Version applicability and recipient profiles; reference the exact canonical record, field and revision rather than copying requirements, documents or BOM. Audit TBD, confirmed and approved Not Applicable separately. Changed source revisions stale only affected acknowledgments. Web-first rollout maps the source field dictionary, then adds shared packets and acknowledgments, reviewed pin-map import and optional export after ownership review. Android consumes the shared contract through a stacked or stepper UI. Details: [Web handoff plan](https://github.com/narendok/ssm-new-web/blob/main/SSM_ONE_WEB_IMPLEMENTATION_PLAN.md#6-december-2026--project-scoped-donorreceiver-handoffs-web-first).
