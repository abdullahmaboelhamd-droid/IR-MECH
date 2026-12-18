# 15 Rules: progress figures and contractor ranking (BR-PRG)

The progress pages show how far the mechanical work is, in value and in villas, and which
contractors do the most and the best work. Screens: `SCR-progress`, `SCR-contractors`, the progress
part of `SCR-villa` ([19](19-screens-insight.md)). Earned value: [14](14-rules-earned-value.md).
Open-work states and the governing IR: [13](13-rules-open-work.md). Requests and the IR each one
produced (`parts[].matched_ir_id`): [10](10-rules-ir-requests.md), [05](05-data-model-core.md). Month
boundaries use `project.time_zone` (NFR-11).

In this file a **work** is the IR type as requested (before any split) plus floor, and a
**contractor's pair** is one (work, villa group) a contractor requested, a villa group being a villa
with its twin if it has one (BR-REQ-03): a twin-pair request gives one pair (see BR-PRG-03).

### BR-PRG-01 Every progress figure has one source
- **Statement:** Every figure on the progress pages MUST come from the source in this table, read
  from stored `recompute` results, never calculated in the browser.

| Figure | Source |
|---|---|
| Earned to date, budget, earned % | project totals of the latest EV snapshot (BR-EV-05) |
| Earned this month; monthly bars | BR-EV-06; last `progress.months_shown` months (default 12), closed months frozen (BR-EV-11) |
| % per house level (roof, first, ground, below slab, outside the villa) | EV and budget summed by `boq_items.level` |
| Villas with open work now | villas with at least one work `open` (BR-OW-10) |
| First contractor this month; ranking lists | BR-PRG-03 to BR-PRG-07 |
| Villa: mechanical work done % | villa % (BR-EV-05) |
| Villa: open, requested, sent, returned, rejected, finished, not open yet | states of BR-OW-10 |
| "Calculated at" and each source's "as of" | snapshot as-of and input times (NFR-05) |

- **Observed (legacy):** `Progress.py` on the office PC pushed one JSON built from sheet formulas
  and its own request archive; `index.html` chose the house level by matching item names.
- **Status:** FIXED. The level is set per item by `super_admin`; the legacy import pre-fills it
  from the item name (roof, first, ground, below slab, else outside) for the Owner to review.
- **Examples:**

| Earned to date on `SCR-progress` | Result |
|---|---|
| equals the EV snapshot total | pass |
| summed by the browser from the items | fail |
### BR-PRG-02 Ranking source: the contractor chosen on the request
- **Statement:** Ranking counts only requests of kind `new` whose `contractor_id` is set, and
  requests without a contractor are excluded and counted on `SCR-admin-data-health`.
- **Observed (legacy):** `Progress.py` uses the free-text "who" field with one hard-coded typo fix
  and silently drops names missing from the contractors list.
- **Status:** FIXED.
- **Examples:**

| Request | Ranking |
|---|---|
| contractor K | counted for K |
| imported, no contractor | excluded; counted on data health |
### BR-PRG-03 Quantity: each contractor's pair counts once
- **Statement:** A contractor's quantity is the number of distinct pairs among their counted
  requests that are not `cancelled`, each dated by its earliest `requested_at`, and the month view
  counts the pairs dated in that calendar month.
- **Observed (legacy):** `Progress.py` counts distinct (who, work, floor, villa group), so the same
  work requested for villa 101 alone and for the pair "101 & 102" counts as two different items.
- **Status:** CONFIRM. Ask (invented): "K installs the risers of twin villas 101 & 102: count 1 (the
  building, recommended: as today, and earned value also counts a twin building as one contract
  unit) or 2 (one per villa)?" With 2, contractors on twin types double their counts against today.
  `duplicate` and `failed` requests still count: the outcome concerns the IR, not who worked.
- **Examples:** 101 and 102 are twins; 103 has none.

| Requests by K for one work | Legacy | Count (recommended) | Count if per villa |
|---|---|---|---|
| "101 & 102" | 1 | 1 | 2 |
| 101; then "101 & 102"; then 102 | 3 | 1 | 2 |
| 103 on the ground floor; 103 on the first floor | 2 | 2 | 2 |
| 103 twice, in March and in May | 1 | 1, dated March | 1, dated March |
### BR-PRG-04 Quality: share of answered IRs approved at the first answer
- **Statement:** A pair is answered when its first answer is A, B, C or D, and good when it is A or
  B, where the first answer is the code of revision 00 of the IR made from the pair's earliest
  request (its `matched_ir_id`; with no such link, of the earliest-sent IR for that work covering
  the villa group), and quality is good divided by answered.
