# 18 Screens: field

Sign-in, home, new IR, history, outbox, Code C, notifications, settings, and the rules every screen
of 18, 19 and 20 follows. Roles: [02](02-roles-permissions.md). Operations and error texts:
[08](08-server-api.md). Tokens, components, status vocabulary, wording: [21](21-design-system.md).
Verification: [method/06](../method/06-ui-verification.md),
[method/07](../method/07-ui-glitch-guards.md).

**Reading an entry.** One table per screen. Its first row gives the purpose and who may open it;
other rows name the table or operation behind each part. **States** are the demo states the screen
MUST have (M-UI names plus its own): copy them into `plan.md` as its verification matrix.
Acceptance criteria are `AC-<screen ID without SCR->-nn` (AC-history-01 belongs to SCR-history),
each tested in [22](22-test-catalogue.md). Invented data: villas 101 and 102 are twins; E1, E2 are
engineers.

**Routes.** `/` + the screen ID without `SCR-` (SCR-new-ir is `/new-ir`), except SCR-home `/`,
SCR-villa `/villa/{villa}`, SCR-project-info `/project`, and admin screens `/admin/` + the rest of
the ID (SCR-admin-data-health is `/admin/data-health`). A notification's `page` is its route without
the leading slash (`code-c`, `admin/data-health`).

## Common rules and shell (every screen in 18, 19 and 20)

| ID | Rule |
|---|---|
| AC-common-01 | Reload or reopening the app returns to the same route, filters and unsent input. |
| AC-common-02 | Navigation shows only screens the role may open; another one opened by address shows "Your account cannot open this page." and a Home button, and the server returns no data (BR-ACC-01): hiding is never the control. |
| AC-common-03 | Freshness (NFR-05): each source a screen uses gets a tag, "Register as of {time}", "Daily Report as of {time}", "Calculated at {time}" or "Drawings list as of {time}": plain when fresh, amber after `freshness.amber_hours`, red after `freshness.red_hours`, always in words. Register: the latest import that ended `applied` or `unchanged`; Daily Report: the last good sync; Calculated: the last successful `recompute`; Drawings: the office PC's last successful drawings check. Times come from API-freshness-summary ([08](08-server-api.md)), which every signed-in role may call ([07](07-security.md)) and which also gives the office PC's last report time (NFR-04). |
| AC-common-04 | Offline (NFR-03): read screens open with their last data under "Offline: showing data from {time}"; writes go to SCR-outbox; a control that needs a connection says so instead of failing. |
| AC-common-05 | A refusal shows its code's text from [08](08-server-api.md) section 2 beside the control that caused it; never raw server text, ids, stack traces or paths. NOT_SIGNED_IN opens SCR-sign-in, then returns to the same route with input kept. |
| AC-common-06 | Online and visible, a screen re-reads on open, on return to the app and every 60 seconds (a role change applies within a minute, BR-ACC-04), and never re-renders a control that has focus or unsent input (M-GLITCH item 9). |
| AC-common-07 | A push opens `/{page}?n={notification id}`: the app finds that row's `ref_table` and `ref_id`, highlights the item and marks it read (BR-NOT-04); when signed out, after sign-in. |
| AC-common-08 | Every listed state is reachable with `?demo=<state>` and shows the "Demo" tag (M-DEMO). |
| AC-common-09 | Top bar: the screen title (its one `h1`), "Offline" when offline, "{n} waiting" (hidden at 0) opening SCR-outbox, a bell with the unread count opening SCR-notifications. |
| AC-common-10 | Phones: bottom bar Home, Map, New IR (a `viewer` gets Open work), Code C, More; More lists every other screen the role may open. Wide: a sidebar grouped Field (screens of this file), Project (screens of [19](19-screens-insight.md)), Admin (screens of [20](20-admin-console.md), `super_admin` only), then Settings; breakpoints in [21](21-design-system.md). Changed from legacy: Code C replaces History in the bar, because answers are time-critical and alerts lead there. |
| AC-common-11 | Badges: Code C = items needing an answer that this user may answer; bell = unread notifications; outbox = waiting actions on this phone. A count is the same number wherever it appears. |

## SCR-sign-in

