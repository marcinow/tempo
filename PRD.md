# Running Tempo & Time Calculator — PRD

## 1. Overview
A tiny, single-purpose web app that answers two everyday running questions with zero friction:

1. **My Tempo?** — given a distance and a finish time, what pace (min/km) does that imply?
2. **My Time?** — given a distance and a target pace, what total time will that produce?

The whole app is one static `index.html` file the user opens locally in a browser. No build step, no backend, no accounts.

## 2. Goals
- Answer either question in under 5 seconds from page open.
- Work fully offline (single static file, no network calls).
- Be readable on a phone screen with one hand.

## 3. Non-goals
- No user accounts, no backend, no analytics.
- No GPS, no live tracking, no training-plan generation.
- No imperial units (km / min/km only).
- No distance-from-pace mode (only Tempo and Time).
- No PWA / installability in v1.

## 4. User stories
- As a runner, I enter distance + finish time and instantly see my required pace.
- As a runner, I enter distance + pace and instantly see the resulting finish time.
- As a runner, I tap a preset chip (5K, 10K, HM, M) to fill the distance field.
- As a runner, I see per-km splits for the run I just calculated.
- As a runner, I copy a link that reproduces my exact inputs and result.

## 5. UX & layout

### Mode toggle
Two-tab (or two-card) switch at the top: **My Tempo?** / **My Time?**. Only one mode is visible at a time. Switching modes preserves the distance value.

### Tempo tab
- **Inputs**
  - Distance: numeric input in meters or km (step 0.01), meters are default, allow to switch between units, add preset chips below: `200m`, `400m`, `800`, `1K`, `5K`, `10K`, `HM` (21.0975), `M` (42.195). Tapping a chip fills the input.
  - Time: text input accepting `hh:mm:ss` or `mm:ss`, add controls to increase / decrease by 1h and 10m.
- **Output (live)**: large pace display formatted `m:ss /km` (e.g. `5:00 /km`).

### Time tab
- **Inputs**
  - Distance: same control as in Tempo tab (with the same presets).
  - Pace: text input accepting `mm:ss` (per km), add controls to increase / decrease by 10s.
- **Output (live)**: large finish-time display formatted `h:mm:ss` (drop `h:` if 0 → `mm:ss`).

### Splits table
Below the result, a simple table of cumulative split times at the calculated/given pace:
- Rows `1 km, 2 km, …, floor(distance) km` — each shows cumulative `h:mm:ss`.
- If distance has a fractional remainder > 0, append a final row labeled e.g. `21.0975 km` with the corresponding cumulative time.

### Action row
- **Copy link** button. Copies a URL whose hash encodes the current mode + inputs:
  - `#mode=tempo&d=10&t=00:50:00`
  - `#mode=time&d=21.0975&p=5:00`
- On page load, if a recognized hash is present, parse it, set the mode, prefill inputs, and recalculate.

### Live recalculation
No submit button. Recalculate on every input change. Empty/invalid input → clear the result and show an inline hint under the offending field (e.g. "Enter a positive number").

## 6. Calculation rules
Treat all internal time as integer seconds, distance as a float (km).

- **Pace (s/km)** = `round(total_seconds / distance_km)`.
- **Time (s)** = `round(pace_s_per_km * distance_km)`.
- **Pace formatting**: `m:ss` (e.g. `5:00 /km`); seconds always zero-padded to 2 digits.
- **Time formatting**: `h:mm:ss` if hours > 0, otherwise `mm:ss`. Minutes/seconds zero-padded.
- **Time input parsing**: accept `h:mm:ss`, `m:ss`, or just an integer interpreted as seconds. Tolerate single-digit minutes/hours.
- **Validation**: distance > 0, time > 0, pace > 0. Invalid → no result, inline hint.

## 7. Visual design
- Mobile-first single column, max-width ~480px centered.
- System font stack (`-apple-system, system-ui, sans-serif`).
- Result is the visual anchor: large, bold, high-contrast.
- Light + dark themes via `prefers-color-scheme`.
- No icons library, no external CSS, no images.

## 8. Tech & file layout
- One file: `index.html` containing `<style>` and `<script>` inline.
- Vanilla JS, no frameworks, no dependencies.
- State held in plain JS variables; URL hash is the only persistence.
- Must work when opened via `file://`.

## 9. Acceptance criteria
- Open `index.html` in a browser → both tabs render and switch.
- **Tempo**: 10 km, time `50:00` → pace shows `5:00 /km`.
- **Time**: 10 km, pace `5:00` → time shows `50:00`.
- **HM preset** fills `21.0975`; splits table shows 21 full-km rows plus a final `21.0975 km` row.
- **Copy link** round-trip: copy URL, open in fresh tab → inputs and result reappear identically.
- Invalid input (e.g. distance `0`, pace empty) → no result, visible inline hint, no console errors.
- Layout legible on a 375px-wide viewport without horizontal scroll.

## 10. Out of scope (future)
- Imperial units (miles, min/mile).
- Distance-from-pace mode ("how far did I run?").
- Saved history of past calculations.
- PWA installability and offline manifest.
- Race-time predictor (Riegel formula etc.).
