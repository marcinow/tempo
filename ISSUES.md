# Tempo App — Issues

Each issue is a vertical slice: it delivers a working, user-visible feature end-to-end (HTML + CSS + JS). Issues 1–3 are sequential. Issues 4–9 are independent of each other and can be taken in any order once issues 1–3 land.

---

## ISSUE-1 · App shell with mode toggle

**Status:** ✅ Implemented

**Deliverable:** Open `index.html` → see two tabs ("My Tempo?" / "My Time?"), click to switch, layout holds at 375 px width.

**Scope:**
- Single `index.html` with inline `<style>` and `<script>`.
- CSS custom properties for colors (light theme only for now).
- Two-tab toggle at the top; only one panel visible at a time.
- Placeholder content inside each panel (e.g. "Tempo inputs go here").
- Mobile-first single column, max-width 480 px, system font stack.
- No calculations yet.

**Acceptance:**
- Both tabs render and switch without page reload.
- No horizontal scroll on 375 px viewport.
- No console errors.

---

## ISSUE-2 · Tempo tab: distance + time → live pace

**Status:** ✅ Implemented

**Depends on:** ISSUE-1

**Deliverable:** Fill in distance (km) and a finish time → pace updates instantly in large `m:ss /km` format.

**Scope:**
- Distance: `<input type="number">`, step 0.01, km only (unit toggle comes in ISSUE-4).
- Time: text input parsing `h:mm:ss`, `m:ss`, or bare seconds.
- Live recalculation on every `input` event; clear result when either field is empty.
- Pace formula: `round(total_seconds / distance_km)` → format `m:ss /km`.
- Result displayed large and bold below the inputs.
- Basic inline hint ("Enter a positive number") when a field is invalid — full validation polish lands in ISSUE-8.

**Acceptance:**
- 10 km + `50:00` → `5:00 /km`.
- Result clears when distance is erased.
- No console errors on malformed time strings.

---

## ISSUE-3 · Time tab: distance + pace → live finish time

**Status:** ✅ Implemented

**Depends on:** ISSUE-1

**Deliverable:** Fill in distance and a pace → total finish time updates instantly.

**Scope:**
- Distance: same numeric input as Tempo tab; switching modes preserves the distance value.
- Pace: text input accepting `mm:ss`.
- Live recalculation; clear result when fields are empty.
- Time formula: `round(pace_s_per_km * distance_km)`.
- Output formatted `h:mm:ss` (drop `h:` when 0 → `mm:ss`).
- Basic inline hint for invalid fields.

**Acceptance:**
- 10 km + `5:00` → `50:00`.
- 42.195 km + `5:00` → `3:30:58`.
- Switching from Tempo to Time keeps the distance value.
- No console errors.

---

## ISSUE-4 · Distance presets and unit toggle

**Status:** ✅ Implemented

**Depends on:** ISSUE-2 and ISSUE-3

**Deliverable:** Tapping a chip fills the distance field; a toggle switches the input unit between meters and km.

**Scope:**
- Preset chips below the distance input: `200m`, `400m`, `800m`, `1K`, `5K`, `10K`, `HM` (21.0975 km), `M` (42.195 km).
- Meter/km unit switch: when "m" is active the input is in meters; the app converts to km internally before calculation.
- Chips appear on both tabs; selecting one fills the input and recalculates immediately.
- Chips that express meters (`200m`, `400m`, `800m`) automatically switch the unit to "m"; km chips switch to "km".

**Acceptance:**
- Tapping `HM` fills `21.0975` (km mode) and result updates.
- Tapping `400m` fills `400` (m mode) and result updates with correct pace/time.
- Manual edits to the distance field work independently of chip state.

---

## ISSUE-5 · Time and pace step controls

**Status:** ✅ Implemented

**Depends on:** ISSUE-2 and ISSUE-3

**Deliverable:** `+`/`−` buttons nudge the time or pace field by a fixed increment.

