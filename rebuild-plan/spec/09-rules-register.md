# 09 Rules: register import, IR identity and mapping

The one definition of how a register row becomes an IR revision, which revision is current, which IR
is mechanical, and which villas, IR type and floor it concerns. The legacy decided each in up to five
places that disagreed, so each lives once in `packages/domain` (AD-03); files 10-15 link here and never
re-derive. `register.*` settings live in `app_settings` ([06](06-data-model-config.md)). "Listed" means
shown on `SCR-admin-data-health` with the row, problem and raw value, never fixed silently.

## Normalised row: what the PC agent delivers (it interprets nothing, AD-03; V2 sends the same, AD-16)

| Field | Header names (seed of the setting `register.header_aliases`) | Required |
|---|---|---|
| `ir_number` | Submittal No., IR No. | yes |
| `revision`; `villa_cell` | Rev., Rev; Villa | no |
| `discipline` | Discipline, Section, Discipline/Section | yes |
| `zone`; `subject` | Zone; Subject | yes |
| `reply_code` | Action, Code | yes |
| `date_sent` | Date Sent | no |
| `reply_date` | Reply Date, Date Returned (confirm the real header during SP-5) | no |
| `register_serial`; `current_flag` | Serial, S/N; Last Rev., Last Rev | no |
| `source_ref` | none: sheet name + row number, added by the agent | yes |

### BR-REG-01 Rows and columns
- **Statement:** The header row is the first of the first `register.header_scan_rows` (default 30)
  rows, in the first sheet having one, holding each required header exactly once (matched trimmed,
  ignoring case; never by position); rows with a number or subject go out trimmed, blank as null,
  dates ISO (text in a date cell: null and a warning), until `register.max_blank_rows` (500) blanks.
- **Observed (legacy):** IR_Maker.py and ir_status.py use different header words, depths and aliases.
- **Status:** FIXED

| Workbook | Result |
|---|---|
| headers on row 4, columns reordered; villa cell holds the number 101 | found by name; `"101"` |
| no "Zone" header, or two "Subject" headers | fails: "Zone not found" / "Subject appears twice" |
### BR-REG-02 Read a copy; changed and unchanged files
- **Statement:** The agent reads only its own copy of `paths.register_file` (never locking the
  original), re-copies up to 3 times while size or modified time change during the copy, then ends
  "register busy"; a copy with the last applied import's SHA-256 is "unchanged" and applies nothing.
- **Observed (legacy):** IR_Maker.py reads the original; IR_Detail.py fails if it changes mid-scan.
- **Status:** FIXED

| Situation | Result |
|---|---|
| DC saves the file during all 3 copies | nothing imported; outcome "register busy" |
| same file again / re-saved with identical rows | "unchanged" / zero changes, zero notifications |
### BR-REG-03 Base number and revision
- **Statement:** Upper-cased without spaces, `ir_number` MUST match `register.number_pattern` (default
  `^(?<base>.+-CIR-(?<discipline>[A-Z]+)-(?<serial>\d+))([-._]?REV[-._]?(?<rev>\d+))?$`); the revision
  is `rev`, else the `revision` field; a row with no match or no revision is listed, not imported, and
  of two rows with the same base and revision the later is kept and both are listed.
- **Observed (legacy):** IR_Maker.py gives `Rev.01` or a separate Rev column revision 0.
- **Status:** FIXED

| `ir_number` (`revision`) | Result |
|---|---|
| `demo-cir-mech-00001-rev02`; `DEMO-CIR-MECH-00001` (`1`) | base `DEMO-CIR-MECH-00001` rev 2; rev 1 |
| `DEMO-CIR-MECH-00001` (blank) | not imported; listed "no revision" |
### BR-REG-04 Mechanical IR (the only definition)
- **Statement:** An IR is mechanical exactly when the `discipline` part of its number is in
  `register.mech_tokens` (default `MECH`); the `discipline` field is a cross-check (mismatch listed).
- **Observed (legacy):** five different tests across IR_Maker.py, IR_Detail.py, Progress.py, Earned.py.
- **Status:** FIXED

