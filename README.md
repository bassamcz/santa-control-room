# Santa's Control Room

**Your pager fires 50 times for one broken thing. This turns 50 alerts into 1 incident.**

Live demo: https://santa-control-room.bassam-mohamed-v1.workers.dev

![The incident card: 50 alerts grouped into one, with root cause, impact, fix and where the alerts came from](docs/3-incident.jpg)

## The problem
When something breaks at 3 a.m., the on-call engineer doesn't get one alert. They get fifty, mostly the same failure said fifty ways. The first minutes go to reading noise instead of fixing it.

## How it works

| 1. Calm | 2. Alert storm | 3. One incident |
|---|---|---|
| ![Calm workshop](docs/1-calm.jpg) | ![Alert storm](docs/2-storm.jpg) | ![One incident](docs/3-incident.jpg) |
| The log streams normal events. The cams show Santa's workshop at work. | Chaos monkey breaks the gift chute. 50 alerts arrive in 3 seconds and every cam goes red. | Duplicates are grouped by service and message shape. One card shows root cause, impact, fix, and which service failed first. |

Resolve brings the workshop back and shows the time to calm.

## Try it with your own alerts
Press `P` and paste any alert log: Prometheus Alertmanager or PagerDuty JSON, a Datadog export, or plain log lines. They get grouped the same way.

| Key | Action |
|---|---|
| `C` | Chaos monkey (fake storm of 50 alerts) |
| `P` | Paste real alerts |
| `F` | Resolve |

## Run locally
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000. One HTML file, no build step, no backend.

## Built with
Grok Build, vanilla HTML, CSS and JS, Google Flow (Nano Banana 3) for the pixel-art cams, Cloudflare for hosting.
