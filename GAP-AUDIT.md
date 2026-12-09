# Vibe Marketing ERP 2.0 — Gap Audit

**Audited against:** `.claude/blueprint.txt` (the "Vibe Marketing ERP 2.0 — Complete Blueprint", v1.0)
**Date:** 9 December 2026
**Codebase:** `index.html` (single-file React app) + `api/*.php` (PHP backend) + local dev sync server
**Method:** blueprint read in full; each module/phase cross-checked against the source. File/line references are to `index.html` unless a path is given.

> **Legend:** ✅ Done (works to the spirit of the spec) · 🟡 Partial (present but not to the depth/fidelity the blueprint asks) · ❌ Missing (not implemented)

---

## 0. Headline findings

1. **Deployment:** None of this is live. The build runs only in the local dev preview. Phases 3–8 sit on the local `erp2` branch; the GitHub push has been blocked, so **app.vibemarketing.in does not have this code.** "Deployed here" = this machine only.

2. **Architecture divergence (the biggest gap):** The blueprint mandates *"one central relational database"* with *"all business logic and permissions enforced by the backend"* and states plainly: *"Hiding a button in the frontend is not sufficient security."* The actual app is a **single-file React SPA that stores data in the browser (localStorage) and syncs to a generic key-value `records` table** (`api/sync.php`) using last-write-wins. Most validation and business logic run in the **frontend**. Backend enforcement exists but is **partial** (role-based read filtering + step-up auth on payment endpoints). This is a foundational deviation, not a feature gap — it affects every module's "Definition of Done: feature works in frontend **and backend**… role permissions tested… audit trail recorded."

3. **Functional coverage is high at an SME level.** The day-to-day operational workflow the business runs on — leads → quotation → proforma → tax invoice → payment → campaign → profitability — is present and working. The gaps are concentrated in (a) enterprise accounting depth, (b) backend security/governance, and (c) a few document-lifecycle features.

---

## 1. Business rules & pricing (Blueprint §2)

| Rule | Status | Evidence |
|---|---|---|
| Rental = vehicles × days × daily rate | ✅ | `orderMath` (~733); campaign form computes live |
| Minimum rental ₹2,000/van/day, enforced | ✅ | `minRental: 2000` (2898); block + reason at 2922–2923, 3289–3290 |
| Below-minimum needs approved exception + reason | ✅ | approval queue (~2999–3008), `belowMinReason` (3290) |
| Admin-configurable rate cards (local/outstation) | ✅ | `RateCardSheet` (2949), `rateLocal`/`rateOutstation` |
| Fabrication per vehicle, variable | 🟡 | per-campaign fabrication + per-van rate card (2971); **not** independently editable per-vehicle within one campaign |
| GST 18% default, configurable | 🟡 | 18% applied; GST toggle per campaign. Tax **treatment/place-of-supply engine** is simplified (see §7) |
| Discount approval: manager within limit, admin beyond | ✅ | `discountLimitMgr` (2902), `approverNeeded` (2932), admin-configurable |
| Payment: 100% / 50% / custom milestones | ✅ | advance % + schedule on campaign |
| Quotation revisions versioned; issued docs preserved | ❌ | No version history; editing a quote overwrites it. Blueprint §2/§7 require preserved revisions |
| Never silently change a sent quote/proforma/posted invoice | 🟡 | Posted financial docs are largely append-only, but there is no hard server-side lock |

---

## 2. Roles & permissions (Blueprint §3)

| Item | Status | Evidence |
|---|---|---|
| Roles: Admin, Manager, Salesperson, Finance | ✅ | `ROLES` (577); `money:false` for Salesperson |
| Role-specific dashboards | ✅ | Home/CEO/sales views vary by role |
| **Backend-enforced permissions** | 🟡 | Partial: `SALES_READ` read-filtering + role step-up on payment/Razorpay endpoints (`api/sync.php`, `api/payments.php`, `api/razorpay_link.php`). Most of the permission matrix is **frontend-only**, which the blueprint explicitly says is insufficient |
| Full permission matrix (§3 table) | 🟡 | Behaviour matches at the UI level; not all cells are enforced server-side |

---

## 3. Module 1 — CRM & leads (Blueprint §4)