| Number / `discipline` field | Mechanical? |
|---|---|
| `DEMO-CIR-MECH-00001-Rev00` / MECH | yes |
| `DEMO-CIR-ARCH-00002-Rev00` / MECH | no; listed as a disagreement |
### BR-REG-05 Zone filter
- **Statement:** A row is stored when its `zone`, upper-cased without spaces, is in `register.zones`
  or is blank (blank is listed); all disciplines of the zone are stored, because open-work
  prerequisites include other disciplines' IRs ([13](13-rules-open-work.md)).
- **Observed (legacy):** IR_Detail.py keeps the zone, Open_Work.py also blanks, IR_Maker.py all zones.
- **Status:** FIXED

| Zone (setting `Z1`) | Result |
|---|---|
| `z 1`; blank | stored; stored and listed |
| `Z2` | not stored; counted in the import summary |
### BR-REG-06 Current revision (the only definition)
- **Statement:** The current revision of a base is the single row whose `current_flag` reads
  "current" (ignoring case and spaces), else, when no row or several rows say so, the highest
  revision; the base is listed whenever the flag is missing, not unique or not on the highest revision.
- **Observed (legacy):** IR_Maker.py (two ways), Earned.py, Open_Work.py, Progress.py each differ.
- **Status:** FIXED

| Rows of one base | Current |
|---|---|
| Rev00 superseded, Rev01 current | Rev01 |
| Rev00 current, Rev01 current | Rev01; listed "flag not unique" |
### BR-REG-07 Reply code
- **Statement:** The trimmed, upper-cased code is A, B, C or D when it is exactly that letter,
  optionally after the word `CODE`; `pending` when blank or `PENDING`; anything else is `unknown`,
  keeps its raw text, is listed, and is never read as a letter.
- **Observed (legacy):** IR_Maker.py keeps any text; IR_Detail.py aborts the run on an unknown code.
- **Status:** FIXED

| Cell | Code |
|---|---|
| ` b `, `Code C`, blank | B, C, pending |
| `B/C`, `approved` | unknown; listed |
### BR-REG-08 State of a villa for an IR type
- **Statement:** For each villa, IR type and floor, the state is the code of the current revision of
  the latest IR covering them (later `date_sent` of the current revision, a missing date counting as
  oldest, then higher `serial`), or `none`; an IR covers its own type and floor, each part of a split
  type (BR-MAKE-02) and, for level `all`, each floor in `ir_types.covers_floor_keys` (BR-MAP-05).
- **Observed (legacy):** Open_Work.py uses date order, IR_Maker.py the number; date order is inferred
  from the audit (4 groups explained only by it), and WP-2.4 confirms it on the golden data.
- **Status:** FIXED. The parity run ([22](22-test-catalogue.md)) compares it with that check.

| IRs covering villa 101 | State |
|---|---|
| BW, ground: 00005 Rev00 D sent 2027-01-04 and 00009 Rev00 B sent 2027-02-01; or no IR | B; or none |
| drainage riser: combined riser 00011 B sent 2027-01-04; drainage riser 00012 C sent 2027-03-01 | C (the newer governs) |
### BR-REG-09 Import guard
- **Statement:** An import that, against the last applied one, removes more base+revision rows than
  `register.guard_max_removed` (default the larger of 10 rows and 2%) or turns that many answered
  codes back to pending is held unapplied until a `super_admin` applies or rejects it.
- **Observed (legacy):** no register guard; IR_Detail.py refuses a villa feed that changed too much.
- **Status:** FIXED. The hold alerts `super_admin` ([12](12-rules-notifications.md)).

| Previous rows -> new rows | Result |
|---|---|
| 1,000 -> 995 | applied |
| 1,000 -> 0 | held |
### BR-MAP-01 Villas of a row
- **Statement:** The villas are the union of tokens in the subject's villa part (after the last
  `- Villa(s)`, up to the word `Type`) and in `villa_cell`, split on `,` `&` `;` `and`, spaces, `-` or
  `/` between numbers (a lone letter stays with its number); unknown, differing or missing villas: listed.
- **Observed (legacy):** IR_Maker.py reads only the subject, with fixed wording; others add the cell.
- **Status:** FIXED

| Subject villa part / `villa_cell` | Villas |
|---|---|
| `Villa 101, 102 Type S9A` / `101, 102` | 101, 102 |
| `Villa 101 Type T9` / `103` | 101, 103; listed as a disagreement |
### BR-MAP-02 Villa number normalisation (one way)
- **Statement:** A villa token is normalised by converting Arabic-Indic and Persian digits to ASCII,
  removing spaces, a trailing `.0` and leading zeros, upper-casing, and joining one trailing letter
  written with or without `/` or a space, so a lettered villa is always digits + letter.