| Item | Requirement |
|---|---|
| Purpose, who | Sign in with user name and password; set a new password at first sign-in. Anyone signed out (a signed-in user goes to Home). |
| Sign in | user name (no auto-capitals; before use trimmed, Arabic-Indic and Persian digits turned into ASCII digits, lower-cased: BR-ACC-02 allows only ASCII); password with Show, sent exactly as typed, never trimmed or converted (why: the auth service checks it as it was set, so a change made only by this app would break it elsewhere); "Sign in"; auth service (AD-05) |
| Help line | "No account? Ask the administrator." No sign-up form, link or call (SEC-02) unless OD-04 is answered yes |
| Change step | when `must_change_password`: new password, repeat, rule "12 to 64 characters, not your user name, not a common password" (SEC-03), "Save password"; API-change-password with the temporary password as current |
| States | default, busy, wrong credentials, rate limited, offline, change step, weak password, temporary password expired, account disabled, `agent` account, long (40-character user name) |
| AC-sign-in-01 | Unknown user and wrong password both show the SIGN_IN_FAILED text (SEC-01); the user name stays, the password is cleared. |
| AC-sign-in-02 | With OD-04 at its default no sign-up control exists, and the help line shows. |
| AC-sign-in-03 | A temporary password opens only the change step, and every other route leads back to it until saved (BR-ACC-03, SEC-04); then Home, or the route asked for, opens. |
| AC-sign-in-04 | Length and repeat are checked before sending; WEAK_PASSWORD, RATE_LIMITED and ACCOUNT_DISABLED show their texts; fields carry `autocomplete` `username`, `current-password`, `new-password`. |
| AC-sign-in-05 | An expired temporary password is refused with "This temporary password has expired. Ask the administrator for a new one."; the `agent` account with "This account cannot use the app."; offline, the button is disabled with "Signing in needs a connection." |
| AC-sign-in-06 | ` Eng.Demo۱ ` and `eng.demo١` (Persian and Arabic-Indic one) sign in as `eng.demo1`; a password typed with a trailing space or Arabic digits is not changed before sending. |
| Changed from legacy | personal accounts created by `super_admin`; forced first change; no sign-up (OD-04) |

## SCR-home

| Item | Requirement |
|---|---|
| Purpose, who | What needs attention now, and quick ways in. Every role. |
| Greeting | by time of day in the project time zone, with the display name and today's date |
| Tiles (each opens its screen, filtered) | Code C needing your answer (as the badge); villas with open work (distinct villas with an `open_work` row `open`); waiting to send (outbox actions); requests waiting for the office PC (`ir_requests` `queued` or `claimed`: own for `engineer`, all for `manager` and `super_admin`; none for `viewer`) |
| Office PC line | when its last report is older than `agent.stale_after_minutes`: "Office PC offline since {time}. Requests wait and are made when it is back." (NFR-04) |
| Quick actions, recent | New IR (creators only), Open work, Map, Drawings, Code C; creators: own last 3 requests with pills; `viewer`: the latest news title |
| Freshness | Register as of, Daily Report as of, Calculated at |
| States | loading, no data yet, every status, offline, stale (amber, red), office PC silent, disabled (`viewer`), long (80-character display name) |
| AC-home-01 | Each tile's number equals the count on the screen it opens, from the same source at the same time; "Waiting to send" counts actions, the same number as SCR-outbox and the top bar. |
| AC-home-02 | Before any data arrived a tile shows "–" and "No data yet", never 0. |
| AC-home-03 | A `viewer` sees no New IR action and no requests tile. |
| AC-home-04 | The office PC line shows to every role while its condition holds, and goes when it clears. |
| Changed from legacy | one counting unit everywhere; the mapped-villas tile (it never changes) became requests waiting; the office PC state is visible to all |

## SCR-new-ir