| Item | Status | Evidence |
|---|---|---|
| Lead sources (web, ads, social, WhatsApp, phone, referral, manual) | 🟡 | Manual + source tagging present; live API capture from ad/social platforms not wired |
| Lead fields (identity/location/requirement/commercial/ownership/history) | ✅ | lead model + activity timeline |
| Duplicate detection (mobile/email/company) with warning | ✅ | `api/lead_check.php`; warn-before-create |
| Controlled merge preserving history | ❌ | No merge function |
| Round-robin allocation among eligible staff | ✅ | round-robin assignment present |
| Immutable assignment history + manager override w/ reason | 🟡 | Assignment + override present; history not immutable (client data) |
| Unassigned queue + manager alert | 🟡 | Queue concept present; alerting depends on notifications (§16) |
| Lead pipeline stages | ✅ | `LEAD_STAGES` |
| Lost-lead mandatory reason | ✅ | close reason captured |

---

## 4. Module 2 — Follow-up & sales automation (Blueprint §5)

| Item | Status | Evidence |
|---|---|---|
| Record call/WhatsApp/email/meeting activities | ✅ | activity log |
| Next follow-up date/time + reminders | ✅ | follow-up scheduling |
| Overdue escalation to manager (configurable SLA) | 🟡 | logic present; escalation delivery gated on WhatsApp/email provider |
| Prevent ordinary users deleting history | 🟡 | frontend gating; not server-enforced |
| Full lead/customer timeline | ✅ | timeline view |
| Salesperson dashboard widgets | ✅ | sales view |
| Automation thresholds configurable | 🟡 | several thresholds in settings; not all triggers live without provider keys |

---

## 5. Module 3 — Customer management (Blueprint §6)

| Item | Status | Evidence |
|---|---|---|
| Central customer profile (from lead or manual) | ✅ | customers (stored as `vendor` kind) |
| Multiple contacts / billing & campaign locations | 🟡 | single primary contact + address; multi-contact/multi-address not modelled |
| GSTIN & tax/billing details | ✅ | GSTIN, state/place-of-supply fields |
| Customer history (quotes/proformas/invoices/payments/campaigns) | ✅ | customer ledger (7420) |
| Outstanding balance & payment history | ✅ | receivables/ageing |
| Repeat-business / lifetime revenue report | 🟡 | customer value shown; dedicated CLV report limited |

---

## 6. Modules 4–5 — Quotation, proforma, tax invoice (Blueprint §7)

| Item | Status | Evidence |
|---|---|---|
| Quotation creation with full inputs + branded PDF | ✅ | campaign/quote form; PDF generation |
| Unique quotation number & date | ✅ | `qtNo` (e.g. QT/26-27/001) |
| Proforma from accepted quotation, linked + unique ref | ✅ | proforma stage, numbered |
| Tax invoice ≠ proforma; GST rules applied | 🟡 | distinction enforced in workflow; **time-of-supply / advance-GST logic simplified** |
| Intra-state CGST/SGST vs inter-state IGST | 🟡 | place-of-supply captured; IGST handling is basic |
| Sequential invoice numbering + duplicate prevention | ✅ | `nextInvNo` sequence |
| Preserve issued invoices; corrections via credit/debit note | 🟡 | **Credit notes ✅** (1987–2072, 4665–4683); **debit notes ❌** |
| Quotation versioning | ❌ | see §1 |

---

## 7. Module 6 — Razorpay payments (Blueprint §8)

| Item | Status | Evidence |
|---|---|---|
| Create payment links from invoice/schedule | ✅ | `api/razorpay_link.php` |
| **Server-side verification via webhook + signature** | ✅ | `api/razorpay_webhook.php`, `api/razorpay_status.php` (HMAC verify) |
| Idempotency / unique refs | 🟡 | present in webhook handling; full dedup across all states not exhaustively verified |
| Handle pending/failed/captured/refunded/disputed | 🟡 | core states handled; chargeback/dispute states partial |
| Reconcile to customer/invoice/campaign/milestone | ✅ | payment linked to order + schedule |
| Record gateway fee + GST on fee separately | 🟡 | fee capture limited |
| Never trust frontend success; never store card/UPI secrets | ✅ | server verification path; no card data stored |
| Settlement reports vs capture distinction | 🟡 | capture tracked; bank-settlement reconciliation thin |

