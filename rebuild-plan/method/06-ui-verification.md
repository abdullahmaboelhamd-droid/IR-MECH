# 06 UI verification

Owns: M-DEMO, M-UI, M-SWEEP, M-SHEETS, M-SELFCHECK, M-AUDIT, M-FIX2, M-MAJOR.
Glitch classes and the design baseline: [07](07-ui-glitch-guards.md). Tokens: [spec/21](../spec/21-design-system.md).

Why: a screen checked by eye on one phone breaks unnoticed on long names, dark mode and empty lists.
A screen is verified only when every state was seen at every size in both themes, by someone who
did not build it.

## M-DEMO Demo mode

1. Anything that shows data is built first in demo mode, on a fixture under `fixtures/demo/`.
2. Demo mode shows a visible "Demo" tag on every screen.
3. Demo mode never touches real systems: the demo build has no backend address or key, and any
   request that leaves the local server is blocked and flagged by the sweep.
4. Every state in the plan is reachable by address with the query parameter `demo=<state>` (for
   example the History route with `?demo=many`), so a sweep reaches it without clicking.
5. Demo mode stays after real data is wired: sweeps and the Owner's try-outs keep using it.

## M-UI The verification matrix

The matrix is: every route x every state in `plan.md` x every viewport x every theme, and old
versus new where an old screen exists. Screenshots show demo data only.

| State | The demo fixture provides |
|---|---|
| empty | no records |
| one | exactly one record |
| many | 30 or more records |
| long | names of 80+ characters, including one unbroken 80-character word |
| every status | one record for each value of the status vocabulary |
| error | the server answers with an error |
| offline | no network, with outbox items waiting |
| disabled | controls disabled by role or rule |
| overlays | each menu, inline confirm and toast open (one shot each) |
| loading | a held response, so the loading state shows |
| hover, focus | on each primary control |

- Viewports: 1440x900, 1280x800, 1536x864, 390x844, 360x640. "Phone width" means the last two.
- Themes: light and dark.
- Old: the legacy screen for a screen's first build; after that, the last approved build on `main`.
- Legacy screens are captured from a local copy of the legacy page with every request leaving the
  machine blocked. That is not running a legacy program live. A legacy state that cannot be
  reached this way is marked "old: not reachable"; it is never fetched from the live system.
- Scope: the changed routes plus every route that loads a changed style sheet, shared component or
  script. When unsure, sweep every route. Why: a shared style edited for one page breaks another.

## M-SWEEP Sweep and flags

Each shot: open the route and state; wait for fonts to load; wait until every finite animation has
finished; wait a settle delay of 300 ms; measure element positions twice, 300 ms apart; take the
full-page shot.

| Flag | Raised when |
|---|---|
| `sideways-scroll` | the page is wider than the viewport |
| `off-screen` | a text or control box extends past the left or right edge |
| `clipped-text` | text overflows its box and the box shows no ellipsis |
| `overlap` | the boxes of two interactive elements intersect |
| `tiny-control` | a control is under 24x24 px at phone width |
| `target-size` | a touch target is under 44x44 px at phone width, or a control under 40 px elsewhere |
| `contrast` | computed colours: text under 4.5:1; large text, control borders, icons under 3:1 |
| `broken-media` | an image or icon failed to load or has zero size |
| `console` | a console error, page error, failed request, or HTTP status 400 or above |
| `not-settled` | an endless animation runs, or an element moved between the two measurements |
| `css-loss` | a style sheet has at least 10% fewer rules than the same sheet in the last approved build |
| `unreachable` | a state from the plan could not be reached |
| `outside-request` | demo mode sent a request outside the local server |

- A flag that points at something nobody can see (a hidden element, a skip link off-screen by
  design) is not "fixed": write why it is invisible and leave it.
- Results go to `docs/evidence/<WP>/sweep-<n>.md`: counts per flag, then each flagged shot with
  route, state, viewport, theme and flag.

## M-SHEETS Contact sheets

