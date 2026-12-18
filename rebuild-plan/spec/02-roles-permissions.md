# Roles and permissions

Terms: [00-index.md](00-index.md). Sign-in design: AD-05 and AD-06 in
[03-architecture.md](03-architecture.md). Security controls (password rules, session handling,
RLS policies): [07-security.md](07-security.md). Account rules use IDs `BR-ACC-nn`.

## 1. Roles

| Role | Who and what |
|---|---|
| `viewer` | Reads project status, open work, map, villas, drawings, news and the Code C list. Writes nothing except own password and own notification settings. |
| `engineer` | Site engineer. Creates IR requests, sees own history, answers Code C items that are unassigned or assigned to them. |
| `manager` | Everything an engineer does ([OD-09](25-owner-decisions.md)), plus everyone's history, earned value and ranking ([OD-10](25-owner-decisions.md)), and assigning Code C items. |
| `super_admin` | The Owner (and any deputy he names). Everything a manager does, plus the admin console ([20](20-admin-console.md)). |
| `agent` | Service identity of the PC agent. No screens. Calls only `agent_*` operations ([08](08-server-api.md)). |

## 2. Permission matrix

Y = allowed; own = only the caller's own records; - = refused by the server. Defaults of open
decisions are shown; when an OD is answered, update the cell and its tests in the same change.

| # | Capability | viewer | engineer | manager | super_admin | agent |
|---|---|---|---|---|---|---|
| 1 | Sign in to the web app; change own password | Y | Y | Y | Y | - |
| 2 | Read home, map, villa, project info, open work, villa progress, drawings, news | Y | Y | Y | Y | - |
| 3 | Read earned value and contractor ranking (OD-10) | - | - | Y | Y | - |
| 4 | Create IR requests (OD-09 for manager) | - | Y | Y | Y | - |
| 5 | Read request history | - | own | Y | Y | - |
| 6 | Cancel a request while it is `queued` | - | own | Y | Y | - |
| 7 | See, retry and discard own outbox actions | - | Y | Y | Y | - |
| 8 | Read the Code C list | Y | Y | Y | Y | - |
| 9 | Answer a Code C item: resubmit or not ready (OD-11) | - | unassigned or own | Y | Y | - |
| 10 | Type a Code C comment that extraction did not read | - | as row 9 | Y | Y | - |
| 11 | Assign a Code C item to one engineer, or clear it | - | - | Y | Y | - |
| 12 | Receive notifications; turn push on or off for own devices | Y | Y | Y | Y | - |
| 13 | Accounts: create, change role, reset password, disable, enable | - | - | - | Y | - |
| 14 | Lists, mapping rules, open-work rules, EV setup and status, news | - | - | - | Y | - |
| 15 | Confirm or reject a held register import; start a recompute | - | - | - | Y | - |
| 16 | Data health page and audit log | - | - | - | Y | - |
| 17 | Claim requests, report outcomes, send imports, comments, drawings, heartbeat | - | - | - | - | Y |

Every cell is a test: each Y is proven allowed and each - is proven refused by a direct server
call, not through the UI ([22](22-test-catalogue.md)).

## 3. Account rules

Format per [00-index.md](00-index.md) section 3.

**BR-ACC-01 The server enforces the matrix.**
- Statement: every cell of section 2 is enforced by RLS or by the server operation, and the UI
  hiding an action never counts as the control.
- Observed (legacy): four roles with different write rights (`index.html`, `Code.gs`).
- Status: FIXED.
- Examples:

| Caller | Action (direct server call) | Result |
|---|---|---|
| viewer | create a request for villa 101 | refused, nothing stored |
| engineer | create a request for villa 101 | accepted, state `queued` |
| engineer | read another engineer's history | refused |

**BR-ACC-02 Only `super_admin` creates accounts.**
- Statement: accounts are created only by `super_admin` in SCR-admin-accounts, each with a unique
  user name of 3 to 40 characters from a-z, 0-9, `.`, `_`, `-`, starting with a letter or digit,
  which never changes after creation because the sign-in address is derived from it (AD-05).
- Observed (legacy): accounts were rows typed in the sheet; the newest version adds sign-up
  requests reviewed by Admin (`Code.gs`).
- Status: OPEN ([OD-04](25-owner-decisions.md)); build the default (no sign-up) until answered.
- Examples:

