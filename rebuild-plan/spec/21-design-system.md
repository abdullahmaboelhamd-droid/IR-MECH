# 21 Design system

Tokens, status vocabulary, type and layout, components, icons, motion, wording, Arabic text, zoom,
theme, install and update. Method rules every screen meets (M-DESIGN, M-GLITCH):
[method/07](../method/07-ui-glitch-guards.md). Screens: [18](18-screens-field.md),
[19](19-screens-insight.md), [20](20-admin-console.md). Requirements here are `DS-nn`; each has a
test or a sweep flag in [22](22-test-catalogue.md). Accessibility targets: NFR-06.

## 1. Colour (brand teal, accent orange; values start from the legacy brand)

- **DS-01** Components use tokens only, never raw colour values (lint); every token exists in both
  themes (M-DESIGN item 1). Tokens live in one file; the app never computes colours at run time.
- **DS-02** Contrast is measured, never assumed: "worst" below is the WCAG ratio against the worst
  of `bg`, `surface` and `surface-2`. CI recomputes every pair from the token file and fails under
  4.5 for text and 3.0 for large text, control borders, icons and map shapes; the sweep's
  `contrast` flag checks rendered pages. A changed value needs a new measure here.

| Token | Light | Dark | Use | Measured, light / dark |
|---|---|---|---|---|
| `bg` | #f2f6f6 | #0c1c21 | page and map background | - |
| `surface` / `surface-2` | #ffffff / #f2f5f4 | #132c33 / #152d34 | cards, inputs, sheets / grouped rows, stripes | - |
| `text` | #103740 | #eaf2f2 | body text | worst 11.65 / 12.69 |
| `text-muted` | #56696f | #9db1b5 | secondary text | worst 5.25 / 6.45 |
| `border` | #dce7e7 | #254048 | dividers only, never a control edge | decorative |
| `border-control` | #738a90 | #6b8990 | inputs, chips, checkboxes, map outlines | worst 3.32 / 3.85 |
| `header` / `on-header` | #103943 / #ffffff | #08262e / #eaf2f2 | top bar; `theme-color` | 12.44 / 13.93 |
| `brand` | #006d69 | #8fd0dc | primary buttons, links, selection | worst 5.64 / 8.39 |
| `on-brand` | #ffffff | #08262e | text on `brand` | 6.19 / 9.21 |
| `brand-soft` | #def3ee | #1b3d46 | selected rows | `text` on it 11.06 / 10.25 |
| `accent` | #d9531e | #f27a45 | open-work fill, latest bar, accent icons; never small text | worst 3.68 / 5.25 |
| `accent-strong` / `on-accent` | #c0461b / #ffffff | #f27a45 / #08262e | accent text; accent buttons | worst 4.63 / 5.25; button 5.08 / 5.76 |
| `ok` | #187a4f | #5cc795 | success text and icons | worst 4.86 / 6.90 |
| `warn` | #7a4300 | #ffd08a | warning text and icons | worst 7.28 / 10.05 |
| `err` / `on-err` | #c0322b / #ffffff | #f0827b / #08262e | error text; danger buttons | worst 5.13 / 5.62; button 5.63 / 6.17 |
| `focus` | #006d69 | #8fd0dc | 3 px focus ring, 2 px offset | worst 5.64 / 8.39 |

Changed from legacy: `ok` darkened and `accent-strong`, `border-control` added so text, controls and
small accents pass; pills got dark values (they had light colours only).

- **DS-03** Pill tones (background / text), each with its own icon so tone is never colour alone:

| Tone | Icon | Light | Dark | Measured |
|---|---|---|---|---|
| `ok` | check | #dcf1e6 / #0f5c3a | #173d2c / #8fe0b5 | 6.80 / 7.76 |
| `info` | arrow | #def3ee / #005a56 | #1b3d46 / #8fd0dc | 6.99 / 6.78 |
| `wait` | clock | #e6ecec / #41545a | #22393f / #c3d3d6 | 6.66 / 7.89 |
| `warn` | triangle | #ffe9c7 / #7a4300 | #47330f / #ffd08a | 6.74 / 8.37 |
| `err` | cross | #fbe3e1 / #8f1f19 | #4a1f1d / #ffb4ad | 7.22 / 8.23 |
| `open` | flag | #fde6dc / #8a2f0a | #4a2614 / #ffb38f | 7.04 / 7.66 |
| `neutral` | dash | `surface-2` / `text-muted` | `surface-2` / `text-muted` | 5.25 / 6.45 |

- **DS-04** Data-state tokens. Map (on `bg`): `map-open` solid `accent` fill (3.70 / 6.35);
  `map-done` 2 px `ok` outline on `surface` fill (4.90 / 8.36); `map-none` `surface-2` fill with
  1 px `border-control` outline (3.34 / 4.66); `map-selected` a 2 px `bg` gap then a 3 px `text`
  ring, label bold (11.74 / 15.35 against `bg`); `map-dim` 35% opacity. Charts: bars `brand`, the
  latest bar `accent`, track `surface-2`, every bar with its value as text. Measures are against
  `bg`; why the gap: a ring drawn straight onto the `accent` fill would fall below 3.0.

