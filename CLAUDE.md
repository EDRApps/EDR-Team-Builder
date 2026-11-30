# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Internal planning system for **Endurotech Racing (EDR)**, a GT3/GTP iRacing endurance team. It
turns real performance + availability data into Pro/Casual team line-ups, stint rotations, and
EDR-branded race deliverables (car-selection briefs, strategy sheets, debriefs). The repo lives
in iCloud (`EDR/Planning`); paths contain spaces — quote them.

## Two faces of the same tool (the key architectural fact)

The Team Builder exists twice, and one is **generated** from the other:

- **`files/EDR-Team-Builder.html`** — the standalone single-file app and the **source of truth
  for all front-end logic** (season calendar, availability collection, roles, scoring, Pro/Casual
  split, stints, per-car sessions, drag-drop, EDR theme). Ships with the current event's data
  embedded as a `SAMPLE` const; state persists in `localStorage`. (~100 KB with a base64 logo +
  one huge `SAMPLE` line — the Read tool chokes on it; use `grep`/`sed`/`awk`, exact-string
  `Edit`, or python splices instead of reading it whole.)
- **`files/edr-team-builder/`** — the same tool as a **WordPress plugin**. Its
  `assets/builder.js` + `builder.css` are **built from the HTML** by
  `build/assemble_builder.py` (strips `SAMPLE`, rewrites the boot block, makes the event
  globals reassignable, appends the WP import/Setup/shared-plan layer). **Never hand-edit
  `builder.js`/`builder.css`** — they're overwritten on rebuild. Change behaviour in the HTML
  (core logic) or in the `APPEND`/`APP_HTML` string literals in `assemble_builder.py` (WP glue).
  The plugin has its own deeper [CLAUDE.md](files/edr-team-builder/CLAUDE.md).

## Build & release (the plugin)

```bash
python3 files/edr-team-builder/build/assemble_builder.py   # regenerate builder.js/css from the HTML
```
- Source/output paths are env-overridable: `EDR_SRC` / `EDR_OUT` (defaults are repo-relative).
- **Always parse-check the generated `builder.js` after a rebuild.** The assembler is string
  concatenation inside one IIFE, so a new top-level `const` in the HTML that collides with the WP
  `APPEND` layer (e.g. the old `const EVENTS`) is a SyntaxError that kills the app with no console
  output. **The assembler now catches this whole class itself** (`_fatal_clash`): it compares
  top-level declarations in the HTML against the WP `APPEND` layer and fails the build on any
  overlap involving `let`/`const`. Duplicate `function` declarations still pass — that is the
  deliberate stub-override pattern (`persistAvail`, `verifyAdminPass`, `pruneOldEvents`, …).
  To use a WP-layer global from HTML code, probe it with `typeof NAME` rather than declaring it.
  Node **is** installed (v22) — `node --check files/edr-team-builder/assets/builder.js` is
  the quickest check. To exercise behaviour, the established pattern is a `wp-test.html` harness
  with fetch stubs for `/plan`, `/avail`, `/roster`, `/auth`, `/tracks`, `/import`, `/iracing`;
  build it outside the repo and serve it (the bundle is IIFE-wrapped, so drive it through the DOM
  — its internals are not reachable from the console). The assembler asserts its HTML markers
  exist and fails loudly if they move.
- `python3 files/edr-team-builder/build/package_plugin.py` rebuilds **and** writes the uploadable
  zip to `Admin Folder/edr-team-builder-V2.zip` (and syncs `HANDOFF.md` beside it). `EDR_ZIP`
  overrides the path. That zip is what gets uploaded to WordPress, so regenerate it whenever the
  plugin version changes — **CI fails if its version does not match `edr-team-builder.php`**.
- **CI** (`.github/workflows/ci.yml`): on push/PR, rebuilds assets, **fails if the committed
  assets or zip are stale**, parse-checks the bundle, lints PHP, uploads the zip artifact.
- **Release** (`.github/workflows/release.yml`): pushing a `v*` tag builds + publishes a GitHub
  Release with `edr-team-builder-<version>.zip` (version stamped from the tag). Bump the version
  in `edr-team-builder.php` to match the tag.

There is **no test suite or package manifest** for the repo as a whole, but both linters the
code actually needs are on this machine now: `node --check <bundle>` for the generated
JavaScript and `php -l <file>` for the plugin (PHP 8.3, installed via winget — if `php` is not
on PATH in a fresh shell it lives under
`%LOCALAPPDATA%\Microsoft\WinGet\Packages\PHP.PHP.8.3_*\php.exe`). Run both before calling a
change done; CI runs the same two.

## Staying live (2.4.12)

`GET /rev` is a heartbeat every open tab polls every 20s: `{plan, avail, paceAt, paceErr}` from
three option reads. Clients pull the full `/plan` or `/avail` only when a revision moved, do not
poll at all while the tab is hidden, check immediately on focus, and back off to 3 min on
repeated failure. Availability writes bump `edr_tb_avail_rev`, so a driver submitting blocks
lands on everyone else's screen within ~20s.

Garage 61 pace is **warmed hourly on a schedule and merged in by itself** (2.6.2): an hourly
cron refreshes the track set anyone viewed in the last 14 days, pulling **both** EDR teams one
page at a time around Garage 61's ~1 request/100 s `/laps` limit, and open pages fold it in with
`mergePace()` (pace only, never reshuffling the line-up). Import remains as a manual override.
Details in the plugin's [CLAUDE.md](files/edr-team-builder/CLAUDE.md).

## 3.0 (25 Nov 2026): per-race plans, race-week home, race day

- **Per-race plans**: line-up, stints, per-car starts, car names and both locks live in
  `state.evPlans[evKey]`; the open race's copy is the top-level fields. `selectEvent` stashes and
  restores (`evPlanStash` / `evPlanRestore`), so switching races no longer wipes anything. Every save
  sends `evPlans` (with each race's `confirm` + `channels`), and the PHP `edr_tb_plan_events()` runs the
  Discord reminders and voice channels for **every locked race**, not just the selected one. A save
  from an older tab without `evPlans` keeps the stored ones (`edr_tb_rest_plan_set`).
- **Admin**: "Race week" tab is the admin landing (`renderHome`, `raceHealth`): times, who hasn't
  answered (+ copy-ready Discord nudge), unplaced drivers, per-car problems (empty / conflicts /
  under the 25% fair-share rule / over 4 h in 6 h), one **Publish plan** button (both locks).
  Reset and Import JSON are hidden+disabled in WordPress (Reset sent an empty plan). Weights and
  **Rebuild line-up** only show on Teams, and rebuilding an existing line-up shows a preview of
  who moves first. Teams has a "Not in a car" bench to drag from. Stints shows grids first, a
  per-car **Fix** (fills empty/clashing stints from free car-mates), and folds reminders / voice
  channels / weather into "Race-day automation". Save status badge in the header.
- **Drivers**: tap a block twice for **if needed** (stored as `prefs.maybe`; the planner uses yes
  blocks first), "Use my usual times" (weekday+hour from their last 4 races), preferences
  (avoid local night with their tz, max stints in a row, start/finish, rain), step 4 with stint
  times, **Release / Take it** stint swaps (`/swap`, admin approves, Discord pings) and a calendar
  feed (`/ics?name=`, needs `confirm.drivers[].times`).
- **Race day** tab: now / time left / next per car, "Driver change done" shifts that car's later
  stints from now (`/raceday`, public, 30 s debounce) and pings Discord; admin **post-race summary**
  (`/summary`) finds the official result via the iRacing proxy and posts finish/laps/incidents.
- Fuel per stint uses each driver's own Garage 61 fuel/lap (`cars[car].fuelPerLap`, median of
  clean non-pit laps) unless an admin set a per-car number.