| Item | Requirement |
|---|---|
| Purpose, who | Request one or many IRs in under a minute, also offline. `engineer`, `manager` (OD-09), `super_admin`. Rules BR-REQ-01 to 05 ([10](10-rules-ir-requests.md)); the phone runs the same `packages/domain` checks as the server, so problems show before sending. |
| 1 Villas | box + "Add" (Enter adds): BR-REQ-02 parsing; a twin becomes one chip "101 & 102" (BR-REQ-03); chip: villa(s), type code, mirror mark, remove; an unknown villa is an error-tone chip; a bad range is a message, never a chip |
| 2 IR types | search; grouped by `group_label` in `sort_order`; multi-select of active requestable `ir_types`; a type with `allowed_floor_keys` shows floor chips (multi-select); a fixed-level type names its level; a split type says "Makes 2 IRs: {parts}" |
| 3 Contractor; 4 Stage reached | one active `contractors` row; one active `request_stages` row |
| Summary (sticky at the bottom on phones, side column when wide) | "{n} requests" = villa or pair x IR type x floor, grouped per IR type with its villas; contractor; stage; "To fix before sending" list; "Probably already sent" warnings from cached `open_work` and `irs` (the server decides, BR-REQ-05) |
| Fix-list texts | "Press Add to use the villas you typed."; "Add at least one villa."; UNKNOWN_VILLA; "{text} is not a valid range."; "Choose at least one IR type."; FLOOR_REQUIRED; "Choose the contractor."; "Choose the stage reached."; TOO_MANY_ITEMS (`requests.max_per_send`) |
| Drawing preview | per item, the files its attachment steps would pick from `drawings` (`packages/domain`, BR-MAKE-06), or "No drawing found for this villa type and floor", with "Based on the drawings library of {time}; the office PC uses the files present when it makes the IR"; a tap opens the SCR-drawings reader |
| Send | "Send {n} requests", disabled while the fix list is not empty; from `requests.confirm_from` items an inline confirm with counts per IR type; one outbox action with `batch_id` and a `client_uuid` per item (AD-11), then API-submit-ir-requests |
| Result | replaces the summary until "Start a new request": "Waiting to send" while in the outbox; after the server answers, each item's state and BR-REQ-07 sentence; offline: the OFFLINE text of [08](08-server-api.md) |
| States | empty, one, many (300 items, 40 villas), long (80-character IR type, Arabic contractor name), every status (each result outcome), error (each code above, INACTIVE_OPTION), offline, disabled (fix list not empty), overlays (confirm, drawing preview), loading, draft restored |
| AC-new-ir-01 | With no twins, `101-103، 105 و 106` then Add gives chips 101, 102, 103, 105, 106; `110-104` gives "110-104 is not a valid range." and no chip. |
| AC-new-ir-02 | `101`, or `101, 102`, gives one chip "101 & 102". |
| AC-new-ir-03 | A type with floors and none chosen lists "Choose a floor for {work}" and disables Send; a type without floors shows no floor control. |
| AC-new-ir-04 | The summary count equals the items the server receives; 14 items send without a confirm, 15 ask first, 301 are refused before sending. |
| AC-new-ir-05 | Nothing says "sent" before the server answers (M-GLITCH item 14); replaying the same action stores each item once (BR-REQ-04). |
| AC-new-ir-06 | After a send villas and IR types clear, contractor and stage stay; the draft survives reload and restart, per user. |
| AC-new-ir-07 | A villa or work added from SCR-villa, SCR-map or SCR-open-work joins the draft without removing anything and shows "Added to your draft". |
| AC-new-ir-08 | INACTIVE_OPTION shows its text, the lists refresh and that choice is cleared. |
| AC-new-ir-09 | The drawing preview lists, per item, the files BR-MAKE-06 would pick from the library, or the no-match text, with the library time; offline it uses the library kept on the phone. |
| Changed from legacy | identity from the account; bad ranges are messages; a floor is required where the type needs one, also on the server; "sent" only after the server confirms |

## SCR-history

| Item | Requirement |
|---|---|
| Purpose, who | Follow requests from sending to IR package. `engineer` (own), `manager` and `super_admin` (everyone); not `viewer` ([02](02-roles-permissions.md) row 5). |
| List | `ir_requests`, newest `requested_at` first, 50 at a time with "Show more": villa or pair, IR type and floor as separate fields, pill and BR-REQ-07 sentence, time, contractor, stage, "Resubmit Rev{NN}" tag for `kind = resubmit`; requester name for `manager` and `super_admin` |
| Filters, detail | state (waiting, made, not needed, could not be made, cancelled), villa, person; detail: `ir_request_events` in order with time and actor, the IR number and revision made, link to SCR-villa |
| Banners | "{n} actions waiting to send on this phone" (to SCR-outbox, never mixed into the list); while the office PC is silent, `queued` rows say "Waiting for the office PC (offline since {time})" (NFR-04) |
| Cancel | on a `queued` request the user may cancel: inline confirm "Cancel the request for villa 101, {work}?", API-cancel-ir-request through the outbox |
| States | empty ("You have no requests yet." + New IR), one, many, long, every status (6 states, each outcome), error, offline, loading, office PC silent, overlays (cancel confirm) |
| AC-history-01 | An `engineer` sees only own requests; a `manager` sees everyone's, with a person filter. |
| AC-history-02 | Each state and outcome shows exactly its BR-REQ-07 sentence; an empty or unknown state shows "Status unknown" in the neutral tone, never success (M-GLITCH item 15). |
| AC-history-03 | Cancelling a `queued` request shows "Cancelled by {name}"; a `claimed` one shows "Too late: the office PC is making it". |
| AC-history-04 | The detail lists every event in order; a delivered request shows the IR number made once imported (`matched_ir_id`, BR-REQ-06). |
| Changed from legacy | plain sentences instead of the office PC's raw status; cancel; event history |

