# 19 Screens: project insight

Map, villa, open work, progress, earned value, contractors, drawings, news and project
information. Entry format, routes, AC IDs and the common rules (freshness AC-common-03, offline
AC-common-04): [18](18-screens-field.md). Tokens and status vocabulary: [21](21-design-system.md).
Rules: open work [13](13-rules-open-work.md), earned value [14](14-rules-earned-value.md), progress
[15](15-rules-progress.md).

Every figure here is read from stored `recompute` results and shown as stored: no screen evaluates a
rule itself (BR-OW-08, BR-PRG-01), so two screens can never disagree. Each screen names its
freshness sources; all of them warn when old (AC-common-03).

## SCR-map

| Item | Requirement |
|---|---|
| Purpose, who | Find a villa and see where work is open. Every role. |
| Map | the site map file (`reference.site_map`; bucket `reference`, kept on the phone, SHA-256 checked) drawn as vector shapes; each villa in its BR-OW-11 state from `open_work`: Open work, No open work, Not started |
| Legend | always visible (folds on phones): each state with colour, fill pattern (solid, outline, plain) and words, plus "Selected" ([21](21-design-system.md) map tokens) |
| Filters, find | All, Open work, Sea view, villa type: others dimmed, never hidden; find box (BR-MAP-02, Arabic-Indic and Persian digits accepted) zooms to the villa and opens its panel, else "No villa {villa} on the map." or "Type a villa number." |
| Zoom | pinch, drag, wheel, double-tap; buttons +, -, Fit (Fit also clears the selection); keyboard +, -, arrows; labels hide when too small to read |
| Panel (side when wide, bottom sheet on phones) | villa, type (mirror mark), sea view, pair, count per state, "Villa details", "Drawings", "Request for this villa" (creators, AC-new-ir-07) |
| List view | a toggle showing the same villas and states as a list, for screen readers and small screens |
| Map file | validated on upload in SCR-admin-lists: `{"version":1,"view_box":[0,0,1000,800],"layers":[{"name":"roads","path":"M0 0L10 0"}],"villas":{"101":{"points":[[10,10],[30,10],[30,40]],"label":[20,25]}}}`; coordinates in `view_box` units, `path` is SVG path data, villa keys are normalised villa numbers |
| Freshness | Calculated at, Daily Report as of |
| States | loading, map not on the phone yet (offline: "Connect once to download the map."), no map set up ("The site map is not set up yet."), every status, villa not found, panel open, filtered, list view, offline, stale, many (every villa) |
| AC-map-01 | A villa's state equals BR-OW-11 from `open_work` and matches SCR-villa and SCR-open-work at the same "Calculated at". |
| AC-map-02 | In a greyscale screenshot the three states are still told apart, by pattern and legend words (NFR-06). |
| AC-map-03 | Find `0101` or `١٠١` opens villa 101; `999` shows the not-on-map text. |
| AC-map-04 | Pinch inside the map zooms only the map; outside it the page still zooms ([21](21-design-system.md)). |
| AC-map-05 | After one download the map opens offline with its age; pan and zoom keep 30 frames per second or more with every villa drawn (NFR-02). |
| Changed from legacy | states come from the server, requested and sent count as "No open work"; legend not colour-only; villa type filter; list view |

## SCR-villa

| Item | Requirement |
|---|---|
| Purpose, who | Everything about one villa. Every role; the done % only for OD-10 roles (BR-PRG-08). |
| Choose | villa box (BR-MAP-02) and the last 5 villas opened on this phone |
| Header | villa, type code with mirror mark, sea view, pair link, type photo (`villas`, `villa_types`) |
| Works | every `open_work` row of the villa, grouped by IR type group, in state order `open`, `returned`, `rejected`, `requested`, `sent`, `not_open`, `finished`, each with its BR-OW-10 pill; with a governing IR, its number, revision, code and dates; `not_open`: "Waiting for: {first 3 missing items} and {n} more", all on tap; a work with an empty rule and no IR is hidden |
| Split types | one line for the parent IR type showing the worst state of its parts (BR-OW-11), then each part with its own state |
| Code C | open `code_c_items` covering this villa (per villa, BR-MAP-03), with comment, linking to the item on SCR-code-c |
| Done % | "Mechanical work done" from the latest EV snapshot `villa` line (OD-10 roles only) |
| Actions | "Request IR for this villa"; "Request" on an Open row (villa or pair plus that work, AC-new-ir-07); "Drawings"; "Type details" (SCR-project-info); "Show on map" |
| Freshness | Calculated at, Daily Report as of, Register as of |
| States | no villa chosen, unknown villa (UNKNOWN_VILLA text), no data yet, every status (7 states, a split type), many (30+ works), long (20 missing items, 80-character labels), offline, stale, loading, disabled (`viewer`: no request), role without EV |
| AC-villa-01 | Every state equals the `open_work` row; the screen never recomputes (BR-OW-08). |
| AC-villa-02 | Missing items are named in rule order: 3, then "and {n} more". |
| AC-villa-03 | Plumbing risers with drainage riser B and water-supply riser C shows Returned and both parts. |
| AC-villa-04 | `101/a` opens villa 101A; `0101` opens 101. |
| AC-villa-05 | Under OD-10's default a `viewer` sees no done %, and the server returns none. |
| Changed from legacy | states from the server; a requested state; a missing state is never shown as finished; no confirm dialog when adding to the draft |

