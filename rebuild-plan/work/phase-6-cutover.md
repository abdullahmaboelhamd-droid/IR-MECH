# Phase 6: parallel run, cutover, retirement

Gate G6 ([00-index](00-index.md)) is the go/no-go held before the switch; WP-6.6 to WP-6.8 close
with their own WP gates. The procedure is [spec/23](../spec/23-migration-cutover.md): this file
only sequences it. Nothing is deployed to production, and the agent is never switched to live,
without the gate that allows it (M-GATE).

Why: the switch is the one step users feel. Every part of it is rehearsed on staging first, and
the way back is proven before the way forward is taken.

## WP-6.1 Migration rehearsal on staging
- **Goal:** Every item of AG-63 is imported into staging from a fresh snapshot, dry run first,
  and a repeat run changes nothing.
- **Depends on:** G5.
- **Read first:** [spec/23](../spec/23-migration-cutover.md) sections 1-2; BR-ACC-08;
  BR-PRG-09 in [spec/15](../spec/15-rules-progress.md).
- **Deliverables:** the remaining `agent/migrate/` scripts (accounts list, request history, Code C
  answers, news); the accounts table for BR-ACC-08; mapping tables for unmapped values.
- **Acceptance:** AG-60..64; BR-ACC-08; BR-PRG-09; each row of the AG-63 table verified as it says.
- **Evidence:** dry-run and apply reports: counts, unmapped keys, orphan list (PROVEN-LIVE on staging).
- **Owner:** confirm each person's new role; settle unmapped values and the orphan list. About 1 hour.
- **Stop if:** a snapshot would include anything outside the AG-61 allow-list; counts differ
  without a listed reason.

## WP-6.2 Parallel run
- **Goal:** Old and new run side by side on staging until the exit rule of AG-68 holds.
- **Depends on:** WP-6.1; OD-14.
- **Read first:** [spec/23](../spec/23-migration-cutover.md) section 3;
  [spec/22](../spec/22-test-catalogue.md) section 5.
- **Deliverables:** frozen set 2 (AG-65); the staging agent instance in shadow; the daily
  comparison task (AG-66); the difference log kept daily; a one-line progress note to the Owner
  every working day ("day 6 of 14, no open differences"). A day with no session is noted in the
  log; the task runs unattended, so the count continues when that day's result file exists.
- **Acceptance:** AG-65..68; SC-02; at least 5 live packages compared equal.
- **Evidence:** `docs/evidence/parallel-run/`: daily results and the difference log (PROVEN-LIVE).
- **Owner:** keep the office PC on; open a session each working day and paste the first message
  (about 5 minutes); sign off each `intended change` (about 10 minutes each).
- **Stop if:** an `unexplained` difference appears (fix it; the count restarts, AG-68); a day's
  comparison did not run; the legacy office job fails on several days (no baseline to compare).

## WP-6.3 The Owner's acceptance test
- **Goal:** The Owner, from a plain script, does the daily jobs of every role on staging, and every
  step passes.
- **Depends on:** WP-6.1. Runs while WP-6.2 counts its days.
- **Read first:** [spec/22](../spec/22-test-catalogue.md) section 7; SC-01; [spec/18](../spec/18-screens-field.md),
  [spec/19](../spec/19-screens-insight.md).
- **Deliverables:** `uat-script.md`: scripts per role (engineer, manager, viewer) covering
  requests, history, outbox, Code C, open work, villa, map, drawings offline, notifications,
  earned value; one test account per role; a bug report per failed step (M-BUG).
- **Acceptance:** SC-01: every capability marked V1 or Replaced in spec/01 section 3 appears in a
  passing step; fails fixed and re-run, or accepted by him in writing.
- **Evidence:** the filled scripts with his pass or fail per step (PROVEN-LIVE on staging).
- **Owner:** run the scripts on his phone and PC (about 2 hours); he MAY invite one site engineer
  to run the engineer script.
- **Stop if:** a step fails as major (M-MAJOR): bug report, fix, re-run that script.

## WP-6.4 Production warm-up
- **Goal:** Production is deployed with its reference data and accounts, and a production agent
  instance runs in shadow for 3 days with data health green.
- **Depends on:** WP-6.1; G5. Steps 5-10 prepare and rehearse every production command on
  staging. The deploy is step 11 and starts only after the **deploy gate** at the end of step 10:
  a gate report from [GATE-REPORT](../templates/GATE-REPORT.md) and his approval as a decision
  record (M-GATE). The WP gate (step 12) then approves the merge with the warm-up evidence.
- **Read first:** [spec/23](../spec/23-migration-cutover.md) section 4 steps 2-3;
  [spec/04](../spec/04-environments-accounts.md) section 4; NFR-09; OD-71 in [spec/25](../spec/25-owner-decisions.md).
