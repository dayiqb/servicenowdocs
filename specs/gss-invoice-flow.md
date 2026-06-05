# Build Spec — Guided Self-Service: Accounting support — Invoice

> Deep-dive on the **Invoice** branch of the master triage playbook
> ([`gss-master-playbook.md`](./gss-master-playbook.md)). In the master flow this
> branch is reached via Accounting → "Invoice follow-up". This document is the
> source of truth for the Invoice producer's field logic and pre-fill mapping;
> the playbook structure in §4 is the local view of that single branch.

## 1. Goal & design principle

Help the employee answer the two questions that determine the whole form, then
route them into the existing **Accounting support: Invoice** record producer
with those two answers **pre-filled**. **Do not replicate** the producer's
field logic in the playbook — the producer's UI policies already reveal/require
the right fields once the two drivers are set.

## 2. Producer logic this flow must respect (truth table)

Both `case_type` and `upload_choice` are **mandatory**. Once **both** are
answered, the producer's *"Show shared fields"* policy reveals `details`,
`cost_center`, `company`, `watch_list` in every quadrant. The quadrant then
determines the rest:

| `case_type` | `upload_choice` | Producer reveals (beyond shared) | Mandatory |
|---|---|---|---|
| Customer invoice | **No, fill in manually** (`manual`) | `customer_invoice_number`, `customer_number`, `i_don_t_know_either_of_these` checkbox | both numbers required — but **XOR**: filling either, or ticking "I don't know", relaxes both; if "I don't know" → `details` becomes mandatory |
| Customer invoice | **Yes, upload invoice** (`invoice`) | *(shared fields only)* — user attaches the file | — |
| Supplier invoice | **No, fill in manually** (`manual`) | `supplier` (req), `supplier_invoice_number`, `is_this_a_reminder` | `supplier` required; if `cost_center` filled → `company` becomes read-only |
| Supplier invoice | **Yes, upload invoice** (`invoice`) | *(shared fields only)* — user attaches the file | — |

The XOR on the customer numbers is enforced by 3 cooperating UI policies plus
the `NHC keep customer fields not mandatory` onChange script. Leave all of that
on the producer; the guided flow never touches it.

## 3. GSS process record (`Configure Guided Self-Service`)

| Field | Value |
|---|---|
| Name | `Accounting support – Invoice help` |
| Active | Yes (only after the playbook is active) |
| Order | (your accounting group ordering) |
| Description | "Get help following up a customer or supplier invoice." (drives AI search) |
| Process | → the playbook below |
| Available for / Not available for | mirror the producer's User Criteria so the same audience sees both |

## 4. Playbook structure (Workflow Studio, single-stage, Guided activity view)

```
[Questionnaire]  Q1 -> Q2
      |
      v
[Decision]  4 branches (case_type x upload_choice)   <- optional, for tailored copy/KB
      |
      +- Customer + Manual   -> [Instruction/KB guidance] -> [Catalog Item Guidance]
      +- Customer + Upload   -> [Instruction/KB guidance] -> [Catalog Item Guidance]
      +- Supplier + Manual   -> [Instruction/KB guidance] -> [Catalog Item Guidance]
      +- Supplier + Upload   -> [Instruction/KB guidance] -> [Catalog Item Guidance]
```

All four Catalog Item Guidance activities point at the **same** Invoice
producer; they differ only in the pre-fill values and the guidance copy.
**Set a Restart rule on every activity** (Run always) or restart silently
breaks.

> Minimal v1: drop the Decision and the four-way split and use **one** Catalog
> Item Guidance with the two answers pill-mapped in — the producer still renders
> correctly. Add the Decision only if you want different lead-in copy / KB per
> quadrant.

## 5. Questionnaire (mirror the producer's wording exactly)

**Q1 — `case_type`** (single choice, required)
"What type of case is this?"

- `Customer invoice follow-up` → value **`customer_invoice`**
- `Supplier invoice follow-up` → value **`supplier_invoice`**

**Q2 — `upload_choice`** (single choice, required)
"Do you have an invoice to upload?"

- `Yes, upload invoice` → value **`invoice`**
- `No, fill in the information manually` → value **`manual`**

> Author the answer **values** to match the producer's choice backend values
> **exactly** (`customer_invoice`, `supplier_invoice`, `invoice`, `manual`) so
> the pre-fill lands without a translation step.

## 6. Pre-fill mapping (questionnaire output → producer variable)

Via the Catalog Item Guidance activity's **Inputs**, pill-pick from
*Questionnaire Outputs > Record > Vars*:

| Guided answer | → Producer variable | Value passed |
|---|---|---|
| Q1 case_type | `case_type` | `customer_invoice` / `supplier_invoice` |
| Q2 upload_choice | `upload_choice` | `invoice` / `manual` |

That is the entire pre-fill. Everything downstream is the producer's job.

## 7. Per-quadrant guidance copy (lead-in shown before hand-off)

| Quadrant | Suggested Instruction copy | Optional KB |
|---|---|---|
| Customer + Manual | "Enter the customer invoice number **or** the customer number — you only need one. If you have neither, tick *I don't know either* and describe the issue." | KB: "Where to find the customer invoice number" |
| Customer + Upload | "Continue and attach the customer invoice file on the form." | — |
| Supplier + Manual | "Enter the supplier name (required). Add the supplier invoice number and tick *payment reminder* if relevant." | — |
| Supplier + Upload | "Continue and attach the supplier invoice file on the form." | — |

## 8. Surfacing & activation checklist

1. Producer is already built — no change needed.
2. Activate **playbook** → activate **GSS process** (both, or it won't appear).
3. Assign the GSS process to an **Accounting** Topic and/or add to the home-page
   widget's *Guided Help Processes*.
4. Confirm User Criteria match the producer's audience.

## 9. Open items to validate on the instance

1. **Pre-fill into a record producer:** confirm Catalog Item Guidance can pass
   values into RP variables **and** that the producer's UI policies fire on
   those pre-filled values (they are `on_load=false`, so they evaluate on
   change — pre-fill should trigger them, but verify the manual-path fields
   actually reveal after hand-off).
2. **Dormant `attachment` label:** no UI policy ever shows it. Either the upload
   paths rely on the standard form attachment control (likely), or this is
   incomplete producer config. Decide whether to fix the producer or just
   instruct users to attach — the guided copy above assumes the latter.
3. **Audience/offering exists:** confirm the Accounting User Criteria exist in
   the target instance.

## 10. Test plan

- All 4 quadrants: verify correct fields appear after hand-off.
- XOR: Customer + Manual — fill invoice number → customer number drops
  mandatory; tick "I don't know" → both drop, `details` becomes required.
- Supplier + Manual: fill `cost_center` → `company` goes read-only.
- Restart: abandon mid-flow, restart, confirm it resets cleanly.