## SCR-outbox

| Item | Requirement |
|---|---|
| Purpose, who | Every action waiting on this phone, and what became of it (AD-11; M-GLITCH items 13, 14). `engineer`, `manager`, `super_admin` ([02](02-roles-permissions.md) row 7). |
| Waiting | this user's IndexedDB outbox, oldest first: plain summary ("IR requests: 15 items", "Code C answer: Resubmit, villa 101"), created time, pill, attempts, "Next try in {time}" |
| Sent recently | actions the server confirmed in the last 7 days (last 20), with confirmation time and a link to the result |
| What queues | submit requests, cancel request, Code C answer, typed comment, Code C assignment. Password, alerts and admin changes need a connection; marking notifications read retries silently. |
| Sending | each action is sent and settled on its own, oldest first, and a refusal never holds up the next; it starts on app start, going online, return to the app, a new action, and every 60 s |
| Retry | no answer, 5xx or RATE_LIMITED: retry after 15 s, 1 min, 5 min, 15 min, then every 15 min, at most 8 attempts, then "Not sent: the server did not answer" with Retry; Retry re-sends the same `client_uuid`s (M-IDEMP) |
| Refusal | any other code: "Not sent: {code text}" at once, Retry and Discard; NOT_SIGNED_IN: "Sign in to send", resuming after the same user signs in; Discard: inline confirm "Discard this action? It will not be sent.", not offered while sending |
| States | empty ("Nothing waiting: everything has reached the server."), one, many, long, every status (waiting, sending, sent, not sent, sign in to send), offline, overlays (discard), loading |
| AC-outbox-01 | Of three actions, a refused middle one (NOT_CURRENT) shows its reason and the third is still sent. |
| AC-outbox-02 | With the server's answer held, the action shows "Sending", never "Sent", until the confirmation arrives. |
| AC-outbox-03 | Retry after a lost answer creates nothing twice on the server; after 8 failed attempts retries stop. |
| AC-outbox-04 | The outbox survives reload, restart and an app update (NFR-03); another user signing in on the phone neither sees nor sends it (SEC-08); a disabled account's actions show the ACCOUNT_DISABLED text (BR-ACC-05). |
| Changed from legacy | every waiting action is visible with its reason, Retry and Discard; a refusal no longer holds up the actions after it |

## SCR-code-c

| Item | Requirement |
|---|---|
| Purpose, who | Answer IRs returned with code C ([11](11-rules-code-c.md)). Every role reads; answer and type a comment per BR-CC-03 (OD-11); assign: `manager`, `super_admin`. |
| Tabs | Needs an answer (`awaiting_answer`, `not_ready`), Resubmit requested, Resubmitted, Closed (last 30 days, with reason); toggle "Assigned to me" |
| Card | villa(s), IR type and floor, IR number and revision, pill, "Assigned to {name}" or "Anyone may answer", "{answer} by {name}, {time}", "Last resubmit failed: {reason}" when set |
| Comment, reply | `comment_text` labelled "Read automatically - check the reply" or "Typed by {name}", or "Comment not read yet - open the reply" (BR-CC-08, BR-CC-09); "Open the reply" (bucket `reply-pages`, signed link, kept on the phone once opened) or "Reply not uploaded yet" (BR-CC-10) |
| Actions | Resubmit: inline confirm "Resubmit {IR} Rev{NN}? The office PC will make Rev{NN+1}.", sends `seen_revision`; Not ready (offered in `awaiting_answer` and `resubmit_requested`; a `not_ready` item offers Resubmit only, per BR-CC-02); Type comment (1-900 characters); Assign (active engineers or "Anyone"); all through the outbox, the card showing "Waiting to send" (BR-CC-11) |
| Also | Register as of; while phone alerts are off, one dismissible line "Turn on alerts to hear about new code C items" linking to SCR-settings |
| States | empty ("No IRs waiting for an answer."), one, many, long (900-character and Arabic comments), every status (5 states x comment kinds x reply or not), error (NOT_CURRENT, ASSIGNED_TO_OTHER, INVALID_STATE), offline, disabled (`viewer`; assigned to someone else), overlays (confirm, comment editor, assign list), loading, stale |
| AC-code-c-01 | A `viewer` sees items and comments with no answer, comment or assign control. |
| AC-code-c-02 | Item assigned to E1: E2 sees "Assigned to E1" and no answer control; a `manager` can answer (OD-11 default). |
| AC-code-c-03 | The confirm names the current and next revision; after the server confirms, the pill is "Resubmit requested"; "Not ready" before the claim works; after it the BR-CC-04 refusal shows. |
| AC-code-c-04 | Each IR revision is its own card, so a C is never hidden behind another IR's code (BR-CC-06); a closed item moves to Closed at the next refresh. |
| AC-code-c-05 | Comment labels and the missing-comment text are exactly those of BR-CC-08 and BR-CC-09. |
| Changed from legacy | answers work offline; items close by themselves; comments can be typed; the reply page opens on the phone (OD-02); managers may answer assigned items (OD-11); every role sees every item, also those assigned to others (the legacy hid them; managers had no team view) |