- One contact sheet per page (a route in one state). Rows: the five viewports. Columns: light old,
  light new, dark old, dark new. Flagged shots are outlined in red with the flag name.
- The last sweep's sheets are committed in `docs/evidence/<WP>/sheets/`; older ones stay local.
- Open every sheet: counts are not enough. This binds the Builder, the Auditor and the Orchestrator.

## M-SELFCHECK Builder self-check

At most 2 passes. One pass is:
1. Run the sweep over the matrix.
2. Open every contact sheet.
3. Fix only majors and unintended changes (anything differing from the DECIDED block or from old
   that the plan did not ask for).
4. Re-sweep.

Every other flag is listed in `self-check.md` as minor with a one-line reason. After the passes,
the work goes to the audit, with any remaining major listed as open. For a WP without screens, a
pass is: run every test and check, re-read each acceptance requirement against the result, fix majors.

## M-AUDIT Fresh audit

1. A NEW agent: never the Builder, never an Auditor of an earlier round. Read-only. It starts its own
   server instance on its own free port from the branch at a named commit.
2. Its brief holds: the DECIDED block, the plan's state list, the Builder's minors and open items,
   the sweep results. Not the Builder's account of what works.
3. It opens every contact sheet, then runs this checklist on each changed route at 1440x900 and
   390x844, in both themes:
   - every control and every form, including invalid input;
   - errors say in plain words what happened and what to do now;
   - a reload keeps the user's place and entered data;
   - two tabs on one item: nothing is overwritten without a message;
   - keyboard only: every action reachable, logical focus order, visible focus, Escape closes
     overlays and returns focus;
   - the console is clean;
   - nothing secret or path-like on the page (keys, tokens, internal ids, file paths).
4. It checks each acceptance ID against the spec text, not against any summary, and counts the
   lines of each Markdown file the WP created or changed ([M-200](08-code-and-repo-rules.md)).
5. For a WP without screens it skips item 3, and instead runs the tests
   itself, reads the change against each acceptance ID, and tries the negative, permission and
   abuse cases of [M-TECH](05-testing.md#m-tech-test-design-techniques).
6. It writes `docs/work/<WP>/audit-<n>.md`: findings, re-checks, and a verdict: `pass` (no open
   major) or `fail`.

Finding ID: `<WP>-A<audit number>-<nn>`. Cost: `cheap` (under 30 minutes), `medium` (under half a
day), `large`. Format (invented example):

```
### WP-4.2-A1-03 - major - noticeable: yes - cost: cheap - recommend: fix
Where: SCR-history, state long, 390x844, dark. Screenshot: docs/evidence/WP-4.2/audit-1/03.png
What: a long villa name pushes the status pill off-screen.
Reproduce: 1. open the History route with ?demo=long  2. set width 390  3. look at row 1.
Fix hint: min-width: 0 on the row's grid child (M-GLITCH item 8).
```

Re-checks list every earlier finding as `fixed`, `not fixed` or `partly`, each with a screenshot
(or, without screens, the test output). Each finding also states `noticeable: yes/no` (would a
normal user notice it in normal use) and `recommend: fix/leave`.

## M-FIX2 Fix rounds

At most 2 builder passes (above) and at most 2 fix rounds.
1. The Orchestrator opens each finding's screenshot first and drops refuted findings, with the
   reason, in the fix brief `brief-fix-<n>.md`.
2. One round: a Fixer fixes the majors named in its brief; a full re-sweep follows (shared styles
   can break other pages); a fresh Auditor re-checks every earlier finding and adds only new majors.
3. After round 2, stop. Show what remains with screenshots, cost and a worth-fixing recommendation
   ([M-PRESENT](03-owner-decisions-and-gates.md#m-present-presenting)). Fix only what the Owner
   picks, then one re-sweep and one re-check.

## M-MAJOR Major and minor

**Major**: a normal user notices it in normal use, or it blocks a task. Always major: a DECIDED item
not met, wrong data, a lost user action, a broken access rule, anything secret shown.
**Minor**: everything else. Minors are listed with a reason, not chased.
