# Phase 3: PC agent in shadow mode, imports, parity

Gate G3 ([00-index](00-index.md)). The agent runs on the PC named by OD-01, against staging, in
`shadow` mode only (AG-30); live mode starts only at cutover (WP-6.6). These are office-PC WPs
([00-index](00-index.md) section 3). Real company data reaches staging only after OD-02 is
answered yes; until then each WP runs on generated synthetic sources and its real-data step 11
is `paused: OD-02`. A WP paused only that way counts as done for the "Depends on" of the next WP's
steps 1-10; the paused steps 11 run in phase order once OD-02 is yes. WP-3.9 needs real inputs
throughout, so it waits for OD-02.

Until `SCR-admin-data-health` exists (WP-5.3), heartbeats and job outcomes are read with a
read-only query of `agent_runs` on staging, and a held import on staging is decided by the staging
test `super_admin` account after the Owner's decision record.

Why shadow first: the agent writes where DC acts. Every behaviour is proven where a mistake lands
in a local folder, not in DC's.

## WP-3.1 Agent skeleton, settings, doctor and install
- **Goal:** An installed, tagged agent release runs every 15 minutes in shadow mode against
  staging, with its lock, logs, credential, file guard, health job and doctor.
- **Depends on:** G2; the SP-5 result; OD-01.
- **Read first:** [spec/16](../spec/16-pc-agent.md) sections 1, 2, 5-7; [spec/17](../spec/17-pc-agent-safety.md)
  sections 1, 4, 5, 8; AD-07.
- **Deliverables:** `agent/` as AG-03; settings loader; `set-credential` with the first-sign-in
  change ([spec/04](../spec/04-environments-accounts.md) section 4); lock; atomic state; redacted
  logs; `fsguard`; command line and exit codes; the health job with API-agent-config and
  API-agent-heartbeat; doctor; task template; install and update scripts, including
  `create_agent_account` (AG-27 step 3).
- **Acceptance:** AG-01..08, AG-14, AG-20..27, AG-30, AG-31 (server side), AG-40..42 (tripwire),
  AG-44, AG-45, AG-55; BR-ACC-07.
- **Evidence:** agent test report (PROVEN-BY-TEST); on the office PC, doctor all PASS and a
  heartbeat row on staging within two minutes of the task's first run (PROVEN-LIVE).
- **Owner:** approve installer prompts; create the staging `agent` account by running
  `create_agent_account` in his own terminal and typing his staging `super_admin` sign-in at its
  hidden prompts (AG-27 step 3); import the task and type his Windows password. About 45 minutes.
- **Stop if:** policy forbids a task that runs while he is signed out (AG-23); antivirus blocks the
  agent; a doctor FAIL cannot be fixed by settings.

## WP-3.2 Reference data on staging
- **Goal:** Staging holds the real reference data the agent and the rules need (villas, villa
  types, IR types and attachment steps, floors, request stages, contractors, mapping keywords,
  civil items, open-work rules, earned-value setup, site map and type photos), imported by the
  migration scripts.
- **Depends on:** WP-3.1; the SP-4 result; the IR form tree confirmed (WP-0.3). Before OD-02 is
  yes, the scripts are built and tested on a synthetic snapshot; the real import is step 11.
- **Read first:** [spec/23](../spec/23-migration-cutover.md) AG-60, AG-61, AG-63 (reference rows
  only); AD-09; BR-MAP-02.
- **Deliverables:** the reader script in `google/`, rebuilt from the SP-4 spike, with its second
  action (AG-61); `agent/migrate/` scripts for the reference rows; API-admin-import-legacy; plain
  mapping tables for unmapped values.
