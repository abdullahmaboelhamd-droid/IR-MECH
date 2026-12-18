# 11 Rules: Code C items and comment extraction

A Code C item is an IR revision returned with code C that needs the site's answer: resubmit, or not
ready. States (fixed): `awaiting_answer -> resubmit_requested | not_ready -> resubmitted -> closed`.
Table `code_c_items`: [05](05-data-model-core.md); screen `SCR-code-c`: [18](18-screens-field.md);
resubmit packages: BR-MAKE-09 in [10](10-rules-ir-requests.md); alerts: [12](12-rules-notifications.md).
Current revision, code and mechanical IR are defined only in [09](09-rules-register.md).

### BR-CC-01 Detection and identity
- **Statement:** There is exactly one item per mechanical base (BR-REG-04) whose current revision
  (BR-REG-06) has code C, identified by base + revision and carrying that IR's villas, IR type and
  floor; `recompute` creates it from the register import alone, so no other job can delay it.
- **Observed (legacy):** alerts waited for the whole open-work step to succeed (IR_Daily.py), and
  Code.gs appended items by IR number text and never updated them.
- **Status:** FIXED

| Current revision of base 00001 | Item |
|---|---|
| Rev01, code C (recompute run twice) | one item `DEMO-CIR-MECH-00001-Rev01` |
| Rev01, code `B/C` (unknown) | no item; listed on data health |
### BR-CC-02 Lifecycle
- **Statement:** An item changes state only as below, and every change is kept in its history with
  who, when and why.
- **Observed (legacy):** Code.gs had a free-text response column and a PC status whose prefix
  "Created" locked the row.
- **Status:** FIXED

| From | Event (who) | To |
|---|---|---|
| none | current revision has code C (`recompute`) | awaiting_answer |
| awaiting_answer, not_ready | answer "Resubmit" (BR-CC-03) | resubmit_requested; resubmit request queued |
| resubmit_requested (request still queued), awaiting_answer | answer "Not ready" | not_ready; queued resubmit cancelled |
| resubmit_requested | resubmit delivered (`agent`) | resubmitted |
| resubmit_requested | resubmit failed | awaiting_answer, showing "Last resubmit failed: {reason}" |
| any open state | BR-CC-05 condition (`recompute`) | closed, with the reason |
| closed | the same revision is current with code C again | awaiting_answer, history kept |
### BR-CC-03 Who may answer
- **Statement:** An answer is accepted from the assignee, any `manager` or any `super_admin` when the
  item is assigned, and from any `engineer`, `manager` or `super_admin` when it is not; never from a
  `viewer` or the `agent`.
- **Observed (legacy):** Code.gs let only the named person answer an assigned item, with no manager exception.
- **Status:** OPEN (OD-11), default as stated; `manager` rights depend on OD-09.

| Item assigned to engineer E1 | Result |
|---|---|
| a `manager` answers | accepted |
| engineer E2 answers | refused: "This item is assigned to E1" |
### BR-CC-04 The two answers and changing them
- **Statement:** The only answers are "Resubmit" (the site has fixed the comments: make the next
  revision) and "Not ready" (not fixed yet: nothing is made, the item stays open); an answer can be
  changed until the agent claims the resubmit, after which it is refused. "Resubmit" is refused
  (INVALID_STATE) while the item's IR has no IR type (unmapped or mapped to `ignore`, BR-MAP-04):
  "This IR has no IR type yet: ask the administrator to map it"; "Not ready" stays possible.
- **Observed (legacy):** Code.gs stored any unknown answer as "Not ready"; IR_Maker.py made an IR of
  unknown type with code `IR` and no attachments.
- **Status:** CONFIRM: the plain meaning of each answer, as written here. The no-IR-type refusal: FIXED.

| Sequence | Result |
|---|---|
| "Not ready", then "Resubmit" before the claim | resubmit queued; both answers in history |
| "Resubmit", then "Not ready" after the claim | refused: "Too late: the office PC is making Rev02" |
| "Resubmit" on 00003 Rev00 C, subject unmapped | refused: "This IR has no IR type yet: ask the administrator to map it" |
### BR-CC-05 Automatic closing
- **Statement:** At every `recompute` an open item closes when its base's current revision is newer
  (`new_revision`), its code is no longer C (`code_changed`), or its base left the register
  (`left_register`, also listed on data health, since removal may be a register mistake).
- **Observed (legacy):** Code.gs never closed items; index.html hid them using a list the PC pushed.
- **Status:** FIXED