## 3.0.1–3.0.6 (25 Nov 2026)

- **Fix this car** also moves stints to anyone under the 25% fair-share minimum (3.0.1).
- Removing a driver (Drivers × or "Remove or restore drivers") only blanks THAT driver's seat and
  stints, by ID; Import / Refresh now only merges pace (it used to renumber drivers and regenerate);
  Auto-fill all needs two taps (3.0.2).
- Per-stint weather from iRacing's hourly forecast (`weather.weather_url`, fetched server-side for
  rounds >= 2 h, longest first, cached 6 h, stored as `evWeather.fc`) (3.0.3/3.0.4).
- iRacing `session_times` are when the SESSION opens (practice). Stints start at the green flag:
  `greenOff(w) = START_OFFSETS[w] + RACE_PRE`, `RACE_PRE = session_minutes - race_time_limit`
  (`evTiming.preMin`; 992 Cup 48 = practice 30 + quali 15 + grid). In-game race start = simulated
  start + the LAST `simulated_time_offsets` entry (offsets are per session type) (3.0.5).
- Practice and qualifying are separate P and Q blocks before stint 1 (3.0.7; `qualiAssign[car] = {p, q}` driver ids, no default, no fuel), shown on Stints,
  step 4, calendar, Discord; availability blocks marked "practice"/"green" (3.0.6).
- **Tank-based stints** (3.0.6): `stint.mode='fuel'`, `stint.tanks` 1–3. Per car
  `carStintLen()` = round5(floor(tank / fuel-per-lap) x median lap + pit loss) x tanks, fuel per
  lap = the car's typed number else the median of its drivers' own G61 `fuelPerLap`. A leftover
  under half a stint joins the last one (`stintTimes`). Locking / publishing freezes lengths in
  `stintLens`. Fixed minutes remain for sprints.

- 3.0.8: tank-mode fuel row in plain words. 3.0.9 **tyre strategy**: stints are built stop by stop
  (`fuelPlanTimes`): each stop = `fuelCfg.pitLossSec` (fuel only; measured ~85 s at Spa) + `tyreSec`
  (default 20) when tyres change. Team rule `fuelCfg.tyreEvery` (second/every/driver/none), per car
  `tyrePlan[car].rule`, per stop `tyrePlan[car].stops[n]` (click a stop in the fuel row). Times are whole
  minutes; publishing freezes `stintLens[car] = {t:[[s,e]..], st:[stops..]}`.
- 3.1.0 **pit stop cards** (tank mode): a "Pit stops" row right under Driving (`pitRowHtml`) replaces the
  fuel row. One card per stop: Stop n + clock time, "Driver change → next driver", ⛽ Full tank / Splash X L,
  a Same tyres | New tyres switch (`data-action="tyreset"`, admin + unlocked only; drivers see plain text),
  seconds in the pits; the last stint ends "🏁 To the flag". Stops carry `dt` (minutes into the stint),
  `fuel` (litres in: full tank, or laps to the flag + 1 spare) and `splash`. A final splash defaults to
  same tyres. Picking the value the rule would give anyway deletes the per-stop override.
- 3.1.1 **automatic fuel per car**: `carFuelInfo(team,byId,key)` uses a number typed for that team car
  (`tyrePlan[key].fpl`), else the old per-model `fuelCfg.byCar[model].fuelPerLap`, else Garage 61
  (`carG61Fuel`: drivers' own clean-lap `cars[model].fuelPerLap`, mean weighted by stints driven in
  `stintAssign[key]`, equal weights when none), else the default. `_fuelEq[key]` falls back to equal
  weights when the weighted figure would change the stint count (no flip-flop). Admin box per car: "Leave
  blank to use Garage 61 (x.xx)", per-driver breakdown, "Use Garage 61" clears the car and model numbers.
- 3.1.2 **hotfix**: 3.0.7 deleted `blockMarks()` (practice/green labels on availability blocks) while
  `renderMyBlocks` still called it, so the Availability tab and driver step 3 threw a ReferenceError and
  rendered blank for anyone with a block grid on screen. Restored. When removing a helper, grep the HTML
  for its callers first; `node --check` does not catch an undefined function.
- 3.1.3 **two clocks + stops on phones**: every clock is real time in the viewer's timezone EXCEPT the
  weather line (`weatherAt().label`), now prefixed "in-game"; the weather box field is "In-game time at
  session open" (`startTod`, was mislabelled "START (local)"). `stopListHtml(t,nxtName,last,key)` renders a
  stint's stops as plain lines: under each stint in driver step 4, and as a "Pit stops, stint by stint"
  list under each car (`.pitlist`, shown only <=640px, with the Same/New tyres switch for admins; the
  `tyreset` handler accepts `.stopln` as well as `.pitstop`). On phones the grid's label column is 96px
  (`--sglab`), the grid pit row and the label meta are hidden.
- 3.1.4: driver step 4's **Driving order** breaks every stint down stop by stop (`.wo-stops`, same
  `stopListHtml` lines) instead of one block of hours. A stop where the same driver carries on says
  "<name> stays in" (`same` arg / `.ps-chg.stay`), not "driver change → <same name>", on every view.
  Start labels are built live with `startLbl(w)` (from `START_OFFSETS` + `WIN_START_MS` in the viewer's
  timezone). The `labels`/`startLabels` saved in the plan were formatted on the admin's screen, so a Sydney
  driver read "Session opens Sat 17:00" (Brisbane) next to "Practice 18:00" (his time). Never display
  `START_LABELS[w]` directly; it is only `startLbl`'s fallback.
