# Phase 1: accounts, private repository, environments, CI, spikes

Gate G1 ([00-index](00-index.md)). Accounts follow [spec/04](../spec/04-environments-accounts.md):
the Owner clicks, the AI guides one step per message and never sees a secret. From WP-1.2 on,
`docs/` is the private repository's, and its copy of this plan is the living one (AD-01).

Why: every later proof needs real accounts, a private home for code and data, and the six risky
assumptions tested before anything is built on them.

## Spike rules (WP-1.4 to WP-1.9)

1. A spike answers one question with a throwaway proof against the real service. Read the
   vendor's current documentation first; name the pages and the date in the result (M-DOC).
2. Spike code lives only on branch `spike/sp-<n>` and is never merged; only the result file
   merges, on the WP branch (one exception: the WP-1.6 data generator). Why: a proof written in a
   hurry must not become product code.
3. Result file `docs/work/<WP>/sp-<n>-result.md`: question, pass criterion (the Acceptance below),
   steps run, measured values, verdict `pass` or `fail`, and on `fail` the fallback with its
   decision record.
4. A fallback inside the AD it serves is decided by the AI (`derived`) and shown to the Owner; any
   other fallback, or a fail with none, stops for the Owner.
5. A verdict is PROVEN-LIVE only when the spike ran against the real service.
6. Spikes keep no company data: at most counts and header names, until OD-02 is answered yes.

## WP-1.1 Accounts
- **Goal:** Accounts A1 (private repository), A2 (backend organisation with `southmech-staging`
  and `southmech-production`) and A3 (hosting) exist with two-step sign-in, per spec/04 section 3.
- **Depends on:** G0; WP-0.2 applied (method/09 steps 5-7).
- **Read first:** [spec/04](../spec/04-environments-accounts.md) sections 2, 3 and 5; AD-01, AD-02.
- **Deliverables:** the three accounts; the code-hosting and backend command-line tools signed in
  by the Owner in his own terminal; `accounts.md` listing every "What you should see" check with
  its result (no secret, no email address). A4 comes with SP-4 (WP-1.8).
- **Acceptance:** every "What you should see" item of A1-A3; two-step sign-in on everywhere; a
  password manager and an authenticator app confirmed before the first account (spec/04 section 2).
- **Evidence:** `docs/evidence/WP-1.1/`: the checks, screenshots showing no secret (PROVEN-LIVE).
- **Owner:** create the accounts click by click; type every secret only into the vendor page or
  his password manager. About 2 hours, in one or two sittings.
- **Stop if:** a screen differs from the documentation (re-read it, correct the step, never guess);
  a secret appears in the chat or a screenshot (rotate it now, record without the value); a free
  plan asks for payment or lacks a feature the spec needs (bring options).

## WP-1.2 Private repository bootstrap
- **Goal:** The private repository holds the living plan, the AD-04 layout, the ignore list and
  secrets scanning, and CI runs lint, type-check, tests and build on every push.
