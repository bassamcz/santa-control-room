# Santa's Control Room

**When something breaks, your pager fires 50 times for one problem. This dashboard turns those 50 alerts into 1 incident.**

Live: https://console.bassam.cz

Built at the Grok Build hackathon in Prague, December 2026.

> **This is a working demo, not a mockup.** Santa's workshop is only the demo theme. The alert grouping and the incident card work on any alerts: connect your own data, and swap the cam videos and the visuals for your own systems.

![Santa's Control Room running: calm workshop, alert storm, one incident card, resolved](docs/demo.gif)

## The problem
On-call engineers stay glued to a laptop or a phone because every failure arrives as a flood. A jammed chute in Santa's workshop sets off the belt motor, the furnace, the wrapping station and the letters API, all at once. The first minutes go to reading noise instead of fixing the one thing that broke.

## What you see
A 1980s control room for Santa's workshop.

- Four CRT cams show the workshop: belt, pipes, furnace and Santa's office.
- Two monitors show gifts per hour and alerts per minute. VU meters move with them.
- The wide scope plots throughput for the last 10 minutes.
- The tall CRT streams the event log.
- Six services sit on the rack strips: belt-motor, gift-chute, wrap-station, pipes, furnace, letters-api.

## What happens in an incident

| 1. Calm | 2. Alert storm | 3. One incident |
|---|---|---|
| ![Calm workshop](docs/1-calm.jpg) | ![Alert storm](docs/2-storm.jpg) | ![One incident](docs/3-incident.jpg) |
| Normal events stream past and the needles sit steady. | The gift chute jams. 50 alerts land in 3 seconds, the cams go red and the needles pin. | Duplicates are grouped by service and message shape. One card shows the root cause, the impact, the fix and which service failed first. |

Resolving brings the workshop back and shows how long it took to calm down.

## Controls
There are no buttons on screen, so the presenter drives it from the keyboard.

| Key | Action |
|---|---|
| `C` | Start an alert storm (chaos monkey) |
| `F` | Resolve the incident |
| `Esc` | Close the incident card |
| `P` | Paste your own alerts |

## Use it with real alerts
Press `P` and paste Prometheus Alertmanager JSON, a PagerDuty export, or plain log lines, one alert per line. They are grouped the same way. Everything runs in the browser and the alerts never leave the page.

## Next steps
- **AI summary.** Send the grouped alerts to an LLM (DeepSeek, Grok, Claude or OpenAI) that reads the storm and writes the incident card: what broke, the root cause, the impact and the fix. The card shows which model wrote it, and the local grouping stays as the fallback if the AI call fails.
- **Live data.** A small Cloudflare Worker pulls incidents from Better Stack or Jira and keeps the API keys out of the browser.
- **Your own visuals.** Swap the Santa cams and labels for your own services.

## Run locally
```bash
python3 -m http.server 8000
```
Open http://localhost:8000. One HTML file, no build step, no backend.

## Built with
Grok Build, plain HTML, CSS and JavaScript, Google Flow (Nano Banana) for the pixel-art cams and the control-room rack, Cloudflare Workers for hosting.
