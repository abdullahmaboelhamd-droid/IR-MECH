# 10 Rules: IR requests, package creation and resubmits

How a site request becomes an IR package (states and moves: BR-REQ-06). Roles
[02](02-roles-permissions.md), tables [05](05-data-model-core.md), publishing [17](17-pc-agent-safety.md),
screens [18](18-screens-field.md), register terms [09](09-rules-register.md).

### BR-REQ-01 Validation at submit
- **Statement:** The server MUST reject an item unless its villa is in `villas`, its IR type is
  active, its floor is one of the type's allowed floors when it has any and else empty (the server
  then stores the type's fixed level, BR-MAP-05), and its contractor and request stage are active.
- **Observed (legacy):** lists checked only in index.html; IR_Maker.py used ground drawings if no floor.
- **Status:** FIXED. The phone runs the same checks before sending, so errors show early.

| Item | Result |
|---|---|
| villa 101, "Drainage inside toilets", First, Contractor A, installation | accepted |
| same with no floor | rejected: "Choose a floor for Drainage inside toilets" |
### BR-REQ-02 Entering several villas
- **Statement:** The villa box splits on `,` `،` `;` `&` `+` `و`, new lines and spaces, a lone letter
  joining its number (`101 A`, `101/A`: 101A; `101/102`: two); expands `a-b` `a–b` `a to b` `a..b` if
  0 < b-a ≤ `requests.max_range_span` (59); normalises (BR-MAP-02); drops repeats; a bad range or
  unknown villa errors.
- **Observed (legacy):** index.html made a bogus chip from a bad range; IR_Maker.py split on `-`.
- **Status:** FIXED

| Typed | Villas |
|---|---|
| `101-103، 105 و 107 A` | 101, 102, 103, 105, 107A |
| `110-104` | error "110-104 is not a valid range" |
### BR-REQ-03 Twin pairs are one request
- **Statement:** A villa with a twin in `villas` is always requested with its pair, as one item.
- **Observed (legacy):** index.html turned a twin into "a & b"; the register also has one-villa IRs.
- **Status:** CONFIRM: "a twin villa is always inspected together with its pair."

| Typed (101 and 102 are twins) | Items |
|---|---|
| `101`, or `101, 102` | one item: 101 & 102 |
| `103` (no twin) | one item: 103 |
### BR-REQ-04 Send size, confirmation, idempotency
- **Statement:** A send holds at most `requests.max_per_send` (300) items (villa or pair x IR type x
  floor), asks for confirmation with counts per type from `requests.confirm_from` (15) items, and
  carries a batch UUID plus a client UUID per item, each created at most once by the server (AD-11).
- **Observed (legacy):** index.html had these limits; Code.gs de-duplicated on the batch only.
- **Status:** FIXED

| Send | Result |
|---|---|
| 15 items, re-sent twice by the outbox | one confirmation; 15 requests, not 45 |
| 301 items | refused: "Too many (301). At most 300 per send: split it" |
### BR-REQ-05 Duplicates, per villa, checked twice
- **Statement:** Per villa, IR type (after splitting) and floor (BR-MAP-05), a villa is covered by a
  queued or claimed request, a delivered one not yet in the register for `requests.delivered_blocks_days`
  (14), or a state (BR-REG-08) other than `none` or D; all villas covered makes the item `duplicate`,
  some covered makes it proceed for the rest; checked at submit and again at claim (the register moves).
- **Observed (legacy):** IR_Bridge.py: 3-day memory; IR_Maker.py: exact villa-set check, D never again.
- **Status:** OPEN (OD-12), option 1: D allows a new request; the delivered window is a technical guard.

| Villa 101, BW, ground floor | Outcome |
|---|---|
| state D, no active request | accepted |
| state B; state C | duplicate "Already sent…"; duplicate "…on the Code C page" |
### BR-REQ-06 Lifecycle and who may cancel
- **Statement:** A request changes state only as below; recompute matches each delivered part to the
  first register IR covering its villa, IR type and floor sent on or after delivery (`matched_ir_id`).
- **Observed (legacy):** Code.gs knew only "empty" and "processed"; nothing could be cancelled.
- **Status:** FIXED