- **Depends on:** WP-1.1.
- **Read first:** AD-01, AD-04 ([spec/03](../spec/03-architecture.md));
  [method/08](../method/08-code-and-repo-rules.md); [where things live](../AGENTS.md#where-things-live).
- **Deliverables:** a clone beside the public clone (derived path); first commit: `rebuild-plan/`
  copied unchanged to `docs/`; workspace files moved after a secrets scan as
  [where things live](../AGENTS.md#where-things-live) says (`status/` and `decisions/` to the
  `ledger` branch and its folder; the workspace `STATUS.md` left as a pointer); the workspace's `fixtures-private/` and
  `.local-evidence/` moved into the git-ignored folders of the same names, never into `docs/`;
  phase-0 decision records applied to `docs/` (status CONFIRM becomes FIXED where confirmed),
  one commit each; `.gitignore` with at least the M-SECRET item 7 list; `.env.example` and
  `agent/settings.example.toml`; the AD-04 folders; toolchains pinned exactly, each with a decision
  record (M-DEP); a pre-commit hook (format, lint, secrets scan, 200-line Markdown check); CI on
  every push and pull request: lint, type-check, unit tests, build, secrets scan, Markdown check,
  dependency audit, and a check that no file matching the ignore list is tracked.
- **Acceptance:** SEC-24; M-200; M-LINT; SC-07; on a throwaway branch, a planted fake secret and a
  201-line Markdown file are each refused by the hook and fail CI.
- **Evidence:** CI run ids: green on the WP branch, red on the planted branch (PROVEN-LIVE).
- **Owner:** approve the first merge to `main` at the WP gate.
- **Stop if:** the secrets scan finds anything in the workspace content; the planned CI use exceeds
  the NFR-08 budget; `main` cannot be protected (record it as spec/04 A1 says, then continue).

## WP-1.3 Environments
- **Goal:** `local`, `staging` and `production` exist as spec/04 section 1 says; production stays
  empty until phase 6.
- **Depends on:** WP-1.2.
- **Read first:** [spec/04](../spec/04-environments-accounts.md) sections 1, 3 (A2, A3) and 5;
  AD-13; SEC-02, SEC-13, SEC-26 in [spec/07](../spec/07-security.md).
- **Deliverables:** the local dev server on 127.0.0.1 (M-SERVERS) and the backend's local stack in
  CI; both projects set as A2 requires (sign-up off, emails off, only allowed schemas exposed);
  hosting with production branch `main`, automatic production deploys off (spec/04 A3), previews
  pointing at staging; `environments.md`: every setting name and value per environment, no secrets.
- **Acceptance:** SEC-02 (a sign-up call with the public key fails on staging; production's setting
  is shown off in its dashboard, because no test touches production, AD-13); SEC-13, SEC-26 (the
  CI secret names hold no production credential; the only one ever allowed, the read-only backup
  credential of NFR-09, is added in WP-6.4); a preview build serves a placeholder page.
- **Evidence:** `environments.md`, the refusal output, the preview check (PROVEN-LIVE).
- **Owner:** dashboard settings, guided, about 30 minutes; a screenshot of production's setting.
- **Stop if:** a required setting is missing on the free plan (bring options); a step would put a
  production credential in CI (the NFR-09 backup credential waits for WP-6.4).

## WP-1.4 SP-6 Deploying from the Owner's Windows PC without Docker
- **Goal:** Prove the AI can apply migrations, deploy functions and set function secrets on
  staging from the Owner's PC without Docker.
- **Depends on:** WP-1.3.
- **Read first:** [spec/03](../spec/03-architecture.md) section 1 (backend deploys); M-MIGR; the
  migration rules in [spec/06](../spec/06-data-model-config.md).
- **Deliverables:** `sp-6-result.md` holding the exact commands that worked, reused by every later
  WP; on fail, a Docker-free path the vendor documents, decided `derived`.
- **Acceptance:** from that PC, Docker absent: one forward migration applied to staging; one
  function deployed and answering; one secret set with its value in no terminal history or log;
  the schema-equals-migrations check runs.
- **Evidence:** the result file and command outputs without values (PROVEN-LIVE).
- **Owner:** sign in the backend command-line tool again if its session expired.
- **Stop if:** no documented Docker-free path exists: bring options (for example a CI workflow that
  deploys to staging only), because spec/03 section 1 keeps deploys on the Owner's PC.

## WP-1.5 SP-1 Sign-in with a user name
- **Goal:** Prove AD-05's synthetic, never-emailed sign-in address on staging.
- **Depends on:** WP-1.4.
- **Read first:** AD-05; BR-ACC-02, BR-ACC-03 in [spec/02](../spec/02-roles-permissions.md);
  SEC-01..05 in [spec/07](../spec/07-security.md).
- **Deliverables:** `sp-1-result.md` fixing the address format derived from the user name (a
  domain that can never receive mail and that the auth service accepts: M-DOC).
- **Acceptance:** a server function creates a user from a user name; a test page signs in with
  user name and password; the auth logs show no email sent; a must-change flag blocks everything
  but the password change; public sign-up is refused; the address shows on no screen.
- **Evidence:** the result file (PROVEN-LIVE on staging).
- **Owner:** nothing.
- **Stop if:** fail: AD-05's fallback (real email as the identity, with a server-side user-name
  lookup) needs every user's email, against NFR-12, so he decides before it is chosen.

## WP-1.6 SP-2 Recompute within free-plan limits
- **Goal:** Prove a recompute-sized workload at three times today's data fits the function limits.
- **Depends on:** WP-1.4; the counts in WP-0.3's `legacy-sizes.md`.
- **Read first:** AD-03, AD-14; [spec/08](../spec/08-server-api.md) section 7; NFR-07, NFR-08.
- **Deliverables:** a synthetic data generator at 3x those counts: product code in
  `fixtures/generators/` with its own tests, built through loop steps 5-9 on the WP-1.6 branch and
  merged for WP-2.4; a throwaway stand-in function on the spike branch doing recompute's heavy
  parts (load register-derived rows, evaluate every villa x work and villa x activity, write every
  snapshot row in one transaction); `sp-2-result.md`; on fail, AD-14's fallback (the same package
  in a scheduled CI job) decided `derived`, with its CI minutes measured against the NFR-08 budget.
