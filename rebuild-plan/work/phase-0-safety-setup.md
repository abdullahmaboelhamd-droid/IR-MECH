# Phase 0: safety, instruction cleanup, legacy inventory, Owner decisions

Gate G0 ([00-index](00-index.md)). All five WPs are document WPs ([00-index](00-index.md)
section 3): no code, and nothing is written to the public repository or any company source, nor
to the legacy package except the approved SUPERSEDED headers of
[method/09](../method/09-instruction-cleanup.md) step 5. Until WP-1.2, `docs/...` means the private workspace
([where things live](../AGENTS.md#where-things-live)). Real data collected here goes to
`fixtures-private/` inside the workspace; WP-1.2 moves it, never commits it. Spec changes found
here wait as decision records ([00-index](00-index.md) section 4).

Why first: the legacy was built without engineering discipline and some of its notes are wrong.
Before anything is built, the AI must know what is exposed, which old instructions steer it, what
the legacy really does, and what the Owner decides.

## WP-0.1 Safety and orientation
- **Goal:** Prove the public repository exposes no secret or legacy package, record where every
  legacy piece lives, and record a baseline showing the legacy runs untouched.
- **Depends on:** nothing (first session, [M-SESSION](../AGENTS.md#m-session-session-protocol)).
- **Read first:** [AGENTS.md](../AGENTS.md) M-NEVER; [method/08](../method/08-code-and-repo-rules.md)
  M-PUBLIC, M-SECRET; [spec/01](../spec/01-product-scope.md) section 3; the glossary's Legacy
  entry ([spec/00](../spec/00-index.md)).
- **Deliverables:** the Owner's language in `STATUS.md`; a secrets scanner (decision record,
  M-DEP) run read-only over the public clone's tracked files and its whole history;
  `tracked-files-check.md`: any tracked legacy file, workbook, PDF, settings file or key-shaped
  string (repository-relative paths, never values); `.local-evidence/WP-0.1/legacy-locations.md`
  (full location of each legacy piece; never committed anywhere); `legacy-baseline.md`: today's
  answers to the legacy-untouched check (below).
- **Acceptance:** the whole history scanned; every legacy piece located or marked "not found";
  M-SECRET item 6 (no legacy package inside a repository working tree) checked.
- **Evidence:** `docs/evidence/WP-0.1/`: scan counts and finding types, the baseline (PROVEN-LIVE).
- **Owner:** pick the language; confirm where the legacy package and the office job live; run
  the legacy-untouched check (below). About 20 minutes.
- **Stop if:** a secret, real data or the legacy package is tracked (tell him without the value,
  recommend rotation, wait: rotating a legacy key can stop the legacy app); the legacy package is
  inside a repository working tree (record it; never move it without his approval: the office job
  may run from it).

**The legacy-untouched check.** Done by the Owner in WP-0.1 (`legacy-baseline.md`) and again for
every gate until cutover (`legacy-baseline-<gate>.md`). The AI never opens the live legacy app or
the app sheet itself; it only gives the clicks and records the answers.
1. He opens the legacy app on his phone as he normally does and answers: does it work? Yes or no.
2. On the PC that runs the legacy office job, he opens Task Scheduler, selects that job (its name
   is in `legacy-locations.md`) and tells the AI its "Last Run Time" and "Last Run Result".
3. He opens the version history of the legacy app sheet and tells the AI only the date and time
   of the last change.

## WP-0.2 Instruction cleanup
- **Goal:** Every old instruction is found, decided (keep, rewrite, retire) with a reason, and
  presented at G0; after approval it is applied and verified.
- **Depends on:** WP-0.1.
- **Read first:** [method/09](../method/09-instruction-cleanup.md) (the whole procedure);
  [M-PREC](../AGENTS.md#m-prec-precedence).
- **Deliverables:** before G0, method/09 steps 1-4: `instructions-inventory.md`, `conflict-log.md`,
  `cleanup-report.md`. After G0 approval, steps 5-7: the apply job and the Auditor's verify report.
- **Acceptance:** M-CLEAN: every row `IN-nn` has a decision, a reason and the replacing rule ID; no
  cleanup file holds a secret value; the verify search finds nothing new.
- **Evidence:** `docs/evidence/WP-0.2/`: the search commands per source group with counts
  (PROVEN-LIVE); after the apply, the verify report.
- **Owner:** answer the habits question (method/09 group f); approve the cleanup at G0; approve
  separately any file he wants deleted.
- **Stop if:** a running program reads a file the cleanup would edit (retire in place only); a step
  would edit the public repository or legacy code.

## WP-0.3 Legacy inventory and capture (read-only)
- **Goal:** Record every legacy screen, state, server function, office job and data structure, so
  later WPs compare against recorded facts, not memory.
- **Depends on:** WP-0.1.
- **Read first:** [spec/01](../spec/01-product-scope.md) section 3;
  [method/06](../method/06-ui-verification.md) M-UI (legacy capture);
  [method/05](../method/05-testing.md) M-DATA; [spec/22](../spec/22-test-catalogue.md) section 6.
- **Deliverables:** `legacy-inventory.md`: each row of spec/01 section 3 marked confirmed, changed
  or new, with its legacy source file name (a new row is a spec change); captures of every legacy
  screen and state reachable from a local copy of the legacy page in its own demo mode, at
  390x844 and 1440x900, made by a browser-automation tool chosen by decision record (M-DEP) that
  aborts every request not addressed to the local copy, kept in `.local-evidence/WP-0.3/`, indexed
  by SCR ID in `legacy-screens.md` ("old: not reachable" where none) with the count of aborted
  requests as proof that nothing left the machine; the golden items that
  [spec/22](../spec/22-test-catalogue.md) section 6 marks "made in WP-0.3", copied read-only into
  `fixtures-private/` with a date and a SHA-256 manifest, plus the latest legacy daily outputs
  (reports, open-work workbook); `legacy-sizes.md`: counts of structure only (register rows,
  villas, IR types, activities, drawings, accounts, requests per month), for SP-2 and NFR-07;
  `ir-form-tree.md`: which template and attachment tree the live generator really reads (its own
  program folder or the network IR form folder), by role, for `paths.ir_form_folder`
  ([spec/16](../spec/16-pc-agent.md)).
- **Acceptance:** every spec/01 row marked; every SCR ID of [spec/18](../spec/18-screens-field.md)
  and [spec/19](../spec/19-screens-insight.md) has a capture or a reason; every manifest verifies.
  The legacy app sheet is NOT exported whole: its snapshot comes later from the AG-61 allow-list.
- **Evidence:** `docs/evidence/WP-0.3/`: the indexes and counts (PROVEN-LIVE). Captures stay local.
- **Owner:** download one copy of the Daily Report, and copy the network-drive items if the AI's
  computer cannot reach the drive (guided); confirm `ir-form-tree.md` before WP-3.2. He MAY send
  phone screenshots of states the local copy cannot reach, taken in normal use without pressing any
  send button: they stay in `.local-evidence/WP-0.3/owner/` and are described in words only.
- **Stop if:** a capture would need the AI to sign in to the live legacy or send it anything; any
  request leaves the machine (delete that run's captures, report it); the legacy has no demo mode
  (capture what loads empty, then ask); a committed file would show real data.

## WP-0.4 Owner decisions, round one
- **Goal:** The Owner answers the decisions that block phases 0-2.
- **Depends on:** WP-0.3 (research before questions: the inventory supplies the examples).
- **Read first:** [spec/25](../spec/25-owner-decisions.md);
  [M-ASK](../method/03-owner-decisions-and-gates.md#m-ask-asking), M-DECLOG.
- **Deliverables:** round 1 (OD-02, OD-01, OD-03, OD-04), round 2 (OD-09, OD-10, OD-11, OD-12),
  round 3 (OD-70 and any OD-20..64 whose "Blocks" names phase 0, 1 or 2), at most 4 questions per
  round; one decision record per answer; for each, the spec changes it causes, held for WP-1.2;
  for OD-02, the request message the Owner sends to his line manager, drafted by the AI.
- **Acceptance:** every OD blocking phases 0-2 answered, or the Owner chose the recommended
  default for now (recorded `recommended`).
- **Evidence:** the questions as sent, in his language, in `docs/work/WP-0.4/questions-<n>.md`.
- **Owner:** answer each round (about 10 minutes each); send the OD-02 request and tell the AI
  only the date and the approver's role.
- **Stop if:** an answer contradicts an AD (one question: the AD's reason against his choice);
  OD-02 is "not yet" (record it: phase 3 runs on synthetic data and G3 waits for it).

## WP-0.5 Business-rule confirmation pack
- **Goal:** Every CONFIRM business rule is restated in plain words with an example the Owner can
  check, answered and recorded before anything is built on it.
- **Depends on:** WP-0.4 (answers to OD-09, OD-11 and OD-12 change some examples).
- **Read first:** [spec/00](../spec/00-index.md) section 3 (rule format); BR-ACC-08, BR-REQ-03,
  BR-MAKE-04, BR-MAKE-05, BR-CC-04, BR-OW-06, BR-OW-10, BR-EV-04, BR-EV-11, BR-PRG-03, BR-PRG-04,
  and any other rule found by searching the spec for `CONFIRM`.
- **Deliverables:** `confirmation-pack.md`, per rule: one plain sentence; one worked example with
  invented data (villa 101, IR base 00001); "what changes if you say no"; options "A. Confirm
  (Recommended)" and "B. Change: tell me in one line". Sent in rounds of at most 4. Each answer a
  decision record; a changed rule gets its new Statement and Examples (one positive, one negative)
  in the record's Consequences, applied in WP-1.2 (status CONFIRM becomes FIXED).
- **Acceptance:** every CONFIRM rule has a decision record; every changed rule is testable.
- **Evidence:** the pack, the rounds as sent, the list of decision records.
- **Owner:** check each example and confirm or correct it. About 30 minutes over three rounds.
- **Stop if:** an answer contradicts another confirmed rule or an AD; he answers "I don't know"
  twice for one rule (record the recommended option as `recommended`, mark it for review at G5).