> Note: live Razorpay keys are environment-gated; this is the integration code, not a proof of a live production transaction.

---

## 8. Modules 7–8 — Fleet, vehicle master & compliance (Blueprint §9)

| Item | Status | Evidence |
|---|---|---|
| Expandable fleet, unique vehicle ID + history | ✅ | 13-van baseline `FLEET_SEED` (2494), expandable |
| Vehicle master fields (reg/make/chassis/engine/status/odo/driver) | ✅ | vehicle model incl. chassis/engine |
| Photos & supporting documents | 🟡 | doc fields present; file storage limited |
| Date-aware availability + overlap/double-booking prevention | ✅ | `windowsOverlap`, `offRoadOverlaps` (862–896) |
| Compliance register (Insurance/FC/PUC/Permit/Road tax) | ✅ | insurance/FC/PUC dates; permit/road-tax fields present |
| Expiry alerts 30/15/7/expiry/overdue, configurable | 🟡 | renewal-due logic + dashboard; multi-interval push gated on provider |
| Expired mandatory doc blocks allocation | 🟡 | status flags exist; hard allocation block not fully wired |

---

## 9. Module 9 — Maintenance & repairs (Blueprint §10)

| Item | Status | Evidence |
|---|---|---|
| Lifetime maintenance history, categories | ✅ | workshop jobs |
| Record fields (work/vendor/costs/evidence/approval/next) | 🟡 | core fields; estimate-vs-actual + job-card/photo evidence partial |
| Approval above configurable threshold | ✅ | `fab/maintenance job needs approval` (997) |
| Service reminders by date and/or odometer | 🟡 | date-based present; odometer-based limited |
| Downtime affects availability | ✅ | off-road window feeds overlap check |
| Link repair bills to accounting expense | 🟡 | expense link present; not a formal double-entry posting |
| Lifetime/monthly cost & trend reports | 🟡 | fleet activity report (7423); dedicated lifetime-cost report limited |

---

## 10. Module 10 — Campaign management (Blueprint §11)

| Item | Status | Evidence |
|---|---|---|
| Campaign record w/ unique ID on confirmation | ✅ | `no` CMP/26-27/001 |
| Customer/type/locations/dates/duration | ✅ | campaign fields |
| Vehicle + driver allocation | ✅ | `vehicleIds`, driver assignment |
| Vehicle-wise rental/fabrication | 🟡 | campaign-level; per-vehicle override limited |
| Payment schedule & status | ✅ | schedule + balance |
| 12-step lifecycle (fabrication→deploy→complete→reconcile→close) | 🟡 | stages + completion checklist present; not all 12 discrete steps tracked |
| Daily execution + photo evidence | 🟡 | km logs + proofs; structured daily photo-evidence with GPS limited |

---

## 11. Module 11 — Fabrication & inventory (Blueprint §12)

| Item | Status | Evidence |
|---|---|---|
| Fabrication job per campaign/vehicle | ✅ | fab jobs |
| Design/spec/dimensions/material/approval | 🟡 | job + approval; full spec capture partial |
| Actual fab cost tracked separately from amount charged | ✅ | material issue + approval gate (997) |
| Material consumption / labour / wastage | 🟡 | material issue tracked; wastage limited |
| Before/after photos & bills | 🟡 | partial |
| Inventory: stock items, GRN, issue, return, reorder, valuation | 🟡 | stock items + issue present; GRN/valuation/reorder-level thin |

---

## 12. Module 12 — Driver & employee management (Blueprint §13)

| Item | Status | Evidence |
|---|---|---|
| Driver profile, contact, status | ✅ | `api/drivers.php` + driver model |
| Licence details + expiry reminders | 🟡 | DL + expiry field; reminder push gated |
| Assigned vehicle & campaign history | ✅ | assignment records |
| Salary, allowances, reimbursements, payroll | ✅ | payroll register (7422), wage rates, battas |
| Attendance/leave | ✅ | `api/attendance.php` |
| Outstation allowance / food / travel | ✅ | battas / staff-out expenses |
| Restricted access to personal data | 🟡 | frontend gating only |

