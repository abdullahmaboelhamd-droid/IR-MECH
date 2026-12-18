# Phase 5: admin console and earned-value rework

Gate G5 ([00-index](00-index.md)). Pages: [spec/20](../spec/20-admin-console.md), all
`super_admin` only. Screen WPs follow the screen-group pattern of [phase-4](phase-4-app.md),
evidence included; "every AC of a page" also includes AC-console-01..11 of spec/20 as they apply
to it (AC-console-05, undo from the audit page, is proven for every page in WP-5.8). Every change
the Owner makes goes through an audited, validated, reversible operation (AD-15): he never edits a
database, a sheet or a file.

Why: today the setup lives in sheets, formulas and code that only a programmer can change safely.
After this phase the Owner maintains everything himself and the earned value is a figure he has
checked by hand.

## WP-5.1 Accounts page
- **Goal:** The Owner creates, changes, resets, disables and enables accounts himself.
- **Depends on:** G4; WP-2.2.
- **Read first:** SCR-admin-accounts in [spec/20](../spec/20-admin-console.md);
  [spec/02](../spec/02-roles-permissions.md) section 3; SEC-03, SEC-07.
- **Deliverables:** SCR-admin-accounts on the `admin-accounts` operations of WP-2.2.
- **Acceptance:** every AC of SCR-admin-accounts; BR-ACC-02..07; the temporary password shown once.
- **Evidence:** as the pattern.
- **Owner:** create and disable one staging test account himself. About 10 minutes.
- **Stop if:** a temporary password could be shown twice, logged or stored readable.

## WP-5.2 Lists, news and the configuration operations
- **Goal:** Every list and the news are maintained in the console through one validated, audited
  and reversible change operation.
- **Depends on:** WP-5.1.
- **Read first:** SCR-admin-lists, SCR-admin-news in spec/20; API-admin-config-change and
  API-admin-config-revert in [spec/08](../spec/08-server-api.md); M-CONFIG.
- **Deliverables:** both operations; SCR-admin-lists; SCR-admin-news.
- **Acceptance:** every AC of the two pages; AD-15; SEC-16, SEC-20; BR-PRG-06; news notifies per
  [spec/12](../spec/12-rules-notifications.md); a stale save gets STALE_VERSION.
- **Evidence:** as the pattern.
- **Owner:** add a contractor and publish a test news item on staging.
- **Stop if:** any list is still read from a constant in code (M-CONFIG).

## WP-5.3 Data health
- **Goal:** Without a developer, the Owner sees what is late, failed or held, with a plain cause
  and next step, and decides held imports.
- **Depends on:** WP-5.2; WP-3.1.
- **Read first:** SCR-admin-data-health in spec/20; NFR-04, NFR-05, NFR-08, NFR-10 in
  [spec/01](../spec/01-product-scope.md); AG-31, AG-48 in [spec/17](../spec/17-pc-agent-safety.md).
- **Deliverables:** SCR-admin-data-health, including held-import decisions
  (API-admin-confirm-import), failed-request requeue (API-admin-requeue-request), unmapped
  subjects and current-revision disagreements, and the monthly usage reading.
- **Acceptance:** every AC of the page; NFR-04, NFR-10; AG-31 (silence alarm); every row of the
  AG-48 table shown; BR-REG-09 and BR-OW-05 decisions.
- **Evidence:** as the pattern; the live agent's heartbeat on the page (PROVEN-LIVE).
- **Owner:** read the page with the AI once and say what is unclear.
- **Stop if:** a problem shows without a plain next step.

## WP-5.4 Mapping rules
- **Goal:** The one ordered keyword table that maps IR subjects is edited and tested in the console.
- **Depends on:** WP-5.2.
- **Read first:** SCR-admin-mapping in spec/20; BR-MAP-04, BR-MAP-06 in [spec/09](../spec/09-rules-register.md).
- **Deliverables:** SCR-admin-mapping with a test box (which rule matched a subject) and the list
  of unmapped subjects; a save requests a recompute.
- **Acceptance:** every AC of the page; BR-MAP-04, BR-MAP-06.
- **Evidence:** as the pattern.
- **Owner:** map one unmapped subject. About 10 minutes.
- **Stop if:** a mapping change could affect results without the preview showing it.

## WP-5.5 Open-work rules
- **Goal:** Open-work prerequisites and rules are edited in the console with their impact shown
  before saving.
- **Depends on:** WP-5.2.
- **Read first:** SCR-admin-open-work-rules in spec/20; BR-OW-01, BR-OW-07, BR-OW-12 in
  [spec/13](../spec/13-rules-open-work.md).