- **Acceptance:** in 5 runs on staging the worst stays under half of every current limit (CPU
  time, wall time, memory, request size; M-DOC).
- **Evidence:** timings per run next to the limits read (PROVEN-LIVE).
- **Owner:** nothing; told in one line if the fallback is chosen.
- **Stop if:** the fallback also exceeds the NFR-08 budget.

## WP-1.7 SP-3 Web push on real phones
- **Goal:** Prove Web Push reaches the installed app on a real iPhone and a real Android phone.
- **Depends on:** WP-1.4.
- **Read first:** AD-10; BR-NOT-05..09 in [spec/12](../spec/12-rules-notifications.md);
  [spec/04](../spec/04-environments-accounts.md) section 5 (the VAPID key command).
- **Deliverables:** a minimal installable page on a staging preview; VAPID keys made as spec/04
  section 5 says; a send function; `sp-3-result.md`. There is no fallback inside AD-10.
- **Acceptance:** on each phone, app installed (iPhone: Add to Home Screen) and closed, 5 of 5
  pushes arrive within 60 seconds; a tap opens the named page; a removed subscription answers
  "gone" and is deleted.
- **Evidence:** the result file with the time of each push (PROVEN-LIVE).
- **Owner:** lend one iPhone and one Android phone for about 20 minutes; install the page, allow
  notifications, report what arrives.
- **Stop if:** a phone fails after the documented setup is checked: bring options (for example the
  in-app list only, BR-NOT-04), since push is fixed by AD-10.

## WP-1.8 SP-4 Daily Report reader
- **Goal:** Prove AD-09: the Owner's read-only script returns the Daily Report tabs as JSON to a
  scheduled staging function that sends its token in the request body.
- **Depends on:** WP-1.4.
- **Read first:** AD-09; [spec/04](../spec/04-environments-accounts.md) A4 and section 5; SEC-21;
  BR-OW-02 in [spec/13](../spec/13-rules-open-work.md).
- **Deliverables:** account A4 (guided); the reader code on the spike branch; a staging function
  that keeps only counts and header names; `sp-4-result.md`; on fail, the fallback: the script
  posts to the function on a time trigger, with the token (`derived`).
- **Acceptance:** the consent screen asks read-only access only; 3 scheduled calls return the
  tabs; a call without the token or with a wrong one gets an error and no data; call time recorded.
- **Evidence:** the result file (PROVEN-LIVE).
- **Owner:** create the script project, paste the code, authorise and deploy, guided. About 30
  minutes.
- **Stop if:** consent asks for more than read access; both pull and push fail (the robot viewer
  needs the sheet owner to share the sheet: his decision).

## WP-1.9 SP-5 Office network and register file
- **Goal:** Prove the PC chosen in OD-01 reaches the backend and reads the register while nobody
  is signed in to Windows, and that publishing by rename behaves on the real share as AG-36 needs.
- **Depends on:** WP-1.4; OD-01; OD-70.
- **Read first:** AD-07; AG-06, AG-22, AG-23 in [spec/16](../spec/16-pc-agent.md); AG-36, AG-40
  in [spec/17](../spec/17-pc-agent-safety.md).
- **Deliverables:** a spike script started by a temporary scheduled task set to run whether the
  user is signed in or not; `sp-5-result.md`. Nothing is written to any company folder.
- **Acceptance:** while signed out: an HTTPS call to staging succeeds; every `paths.*` folder is
  reachable in UNC form; the register is copied to a local folder and parsed (header found, row
  count); in the OD-70 test folder, a rename onto an existing name fails and replaces nothing.
- **Evidence:** the result file, counts only (PROVEN-LIVE); the temporary task deleted afterwards.
- **Owner:** approve the temporary task and type his Windows password into it; create the OD-70
  test folder. About 20 minutes.
- **Stop if:** company policy blocks a signed-out task, or a proxy blocks the backend (bring the
  OD-01 alternatives); OD-70 is "no" (the rename item stays NOT PROVEN until the doctor's live
  check at cutover, AG-55 item 11).