---

## 13. Module 13 — Finance & accounting (Blueprint §14)

| Item | Status | Evidence |
|---|---|---|
| Revenue & expense categories | ✅ | categorised reports |
| Expense capture fields (date/cat/vendor/tax/mode/vehicle/campaign/bill/approver) | ✅ | expenses (7421) |
| Sales & purchase registers | 🟡 | sales register ✅ (7417); purchase register limited |
| Receivables & payables | 🟡 | receivables ✅ (7419); vendor payables thin |
| Cashbook / bankbook / day book | ✅ | day book (7425), petrol cards (7426) |
| Bank reconciliation | 🟡 | bank clears present; formal reconciliation limited |
| General ledger + journal entries | 🟡 | manual journal/receipt/payment/contra vouchers (4839, 6952); customer ledger (7420) — **not** a full GL |
| **Trial balance** | ❌ | not implemented |
| **Balance sheet** | ❌ | not implemented |
| **Cash flow statement** | ❌ | not implemented |
| Profit & loss | ✅ | `repPnl` (7319, 7414) |
| GST output/input/reconciliation | ✅ | GSTR-1 (7415), GSTR-3B (7416), TDS (7427) |
| Credit/debit notes & refunds | 🟡 | credit notes ✅; debit notes ❌ |
| Financial-year / period controls | 🟡 | FY handling in reports; period lock limited |
| Posted transactions not silently edited; reversal/adjustment | 🟡 | largely append-only; no enforced server-side posting lock |

> **This is the weakest area vs the blueprint.** It is a strong practical bookkeeping + GST-return + campaign-costing tool, but **not** the double-entry accounting system (trial balance → balance sheet → cash flow, full GL) the spec describes. The blueprint also says *"preserve and integrate the existing finance module"* and *"first audit existing accounting structures"* — that audit/preservation step is not evidenced in this build.

---

## 14. Module 14 — Campaign profitability (Blueprint §15)

| Item | Status | Evidence |
|---|---|---|
| Estimated vs actual profitability | ✅ | `campaignProfit`, `estCostPct`, `profitTotals` (~5263–5375) |
| Revenue excl. GST, direct cost components | ✅ | campaign profit report (7424) |
| Allocated overhead / depreciation (configurable, no double-count) | 🟡 | direct costs ✅; formal overhead allocation method limited |
| Gross contribution / allocated operating profit / margin | 🟡 | margin shown; the named multi-measure framework is simplified |
| Drill-down to source invoice/payment/expense/journal | 🟡 | report-level; not full click-through to every source row |

---

## 15. Module 15 — Sales targets & performance (Blueprint §16)

| Item | Status | Evidence |
|---|---|---|
| Monthly/annual targets, admin-configurable | ✅ | Phase 8 `intelTargets` + settings |
| Leads/contacted/qualified, follow-ups, quotes, won/lost | ✅ | `salesPerf` (Phase 8) |
| Revenue & collections, conversion, response time | ✅ | sales performance view |
| Salesperson/team comparisons | ✅ | perf view |
| Commission rules (optional) | ❌ | not implemented |

---

## 16. Modules 16–18 — Communication, documents, admin, AI (Blueprint §17)

| Item | Status | Evidence |
|---|---|---|
| Communication automation triggers (lead/follow-up/quote/proforma/payment/expiry/low-stock) | 🟡 | messages composed + send actions; **live delivery gated on an approved WhatsApp Business provider + email service** |
| Message logs / delivery states / retries | 🟡 | send actions logged; provider-confirmed delivery states not wired |
| Document management repository (versioned, searchable, metadata) | 🟡 | PDFs generated + attached; no central versioned document store |
| Admin controls (users, rate cards, tax, sequences, limits, automation, backups) | ✅ | settings + rate cards + approval limits + backup/restore |
| CEO dashboard | ✅ | `CeoSheet` / Business overview (Phase 8) |
| AI business assistant — read-only, permission-aware, no fabrication, drill-down | 🟡 | `AssistantSheet` "Ask" (Phase 8) answers from real in-app data (read-only); it is a keyword/intent reporter, not a DB-query NL engine, and permission-awareness is frontend-scoped |