| Register change for item Rev01 | Result |
|---|---|
| Rev02 appears; or DC corrects Rev01 to B | closed `new_revision`; closed `code_changed` |
| base 00001 missing from an applied import, then back | closed `left_register` and listed; reopened |
### BR-CC-06 Each IR type separately; combined views show the worst
- **Statement:** Items and villa states are kept per IR type, never per group; any view combining
  several IR types shows the worst state of its parts by the one order of BR-OW-11
  ([13](13-rules-open-work.md); C before D) and lists every part, so a C is never hidden behind a B.
- **Observed (legacy):** the status report (ir_status.py) kept one code per work, so a C could sit
  behind a B (found by the audit); IR_Detail.py already took the worst code (C, D, P, B, A), as here.
- **Status:** FIXED

| "Plumbing risers" for villa 101 | Combined view |
|---|---|
| drainage riser B, water-supply riser C | Returned (C); both parts listed |
| drainage riser D, water-supply riser C | Returned (C); both parts listed |
| drainage riser A, water-supply riser B | Finished; both parts listed |
### BR-CC-07 Assignment
- **Statement:** A new item is unassigned; a `manager` or `super_admin` may assign it to one active
  `engineer` or clear the assignment, each change audited and notified to the new assignee; every
  role sees every item (screens may filter to "mine").
- **Observed (legacy):** Code.gs had a free-text "For" name, filled by the PC or by hand; it hid
  items assigned to someone else, and managers had no team view.
- **Status:** FIXED

| Action | Result |
|---|---|
| `manager` assigns item to E1 | E1 notified; E1, managers and `super_admin` may answer |
| `engineer` tries to assign | refused |
### BR-CC-08 Comment extraction is best-effort and configured
- **Statement:** The agent's `reply-comments` job opens `<base>-Rev<NN>.pdf` from `paths.reply_folders`
  (in order) and sends the raw text and annotation text inside `code_c.comment_box` on page
  `code_c.comment_page` only if the page holds every `code_c.page_markers` text; the domain strips
  `code_c.strip_patterns` and drops text outside `code_c.length_range` or wholly matching
  `code_c.reject_patterns`; no OCR; empty results retry for `code_c.comment_retry_days` (14) and
  after any of these settings changes.
- **Observed (legacy):** C_Comments.py used a fixed rectangle and exact page size, rejected any
  remark containing the word "comments", and silently found nothing for many replies.
- **Status:** FIXED. Position and filters are `app_settings` edited in the admin console
  ([20](20-admin-console.md)), never code.

| Reply PDF | Comment |
|---|---|
| typed remark "Fix pipe support at riser" in the box | stored, labelled "Read automatically - check the reply" |
| scanned image only, or only "Comments: approved as noted" | none |
### BR-CC-09 Missing comment and manual entry
- **Statement:** An item with no comment shows "Comment not read yet - open the reply"; any user who
  may answer it (BR-CC-03) may type or edit the comment, which is labelled "Typed by {name}", audited
  and never overwritten by a later extraction.
- **Observed (legacy):** a missing comment became a spreadsheet formula text that only some views
  resolved (C_Comments.py).
- **Status:** FIXED

| Situation | Shown |
|---|---|
| no comment; E1 types one; extraction later finds text | "Typed by E1" text kept |
| `viewer` opens the item | comment shown; no edit control |
### BR-CC-10 Viewing the reply page
- **Statement:** When the agent has uploaded the reply's page one to the private bucket
  ([16](16-pc-agent.md)), any signed-in role can open it from the item and it is kept on the phone
  for offline viewing; otherwise the item shows "Reply not uploaded yet".
- **Observed (legacy):** only the PC read replies (C_Comments.py); index.html never showed them.
- **Status:** OPEN (OD-02): the agent uploads only while `code_c.upload_reply_pages` is on (default
  false; turned on only once OD-02 allows it); until then the message shows.

| Reply page | Item shows |
|---|---|
| uploaded | "Open the reply" |
| not uploaded | "Reply not uploaded yet" |
### BR-CC-11 Answering offline
- **Statement:** An answer, assignment or typed comment made offline waits in the per-user outbox
  with a client UUID (AD-11), shows "Waiting to send" on the item, and is re-checked by the server on
  arrival; if it no longer applies, the outbox says why in plain words and lets the user discard it.
- **Observed (legacy):** index.html did not queue Code C answers; offline they simply failed.
- **Status:** FIXED

| Offline "Resubmit" for Rev01, delivered later | Result |
|---|---|
| item unchanged; sent twice by the outbox | applied once |
| Rev02 reached the register meanwhile | not applied: "Rev01 is no longer current: Rev02 is in the register" |
