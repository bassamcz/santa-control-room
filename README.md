# Santa's Control Room

When something breaks at 3 a.m., the on-call engineer doesn't get one alert. They get fifty, mostly the same problem said fifty ways. Santa's Control Room uses Grok to turn an alert storm into one incident with a root cause, the impact and a fix.

The demo system is Santa's workshop: pixel-art security cams show the elves calm, then panicking, then calm again.

## Run it
Open `index.html` through any static server:

```bash
python3 -m http.server 8000
```

- `C`: Chaos monkey, a fake storm of 50 alerts from one root cause.
- `P`: paste real alerts (Prometheus or PagerDuty JSON, Datadog export, plain log lines).
- `F`: resolve, shows the time to calm.
- "Grok key" stores an xAI API key in this browser only. Without a key, triage falls back to built-in grouping.

## Built with
Grok Build, the xAI API, Google Flow (Nano Banana 3) for the cam stills. One HTML file, no backend.
