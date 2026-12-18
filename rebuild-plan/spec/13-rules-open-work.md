# 13 Rules: open work (BR-OW)

Open work tells the site which villa x work can be done now and still needs an IR. Terms:
[00](00-index.md); tables: [05](05-data-model-core.md), [06](06-data-model-config.md); villas and
register: [09](09-rules-register.md); screens: [19](19-screens-insight.md), [20](20-admin-console.md).

A **work** is one IR type plus floor keyed as BR-MAP-05, as a request is ([10](10-rules-ir-requests.md));
each part of a split IR type and each covered floor of a level-`all` type is its own work. A **code set**
is a subset of A, B, C, D and `pending` (sent, no reply yet); an `unknown` code (BR-REG-07) is in none.

### BR-OW-01 Prerequisite items are configuration
- **Statement:** Every prerequisite is a `civil_items` row of exactly one kind below, edited only by
  `super_admin`, and no item, heading, subject pattern or IR type is written in code.
- **Observed (legacy):** `Open_Work.py` hard-codes a numbered item list with all three kinds and
  built-in exclusion words; rules point at items by list position.
- **Status:** FIXED. `other_ir` subjects use the `mapping_rules` keyword matcher (one classifier,
  [09](09-rules-register.md)) over imported rows of the listed disciplines; villas from `ir_villas`.
- **Examples:**

| Kind | Configured (invented) | Met for villa 101 when |
|---|---|---|
| `daily_report` | tab; heading `Ground floor`; sub-heading `Plaster` | its cell says done (BR-OW-04) |
| `own_ir` | work "water supply in toilets, ground" | governing IR code in the item's code set (BR-OW-06) |
| `other_ir` | architectural; words `terrace membrane`; excluded `staircase` | same, over matching IRs; never for subject "Staircase terrace membrane - Villa 101" |
### BR-OW-02 Locating a Daily Report item
- **Statement:** For each `daily_report` item, `sync-daily-report` (parsing in `packages/domain`)
  MUST find in the item's tab exactly one column whose heading (row 1; a blank heading cell
  inherits the nearest non-blank one to its left, as merged cells do) and sub-heading (row 2) equal
  the configured texts after trimming, collapsing spaces and ignoring case, otherwise the whole
  sync fails (BR-OW-05) naming the item and the matches found.
- **Observed (legacy):** `Open_Work.py` uses exact text and silently falls back to an old copy.
- **Status:** FIXED. Data starts at row 3; the first heading cell MUST read `villa`. The item editor
  shows the column each item matched in the last good copy.
- **Examples:**

| Configured | Sheet columns (heading / sub-heading) | Result |
|---|---|---|
| ` ground  FLOOR ` / `plaster` | `Ground floor`/`Masonry`, blank/`Plaster` | column 2 (heading carried, case ignored) |
| `Ground floor` / `Plaster` | two columns `Ground floor`/`Plaster` | sync fails: 2 matches |
| `Ground floor` / `Skirting` | none | sync fails: 0 matches |
### BR-OW-03 Villa key in the Daily Report
- **Statement:** Each data row's first cell MUST be normalised by the one villa-number rule of
  [09](09-rules-register.md) and matched to `villas`; an unmatched row is ignored and listed on
  `SCR-admin-data-health`, and a villa with two rows counts an item done only if both say done.
- **Observed (legacy):** `Open_Work.py` removes spaces and "/" and upper-cases; `index.html` also
  strips leading zeros and tries a slash form, so lettered numbers can disagree.
- **Status:** FIXED.
- **Examples:**

| First cell | Result |
|---|---|
| ` 101 `; `0120/a` | villa 101; villa 120A (BR-MAP-02) |
| `999` (not in `villas`) | ignored and listed |
| `101` on two rows, only one says done | not done |
### BR-OW-04 A cell counts only when it says done
- **Statement:** A Daily Report cell is done only when its text with all spaces removed equals
  `done` ignoring case; anything else (blank, "started", a percentage, a date) is not done.
- **Observed (legacy):** `Open_Work.py` does the same; its "started" comes from the register.
- **Status:** FIXED. Civil status is two-valued; "started" is not stored in `civil_status`.
- **Examples:**

