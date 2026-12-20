# SSM Finance & Expense Portal — Master Implementation Blueprint

> **Location:** `SSM-Planning/06_Finance_and_Expense/`
> **Interactive Visual Model:** [`Finance_Expense_Portal_Prototype.html`](../Reference/Supporting_Files/06_Finance_and_Expense/Finance_Expense_Portal_Prototype.html) (open directly in any browser to preview all role views, forms, FY dashboards, Activity Log, and PDF voucher printout without modifying production code)
> **Goal:** Upgrade the **Budgets & Expenses** module (`SharedBudgetPresentation.tsx` + `SharedBusinessWorkspace.tsx`) with audit-grade traceability, Amatya-inspired dashboards/controls, and clean Zoho Books accounting handoff—while preserving SSM's existing layout, project/supplier links, travel caps, and Android RPC compatibility.
>
> **Portability Note:** All new DB tables, RPC actions, and UI components (`ExpenseDetailDrawer`, `ExpenseAnalyticsPanel`, `ExpenseVoucherPdf`) are self-contained so they drop cleanly into the current sidebar (`Budgets & Expenses`) **or** can be mounted into a standalone fresh Finance portal with zero schema rework.

---

## 1. Exact Placement in the Existing Portal Layout

No new top-level sidebar clutter is needed. Everything upgrades inside **People & Organization → Budgets & Expenses** (`view === "budgets"` in `RoleAwareSidebar.tsx`):

```text
Budgets & Expenses (view === "budgets")
├── Top Header & Action Bar
│   ├── Period Switcher: [ This FY (Apr–Mar) | This Month | Last Month | All Time ]
│   ├── Currency Switch: [ INR | USD ]  (auto-shown when >1 currency exists in period + hidden-count note)
│   └── Actions: [+ New Request]  [Export CSV]  [+ Add Allocation (FIN/Admin)]
│
├── Section 1: KPI Summary Row (Responsive 1-row grid, with (i) formula tooltips)
│   ├── Card 1: Disbursed / Settled  (sub-lines: Requested total · Rejected total)
│   ├── Card 2: Approved Allocation  (FIN / Dept Leads / Admin)
│   ├── Card 3: Committed Reserves   (Approved, awaiting settlement)
│   └── Card 4: Available Balance    (Allocated - Committed - Settled)
│
├── Section 2: Collapsible Analytics Panel (recharts — FIN, Admin, Dept Leads)
│   ├── Chart A: Spend Over Time (Dual bars: Requested vs. Settled, grouped by raised date)
│   └── Chart B: Spend by Department / Request Type (Dual bars: Requested vs. Settled)
│
├── Section 3: Main Workspace Tabs [ Expense Requests | Budget Allocations | Travel Exceptions ]
│   ├── Filter Bar: Search (Ref / Requester / Purpose / Project / Supplier) · Status · Type · Dept
│   └── Requests Table (clicking any row opens the Request Detail Drawer)
│
├── Slide-over / Modal: ExpenseDetailDrawer (?expenseId=... deep-linkable)
│   ├── Row 1 Header: EXP-xxxxxxxx · Status Badge · Due Countdown · Action Buttons
│   ├── Left Column: Request Details + Project/Supplier/Travel Policy Breakdown + Approval Chain Stepper
│   └── Right Column: Immutable Activity Log (filter chips + Newest/Oldest + Remarks box)
│
└── Bottom Collapsible Settings (FIN / Admin / Dept Leads)
    └── ExpenseSettingsPanel (Categories incl. Statutory Payment · Services · Locations · Travel Policy)
```

---

## 2. Screen-by-Screen & Option-by-Option Specification

### A. New Expense Request Modal (`request_expense` in `SharedBusinessWorkspace.tsx`)
Preserves existing 3 request types and adds clarity & editability:

1. **Common Header Fields:**
   * **Department** (auto-locked for Members/Leads; selectable for Admin).
   * **Project (optional)** (searchable active projects; displays current stage `TG-0`–`TG-9`).
   * **Request Type (`requestType`):** `Travel` | `Reimbursement` | `Purchase`
   * **Finance Category (`category`):** Loaded from `get_expense_catalogue` (includes **`Statutory Payment`**, plus project-stage auto-suggestion).
   * **Currency (`currency`):** 3-letter ISO (`INR`, `USD`, etc.) — **never blended across currencies**.
   * **Required Date (`requiredDate`):** Defaults to today + 10 days (drives due-date badge: `<2d` Red, `<5d` Amber, else Green).
   * **Purpose / Justification (`purpose`):** Min 3 chars (mandatory).
   * **Evidence / Attachment Reference (`receiptReference` / `quotationReference` / file upload).**

2. **Type-Specific Options:**
   * **Travel (`travel`):**
     * Approved Location (`locationId` + city tier `metro`/`other`, or "Request unlisted location").
     * `travelStartDate` / `travelEndDate`.
     * Policy-checked itemized estimates (`travelTransportEstimate`, `travelHotelRate` × nights, `travelMealRate` × days, `travelLocalRate` × days).
     * Live preview: Trip Estimate vs. Advance Ceiling + automatic Policy Exception trigger (`travelPolicyExceptionReason` required if cap exceeded).
     * *Single Open Advance Guard:* Server blocks a second open travel advance until the prior one is settled/closed.
   * **Reimbursement (`reimbursement`):**
     * Aligns with HLPL's official claim templates (`Expenses Claim and advance pay request format template.xlsx`): sub-type selector (`Misc Expense` | `Outstation Tour Claim` | `Local Conveyance` | `Phone Bill`), `merchant`, `expenseDate`, `receiptReference`, and **Employee Official-Purpose Certification** checkbox.
     * *(Plan B option)* Itemised line-item rows (Date, Particular/Route, Party/KM, Bill No./Enclosed Yes-No, Amount — server-summed total).
   * **Purchase (`purchase` — operational PR / service spend):**
     * `purchaseKind`: `Goods / Materials` (`itemOrService`, `quantity`) or `Service` (`serviceCatalogueId`, `serviceAction`: New/Renew/Add Seats, `billingCycle`, `serviceSeats`, `serviceOwnerId`, `existingServiceReference`).
     * `supplierId` (optional approved Supplier link) or `supplierName` sourcing suggestion, plus `quotationReference`.
     * *Boundary:* Direct BOM procurement, Supplier qualification (`F-PUR-*`), RFQs, and PO issuance stay inside the **separate Purchasing / Product Delivery** module (`SharedProcurementWorkspace.tsx`). Finance only interacts when an operational purchase request needs budget approval or when a finalized vendor invoice / PO payment needs disbursement.

---

### B. KPI Cards, Period Filter & Charts (`SharedBudgetPresentation.tsx`)