- **Deliverables:** migrations, functions, schedules and secrets on production; the web app on
  hosting production; the first `super_admin`; AG-63 reference rows; accounts with temporary
  passwords kept for hand-over; the production agent instance (own root, settings, credential,
  task) in shadow; the nightly export of production; the method chosen in OD-71, prepared and
  tested on a local copy of the legacy.
- **Acceptance:** spec/23 section 4 steps 2-3; NFR-09 (restore drill from the production export
  into staging); SEC-26; SEC-29 for G6 (the access suite runs on staging, never on production).
- **Evidence:** deploy log; production-versus-staging comparison; drill record (PROVEN-LIVE).
- **Owner:** approve the deploy at the deploy gate; add his production user; create the
  production agent account and run `set-credential`; answer OD-71. About 1 hour.
- **Stop if:** any test would need to run on production (AD-13); the comparison shows a difference.

## WP-6.5 Rollback rehearsal
- **Goal:** The rollback of AG-71 is rehearsed once on staging, timed, every step checked.
- **Depends on:** WP-6.4.
- **Read first:** AG-34, AG-71 in [spec/17](../spec/17-pc-agent-safety.md) and
  [spec/23](../spec/23-migration-cutover.md).
- **Deliverables:** the rehearsal on the staging instance, with `paths.ir_delivery_folder` set to a
  local test folder and `live.legacy_task_name` to a disabled dummy task; the record with timings;
  corrections to the checklist by spec change.
- **Acceptance:** AG-34 switch order, both directions; AG-71 steps 1-4; AG-33 fails closed when the
  dummy task is enabled.
- **Evidence:** the rehearsal record (PROVEN-LIVE on staging, test folders only).
- **Owner:** read the one-page summary.
- **Stop if:** any step would touch the real legacy job or DC's folder.

## WP-6.6 Cutover
- **Goal:** Switch as spec/23 section 4 steps 5-12 say, in that order: no gap in deliveries, never
  two writers.
- **Depends on:** G6 approved with the date; message 1 sent at least 3 days before.
- **Read first:** [spec/23](../spec/23-migration-cutover.md) sections 4 and 6; AG-32..34; AG-55.
- **Deliverables:** `cutover-log.md`: each step with its time and the check that proved it.
- **Acceptance:** spec/23 section 4 steps 5-12; AG-33; AG-34; doctor's live checks PASS; SC-03
  with the first real request delivered to DC.
- **Evidence:** the log (PROVEN-LIVE in production); data health checked daily for 3 working days.
- **Owner:** send messages 2 and 3; disable the legacy job and close legacy intake (guided); hand
  over the temporary passwords in person. About half a day.
- **Stop if:** a step fails its check (do not go to the next step); any AG-71 trigger (decide
  rollback with him at once).

## WP-6.7 Retirement
- **Goal:** After 30 days of stable live use and one month-end earned-value figure accepted, the
  legacy pieces are retired as AG-72 lists.
- **Depends on:** WP-6.6 plus 30 days; OD-40.
- **Read first:** [spec/23](../spec/23-migration-cutover.md) section 5;
  [method/09](../method/09-instruction-cleanup.md) step 7.
- **Deliverables:** each AG-72 step done and recorded; every legacy key replaced by a random value
  nobody keeps; the SUPERSEDED headers.
- **Acceptance:** AG-72 items 1-8; M-SECRET item 5 for every legacy key.
- **Evidence:** the retirement record (PROVEN-LIVE).
- **Owner:** approve each step that disables, deletes or archives a legacy piece (M-NEVER item 10);
  answer OD-40; send message 5.
- **Stop if:** someone still depends on a legacy piece (for example a PDF reader under OD-03).

## WP-6.8 Post-cutover review
- **Goal:** The living plan matches what was really built and learnt, so the next work (V2) starts
  from the truth.
- **Depends on:** WP-6.7.
- **Read first:** [spec/01](../spec/01-product-scope.md) section 4; [spec/24](../spec/24-v2-off-the-network-drive.md);
  `STATUS.md` estimates.
- **Deliverables:** `review.md`: estimates against real times per phase; defects found after
  cutover, each with the test that would have caught it, added (M-REGRESS); every SC-01..08 with
  its label; open NOT PROVEN claims; the status of each item in spec/24 section 2; spec changes
  through the spec change procedure.
- **Acceptance:** SC-06 (first full month on free plans); SC-08 audit; a Scout table in
  `review.md` lists every AD, every `app_settings` key and every agent setting key with its
  deployed value and "match" or "mismatch", and every mismatch is closed by a spec change.
- **Evidence:** `review.md` and its audit (step 8).
- **Owner:** read the one-page summary; choose: start V2 preparation, or pause.
- **Stop if:** a success criterion is not met (bring options before closing the phase).