- **Observed (legacy):** IR_Maker.py splits `101/A`, ir_status.py keeps it, the villa table has `101A`.
- **Status:** FIXED

| Token | Villa |
|---|---|
| `0101`, `101.0`, `101/a`, `101 A`, `١٠١`, `۱۰۱` | 101, 101, 101A, 101A, 101, 101 |
| `101AB` | not a villa; listed |
### BR-MAP-03 Twin coverage is per villa
- **Statement:** An IR covering several villas (a twin pair or any list) creates one `ir_villas` row
  per villa, and every per-villa rule (state, duplicates, open work, Code C) checks each villa alone.
- **Observed (legacy):** IR_Maker.py matched the exact villa set, so villa 101 alone looked "new".
- **Status:** FIXED

| Register IR | Villa 101 covered? |
|---|---|
| villas 101, 102 | yes |
| villa 102 only | no |
### BR-MAP-04 Subject to IR type (one ordered table)
- **Statement:** The work text (subject before the villa part, minus `register.subject_prefix`, as
  lower-case words) gets the IR type of the first `mapping_rules` row by unique ascending `priority`
  with a keyword at a word start, a member of every "also" group and no exclusion; no match leaves it
  empty and lists the subject as unmapped on `SCR-admin-mapping` (which also tests any subject).
- **Observed (legacy):** IR_Maker.py, Progress.py, Open_Work.py, Earned.py, ir_status.py each classify.
- **Status:** FIXED. A rule may map to `ignore`. EV and open-work rules use IR types, never keywords.

| Rules: p10 "water supply riser", p20 "drainage riser", p90 "riser" | Result |
|---|---|
| "Drainage Riser Installation" | the p20 IR type, not p90 |
| "Valve Chamber Installation", with p30 "valve chamber" before p40 "valve" (excluding "chamber") | the p30 valve-chamber type (BR-OW-07), not the p40 isolation-valve type |
| "Painting of Walls" | unmapped |
### BR-MAP-05 Floor of a row; fixed levels
- **Statement:** The floor is the IR type's fixed level `ground`, `first` or `roof`, else none for level
  `all`, else the `floors` name or alias in the work text (longest first), else none (listed, never
  defaulted, if the type needs a floor); requests and works use the same key: a fixed-level request
  stores the level, a level-`all` IR or request stands for each floor in `ir_types.covers_floor_keys`.
- **Observed (legacy):** a missing floor became ground floor (IR_Maker.py, sync_drawings.py); the audit
  counts one "All Floors" fixtures IR for both the ground and first fixtures works.
- **Status:** FIXED

| Work text (IR type) | Floor |
|---|---|
| "…Inside First Floor Toilets"; "…at Upper Roof"; "…Inside Toilets" (type needs a floor) | First; Upper Roof (not Roof); none, listed |
| "…Floor Drains at Ground Floor" (level `ground`); then a ground floor-drain request | Ground; the request (stored Ground) is a duplicate (BR-REQ-05) |
| "…Plumbing Fixtures" (level `all`, covers ground and first), code B | none; fixtures works ground and first both `finished` |
### BR-MAP-06 Manual overrides survive re-import
- **Statement:** A `mapping_overrides` entry, keyed by base number and saved by `super_admin` with a
  reason, replaces the IR type, floor or villas of every revision of that base on every import, and
  is listed as stale, never deleted, when its base leaves the register.
- **Observed (legacy):** IR_Maker.py and ir_status.py had no overrides; one mark lived in an audit export.
- **Status:** FIXED

| Situation | Result |
|---|---|
| override "ignore" on base 00007, then re-import | base 00007 still ignored |
| base 00007 removed from the register | override kept; listed as stale |
## Golden data (private, by role)
The legacy audit snapshot is real data: `fixtures-private/` only, never committed or quoted. Its
register export tests BR-REG-03, BR-REG-06, BR-REG-07, BR-MAP-01 to BR-MAP-05; its per-villa check
BR-REG-08, BR-MAP-03; its conflicts list BR-CC-06; its Code C list BR-CC-01 ([11](11-rules-code-c.md)).
Synthetic `fixtures/` (invented: villa 101, base 00001) MUST cover every rule in this file.
