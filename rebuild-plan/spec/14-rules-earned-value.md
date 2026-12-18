# 14 Rules: earned value (BR-EV)

Earned value (EV) is the value of contract work counted as done. It is calculated only in
`packages/domain`, run by `recompute` (AD-03). Setup: `SCR-admin-ev-setup`, `SCR-admin-ev-status`
([20](20-admin-console.md)); results: `SCR-earned-value` ([19](19-screens-insight.md)); tables:
[06](06-data-model-config.md); who sees it: [OD-10](25-owner-decisions.md). The governing IR of a
villa and work (BR-OW-09, applying BR-REG-08) and code sets: [13](13-rules-open-work.md).

Symbols, for villa type T, contract item i of T, activity a, villa v:
`qpu(i)` quantity in one contract unit; `cu(i)` contract units; `rate(i)`; `npu(T)` villa numbers
per contract unit (1 standalone, 2 twin); `w(i,a)` weight, the share of i earned by a;
`done(v,a)` and `date(v,a)` from BR-EV-02; `sq(i)` status quantity of the latest status period
whose as-of date is on or before the calculation's as-of date (0 if none).

### BR-EV-01 The model is configuration
- **Statement:** EV is computed only from contract items per villa type (`boq_items`: section,
  name, unit, `qpu`, `cu`, `rate`, level), activities (`ev_activities`: name, work group = the
  totals line it adds to, `any` or `all`), activity links (`ev_activity_ir_types`: one work and
  its code set each), weights (`ev_weights`), status periods and quantities, and `npu` on
  `villa_types`, all edited by `super_admin` with audit (AD-15).
- **Observed (legacy):** the app's Google Sheet holds EV tabs (items, weights, a villa x activity
  date grid) with IR names and code lists typed above each column; `Earned.py` only fills dates;
  money is spreadsheet formulas; units per type are hand-typed in `mk.py`, a non-live builder.
- **Status:** FIXED. Links reference `ir_types` and floors, never free text (one classifier). Code
  sets sit on each link, not on the activity, because one legacy activity uses different codes
  for its two IR types.
- **Examples:**

| Link | Result |
|---|---|
| work "water supply in toilets, ground", codes {A, B, C} | saved |
| typed "WS toilets GF", no matching work | cannot be saved |
### BR-EV-02 When an activity is done for a villa, and on which date
- **Statement:** A link counts for villa v when its work's governing IR exists and its code, or
  `pending`, is in the link's code set, dated by that IR's current-revision date sent if the set
  contains `pending`, else by its reply date; an `any` activity is done when at least one link
  counts (earliest date), an `all` activity when every link counts (latest date).
- **Observed (legacy):** `Earned.py` reads `+` in the IR list as all-of and `;` as any-of, splits
  code lists positionally, repeats the last code list, and treats a mix of `+` and `;` as all-of.
- **Status:** FIXED. Importing the legacy setup maps `;` to `any` and `+` to `all`; an activity
  mixing both is refused and listed for the Owner. A needed date that is missing falls back to the
  other date; with neither, the link does not count and is listed on `SCR-admin-data-health`.
- **Examples:**

| Activity | Links: code (date sent / reply) | Code sets | done, date |
|---|---|---|---|
| `any` | X: B (2 Mar / 9 Mar) | {A,B,C} | yes, 9 Mar |
| `any` | X: `pending` (2 Mar / -) | {A,B,C,`pending`} | yes, 2 Mar |
| `any` | X: B (2 Mar / 9 Mar) | {A,B,C,`pending`} | yes, 2 Mar (date sent) |
| `any` | X: D (2 Mar / 9 Mar) | {A,B,C} | no |
| `all` | X: B (1 Mar / 5 Mar); Y: C (2 Mar / 20 Mar) | {A,B,C} each | yes, 20 Mar |
| `all` | X: B; Y: no IR | {A,B,C} each | no |
| `all` | X: `pending` (2 Mar / -); Y: B (3 Mar / 9 Mar) | X {A,B,C,`pending`}; Y {A,B,C} | yes, 9 Mar |
| `all` | X: `pending` (2 Mar / -); Y: `pending` (3 Mar / -) | as above | no |
### BR-EV-03 Units done and quantity from IRs
- **Statement:** `ud(T,a)` = (villas of T with `done(v,a)` on or before the as-of date) / `npu(T)`,
  and the quantity from IRs is `qir(i) = qpu(i) x sum over a of w(i,a) x ud(T,a)`.