---

## 17. §18 Notifications, approvals, audit

| Item | Status | Evidence |
|---|---|---|
| Central notification centre | 🟡 | alerts (payment/renewal) in the top bar; not the full event centre |
| Approval controls w/ requester/reason/amount/approver/timestamp/decision | ✅ | discount/below-min approval queue stores these (2999–3008) |
| **Immutable audit log w/ before/after values, restricted modification, export** | 🟡 | an **"Audit log" view** exists (4490, opened at 12252) but it is a **frontend reconstruction** from current data, **not** an immutable server-side trail with before/after snapshots |

---

## 18. §19 Technical architecture, data & security

| Item | Status | Evidence |
|---|---|---|
| Central **relational** DB w/ FKs, constraints, indexes | ❌ | localStorage + generic `records` table (`api/sync.php`); no relational schema/constraints |
| Separation of frontend / backend logic / integrations | 🟡 | integrations in PHP; business logic mostly frontend |
| Migrations under version control | 🟡 | `api/_migrate.php` exists; not a full migration framework |
| Secure object storage for files/PDFs | 🟡 | limited |
| Transaction-safe accounting/payment workflows | 🟡 | payment verification ✅; accounting not transactional |
| Secure auth & password handling, session expiry/revocation | ✅ | `api/admin_login.php`, password reset, logout, lockout |
| Backend RBAC checks | 🟡 | partial (see §2) |
| Input validation / output encoding / XSS / CSRF | 🟡 | prior security pass fixed a stored-XSS + added rate-limit/step-up; CSP/full hardening outstanding |
| API auth + rate limiting | 🟡 | auth ✅; rate limiting on some endpoints |
| Secrets in environment, not in code | ✅ | `api/config.sample.php` pattern |
| Backups & restore tests | ✅ | in-app backup/restore (exportBackup/importBackup) |
| Webhook verification + idempotency | ✅ | Razorpay webhook (§7) |

---

## 19. §21 Phases & §23 testing checklist

Phases 3–8 were built and tested **locally**. Against the blueprint's own phase exit-criteria:

- **Phase 0 (existing-software audit)** — ❌ not evidenced (the blueprint's *first* instruction is a read-only audit + preservation plan of the existing finance module; this build proceeded as a feature set, not from that audit).
- **Phase 1 (foundation: roles, permissions, audit logs, relational core)** — 🟡 roles yes; relational core + backend permissions + immutable audit no.
- **Phases 2–3 (CRM, sales)** — ✅ largely.
- **Phase 4 (payments)** — ✅ integration + webhook; 🟡 full reconciliation.
- **Phase 5 (fleet/compliance/maintenance)** — ✅/🟡.
- **Phase 6 (campaign/fabrication/inventory/drivers/evidence)** — 🟡.
- **Phase 7 (finance)** — 🟡 (no double-entry / preserve-existing step).
- **Phase 8 (intelligence: CEO, reports, profitability, AI)** — ✅/🟡.
- **Phase 9 (release: regression, backup-restore, security review, deploy checklist)** — 🟡 locally; **not deployed**.

---

## 20. Priority gap list (what to close first)

1. **Deploy** — resolve GitHub push access and get `erp2` to production; nothing above matters to the business until it is live.
2. **Backend permission enforcement** — the blueprint's non-negotiable (*"frontend hiding is not sufficient"*). Currently partial.
3. **Accounting depth** — trial balance, balance sheet, cash flow, a real general ledger; and the *"preserve/integrate existing finance"* audit step.
4. **Immutable audit trail** — server-side, with before/after values.
5. **Quotation versioning** and **debit notes**.
6. **Relational data model** — the localStorage + generic-records design caps data integrity (no FKs/constraints); it is the root cause behind several 🟡/❌ rows.
7. **Live communications** — WhatsApp Business + email provider, with provider-confirmed delivery states.
8. **Customer merge**, multi-contact/multi-address, document repository with versioning.

---

*Prepared as the blueprint's Phase-0-style gap analysis. GST, accounting and payment-integration specifics still require validation by the relevant professionals and providers, per the blueprint's own closing note.*
