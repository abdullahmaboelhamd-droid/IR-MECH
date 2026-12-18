# Phase 2: schema, sign-in, access rules, domain rules

Gate G2 ([00-index](00-index.md)). Everything runs on `local` and `staging` with synthetic data;
no real company data before OD-02 (NFR-12). An open Owner decision is built at its recommended
option ([spec/25](../spec/25-owner-decisions.md)), and its OD ID is in the title of every test
that depends on it, so an answer finds its tests by search.

Why this order: access rules before data, rules before screens. A screen built on an unproven
rule hides the defect behind a page that looks right.

## Rule-area pattern (WP-2.4 to WP-2.10)

1. Tests first: a Tester turns every row of each rule's Examples table into a test vector in
   `fixtures/domain/<area>/` (JSON, invented data: villa 101, IR base 00001), adds the
   [M-TECH](../method/05-testing.md#m-tech-test-design-techniques) cases, and shows each fails.
2. Domain: pure functions in `packages/domain` (no I/O, AD-03); input schemas exported for the
   server ([spec/08](../spec/08-server-api.md) section 1 rule 2).
3. Server: the area's operations as Edge Functions that decide with the domain and write through
   one `private.*` SQL function (spec/08 section 1 rule 3); integration tests on the local stack
   in CI, then on staging.
4. Private golden tests where [spec/22](../spec/22-test-catalogue.md) section 6 lists them: skipped
   in CI, run on the Owner's PC before the WP gate, reported as counts.
5. Self-check and audit as for a WP without screens
   ([M-SELFCHECK](../method/06-ui-verification.md#m-selfcheck-builder-self-check), M-AUDIT item 5).
6. Evidence ("as the pattern"): `docs/evidence/<WP>/` with the domain and integration reports
   (PROVEN-BY-TEST, integration run on staging) and the golden counts.

## WP-2.1 Schema and migrations
- **Goal:** Every table, enum, constraint, index, trigger and bucket of spec/05 and spec/06 exists
  through numbered migrations, RLS on everywhere.
- **Depends on:** G1.
- **Read first:** [spec/05](../spec/05-data-model-core.md), [spec/06](../spec/06-data-model-config.md)
  (migration rules); SEC-09; M-MIGR; the SP-6 result.
- **Deliverables:** `supabase/migrations/`, one topic each; every table deny-all (RLS on, no
  policy, nothing granted to `anon`), which meets spec/06 migration rule 2 until WP-2.3 adds read
  policies; generated database types (M-TYPES); a synthetic seed for `local` and `staging` only;
  private buckets; the CI check that staging's schema equals the migrations.
- **Acceptance:** SEC-09 catalogue test; SEC-18 (buckets private); M-NUM (a catalogue test finds no
  float column); every table and column name equals spec/05-06 (a test compares both lists).
- **Evidence:** migration log on staging (PROVEN-LIVE); catalogue tests (PROVEN-BY-TEST).
- **Owner:** nothing.
- **Stop if:** a table cannot be built as written, or 05/06 contradict 07/08 (spec change); a
  needed database extension is not on the free plan.

## WP-2.2 Sign-in and roles
- **Goal:** People sign in with user name and password as SP-1 proved; the role comes only from
  `profiles`; accounts change only through the admin operations.
- **Depends on:** WP-2.1; the SP-1 result.
- **Read first:** AD-05; [spec/02](../spec/02-roles-permissions.md); [spec/07](../spec/07-security.md)
  sections 1-2; [spec/08](../spec/08-server-api.md) API-change-password and section 4 accounts;
  [spec/04](../spec/04-environments-accounts.md) section 4.
- **Deliverables:** `private.my_role()`, `private.has_role()`; Edge Functions `change-password`
  and `admin-accounts`; the temporary-password generator; the Owner's first `super_admin` on
  staging; one test account per role on staging (invented names; passwords per spec/04 section 5).
- **Acceptance:** BR-ACC-01..07; SEC-01, SEC-03..08, SEC-10, SEC-11, SEC-27.
- **Evidence:** integration report on staging (PROVEN-BY-TEST); his first sign-in (PROVEN-LIVE).
- **Owner:** add his own staging user in the backend dashboard with the SP-1 address format and a
  password only he knows (guided), then sign in once. About 15 minutes.
- **Stop if:** the free plan cannot end other sessions or meet SEC-05 (bring options); the role
  could only come from token metadata.

## WP-2.3 Access rules and the access-rule test suite
- **Goal:** Every cell of the matrices in spec/02 section 2 and spec/07 section 4 is enforced by
  RLS or an operation and proven by the SEC-28 suite.
- **Depends on:** WP-2.2.
- **Read first:** [spec/07](../spec/07-security.md) sections 4-5; [spec/02](../spec/02-roles-permissions.md)
  section 2; AD-06; the permission-matrix technique (M-TECH).
- **Deliverables:** read and storage policies (new migrations); `private.profile_names()`; the
  SEC-28 suite in `supabase/tests/`, generated from one machine-readable copy of the matrix, so a
  changed cell regenerates its tests; CI runs it on the local stack for every pull request.
- **Acceptance:** SEC-09, SEC-10, SEC-12, SEC-13, SEC-18, SEC-28; BR-ACC-01; the cells that depend
  on OD-09, OD-10 and OD-11 carry their OD in the test title.
- **Evidence:** the suite report on staging, with test count = 2 x matrix cells + table tests
  (PROVEN-BY-TEST); the Auditor's own negative and abuse trials.
- **Owner:** nothing.
- **Stop if:** a cell can be enforced only in the UI; spec/02 and spec/07 disagree (spec/02 wins,
  per spec/07's header; fix both in one change).

## WP-2.4 Register and mapping (also creates the domain package)
- **Goal:** One implementation of register import, IR identity, current revision, reply code,
  villa state and subject mapping, with the server import operations.
- **Depends on:** WP-2.3.
- **Read first:** [spec/09](../spec/09-rules-register.md); AD-03, AD-16; API-agent-register-import
  and API-admin-confirm-import in [spec/08](../spec/08-server-api.md).
- **Deliverables:** the `packages/domain` skeleton and the fixture format, reused by every area;
  register and mapping functions; both operations; a fake agent client for tests; a synthetic
  register at 3x today's size (the SP-2 generator).
- **Acceptance:** BR-REG-01..09, BR-MAP-01..06; AG-47 (import keys); AD-16 (no field shaped by the
  Excel layout); the private golden tests of spec/09.
- **Evidence:** as the pattern (item 6).
- **Owner:** nothing (CONFIRM rules were settled in WP-0.5).
- **Stop if:** golden data disagrees with a FIXED rule in a way the rule's stated legacy fix does
  not explain (a misread rule: spec change).

## WP-2.5 Requests and package orders
- **Goal:** Requests are validated, checked for duplicates per villa, queued, claimed and reported
  as spec/10 says, and the domain computes each package order.
- **Depends on:** WP-2.4.
- **Read first:** [spec/10](../spec/10-rules-ir-requests.md); in [spec/08](../spec/08-server-api.md):
  API-submit-ir-requests, API-cancel-ir-request, API-agent-claim-request, API-agent-report-request,
  API-admin-requeue-request; AD-11.
- **Deliverables:** domain request and package-order functions; the five operations; request events.
- **Acceptance:** BR-REQ-01..07; BR-MAKE-01..09 for the order (rendering is WP-3.5); AG-37, AG-46,
  AG-47; M-IDEMP (one client UUID sent twice gives one row); every allowed and forbidden move of
  the BR-REQ-06 table.
- **Evidence:** as the pattern (item 6).
- **Owner:** nothing.
- **Stop if:** the OD-12 answer conflicts with BR-REQ-05 as written; a claim cannot be made atomic.

## WP-2.6 Code C
- **Goal:** Code C items are created, assigned, answered, commented and closed as spec/11 says.
- **Depends on:** WP-2.5.
- **Read first:** [spec/11](../spec/11-rules-code-c.md); in spec/08: API-answer-code-c,
  API-type-code-c-comment, API-assign-code-c, API-agent-reply-targets, API-agent-report-reply.
- **Deliverables:** domain Code C functions, including the configured comment filter; the five
  operations.
- **Acceptance:** BR-CC-01..11; SEC-20 (every answer audited); two users answering one item: one
  wins, the other gets STALE_VERSION or INVALID_STATE (concurrency, M-TECH).
- **Evidence:** as the pattern (item 6).
- **Owner:** nothing.
- **Stop if:** the settings of BR-CC-08 cannot express what the private reply samples need.

## WP-2.7 Notifications
- **Goal:** Every event reaches exactly its audience as an in-app row, and push is queued, sent,
  retried and expired as spec/12 says.
- **Depends on:** WP-2.6; the SP-3 result.
- **Read first:** [spec/12](../spec/12-rules-notifications.md); AD-10; in spec/08:
  API-mark-notifications-read, API-push-subscribe, API-push-unsubscribe, API-job-push-send.
- **Deliverables:** event-to-notification functions; the push outbox; `push-send` with its secrets.
- **Acceptance:** BR-NOT-01..10; SEC-22; retention at the OD-15 default.
- **Evidence:** as the pattern (item 6).
- **Owner:** nothing. Real phones come in WP-4.8.
- **Stop if:** SP-3 found a platform limit that changes BR-NOT-05 or BR-NOT-07.

## WP-2.8 Open work and Daily Report parsing
- **Goal:** Open work is evaluated once, on the server, from civil status, IR states and the
  configured rules.
- **Depends on:** WP-2.4.
- **Read first:** [spec/13](../spec/13-rules-open-work.md); API-job-sync-daily-report in spec/08.
- **Deliverables:** domain open-work and Daily Report parsing functions; `sync-daily-report`
  against a fake reader returning synthetic tabs (the real reader is WP-3.8).
- **Acceptance:** BR-OW-01..12, with BR-OW-06 and BR-OW-10 as answered in WP-0.5; a held sync on a
  large drop (BR-OW-05); a decision-table test over prerequisites met x IR exists x rule active.
- **Evidence:** as the pattern (item 6).
- **Owner:** nothing.
- **Stop if:** the WP-0.5 answers leave a combination of the decision table undefined.

## WP-2.9 Earned value
- **Goal:** The configured earned-value model of spec/14 is calculated exactly, in decimals.
- **Depends on:** WP-2.4.
- **Read first:** [spec/14](../spec/14-rules-earned-value.md); OD-06, OD-07, OD-08 in spec/25.
- **Deliverables:** domain earned-value functions; the spec/14 examples as fixtures.
- **Acceptance:** BR-EV-01..11 (BR-EV-12 parity is WP-5.7); OD-06 and OD-07 defaults as settings;
  M-NUM (no float anywhere: a lint rule and a test).
- **Evidence:** as the pattern (item 6).
- **Owner:** nothing. His earned-value questions come in WP-5.6.
- **Stop if:** an example cannot be computed without floating point.

## WP-2.10 Progress and ranking
- **Goal:** Progress figures and the contractor ranking each come from one source, as spec/15 says.
- **Depends on:** WP-2.5.
- **Read first:** [spec/15](../spec/15-rules-progress.md); OD-10.
- **Deliverables:** domain progress and ranking functions; read access per OD-10's default.
- **Acceptance:** BR-PRG-01..08; BR-PRG-09's mapping logic (the import itself is WP-6.1).
- **Evidence:** as the pattern (item 6).
- **Owner:** nothing.
- **Stop if:** BR-PRG-04 as confirmed in WP-0.5 needs data the register import does not carry.

## WP-2.11 Recompute
- **Goal:** One function `recompute` runs every rule area and writes all snapshots in one
  transaction, one run at a time, within the platform limits.
- **Depends on:** WP-2.5..2.10; the SP-2 result.
- **Read first:** [spec/08](../spec/08-server-api.md) sections 6-7; snapshot tables and
  `derived_runs` in [spec/06](../spec/06-data-model-config.md); AD-03, AD-14.
- **Deliverables:** `recompute`, `private.recompute_apply`; API-job-recompute,
  API-admin-request-recompute, API-job-watch, API-job-cleanup; schedules on staging; SP-2
  re-measured with the real code at 3x synthetic data.
- **Acceptance:** AD-03; AD-14; NFR-07 (recompute part); SC-08; two concurrent callers give one
  run and one `skipped`; a run whose lease expired writes nothing.
- **Evidence:** timings next to the limits (PROVEN-LIVE on staging); single-flight tests
  (PROVEN-BY-TEST).
- **Owner:** nothing; told in one line if the AD-14 fallback is chosen.
- **Stop if:** the worst run exceeds half of a limit and the AD-14 fallback also exceeds the
  NFR-08 CI budget.