## SCR-open-work

| Item | Requirement |
|---|---|
| Purpose, who | Which villas can have which work requested now. Every role. |
| Works | `open_work` rows in state `open`, grouped by IR type group; per work one count per floor ("Ground 12"), 0 shown disabled; works with none folded under "Works with no open villa" |
| Villas | tap a count: villa tiles (villa, type) for that work and floor; a twin tile merges only when both villas are open (BR-OW-11) |
| Filters, request | villa type; search by work; creators select tiles, then "Request for selected" sends the villas or pairs with that work to the draft (AC-new-ir-07) |
| Freshness | Calculated at, Daily Report as of, Register as of |
| States | empty ("No open work now. Work opens when the Daily Report shows its civil items done."), one, many, long, offline, stale, loading, error, disabled (`viewer`) |
| AC-open-work-01 | Each count equals the `open_work` rows for that work and floor, and the tiles are exactly those villas. |
| AC-open-work-02 | Twins 101 and 102 make one tile only when both are open; otherwise two. |
| AC-open-work-03 | "Request for selected" with 3 tiles adds 3 villas or pairs with that work and floor. |
| AC-open-work-04 | A zero count is disabled and read as "none" by screen readers. |
| Changed from legacy | one server evaluation; select several villas to request |

## SCR-progress

| Item | Requirement |
|---|---|
| Purpose, who | Hub: how far the mechanical work is. Every role; money and ranking cards only for OD-10 roles. |
| Cards | Earned value: earned to date, this month, % of budget (latest `ev_snapshots`, to SCR-earned-value); Contractors: "First this month: {names}", every tied name (BR-PRG-07, to SCR-contractors); Open work: "Villas with open work: {n}" (to SCR-open-work); Villa progress: villa box (to SCR-villa) |
| Freshness | Calculated at |
| States | loading, no snapshot yet ("No figures yet: the first calculation has not run."), offline, stale, error, role without EV |
| AC-progress-01 | Earned to date equals the latest snapshot total (BR-PRG-01). |
| AC-progress-02 | Under OD-10's default a `viewer` sees only the open-work and villa cards. |
| Changed from legacy | money and ranking limited to OD-10 roles |

## SCR-earned-value

| Item | Requirement |
|---|---|
| Purpose, who | Earned value with every total traceable to the IR that earned it ([14](14-rules-earned-value.md)). OD-10 roles (default `manager`, `super_admin`). Source: the latest `ev_snapshots` and its `ev_snapshot_lines`. |
| Totals | contract value, earned value, earned %; as-of date; the status period used (label, as of) |
| By work group | `work` lines, then "Kept from the last status" (`kept`) and "Supply delivered" (`supply`), then the total, with "Parts add up to the total" checked on unrounded values (BR-EV-05) |
| By level, by month | earned and budget per `boq_items.level` (roof, first, ground, below slab, outside) as bars with numbers; `month` lines for `progress.months_shown` months as bars with values; closed months marked "Closed", and "Changed since closed: {+x}" when changed (BR-EV-11); kept and supply beside, never spread over months (BR-EV-06) |
| Drill-down | total -> work group -> activity -> villa -> IR (number, revision, code, date sent, reply date); month -> villas and activities; kept and supply -> item and status period; a breadcrumb back |
| Numbers | money in whole units with thousands separators and no currency sign; quantities 2 decimals; percentages 1 decimal (BR-EV-10); a card may show "{x.x} million" from 1,000,000, the full value on tap; note "Totals are added before rounding." |
| Download | "Download CSV" of the table shown, formula-safe (SEC-17) |
| States | no snapshot, no status period yet, one month, many months, long (200-character activity), closed month changed, offline, stale, loading, error, forbidden role |
| AC-earned-value-01 | Work groups + kept + supply equal the total exactly on unrounded values; months + kept + supply too. |
| AC-earned-value-02 | A closed month shows its frozen value and the change, linking to the IRs that caused it. |
| AC-earned-value-03 | Each total drills down to IRs with number, revision, code and date. |
| AC-earned-value-04 | A `viewer` call returns nothing (BR-PRG-08); a CSV cell starting `=` exports as text. |
| Changed from legacy | drill-down to IRs; frozen months; a supply line; levels set per item, not guessed from names |

## SCR-contractors