- 3.1.5 (from the full site test): `EDR_TB` now carries `remind_hook` ('yes'/'no', whether the
  stint-confirmation webhook is set; never the URL) and `site_off` (WP timezone offset, seconds; the live
  site is NZ). `wp_localize_script` turns scalars into strings, so compare to 'no' and use `+`. Race week
  says reminders and swap pings are OFF when the webhook is missing (they used to be listed as scheduled
  while the server skipped them). Publish needs a second tap when practice/qualifying is empty
  (`pqMissing`, `_pubArm`). Release needs a second tap (`_relArm`), and the releasing driver can **Take it
  back** (`/swap` action `withdraw`, only by `from`, only while open/claimed, Discord says so). The confirm
  card shows "You released stint N" instead of "confirmed" while a release is open. Seen/confirm stamps
  gain `ts` (epoch); `relTime()` takes epoch ms, or reads a `current_time('mysql')` string as site time
  via `site_off` (it used to read it as the viewer's local time: "just now" for 2-3 h old submissions).
- 3.1.6: phones get thumb-sized targets (`.btn` 40 px, other buttons 36, selects 38 and kept on screen,
  header `#rolebar` wraps), Stints shows **one car at a time** with a `.carpick` row (`_phoneCar`,
  `.stintcar.cur`; desktop unchanged), the timezone picker adds Sydney/Melbourne/Hobart, Adelaide, Perth,
  Auckland, and step 4 lists the car's drivers in driving order with the timezone on "Driving order".
- 3.1.7: `driverFree` checks yes + "if needed" windows **together** (merged), so a stint that starts in
  an if-needed block and runs into a yes block is free (Jake, 992 Cup: if needed 16-22, yes 22-10, stint
  20:10-22:32 showed busy). Availability changes never re-plan stints by themselves (manual work sticks);
  the lane colours update and **Fix this car** hands the stints out. Smoke test's timezone check is
  case-insensitive (the only "Sydney" for a driver with no stints is an uppercase heading).
- 3.1.8: the Discord confirmation reminder (`edr_tb_confirm_text`, 4-day and 2-day) is laid out for a phone:
  title, race day + first green flag as `<t:…>` stamps, "N of M confirmed", a 3-step **How to confirm**, each
  car's driving order with `<t:…:t>` times (every reader's own zone) and P/Q driver, then Still to confirm /
  Can't make one / Confirmed. The link is wrapped in `<…>` so Discord adds no preview card. Drivers asked
  "how do we confirm?" after the old one-paragraph post (26 Nov). The `#stints` link lands a known device on
  step 4 (Your stints, ✓ I'm good for these); a new device asks for the iRacing ID first, then goes to step 4.
- 3.1.9: every stint answer posts one line to the confirmation webhook (`edr_tb_confirm_announce`, called
  from `/confirm`): "✅ Confirmed: **Name** · Pro 2, stint 4 · 4 of 11 in" (plus "🏁 That's everyone" on the
  last one) or "✗ **Name** can't make stint 2 in Pro 1. Admins: this needs a swap." Only for a published race,
  only when the answer's `sig` matches the driver's current `plan.confirm` sig, once per exact answer
  (`edr_tb_confirm_said[ev][name]` = st|sig|cant), never for "clear". Quiet without a webhook.
- 3.2.0: **tanks per car**: a "Stint length for this car" row (Team setting / 1 / 2 / 3 tanks) on each car in tank
  mode, stored as `tyrePlan[key].tanks` (`carTanks(key)`, blank = `stint.tanks`). Allowed while published:
  a second tap (`_tankArm`) re-plans only that car (`setCarTanks`: new times, `autoPlan`, per-stop tyre picks
  cleared, `stintLens[key]` re-frozen), so only its drivers' confirmations lapse. **Stint-change pings**:
  `edr_tb_rest_plan_set` diffs the stored vs saved `channels` per published race (`edr_tb_stint_changes`) and
  posts one "🔄 Stint change" message to the confirmation webhook (moved stints "was X", re-planned cars
  with the new order, P/Q changes, "please confirm again" for changed drivers before the start only),
  skips publishing, unpublished/finished races and stints just moved by an approved swap (15 min), and
  schedules `edr_tb_vc_refresh` (+30 s) so open car voice channels repost within a minute, not hourly.
- 3.2.1: a car's voice channel opens **as soon as every driver in it with a stint has confirmed**
  (`edr_tb_vc_confirmed_cars`), instead of waiting for the day before. A ✓ that completes a car schedules
  `edr_tb_vc_refresh` (+10 s) and the "Confirmed" post adds "🎙️ All of <car> confirmed: its voice channel opens
  in a minute". Before the usual window, `edr_tb_vc_run` syncs only open + fully confirmed cars
  (`edr_tb_vc_sync($plan, $only)`); from the day before it opens every car as before.
- 3.3.0 **team captains**: one driver per car is its point of contact. Admin picks them on Teams (`state.captains[carKey]
  = driverId`, an `EVP_KEYS` entry so it is per race; `capOf(key)` ignores a captain who left the car; delcar and
  driver removal keep it aligned) and taps **Make PIN** (`POST /captain/pin` new/clear/list, edit-gated): a 6-digit
  PIN shown once with a copy-ready DM. Only a `password_hash` is stored (`edr_tb_captain_pins`, keyed by
  `edr_tb_ics_key(name)`, so one PIN covers every car that driver captains); never in `/plan`. Wrong PINs: 8 per IP
  per 10 min, 20 per captain per hour (a new PIN lifts the second), counted under the plan write lock so parallel
  guesses cannot lose increments. An address that entered the PIN correctly before (`rec.ok`, hashed) is exempt
  from the per-captain lock, so strangers guessing cannot lock the real captain out on race day; a device whose PIN
  is refused forgets it. The stored stint order is read as `stintCars()` reads it (wrong length = all empty), and
  `was` + `wasPq` must match it; approving a swap also checks the stint is still the releaser's. In driver step 4 the captain enters the PIN
  (kept in `localStorage.edrTB_cpin`, checked quietly once per load) and gets `capPanel`: race-day block (`rdBody`,
  shared with the Race day tab), who has confirmed + **Nudge** (Discord, 30 min apart, stint drivers only), their
  car's swaps (approve/decline), **Who drives what** (a select per P/Q slot and stint, staged in `_capDraft`, fair-share
  warning, Save/Undo; only once published, not after the car's last stint) and the **captain's report** after the
  green flag (result, stints followed yes/mostly/no, problems, notes; stored in `edr_tb_captain_reports`, back on
  `GET /avail` as `capReports`, posted once per change, shown on Race week step 7 "Captains").
  `POST /captain` (public, every action PIN-checked against the captain the STORED plan names for that car):
  `save`/`swap` take the plan write lock, refuse a stale `was` order (409), rebuild only that car's slice in every
  stored copy of the race (`edr_tb_cap_rebuild`: stintAssign, qualiAssign, `channels.cars[key]` first names,
  `confirm.drivers` signatures computed from minutes off the window start read from the admin-written entries, so they
  equal what `myStintSig()` computes), bump `edr_tb_plan_rev`, then run `edr_tb_stint_changes(..., captain)` ("🔄 Stint
  change · by captain X"). An approved swap is marked done first so the diff does not post it twice. An admin tab
  with unsaved edits gets the usual 409 and re-applies. Stub tests: 50 checks incl. a round trip that reproduces the
  admin-written confirm entries byte for byte.
  **Choosing a captain** (Tom, 26 Nov: "availability is the main thing"): the picker shows every driver's cover of
  THAT car's race window (session open to the flag) by yes blocks (`capCover`), e.g. "★ Saverio 100% · Ryan 84% ·
  Steve 69%", plus "if needed" cover. `capRank`: cover %, and only on an exact tie practice/qualifying for the car,
  then races they gave times for (`capRaces`, availStore, so the last ~90 days), then iRating, then if-needed cover.
  The admin themself (`isAdmin()` and `state.me`) is never the suggestion; the next one is. No captain = a
  "Suggested: X, covers N% …" line with a one-tap **Make X captain**; a set captain is never switched, only a quiet
  "Ryan now covers more of the race (96% vs 80%)". Drivers in a car with no captain get **I'll captain this car** in
  step 4 (`/captain` `offer`/`unoffer`, no PIN, members of that car only, one Discord ping per offer, stored in
  `edr_tb_captain_offers`, `capOffers` on `/avail`); the admin approves with Make X captain, which clears the car's
  offers (`/captain/pin` `offers_clear`).
- 3.3.1 **captain PIN by Discord DM**: Make PIN sends `car` + `race` (and `discord_id` when the admin chose an account);
  `edr_tb_cap_pin_dm` has the bot DM the PIN (spoiler-tagged, with the page link). The account comes from
  `edr_tb_discord_ids` (per `edr_tb_cap_key(name)`, server-side only, never in /plan), else a member search
  (`/guilds/{g}/members/search` on first name, last name, name run together; guild from settings or the category's
  `guild_id`) that must match exactly ONE member whose nick/display name/username reads as the full name (a tag after
  it is fine, never first name alone), else nothing is sent. Sent: the reply has no PIN, only `dm.to` ("Larry Smith
  (@lsmith)"), and the row says "sent to X"; "Not them? Wrong person" (`wrong_dc`, two taps) forgets the account and
  cancels that PIN. Not sent: the PIN comes back to copy as before, with `dm.why` (no match, several matches, DMs closed =
  Discord 50007, bot not allowed to search) and `dm.pick` accounts to tap, or a pasted user ID (checked to be on the
  server); either makes and sends a fresh PIN. `edr_tb_discord_api` errors now carry `http` + Discord's `dc` code.
- 3.3.0 **confirm from Full planner**: a device once switched to Full planner (`edrTB_view='full'`) opened the Discord
  `#stints` link in the tabs, where there is no confirm button (Luke Hay, 26 Nov). `cfNagHtml()` puts a banner at the
  top of every planner tab for a non-admin whose current stints (`myStintSig`) are pending or changed while
  confirmations are open and before the start: "You haven't confirmed your stints for <race> · Confirm now", which
  goes to My steps step 4 (`cfnaggo`: `_wizStep=4`, `setFullView(false)`). It resolves the driver from `edrTB_irid`
  the way the steps view does, and is added after the tab routing line (the assembler anchors on `el.innerHTML =`).
  Same release: the Availability summary's "total driver-hours" is rounded to 0.1 (a float sum read
  "253.60000000000002h" on 26 Nov and pushed the card off a phone, failing the smoke test on live data).
- 3.4.0 (after the 992 Cup, 28-29 Nov) **car text channels + safer driver change**:
  - Drivers found typing in a voice channel's built-in chat too awkward, so `edr_tb_vc_sync` makes a **text channel
    per car** (type 0, `edr_tb_vc_slug` of the car name: "Pro 2" -> `#pro-2`, topic "Stints and chat for …") beside
    its voice channel, in the saved category ID. The stints go to the text channel and are **pinned**
    (`PUT /channels/{tid}/pins/{msg}`); an "Updated stints" repost is pinned and the old pin removed. State per car:
    `{id (voice), name, hash, tid, thash, pin}`; a car opened before 3.4.0 (id, no tid) gets its text channel and a
    fresh post on the next sync. `edr_tb_vc_post` returns the first message ID. A refused pin (bot lacks Pin
    Messages / Manage Messages) is a **warning** (`st.warn`, amber in the admin box), not a failure.
    `edr_tb_vc_delete` deletes text then voice. "Test the bot" makes + deletes one of each and tries a pin.
  - **Race day**: Saturday's only "Driver change done" tap (Pro 2, 13 min after the green) pulled the car's later
    stints 2 h 08 m early. `rdChangeCtl`: the amber button shows only from `RD_EARLY_MIN` (20) minutes before the
    current stint's planned end; before that a small **Early driver change?** link arms a confirm (`_rdArm`, 8 s,
    `RD_ARM_MS`) that says who goes in and how far whose stints move, and **Yes, X is in now** sends `force:1`.
    Same in the captain's race-day block (shared `rdBody`). Server: `/raceday` change refuses `big_shift` (409) when
    it moves the car more than 3 h from its current shift without `force`. The Race day tab now says plainly it
    does not follow the race by itself. Possible next step (not built): detect driver changes from Garage 61 laps.
- **Smoke test (3.1.6)**: `tests/smoke/` opens the built bundle in headless Chrome (puppeteer-core):
  admin desktop + phone (every tab), driver phone in a Sydney clock (steps 2-4, then the Full planner),
  and fails on any script error, "undefined"/"NaN" text, phone overflow, or Stints showing the wrong
  number of cars. Data comes from the live site's public GETs (`fetch-fixtures.sh` into the gitignored
  `fixtures/`), never committed: **the repo is public**. CI (`ci.yml`) and the release job run it, so a
  failing smoke test blocks a release. Locally: `bash tests/smoke/fetch-fixtures.sh && npm i --no-save
  --prefix tests/smoke puppeteer-core@23 && node tests/smoke/run.mjs` (finds Chrome on macOS). Run it
  before asking to ship. It catches 3.0.7's blank Availability tab (verified by re-breaking it).
  3.3.0 adds a captain run (`?captain=1` makes the identified driver their car's captain, PIN `123456`; `&shift=<h>`
  moves the page clock): wrong/right PIN, moving a stint and saving, mid-race race-day block + report, and the admin
  captain picker, Make PIN and Race week step.
  3.4.0: `&shift` now moves `new Date()` too (a `Date` subclass), not just `Date.now()`: `statusFor`'s `_today` uses
  `new Date()`, so once the live plan's race was over (30 Nov) the captain and Sydney-driver runs landed on the next
  race and the smoke test failed on live data for 3.3.1 as well. The Sydney driver run is shifted to a day before the
  green flag like the others. Note the "… checked" lines print even when that run pushed a failure; only the final
  "Smoke test passed." / "N problem(s)." line counts.