- **Observed (legacy):** the same formula in the sheet's documented note and in `mk.py`.
- **Status:** FIXED. Twin villas count per villa number: one villa of a pair is half a unit.
- **Examples:** (invented) twin type; `qpu` 40 m; `w` 30% for a1 and 70% for a2.

| Villas done (a1, a2) | `ud` (a1, a2) | `qir` |
|---|---|---|
| 20, 8 | 10, 4 | 40 x (0.3 x 10 + 0.7 x 4) = 232 m |
| 0, 0 | 0, 0 | 0 m |
### BR-EV-04 The last status quantity is a floor
- **Statement:** Earned quantity `eq(i) = max(sq(i), qir(i))`, with `sq(i)` used as entered and
  not divided by `npu(T)`.
- **Observed (legacy):** the sheet's note says "the earned quantity never goes below" the status
  quantity, with no division; the builder `mk.py` divides the status quantity by `npu`. The live
  sheet formula may differ from both: a Scout reads it before the parity run.
- **Status:** CONFIRM. Ask with this example (invented): twin type, `qpu` 50 m, `cu` 10 (500 m in
  the contract), rate 10, one activity at 100%, 8 villa numbers done -> `qir` = 200 m; status says
  300 m. Without division (recommended): max(300, 200) = 300 m, EV 3,000. With division: max(150,
  200) = 200 m, EV 2,000. "Is a twin type's status quantity written in the contract's terms (at
  most 500 m here)? Yes -> no division." Standalone types give the same result either way.
- **Examples:**

| Type | `sq` | `qir` | `eq` recommended | `eq` if divided |
|---|---|---|---|---|
| twin | 300 | 200 | 300 | 200 |
| standalone | 300 | 200 | 300 | 300 |
| twin | 100 | 200 | 200 | 200 |
### BR-EV-05 Earned value and totals
- **Statement:** `EV(i) = eq(i) x rate(i)` and budget `= qpu(i) x cu(i) x rate(i)`; the total by
  work group sums, per activity, `qpu x w x ud x rate`; the line "Kept from the last status" is the
  sum of `(eq - qir) x rate` over items earned by IRs; with the "Supply delivered" line (BR-EV-07)
  they add up to the project total.
- **Observed (legacy):** spreadsheet formulas in the EV summary and works tabs, read back by
  `Code.gs`; `Earned.py` keeps only items with a budget above zero.
- **Status:** FIXED. Villa value = sum over its done activities of `qpu x w x rate / npu`; villa %
  divides by the same sum over every activity, so supply-only items (BR-EV-07) are excluded.
- **Examples:** item `qpu` 10, `cu` 4, rate 5 (budget 200).

| Quantities | Shown |
|---|---|
| `sq` 12, `qir` 8 (`eq` 12) | EV 60 = works 40 + "Kept from the last status" 20 |
| `sq` 0, `qir` 8 (`eq` 8) | EV 40 = works 40; kept line 0 |
### BR-EV-06 Earned value by month
- **Statement:** Each done villa x activity adds `qpu x w x rate / npu`, over the items of its type,
  to the calendar month of `date(v,a)`, and the "Kept from the last status" and supply lines are
  shown as their own lines, never spread over months.
- **Observed (legacy):** the builder `mk.py` sums dated activity values per month for 12 months
  and ignores the status floor; `Earned.py` keeps the last 6 months.
- **Status:** FIXED. Why: a status quantity has no villa and no date of its own.
- **Examples:**

| Input | Expected |
|---|---|
| villa 101 done on 31 Mar; on 1 Apr | March; April (not March) |
| sum of all months + kept line + supply line | the project total (pass); anything else (fail) |
### BR-EV-07 Supply-only items
- **Statement:** An item whose weights total 0% is listed as "cannot be earned by IRs" and earns
  only by the rule chosen in OD-07 (default: its status quantity is the delivered quantity entered
  by `super_admin`, and its value shows on its own "Supply delivered" line, never on the kept line).
- **Observed (legacy):** supply of plumbing fixtures, a major contract item, has no IR type and
  0% weights, so it is never earned.
- **Status:** OPEN ([OD-07](25-owner-decisions.md)). Until answered it earns 0 and is listed.
- **Examples:** (default answer)