## SCR-notifications

| Item | Requirement |
|---|---|
| Purpose, who | The person's own notification list, the source of truth (BR-NOT-04). Every role. |
| List | own `notifications`, newest first, grouped by day, 50 at a time: title, body, time, unread mark (dot, bold, "Unread" for screen readers); a tap opens its `page` (AC-common-07); "Mark all as read" (API-mark-notifications-read) |
| Alerts line | the phone-alert state of SCR-settings with "Change" (the switch lives there, BR-NOT-06); on an iPhone browser tab, the BR-NOT-09 install steps; note "Notifications are kept {notifications.keep_days} days." |
| States | empty ("No notifications yet."), one, many, long, every kind (`code_c`, `request`, `news`, `admin`, `admin.resolved`), offline, loading, error, item gone (NOT_FOUND text) |
| AC-notifications-01 | Only own rows show; the unread count equals the bell badge; opening one marks every unread row about that item read. |
| AC-notifications-02 | "Mark all as read" clears the badge; repeating it changes nothing. |
| AC-notifications-03 | With push blocked, a new Code C item still appears here and in the badge. |
| Changed from legacy | a stored list exists; a push only points to it |

## SCR-settings

| Item | Requirement |
|---|---|
| Purpose, who | Own profile, password, alerts, theme, install, saved data, version, sign-out. Every role. |
| Profile, password | display name, user name, role, read only (changed only on SCR-admin-accounts); password: current, new, repeat, rule text, API-change-password, online only, then "Password changed. Your other devices are signed out." |
| Phone alerts | exactly one BR-NOT-09 state in words; a switch only where push can work; on: the browser's permission is asked only after the tap, then API-push-subscribe; off: API-push-unsubscribe |
| Appearance, install | theme Follow the phone (default), Light, Dark, remembered on this device (OD-13); the platform's install steps of [21](21-design-system.md) when not running installed |
| On this phone | saved drawings (count, size, "Remove saved drawings" with inline confirm); waiting actions (count, to SCR-outbox) |
| About | app name, `project.name`, version and build; "A new version is ready." with "Reload" when one waits ([21](21-design-system.md) DS-20); `super_admin`: link to the console |
| Sign out | inline confirm; with waiting actions it adds "{n} actions stay on this phone and are sent after you sign in again." (SEC-08) |
| States | default, each alert state, password errors (WRONG_PASSWORD, WEAK_PASSWORD, RATE_LIMITED), offline, update ready, overlays (sign-out, remove drawings), long, loading |
| AC-settings-01 | Exactly one alert state shows; an iPhone browser tab shows "Not installed" with the steps and no switch; alerts off deletes this device's subscription on the server. |
| AC-settings-02 | The theme applies at once and before first paint on the next start (M-DESIGN item 2). |
| AC-settings-03 | The version shown equals the build's version and its cache name (M-VER). |
| AC-settings-04 | Sign-out ends the server session, unsubscribes this device, clears cached reads and keeps the outbox for the same user (SEC-08). |
| Changed from legacy | alerts can be turned off; theme choice |
