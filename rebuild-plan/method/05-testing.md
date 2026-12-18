# 05 Testing

Owns: M-TEST, M-TECH, M-LEVELS, M-DATA, M-FLAKY, M-REGRESS, M-EXPLORE, M-BUG.
Catalogue format and test IDs `T-<AREA>-nnn`: [spec/22](../spec/22-test-catalogue.md).

Why: the legacy had no tests, so every change could silently break an older rule, and the same
rule was coded in several programs that disagree. Tests written from the requirements are the only
way to know the rebuild does what the Owner confirmed.

## M-TEST Tests come from requirements

1. Tests are designed from BR, AC, SEC and AG requirements, never from the code under test.
2. Every BR, AC and SEC has at least one test, and the catalogue maps both ways: requirement to
   tests, test to requirements. A requirement without a test is NOT PROVEN.
3. Each test case names the requirement it proves and the technique that produced it
   ([TEST-CASE](../templates/TEST-CASE.md)).
4. Automated tests MUST NOT touch production (AD-13). They run on `local` or `staging`.
5. No legacy program is ever run live. The only legacy code that runs is the wrapped IR generator
   copy in the private repository, inside tests, with temporary folders and no network (AD-08).

## M-TECH Test design techniques

Use every technique that fits the requirement. Examples use invented data.

| Technique | Use it for | Example |
|---|---|---|
| Equivalence classes | inputs with groups that behave alike | villa numbers `101`, `101A`, `101/A`, empty, `abc` |
| Boundary values | limits, thresholds, lengths | import guard exactly at, one below, one above its share; a name of 80 and 81 characters |
| Decision table | rules that combine conditions | open work: prerequisites met yes/no x IR exists yes/no x rule active yes/no |
| State-transition table | lifecycles | request `queued -> claimed -> delivered`: every allowed move and every forbidden one |
| Permission matrix | access rules | every role x every operation in [spec/02](../spec/02-roles-permissions.md), allowed and denied |
| Negative and abuse | bad or hostile input | text starting with `=`, a script tag, 10,000 characters, missing fields, wrong types |
| Idempotency and retry | every server operation | the same client UUID sent twice gives one row and the same answer |
| Offline and reconnect | the outbox | three actions offline, reconnect, the second is rejected: the third still goes through |
| Concurrency | shared items | two users, or two tabs, answer one Code C item: one wins, the other sees why |

A denied case is tested as carefully as an allowed one: most access defects are a "no" that
quietly became "yes".

## M-LEVELS Test levels

| Level | What it proves | Where | Data |
|---|---|---|---|
| Domain unit | every business rule in `packages/domain` | `packages/domain`, local and CI | JSON fixtures in `fixtures/` |
| Component | one UI component in all its states | `apps/web`, local and CI | demo fixture |
| Integration | tables, access rules (RLS), operations, functions | `supabase/tests`, against staging | synthetic seed |
| End-to-end | user journeys in a real browser | `apps/web`, local (demo) and staging | demo or synthetic |
| PC agent | each agent job and its safety rules | `agent/tests`, temporary folders, a fake register | generated synthetic register |
| Characterization | the wrapped legacy generator still gives its golden outputs | `agent/tests`, local and CI | synthetic sample requests |
| Parity | new results equal legacy results on the same frozen input | local only, private | frozen snapshot in `fixtures-private/` |

Parity runs compare against outputs the legacy already produced; they never run a legacy program.
A parity difference is either a bug or an intended fix named by a FIXED business rule.

## M-DATA Test data and environments

1. Two kinds only: **synthetic** (invented, committed in `fixtures/`) and **real** (private, in
   `fixtures-private/`, git-ignored, never committed, never on a screenshot, never in a log).
2. Synthetic data is invented from the shape of the real data. It is never real rows "anonymised"
   by hand: hand-anonymising leaks.
3. Environments are `local` (demo data, no network), `staging` and `production`
   ([spec/04](../spec/04-environments-accounts.md)). Each test run records its environment.

## M-FLAKY No hidden flakiness

1. No blind retries. A test that fails and then passes with no code change is flaky.
2. A flaky test is a bug: file a report ([M-BUG](#m-bug-bug-reports)) with both runs attached.
3. It is fixed, or skipped with its bug ID in the skip reason; the requirements it covered are
   listed as NOT PROVEN in `STATUS.md` until it is fixed.

## M-REGRESS Every fixed bug gets a test first

1. Write a test that reproduces the bug and fails. Name it in the bug report.
2. Fix the code. The fix is accepted only when that test passes and the rest stay green.

## M-EXPLORE Exploratory session before each gate

Scope: before the WP gate of every WP that adds or changes screens, server operations or PC agent
jobs ([spec/22](../spec/22-test-catalogue.md) asks one per WP for G4). Not for document WPs or spikes.

1. A Tester job (never the Builder) runs one time-boxed session of at most 45 minutes.
2. Written charter first: "Explore <target> with <data, roles, devices> to discover <risk>".
3. Output `docs/evidence/<WP>/explore-<n>.md`: charter, time used, what was covered, findings as
   bug IDs, questions for the Owner.

## M-BUG Bug reports

Every defect found after a build is a report from [BUG-REPORT](../templates/BUG-REPORT.md), saved
as `docs/evidence/bugs/BUG-nnn-<slug>.md`. Required fields:

1. **Title** with an area tag: `[App]`, `[Admin]`, `[Server]`, `[Agent]`, `[Domain]` or `[Data]`.
2. **Steps**: numbered, from a named starting state, reproducible by a stranger.
3. **Actual Result**: what happens, in plain words.
4. **Expected Result**: what the requirement says should happen.
5. **Evidence**: screenshot (demo data only), log excerpt, or test output path.
6. **Severity**: `major` or `minor` ([M-MAJOR](06-ui-verification.md#m-major-major-and-minor)).
7. **Violates**: the requirement ID (BR, AC, SEC, AG, NFR or M- rule).

A report without a violated requirement ID is either a missing requirement (raise it with the
Owner as a decision) or not a bug.
