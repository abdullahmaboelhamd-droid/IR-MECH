# 08 Code and repository rules

Owns: M-PUBLIC, M-BRANCH, M-COMMIT, M-PR, M-200, M-SIZE, M-TYPES, M-LINT, M-DEP, M-DOC, M-SECRET,
M-LOG, M-ERR, M-TIME, M-NUM, M-IDEMP, M-DRYRUN, M-MIGR, M-CONFIG, M-NOCAP, M-VER, M-DOCSYNC,
M-SERVERS.

Why: the legacy is a large single-file app edited in place, with versions bumped by hand in several
places and errors swallowed. These rules keep every change small, reviewable, reversible and safe
to publish.

## Repositories and branches

- **M-PUBLIC** The public repository serves the legacy app until cutover. The AI pulls it and never
  pushes to it, except in a work package that says so, after its gate. Why: a push there changes
  the live app. All new code lives in the private repository (AD-01, AD-04 in [spec/03](../spec/03-architecture.md)).
- **M-BRANCH** One branch per work package, named `wp/<phase>.<n>-<slug>` (example: `wp/2.3-rls-villas`).
  The first job of the WP that writes creates it from the latest `main`. Nobody commits to `main`.
  The one long-lived branch is `ledger`, for `docs/status/` and `docs/decisions/` only
  ([AGENTS.md](../AGENTS.md#where-things-live)).
- **M-COMMIT** Small commits with one purpose each. First line: `WP-<phase>.<n> <what changed>`, at
  most 72 characters; body: `Why: <reason>` and the requirement IDs. Never mix a refactor with a
  change of behaviour in one commit.
- **M-PR** One pull request per work package. It merges only with: green CI, the Auditor's `pass`
  verdict (or the Owner's acceptance of the listed remainder), and the Owner's gate approval
  ([M-GATE](03-owner-decisions-and-gates.md#m-gate-gates)). Its description lists the acceptance IDs
  with their evidence labels and links.

## Size, typing, checks

- **M-200** Every Markdown file is at most 200 lines, preferably about 100. Split or cut when over.
  A CI check fails any Markdown file over 200 lines. Why: long files are skimmed and their rules missed.
  Until CI exists, and in every audit ([M-AUDIT](06-ui-verification.md#m-audit-fresh-audit)), the
  Auditor counts the lines of each Markdown file the WP created or changed: over 200 is a major;
  over 150 is a minor listed with the reason it cannot be shorter. Generated or append-only files
  (`jobs.md`, sweeps, difference lists, inventories) continue in `-2.md`, `-3.md` before 200 lines.
- **M-SIZE** A source file SHOULD stay under about 300 lines; functions are small with one purpose.
  A longer file states why in its first comment, or is split.
- **M-TYPES** Strict typing: TypeScript strict mode, no `any` except at a parsing boundary followed by
  validation; Python type hints checked in CI; database types generated from the schema.
- **M-LINT** Lint, format and type checks run after every edit (by the job), in a pre-commit hook and
  in CI. A CSS parse check runs after every CSS edit. Warnings configured as errors fail the build.

## Dependencies and tools

- **M-DEP** No new dependency without a decision record ([template](../templates/DECISION-RECORD.md)):
  the need, the alternatives (including writing it), licence, maintenance (recent releases, active
  maintainers), size. Versions are pinned exactly; lock files are committed.
- **M-DOC** Never rely on memory for a tool's behaviour (command flags, free-plan limits, API shapes).
  Read the vendor's current documentation first and name the page in the decision record or evidence.

## Secrets and private data

**M-SECRET** Secrets never enter a repository, a page, a URL, a log, a screenshot or the chat.
1. Secrets live only in the backend's and the hosting's secret settings, in CI secrets, in the
   Owner's password manager, and on the office PC in Windows Credential Manager
   ([spec/04](../spec/04-environments-accounts.md) section 5). The agent's `agent-settings.toml`
   holds no secret and still stays in the agent root, outside every repository (AG-05).
2. Each repository has example config files with every key and empty values (`.env.example`,
   `agent/settings.example.toml`).
3. Credentials travel in headers or request bodies, never in URLs or query strings.
4. A secrets scan runs before every commit (pre-commit hook) and in CI on every push; a finding
   blocks the commit. The scanner is chosen under M-DEP.
5. A secret that was ever committed, shown or pasted is leaked: rotate it first, then clean up, then
   tell the Owner. Rewriting history alone is not enough.
6. The legacy package folder is never inside a repository working tree.
7. `.gitignore` contains at least:

```
.env
.env.*
!.env.example
*.pem
*.key
*.p12
*.pfx
secrets/
fixtures-private/
.local-evidence/
agent-settings.toml
*.xls
*.xlsx
*.xlsb
*.xlsm
*.pdf
!fixtures/**/*.pdf
*.docx
!fixtures/**/*.docx
```

- **M-LOG** Logs carry no secrets and no personal data (names, phone numbers, emails); use account
  ids. Log files are size-bounded and rotated.
- **M-ERR** Errors are never swallowed. Every caught error is shown to the user in plain words,
  retried with a bound, or reported, and it is always logged. Empty catch blocks fail lint.

## Data correctness

- **M-TIME** Times are stored in UTC and shown in `project.time_zone` (NFR-13 in [spec/01](../spec/01-product-scope.md)).
- **M-NUM** Money and quantities are never floating point: `numeric` in the database, decimal strings
  in transport, a decimal type in code.
- **M-IDEMP** Every server operation is idempotent: the same call with the same client UUID or key
  gives the same result and creates no duplicate.
- **M-DRYRUN** Every command that can change something outside itself has a dry run that writes
  nothing outside its own temporary folder and makes no writing call. A test proves it. Why: the
  legacy "test mode" still wrote files and called the live system.
- **M-MIGR** Database migrations are numbered and forward-only. An applied migration is never edited;
  a correction is a new migration. Each runs on staging before production.
- **M-CONFIG** Lists and rules come from configuration (tables edited in the admin console, AD-15),
  never from constants duplicated in code. Each list has exactly one definition.
- **M-NOCAP** No silent caps or truncation. Every limit is a named setting, and reaching it is visible
  ("Showing 50 of 400") or logged.
- **M-VER** One source of version truth per component: the web app's version is in its package
  manifest; the service-worker cache name, the Settings page and the logs take it at build time.
  The PC agent's version is in one file in `agent/`. A version is never typed in a second place.
- **M-DOCSYNC** Docs and spec are updated in the same change as the behaviour they describe.

## Local servers

**M-SERVERS** Local servers bind to `127.0.0.1` on a free port (found, not assumed). Each start is
recorded with pid, port, command and job id. The job that started a server stops it before it
returns, unless its brief says to keep it for the Owner's try-out; such a server is recorded in
`STATUS.md` and stopped at the end of the session: by pid, then confirm the port is free. Never stop a process the AI did not start.