## 2. Status vocabulary (one everywhere)

- **DS-05** Every status shows as a pill (icon + label) from this table, with the same label on
  every screen, notification and export; an empty or unknown value is "Status unknown" (`neutral`),
  never a match for another value (M-GLITCH item 15). Long sentences (BR-REQ-07) go beside the pill.

| Domain | Value: label (tone) |
|---|---|
| Work (BR-OW-10) | finished: Finished (ok); sent: Sent, no reply (wait); requested: Requested (info); returned: Returned (warn); rejected: Rejected (err); open: Open (open); not_open: Not open yet (neutral) |
| Map (BR-OW-11) | Open work (open); No open work (ok); Not started (neutral) |
| Reply code (BR-REG-07) | A: Code A (ok); B: Code B (ok); C: Code C (warn); D: Code D (err); pending: No reply yet (wait); unknown: Code not recognised (err) |
| Request (BR-REQ-07) | queued: Waiting for the office PC (wait); claimed: Being made now (info); delivered: IR made (ok); duplicate: Not needed (neutral); failed: Could not be made (err); cancelled: Cancelled (neutral) |
| Code C (BR-CC-02) | awaiting_answer: Needs an answer (warn); not_ready: Not ready (warn); resubmit_requested: Resubmit requested (info); resubmitted: Resubmitted (ok); closed: Closed (neutral) |
| Outbox ([18](18-screens-field.md)) | Waiting to send (wait); Sending (info); Sent (ok); Not sent (err); Sign in to send (wait) |
| Freshness (NFR-05) | fresh: no pill, time only; amber: Old (warn); red: Very old (err); always with the time |
| Health ([20](20-admin-console.md)) | OK (ok); Warning (warn); Problem (err); Outside working hours (neutral) |
| Admin records | Draft (neutral); Published (ok); Held (warn); Applied (ok); Rejected (err); Turned off (neutral); Waiting for first sign-in (wait) |

## 3. Type, space, layout

- **DS-06** Fonts: the system stack `system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans",
  "Noto Sans Arabic", Tahoma, Arial, sans-serif`; no web font is downloaded (faster start, NFR-02;
  no third party, NFR-12). Sizes px/line height: 13/18, 14/20, 16/24 (body), 18/26, 20/28, 24/32,
  30/38; weights 400 and 600; table numbers `tabular-nums`. Inputs are at least 16 px, because
  iPhone Safari zooms into smaller inputs on focus (confirm: M-DOC).
- **DS-07** Spacing scale 0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64 px, nothing else; page padding 16
  (phones) and 32 (wide). Radii: `radius-s` 10 (inputs, buttons, chips), `radius-m` 14 (cards),
  `radius-l` 18 (sheets, dialogs), `radius-pill` 999. Shadows `shadow-1` (cards), `shadow-2`
  (sheets, menus); in dark, a 1 px `border` replaces them.
- **DS-08** Breakpoints: phone below 600, tablet 600-949, wide from 950 px. Below 950: top bar 56 px
  and bottom bar 64 px plus the safe-area inset, five items ([18](18-screens-field.md)
  AC-common-10). From 950: sidebar 232 px, content at most 1200 px, forms at most 840 px, side
  panels 320 px (bottom sheets below 950). Dialogs are full screen below 600. `scroll-padding`
  equals the sticky bars' heights (M-GLITCH item 6).
- **DS-09** Touch targets at least 44x44 px on phones and 40 px elsewhere, with 8 px between
  targets (NFR-06; sweep flags `target-size`, `tiny-control`).

## 4. Components

- **DS-10** Each component exists once, is built on demo data first, and has every state below
  plus default, hover, focus and pressed. A new component needs a reason in `plan.md` (M-PLAN).

| Component | States it must have |
|---|---|
| Button (primary, secondary, quiet, danger, icon) | disabled with the reason nearby; busy (label kept, no second submit) |
| Text field, text area, password | invalid with message; read only; disabled; counter near the limit |
| Villa entry, choice chips, select with search | chip ok, chip unknown, range error; selected; many (wraps); long label; no search result |
| Switch, checkbox, segmented control | on, off, mixed, disabled |
| Card, list row | link, selected, unread, long text (80-character unbroken word wraps, M-GLITCH item 8) |
| Status pill, badge, freshness tag | each tone; badge 0 hidden, 99+; tag fresh, amber, red, offline |
| Banner, toast, inline confirm | info, warning, error, offline; at most 3 toasts, errors stay until closed, live region; confirm open, busy, refused |
| Bottom sheet, side panel, dialog | open, focus kept inside, Escape and Back close and return focus |
| Tabs, navigation bar, sidebar, top bar | selected, badge, overflow |
| Admin table, paste preview, impact preview | row and cell error, stacked at phone width; no change; changes with list; loading |
| Empty state, loading skeleton, bar chart | text plus one action; skeleton in the final layout's size; zero, one, many bars |
| Map canvas, PDF reader | [19](19-screens-insight.md) SCR-map, SCR-drawings |