## Team Builder workflow & roles (v2.4)

Tab order is the planning flow: **Instructions → Event → Availability → Drivers → Teams →
Stints** (WP adds an admin-only Setup tab in front). Instructions is the landing tab and is the
driver-facing how-to, including the swap contact (2.4.8). Key facts:

- **Driver steps (2.5.0)**: non-admins land on a 4-step flow instead of the tabs (`renderWizard`,
  `.simple` on the app root hides header/controls/tabs): 1 iRacing ID → 2 pick an upcoming team
  race → 3 block picker + Submit → 4 their car, own stints, driving order. "Full planner" (persisted
  `edrTB_view`) shows the old read-only tabs, "My steps" goes back. Picking a race calls
  `wizPickEvent`, which never touches teams/stints (unlike `selectEvent`); the line-up only shows
  for the plan's event (`wizTeamEvent`). Quick add and start/finish + wet/dry preferences were
  removed from the form; the class picker stays on multi-class events only.
- **Stint confirmations (2.5.0)**: open 4 days before the race (`CF_OPEN_DAYS`). Drivers answer ✓ /
  ✗ (with stint numbers) in step 4; answers live in `edr_tb_confirm` via public `POST /confirm` and
  come back on `GET /avail`. Each answer stores `stintSig` (car key + start window + stint times),
  so it lapses to "not yet" when their stints change. Admin saves publish `plan.confirm`
  (`confirmPlan()`: per-driver sig, earliest start); the hourly `edr_tb_confirm_tick` cron posts the
  4-day and 2-day Discord reminders to the `confirm_webhook` setting, once each per event, and only
  with line-up and stints both locked. Admin Preview/Send buttons hit `POST /confirm/remind`.
