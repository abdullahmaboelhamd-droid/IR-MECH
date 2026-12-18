# 22 Acceptance-test catalogue, parity run, golden data, Owner acceptance

How tests are named, mapped to requirements and reported; what the parity run compares; which
private data exists for testing; how the Owner's acceptance script is written; which test
evidence each gate needs. Test design, levels and bug reports: [method/05](../method/05-testing.md).
One test case: [TEST-CASE](../templates/TEST-CASE.md). Gates: [work/00](../work/00-index.md).

Why: the legacy had no tests, so nobody could say which rule still held. Here every requirement
points to the tests that prove it, every test points back, and a gap is visible before a gate.

## 1. Rules

1. **Two-way map.** Every BR, AC, SEC, AG and NFR, and every other requirement ID a spec file
   defines (such as DS-nn in [21](21-design-system.md)), has at least one test, and every test
   names at least one of them. A requirement without a passing test is NOT PROVEN
   ([M-EVID](../method/04-evidence.md#m-evid-evidence-labels)). A requirement that only points to
   others (for example NFR-14) is covered when they are. SC-nn are not tested directly: each is
   reported at G6 from the tests of the requirements it rests on.
2. **Test IDs** are `T-<AREA>-nnn`, numbered in order per area, never reused or renumbered; a
   dropped test keeps its ID, marked WITHDRAWN with a reason.
3. **Where a test is declared.** Automated: the test's name starts with its ID and ends with the
   IDs it proves in square brackets, for example
   `T-REQ-004 same villa, IR type and floor is stored as duplicate [BR-REQ-05]`.
   Manual: one file per case from [TEST-CASE](../templates/TEST-CASE.md) in
   `docs/work/<WP>/tests/T-<AREA>-nnn.md`, with "Automated in: manual: <reason>".
4. **Coverage check** (CI, every pull request; its script sits with the CI workflow files): it
   collects every requirement ID defined in `docs/spec/`, skipping WITHDRAWN, and every test ID
   with the IDs it proves. Defined means the ID opens a heading or a bold entry, stands in
   parentheses in a heading (`## 6. Failures (AG-48)`), or is the first cell of a table row in
   spec/18-20 (`| AC-home-01 |`). CI fails on a duplicate test ID or a test naming an ID that does
   not exist. It writes the report of section 2 as a CI artifact; at each WP gate a copy is saved
   in `docs/evidence/<WP>/coverage-<n>/`.
5. **Uncovered is visible, not hidden.** CI does not fail on an uncovered requirement; a gate
   does, when the requirement is in the scope of that gate (the Acceptance of its phase's WPs).
6. **An open Owner decision** is named in the title of every test that depends on its default
   (for example `... [BR-CC-03] (OD-11)`), so an answer finds them by search.

| AREA | Tests of | AREA | Tests of |
|---|---|---|---|
| REG, MAP, REQ, MAKE, CC, NOT, OW, EV, PRG, DRW, ACC | the BR area of the same name | AG | PC agent requirements AG-nn |
| SEC | security requirements SEC-nn | UI | screen criteria AC-<screen>-nn; design DS-nn |
| NFR | non-functional requirements | PAR | parity comparisons (section 5) |
| MIG | migration and cutover steps | UAT | the Owner's acceptance scripts (section 7) |

## 2. The coverage report

The full report outgrows one Markdown file (M-200), so it is two CSV files plus a summary:
`requirements.csv` (columns below), `tests.csv` (the reverse list: Test, Proves, Level, Technique,
Automated in, Environment) and `summary.md` of at most 100 lines: per AREA the counts covered,
uncovered and failing, then the uncovered or failing IDs in the current gate's scope (rule 5); past
100 lines it gives their count and points to the CSV. Levels and techniques are those of
[M-LEVELS](../method/05-testing.md#m-levels-test-levels) and
[M-TECH](../method/05-testing.md#m-tech-test-design-techniques). Example rows use invented data.

| Requirement | Defined in | Tests | Latest result | Label |
|---|---|---|---|---|
| BR-REQ-05 | spec/10 | T-REQ-004, T-REQ-005, T-UI-031 | pass, commit `abc1234` | PROVEN-BY-TEST |
| SEC-22 | spec/07 | none | - | NOT PROVEN |

## 3. What is automated

| Requirement kind | Automated at | Manual only for |
|---|---|---|
| BR | domain unit, always; integration when a server operation applies the rule | never |
| SEC | the SEC-28 suite; CI scans (SEC-14, SEC-24); lint (SEC-16) | SEC-29 items 4 and 7 (real phone, header dump) and 11 (restore drill) |
| AC | component (every state); end-to-end on demo data; end-to-end on staging for writes | install, push and offline on real phones |
| AG | PC agent tests (fake backend, temporary folders); characterization | doctor and heartbeat on the office PC; cutover steps |
| NFR | NFR-02 budgets and NFR-06 checks in CI; NFR-07 load script on staging; NFR-03, NFR-04, NFR-05 end-to-end | NFR-01 real devices; NFR-08 usage reading; NFR-09 restore drill |

Manual cases are allowed only in the "Manual only for" column. Automated tests never touch
production (AD-13).

## 4. Synthetic fixtures (committed)

| Folder | Holds | Used by |
|---|---|---|
| `fixtures/domain/<area>/` | test vectors from every BR Examples table, plus M-TECH cases | domain unit tests |
| `fixtures/demo/` | the demo data set covering every M-UI state | screens, sweeps, demo mode |
| `fixtures/agent/` | generated register, synthetic IR template, tiny valid PDFs, reply samples | PC agent and characterization tests |
| `fixtures/generators/` | the WP-1.6 generator of synthetic data at 3x today's counts, with its tests | SP-2 (WP-1.6), WP-2.4 |

All invented (villa 101, IR base 00001); never real rows edited by hand
([M-DATA](../method/05-testing.md#m-data-test-data-and-environments)).

## 5. The parity run

A parity run compares the new system's outputs with outputs the legacy already produced, on the
same frozen inputs. It never runs a legacy program.

The frozen input set (contents, timing, folder, manifest) and the outputs compared with their keys
are fixed by AG-65 in [23](23-migration-cutover.md); the difference log by AG-67. Procedure:
1. Verify the manifest; refuse a set whose files changed.
2. Load the set into staging (allowed once OD-02 is yes) through the normal paths only: the
   register import operation, the Daily Report parser, the AG-60 imports. A side door would test
   something users never run.
3. Compute with `packages/domain` from those inputs, with the set's moment as "now": the domain
   takes time as an input and never reads a clock, so month and age rules match that moment. How
   the moment is passed (a staging-only option or a local runner) is a decision record.
4. `agent/compare`, run on the Owner's PC, normalises both sides the same way (villa numbers by
   BR-MAP-02, codes by BR-REG-07) and compares each AG-65 output per its key. Values stay private.
5. Every difference is appended to the log as `unexplained`; a Scout traces each to a rule or a bug.
6. `new bug`: bug report, regression test, fix (M-REGRESS), then re-run the whole set.
7. Pass: no `unexplained` row, no open `new bug`, every `intended change` signed off by the Owner.

Known legacy behaviours that are expected to cause explained differences. Each difference is still
traced on its own; this list only says where to look first.

| Observed (legacy) | Rule that changes it |
|---|---|
| "latest revision" and "latest IR" decided several different ways | BR-REG-06, BR-REG-08 |
| a code C on one IR type hidden behind another type's B in one combined line | BR-CC-06, BR-OW-11 |
| an IR covering a twin pair not counted for a single-villa request | BR-MAP-03 |
| a rejected (D) IR never requestable again | BR-REQ-05 (OD-12) |
| a code C counted as a met prerequisite | BR-OW-06 as confirmed |
| mixed "all of" and "any of" links in one activity treated as "all of" | BR-EV-02 |
| one work counted twice in the ranking when requested for a villa and for its pair | BR-PRG-03 |
| intermediate values rounded | BR-EV-10 |

## 6. Golden data (private, by role)

Real data in `fixtures-private/` on the Owner's PC only: git-ignored, never committed, quoted,
shown on a screenshot or written to a log. Each folder has a dated SHA-256 manifest. A private
test skips with "private data absent" when its folder is missing; its IDs are then NOT PROVEN.
Committed evidence of a private run holds counts and keys only.

| Golden item (by role) | Folder | Proves | Made in | Used in |
|---|---|---|---|---|
| Legacy audit snapshot: normalised register export | `legacy-audit/<date>/` | BR-REG-03, 06, 07; BR-MAP-01..05 | WP-0.3 | WP-2.4 |
| Audit snapshot: per-villa status check | same | BR-REG-08, BR-MAP-03 | WP-0.3 | WP-2.4, WP-3.9 |
| Audit snapshot: conflicts list | same | BR-CC-06 | WP-0.3 | WP-2.6 |
| Audit snapshot: Code C list | same | BR-CC-01 | WP-0.3 | WP-2.6 |
| A register copy | `register/<date>/` | BR-REG-01; AG-10 parsing | WP-0.3 | WP-2.4, WP-3.3 |
| A copy of the real IR template | `template/<date>/` | AG-52 private test; AG-35 | WP-0.3 | WP-3.4, every agent release |
| Consultant replies of current Code C items | `replies/<date>/` | BR-CC-08 settings | WP-0.3 | WP-2.6, WP-3.6 |
| A Daily Report download | `daily-report/<date>/` | BR-OW-02..05 | WP-0.3 | WP-2.8, WP-3.8 |
| Legacy snapshots (AG-61) | `legacy/<date>/` | AG-63 imports | WP-3.2, WP-6.1 | same |
| Frozen sets, with the legacy earned-value grid and totals | `frozen-<date>/` | section 5; BR-EV-12 | WP-3.9, WP-6.2 | WP-3.9, WP-5.7, WP-6.2 |
| Earned-value worked examples | `ev-examples/<date>/` | BR-EV-12 (Owner's hand check) | WP-5.7 | WP-5.7 |

## 7. The Owner's acceptance script

One script is one test case `T-UAT-nnn`. The file is in English; the AI sends each step in the
Owner's language. Rules: one action per step; the words on the screen, no technical words; at
most 15 steps per script and 4 scripts per sitting; staging with named test accounts. A fail with
his one-line note becomes a bug report written by the AI (M-BUG). After a fix, the failed steps
and then the whole script are run again.

Header line: `T-UAT-nnn <title> - role <role> - account <test user name> - device <phone or PC> -
environment staging`. Then:

| # | Do this | You should see | Pass / Fail | Note | Proves (for the AI) |
|---|---|---|---|---|---|
| 1 | Sign in as `eng.demo1` | The Home page | | | AC of SCR-sign-in |
| 2 | Open New IR; choose villa 101, Drainage riser, Ground floor | The request lists villa 101, Drainage riser, Ground floor | | | BR-REQ-01 |
| 3 | Turn on airplane mode, then send | "Waiting to send", 1 item | | | NFR-03 |

## 8. Test evidence each gate requires

| Gate | Required test evidence, in `docs/evidence/` |
|---|---|
| G0 | the public repository scan (WP-0.1); no code tests |
| G1 | green CI on the bootstrap; the planted secret and the 201-line file refused (WP-1.2); six spike results |
| G2 | coverage: every BR of spec/02 and spec/09-15 passing, except BR-ACC-08, BR-EV-12 and the import of BR-PRG-09 (phases 5-6); SEC-28 suite on staging with its count; SEC-29 for G2; private golden counts; SC-08 audit |
| G3 | PC agent tests including the AG-42 tripwire; characterization (CI and private); doctor and heartbeat (PROVEN-LIVE); parity set 1 and its log |
| G4 | coverage: every AC of spec/18-19 passing; last sweep and sheets per WP; real-data and writes proofs; NFR-01, NFR-02, NFR-06, NFR-07 reports; one exploratory session per WP; SEC-29 for G4; SC-08 audit |
| G5 | coverage: every AC of spec/20; BR-EV-12 parity with zero unexplained; worked-example check; T-UAT of SC-05; first restore drill |
| G6 | AG-68 exit rule met; T-UAT scripts of WP-6.3 passed; rollback rehearsal; production warm-up comparison and restore drill; SEC-29 for G6; full coverage with no uncovered requirement; SC-08 audit |