| From | Event (who) | To |
|---|---|---|
| new | submit (`engineer`, `manager`, `super_admin`): valid and not covered / covered (BR-REQ-05) | queued / duplicate |
| queued | cancel (requester, `manager`, `super_admin`); resubmit: "Not ready" or failed re-check | cancelled |
| queued | claim (`agent`; register import not older than `make.max_register_age_minutes`, 60): re-check passes / finds it covered (BR-REQ-05) | claimed / duplicate |
| claimed | no result within `make.claim_timeout_minutes` (30) | queued |
| claimed | report with destination `shadow` (`agent`) | queued; `shadow_result_at` set, event `shadow_result`; later shadow claims skip it, nothing reaches DC |
| claimed | report with destination `delivery` (`agent`) | a part `publish_retry`: queued, attempts + 1, at `requests.max_attempts` (3) failed `publish_failed`; else delivered / failed (BR-MAKE-02) |
| claimed | cancel (anyone) | refused: "Too late: the office PC is making it" |
| failed | requeue (`super_admin`, after fixing the cause) | queued |
| delivered / duplicate / failed (`legacy_import`) | shadow claim (`agent`, staging only, AG-66) | unchanged |
### BR-REQ-07 What the requester sees
- **Statement:** Each outcome shows its sentence below (string-catalogue keys) in `SCR-history` and
  the notification ([12](12-rules-notifications.md)); technical detail goes only to `super_admin`; an
  unreachable drive or stale register never fails a request: it stays queued, the admin is alerted.
- **Observed (legacy):** index.html showed the raw PC status text ("Created (type not in…)") as is.
- **Status:** FIXED

| State (reason) | Requester sees |
|---|---|
| queued / claimed | "Waiting for the office PC" / "Being made now" |
| delivered | "IR made and placed in the IR folder" |
| delivered (no drawings) | "IR made without drawings: none found for this villa type and floor" |
| delivered (partial) | "IR made for villa 102 only: villa 101 already has one" |
| duplicate (request) | "Already requested by {name} on {date}" |
| duplicate (register) | "Already sent as {IR} Rev{NN}: approved" (A, B) / "…: waiting for the consultant's reply" (pending, unknown) |
| duplicate (code C) | "This IR came back with code C: answer it on the Code C page" |
| failed | "Could not be made: {plain reason}. The admin has been told." |
| cancelled | "Cancelled by {name}" |
### BR-MAKE-01 Package order and adapter
- **Statement:** Per claimed part the domain computes a package order (number, revision, villas, villa
  types, wording, short code, floor, level, description, contract references, inspection and submit
  dates, steps, folder, `make.zone`, `make.inspection_time`, `make.submitted_by`); the agent hands it
  unchanged to the one generator adapter (AD-08), which returns a manifest (outcome, files, warnings).
- **Observed (legacy):** IR_Daily.py drove the generator by imitating its window; it reads the PC date.
- **Status:** FIXED. The order, not the generator, is authoritative: the generator only renders it.

| Order | Manifest |
|---|---|
| villa 101, valid type, 2 drawings found | delivered; document + 2 PDFs listed |
| generator raises an error | failed "generator error"; nothing published |
### BR-MAKE-02 Types that split
- **Statement:** A request for an IR type with a split list becomes one part per listed type, each
  with its own duplicate check, package and outcome; the request is delivered when every
  non-duplicate part is delivered, and failed (parts listed) if any part fails; an IR of the split
  type itself (an old combined IR) covers each part (BR-REG-08).
- **Observed (legacy):** IR_Maker.py split a plumbing riser in two; an old combined IR counted for both.
- **Status:** FIXED

| "Plumbing risers", villa 101 | Parts |
|---|---|
| no riser IRs yet | drainage riser package + water-supply riser package |
| drainage riser state B; or an old combined riser IR with code B | water-supply riser only, drainage part duplicate; or both parts duplicate |
### BR-MAKE-03 Floor wording and fixed levels
- **Statement:** The wording applies the type's floor rule to the floor's printed name (none: as is;
  before: floor first; after: floor last; placeholder: `{FLOOR}` replaced), single-spaced; a fixed
  level is the floor (BR-MAP-05), and level `all` prints "All Floors", no floor in wording or folder.
- **Observed (legacy):** IR_Maker.py left a double space for no floor; floor-less types got one.
- **Status:** FIXED