- **Car voice channels (2.6.0)**: a Discord **bot** (settings `discord_bot_token`, `discord_guild_id`,
  `discord_category_id`; category falls back to the one named "Racing Preparation and Events")
  makes one voice channel per car from 24 h before the first start (and, since 3.4.0, a text channel
  beside it), posts each car's stints in the text channel and pins them (Discord `<t:…>` stamps,
  reposted and re-pinned with "Updated stints" when the text hash moves),
  and deletes them 12 h after the last finish. Hourly `edr_tb_vc_tick`; line-up and stints must be
  locked. Data comes from `plan.channels` (`channelPlan()`, written on admin save); state per event
  in `edr_tb_vc`. Admin box on the Stints tab → `POST /vc` (`test` / `create` / `delete`; delete
  is two taps, never `window.confirm`).

- **Teams are arranged by drag (2.6.3)**: admins drag a driver row (mouse: anywhere on it; touch:
  the ⠿ grip, so rows still scroll) onto another car to move them or onto a driver to swap
  (`teamMove`/`teamSwap`, custom pointer drag like the stint bank, page auto-scrolls near the
  edge). Allowed while the line-up is locked. The per-row move dropdown is gone. The Drivers-tab
  padlock locks the car **shown** (`autoCar`), not a stale `assignedCar` from an older event; icon
  controls use `.iconbtn` (28px target).
- **Events** come from the `CAL_EVENTS` array in the HTML (shared by both builds — edit it there).
  Each event can carry `winStart/winMin/raceMin/offsets/labels` (Spa has the survey-accurate set),
  `g61Tracks` (Garage 61 track ids the Setup import pulls automatically; a manual-picker override
  exists), and is derived-timing otherwise. Selecting an event rewrites `WIN_START_MS`/
  `START_OFFSETS`/`START_LABELS`, race length, and resets the stint plan. The selected event heads
  the page. **Per-event timing overrides** live in `state.evTiming[evKey]` (persisted in the
  plan) — `applyEventTiming()` prefers them over the `CAL_EVENTS` defaults; `applyIrTiming()`
  writes them from official iRacing session times (see the plugin CLAUDE.md).
- **Availability is strictly per event**: blocks over the event window, stored in
  `state.availStore[evKey][driverName]` (server-side in `edr_tb_avail` via public
  `GET/POST /avail`). `AV_BLOCK` defaults to 120 min but is **per event** since 2.4.11
  (`state.evTiming[evKey].avBlock`, admin buttons on the Availability tab). Stored ticks are
  slot *indexes*, so the size is part of how they are read — `avSetBlock()` rescales through
  real minute windows rather than reinterpreting, and **coarsening uses the strict
  fully-covered rule** so a rescale can never hand back availability a driver did not give. The
  window START is part of the reading too (2.6.5): applying, re-picking or reverting official
  session times takes `avTimingSnap()` first and `avRebase()` after, which moves every driver's
  ticks through real clock time (strict, never invents hours) and pushes them at once
  (`avPushRebased`, admin only). Before that, a timing switch slid everyone's blocks (992 Cup,
  21 Nov 2026: 36 h, Jake and Ryan fell out of the line-up). `autoApplyTiming` runs only for
  admins, because a driver's browser cannot save the new times. Drivers tick either the mobile-friendly **block picker** (`renderMyBlocks`,
  with Tick all / Clear) or **their own column in the wide matrix** (`canEditAvail(nm)` gates the
  checkbox) — both edit the same data; other drivers' columns stay read-only, and the matrix is
  the full admin edit surface.
  Ticks stage locally; **Submit** persists. `slotsToAvail()` ↔ `windowsToSlots()` convert to/from
  the `{hours, pct, starts, windows}` shape scoring/stints use. Switching events wipes carried-over
  `d.avail`. **Writes are advisory** (2.4.2 onwards): any device may edit any driver's blocks and
  the team runs on trust. The old hard lock (first device to submit a name owns it, device token
  hashed into `edr_tb_avail_owners`) was removed because it kept locking drivers out of their own
  availability on a phone→PC switch; with no accounts the server cannot tell "same person, new
  device" from "someone else". `DEV_TOKEN`, `LOCKED_NAMES` and the `release` param survive as
  accepted-and-ignored vestiges so older clients keep working — `edr_tb_avail_owners` is dead.
  The route is public but bounded: `ev` must match `<name>|<YYYY-MM-DD>`, and new keys are
  refused past `EDR_TB_MAX_EVENTS`/`EDR_TB_MAX_DRIVERS` so the option cannot grow without limit.
  Writes take `GET_LOCK('edr_tb_avail_write')` (concurrent submits used to silently drop one).
  Drivers get bulk pickers (per-day, time-of-day, copy-from-last-event matched on local
  weekday+hour), drag-to-paint on mouse/pen only (touch keeps tap, so the page can still
  scroll), a **sticky Submit bar rendered as the last child of the tab** (`position:sticky`
  only holds inside its own containing block — nested in the header panel it vanished exactly
  when you needed it), and an "already in" line from the server's `seen` stamps.