**Scope:**
- Tempo tab time field: `−1h`, `+1h`, `−10m`, `+10m` buttons. Floor at 0 s (don't go negative).
- Time tab pace field: `−10s`, `+10s` buttons. Floor at 1 s/km.
- Nudge operates on the parsed integer-second value, then formats back to `h:mm:ss` or `mm:ss`.
- Recalculate immediately after each nudge.

**Acceptance:**
- Start with `50:00`, press `+10m` → field shows `1:00:00`, pace updates.
- Press `−1h` from `00:30:00` → stays at `00:30:00` (or clamps to `00:00:01`; no negative).
- Pace `5:00`, press `−10s` → `4:50`, time updates.

---

## ISSUE-6 · Splits table

**Status:** ✅ Implemented

**Depends on:** ISSUE-2 and ISSUE-3

**Deliverable:** Below the result, a table shows cumulative split times at 1 km intervals.

**Scope:**
- Rows: `1 km`, `2 km`, …, `floor(distance) km`, each showing cumulative `h:mm:ss`.
- If `distance % 1 > 0`, append a final row labeled with the exact distance (e.g. `21.0975 km`).
- Table updates live with every recalculation.
- Table hidden when there is no valid result.

**Acceptance:**
- HM (21.0975 km): 21 full-km rows + one `21.0975 km` row.
- 10 km + `5:00 /km`: row 5 shows `25:00`, row 10 shows `50:00`.
- Table disappears when an input is cleared.

---

## ISSUE-7 · URL hash encoding and Copy Link

**Status:** ✅ Implemented

**Depends on:** ISSUE-2 and ISSUE-3

**Deliverable:** A "Copy link" button copies a URL that, when opened, recreates the current mode and inputs.

**Scope:**
- Hash format:
  - `#mode=tempo&d=10&t=00:50:00`
  - `#mode=time&d=21.0975&p=5:00`
- On every input change, update `location.hash` (no page reload).
- On page load, if a recognized hash is present: set mode, prefill inputs, recalculate.
- "Copy link" button writes `window.location.href` to the clipboard; brief visual confirmation (e.g. button label changes to "Copied!" for 1.5 s).
- Works via `file://`.

**Acceptance:**
- Tempo tab, 10 km, `50:00` → copy link → open in a new tab → same mode, inputs, and result.
- Hash with unknown keys is silently ignored; no console errors.
- Partial hash (only `d` set) prefills what it can and leaves the other field empty.

---

## ISSUE-8 · Inline validation and error hints

**Status:** ⬜ Not implemented

**Depends on:** ISSUE-2 and ISSUE-3

**Deliverable:** Every invalid or empty field shows a clear inline hint; no result is displayed until all inputs are valid.

**Scope:**
- Distance ≤ 0 or non-numeric → hint: "Enter a positive number".
- Time field empty or unparseable → hint: "Enter a time, e.g. 45:00".
- Pace field empty or unparseable → hint: "Enter a pace, e.g. 5:00".
- Hints appear directly below the offending field.
- Result area and splits table are cleared while any field is invalid.
- No `console.error` or uncaught exceptions on any combination of inputs.

**Acceptance:**
- Distance `0`, any time → no pace shown, hint visible.
- Pace `abc` → no time shown, hint visible.
- Correcting the field makes the hint disappear and the result appear immediately.

---

## ISSUE-9 · Dark mode and mobile polish

**Status:** ⬜ Not implemented

**Depends on:** ISSUE-1

**Deliverable:** App looks correct in dark mode and on a 375 px screen.

**Scope:**
- `@media (prefers-color-scheme: dark)` block overrides CSS custom properties (background, surface, text, accent).
- Touch targets for buttons and chips ≥ 44 × 44 px.
- No horizontal scroll at 375 px viewport width; verify all interactive elements are reachable.
- Result text scales down gracefully if pace/time string is long (e.g. `1:59:59`).
- Verify in both light and dark system appearances.

**Acceptance:**
- Switch OS to dark mode → app updates without reload; all text remains legible.
- No element overflows or clips at 375 px.
- Copy Link button reachable without zooming.

---

## ISSUE-10 · Collapsible splits table

**Status:** ✅ Implemented

**Depends on:** ISSUE-6

**Deliverable:** The splits table is hidden by default; a toggle in the splits header lets the user expand and collapse it.

**Scope:**
- Splits table collapsed by default — the toggle row is visible (when a valid result exists) but the table itself is not shown until the user clicks it.
- The splits header becomes a clickable toggle button: label reads "Splits ▶" when collapsed, "Splits ▼" when expanded.
- Per-tab open state (`tempoSplitsOpen`, `timeSplitsOpen`) — toggling one tab does not affect the other.
- Open state persists across recalculations: if splits are open and the user changes an input, the table stays open and updates live.
- When a result is cleared (invalid input), the splits container hides entirely; the open state is preserved so it reopens if the input becomes valid again.
- Touch target for the toggle header ≥ 44 px tall.

**Implementation notes:**
- Two boolean state variables: `tempoSplitsOpen = false`, `timeSplitsOpen = false`.
- `.splits.visible` continues to mean "has valid data" (controls whether the toggle row is shown).
- New CSS class `.splits.open` makes the `<table>` visible inside a `.splits.visible` container.
- The `.splits-title` `<div>` becomes a `<button class="splits-toggle">` so it is keyboard-accessible.
- `buildSplits()` adds/removes `.visible` as before; it does NOT manage `.open` — that is only touched by the click handler.
- Click listeners on `#tempo-splits-toggle` and `#time-splits-toggle` toggle `.open` on their parent and flip the chevron span text.

**Acceptance:**
- Page loads with valid hash inputs → result shows, splits toggle is visible but table is collapsed.
- Clicking toggle → table expands, chevron points down (`▼`).
- Clicking again → table collapses, chevron points right (`▶`).
- Changing distance while splits are open → table stays open and rows update.
- Clearing distance → splits container disappears; re-entering a value → toggle reappears collapsed (open state preserved).
- Keyboard: toggle reachable and activatable via Tab + Enter/Space.
- No horizontal scroll at 375 px; no console errors.

---

## ISSUE-11 · Distance input step size

**Status:** ✅ Implemented

**Depends on:** ISSUE-2 and ISSUE-3

**Deliverable:** The distance `<input>` increments by 1 (not 0.01) when using arrow keys or the browser spinner.

**Scope:**
- Change `step="0.01"` to `step="1"` on both `#tempo-distance` and `#time-distance` inputs.
- Arrow-key / spinner nudges: 1 m in meter mode, 1 km in km mode.
- Typed fractional values (e.g. `21.0975`) continue to work — browsers allow typed values outside the step.
- Chip-selected values (e.g. HM → `21.0975`) continue to work — set programmatically, unaffected by step.

**Acceptance:**
- Click the distance input and press ↑ once → value increases by 1 (not 0.01).
- Manually type `21.0975` → accepted, calculation runs correctly.
- Tapping the HM chip → fills `21.0975`, result updates correctly.
- No console errors.

---

## ISSUE-12 · Deploy to GitHub Pages

**Status:** ✅ Implemented manually

**Depends on:** ISSUE-1 (app must be functional)

**Deliverable:** The app is publicly accessible via a stable `https://username.github.io/repo/` URL, served from GitHub Pages.

**Scope:**
- Create a public GitHub repository for the project.
- Push `index.html` to the `main` branch (no build step needed — the file is self-contained).
- Enable GitHub Pages in repository Settings → Pages → source: `main` branch, `/ (root)`.
- Verify the deployed URL serves the correct file over HTTPS.
- No CI/CD pipeline required; future updates deploy by pushing to `main`.

**Acceptance:**
- Opening the GitHub Pages URL in a browser shows the app.
- Both tabs work, calculations are correct, Copy Link produces a URL with the Pages domain.
- HTTPS is active (no mixed-content warnings).
- Subsequent `git push` to `main` updates the live app within ~1 minute.
