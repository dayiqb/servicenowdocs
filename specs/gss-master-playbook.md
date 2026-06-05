# Build Spec — Guided Self-Service: Master Support Triage (single playbook)

> One Guided Self-Service (GSS) playbook that triages an employee across **all
> six support record producers** and routes them to the right form with driver
> answers pre-filled. Companion deep-dive for the most complex branch:
> [`gss-invoice-flow.md`](./gss-invoice-flow.md).

## 0. Architecture decision

This is the **central triage** model (one GSS process → one master playbook).
Chosen deliberately over one-playbook-per-item. Implication to keep in mind:

- **Adding a new form later = editing this playbook** (add a question option +
  a decision branch + a Catalog Item Guidance activity, then re-activate and
  re-test). There is one edit point and therefore one regression point. If form
  additions become frequent or are done by non-technical authors, revisit the
  data-driven model (decision table keyed on the category/service-offering
  tables).

Design principle (unchanged): the playbook only asks the **triage + driver**
questions needed to (a) pick the right producer and (b) pre-fill its driver
variable(s). All field-level show/hide/mandatory logic stays in each producer's
own UI policies — never replicated in the playbook.

GSS constraint honored: **one question per Questionnaire activity** (guided view
shows one card at a time); questions are chained with Decision activities.

## 1. Scope — the six producers

| # | Producer | sys_id | Driver(s) pre-filled by GSS | Flat? |
|---|---|---|---|---|
| 1 | Payroll support | `10bf00553ba4c754b8adc39a04e45ae9` | `who_is_this_request_about` | no |
| 2 | Procurement support: General | `6bd5c10c3b490f506017efd643e45a19` | — (form asks `u_category`) | flat-ish |
| 3 | Procurement support: Supplier agreements and ordering | `159fd29c3b4183906017efd643e45a0e` | `case_type` | no |
| 4 | Procurement support: Supplier, order or delivery issue | `8d4b03e43b0d87906017efd643e45a09` | — | flat |
| 5 | Accounting support: Invoice | `6579f3043bb44718b8adc39a04e45a8d` | `case_type`, `upload_choice` | no |
| 6 | Accounting support: Billing basis | `92c9b7883bb44718b8adc39a04e45a1d` | — | flat |

## 2. Triage decision tree

```
[Q_area]  "Which area is your request about?"            (single question)
   |
   +-- Payroll  -----> [Q_payroll_who] "Who is this request about?"
   |                        -> (CIG 1) Payroll support           prefill who_is_this_request_about
   |
   +-- Procurement --> [Q_proc] "What is your procurement request about?"
   |                        |
   |                        +-- Create/change a supplier agreement -> (CIG 3) prefill case_type=supplier_agreement
   |                        +-- Ordering / supplier selection / quotes -> (CIG 3) prefill case_type=supplier_help
   |                        +-- Problem with a supplier, order or delivery -> (CIG 4)  no prefill
   |                        +-- Something else / general help -> (CIG 2) no prefill (form asks category)
   |
   +-- Accounting --> [Q_acct] "What kind of accounting help do you need?"
                            |
                            +-- Invoice follow-up -> [Q_case_type] -> [Q_upload_choice]
                            |                              -> (CIG 5) prefill case_type + upload_choice
                            +-- Billing basis -> (CIG 6)  no prefill
```

`CIG n` = a Catalog Item Guidance activity pointing at producer *n*. **Set a
Restart rule (Run always) on every activity** or restart breaks.

## 3. GSS process record (`Configure Guided Self-Service`)

| Field | Value |
|---|---|
| Name | `Support – Guided help` |
| Active | Yes (only after the playbook is active) |
| Order | (top of the widget) |
| Description | "Get guided help with payroll, procurement and accounting requests." (drives AI search) |
| Process | → this master playbook |
| Available for / Not available for | union of the producers' User Criteria audiences |

## 4. Questionnaire activities (one question each)

> Author every answer **value** to match the producer's backend choice value
> exactly, so the pre-fill lands with no translation step.

**Q_area** (required): "Which area is your request about?"
- `Payroll` · `Procurement` · `Accounting`  *(routing only — not pre-filled)*

**Q_payroll_who** (required) → producer `who_is_this_request_about`:
- `Myself` → **`1`**
- `One other person` → **`2`**
- `Multiple other people` → **`3`**

**Q_proc** (required) → routing + `case_type` for producer 3:
- `I want to create, delete or change a supplier agreement` → route P3, prefill **`supplier_agreement`**
- `I want help with ordering, supplier selection or price quotes` → route P3, prefill **`supplier_help`**
- `I have a problem with a supplier, order or delivery` → route P4
- `Something else / general procurement help` → route P2

**Q_acct** (required) → routing:
- `Invoice follow-up` → continue to Q_case_type
- `Billing basis` → route P6

