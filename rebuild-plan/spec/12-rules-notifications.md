# 12 Rules: notifications and push delivery

Who is told what, in which words, and how it reaches the phone. Mechanism (AD-10): one
`notifications` row per recipient and event, then Web Push sent by the Edge Function `push-send`
from `push_outbox` to the recipient's `push_subscriptions` (columns: [05](05-data-model-core.md)).
Screens `SCR-notifications`, `SCR-settings`: [18](18-screens-field.md). Spike SP-3 MUST prove
delivery on a real iPhone (installed app) and a real Android phone before any feature depends on
push. Every text is a string-catalogue key (OD-05); `{…}` parts are filled from data.

## Events for users

| Event code | Audience | Title / body | Opens | Grouped push (same run, same person) |
|---|---|---|---|---|
| `code_c.new` (BR-CC-01) | every active `super_admin`, plus the assignee or, if none, every active `engineer` and `manager` | "Code C: villa {villa}" / "{IR type}, {floor}. Tap to answer." | `SCR-code-c`, the item | 2+: "{n} IRs came back with code C" / "Villas {first 10}{ and n more}" |
| `code_c.assigned` (BR-CC-07) | the new assignee | "Code C assigned to you: villa {villa}" / "{IR type}, {floor}" | `SCR-code-c`, the item | as above |
| `request.outcome` (BR-REQ-07) | the requester, unless they caused it | "IR request: villa {villa}" / "{IR type}: {outcome sentence}" | `SCR-history`, the request | per batch: "{n} IR requests updated" / "{d} made, {x} not needed, {f} failed" |
| `news.published` | every active account | "{news title}" / "{start of the text}" | `SCR-news`, the item | 3+: "{n} news items" |

A duplicate found at submit is shown at once on `SCR-new-ir` and is not notified.

## Alerts for every active `super_admin` (all open `SCR-admin-data-health`)

| Event code | Condition (setting, default) | Title / body |
|---|---|---|
| `admin.agent_silent` | heartbeat older than `agent.stale_after_minutes` (30) within `agent.expected_hours` | "Office PC not reporting" / "No report since {time}. IRs and register updates are paused." |
| `admin.queue_stale` | a request queued longer than `notifications.queue_stale_minutes` (120) | "IR requests waiting" / "{n} requests have waited since {time}." |
| `admin.import_held` | import held (BR-REG-09) | "Register update held" / "It removes {n} rows. Check it before it is applied." |
| `admin.daily_report_failed` | `notifications.daily_report_fail_runs` (3) failed syncs in a row | "Daily Report not read" / "Last good read {time}. Open work uses that copy." |
| `admin.recompute_failed` | a `recompute` run failed | "Figures not updated" / "The last calculation failed at {time}. Screens show the previous results." |
| `admin.package_failed` | a package part failed (BR-MAKE-07, BR-MAKE-08) | "IR package failed: villa {villa}" / "{reason}" |
| `admin.resolved` | a condition above cleared | "Resolved: {title of the alert}" (in-app only) |

### BR-NOT-01 Per-user targeting
- **Statement:** A notification goes only to the audience named above, resolved when the event
  happens, and push goes only to those people's own subscriptions; inactive accounts get nothing,
  and nothing is ever sent to every device.
- **Observed (legacy):** alerts were not targeted per user (Push.py).
- **Status:** FIXED

| Event | Pushed to |
|---|---|
| new Code C item assigned to E1 | E1's devices only |
| new unassigned Code C item | active engineers', managers' and `super_admin` devices; no `viewer` device |
### BR-NOT-02 Only state changes notify
- **Statement:** A notification is created only when a stored state changes (an item appears, a
  request changes state, news is published, a condition starts or clears), at most once per
  recipient, event and row (`dedupe_key`), so re-imports, re-runs and retries create none.
- **Observed (legacy):** Push.py remembered which IR numbers it had pushed in a local state file.
- **Status:** FIXED

| Run | New notifications |
|---|---|
| register imported with one new code C | 1 per recipient |
| the same register imported again; `recompute` re-run | 0 |
### BR-NOT-03 Quiet grouping
- **Statement:** Every event keeps its own in-app row, but the pushes of one run are merged per
  person and event as in the tables; a person gets at most `notifications.max_push_per_hour` (6)
  pushes an hour, later ones only in the list plus one "{n} new notifications" push when the hour ends.
- **Observed (legacy):** Push.py grouped the new code C items of one run; news went one by one.
- **Status:** FIXED