- **The event pool rule** (same as the old survey rule): with an event selected,
  Drivers/Teams/Stints only include drivers with `avail.hours > 0` for that event. Anyone who
  submits availability joins the pool (no pace until the next import). **Self-identification is
  by iRacing customer ID** where the roster supplies one (2.4.7): `GET /roster` returns
  `{names, ids}`, the builder fills `ROSTER_IDS`, and a driver typing their ID is resolved via
  `GET /roster?lookup=<id>` (a cache miss re-pulls membership at most once per 10 min) and
  remembered in `localStorage`. Only when no IDs are available — which is the case in the
  standalone build — does it fall back to picking a name from the live Garage 61 membership
  (both EDR teams, cached 6 h) with a baked-in `TEAM_ROSTER` fallback; `nameKey()` +
  `NAME_ALIASES` dedupe survey-vs-G61 spellings.
- **Roles**: default is read-only driver. Admin unlock is an **inline header password field**
  (never `window.prompt` — it is blocked in embedded/iframe views). Admin = WP login, or the
  builder admin password: standalone checks `ADMIN_HASH` in the file (password `edr2026`); WP
  verifies the Settings `edit_pass` server-side (`POST /auth`, sent as `X-EDR-Pass` on writes,
  rate-limited to `EDR_TB_MAX_PASS_FAILS` wrong tries per IP per 10 min). **The standalone
  `ADMIN_HASH` check is a convenience gate, not a security boundary** — the hash is in the file
  and the comparison runs in the browser, so anyone with the file can bypass it. Only the WP
  build enforces anything.
  Drivers-tab car dropdowns default to each driver's fastest-median car (`fastestCar()`), listed
  fastest-first. WP CSS is `!important`-armored under `#edr-tb-app` so themes can't bleed in.
- The full REST surface and role model are documented in the plugin's
  [CLAUDE.md](files/edr-team-builder/CLAUDE.md).

## Data sources and their hard constraints

- **Garage 61** (pace/telemetry) — base `https://garage61.net/api/v1`, `Authorization: Bearer`.
  Pull `/laps` with `tracks`, `teams=edr-endurotech`, `unclean=true`, `group=none`, **`age=-1`**.
  `age=-1` scopes to the **current iRacing season (Season 3 onwards) only** — keep this window on
  every pace query (project convention). Per-lap fields include `lapTime` (s), `clean`,
  `incomplete`, `pitIn/Out`, `fuelUsed`, `fuelLevel`, `trackUsage` (rubber %), `trackTemp`,
  `startTime` (UTC), and `driver` (whose `slug` is the stable id; build display names from
  `firstName`+`lastName`). `colab_pull_garage61.py` is the reference pull (paged `get_paged` + tally).
  Query mechanics: `age=-1` = current season; **`age=N` = last N days** (verified: `age=7`/`age=40`
  filter server-side by day-count — use this for month-scoped pulls, e.g. `age=36` then filter
  client-side to the calendar month in Brisbane time); **omit `age` for all-time** history. `tracks`
  is **required** and accepts a **comma-separated list** of IDs (from `/tracks`; ~468 exist) — but
  only **~10 IDs per request** (10 works, 20 is a 400); sweep more tracks in chunks (a full 47-chunk
  sweep with `age=36` takes ~2 min and is rate-limit safe at 0.3 s pacing). Max
  `limit` is **1000** (higher values are silently clamped). There is **no aggregate/count
  endpoint** — paginate `/laps` and tally client-side; `group=driver` returns one best lap per
  driver (no counts) and `/teams/edr-endurotech` members carry iRatings but not lap counts.
  There is **no per-driver filter**: the `drivers` param rejects slugs, driver ULIDs, and iRacing
  customer IDs — only the literal `drivers=me` is accepted. To compare specific drivers, pull the
  team's laps and tally locally. The team's full all-time history is ~194k laps (~13 min pull at
  1000/page with 0.3 s pacing, safely under the rate limiter). `/teams/edr-endurotech` members
  carry `accounts[]` with each driver's **iRacing customer ID** plus current iRating/Safety Rating
  in all six licence categories — this is the join key between Garage 61 names and official
  iRacing results.
- **Availability** — collected in the Team Builder itself; read it live from
  `GET https://endurotechracing.com/wp-json/edr/v1/avail` (per event, per driver, 2-hour slots).
- **iRacing** (official results/schedules/iRatings) — via a **teammate's proxy** (shared on the
  team Discord; it runs off *their* iRacing account, not the user's) — `IRACING_PROXY_URL` /
  `IRACING_PROXY_KEY` in `~/.config/edr/secrets.env`; currently `https://iracing-bot.fly.dev`,
  `Authorization: Bearer <key>`. Prefix any members-ng `/data/...` path with the proxy URL and get
  the JSON straight back (the proxy handles auth, the expiring-S3-link hop, and chunked search
  results). **GET-only, one shared account** — back off on 429 and cache responses (schedules
  change weekly at most); never embed the key in browser-side code.
  **Failure mode:** if every call returns `400 iracing upstream error / invalid_grant: expired`,
  the bot's own iRacing session has lapsed — nothing local is wrong and no local credential change
  helps; the proxy owner must re-auth it (ping them on Discord). `/health` returning `ok` only
  proves the web app is up; probe `/data/lookup/countries` for a true auth check.
  Endpoint index: `/data/doc`. Useful: `series/seasons` (per-week `race_time_limit` minutes +
  `race_time_descriptors` session start times), `season/list?season_year&season_quarter`
  (includes special events), `results/get?subsession_id`,
  `results/search_series?cust_id&start_range_begin&start_range_end` (per-driver results in a date
  window; **includes practice/qualifying sessions** — filter `event_type_name == "Race"` and
  `official_session`), `member/chart_data?cust_id&category_id&chart_type` (1 = iRating,
  3 = Safety Rating over time; SR values encode `licence_class*1000 + SR*100`, e.g. 4217 = B 2.17).
  Results conventions: **finish positions are 0-based** (winner = 0 — add 1 for display);
  per-race iRating/SR deltas live in `results/get` rows (`oldi_rating`/`newi_rating`,
  `old_sub_level`/`new_sub_level`); team events nest drivers under `driver_results`; `reason_out`
  distinguishes finishes from DNFs. A ~350-subsession sweep at 0.45 s pacing completes in ~5 min
  without tripping the limiter. Quirk: `series/season_schedule` 404s for special-event seasons
  until they go active. (Historical note: direct OAuth is a dead end — `client_credentials` cannot
  read the Data API, and iRacing no longer issues new API tokens; `files/iracing_pull.py` exists
  as a local password_limited client but requires valid member credentials and allows exactly one
  login attempt per run.)