- **DS-11** Icons: inline SVG on a 24-unit grid, 2 px stroke, `currentColor`, in one self-hosted
  set (a third-party set needs a decision record, M-DEP); a test checks every icon name used exists
  (M-GLITCH item 5); icon-only buttons have a text label for screen readers. App icons: 180 (Apple
  touch), 192, 512 and a maskable 512.
- **DS-12** Motion: `duration-fast` 120 ms (press, toggle), `duration-base` 200 ms (expand, fade),
  `duration-slow` 280 ms (sheets), easing `cubic-bezier(0.2, 0, 0, 1)`; only transform and opacity
  animate; a spinner only while loading; reduced motion sets every duration to 0 (M-DESIGN 9, 10).

## 5. Words

- **DS-13** Every text is a string-catalogue key (NFR-11, OD-05): error texts exactly as
  [08](08-server-api.md) section 2, outcome sentences as BR-REQ-07, notifications as
  [12](12-rules-notifications.md), status labels as DS-05. Placeholders, never joined fragments.
- **DS-14** Sentence case; buttons name the action ("Send 15 requests", "Save rule"), never "OK",
  "Submit" or "Error"; site words: "office PC" (never "agent"), "send" (never "sync"), "IR request"
  before the IR exists and "IR" after; an empty state says what it means and the next step; an
  error says what happened and what to do now (M-DESIGN items 13-15).
- **DS-15** Formats, in `project.time_zone` (NFR-13): "18 Dec 2026, 14:05" (24-hour), "Fri 18 Dec
  2026"; freshness adds the age in words ("3 hours ago"); numbers with thousands separators; "67%";
  villa "villa 101", pair "101 & 102"; IR "{base} Rev{NN}".
- **DS-16** Arabic inside the English interface: the page is `lang="en"`; every user or imported
  text (names, contractors, comments, news, subjects) sits in an element with `dir="auto"` (blocks)
  or `<bdi>` (inline), so it reads right to left without reordering nearby English or numbers;
  layout uses start and end, not left and right; no letter spacing or case change on user text
  (it breaks Arabic joining); truncation ends at the logical end with the full text on tap; inputs
  accept Arabic-Indic and Persian digits. The `long` demo state includes Arabic names and comments.

## 6. Zoom, theme, install, update

- **DS-17** Zoom is never disabled: the viewport tag has no `user-scalable=no` or `maximum-scale`;
  text resizes to 200% without loss. Only the map and the PDF reader canvases take over pinch, drag
  and double-tap (`touch-action: none` inside them); every gesture there also has a button.
- **DS-18** Theme (OD-13): Follow the phone (default), Light, Dark, stored on the device and applied
  by a small head script before first paint, allowed by its hash in the content-security policy
  (SEC-19); `theme-color` follows `header`.
- **DS-19** Manifest: name and short name "SouthMech", `display` standalone, `start_url` and
  `scope` "/", orientation not locked (drawings and the map read better in landscape), icons of
  DS-11. SCR-settings shows the install steps for the platform it detects, hidden when installed:

| Platform | Steps shown |
|---|---|
| Android, Chrome | "Install app" button when the browser offers its install prompt; otherwise menu, then "Install app" |
| iPhone or iPad, Safari | Share, then "Add to Home Screen", then open SouthMech from the Home Screen (needed for alerts, BR-NOT-09) |
| Desktop Chrome or Edge | the install icon in the address bar, or menu, then "Install SouthMech" |
| Other browsers | "Use this page in the browser, or open it in Chrome, Edge or Safari to install." |

Verify each platform's current wording and support with the vendor's documentation before writing
the strings (M-DOC); SP-3 checks iPhone and Android on real phones.

- **DS-20** Update flow (M-VER, M-GLITCH item 12):
  1. One version: `apps/web`'s package version plus the short commit; the build writes it into the
     app, the service worker and its cache name; SCR-settings shows it.
  2. The service worker precaches the build's hashed files under that cache name, deletes other
     caches on activation, caches only successful same-origin responses for app files, and never
     caches server data (reads and the outbox live in IndexedDB, AD-11).
  3. The app looks for a new version on start, on return to the app and every 30 minutes.
  4. A new version installs in the background and waits; the banner "A new version is ready."
     offers "Reload". Nothing reloads by itself, and Reload waits for a running outbox send.
  5. On Reload the new worker takes over and the page reloads once; IndexedDB upgrades keep every
     outbox entry and draft (NFR-03). Tests: cache name equals version; a new build shows after
     Reload; outbox entries survive an upgrade.