| Events for E1 | Result |
|---|---|
| 12 new Code C items in one run | 12 list rows, 1 grouped push |
| 8 separate events within one hour | 6 pushes, then 1 summary push |
### BR-NOT-04 The in-app list is the source of truth
- **Statement:** Every notification is first a row in the person's list on `SCR-notifications`
  (newest first, unread marked, unread count as a badge); a push only points to it, and opening the
  target screen marks read every unread row about that item, so a lost push loses nothing.
- **Observed (legacy):** index.html had no notification list, only badges and phone pushes.
- **Status:** FIXED

| Situation | Result |
|---|---|
| push blocked on the phone | row in the list; badge shows 1 |
| user taps the push | the item opens; its rows are marked read |
### BR-NOT-05 Minimal push payload
- **Statement:** A push payload is exactly `{title, body, tag, page}` (`push_outbox.payload`): title
  at most 60 characters, body at most 120 (cut with "…"), page an app route of
  [18](18-screens-field.md), tag the notification id (the event code for a grouped push, so a newer
  summary replaces the older one); never comment text, document content, tokens or secrets.
- **Observed (legacy):** Push.py sent title, body, tag and page; texts were cut at 120 and 300.
- **Status:** FIXED. Verify current payload size limits in the vendor documentation (rule M-DOC).

| Payload | Result |
|---|---|
| "Code C: villa 101", "BW, First Floor. Tap to answer.", tag, page | sent |
| holds the consultant's comment, or a fifth key | rejected by a test before release |
### BR-NOT-06 Subscription lifecycle
- **Statement:** Push is turned on only by a tap on `SCR-settings` and stored per device endpoint
  (unique; it moves to whoever turns it on); turning off, signing out or a 404/410 answer deletes the
  row, deactivating an account deletes all its rows, the app re-sends a changed subscription at
  start, and a person keeps at most `push.max_devices_per_user` (5), the oldest removed first.
- **Observed (legacy):** no turn-off control (index.html); dead endpoints dropped after 404/410 (Push.py).
- **Status:** FIXED

| Action | Result |
|---|---|
| E1 signs out on a shared phone; E2 signs in and turns push on | E1 gets nothing there; E2 does |
| E1 signs out offline | the browser unsubscribes; the next push gets 410; the row is deleted |
### BR-NOT-07 Retries and expiry
- **Statement:** `push-send` keeps one `push_outbox` row per push and device, retries 429, 5xx and
  network errors after 1, 5, 15, 60 and 240 minutes (longer if the service asks), stops after
  `push.max_attempts` (6) or `push.expire_hours` (48; the push time-to-live is `push.ttl_seconds`,
  172800), does not retry other 4xx, and deletes outbox rows after 7 days.
- **Observed (legacy):** Push.py kept unsent messages two days and retried only on a later send.
- **Status:** FIXED. Urgency is high for Code C and alerts, normal otherwise (M-DOC for headers).

| Push service answers | Result |
|---|---|
| 503, then 201 | delivered at the second attempt |
| 410 | subscription deleted; no retry |
### BR-NOT-08 Alert repetition
- **Statement:** A `super_admin` alert is sent when its condition starts, again every
  `notifications.alert_repeat_hours` (24) while it lasts (each repeat its own `dedupe_key`: start
  time + repeat number), and `admin.resolved` is added without push when it clears.
- **Observed (legacy):** problems appeared only in the PC log written by IR_Daily.py.
- **Status:** FIXED

| PC silent for 3 hours, then back | Notifications |
|---|---|
| during the 3 hours | 1 alert, not one per run |
| PC reports again | 1 in-app `admin.resolved` row, no push |
### BR-NOT-09 iPhone needs the installed app
- **Statement:** `SCR-settings` shows exactly one push state in plain words: "Not installed" (on an
  iPhone browser tab, with the steps "Tap Share, then Add to Home Screen, then open SouthMech from
  the Home Screen and turn alerts on"), "Not supported on this browser", "Blocked" (with how to allow
  it in the phone settings), "Off" or "On"; the switch appears only when push can work.
- **Observed (legacy):** index.html had a similar "add to Home Screen" state for iPhones.
- **Status:** FIXED. Confirm the current iPhone requirement in Apple's documentation (M-DOC) and SP-3.

| Device | Shown |
|---|---|
| iPhone, Safari tab | "Not installed" with the steps; no switch |
| iPhone, opened from the Home Screen, permission not asked yet | "Off" with the switch |
### BR-NOT-10 Keeping notifications
- **Statement:** Notification rows are deleted `notifications.keep_days` (90) days after creation.
- **Observed (legacy):** no notification list was stored (Code.gs, index.html).
- **Status:** OPEN (OD-15), default 90 days.

| Row age | Result |
|---|---|
| 89 days | kept |
| 91 days | deleted |