Garage 61 **blocks direct browser calls (no CORS)** — pulls must be server-side
(the plugin) or local scripts. The browser owns the **merge + scoring**; the PHP backend is thin.
Name matching (Garage 61 `firstName+lastName` ↔ the name a driver gave with their availability) is fragile — normalise,
match **case-insensitively** (some Garage 61 profiles are all-lowercase, e.g. `matt blee`), strip
the iRacing digit suffixes (`Luke Hay3`), and keep an override map.
Known name→Garage 61 overrides: `Joey Tavora→Joseph Tavora`, `Stipe Ljubic→Stipe Ljubić`,
`Matt Halden→Matthew Halden`, `Chris Wilson→Chris w`, `Zach Martin→Zachary Martin`,
`Michael S Cullen→Michael Cullen`.

**Availability changes constantly** — drivers add, edit and withdraw blocks at any time, so never
decide who is in or out of an event from a saved snapshot or a hardcoded list: re-read the live
`GET /avail` at task time. A driver is in the event pool iff they have availability with
hours > 0; the hours>0 pool rule lives in the builder.

## Refreshing the standalone Team Builder with live data (local, no WordPress)

To "bring up the team builder with fresh data": re-pull, rebuild the embedded `SAMPLE`, bump the
`localStorage` KEY so it boots fresh (not from stale saved state), then serve it.

1. Pull laps for **both** Spa configs — tracks **444** (Grand Prix Pits) + **446** (Endurance) —
   with the standard `/laps` query.
2. Per driver per GT3 car compute `{laps: total, medianLap: median clean lap (s), cleanPct:
   clean/total}` (clean = `clean && !incomplete && 128<lapTime<150 && !pitIn/Out && !discontinuity`;
   require ≥3 clean laps to include the car).
3. Merge each driver's pace with their availability from a **fresh live read** of `GET /avail`
   (save it as a new dated `files/spa-availability-live-YYYY-MM-DD.json`; do not reuse an old
   snapshot — see the freshness rule above). `avail = {hours, pct, starts,
   windows}`; "available" means `hours > 0`. Roster item shape:
   `{name, cars:{car:{laps,medianLap,cleanPct}}, avail}`.
4. Back up, then replace the single `const SAMPLE = [...]` line and bump `const KEY = '..._spa_vN'`
   in the HTML (`cp EDR-Team-Builder.html EDR-Team-Builder.html.spabak` first).
5. Serve from `files/`: `python3 -m http.server 8802 --bind 127.0.0.1` →
   `http://127.0.0.1:8802/EDR-Team-Builder.html`.

## Monthly newsletter (month review)

A recurring deliverable (first edition June 2026): a branded multi-page month review of all
drivers, mixing serious stats, fun awards and per-driver improvement points. Outputs go to the
root-level **`Monthly Newsletter/`** folder (PDF + PNG; final editions also to `EDR-results/`),
built with the standard headless-Chrome rendering workflow below. Pipeline:

1. **Garage 61 laps** for the month: sweep all ~468 track IDs in chunks of 10 with `age=<days>`
   covering the month, filter client-side to the calendar month in Brisbane time. Gives laps,
   clean %, active days, cars/tracks variety, night/wet laps, fuel, per-combo medians.
2. **Official results**: map drivers to cust_ids via the Garage 61 team endpoint, pull
   `results/search_series` per driver for the month window, then `results/get` per unique
   subsession (dedupe first — team enduros overlap) for wins/podiums (in class, 0-based),
   incidents, DNFs (`reason_out`), last places (needs class field size), and per-race iR/SR
   deltas. Sum per-race iR deltas for the month's movement; use `member/chart_data` for SR
   start/end display.
3. Save the per-driver aggregates as dated JSONs in `files/` (e.g.
   `june-driver-stats-2026-07-05.json`, `june-results-agg-2026-07-05.json`) so the next month's
   edition can reuse the pipeline and compare.

Tone: negatives are framed as light-hearted awards ("carnage report"), never shame tables — some
drivers are sensitive about bad months. Driver of the month formula (per Matt): iRating movement
+ Safety Rating movement + a notable result.

## Scoring model (lives in the HTML)

Per driver, three Garage-61 signals scored 0–1 **within their car class**: **Pace** (median clean
lap), **Clean** (clean-lap %), **Prep** (lap count). `score = pace·Wpace + clean·Wclean +
prep·Wprep` (defaults 50/30/20). Top **X%** per class (default 40%) → Pro, rest → Casual, but a
Pro seat needs **≥ `PRO_MIN_CLEAN` (5) clean laps in that car** (2.6.4). Cars are filled **best to
worst** (P1 = top scores, then P2…; same for Casual) — not a snake draft. Garage 61 team
membership (Pro/Casual team) plays no part in the split. Class is
inferred from the car name (`GTP/HYBRID/LMDH`, `LMP2/LMP`, `GT4`, `GT3`).

## Deliverables (PDFs / PNGs)