| Element | Options / Formula | Visibility |
| :--- | :--- | :--- |
| **Period Filter** | `This FY` (1 Apr – 31 Mar IST; Jan–Mar maps to prior April's FY), `This Month`, `Last Month`, `All Time` | Everyone |
| **Currency Switch** | `INR \| USD \| ...` toggle (only shown if >1 currency exists in selected period) + note `"X requests in other currencies hidden"` | Everyone |
| **`(i)` Info Tooltips** | Explains exact calculation on every card/chart (e.g., *"Requested includes Pending, Approved, Settled, Rejected & Cancelled; grouped by raised date"*) | Everyone |
| **Disbursed Card** | Leads with **Settled/Disbursed (`actualAmount`)**; shows **Requested** & **Rejected** amounts underneath | Everyone (scoped) |
| **Allocation Cards** | `Approved Allocation`, `Committed Reserves`, `Posted Actuals`, `Available Balance` (from `budgetSummaries`) | Dept Leads / `FIN` / Admin |
| **Charts (`recharts`)** | **Spend over time** (Requested vs. Settled dual bars) & **Amount by department** (Requested vs. Settled dual bars) | Dept Leads / `FIN` / Admin |

---

### C. Request Detail Drawer & Activity Log (`ExpenseDetailDrawer.tsx`)

1. **Single-Row Action Bar (Role & State Gated):**
   * `Copy Share Link` (`?expenseId=<uuid>` — anyone authorized can open)
   * `Download PDF Voucher` (`jspdf` printout with **Amount in Words** in Indian numbering, approval chain, and metadata)
   * `Edit` *(Requester only; allowed ONLY in `Pending_*` before first approval or in `Returned`; locks permanently once any approver signs)*
   * `Cancel` *(Requester only; allowed while not terminal; reason required)*
   * `Send Back` *(Current reviewer only; moves to `Returned`; reason required)*
   * `Approve / Forward` *(Current reviewer only; blocks self-approval)*
   * `Reject` *(Current reviewer only; terminal; reason required)*
   * `Post Settlement` (`FIN` / Admin only when `Approved`)

2. **Visual Approval Chain Stepper:**
   * Shows every stage from creation (completed green, active amber, upcoming grey, returned/rejected red) with named reviewer once acted.

3. **Immutable Activity Log (Right Panel):**
   * **Filter Chips with Counts:** `All (N)` | `Approvals` | `Sent back` | `Edits` | `Payments` | `Cancelled` + `Newest first / Oldest first` toggle.
   * **Logged Events (DB-written only):**
     * `Raised` (type, amount, currency, initial route)
     * `Edited` (**exact old → new diff** per changed field: amount, category, requiredDate, purpose, etc.)
     * `Exception Cleared / Rejected` (travel cap review)
     * `Procurement Reviewed` (`PUR` forward)
     * `Dept / Finance / Admin Approved` (with linked `allocationId` & commitment note)
     * `Sent Back` (actor + step + mandatory quote reason)
     * `Resubmitted`
     * `Rejected` / `Cancelled` (mandatory quote reason)
     * `Settled / Disbursed` (`actualAmount`, `postingRef`, `evidenceRef`, `paymentMode`)
     * `Remark` (free-text participant comment at any time)

---

## 3. Cross-Department Flow, Cross-Checking & Approval Gates

```mermaid
flowchart TD
    R["1. Requester Submits<br/>(Travel / Reimbursement / Purchase)"] --> T{"Travel Cap<br/>Exceeded?"}
    T -- "Yes" --> EX["Pending_Policy_Exception<br/>(FIN / Admin clears exception)"]
    EX -- "Cleared" --> RT
    EX -- "Rejected" --> REJ["Rejected (Terminal)"]
    T -- "No" --> RT{"Request Type &<br/>Optional Dept Gate"}

    RT -- "Purchase (Goods/Service)" --> PUR["Pending_Procurement (PUR)<br/>Checks: item/qty, supplier master, quote"]
    RT -- "Travel / Reimbursement" --> DL["Optional: Pending_Dept_Review<br/>(Dept Lead checks business need)"]
    PUR -- "Forward" --> FIN
    DL -- "Forward" --> FIN

    FIN["Pending_Finance (FIN)<br/>Cross-checks: Exact Active Allocation<br/>(Dept + Project + Category + Currency + Dates)<br/>& Available >= Amount"] --> LIM{"Amount > financeLimit<br/>& Actor != Admin?"}

    LIM -- "Yes" --> ADM["Pending_Admin (Executive Admin)<br/>Final high-value sign-off"]
    LIM -- "No" --> APP["Approved<br/>(Atomic: committedAmount += amount)"]
    ADM -- "Approve" --> APP

    PUR & DL & FIN & ADM -. "Send Back (Reason)" .-> RET["Returned<br/>(Requester Edits & Resubmits)"]
    RET --> R
    PUR & DL & FIN & ADM -. "Reject (Reason)" .-> REJ
    R -. "Requester Cancel (Reason)" .-> CAN["Cancelled (Terminal)"]

    APP --> SET["Settled (FIN / Admin: post_expense)<br/>Checks: postingRef + evidenceRef + budget<br/>Atomic: committed -= amount, spent += actual"]
    SET -. "Accounting Sync (Zoho Books)" .-> ZOHO["Create Bill / Journal Ref<br/>(Keeps SSM as audit source)"]
```

### Role Visibility Difference (`PUR` vs. Other Departments)
* **Employee (`member` of any dept, including `PUR` member):** Sees only their own expense requests in `Budgets & Expenses` (`p.owner_id = mid`). Inside Purchasing (`SharedProcurementWorkspace`), `PUR` members with `records:create` create RFQs/POs; non-`PUR` employees cannot create POs and instead raise operational `Purchase` requests here.
* **Department Lead (e.g., `EHW`, `SAL`, `QA`):** Sees their own department's requests (`p.department_id = member_dept`).
* **`PUR` Lead:** Sees `PUR` department requests **plus** all org-wide operational `Purchase` requests currently at `Pending_Procurement` (to validate sourcing/suppliers before `FIN` approves budget).
* **`FIN` Lead & `Admin`:** See all org-wide requests, allocations, and financial dashboards.

### Key Cross-Checks Enforced at Database Layer (`mutate_business_workspace`)
1. **No Self-Approval / Self-Settlement:** `i.owner_id = mid` is always rejected (`SELF_APPROVAL_DENIED`), including for `FIN` Lead and `Admin`.
2. **Thin Boundary with Purchasing (`PUR`):**
   * Operational `purchase`-type expense requests pass through `PUR` Lead sourcing review before `FIN` budget reservation.
   * Direct BOM / production POs are created by Purchasing inside `SharedProcurementWorkspace` (`Supplier` + `Supplier quotation` → `Purchase order` → `Receiving`); Finance only steps in if a high-value PO requires budget/Admin sign-off or at final payment/invoice posting (`PO ↔ GRN ↔ Invoice` reference check).
3. **Exact Allocation & No Overdraft Cross-Check:** `FIN` must select an **exact matching `Approved` allocation** (`department_id`, `project_id`, `category`, `currency`, and `current_date BETWEEN startDate AND endDate`). Approval fails (`INSUFFICIENT_BUDGET`) if `amount > (allocated - spent - committed)`. Rejection/Cancellation of an `Approved` item releases `committedAmount`.
4. **Edit Lock Cross-Check:** Once any approval step (`PUR`, `Dept`, `FIN`, `Admin`) has been recorded, `edit_expense` is blocked at the DB layer unless a reviewer explicitly `Send Back` (`Returned`) the request.
5. **Double-Counting Prevention:** `post_expense` atomically subtracts `amount` from `committedAmount` and adds `actualAmount` to `spentAmount`.

---

## 4. Database & Code Changes Required

### New Migration (`ssm-new-web/supabase/migrations/..._expense_audit_and_lifecycle.sql`)
1. **New Table `public.business_item_activity`:**
   * Columns: `id uuid PK`, `organization_id uuid`, `item_id uuid FK -> business_items(id)`, `actor_id uuid`, `actor_name text`, `actor_role text`, `actor_dept text`, `event_type text` (`raised|edited|approved|sent_back|resubmitted|rejected|cancelled|settled|remark|exception`), `from_status text`, `to_status text`, `reason text`, `changes jsonb` (field diffs), `metadata jsonb` (`postingRef`, `actualAmount`, etc.), `created_at timestamptz DEFAULT now()`.
   * **Security:** `REVOKE ALL` from `anon, authenticated`; only `mutate_business_workspace` inserts; `get_business_workspace` returns rows filtered by `private.business_visible`.
2. **RPC Extensions (`mutate_business_workspace`):**
   * Add actions: `edit_expense`, `send_back_expense`, `cancel_expense`, `add_expense_remark`.
   * Update `request_expense`, `approve_expense`, `reject_expense`, `approve_travel_exception`, `reject_travel_exception`, `post_expense` to insert a `business_item_activity` record atomically in the same transaction.
3. **RPC Extension (`get_business_workspace`):**
   * Return `activity` map/array alongside existing `items` (non-breaking for Android `SharedBusinessScreen.kt`).

### Web Files (`ssm-new-web/src/`)
* `src/lib/business-workspace.functions.ts` — Add new Zod action literals & `activity` schema.
* *New:* `src/lib/expense-analytics.ts` — FY (`1 Apr–31 Mar IST`) calculation, currency separation, chart series builders, Indian Amount-in-Words formatter.
* *New:* `src/lib/expense-pdf.ts` — `jspdf` clean Approval & Payment Voucher generator.
* *New:* `src/components/ExpenseDetailDrawer.tsx` — Header/action bar, approval stepper, immutable Activity Log panel with filter chips.
* `src/components/SharedBudgetPresentation.tsx` — Period/FY filter, `INR | USD` switch, Disbursed-first KPI card, `recharts` dual-bar charts, `(i)` tooltips, row click to open drawer, CSV export.
* `src/components/SharedBusinessWorkspace.tsx` — Wire `Edit`, `Send Back`, `Cancel`, and `Remark` dialogs.

---

## 5. Phased Rollout

* **Phase 1 (Plan A — Core):** Activity Log table + new lifecycle actions (`send_back`, `edit`, `cancel`, `remark`) + `ExpenseDetailDrawer` + `This FY` & `recharts` charts + PDF Voucher & CSV export + `Statutory Payment` category.
* **Phase 2 (Plan B — Advanced / Scale):** Split `Processing → Disbursed` + partial/instalment re-requests, itemised reimbursement line-items, SQL-aggregated dashboard RPC (for 10k–20k+ rows), Excel `.xlsx` with clickable links, Zoho Books bill sync webhook, and Android `SharedBusinessScreen.kt` parity.

## Finance policy revision 1

**Status:** Draft for Finance review. **Owner:** Finance. **Effective date:** set on publication. **Scope:** budget alerts, advance aging, cost and margin alerts, three-way invoice matching and commercial terms. This draft supplies initial values for a new policy. If an organization already has a published policy, compare it before proposing a new revision and preserve its current settings until the change is approved.

### Initial settings

Read budget utilization alerts, advance aging bands, cost and margin alerts and invoice-match tolerances from [Master Settings](../01_Master_Architecture_and_Governance/SSM_ONE_MASTER_PLAN.md#configurable-settings-and-reference-updates). Finance proposes the values and configured approvers review the policy revision. The initial configurable values below are SSM starting points. The budget and aging values use the workbook examples. Before activation, publish the policy through the configured Finance review route. A missing rule is a configuration review item.

| Setting | Initial value and effect |
|---|---|
| Budget utilization | 80% warning and 100% critical alert against the approved budget baseline. Count commitments and actuals on a reconciled basis to avoid double-counting a PO and its invoice. The alert does not change the existing spending approval route. |
| Unsettled advance aging | 15 calendar days for the first aging alert, 30 for escalation, measured after the configured settlement due date. The due date itself follows approved travel and expense policy. |
| Cost and margin alerts | Flag BOM cost more than 10% above the approved baseline and a negative projected margin. Alerts open a review; commercial decisions use the existing approval route. |
| Three-way invoice match | Start with zero additional tolerance on billed quantity above the eligible approved and accepted balance, and zero positive unit-price variance from the approved PO. Compare cumulative bills to the remaining eligible quantity. Matched partial bills may proceed through ordinary approval. Apply currency rounding according to configured document precision. Exceptions require an authorized decision and audit reason. |

For invoice settlement, link the approved purchase order, eligible receipt or acceptance evidence and verified supplier invoice. Evaluate configured quantity and price tolerances against the recorded policy revision. Place unresolved mismatches on hold. Any permitted exception requires its reason and an authorized decision before payment.

### Configurable credit, delivery and supplier advances

Use configurable payment presets and party defaults, following the organization, contact and transaction model documented in [Zoho Books payment terms](https://www.zoho.com/in/books/help/settings/payment-terms.html). Use a separate expected delivery date on the PO, as illustrated by [Zoho Books purchase orders](https://www.zoho.com/us/books/help/purchase-order/basic-functions.html).

| Setting | Starting value and options |
|---|---|
| Customer and supplier credit | Net 30 calendar days is the organization starting suggestion. Enable separate Sales and Purchasing defaults. Offer Due on Receipt, Net 15/30/45/60/90, end of month, end of next month and custom terms. Define the base date by policy and contract. Default to invoice date for customer credit and supplier invoice date for supplier credit if the approved terms specify no other base. |
| PO delivery | Suggest 30 calendar days from PO issue for a new draft. Supplier quotation, contract or approved PO delivery date can replace the suggestion. Keep planned date, committed date and actual receipt distinct; permit applicable line or shipment schedules. |
| Supplier advance | Start with no automatic advance suggestion where verified terms are absent. Configure none, fixed amount, percentage or milestone instalments by supplier or transaction. Record currency, calculation base, trigger, approval and how the advance is applied to the remaining invoice balance. |
| Scope and override | Use the approved transaction terms first, then the approved customer or supplier terms, then the organization suggestion. Allow category or sector presets only where configured. Show the source on the draft and route exceptions through the existing approval matrix. |

Save the credit rule, lead time, advance terms, resolved dates and source revision with the approved transaction. A change to a preset applies to future drafts. An approved PO, invoice or contract changes only through the existing amendment process.

Finance SOP reference: Customer billing verifies the customer PO or contract, credit term and delivery evidence before invoice issuance and accounting entry. Supplier payment follows separate verification, authorized approval and accounting review. A configured preset fills draft values and leaves those decisions in their existing route.

### Review, publication and audit

Finance prepares the draft and reviews the configuration preview against representative budget, advance and invoice records. Show the change from the currently published revision, affected scopes, and proposed effective date. The configured authorized approver records a decision before publication. Audit author, reviewer, publisher, effective date, rationale and changed settings. A revision is immutable after publication. Follow-up corrections use a new revision with the same review route.

Pin each evaluated transaction to the policy revision used for its decision. Do not silently recalculate approved or settled records. Re-evaluate an open item under a later revision only through an authorized, recorded review. If an organization needs a scoped override, publish its applicability and values explicitly. Missing or ambiguous configuration goes to review.

### Acceptance before activation

- Show warning and critical alerts at the configured budget thresholds, without double-counting a commitment and its invoice.
- Compute advance aging from the configured settlement due date and stop aging after settlement.
- Compare cost and margin against the approved baseline and distinguish an alert from an approval or hold.
- Verify that an eligible partial invoice follows the normal route. Hold overbilling, positive unit-price variance above policy, missing receipt evidence and unmatched items. A hold release requires authorized reason and approval.
- Read back the published revision and confirm existing evaluated records still show their original policy revision. Verify authorized edit, approve and publish actions in the test environment.

## Budget rollover, advance reconciliation and project P&L

Configure the applicable FY/quarter boundaries, rollover rule and approvals. Close each period against its approved allocation and publish an authorized carry-forward or new allocation. Preserve prior snapshots. Use the Finance policy alerts with the existing spending decision route.

Link each advance request, disbursement, receipts and settlement to the same advance reference. Check for an unresolved duplicate before new disbursement. Route permitted exceptions to authorized review. Show outstanding amount and aging from the approved settlement due date. Keep reimbursements, advances and actual settlement separate.

Project P&L uses approved quoted revenue from Sales, the versioned feasibility estimate, and ledger-backed actuals. Track PO commitments separately from paid or posted costs so an invoice cannot count twice. The scoped view compares quote, estimated cost and actual cost, shows gross margin and cost variance, and links the approved BOM, tooling, expenses and lab inputs. Apply approved costing/aging settings. Keep internal costs out of client views.

Source evidence: Finance SOP, Expenses Claim and advance pay request template, Company and Process KPI workbooks, Purchase Requisition form and Supplier Performance scorecard. These sources inform the workflow and do not replace approved policy or accounting records.

## Expense posting and historical readback

Post actuals requires an explicit verified amount, posting reference and receipt evidence. Leave the amount blank until verified. Keep allocation approval independent of individual expense settlement. Restrict receipt and activity visibility to authorized readers. Voucher uses the exact settled amount, currency, evidence ID, posting fields and recorded reviewer names; absent names remain unknown. A record deep link opens only a visible shared expense and preserves historical project references without offering archived projects for new requests. Default required-date suggestion is ten calendar days from the Asia/Kolkata business date; countdown is informational and does not affect approval. Use the existing Finance queue for HR and department entry points.
