# Santa's Control Room

**Your pager fires 50 times for one broken thing. This turns 50 alerts into 1 incident.**

Live demo: https://console.bassam.cz

![The incident card: 50 alerts grouped into one, with root cause, impact, fix and where the alerts came from](docs/3-incident.jpg)

## The problem
When something breaks at 3 a.m., the on-call engineer doesn't get one alert. They get fifty, mostly the same failure said fifty ways. The first minutes go to reading noise instead of fixing it.

## How it works

| 1. Calm | 2. Alert storm | 3. One incident |
|---|---|---|
| ![Calm workshop](docs/1-calm.jpg) | ![Alert storm](docs/2-storm.jpg) | ![One incident](docs/3-incident.jpg) |
| A 1980s control room: workshop cams, live gauges and VU meters, the event log on the big CRT. | Press `C`: chaos monkey breaks the gift chute. 50 alerts arrive in 3 seconds and every cam goes red. | Duplicates are grouped by service and message shape. One card shows root cause, impact, fix, and which service failed first. |

Press `F` to resolve: the workshop comes back and the card shows the time to calm. `Esc` or the X closes the card.

## How a real team would use it
Your monitoring already produces the alerts. This sits between the alert source and the on-call person.

| What you plug in | How |
|---|---|
| Prometheus Alertmanager | Paste the JSON from `amtool alert query -o json` or the `/api/v2/alerts` endpoint |
| PagerDuty | Paste the incident or alert export (JSON) |
| Datadog, Grafana, any log | Paste the alert lines as plain text, one per line |

Nothing to install and no account: it runs in the browser and the alerts never leave the page.

Today it works on pasted alerts. The next step for production is a webhook URL that Alertmanager, PagerDuty or Datadog posts to, so the grouping happens the moment the storm starts.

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
Grok Build, vanilla HTML, CSS and JS, Google Flow (Nano Banana) for the pixel-art cams and the control-room rack, Cloudflare for hosting.