| Item | Requirement |
|---|---|
| Purpose, who | Who does the most and the best work ([15](15-rules-progress.md)). OD-10 roles. Source: `ev_snapshot_lines` `contractor_month`, `contractor_all`. |
| Period | This month, All time |
| Most work | rank, name, count of distinct work x villa group (BR-PRG-03), bar relative to the first |
| Quality | rank, name, whole percent approved at the first reply, "{good} of {answered}", bar relative to 100% (BR-PRG-04); below the minimum: "Not enough answered IRs yet ({n})", unranked (BR-PRG-05) |
| Notes | "Own labour is not ranked." (BR-PRG-06); Calculated at |
| States | empty period ("No requests in this period."), one, many, long (80-character Arabic name), ties, offline, stale, loading, error, forbidden role |
| AC-contractors-01 | Counts K 5, L 5, M 3 show ranks 1, 1, 3; quality 2/3 and 67/100 both show 67% and 67/100 ranks first. |
| AC-contractors-02 | An own-labour contractor never appears; one below the minimum shows the not-enough text. |
| AC-contractors-03 | An Arabic name reads right to left inside the English list without moving the rank or bar. |
| Changed from legacy | counted per villa; ties shown as ties |

## SCR-drawings

| Item | Requirement |
|---|---|
| Purpose, who | Approved drawings by villa type, discipline and floor, readable offline (AD-12). Every role. |
| Library | `drawings` without `removed_at`; filters villa type, discipline, floor; unfiltered: villa type cards with photo; filtered: cards "{discipline} · {floor}", file name, revision, size, "Saved on this phone" mark; freshness "Drawings list as of {time}" (AC-common-03) |
| Mirrors | opened for a mirrored villa: "Villa {villa} uses the {type} drawings" and the base type's files |
| Open | signed link (SEC-18), download with progress, SHA-256 must equal `drawings.sha256`, kept on the phone by hash, then the reader |
| Reader | full screen; "{n} of {N}" with previous and next; -, Fit, + and pinch, drag, wheel, double-tap, from fit to 16x; sharp redraw after a gesture settles; a page change returns to fit; "Save a copy" as "{type} - {discipline} - {floor}.pdf"; keyboard Page Up, Page Down, +, - |
| Saved copies | kept until the drawing leaves the catalogue, then deleted at the next library refresh (an old revision on site leads to wrong work); total size on SCR-settings |
| Renderer | self-hosted (NFR-12), chosen by decision record (M-DEP); the largest canvas size is a constant measured on the reference Android phone so the reader never runs out of memory |
| States | empty library, no match ("No drawing matches these filters."), many, long file names, downloading, saved, offline not saved ("Not saved on this phone yet. Open it once while online."), hash failed ("This file did not pass its check. Try again; if it repeats, tell the administrator."), cannot display ("Preview not available. Use Save a copy."), loading, error |
| AC-drawings-01 | Nothing downloads until a file is opened; there is no download-all (NFR-08). |
| AC-drawings-02 | A file whose hash differs is not kept and shows the check text. |
| AC-drawings-03 | A drawing opened once opens in airplane mode; one removed from the catalogue leaves the list and the phone at the next refresh. |
| AC-drawings-04 | Pinch inside the reader zooms the drawing; every reader control is at least 44 px on phones. |
| AC-drawings-05 | No signed link appears in storage, logs or the address bar. |
| AC-drawings-06 | A folder's list shows every file BR-MAKE-06 would attach from it, all revisions, with `revision_text` (blank when the name has none); a mirrored villa opens its base type's files. |
| Changed from legacy | same account as the app; copies kept offline; old revisions removed from the phone |

## SCR-news

| Item | Requirement |
|---|---|
| Purpose, who | News from the office. Every role. |
| List | published `news`, newest first: title, date, text as plain text with line breaks and automatic direction; items with an unread `news` notification marked until seen; opening the page marks them read (BR-NOT-04) |
| States | empty ("No news yet."), one, many, long (2,000 characters, an 80-character word), offline, loading, error |
| AC-news-01 | Markup in the text shows as typed, never as formatting or links (SEC-16). |
| AC-news-02 | An Arabic item aligns right inside the English page; opening the page clears its unread notifications. |
| Changed from legacy | written on SCR-admin-news instead of a sheet |

## SCR-project-info

| Item | Requirement |
|---|---|
| Purpose, who | Reference data per villa type. Every role. |
| Types | cards: photo, code, "Twin" or "Standalone", villas of the type (counted from `villas`), mirrored count |
| Type detail | `villa_type_info` facts by group (AC units per floor, pantry) and note; wet rooms per floor from `villa_type_rooms`, each with fixtures as name: value; twin types add "Figures are for one villa of the pair." Links: villas of this type (to SCR-villa), drawings of this type |
| States | empty, many, long, offline, loading, error |
| AC-project-info-01 | Villa counts equal the `villas` rows of each type. |
| AC-project-info-02 | A room with 20 fixtures shows all 20 without sideways scroll at 360 px. |
| Changed from legacy | counts from data; fixtures as configured name-value pairs |