- **Observed (legacy):** `Progress.py` takes the first villa of the request's group that has
  register rows and the code of its earliest submission; A-D count as answered, A and B as good.
- **Status:** CONFIRM. Ask: "Should quality judge the consultant's first reply (first time right,
  recommended, as today) or the final code after resubmits?" For a split IR type the pair is
  answered when every part is, and good only when every part is A or B. The month view uses the
  pairs dated in that month (BR-PRG-03).
- **Examples:**

| Rev00 | Rev01 | Answered | Good (first reply) | Good (final code) |
|---|---|---|---|---|
| B | - | yes | yes | yes |
| C | B | yes | no | yes |
| no reply | - | no | - | - |
| D | - | yes | no | no |
### BR-PRG-05 Minimum sample sizes
- **Statement:** A contractor's quality is ranked only when answered pairs reach
  `ranking.min_answered_month` (default 2) in the month view or `ranking.min_answered_all` (default
  10) in the all-time view; otherwise it is listed as "Not enough answered IRs yet (n)".
- **Observed (legacy):** `Progress.py` uses the same two thresholds, hard-coded.
- **Status:** FIXED. Quantity has no minimum. Why: one lucky approval must not top the list.
- **Examples:**

| Answered pairs | Quality ranked |
|---|---|
| 10 all time | yes, in the all-time view |
| 1 this month | not in the month view: "Not enough answered IRs yet (1)" |
### BR-PRG-06 Own labour is a flag on the contractor
- **Statement:** A contractor with `is_own_labour` set stays selectable on requests but is left
  out of both rankings and of "first contractor this month".
- **Observed (legacy):** `Progress.py` excludes one own-labour name written in its code.
- **Status:** FIXED. The flag is edited on `SCR-admin-lists`; nothing names a contractor in code.
- **Examples:**

| Contractor with 40 pairs | Rankings |
|---|---|
| own-labour flag cleared | appears |
| own-labour flag set | absent |
### BR-PRG-07 Ordering and ties
- **Statement:** Quantity is ordered by count descending and quality by exact ratio descending then
  answered pairs descending, both then by name ignoring case, and entries equal on every ranking
  key share one rank number (1, 1, 3).
- **Observed (legacy):** `Progress.py` orders the same way but shows no ranks, so the home page
  named only the first of tied contractors.
- **Status:** FIXED. Ratios compare as exact fractions; rounding only at display (BR-EV-10). Tied
  first places are all named.
- **Examples:**

| Values | Result |
|---|---|
| quantity K 5, L 5, M 3 | ranks 1, 1, 3; "First this month: K and L" |
| quantity K 5, L 4 | ranks 1, 2; "First this month: K" |
| quality 2/3 and 67/100 | both show 67%; 67/100 ranks first |
### BR-PRG-08 Who may see earned value and the ranking
- **Statement:** The server MUST return earned-value figures (the villa % included) and contractor
  rankings only to the roles chosen in OD-10 (default `manager` and `super_admin`), enforced in the
  database ([07](07-security.md)), not only hidden in the interface.
- **Observed (legacy):** the progress pages had no separate access level (`index.html`).
- **Status:** OPEN ([OD-10](25-owner-decisions.md)).
- **Examples:** (OD-10 default)

| Asks for the ranking | Result |
|---|---|
| `manager` | served |
| `viewer` | refused; nothing returned |
### BR-PRG-09 Legacy history is imported once
- **Statement:** Legacy requests (the app sheet's request rows, the office PC's request archive and
  the older contractor form exports) MUST be imported once into `ir_requests` as read-only history,
  de-duplicated on (batch, villa, IR type, floor), with each legacy contractor text mapped through
  `contractors.aliases` and each IR type text to an IR type, both approved by the Owner, so
  all-time rankings do not reset.
- **Observed (legacy):** `Progress.py` merges the newest old form export with its own archive file,
  de-duplicated on the same key, with one typo map.
- **Status:** FIXED. Unmapped texts are reported, never guessed; their rows stay out of rankings
  until mapped. Procedure: [23](23-migration-cutover.md). After import, all-time rankings equal
  the legacy ones except differences explained by BR-PRG-03, BR-PRG-04 or BR-PRG-06.
- **Examples:**

| Legacy rows | Result |
|---|---|
| the same row in the sheet and the archive | one request |
| "Contractor K " and "contractor k" | K, once the alias is approved |
| an unknown contractor text | reported; excluded until mapped |