| Rule, wording, floor | Printed |
|---|---|
| before, "Builder Work", First | "First Floor Builder Work" |
| level `all` (no floor asked), "Installation of Plumbing Fixtures" | wording unchanged; level "All Floors"; no floor part in the folder |
### BR-MAKE-04 Number, description and villa type
- **Statement:** A new IR prints `make.placeholder_ir_number` (all-zero number; DC assigns the real
  one) and Rev00, a resubmit its base and next revision; a new IR's description `<make.description_prefix>
  <wording> - Villa <villas joined by ", "> Type <printed type>` (villa type `code`, plus its
  `mirror_suffix` for a mirrored villa) MUST parse back by BR-MAP-01, BR-MAP-04, BR-MAP-05 to the
  same villas, type, floor (checked on save and in BR-MAKE-07).
- **Observed (legacy):** IR_Maker.py's prefix was a setting but its parser hard-coded it; two mirror forms.
- **Status:** CONFIRM: the `mirror_suffix` DC expects per villa type (seeded from the legacy table).

| Part | Printed |
|---|---|
| new: 101 + 102, S9A, BW, First | placeholder, Rev00, "Inspection Request for First Floor Builder Work - Villa 101, 102 Type S9A" |
| new: 103, mirror of T9 (`mirror_suffix` `M`), BW, First | "... Builder Work - Villa 103 Type T9M"; folder part `T9M` (BR-MAKE-08) |
| wording parses back to another IR type | IR type save refused, naming the rule that matched |
### BR-MAKE-05 Inspection date
- **Statement:** The inspection date is the first day after the make date (in `project.time_zone`) that
  is not `make.weekly_day_off` and not in `make.holidays`; the submit date is the make date.
- **Observed (legacy):** IR_Maker.py: tomorrow, or Saturday when tomorrow is Friday, from its own clock.
- **Status:** CONFIRM: the weekly day off (legacy: Friday) and whether holidays are skipped.

| Made on | Inspection date |
|---|---|
| Wednesday 2027-01-06 | Thursday 07/01/2027 |
| Thursday 2027-01-07 | Saturday 09/01/2027, not Friday |
### BR-MAKE-06 Attachment selection
- **Statement:** Attachments are the `.pdf` files (not starting `~` or `.`) of each step's folder
  `paths.attachments_folder/<base villa type>/<step path>`, `{floor}` replaced by the part's floor, in
  step order (names matched ignoring case and punctuation, floors also by alias; a flagged step adds
  one sub-folder level); backup steps run only if the main steps found none.
- **Observed (legacy):** IR_Maker.py took ground drawings for no floor; same-named PDFs overwrote.
- **Status:** FIXED. A repeated file name is skipped with a warning; impossible floor steps fail on save.

| Villa type, steps, floor | Attachments |
|---|---|
| T9M (mirror of T9), `DR/{floor}`, First | all PDFs of `T9/DR/FIRST` |
| main `BW/{floor}` empty, backup `DR/{floor}` has 2 | the 2 backup PDFs |
### BR-MAKE-07 Package verification
- **Statement:** A part is published only with one document free of `{…}` placeholders that holds
  number, revision, villas, description and inspection date; every manifest PDF present, starting
  `%PDF`, `%%EOF` in its last 4,096 bytes; zero PDFs only as "no drawings"; no other file.
- **Observed (legacy):** IR_Maker.py checked only the attachment count; a rerun left stale PDFs.
- **Status:** FIXED

| Built folder | Result |
|---|---|
| document + 2 valid PDFs | published |
| document still contains `{DESC}` | failed "package check"; `super_admin` alerted |
### BR-MAKE-08 Folder name and collisions
- **Statement:** The folder is `IR_<short code>_<printed type>_<FLOOR>_V<villas joined by "-">`, plus
  `_Rev<NN>` for a resubmit, no floor part when none, `\/:*?"<>|` replaced by `-`; an existing folder
  of the same request counts as delivered, any other fails the part "name taken", never overwritten.
- **Observed (legacy):** IR_Maker.py gave WS, DR and FD to two types each; IR_Daily.py kept old folders.
- **Status:** FIXED. Types MAY share a short code only if their floor parts never coincide (save check).

| Part | Folder |
|---|---|
| BW, T9, First, villa 101; WS toilets (ground, first) and WS roof (level `roof`) sharing `WS` | `IR_BW_T9_FIRST_V101`; saved |
| same name exists from another request; two floor-less types sharing a code | failed "name taken"; save refused |
### BR-MAKE-09 Resubmits
- **Statement:** A resubmit comes only from a "Resubmit" answer ([11](11-rules-code-c.md), BR-CC-04), is
  re-checked at claim (revision still current and still C, else cancelled "the register changed"),
  keeps the base, takes the next revision, uses the register subject verbatim as description; no split.
- **Observed (legacy):** IR_Bridge.py did not re-check the code; two paths disagreed on combined risers.
- **Status:** FIXED

| Code C item | Result |
|---|---|
| 00001 Rev01 C, still current | Rev02 package, same subject text |
| register now shows Rev02; 00003 Rev00 C with an unmapped subject | nothing made, item closed `new_revision`; "Resubmit" refused (BR-CC-04) |
