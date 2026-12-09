# Santa's Control Room: PRD and build spec

Paste this whole file into Grok Build. Follow it literally. Where it says "exactly", do not improvise.

## What it is
An incident console for on-call engineers. When a system breaks, 50 alerts fire at once and most are duplicates. Santa's Control Room groups them into 1 incident with a root cause, impact and fix, written by Grok. The North Pole workshop is the demo system: security cams show elves calm, then panicking, then calm again.

Pitch line: "Your pager fires 50 times for one broken thing. This turns 50 alerts into 1 incident in 3 seconds."

## The only flow
1. **Calm.** Belt cam plays `assets/belt-calm.mp4` on loop. The 3 small cams show `*-calm.png`. KPIs green. The log adds one grey line every 1.5 s.
2. Press **Chaos monkey** (or key `C`). The belt cam plays `assets/belt-panic.mp4` once and holds its last frame. Small cams crossfade to `*-panic.png` (300 ms, staggered 150 ms apart).
3. **Alert storm.** 50 alerts stream into the log over 3 s, fast at first, then slowing. Realistic duplicates: `belt-motor timeout`, `wrap-station retry 3/3`, `queue depth 4812 > 1000`, `pipe-pressure 9.1 bar`, `furnace temp 912C`, `letters-api 503`. Each row: timestamp, service, severity, message.
4. **Triage.** After the storm, the 50 rows collapse (FLIP animation, 600 ms) into 1 incident card: title, root cause, impact, fix, "50 alerts, 49 suppressed as duplicates". Grok writes root cause, impact and fix from the actual alert list.
5. Press **Resolve** (or key `F`). Belt cam plays `assets/belt-restore.mp4` once, then returns to the calm loop. Small cams crossfade back. KPIs go green. Card shows "Time to calm: 42 s" (real elapsed time).

### Real data path (this is what scores on Execution)
A **Paste alerts** button opens a textarea. Paste any alert JSON or plain log lines (Prometheus, Datadog, PagerDuty, raw text). Grok groups them the same way and produces the same incident card. The demo must work with pasted real data, not only the fake storm.

## Layout (1440 x 900, projector, desktop only)
```
+-----------------------------------------------------------------------+
| Santa's Control Room       ● Live   [Paste alerts]  [Chaos monkey C]  |  56px top bar
+------------------------------------------+----------------------------+
|                                          | KPI     KPI     KPI        |  88px
|   CAM 01 BELT (16:9 video)               +----------------------------+
|                                          | Log, then incident card    |
|                                          |                            |
+-------------+-------------+--------------+                            |
| CAM 02 PIPES| CAM 03 FURN | CAM 04 OFFICE|                            |
+-------------+-------------+--------------+----------------------------+
```
- Left column 62%, right column 38%. 16 px gutter, 24 px outer padding.
- Cams fill their frames edge to edge, 1 px border, corner radius 4 px max.
- Exactly one primary button on screen at a time: **Chaos monkey** when calm, **Resolve** during an incident.

## Design rules (exactly)
Look: a real NOC wall at night, like Grafana or Linear in dark mode. The pixel art lives only inside the cams. The UI around them is quiet, flat and precise.

Colors, only these:
```css
--bg:#0B0D10; --panel:#12151A; --line:#1F242C; --text:#E6E8EB; --muted:#8A93A0;
--ok:#3DD68C; --warn:#F5B83D; --crit:#FF4D4D; --accent:#F5B83D;
```
- Red only for critical state. Green only for healthy. Amber is the single accent (primary button, focus ring).
- Panels are flat `--panel` with a 1 px `--line` border. No shadows.

Type:
- UI: `Inter`, 13/20 body, 12 px labels in `--muted` (sentence case, no uppercase tracking), 28 px semibold KPI numbers with `font-variant-numeric: tabular-nums`.
- Log: `JetBrains Mono` 12/18.
- Pixel font `Silkscreen` only for cam overlay labels (`CAM 01 BELT`), nowhere else.

Spacing: 4 px grid. Allowed values: 4, 8, 12, 16, 24, 32.

Motion:
- 150 to 300 ms, `cubic-bezier(.2,.8,.2,1)`, animate only `transform` and `opacity`.
- During an incident: 1 px red border pulse on the cams (2 s cycle) and KPI numbers counting to new values. Nothing shakes, bounces or flashes the whole screen.
- Respect `prefers-reduced-motion`.

Banned (if any appear, the build is wrong): gradients, glassmorphism or blur, glows or neon, purple, emoji, sparkle or AI icons, drop shadows, corner radius over 8 px, centered hero text, bento grids, pill badges on everything, more than one UI font, Christmas clip-art or snowfall in the UI, lorem ipsum.

Copy: sentence case, short, engineer tone. "Belt motor timeout", not "Oh no, the belt broke!".

## KPIs (exactly 3)
Gifts/hour (calm 1,240, incident 0), Open incidents (0 or 1), Alerts last 5 min (count of log rows).

## Grok call
- One call after the storm. Input: the alert lines. Output: strict JSON `{title, root_cause, impact, fix, duplicate_count}`.
- Show a one-line skeleton while waiting. Timeout after 6 s.
- If the key is missing, the call fails or the JSON is invalid, use a hard-coded fallback for the fake storm so the live demo never breaks. Never show the error on stage; log it to the console.
- The API key comes from a small settings field saved in localStorage, never in the code.

## Files
- `index.html`: HTML, CSS and vanilla JS in one file. No framework, no backend, no build step.
- `assets/belt-calm.mp4`, `assets/belt-panic.mp4`, `assets/belt-restore.mp4`
- `assets/pipes-calm.png`, `pipes-panic.png`, `furnace-calm.png`, `furnace-panic.png`, `office-calm.png`, `office-panic.png`
- Videos `muted playsinline`, all preloaded on page load so switching never shows a black frame.

## Out of scope
Login, persistence beyond the API key, mobile, more than one incident at a time, game mechanics.

## Done when
1. Chaos to Resolve runs 3 times in a row without a reload, with and without the Grok key.
2. Pasting 20 real alert lines produces 1 incident card.
3. Nothing on the banned list is on screen.