| Input | Result |
|---|---|
| `super_admin` creates `eng.demo1` | created; temporary password shown once to `super_admin` |
| `super_admin` creates `Eng Demo` | refused: capitals and space not allowed |
| Anyone looks for a sign-up form or operation | none exists |

**BR-ACC-03 First sign-in forces a password change.**
- Statement: a new or reset account can do nothing except set its own password, using a temporary
  password that is valid for 7 days and only for that change.
- Observed (legacy): no forced change existed (`index.html`).
- Status: FIXED.
- Examples:

| Situation | Result |
|---|---|
| New user signs in with the temporary password | only the change-password screen opens |
| Same user calls the history operation before changing | refused |
| Temporary password used on day 8 | refused; `super_admin` must reset again |

**BR-ACC-04 Role change.**
- Statement: only `super_admin` changes a role; the change applies from the user's next server
  call (the role is read from `profiles` on every call, AD-05) and in an open app within 60
  seconds; nobody can change their own role or demote or disable the last active `super_admin`;
  every change is audited (who, when, before, after).
- Observed (legacy): roles were typed in the sheet; Admin could only be set by hand (`Code.gs`).
- Status: FIXED.
- Examples:

| Action | Result |
|---|---|
| `super_admin` changes `eng.demo1` from engineer to viewer | next create-request call by `eng.demo1` is refused |
| The only `super_admin` demotes themself | refused with a plain reason |

**BR-ACC-05 Disabling takes effect immediately.**
- Statement: once an account is disabled, every later server call from any of its sessions is
  refused, its sessions and push subscriptions are removed, its late outbox actions are refused
  with "Account disabled", its past records stay under its name, and enabling it again forces a
  password change; the disabled check runs inside every policy and operation because a session can
  stay valid for a while after issue (verify the platform's session behaviour: M-DOC).
- Observed (legacy): an account was switched off by a cell in the sheet (`Code.gs`).
- Status: FIXED.
- Examples:

| Action | Result |
|---|---|
| Disable `eng.demo1` at 10:00:00; their phone calls at 10:00:01 | refused |
| Their outbox sends a request queued at 09:59 while offline | refused, shown as "Account disabled" |
| Requests they made last week | still visible to managers, under their name |

**BR-ACC-06 Password reset is done by `super_admin`.**
- Statement: a reset issues a new temporary password shown once to `super_admin`, revokes the
  user's sessions and forces a change at next sign-in (BR-ACC-03); there is no self-service reset.
- Observed (legacy): no reset function in the app (`index.html`).
- Status: FIXED.
- Examples:

| Action | Result |
|---|---|
| Reset `eng.demo1` | old password refused; the temporary one works only for the change |
| `eng.demo1` looks for a reset link on the sign-in screen | none exists |

**BR-ACC-07 One agent account per environment.**
- Statement: exactly one active `agent` account exists per environment, created by `super_admin`,
  refused by the web app, limited to `agent_*` operations, with its password typed only by the
  Owner on the office PC ([04](04-environments-accounts.md)).
- Observed (legacy): the PC called the server with its own key, separate from user accounts
  (`Code.gs`).
- Status: FIXED.
- Examples:

| Action | Result |
|---|---|
| Agent signs in to the web app | refused: "This account cannot use the app" |
| Agent claims a queued request | accepted |
| Agent reads the audit log | refused |

**BR-ACC-08 Legacy accounts migrate with confirmed roles.**
- Statement: legacy accounts migrate only after the Owner confirms each person's new role per the
  table below, and no legacy password is carried over (each starts with a temporary password).
- Observed (legacy): roles Viewer, Engineer, Manager, Admin, plus Pending and Rejected requests (`Code.gs`).
- Status: CONFIRM.
- Examples:

| Legacy role | New role |
|---|---|
| Viewer / Engineer / Manager | `viewer` / `engineer` / `manager` |
| Admin | `super_admin` |
| Pending, Rejected | not migrated |
| Blank | not migrated until the Owner names a role |

## 4. Open decisions referenced here

[OD-04](25-owner-decisions.md) self-service account requests; [OD-09](25-owner-decisions.md)
managers write; [OD-10](25-owner-decisions.md) who sees earned value and ranking;
[OD-11](25-owner-decisions.md) who answers an assigned Code C item.