**Q_case_type** (required) → producer `case_type`:
- `Customer invoice follow-up` → **`customer_invoice`**
- `Supplier invoice follow-up` → **`supplier_invoice`**

**Q_upload_choice** (required) → producer `upload_choice`:
- `Yes, upload invoice` → **`invoice`**
- `No, fill in the information manually` → **`manual`**

## 5. Pre-fill mapping (questionnaire output → producer variable)

Configure on each Catalog Item Guidance activity's **Inputs**, pill-picking from
the relevant *Questionnaire Outputs > Record > Vars*:

| Route | Producer | Variable ← answer | Value(s) |
|---|---|---|---|
| CIG 1 | Payroll | `who_is_this_request_about` ← Q_payroll_who | `1` / `2` / `3` |
| CIG 3 | Proc: Supplier agreements | `case_type` ← Q_proc | `supplier_agreement` / `supplier_help` |
| CIG 5 | Invoice | `case_type` ← Q_case_type; `upload_choice` ← Q_upload_choice | see invoice spec |
| CIG 2 | Proc: General | — | none (form asks `u_category`, 8 options) |
| CIG 4 | Proc: Supplier/order/delivery | — | none |
| CIG 6 | Billing basis | — | none |

Everything beyond the pre-filled driver stays on the producer (categories,
summaries, subject person/users, invoice fields, etc.).

## 6. Per-producer logic reference (what the form does after hand-off)

Condensed so the spec is self-contained; the playbook must NOT duplicate any of
this.

**1. Payroll support** — `who_is_this_request_about` drives:
`=2` → show + require `u_subject_person` (ref sys_user); `=3` → show + require
`subject_users` (list collector); switching clears the other. Always on form:
`u_category` (required, filtered to the Payroll service offering), `summary`
(required), `details`, `watch_list`.

**2. Procurement: General** — no UI policies. `u_category` (required, 8 options:
Purchase request, Supplier agreement, Product selection, Invoice deviation,
Car-related questions, Ordering system and catalog, Delivery issue, Other),
`summary` (required), `details`, `watch_list`.

**3. Procurement: Supplier agreements and ordering** — single policy fires once
`case_type` is set (`ANYTHING`): show + require `description`, `u_category`,
`company`, `supplier_name`; show `cost_center`, `watch_list`.

**4. Procurement: Supplier, order or delivery issue** — flat: `supplier_name`
(required), `order_number`, `time_of_issue` (date/time), `description`
(required), `watch_list`.

**5. Accounting: Invoice** — 2×2 matrix on `case_type` × `upload_choice` with
XOR-mandatory customer numbers. Full truth table in
[`gss-invoice-flow.md`](./gss-invoice-flow.md).

**6. Accounting: Billing basis** — flat: `cost_center`, `details`, `watch_list`.

## 7. Routing ambiguities to resolve before build (IMPORTANT)

The General producer's categories overlap with the dedicated producers, so a
user's intent can map to two destinations. Decide the rule and encode it in the
triage so specific producers win:

- **Supplier agreement** → dedicated producer 3 (not General's `supplier_agreement` category).
- **Delivery issue** → dedicated producer 4 (not General's `delivery_issue` category).
- **Invoice deviation** → Accounting Invoice (producer 5) (not General's `invoice_deviation` category).

The `Q_proc` wording above is written to steer intent toward the specific
producers and leave General as a true catch-all. Confirm this is the desired
behaviour with the process owners.

## 8. Surfacing & activation checklist

1. Producers already built — no change.
2. Activate **playbook** → activate **GSS process** (both, or it won't appear).
3. Add the GSS process to the home-page **Guided Help Processes** widget and/or
   assign to a top-level Topic. With one master process there's a single entry
   point; per-area Topic association is optional.
4. Confirm User Criteria cover the combined audience.

## 9. Open items to validate on the instance

1. **Pre-fill into a record producer** + that producer UI policies fire on the
   pre-filled values (they're `on_load=false`; verify reveal after hand-off).
2. **Single-question-per-activity** assumption (GSS config doc) vs. multi-question
   questionnaire — confirm on the target version; restructure if multi-question
   is supported and preferred.
3. **Service offerings / categories exist** in the target instance (Payroll and
   Procurement offerings that `u_category` reference qualifiers depend on).
4. **Routing ambiguities** in §7 signed off by process owners.
5. Invoice-specific items in [`gss-invoice-flow.md`](./gss-invoice-flow.md) §9.

## 10. Test plan

- Walk all leaf routes (1, 3a, 3b, 4, 2, 5×4 quadrants, 6) and confirm each
  lands on the correct producer with the right driver pre-filled.
- Verify pre-filled drivers reveal the correct downstream fields on each form.
- Invoice XOR + supplier read-only edge cases (see invoice spec §10).
- Restart from each branch resets cleanly.
- Ambiguity checks: "supplier agreement", "delivery issue", "invoice deviation"
  intents land on the dedicated producers, not General.
