<a id="source-20"></a>
<a id="source-20-sample-data-and-test-plan"></a>
# Sample Data and Test Plan

**Status:** Canonical fictional sample and live-demo acceptance plan; updated 15 November 2026. The inventory Part/opening-balance pack below is deployed to Shared TEST as explicitly fictional fixtures; the broader lifecycle/profile pack remains planned unless a section says otherwise.
**Authority:** [SSM One Master Plan](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md); lifecycle context: [Electronics Multi-Track Lifecycle and APQP Roadmap](../07_Lifecycle_and_Engineering/Electronics%20Multi-Track%20Lifecycle%20and%20APQP%20Roadmap.md). This document owns only fictional fixtures, reset boundaries and repeatable test scenarios. Older crosswalk passages below are historical context and do not supersede the active lifecycle roadmap or master.

## Shared TEST data retention and acceptance

Keep the minimum active synthetic records required for role and workflow coverage. Keep AIS140 projects, frozen baselines, linked SOR and controlled originals, and the PRS/DVP/SAR drafts used by current verification. Archive an unnecessary sample only after checking linked records and evidence. Confirm duplicate drafts and unused objects by identity and reference before deletion. The deferred-SOR example and linked opportunity were archived on 19 December.

On the Free plan, avoid repeated bulk reads. After access returns, verify AIS140 Sales Save → Reload, role scope, and the Vault previews in the inbuilt browser. Record the request count and transferred bytes on Vault open, idle/focus, Preview and reload. Use the [Web lifecycle roadmap](https://github.com/narendok/ssm-new-web/blob/main/docs/PROJECT_LIFECYCLE_ROADMAP.md) for the open gates.

<a id="source-20-purpose-and-boundaries"></a>
#### Purpose and boundaries

Auto-drafting acceptance is owned by the [consolidated generation and role Docs Vault plan](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#delivery-and-acceptance). Add a fictional portfolio covering the ten customer-data profiles, applicable deliverables in every TG-0–TG-9 phase, common/operational documents for all configured roles, one lead in multiple departments, genuine sample original files and audit checklist links. Exercise company/lead/policy/source changes, stale drafts, preserved manual edits, superseding revisions, expiry and denied access. Keep results, signatures, certification and business acceptance distinct from generated drafts. Missing profile/stage/question mappings remain explicit gaps rather than invented data.

Define a small, linked dataset for demonstrating and testing SSM One across web, Android, and backend. Every fixture is synthetic and visibly marked `DEMO_ONLY`. This plan defines the intended sample contents and lifecycle; it does not seed a database or authorize production data changes.

Use the master plan's department registry, access rules and terminology. The nine-stage examples below are preserved historical references. The current hierarchy is **Project → fixed Phase TG-0–TG-9 → configured Stage → Task**, with track/variant applicability applied to that graph. Active department labels initially are **SAL, EHW, FW, SW, MECH, PUR, QA, EMF, MMF, FIN, SIT, HR/OPS**; the registry and role assignments are configurable. **EMF** handles electronics box-build using outsourced PCB assemblies; **MMF** handles mechanical manufacturing and the confirmed enclosure/3D stages; in-house PCB assembly is out of scope. FW and SW are the active software department labels.

RACI describes work responsibility only. It never grants record access, approval authority, or signing rights. Access is checked independently using authenticated identity, organization membership, project/record scope, and capability. A project pins the approved responsibility-matrix version; future departments can be added through configuration without changing lifecycle stages.

## Current demo pack for role actions and lifecycle automation

**Pack key:** `SCMS-ROLE-LIFECYCLE-2026-11-10-v1`. This section governs new sample implementation and supersedes conflicting older starting states, nine-stage examples and hard-coded role/task assumptions below. Keep old manifests and historical records versioned; load this pack with its own deterministic entity keys. Link current fixtures to existing LC2 scenario keys without overwriting user-created work. Resolve current display names and assignments from the fixture's configured roster, not names copied from old narrative examples.

**Initial implementation checkpoint, 10 November:** the seven-track entry-stage slice is loaded and save/reload verified in browser-local TEST. Its manifest records the actual saved counts and selected Settings revision. Remaining later-phase, document/profile, original-file, supplemental-scenario, shared TEST and Android coverage stays planned. See the web implementation plan for runtime details; loading a fixture does not complete its business walkthrough.

### Running-company walkthrough scenarios

Use the [DEMO_ONLY seed pack](../Implementation_Data/SCMS_Full_Lifecycle_Demo_Seed_Pack.json) to inspect these examples. The current fixture configuration controls department routing and stage applicability.

- Master intake: customers DEMO-CUS-001 and DEMO-CUS-002, suppliers DEMO-SUP-001 and DEMO-SUP-002, and sample inventory with opening balances.
- Sales: DEMO-ENQ-01 demonstrates guided requirements and a Draft SOR with no final value. DEMO-OPP-01 demonstrates configured feasibility routing.
- Lifecycle: compare hardware only, hardware plus firmware, full stack with EOL serialization, software only, and ready-made deployment. The track and stage values in the seed are fixture inputs.
- HR: sample job and internship vacancies link to JP-01 and JP-02. The sample intern pathway connects DEMO-OFF-DEMO-001 to DEMO-INT-DEMO-001.

### Canonical employee and organization-chart sample roster

This plan owns the reusable fictional employee roster used to exercise profile, department-role, lead-routing and task-assignee behavior. The [master plan](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#department-ownership-and-multiple-lead-roles) owns the organizational-chart level meanings and Settings rules; this roster assigns fictional people to sample department roles without redefining those rules. Runtime implementations must load the roster from the shared fixture source `ssm-new-web/src/lib/demo-organization-roster.ts`; do not maintain parallel employee lists in profile cards, team views, login previews or directories. A fresh portal build should import this fixture contract and keep its `DEMO_ONLY` marker visible. Browser-local fixtures remain separate from authenticated Shared TEST people and never seed production.

Use the 12 internal departments only: SAL, EHW, FW, SW, MECH, PUR, QA, EMF, MMF, FIN, SIT and HR/Operations. `CLIENT` is a separate portal audience entry, not a company department; exclude it from internal RACI, department lead and organization-chart counts. EOL testing roles belong to EMF; the historical TST department is not a current roster department. Provide one fictional lead and only the minimum additional profiles needed to exercise each department's real work and task types. Include sample holders at all four canonical org-chart levels in EHW, and other levels only where useful for that department. MMF owns enclosure/3D manufacturing roles. Preserve multi-department access as separate role assignments for a person, not duplicate employee profiles.

Each sample person has a stable fixture key, employee code, display name, department/role, hierarchy level, reports-to fixture key, skill tags, synthetic work email on a reserved example/test domain, clearly non-callable demo phone, and a separate fictional emergency contact. Clearance/facility access values are `Not recorded` unless an explicitly fictional policy fixture is being exercised. Never put real personal data, usable telephone numbers, credentials or copied employee contacts in the fixture. Profile values, role-membership assignments and RACI/accountability remain distinct: this roster supports demonstrations; organization Settings remains the live authority for who owns which department and task.

**13 November live-vs-fixture boundary:** the browser-local roster in `ssm-new-web/src/lib/demo-organization-roster.ts` is canonical only for local demo fixtures. It must never be used as a fallback for an authenticated Shared TEST member. Shared TEST currently has no employee profile `business_items`; authenticated profile fields therefore correctly display `Not recorded` until an authorized member profile is actually configured. A read-only membership audit found generic department placeholder roles with null hierarchy levels and no configured permissions; EMF's EOL Testing role has no assigned member. These rows do not establish the planned L1–L4 organization chart or real lead-to-person routing. Do not map by display name or infer employee identity from department. Keep the incomplete live configuration visible as a gap and verify a proper Settings save/reload before claiming role-based assignment works. Local roster tests require unique fictional display names distinct from role titles; MMF's L1 fixture uses `Neeraj Banerjee` with role title `Mechanical Manufacturing Lead`.


Every employee and contact row is visibly marked `DEMO_ONLY`; no demo profile may appear verified, be used to authorize a task/gate, or overwrite a live profile. Stable fixture keys and reserved sample identifiers allow reset/reload and use in a newly built portal without depending on display-name matching. Regression checks must compare team/persona/profile/directory views to this one roster and assert the L1–L4 meanings, 12-department scope, EMF EOL ownership, and non-callable contact placeholders.

### Shared sample configuration and provenance

Snapshot the chosen company, department/role assignments, lifecycle revision, stage RACI, default task definitions, deliverable/profile mappings, branding and policy versions into the pack manifest. Retain each entity's saved UUID, fixture key, environment, source references, owner, assignee, actor, revision, expected status and replay identity. Store actual loaded counts; do not force 110 stages, 477/478 tasks or a fixed department count if Settings has changed. Never generate a second configuration catalogue just for demonstrations.

Provision fictional Admin, lead/member pairs for every active department, document-controller capability, scoped client accounts for two different customers, a viewer and an unmapped employee. Add one multi-department lead, one authorized alternate reviewer and one inactive/replaced lead. Assign department responsibilities through Settings; CFT/PM belongs to Operations. Service/IT grouping preserves separate ticket responsibilities. Every relevant active role/profile/stage must have a sample or a recorded coverage gap. Keep credentials out of documents and fixture files.

Maintain two independent fixture modes: **walkthrough** starts from an unsent enquiry/internal request with no Project or selected engineering track; **checkpoint** opens a later phase with clearly labelled synthetic prior history and pinned source versions. Prefer real TEST actions during a walkthrough. Checkpoint history is seeded simulation, not proof those approvals/tests were executed. Never present seeded signatures as human decisions or use checkpoint status as live verification evidence.

### Seven technical track demonstrations

| Scenario key and intended post-feasibility track | Fictional project/story | Distinct required demonstration |
|---|---|---|
| LC2-P01 · `hardware_only` | Internal harness continuity/EOL jig | Internal requester and accepted scope; schematic/layout/BOM, outsourced PCBA and MMF fixture; QA verification and asset handoff. No default FW/SW development |
| LC2-P05 · `firmware_only` | Firmware defect correction on an existing controller | Exact existing board/HSI/build reference; defect → scoped requirements → patch/review/regression → candidate release. No new PCB or manufacturing branch unless explicitly required |
| LC2-P07 · `software_only` | Internal service application | PRD/SRS, role permissions, API/schema, implementation/security/integration, staging/rollback and release; no mandatory PCB/BOM/assembly |
| LC2-P03 · `hardware_firmware` | Client fleet-tracker PoC | Customer requirement → hardware/firmware interfaces → board bring-up → firmware integration → QA and client feedback. PoC approval never authorizes production automatically |
| LC2-P09 · `firmware_software_existing_hardware` | Existing device connectivity upgrade | Existing platform pinned; FW/cloud payload contract, simulator, compatibility, joint validation and coordinated releases; no new hardware design by default |
| LC2-P04 · `hardware_firmware_software` | Client vehicle gateway pilot | Parallel EHW/FW/SW and applicable MMF/PUR/QA/EMF work; exact interface/asset revisions, integration, field pilot, applicable production and service handoff |
| LC2-P08 · `ready_made` | Existing-product configuration and deployment | Fit/gap, existing released product/configuration, order/fulfilment, installation, verification and support; no automatic custom engineering from product contents |

The track column is the scenario's intended choice after an authorized feasibility decision; it is not preselected in the enquiry. Internal/client origin, new/variant/change intent, PoC/pilot/production purpose and certification applicability are independent dimensions. Use reviewed variants to cover them rather than multiplying unrelated copies. Add LC2-P06 as the production/reconciliation checkpoint, LC2-P10 as the uncertain multi-domain research case, and LC2-P02 as the declined enquiry/opportunity with no Project. Correct any old LC2-P10 example that pre-creates a Project while feasibility is pending: its future project key is reserved metadata only until start is authorized.

For each track retain the ten-phase overview, calculate applicable configured stages/dependencies, and show omitted stages with a reason. A software-only or ready-made project must not be forced through irrelevant fabrication, homologation or manufacturing work merely to fill every phase. Cover every phase through the overall portfolio and every applicable phase/stage in each track. Certification is a conditional branch with real applicability review, not a default successful certificate.

### Role actions and linked record types

| Role/function | Positive action sample | Related record/profile examples and negative case |
|---|---|---|
| Admin/configuration owner | Save lifecycle/role settings, preview impact and create new defaults revision | Company, department, stage/default task/RACI; old project stays pinned; ordinary member cannot configure global authority |
| SAL lead/member and scoped client | Capture/clarify enquiry, dispatch to Opportunity and selected feasibility reviewers | Customer, Enquiry, Opportunity, SOR/requirements, clarification, scope and quote input; another client cannot read it; Project/track unavailable before decision |
| Operations/CFT/PM | Coordinate readiness, charter/PMSS, risks and phase review | Charter, PMSS, risk, handoff and gate-review records; CFT is not an extra department; no bypass of engineering/QA decisions |
| EHW lead/member | Prepare requirements/design, BOM and linked sourcing handoff | PRS, KPA, Schematic, BOM, Gerber release, review/change; native original plus generated cover; future-stage upload and unrelated-department edits denied |
| FW lead/member | Prepare SWRS/HSI, implementation task, smoke/regression and release candidate | Firmware specification/design, test plan/report, Firmware release and change; developer cannot provide required independent review |
| SW lead/member | Prepare requirements/contracts, implementation, test and deployment candidate | PRD/SRS, API/payload/UI review, software FMEA, security/test/release; unauthorized production deployment not implied by a saved draft |
| MECH/MMF lead/member | Review assigned geometry, clearance, tooling and part/assembly work | STEP clearance, CAD original, FAI, tooling, dimensional/leak plan/report and WI; confirmed enclosure/3D stage ownership remains MMF |
| PUR/stores/dispatch | Receive goods/service request, compare suppliers, PO/receiving and packing | Supplier, Part, Purchase request/order, quotation, GRN and serial manifest; unqualified supplier/held stock block the corresponding action |
| EMF lead/member | Use released inputs for outsourced-PCBA acceptance and assembly/build trace | Traveler/build, PFD/PFMEA/control plan, startup, checks, maintenance and lot/serial records; no simulated in-house SMT process |
| QA/reviewer | Review evidence, request correction, decide permitted independent gate | DVP&R, IQC/IPQC/FQC/PDI, NCR/8D CAPA, PPAP/PSW and certificate index; blank template or absent actual result cannot pass a gate |
| FIN lead/member | Review direct travel/reimbursement, procurement-linked payment and budget/quote inputs | Expense, budget, invoice, settlement and financial summary; self-approval and unrelated HR/client access denied; no real payment |
| HR/Operations lead/member | Prepare people/competency/policy/operational readiness | Training, skill matrix, onboarding, controlled letter/policy, review/acknowledgement; protected employee details excluded from general project views |
| SIT/Service/IT/facilities | Create ticket, dispatch scoped help, record visit/RMA and recurring issue | Ticket/help response, service draft, backup/access/DR check, EHS/service register; help does not grant full access or silently close a ticket |
| Document controller and reviewer | View exact canonical revision, review pending draft and compile scoped audit coverage | Master document index, role vault and checklist/manifest; unissued Draft is never completed audit evidence |
| Multi-department lead/alternate/viewer | One account handles two assigned departments, alternate reviews when independence requires | No copied person/records; denied third-department access; replaced/inactive actor loses future authority while attribution remains |

---

> **Historical Reference:** Pre-November 2026 9-stage narrative examples have been archived to [99_Archive/Sample_Data_Historical_9Stage_Reference.md](../99_Archive/Sample_Data_Historical_9Stage_Reference.md).

Demo refresh replaces only a validated manifest-tagged fictional sample pack atomically. Verify saved-state readback before retiring preceding fixtures. Keep credentials private and browser-local demo evidence separate from authenticated shared acceptance.