Branded reports are rendered ad-hoc (generators are not committed) by writing an HTML file and
running headless Chrome `--headless=new --no-pdf-header-footer --virtual-time-budget=15000
--print-to-pdf`, then rasterising/verifying with **PyMuPDF (`fitz`)**. The virtual-time budget is
required or the Google fonts don't load before printing (headline falls back to Times). Saira
Condensed has **no true italic on Google Fonts** — request `wght@900` only and let
`font-style:italic` synthesise the oblique. Outputs go to `files/` and the `EDR-results/` archive
(and the user's Downloads), date-stamped; team line-up deliverables also go to the root-level
`Team Allocations/` folder. **EDR brand:** black `#0b0b0b`, yellow `#f0f000`, fonts Saira
Condensed (display, italic 900) + Saira Semi Condensed (labels) + Karla (body). House style:
Australian English, no emojis, no em-dashes, sentence case in body.

### Deliverables are DARK — the canvas, not just the accents

"Black and yellow" reads as a light page with black text, and that is wrong. Every existing
deliverable is a **dark canvas**; measured across `EDR-This-Week-in-iRacing`, `EDR-Spa-Pre-Race-Brief`
and `EDR-June-Month-Review`, the page fill is 40–71% of pixels. Match this:

| element | spec |
|---|---|
| page background | `#0a0a0a` |
| panel / card | `#151515`, 4px `#f0f000` left border (or 3px top border for stat cards) |
| callout slab | `#f0f000` fill with `#0a0a0a` text, for the one line that must land |
| body text | `#c4c4c4`; `#fff` for `<strong>`; `#7d7d7d` for labels, tags and notes |
| hairlines | `#2c2c2c` (footer rule), `#3a3a3a` (section rule), `#262626` (table rows) |
| table header | `#f0f000` fill, `#0a0a0a` uppercase Saira Semi Condensed |
| section heading | yellow Saira Condensed italic caps + `flex:1` grey 1px rule + right-aligned grey caps tag |
| masthead | `Logos/EDR logo.png` left, then yellow kicker / white italic title / grey dek, then a 2.5px yellow rule |
| footer | three columns, grey left, **yellow** centre, grey right, uppercase, `letter-spacing:.14em` |

Render gotchas, all hit in practice:

- **`print-color-adjust:exact`** (plus `-webkit-` prefix) on `body`, or Chrome can drop the dark fills
  and you get a white page with yellow text.
- **Never use negative margins to full-bleed a header.** Chrome clips anything outside the `@page`
  content box, which silently ate the first character of every line in the masthead. Instead set
  `@page { margin:0 }` and put the padding on a `.sheet` wrapper (`width:210mm; min-height:297mm`,
  `page-break-before:always` on subsequent sheets).
- **Inline the logo as a base64 data URI**, not a `file://` src, so a failed load can't leave a blank
  masthead in a shipped PDF.
- **Chrome stamps its own identity into the PDF metadata** (`creator: HeadlessChrome/…`,
  `producer: Skia/PDF`). Overwrite with `fitz`: `doc.set_metadata({...})` then
  `doc.save(path, incremental=True, encryption=fitz.PDF_ENCRYPT_KEEP)` — incremental keeps the page
  content byte-identical so the layout cannot shift.
- **Karla is a variable font**, so Chrome embeds the body text as Type3. Text stays selectable and
  searchable; do not treat it as a fallback failure. Check for `Times`/serif names instead.
- **Verify the page count, and measure any overflow** rather than nudging CSS blind: compare
  `page.get_text("blocks")` y-coordinates (×`25.4/72` for mm) against the page height to get the exact
  spill in mm. Blocks such as panels do not split, so a panel that does not fit jumps whole to the next
  page; either shorten it by the measured amount or fold its content into an adjacent list.

## Conventions & gotchas

- **PHP returns an empty object as `[]`.** A JS array silently drops string keys on
  `JSON.stringify`, so any keyed map adopted from `/plan` must go through `_asMap()` in
  `_adoptPlan` (2.6.6). Before that, per-car start times, car names, per-car fuel and exclusions
  showed on the admin's screen but never reached the server (992 Cup, 25 Nov 2026). When a
  setting "doesn't stick" for other people, look for `[]` in the live `/plan` JSON first.

- **Timezone:** the user is in **Brisbane (UTC+10, no DST)**. Garage 61 `startTime` is UTC —
  convert (+10h) before grouping laps by "today"/session day.
- **Credentials are never committed** (`.gitignore` blocks `.env`, `*.token`, `*.key`, `secrets.*`).
  Local secrets live in `~/.config/edr/secrets.env` (outside the repo and iCloud), read via env at
  run time; never hardcode tokens or print secret values. `GARAGE61_TOKEN` **is in that file**
  (verified working, team-scoped: the account belongs to Garage 61 teams `edr-endurotech` +
  `edr-endurotech-casual`, 29 members total) — don't conclude it's missing.
- Plugin model: one **shared plan** in WP options. Reading is public; editing needs a WP login or
  the builder admin password (`edit_pass` setting, `X-EDR-Pass` header); per-driver availability
  writes are public by design. Only the Settings page (`manage_options`) is WP-admin-only. The
  builder page itself must stay private/password-protected — that's the fence.
- **Live-site import gotchas** (both produced the "only one driver imported" symptom): the site's
  Garage 61 key must be **team-scoped** (a personal key returns only the owner's laps), and the
  team-slug setting must not be blank (the server now falls back to `edr-endurotech`). Driver
  names are built from `firstName+lastName` — the API's `name` field is empty or a digit-suffixed
  iRacing name ("Sam Millar2").
- **`/tmp` is wiped between turns** — scratch pull scripts and `spa_laps_fresh.json` won't
  persist; recreate/re-pull as needed (don't assume cached data is still there).
- **Garage 61 rate-limits heavy pulls** — several full pulls in quick succession can get this
  machine's IP firewalled (symptom: TCP **connection refused** to `garage61.net` *only*, while
  other hosts work; lasts ~30–60 min). Space pulls out; don't hammer retries.

## Reference docs

`README.md` (overview + release flow), `PROJECT.md` (full architecture + data-access reference),
`AI-HANDOFF.md` (resume brief),
`files/edr-team-builder/CLAUDE.md` (plugin internals).

## Innovation

We push boundaries. Treat every task as a chance to do it better than the obvious way, not just to do what was asked. Always innovate, unless safety standards or wiring rules oblige otherwise.

### Default to ambitious
- Before building, ask: is there a smarter, faster or more automated way? If so, propose it in a line or two, then build it unless I say otherwise.
- Prefer newer, more capable tools, libraries, MCP servers and agent workflows when they give a real gain.
- Look for ways to remove manual steps entirely, not just speed them up.
- When being wrong is cheap, try the bold version first on a branch or scratch copy.

### When something can't be done
- Never quietly downgrade, stub, mock or fake a result and call it done.
- Stop and tell me plainly what's blocking it (tool limit, missing access, API doesn't support it).
- Offer at least two alternatives, ranked, with the trade-off of each, and recommend one.
- If a partial version is possible now, say exactly what it covers and what it doesn't.

### Guardrails
- Where safety standards or wiring rules (AS/NZS 3000, AS/NZS 61439) oblige a set method, follow them exactly. Innovate around them, never through them.
- Innovation never overrides compliance or data integrity. Flag any idea that touches these.
- Don't break what's working. Experiments stay on branches until proven.
- Match ambition to the task. A typo fix is a typo fix.
- Every other rule in this file still applies. Where one conflicts with this section, that rule wins.

### Close every task with
- One idea for how this could go further next time.