| Cell text | Result |
|---|---|
| `Done`; ` DONE ` | done |
| `done.`; `Done 80%`; `Started`; blank | not done |
### BR-OW-05 Unreadable sheet: keep the last good copy and show its age
- **Statement:** A failed sync (source unreachable, header or column check failed, or more than
  `daily_report.max_done_drop_share` (default 0.05) of the done cells would turn not done) MUST leave
  `civil_status` unchanged, show the reason on `SCR-admin-data-health`, and keep "Daily Report as
  of <time>" with the NFR-05 colours on every screen that uses civil status.
- **Observed (legacy):** `Open_Work.py` silently uses an old copy; `Code.gs` errors on a renamed tab.
- **Status:** FIXED. Why the drop guard: a cleared sheet would otherwise close most open work at
  once. `super_admin` may accept a held sync; the acceptance is audited.
- **Examples:**

| Sync | Result |
|---|---|
| succeeds | replaced; new time shown |
| tab renamed | unchanged; time turns amber then red; reason "tab not found" |
| 40% of done cells now blank | unchanged; "held" |
### BR-OW-06 Which reply codes make an IR-based item met
- **Statement:** An `own_ir` or `other_ir` item is met for a villa when its governing IR (BR-OW-09)
  exists and its code, or `pending`, is in the item's code set; defaults: `own_ir` A, B, C,
  `pending`; `other_ir` A, B, C; D is in no default set.
- **Observed (legacy):** `Open_Work.py` accepts any IR at all for the site's own IRs (even D or no
  reply) but only A, B or C for other disciplines; its own comments contradict each other.
- **Status:** CONFIRM. Ask: "If a prerequisite is one of our own IRs, may the next work open while
  that IR waits for the consultant's reply? Recommended: yes, but a rejected (D) IR never counts."
- **Examples:**

| Item kind | Governing IR code | Met (defaults) |
|---|---|---|
| `own_ir` | `pending` | yes |
| `own_ir` | D | no (legacy: yes) |
| `other_ir` | `pending` / C | no / yes |
| either | no IR | no |
### BR-OW-07 Rule format and validation
- **Statement:** `open_work_rules` holds per work a set of `civil_items` references (never
  positions), an empty set meaning the work never opens, and a save MUST be refused when an item is
  unknown or inactive, an `own_ir` item points at the rule's own work, or `own_ir` items form a
  cycle between works; deactivating an item still used by a rule is refused and names the rules.
- **Observed (legacy):** one positional text from formulas, parsed twice, checked only for count and
  range; work "valve chambers" has no generator IR type (`Open_Work.py` uses a valve pattern).
- **Status:** FIXED. A legacy work with no generator IR type becomes an `ir_types` row with
  `is_requestable = false` and its own `mapping_rules` row (BR-MAP-04): evaluated and shown like
  any work, never offered on `SCR-new-ir`. Emptying its rule retires it.
- **Examples:**

| Rule (invented items) | Result |
|---|---|
| {GF tiles, GF water supply} | saved |
| {} | saved; listed as "never opens" |
| {GF tiles, a deleted item} | refused |
| work X needs the IR of Y and Y needs the IR of X | refused: cycle |
| valve chambers {final S.O.G backfill} | saved; can open; not offered on `SCR-new-ir` |
### BR-OW-08 Evaluated once, on the server
- **Statement:** Only `recompute` ([08](08-server-api.md)) writes `open_work`, re-evaluating every
  villa x work after each Daily Report sync, register import, request or Code C change and rule
  change, and screens show its rows without re-evaluating them.
- **Observed (legacy):** the PC computed it via a report, an Excel formula and a Python mirror
  (`Open_Work.py`); `index.html` recomputed it from newer rules, so pages could disagree.
- **Status:** FIXED (AD-03). The only client-side use is the editor preview (BR-OW-12).
- **Examples:**

| One villa on `SCR-map`, `SCR-villa`, `SCR-open-work` | Result |
|---|---|
| same state and "Calculated at" time on all three | pass |
| a screen shows a state that is not in `open_work` | fail |
### BR-OW-09 Governing IR of a villa and work
- **Statement:** The governing IR of a villa and work is the one BR-REG-08 selects; the same choice
  applies over the IRs matching an `other_ir` item, and a villa x work also covered by another IR
  with a different code is listed on `SCR-admin-data-health`.