| Item with weights 0% | Result |
|---|---|
| no delivery entered | 0; listed |
| delivered 30 of 100, rate 2 | 60 on "Supply delivered" |
### BR-EV-08 Activities that count IRs with no reply
- **Statement:** At go-live each link's code set is copied from the legacy setup, and
  `SCR-admin-ev-setup` MUST list every activity whose code sets contain `pending`.
- **Observed (legacy):** every activity counts A, B and C; a minority also count `pending`, and
  similar neighbours differ (ground-floor water supply does, ground-floor drainage does not).
- **Status:** OPEN ([OD-06](25-owner-decisions.md)).
- **Examples:**

| Activity's code sets | Listed |
|---|---|
| one contains `pending` | yes |
| A, B, C only | no |
### BR-EV-09 Setup validation
- **Statement:** A setup save MUST be refused when an item's weights total neither exactly 100% nor
  0%, a unit is not in the one-spelling unit list, a code set is empty or contains D, an activity
  has no link, or `qpu <= 0`, `rate < 0`, `cu < 0` or `npu` is not a whole number of at least 1.
- **Observed (legacy):** units are spelt several ways for one unit; the sheet only states the 100%
  rule in a note; nothing checks it.
- **Status:** FIXED. Legacy unit spellings map once on import (for example `No.`, `NO.` -> `no`)
  and the import report lists every mapping. Villas of a type divided by `npu` differing from `cu`
  is a data-health warning, not a refusal.
- **Examples:**

| Setup | Result |
|---|---|
| weights 60 + 40 | saved |
| all weights 0 | saved; listed as "cannot be earned by IRs" |
| weights 60 + 30 | refused |
| code set {C, D} | refused |
### BR-EV-10 Round only at display
- **Statement:** All EV values are stored and summed as unrounded `numeric`, and rounding happens
  only when shown: money to whole units, quantities to 2 decimals, percentages to 0.1.
- **Observed (legacy):** `Earned.py` rounds budget and done to whole numbers and villa % to one
  decimal before sending; `index.html` rounds again for millions and percentages.
- **Status:** FIXED. Totals are summed from unrounded parts, so shown parts may differ from the
  shown total by rounding only.
- **Examples:**

| Parts 0.4 + 0.4 + 0.4 | Result |
|---|---|
| stored total 1.2, shown 1 | pass |
| total of the rounded parts, shown 0 | fail |
### BR-EV-11 Snapshots, closed months and drill-down
- **Statement:** Every result is stored in `ev_snapshots` (lines in `ev_snapshot_lines`) with its
  as-of date and input versions (register import, status period, setup version), each closed month
  keeps its frozen figures with any later difference shown as "changed since closed" rather than
  replaced, and every total drills down to villa, activity and the IR (number, revision, code,
  date) that earned it.
- **Observed (legacy):** the sheet recalculates in place, so past months change without notice, and
  totals cannot be traced to IRs.
- **Status:** CONFIRM. Ask: "March figures freeze on 7 April; a later reply for March shows as
  'changed since closed', not as a new March figure. Freeze on day 7 (recommended) or another
  day?" The day is `ev.close_day` (default 7); re-closing is a `super_admin` action and is audited.
  Kept and supply lines drill to the item and status period.
- **Examples:**

| Reply dated in March arrives | March shows |
|---|---|
| 20 April (March closed on 7 April) | closed value + "changed since closed: +X" linking to the IR |
| 5 April (not closed yet) | the new value; nothing marked changed |
### BR-EV-12 Parity with the legacy on frozen inputs
- **Statement:** On frozen inputs (a register copy, the legacy setup and the legacy date grid and
  totals taken at the same moment, kept in `fixtures-private/`), the new calculation MUST match the
  legacy villa x activity dates, item quantities and totals by work group, month, villa and project
  with zero unexplained difference.
- **Observed (legacy):** golden totals exist only in the legacy sheet; they are real data.
- **Status:** FIXED. Each difference is explained by a named rule that deliberately changed (for
  example BR-EV-02 mixed links, BR-OW-09, BR-EV-10) and accepted by the Owner at G5. Procedure:
  [22](22-test-catalogue.md).
- **Examples:**

| Difference | Result |
|---|---|
| traced to a mixed-link activity and listed | explained (pass) |
| no named rule | blocks G5 (fail) |
