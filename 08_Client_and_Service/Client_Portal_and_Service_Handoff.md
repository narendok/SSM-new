# Client Portal and Service Handoff

This plan covers customer-facing records, stage visibility and service actions. The [Master Plan](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md) owns shared authority. The [intake handoff](../04_Customer_Intake_and_Drafting/SCMS_Portal_Intake_Handoff.md) owns technical input bindings, and the [Vault workflow](../09_Documents_and_Vault/Customer_Baseline_Auto_Drafting_All_Departments_Native_Upload.md#6-shared-vault-organization-and-client-sharing) owns sharing and revision control.

| Entry or event | Client experience | Shared record and owner |
|---|---|---|
| Sales invites customer | Open the scoped registration link, enter company or individual details, and respond to clarification | Sales reviews registration and duplicates before Finance approval. Keep submitted records pending until the configured approval route completes. Existing customer IDs are reused after authorized resolution. |
| Requirements are requested | Complete the guided technical inputs and see selected spec rows, clarifications and the exact revision for sign-off | Sales coordinates. Department owners review their assigned questions. Client sign-off precedes internal baseline lock and the separate project-start decision. |
| Project and order updates | Home shows projects, next actions and recent updates. Project detail shows client-visible stages, remarks and inputs. Orders shows production quantities, dispatch, estimated delivery, approved order values and invoices. | Reuse canonical projects, order lines, shipments and invoice IDs. Approved users within a client company see their scoped company records; individual customers use the same workspace with their own scope. |
| Scan / Verify | Use the central action to scan a device or document code, or type it manually | Resolve serial/IMEI or document code to the authorized recorded item and revision. Show only permitted fields. A lookup does not change device or document state. |
| Project completion and installation | Offer journey feedback after client acceptance of the completed project. Offer service feedback after confirmed delivery or installation, using the applicable trigger. | Link response to project and event. Use configurable deadlines and existing reminders. A complaint goes to the Service ticket flow. |
| Site visit, testing or inspection | Open the client-visible visit report or MOM and receive the existing app notification when it is published for the project. | Assigned Service or Hardware/R&D staff capture readings, observations and evidence. An editable report draft uses that visit record. Authorized review and sharing govern the client-visible revision. |
| Copy visit update for email | Staff can copy a subject with project name and MOM heading, plus the approved client-visible body, and paste it into the project email thread | The portal records the approved visit report. The staff member sends email manually using the existing mail workflow. |
| Issue or complaint | Signed-in clients create and track a ticket. Sales can share a scoped ticket link when contacted directly. | Service owns ticket routing, assignment, warranty or RMA disposition and closure. Attach authorized project, shipment and device links as available. |

Web and Android use the same role checks, project scope and revision IDs. Android places Scan / Verify in the centre of the client workspace and shows compact actions and timeline cards. Web can present the same data with wider tables and filters. Platform-specific behavior belongs in the existing implementation plans.

## Acceptance

Verify company and individual scope, pending customer approval, client sign-off bound to the correct revision, dispatch-to-device trace, code lookup with and without access, feedback trigger timing, approved MOM readback and manual copy, and ticket creation/routing. Verify each platform against the shared backend before marking the feature ready.

### Department assistance and assigned assets

Service/IT retains ticket ownership and closure. Send the selected department only the permitted question summary and ticket reference; its designated lead responds in the same handoff. Link client assets through the canonical recorded assignment and valid scope. Missing assignment evidence stays unresolved.