- **Observed (legacy):** "latest IR" is computed five ways across `IR_Maker.py`, `Earned.py`,
  `Open_Work.py`, `IR_Detail.py` and `Progress.py`; an audit found codes hidden by other IRs.
- **Status:** FIXED. [14](14-rules-earned-value.md) uses the same choice. Twin villas: an IR for a
  pair covers each villa separately (BR-MAP-03), and civil status is read per villa.
- **Examples:**

| IRs for villa 101, same work | Governing | Listed |
|---|---|---|
| 00001 sent 1 May, D; 00002 sent 9 May, B | 00002 (B) | 00001 D |
| 00003 for "101 & 102", B | 00003, for 101 and for 102 | nothing |
### BR-OW-10 States and their precedence
- **Statement:** Each villa x work has exactly one state: the first row of this table that applies.

| # | State | Shown as | Applies when |
|---|---|---|---|
| 1 | `finished` | Finished | governing IR code A or B |
| 2 | `sent` | Sent, no reply | governing IR code `pending` or `unknown` |
| 3 | `requested` | Requested | a request for it is `queued` or `claimed`, or `delivered` with no `matched_ir_id` yet (BR-REQ-06), or its Code C item is `resubmit_requested` ([11](11-rules-code-c.md)) |
| 4 | `returned` | Returned | code C |
| 5 | `rejected` | Rejected | code D |
| 6 | `open` | Open | no governing IR, rule not empty, every item met |
| 7 | `not_open` | Not open yet | otherwise; names the missing items in list order; hidden on villa lists when the rule is empty |

- **Observed (legacy):** `index.html` uses letters O, A-D, P, N, has no requested state, and shows
  an empty status as finished.
- **Status:** CONFIRM. Ask: "A work is open for a villa when it has at least one prerequisite, all
  are met, and it has no IR and no waiting request; after a rejection it shows Rejected, not Open,
  until someone requests it again. Correct?" Why `requested` beats C and D: a new request is the
  newest fact. A request for a split type counts for each part, a level-`all` one for each covered floor.
- **Examples:**

| Governing IR; request; items | State |
|---|---|
| B; none | finished |
| C; Code C resubmit waiting | requested |
| none; none; all met | open |
| none; none; GF tiles not done | not open: "Not open yet: waiting for GF tiles" |
### BR-OW-11 Combined views show the worst state
- **Statement:** A grouped line or villa summary shows `finished` only when every part is finished,
  else the first state any part has in the order returned (C), rejected (D), open, requested, sent,
  not open; the map colours a villa "Open work" (any work open), else "No open work" (any work
  finished, sent, requested, returned or rejected), else "Not started".
- **Observed (legacy):** one villa line could show a drainage riser's B over a water-supply riser's
  C; `IR_Detail.py` ranks C before D; `index.html` coloured the map open / any code / nothing.
- **Status:** FIXED. The only worst-state order, used by every combined view (BR-CC-06 included);
  C before D as in the legacy, as a C waits on the site's answer. Twin tiles on `SCR-open-work`
  merge only when both villas are open.
- **Examples:**

| Parts of one line | Shown |
|---|---|
| drainage riser B, water-supply riser C | returned |
| drainage riser D, water-supply riser C | returned |
| both B | finished |
| one open, one finished | open |
| one finished, one not open | not open |
### BR-OW-12 The rule editor shows the impact before saving
- **Statement:** Before a change to `open_work_rules` or `civil_items` is saved, the editor MUST
  show which villa x works would open and which would close (counts and list, by `packages/domain`
  on current data); a save that changes any state needs a confirmation; every save is audited.
- **Observed (legacy):** rules changed through spreadsheet formulas with no preview.
- **Status:** FIXED. Shown on `SCR-admin-open-work-rules`; the next `recompute` is authoritative.
- **Examples:**

| Change (invented) | Preview |
|---|---|
| remove GF tiles from "Fixtures, ground" | "18 would open, 0 would close"; confirmation needed |
| rename an item only | "0 would open, 0 would close"; no confirmation |