- **Acceptance:** AG-60, AG-61 (allow-list only, Auditor-reviewed), AG-63 for the reference
  rows; a second `--apply` changes nothing (idempotent on each row's key).
- **Evidence:** dry-run and apply reports, counts and unmapped keys only (PROVEN-LIVE on staging).
- **Owner:** paste the reader script and redeploy it (guided); settle unmapped values in the
  mapping tables (spellings, IR types). About 1 hour.
- **Stop if:** consent asks for more than read access; a count differs from the legacy without a
  listed reason; a value could only be guessed.

## WP-3.3 register-sync in shadow
- **Goal:** The register reaches staging every cycle as normalised rows through the import
  contract; unchanged files are skipped and the import guard is respected.
- **Depends on:** WP-3.2; WP-2.4.
- **Read first:** AG-10 in [spec/16](../spec/16-pc-agent.md); [spec/09](../spec/09-rules-register.md);
  AG-40, AG-47, AG-48 in [spec/17](../spec/17-pc-agent-safety.md).
- **Deliverables:** the `register_sync` job; a synthetic register generator for tests (invented
  rows, the real header shape); the parser using the configured header aliases.
- **Acceptance:** AG-10, AG-40, AG-47, AG-48 (register rows); BR-REG-01, BR-REG-02, BR-REG-09 (a
  held import is never re-sent); AD-16.
- **Evidence:** agent tests (PROVEN-BY-TEST); on the office PC, one applied import whose row count
  equals the copy's, then `unchanged` on the next cycle (PROVEN-LIVE, counts only).
- **Owner:** keep the PC on; decide a held import if one occurs.
- **Stop if:** a header is missing (show him header names, never rows).

## WP-3.4 Generator characterization and adapter
- **Goal:** The legacy IR generator runs unchanged inside the private repository behind one
  adapter, pinned by golden outputs (AD-08).
- **Depends on:** WP-3.1.
- **Read first:** AD-08; [spec/17](../spec/17-pc-agent-safety.md) section 7; BR-MAKE-01..08 in
  [spec/10](../spec/10-rules-ir-requests.md); the characterization level in [method/05](../method/05-testing.md).
- **Deliverables:** a secrets scan of the generator files where they are (read-only), then the copy
  with its recorded SHA-256; the adapter (headless import, injectable clock); the synthetic
  template and drawings tree in `fixtures/`; the AG-51 samples; goldens recorded once; the private
  real-template test.
- **Acceptance:** AG-50..53; AG-35 and BR-MAKE-07 on the private test.
- **Evidence:** characterization report in CI (PROVEN-BY-TEST); private run, counts (PROVEN-BY-TEST).
- **Owner:** nothing, unless a stop below needs his choice.
- **Stop if:** the scan finds a secret in a file the generator needs; the adapter cannot isolate the
  GUI import or the clock without editing the generator's logic (AG-53).

## WP-3.5 make-irs in shadow
- **Goal:** Queued requests on staging become verified IR packages in the local shadow folder,
  never in DC's folder.
- **Depends on:** WP-3.4; WP-2.5.
- **Read first:** AG-11 in [spec/16](../spec/16-pc-agent.md); AG-30..38, AG-46 in
  [spec/17](../spec/17-pc-agent-safety.md); [spec/10](../spec/10-rules-ir-requests.md).
- **Deliverables:** the `make_irs` job; the verifier (AG-35); the publisher (AG-36) used with the
  shadow destination; the already-present handling (AG-38).
- **Acceptance:** AG-11; AG-30; AG-32 (no publish without all three keys); AG-33 (the guard fails
  closed); AG-35..38; AG-42 including the delivery folder; AG-46; BR-MAKE-07, BR-MAKE-08.
- **Evidence:** agent tests (PROVEN-BY-TEST); on the office PC, 5 requests by the staging test
  engineer became verified packages in the shadow folder, and the delivery folder's listing is the
  same before and after (PROVEN-LIVE).
- **Owner:** nothing.
- **Stop if:** any write reaches a path outside the write roots (AG-41); a package passes the
  verifier but differs from its order.

## WP-3.6 reply-comments
- **Goal:** Comments of current Code C replies are read best-effort and reported, with no OCR.
- **Depends on:** WP-3.3; WP-2.6.
- **Read first:** AG-12 in [spec/16](../spec/16-pc-agent.md); BR-CC-08..10 in [spec/11](../spec/11-rules-code-c.md).
- **Deliverables:** the `reply_comments` job; page-one upload only when OD-02 covers it and
  `code_c.upload_reply_pages` is on.
- **Acceptance:** AG-12; AG-40; AG-47 (reply key); BR-CC-08, BR-CC-10.
- **Evidence:** on staging, counts of `read`, `no_text` and `not_found` for current items
  (PROVEN-LIVE); never comment texts.
- **Owner:** nothing.
- **Stop if:** OD-02 excludes reply pages but the setting is on.

## WP-3.7 drawings-sync
- **Goal:** The drawing tree is uploaded once by hash and published as one catalogue.
- **Depends on:** WP-3.1.
- **Read first:** AG-13 in [spec/16](../spec/16-pc-agent.md); AD-12; SEC-12, SEC-18; NFR-08.
- **Deliverables:** the `drawings_sync` job; API-agent-drawings-status and
  API-agent-publish-catalogue.
- **Acceptance:** AG-13; AD-12; SEC-12 (insert only, hash names); storage used within its NFR-08
  budget.
- **Evidence:** catalogue count equals file count, then `unchanged` next cycle (PROVEN-LIVE).
- **Owner:** nothing.
- **Stop if:** the total size would pass the NFR-08 budget (bring options); OD-02 excludes drawings.

## WP-3.8 Daily Report reader and sync
- **Goal:** The scheduled `sync-daily-report` keeps `civil_status` on staging current from the
  real Daily Report, through the reader script of WP-3.2.
- **Depends on:** WP-3.2; WP-2.8.
- **Read first:** AD-09; BR-OW-02..05 in [spec/13](../spec/13-rules-open-work.md); SEC-21;
  API-job-sync-daily-report in [spec/08](../spec/08-server-api.md).
- **Deliverables:** the schedule and the reader's address and token as staging secrets.
- **Acceptance:** AD-09; BR-OW-02..05; SEC-21; a large drop is held.
- **Evidence:** 3 scheduled syncs with counts and their "Daily Report as of" times; a wrong-token
  call refused (PROVEN-LIVE).
- **Owner:** nothing.
- **Stop if:** the layout breaks BR-OW-02 (show him the headings only, never cells).

## WP-3.9 Parity on frozen inputs
- **Goal:** On one frozen input set, the new outputs equal the legacy's, with every difference
  classified and none unexplained.
- **Depends on:** WP-3.2..3.8, each with its step 11 done; OD-02 answered yes.
- **Read first:** [spec/22](../spec/22-test-catalogue.md) section 5; AG-65, AG-67 in
  [spec/23](../spec/23-migration-cutover.md); BR-REG-08; BR-EV-12.
- **Deliverables:** `agent/southmech_agent/compare/`; frozen set 1 in `fixtures-private/` with its
  manifest; the difference log.
- **Acceptance:** SC-02 for G3: zero `unexplained` and no open `new bug` for current revisions,
  villa states, the Code C list, open work and IR packages; earned-value and ranking differences
  logged for G5; BR-REG-08 against the audit snapshot's per-villa check.
- **Evidence:** the parity report (counts per output and class, keys only) and the log (PROVEN-LIVE).
- **Owner:** sign off each `intended change` in plain words; the AI explains each with its rule and
  an invented example. About 30 minutes.
- **Stop if:** a difference stays untraced after one Scout round (it blocks G3: bring options); the
  set was taken after an office run that ended with errors (take a new set).