- **Deliverables:** SCR-admin-open-work-rules with the impact preview.
- **Acceptance:** every AC of the page; BR-OW-01, BR-OW-07, BR-OW-12.
- **Evidence:** as the pattern.
- **Owner:** change one demo rule and read its impact.
- **Stop if:** the preview and the next recompute disagree on staging.

## WP-5.6 Earned-value decisions and setup pages
- **Goal:** The Owner answers the earned-value questions and maintains the setup and the status
  quantities in the console.
- **Depends on:** WP-5.2; WP-2.9.
- **Read first:** OD-06, OD-07, OD-08 in [spec/25](../spec/25-owner-decisions.md);
  [spec/14](../spec/14-rules-earned-value.md); SCR-admin-ev-setup, SCR-admin-ev-status in spec/20.
- **Deliverables:** round-5 questions with worked examples (invented data); the answers applied by
  the spec change procedure ([00-index](00-index.md) section 4); the two pages.
- **Acceptance:** every AC of the two pages; BR-EV-01, BR-EV-04, BR-EV-07..09, BR-EV-11
  (re-closing a month is audited).
- **Evidence:** as the pattern; the decision records.
- **Owner:** answer OD-06, OD-07, OD-08 (about 20 minutes); enter one status period on staging.
- **Stop if:** an answer needs a model change outside spec/14 (spec change first).

## WP-5.7 Earned-value proof
- **Goal:** The new earned value equals the legacy's on frozen inputs except for named, accepted
  changes, and the Owner has checked worked examples by hand.
- **Depends on:** WP-5.6; WP-3.9.
- **Read first:** BR-EV-12; [spec/22](../spec/22-test-catalogue.md) section 5; AG-67.
- **Deliverables:** the parity run for earned value and ranking on frozen set 1 (or a newer set);
  three worked examples computed from real data and shown to him privately (one villa x activity,
  one supply-only line, one month total), kept in `fixtures-private/`.
- **Acceptance:** BR-EV-12; BR-EV-02..06, BR-EV-10; BR-PRG-03, BR-PRG-04; SC-02 for earned value
  and ranking: zero `unexplained`, every `intended change` signed off.
- **Evidence:** parity counts and the difference log (PROVEN-LIVE); "example n: matches yes/no"
  with no amounts.
- **Owner:** check the three examples with a calculator and sign off intended changes. About 1 hour.
- **Stop if:** an example does not match and the AI cannot name the rule that explains it.

## WP-5.8 Audit log
- **Goal:** Every account, configuration, Code C and import decision can be seen and, for
  configuration, reverted.
- **Depends on:** WP-5.2.
- **Read first:** SCR-admin-audit in spec/20; SEC-20; API-admin-config-revert.
- **Deliverables:** SCR-admin-audit with filters and revert.
- **Acceptance:** every AC of the page; AC-console-05 for every console page; SEC-20 (no role can
  change or delete a row); AD-15; a revert of a row changed since gets STALE_VERSION.
- **Evidence:** as the pattern.
- **Owner:** revert one of his own test changes.
- **Stop if:** any path changes or deletes an audit row.

## WP-5.9 Backup export and restore drill
- **Goal:** A nightly encrypted export runs, and restoring it is proven before cutover.
- **Depends on:** WP-1.2.
- **Read first:** NFR-09 in [spec/01](../spec/01-product-scope.md); SEC-25; API-job-nightly-export
  in [spec/08](../spec/08-server-api.md); [spec/04](../spec/04-environments-accounts.md) section 5.
- **Deliverables:** the CI export job; a restore procedure. Production holds no data yet, so this
  drill exports staging and restores into the local database stack; WP-6.4 repeats it from
  production into staging.
- **Acceptance:** NFR-09 (row counts and 20 sampled records equal); SEC-25 (encrypted before it
  leaves the runner); a failed run is reported.
- **Evidence:** the drill record (PROVEN-LIVE).
- **Owner:** store the backup passphrase in his password manager (guided).
- **Stop if:** artifact retention on the free plan is under 30 days (bring options, M-DOC).

## WP-5.10 The Owner's maintenance session (SC-05)
- **Goal:** The Owner does every AD-15 maintenance task himself in the console, from a plain
  script, with no database, sheet or file edit.
- **Depends on:** WP-5.1..5.9.
- **Read first:** SC-05; the acceptance-script format in [spec/22](../spec/22-test-catalogue.md)
  section 7; AD-15.
- **Deliverables:** `uat-admin.md`: one script step per AD-15 task (accounts, IR types, mapping
  keywords, open-work rules, earned-value setup and status, contractors, news, data health).
- **Acceptance:** SC-05: every step passes, or he accepts a listed fail in writing.
- **Evidence:** the filled script with his pass or fail per step (PROVEN-LIVE on staging).
- **Owner:** run the script on staging. About 1 hour.
- **Stop if:** a task can only be done outside the console (that is a missing feature: spec change).
